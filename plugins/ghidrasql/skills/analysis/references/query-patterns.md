# Query Patterns

## Bounded Raw References

```sql
SELECT * FROM xrefs WHERE from_addr = 0x401030;
SELECT * FROM xrefs WHERE to_addr = 0x401030;
SELECT from_addr, to_addr, kind, dst_func_addr
FROM xref_index WHERE src_func_addr = 0x401030;
```

The raw point lookups are bounded. `xref_index.src_func_addr` reads references
from one function body and the function catalog for attribution;
`xref_index.dst_func_addr` alone still scans all references.

## Orphan Functions

```sql
SELECT f.name, printf('0x%X', f.addr) AS addr
FROM funcs f
LEFT JOIN callers c ON c.func_addr = f.addr
WHERE c.func_addr IS NULL
ORDER BY f.size DESC
LIMIT 20;
```

## Bridge Functions

```sql
WITH caller_counts AS (
  SELECT func_addr, COUNT(*) AS caller_cnt
  FROM callers
  GROUP BY func_addr
),
callee_counts AS (
  SELECT func_addr, COUNT(DISTINCT callee_addr) AS callee_cnt
  FROM callees
  GROUP BY func_addr
)
SELECT f.name,
       printf('0x%X', f.addr) AS addr,
       COALESCE(cr.caller_cnt, 0) AS caller_cnt,
       COALESCE(ce.callee_cnt, 0) AS callee_cnt
FROM funcs f
LEFT JOIN caller_counts cr ON cr.func_addr = f.addr
LEFT JOIN callee_counts ce ON ce.func_addr = f.addr
ORDER BY caller_cnt + callee_cnt DESC
LIMIT 20;
```

## Imports by Fan-In

A call through an import targets the import's slot, `imports.addr`, as
`dst_addr` (`dst_func_addr` is 0: an import is in no function of the program).

```sql
SELECT dst_func_name AS import_name, COUNT(DISTINCT src_func_addr) AS callers
FROM callgraph_edges
WHERE dst_addr IN (SELECT addr FROM imports WHERE addr != 0)
GROUP BY dst_func_name
ORDER BY callers DESC
LIMIT 20;
```

If `imports` is empty (some PE binaries — packed, stripped, or unusually
crafted — Ghidra exposes IAT slots as `data_items` named `PTR_<API>_<address>`),
fan-in over those instead:

```sql
SELECT d.name AS import_name, COUNT(DISTINCT ce.src_func_addr) AS callers
FROM data_items d
JOIN callgraph_edges ce ON ce.dst_addr = d.addr
WHERE d.name LIKE 'PTR_%'
GROUP BY d.name
ORDER BY callers DESC
LIMIT 20;
```

## Recursive Callers

```sql
WITH RECURSIVE callers_cte(func_addr, depth, path) AS (
  SELECT caller_func_addr, 1, printf('%lld', caller_func_addr)
  FROM callers
  WHERE func_addr = 0x401060

  UNION ALL

  SELECT c.caller_func_addr,
         callers_cte.depth + 1,
         callers_cte.path || '>' || printf('%lld', c.caller_func_addr)
  FROM callers c
  JOIN callers_cte ON c.func_addr = callers_cte.func_addr
  WHERE callers_cte.depth < 5
    AND instr(callers_cte.path, printf('%lld', c.caller_func_addr)) = 0
)
SELECT printf('0x%X', func_addr) AS func_addr,
       MIN(depth) AS distance
FROM callers_cte
GROUP BY func_addr
ORDER BY distance, func_addr;
```

## Call Hierarchy

```sql
WITH RECURSIVE call_hierarchy(func_addr, depth, path) AS (
  SELECT 0x401030,
         0,
         printf('%lld', 0x401030)

  UNION ALL

  SELECT c.dst_func_addr,
         ch.depth + 1,
         ch.path || '>' || printf('%lld', c.dst_func_addr)
  FROM call_hierarchy ch
  JOIN callgraph_edges c ON c.src_func_addr = ch.func_addr
  WHERE ch.depth < 5
    AND instr(ch.path, printf('%lld', c.dst_func_addr)) = 0
)
SELECT printf('0x%X', h.func_addr) AS func_addr,
       COALESCE(f.name, printf('sub_%X', h.func_addr)) AS func_name,
       h.depth
FROM call_hierarchy h
LEFT JOIN funcs f ON f.addr = h.func_addr
ORDER BY h.depth, h.func_addr;
```

