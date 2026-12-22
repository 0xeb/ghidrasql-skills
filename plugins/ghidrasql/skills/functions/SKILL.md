---
name: functions
description: "Reference ghidrasql SQL functions and choose the right helper for a task."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

# Functions

## Trigger Intents

Use this skill when the user asks:
- what SQL function exists for a task
- whether a helper function is better than a table write
- how to save, parse declarations, edit decompiler locals, or manage source lifecycle

Route to:
- `decompiler` for pseudocode and decompiler-table workflows
- `types` for `parse_decls()` and signature-related work
- `annotations` for full mutation loops
- `grep` for full-text search functions (`search_*`)
- `look` for `get_ui_context_json()` live Ghidra GUI inspection
- `deep-links` for `ghidra_open_link(uri)` and `ghidrasql://` link generation

## Catalog (23 functions)

ghidrasql registers **23 distinct names, 24 entries** (`search_snippet` registers at arity 2 *and* 3). 20 are general-purpose helpers; 3 are cache-control helpers.

There is **no** `shutdown(...)` function — set the exit policy at launch via `--shutdown` and trigger the stop with `POST /shutdown`. There is deliberately no redundant `decompile(...)` SQL helper: an exact-address lookup on `pseudocode` is the pushdown operation. Use `SELECT text FROM pseudocode WHERE func_addr = ... AND completed = 1 AND is_fallback = 0`; use `refresh_database()` only when the underlying source needs an explicit reload.

### Decompiler

```sql
SELECT text FROM pseudocode WHERE func_addr = 0x401000;      -- full pseudocode text
SELECT rename_local(0x401000, '<local_id>', 'buffer');       -- == UPDATE decomp_lvars SET name
SELECT set_local_type(0x401000, '<local_id>', 'char *');     -- == UPDATE decomp_lvars SET type
```

### Type import

```sql
SELECT parse_decls('typedef struct { int x; int y; } Point;');
```

### Search (full-text on tokens / strings / metadata)

```sql
-- (haystack, query) are the two text arguments; these examples use literals so
-- they run as-is — swap in a column (e.g. a `strings.value`) for real searches.
SELECT normalize_text('SomeMixed_Case');                          -- canonical form
SELECT search_match('the quick brown fox', 'quick fox');          -- 0/1 — every term matches
SELECT search_score('the quick brown fox', 'quick fox');          -- relevance score
SELECT search_snippet('the quick brown fox', 'fox');              -- snippet, default radius
SELECT search_snippet('the quick brown fox', 'fox', 10);          -- snippet, custom radius
SELECT search_rank('strings', 'the quick brown fox', 'fox');      -- domain-weighted rank
```

### Type analysis (declaration introspection)

```sql
SELECT type_family('struct foo { int x; }');                 -- aggregate|enum|alias|...
SELECT type_is_pointer('char *');                            -- 0/1
SELECT type_strip_cv('const volatile int *');                -- strips const/volatile
```

### Formatting / housekeeping

```sql
SELECT hex(0x401000);                                        -- '0x401000'
SELECT program_revision();                                   -- Ghidra native modification number
SELECT string_count();                                       -- live string-table size
SELECT rebuild_strings();                                    -- refresh string table
```

### Persistence and lifecycle

```sql
SELECT save_database();                                      -- optional explicit checkpoint
SELECT discard_changes();                                    -- roll back pending mutations
SELECT refresh_database();                                   -- explicitly reload the source
```

### Live GUI context and deep links

```sql
SELECT get_ui_context_json();                                -- GUI snapshot JSON ({available:false} in headless)
```

```sql
-- Navigate a connected GUI (in headless mode, enable the gate first only when asked):
UPDATE runtime_settings SET value = '1' WHERE key = 'enable_deep_link_navigation';
SELECT ghidra_open_link(dl.uri) FROM deep_links dl
WHERE dl.resource = 'functions' AND dl.addr = 0x401000 AND dl.valid = 1;
```

### Compatibility cache helpers

Table materialisation is query scoped and cannot survive a statement. These names remain for compatibility and diagnostics; they are not needed for freshness:

```sql
SELECT cache_stats();                                        -- compatibility/introspection JSON
SELECT cache_invalidate('pseudocode');                       -- compatibility no-op for query-scoped tables
SELECT cache_invalidate_all();                               -- compatibility no-op for query-scoped tables
```

## When to Prefer Functions Over Direct Table Writes

- Use `rename_local()` / `set_local_type()` when a function-shaped
  call is clearer than `UPDATE decomp_lvars`.
- Use `parse_decls()` for any C declaration import — it goes through
  Ghidra's CParser and avoids per-row INSERTs.
- Use `save_database()` when a periodic checkpoint is useful; it is callable at
  any point in interactive or headless operation. Do not flush after every
  mutation. Normal managed shutdown saves once by default.

## Critical Rules

- Function helpers do not replace the need to verify affected rows or
  pseudocode after mutation.
- Normal managed shutdown persists the live project by default. Discard, none,
  and read-only are explicit opt-outs. GhidraSQL never invokes a checkpoint from
  a mutation path; `save_database()` is operator-requested only.
- Function-scope discipline still applies to decompiler-backed tables
  (`pseudocode`, `decomp_lvars`, `decomp_tokens`) even when you went
  through a helper function. Use `func_addr`; exact `func_name` is also
  pushed down for `pseudocode` and `decomp_lvars` reads.

## Additional Resources

- Function families and examples: [references/sql-functions.md](references/sql-functions.md)
