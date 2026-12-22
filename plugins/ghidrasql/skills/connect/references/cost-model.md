# Cost Model

How ghidrasql's hot tables actually behave under filters. The headline distinction:

- **Pushdown** — the filter narrows a source read. Additional attribution work can still enumerate a catalog; a bounded result does not prove bounded total source work.
- **Post-filter scan** — the cache builder fetches every row, then SQLite filters the result. The filter narrows what you *see*, not what ghidrasql *does*. Expensive on large surfaces.

The numbers below are order-of-magnitude expectations, not benchmarks. Measure a scoped query on the binary in front of you; whole-table counts are diagnostic scans, not a connection preflight.

## Per-table behaviour

| Surface | Predicate | Pushdown? | Reality |
|---|---|---|---|
| `funcs` | exact `WHERE addr = X` | **Yes** | Live exact-entry lookup. Name filters, sorting and `LIMIT` alone still enumerate functions. |
| `pseudocode`, `decomp_lvars` | `WHERE func_addr = X` or exact `WHERE func_name = 'name'` | **Yes, for decompilation** | Address lookup selects one function. Exact-name lookup first enumerates functions, then decompiles matching names; collisions can return multiple functions. Without a scoped predicate, decompiles every function. |
| `decomp_tokens`, `decomp_comments` | `WHERE func_addr = X` | **Yes** | Per-function lazy decompile RPC. Sub-second per function is typical. Without `func_addr`, decompiles every function — minutes for a non-trivial binary. |
| `blocks`, `cfg_edges` | `WHERE func_addr = X` | **Yes** | Per-function CFG build. Cheap. |
| `instructions` | exact `WHERE addr = X`, bounded `addr` range, or `WHERE func_addr = X` | **Yes, for instruction rows** | Narrows instruction reads, but always enumerates the full function catalog for attribution, even when `func_addr` is not selected. A whole function/window is read before `LIMIT` applies. An unscoped or mnemonic-only read also enumerates instructions. |
| `instruction_operands` | exact `WHERE addr = X` / `WHERE func_addr = X` | **Yes, for operand rows** | Narrows operand reads, but always enumerates the full function catalog for attribution, regardless of selected columns or `LIMIT`. Address ranges and unscoped reads enumerate all operands. |
| `xrefs` | `WHERE from_addr = X` or `to_addr = X` | **Yes** | Exact source-side reference lookup. `IN (...)` is driven as repeated bounded point lookups. |
| `xref_index` | `WHERE src_func_addr = X` | **Yes, for references** | Reads only references from that function's body, plus the function catalog for destination attribution. |
| `xref_index` | `WHERE dst_func_addr = X` | **No (post-filter scan)** | Destination-function attribution alone still scans all references. |
| `string_refs` | `WHERE func_addr = X` | **Yes, for references** | Native table: reads that function's body references, the string catalog, and one function record. A string-value pattern alone scans program-wide references. |
| `data_items` | exact `addr = X` or bounded `addr` range | **Yes** | Native defined-data iterator restricted to the address window; name/type predicates alone enumerate all defined data. `LIMIT` alone does not bound source enumeration. |
| `leaf_funcs` | unscoped or size/name filters | Native listing | Enumerates functions and their outgoing call references without decompilation. `ctree_v_leaf_funcs` and `disasm_v_leaf_funcs` both alias this table; `LIMIT` does not bound its source enumeration. |
| `call_edges`, `callgraph_edges` | exact `WHERE src_func_addr = X`, `dst_func_addr = X`, `dst_addr = X`, or `call_site = X`; `call_site IN (...)` | **Yes** | Function-address predicates use one function-scoped xref RPC. Each exact call site resolves its containing function and reads only that function's xrefs; SQLite drives one exact lookup per `IN` value. `dst_addr = X` is bounded too, via an incoming-reference lookup on the raw address — it is the only key for calls to imports, PLT/thunk stubs and unresolved indirect targets, whose `dst_func_addr` is `0`. Edge records already carry both function names; no `funcs`/`names` join is needed. Range/non-key predicates and unscoped reads scan the full call graph. |
| `callers`, `callees` | exact `WHERE func_addr = X` | **Yes** | Both are `UNION ALL` views over `callgraph_edges`, and **both arms** are bounded: `callees` keys on `src_func_addr` in each arm; `callers` keys on `dst_func_addr` for resolved targets and `dst_addr` for unresolved ones. Before the `dst_addr` filter existed, `callers WHERE func_addr = X` bounded only the resolved arm and scanned the whole call graph for the other. |
| `bytes` | `addr = X` or range (`BETWEEN` / `>=` / `<=`) | **Yes, for byte values** | Byte values are paged, but initialization materializes the full function catalog and window attribution items, even for a point or `LIMIT 1`. An unconstrained window initializes image-wide attribution. Total memory/work is not bounded by the byte page alone. |
| `byte_search` | required `pattern`, optional address bounds / `max_results` / SQL `LIMIT` | **Yes (lazy pages)** | Reads at most 32 Ki candidate starts per RPC plus pattern overlap. Address bounds narrow the scan; `max_results` and SQL `LIMIT` stop later pages. Large blocks are never read in one allocation. |
| `comments` | exact `addr = X` | **Yes** | Point lookup uses a bounded source RPC. A range or unscoped query still scans all comment addresses and transfers the full comment surface before SQL filtering. The host uses one comment-address iterator. |

## Recommendation: prefer narrow entry-point views

Instruction and operand function attribution currently uses numeric function
extents, not a complete native address-set representation of discontiguous or
shared bodies. Do not treat those extents as proof of native body membership.
An exact address selector through `funcs` avoids a function inventory; existing
name predicates do not provide a cold bounded name lookup.

For function-scoped questions, these entry points avoid rebuilding attribution joins:

| Instead of | Use | Why |
|---|---|---|
| `instructions` joined to `funcs` | `disasm_blocks` (per-function blocks) or `disasm_calls` (per-function call sites) | Both push `func_addr` |
| `xrefs` joined to `strings` | `string_refs` (`func_addr`, `func_name`, `string_value`, `string_addr`) | Pre-attributed |
| `xrefs` joined to `funcs` | `callgraph_edges`, `callers`, `callees` | Pre-attributed views remain simplest. A raw `xrefs`-to-`funcs` containment join is also bounded: `xrefs` is the outer point lookup and `funcs` is materialised once for that query. |
| `xrefs` for raw edges plus function context | `xref_index WHERE src_func_addr = X` | Bounds outgoing references to one function body and supplies destination attribution; `dst_func_addr` alone still scans |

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
