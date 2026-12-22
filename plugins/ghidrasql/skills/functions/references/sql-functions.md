# SQL Functions

Complete catalog. **23 distinct names, 24 registrations** (`search_snippet` registers at arity 2 *and* 3 sharing one name).

Verify live with:

```sql
SELECT name, narg FROM pragma_function_list
WHERE name IN ('rename_local','set_local_type','parse_decls',
               'cache_stats','cache_invalidate','cache_invalidate_all',
               'save_database','discard_changes','refresh_database',
               'program_revision','rebuild_strings','string_count','hex',
               'normalize_text','search_match','search_score','search_snippet',
               'search_rank','type_family','type_is_pointer','type_strip_cv',
               'get_ui_context_json','ghidra_open_link')
ORDER BY name, narg;
```

## Decompiler Variable Mutation

- `rename_local(func_addr, local_id, new_name)` — rename via direct RPC. Equivalent to `UPDATE decomp_lvars SET name = ... WHERE func_addr = ... AND local_id = ...`. Returns 1; a failure is a SQL error carrying `[code]: message` (`[not_found]` for an unknown `local_id`).
- `set_local_type(func_addr, local_id, new_type)` — same shape, type edit.

## Pseudocode

`pseudocode` is the full-function decompiler table. Use `func_addr` for deterministic reads; exact `func_name = ...` is also pushed down. For a strict native result, require `completed = 1 AND is_fallback = 0` and inspect `error_message` otherwise. On success, `text` is the unchanged Ghidra `getC()` string. `decomp_lvars` has the same exact `func_name` pushdown for name-scoped local discovery.

`pseudocode` rows live only for the current SQL statement. A following statement, including one inside a batch, reads/decompiles fresh:

```sql
SELECT text FROM pseudocode WHERE func_addr = 0x401000;
```

## Type Import

- `parse_decls(source_text)` — runs C declarations through Ghidra's CParser. Standard C only; no preprocessor or `#include`. Ghidra's CParser does **not** provide `<stdint.h>`, so `int8_t`/`uint32_t`/`uint64_t` and friends are not predefined: declare the widths you need (`typedef unsigned int uint32_t;`) or use the built-in types directly. Returns `count_of_newly_created_types` (0 if everything already existed); text that does not parse is a SQL error carrying `[parse_error]: <reason>`. Verify by re-reading `types`.

## Search / Full-text

- `normalize_text(text)` — squashes whitespace, lowercases, strips non-alphanumeric. Same routine the search index uses.
- `search_match(haystack, query)` — `1` if every term in `query` appears in `haystack` after normalization, else `0`.
- `search_score(haystack, query)` — term-frequency relevance score.
- `search_snippet(text, query)` — context window around the first match. Default radius 48.
- `search_snippet(text, query, radius)` — same with explicit radius.
- `search_rank(domain, text, query)` — domain-weighted rank.

## Type Analysis

- `type_family(decl)` — classifier returning exactly one of these 10 strings:
  ```
  aggregate | enum | alias | function | pointer | boolean
  floating  | integral | void | unknown
  ```
- `type_is_pointer(decl)` — `0`/`1`.
- `type_strip_cv(decl)` — removes `const` / `volatile` / `restrict` / `mutable`, preserves `*` and `&`.

## Formatting / Housekeeping

- `hex(value)` — `"0x"`-prefixed uppercase hex string for an int64. Note: SQLite ships its own `hex()` (returns lowercase BLOB hex). ghidrasql overrides for int64 inputs; verify with `SELECT hex(0x401000)` returning `"0x401000"`.
- `program_revision()` — Ghidra's native modification number for live sources. Matches `SELECT value FROM binary WHERE key = 'revision'`.
- `string_count()` — live count of detected strings.
- `rebuild_strings()` — refresh string-table cache and return new count.

## Source and Lifecycle

- `save_database()` — voluntary checkpoint for pending mutations, callable at
  any point in an interactive or headless session. Returns `1` on success.
  Normal managed shutdown saves once by default. If a reported success does not
  survive shutdown/reopen, that is a persistence bug: preserve the project/logs
  and fix the save path rather than treating re-application as normal workflow.
- `discard_changes()` — roll back pending mutations. Returns `1`.
- `refresh_database()` — explicitly reload the source. Returns `1`.

## Live GUI Context and Deep Links

- `get_ui_context_json()` — captures the active Ghidra GUI context (`available`, `capture`, `focused_widget`, `panes`, `program`, `code_context`, `selection`, `highlight`). Returns a stable `{"available":false,...}` envelope in headless/offline runtimes (never NULL or an error). See the `look` skill.
- `ghidra_open_link(uri)` — validates and navigates a `ghidrasql://` URI via `UiService/NavigateUi`. Calls the connected GUI directly when GUI-attached; in headless/CLI sessions requires `UPDATE runtime_settings SET value='1' WHERE key='enable_deep_link_navigation'` before steering a matching live GUI instance. See the `deep-links` skill.

## Compatibility Cache Helpers

These three are real SQL functions — `pragma_function_list` shows them.

- `cache_stats()` — returns compatibility/introspection JSON.
- `cache_invalidate('<table>')` — compatibility no-op for query-scoped tables. Returns `0`/`1` according to whether the table name exists.
- `cache_invalidate_all()` — compatibility no-op for query-scoped tables. Returns `1`.

Materialisation is strictly **query scoped**. It is destroyed at statement close, including between statements in a batch, so ordinary workflows never need these functions for freshness.

Worked example inside a batch (`-f`):

```sql
SELECT set_local_type(0x401000, '<local_id>', 'char *');   -- write
SELECT local_id, name, type FROM decomp_lvars         -- fresh read
WHERE func_addr = 0x401000;
```

Name-scoped local reads are also pushed down:

```sql
SELECT func_addr, local_id, name, type FROM decomp_lvars
WHERE func_name = 'main';
```

## Notes

- Successful `parse_decls()`, `rename_local()`, `set_local_type()`, and writable
  table operations update the live project. Normal managed shutdown persists
  them once by default; `save_database()` is an optional periodic checkpoint.
  Discard, none, and read-only behavior must be selected explicitly.
- `parse_decls()`, `rename_local()`, and `set_local_type()` go through the Ghidra type system/decompiler. A later SQL statement reads fresh without explicit invalidation.
- There is **no `shutdown(...)` SQL function**. Stop the server with `POST /shutdown`; the launch-time `--shutdown save|discard|none` policy decides what happens to the project on exit in managed mode (in proxy mode the upstream host is untouched).
