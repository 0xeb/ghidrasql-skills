# Write Workflow

## Minimal Safe Sequence

```sql
-- Read first: resolve exact write coordinates
SELECT text FROM pseudocode WHERE func_addr = 0x4011F0;
SELECT local_id, name, type FROM decomp_lvars WHERE func_addr = 0x4011F0;
SELECT func_addr, local_id, name, type FROM decomp_lvars WHERE func_name = 'main';
SELECT ordinal, param_name, param_type FROM function_params WHERE func_addr = 0x4011F0;
```

Use name-scoped `decomp_lvars` reads only to discover candidates; every local write still needs the resolved `func_addr` and exact `local_id`.

Batch the writes:

```sql
UPDATE funcs SET name = 'parseConfig' WHERE addr = 0x4011F0;
UPDATE funcs SET prototype = 'bool parseConfig(const char *path, void *out)' WHERE addr = 0x4011F0;
UPDATE function_params SET param_name = 'path' WHERE func_addr = 0x4011F0 AND ordinal = 0;
SELECT rename_local(0x4011F0, '<local_id>', 'configFile');
INSERT INTO comments (addr, comment, source) VALUES (0x4011F0, 'Parses config file.', 'plate');
```

Verify in the live project. The second statement is an optional,
operator-requested checkpoint; no write invokes it automatically:

```sql
SELECT text FROM pseudocode WHERE func_addr = 0x4011F0;
SELECT save_database();
```

## Apply-type Views (INSERT-only)

Three view-shaped helpers for type application. All use INSTEAD OF INSERT triggers:

| View | Required columns | What it does |
|---|---|---|
| `apply_type_data` | `addr`, `type_name` | `UPDATE data_items SET data_type = type_name WHERE addr = ...` |
| `apply_type_param` | `func_addr`, `ordinal`, `type_name` | `UPDATE function_params SET param_type = type_name WHERE func_addr = ... AND ordinal = ...` |
| `apply_type_local` | `func_addr`, `local_id`, `type_name` | Calls `set_local_type(func_addr, local_id, type_name)` |

```sql
INSERT INTO apply_type_data  (addr, type_name)              VALUES (0x404000, 'IMAGE_DOS_HEADER');
INSERT INTO apply_type_param (func_addr, ordinal, type_name)   VALUES (0x4011F0, 0, 'const char *');
INSERT INTO apply_type_local (func_addr, local_id, type_name)  VALUES (0x4011F0, '<local_id>', 'FILE *');
```

Each `INSERT` aborts (RAISE) if a required column is missing. UPDATE/DELETE on these views is not implemented.

## Function Tags

Two-table model: `function_tags` is the catalog, `function_tag_mappings` is the join.

```sql
-- 1. Create the tag (idempotent if it already exists)
INSERT OR IGNORE INTO function_tags (name, comment) VALUES ('reviewed', 'manually reviewed');

-- 2. Map a function to the tag
INSERT INTO function_tag_mappings (func_addr, tag_name) VALUES (0x4011F0, 'reviewed');

-- 3. Find every reviewed function
SELECT f.name, printf('0x%X', f.addr) AS addr
FROM funcs f
JOIN function_tag_mappings m ON m.func_addr = f.addr
WHERE m.tag_name = 'reviewed';

-- 4. Delete a tag (cascades through every mapping)
DELETE FROM function_tags WHERE name = 'reviewed';
```

Suggested tag-naming convention for cross-session progress tracking (used by the `re-source` skill):

- `progress:reviewed`
- `progress:typed`
- `progress:annotated`
- `recovered:struct:Foo`
- `crypto`, `network`, `parser`, `state-machine` (analytical buckets)

## All Writable Tables Outside the Type System

- `funcs` (UPDATE name, prototype)
- `names` (INSERT/UPDATE name/DELETE)
- `comments` (INSERT/UPDATE/DELETE; columns: addr, comment, repeatable, source)
- `decomp_comments` (INSERT/UPDATE/DELETE; columns: func_addr, addr, comment, source)
- `data_items` (INSERT/UPDATE name+data_type/DELETE)
- `bookmarks` (INSERT/UPDATE/DELETE; columns: addr, type, category, comment)
- `decomp_lvars` (UPDATE name, type)
- `function_params` (UPDATE param_name, param_type)
- `signatures` (UPDATE name — function rows only — and prototype)
- `breakpoints` (INSERT/UPDATE enabled+type+size+condition+group/DELETE)
- `function_tags`, `function_tag_mappings`
- `bytes` (UPDATE value — single-byte patch; see the `debugger` skill)
- `segments`, `memory_blocks` (writable memory map — INSERT a region:
  `start_addr`, `end_addr` [, `name`, `perm`]; UPDATE `start_addr` rebases/moves
  the block; DELETE removes it. Both tables expose the same map. See the `data` skill.)
- `perf_benchmarks` (INSERT/DELETE; key: `bench_id`; rows remain in the live
  program until a checkpoint or shutdown; normal managed shutdown saves by
  default; INSERT requires a
  non-empty `bench_id` and upserts by it — re-inserting the same `bench_id` replaces
  the record; each DELETE by `bench_id` is one host-side RPC; `DELETE FROM
  perf_benchmarks` with no WHERE removes every row (one RPC per row))

Use exact row identifiers (`func_addr`, `local_id`, `ordinal`, `addr`, `tag_name`) from a read query before mutating. Never guess them.

## Session End

Optionally checkpoint, then stop the server. There is no SQL `shutdown(...)` —
set the exit policy at launch (`--shutdown save|discard|none`, default `save`)
and trigger the actual stop via HTTP:

```bash
curl -X POST http://127.0.0.1:8081/shutdown
```

Wait for `java.exe` to fully exit before reusing the project directory. Force-killing leaves orphaned `*.lock` / `*.lock~` files behind.

Guarded NoReturn forwarding is an explicit embedding profile, default off. Do not
infer it from annotation reads, native capability discovery or schema presence.
Only a prepared Source and both SQL forwarding/authority capabilities qualify
admission to the exact single bound control INSERT. Retain the original read,
qualified subject, ID, prior boolean, native Source and issued lifecycle token.
The result preserves originating native evidence separately from SQL/HTTP errors.
A lost response is uncertain; refresh/readback cannot repair that receipt or grant
retry authority. Native Source prepared dispatch and UI editing are not enabled.
