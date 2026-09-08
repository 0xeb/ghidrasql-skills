# Cost Model

How ghidrasql's hot tables actually behave under filters. The headline distinction:

- **Pushdown** — the filter rewrites into the source RPC; only the matching rows are materialised. Cheap.
- **Post-filter scan** — the cache builder fetches every row, then SQLite filters the result. The filter narrows what you *see*, not what ghidrasql *does*. Expensive on large surfaces.

The numbers below are order-of-magnitude expectations, not benchmarks. Re-measure on the binary in front of you with a quick `SELECT COUNT(*)` per table.

## Per-table behaviour

| Surface | Predicate | Pushdown? | Reality |
|---|---|---|---|
| `pseudocode`, `decomp_lvars` | `WHERE func_addr = X` or exact `WHERE func_name = 'name'` | **Yes** | Per-function lazy decompile RPC. Sub-second per function is typical. Without a scoped predicate, decompiles every function — minutes for a non-trivial binary. Name collisions can return multiple functions. |
| `decomp_tokens`, `decomp_comments` | `WHERE func_addr = X` | **Yes** | Per-function lazy decompile RPC. Sub-second per function is typical. Without `func_addr`, decompiles every function — minutes for a non-trivial binary. |
| `blocks`, `cfg_edges` | `WHERE func_addr = X` | **Yes** | Per-function CFG build. Cheap. |
| `instructions` | exact `WHERE addr = X`, bounded `addr` range, or `WHERE func_addr = X` | **Yes** | Address points/ranges and containing-function predicates use bounded source reads. An unscoped scan or `mnemonic = 'm'` still reads every instruction before filtering. |
| `instruction_operands` | exact `WHERE addr = X` / `WHERE func_addr = X` | **Yes** | Exact-address and containing-function predicates use bounded reads. Address ranges and unscoped scans still read the full operand surface. |
| `xrefs` | `WHERE from_addr = X` or `to_addr = X` | **Yes** | Exact source-side reference lookup. `IN (...)` is driven as repeated bounded point lookups. |
| `xref_index` | `WHERE src_func_addr = X` or `dst_func_addr = X` | **No (post-filter scan)** | Same shape as `xrefs`, with function-attribution columns. |
| `call_edges`, `callgraph_edges` | exact `WHERE src_func_addr = X`, `dst_func_addr = X`, `dst_addr = X`, or `call_site = X`; `call_site IN (...)` | **Yes** | Function-address predicates use one function-scoped xref RPC. Each exact call site resolves its containing function and reads only that function's xrefs; SQLite drives one exact lookup per `IN` value. `dst_addr = X` is bounded too, via an incoming-reference lookup on the raw address — it is the only key for calls to imports, PLT/thunk stubs and unresolved indirect targets, whose `dst_func_addr` is `0`. Edge records already carry both function names; no `funcs`/`names` join is needed. Range/non-key predicates and unscoped reads scan the full call graph. |
| `callers`, `callees` | exact `WHERE func_addr = X` | **Yes** | Both are `UNION ALL` views over `callgraph_edges`, and **both arms** are bounded: `callees` keys on `src_func_addr` in each arm; `callers` keys on `dst_func_addr` for resolved targets and `dst_addr` for unresolved ones. Before the `dst_addr` filter existed, `callers WHERE func_addr = X` bounded only the resolved arm and scanned the whole call graph for the other. |
| `bytes` | `addr = X` or range (`BETWEEN` / `>=` / `<=`) | **Yes (streamed window)** | Streaming windowed generator. Point and range predicates stream only the requested window — O(window) memory, no image materialisation. An unconstrained scan streams the whole image in O(page) memory: cheap on memory, but it still visits every mapped byte — keep `addr` constraints for speed. |
| `byte_search` | required `pattern`, optional address bounds / `max_results` / SQL `LIMIT` | **Yes (lazy pages)** | Reads at most 32 Ki candidate starts per RPC plus pattern overlap. Address bounds narrow the scan; `max_results` and SQL `LIMIT` stop later pages. Large blocks are never read in one allocation. |
| `comments` | exact `addr = X` | **Yes** | Point lookup uses a bounded source RPC. A range or unscoped query still builds the full cache; **wide-range `getComments()` can hang the host** — prefer exact-address lookups. |

## Recommendation: prefer narrow entry-point views

For function-scoped questions, the post-filter scan tables have view shortcuts that materialise the join you would otherwise pay for in-memory:

| Instead of | Use | Why |
|---|---|---|
| `instructions` joined to `funcs` | `disasm_blocks` (per-function blocks) or `disasm_calls` (per-function call sites) | Both push `func_addr` |
| `xrefs` joined to `strings` | `string_refs` (`func_addr`, `func_name`, `string_value`, `string_addr`) | Pre-attributed |
| `xrefs` joined to `funcs` | `callgraph_edges`, `callers`, `callees` | Pre-attributed views remain simplest. A raw `xrefs`-to-`funcs` containment join is also bounded: `xrefs` is the outer point lookup and `funcs` is materialised once for that query. |
| `xrefs` for raw edges plus function context | `xref_index` (still scan, but already carries `src_func_addr` / `dst_func_addr`) | Saves the join |

## Materialisation scope

Virtual-table materialisation is strictly **query scoped**. A cursor may retain rows and indexes while one SQL statement executes—for example, the inner side of a correlated join—but closing that statement destroys them. No materialised analysis row survives into the next `/query`, REPL statement, or statement in a batch. The next statement always reads the live source again, so correctness does not depend on freshness tokens or invalidation bookkeeping.

| Function | Effect |
|---|---|
| `cache_stats()` | Compatibility/introspection surface; query-scoped materialisation is not retained between statements. |
| `cache_invalidate('<table>')` | Compatibility no-op for query-scoped tables. |
| `cache_invalidate_all()` | Compatibility no-op for query-scoped tables. |
| `refresh_database()` | Explicitly asks the source to reload; it is not required for ordinary read freshness. |

Practical implication: every statement starts fresh. Use `refresh_database()` only when the source itself needs an explicit reload, not to manage SQL row caches.

## Worked timing example

```sql
-- Single function (cheap, pushed):
SELECT length(text) FROM pseudocode WHERE func_addr = 0x401000;
-- typical: well under a second

-- Five functions (still pushed, linear in count):
SELECT COUNT(*) FROM pseudocode
WHERE func_addr IN (SELECT addr FROM funcs ORDER BY size DESC LIMIT 5);
-- typical: a few seconds

-- Whole program (anti-pattern, do not run):
-- SELECT COUNT(*) FROM pseudocode;
-- cost: per-function decompile time × number_of_funcs (minutes for thousands of functions)
```