## Path Between Functions

```sql
WITH RECURSIVE path(root_func, current_func, depth, path) AS (
  SELECT src_func_addr,
         dst_func_addr,
         1,
         printf('%lld>%lld', src_func_addr, dst_func_addr)
  FROM callgraph_edges
  WHERE src_func_addr = 0x401030

  UNION ALL

  SELECT path.root_func,
         c.dst_func_addr,
         path.depth + 1,
         path.path || '>' || printf('%lld', c.dst_func_addr)
  FROM path
  JOIN callgraph_edges c ON c.src_func_addr = path.current_func
  WHERE path.depth < 6
    AND instr(path.path, printf('%lld', c.dst_func_addr)) = 0
)
SELECT printf('0x%X', current_func) AS func_addr,
       depth,
       path
FROM path
WHERE current_func = 0x401060
ORDER BY depth;
```

## Xref Neighborhood

```sql
WITH neighborhood AS (
  SELECT *
  FROM xref_index
  WHERE src_func_addr = 0x401030

  UNION

  SELECT *
  FROM xref_index
  WHERE dst_func_addr = 0x401030
)
SELECT printf('0x%X', from_addr) AS from_addr,
       printf('0x%X', to_addr) AS to_addr,
       kind,
       printf('0x%X', src_func_addr) AS src_func_addr,
       printf('0x%X', dst_func_addr) AS dst_func_addr
FROM neighborhood
ORDER BY from_addr, to_addr;
```

## String and Import Traversal

```sql
SELECT sr.func_name,
       printf('0x%X', sr.func_addr) AS func_addr,
       sr.string_value,
       ce.dst_func_name AS downstream_callee
FROM string_refs sr
LEFT JOIN callgraph_edges ce ON ce.src_func_addr = sr.func_addr
WHERE sr.string_value LIKE '%error%'
ORDER BY sr.func_addr, downstream_callee
LIMIT 30;
```

## Performance Notes

- Prefer `callgraph_edges`, `callers`, `callees`, and `xref_index` over manual range joins on `funcs`.
- Keep recursive CTEs bounded and carry a visited-path guard to avoid graph explosions.
- Use `xref_index` when the query needs `src_func_addr` or `dst_func_addr`; it is the pre-attributed xref surface.
- Aggregate in a CTE and join once instead of using correlated `COUNT(*)` subqueries per function.
- Filter `pseudocode`, `decomp_lvars`, and `decomp_tokens` before joining graph results into decompiler-heavy queries. Use `func_addr`; exact `func_name` is also pushed down for `pseudocode` and `decomp_lvars`.


The read-only `function_facts` point table exposes `source_context_json` and
`report_json`, with one required hidden TEXT `_request_json`. Schema presence
does not establish readiness: the SQL feature `functions.facts.forward.v1` is
currently withheld pending producer/consumer qualification. Clients must require
that feature before dispatch and retain an original qualified entry, full Source
and native context; they must not invent a space or refresh a failed request.
The native read capability `functions.facts.scalar.v1` is separate from SQL readiness
and any writer capability. It covers the qualified scalar profile, including
read-only programs, rather than arbitrary frame or signature layouts.

The statement-owned public `functions.facts.forward.v1` extension carries bounded
CBOR/base64 observations bound to the exact request bytes. A statement admits at
most one originating Source read; additional filters fail before another read.
Retain SQL completion/errors separately from SDK diagnostics. The SDK entry marker
does not certify an RPC or native execution. Missing/incomplete evidence prevents
a successful facts snapshot; SQL failure never means that the SDK was not entered.
Source fences are optimistic observations, not one atomic native snapshot. The
table has no INSERT, UPDATE, DELETE or automatic mutation surface.
