# Data Surfaces

## strings

| Column | Type | Notes |
|---|---|---|
| `addr` | int | String start addr |
| `length` | int | Length in characters (not bytes for unicode) |
| `type` | text | Ghidra string-type label — discover via `SELECT DISTINCT type FROM strings;` |
| `type_name` | text | Encoding class: `ascii` / `utf16` / `utf32` |
| `width` | int | Character width in bytes (1 / 2 / 4, from the encoding class) |
| `width_name` | text | Character width label (`1-byte` / `2-byte` / `4-byte`) |
| `layout` | int | String layout code (currently always `0`) |
| `layout_name` | text | String layout label (currently always `linear`) |
| `encoding` | text | Encoding label — discover via `SELECT DISTINCT encoding FROM strings;` |
| `content` | text | Decoded string text |

Helpers:

```sql
-- Search by content (case-insensitive LIKE)
SELECT printf('0x%X', addr) AS addr, content
FROM strings
WHERE content LIKE '%CryptAcquireContext%'
LIMIT 20;

-- Strings used by a specific function (via native string_refs table)
SELECT s.string_value
FROM string_refs s
WHERE s.func_addr = 0x401000;

-- Hottest strings (most-referenced)
SELECT * FROM string_hotspots ORDER BY ref_count DESC LIMIT 20;
```

## data_items

| Column | Type | Writable? | Notes |
|---|---|---|---|
| `addr` | int | – (key) | |
| `name` | text | UPDATE | Symbol name at this address |
| `data_type` | text | UPDATE | Ghidra type string — discover via `SELECT DISTINCT data_type FROM data_items;` |
| `size` | int | – | Byte size of the typed cell |
| `value_repr` | text | – | Human-readable rendering (e.g. `"hello"`, `0x12345678`) |
| `segment_name` | text | – | Containing segment name |
| `is_string` | int | – | 1 if Ghidra classifies this as a string |
| `is_initialized` | int | – | Expected to reflect whether the underlying segment is initialised. Verify live before relying on it — some backends always report `1`. |

INSERT/DELETE supported. Use `apply_type_data` view for compositional INSERT-as-type-application:

```sql
INSERT INTO apply_type_data (addr, type_name) VALUES (0x404000, 'IMAGE_DOS_HEADER');
```

## bytes

Surfaces **every mapped byte** — instruction, string, defined-data, initialized
filler, and uninitialized-block bytes. For an uninitialized byte `value` is
**NULL** and `is_initialized = 0` (the "byte is unknown" state, distinct from an
initialized 0). `WHERE is_initialized = 1` reproduces the initialized-only view.

| Column | Type | Writable? | Notes |
|---|---|---|---|
| `addr` | int | – (key) | |
| `value` | int | UPDATE (single-byte patch) | **NULL** when `is_initialized = 0` |
| `segment_name` | text | – | |
| `func_addr` | int | – | Containing function (NULL outside funcs) |
| `source_kind` | text | – | `instruction` / `string` / `data` / `raw` (initialized filler) / `uninitialized` |
| `item_addr` | int | – | Containing item start (own addr for raw/uninitialized) |
| `item_offset` | int | – | Offset within the containing item |
| `is_printable` | int | – | 1 if `value` is printable ASCII; 0 when uninitialized |
| `ascii` | text | – | Single-character string when printable; empty when uninitialized |
| `is_initialized` | int | – | 1 = mapped initialized (known value); 0 = mapped uninitialized (value NULL) |

`bytes` is a **streaming windowed generator** — a point (`addr =`) or
range predicate streams only the requested window (no image materialisation);
an unconstrained scan streams every mapped byte in bounded memory but still
visits the whole image, so keep `addr` constraints for speed. A patch to a byte
with `is_initialized = 0` is rejected (no backing storage). For byte patching,
see the `debugger` skill.

## memory_blocks

The live, **writable** memory map (issue #42). The `segments` table and the
`memory_layout` view expose the same map and are writable the same way — pick
whichever columns you need to read; writes behave identically.

| Column | Type | Writable? | Notes |
|---|---|---|---|
| `start_addr` | int | UPDATE (rebase/move block) | UPDATE moves the block to a new base (Ghidra `moveBlock`) |
| `end_addr` | int | – | `start_addr + size` |
| `name` | text | – (set on INSERT) | Block name |
| `class` | text | – | `"INITIALIZED"`, `"OVERLAY"`, `"BIT_MAPPED"`, etc. (verify via `SELECT DISTINCT class`) |
| `perm` | int | – (set on INSERT) | Composite permission bits (R=4, W=2, X=1) |
| `bitness` | int | – | 16/32/64 |
| `size` | int | – | `end_addr - start_addr` |
| `is_read`, `is_write`, `is_exec` | int | – | Decomposed permission bits |

**Write support:**

- **INSERT** creates a new (uninitialized) block — e.g. an SRAM region on a
  firmware image. Required: `start_addr`, `end_addr` (must satisfy
  `start_addr < end_addr`); optional `name`, `perm` (defaults to `6` = RW).
- **UPDATE `start_addr`** rebases (moves) the block; `end_addr` follows the size.
- **DELETE** removes the block (matched by `start_addr`).

```sql
-- Add an uninitialized SRAM region, rebase .text, then drop the SRAM region.
INSERT INTO memory_blocks (start_addr, end_addr, name, perm)
  VALUES (0x20000000, 0x20005000, 'SRAM', 6);
UPDATE memory_blocks SET start_addr = 0x08000000 WHERE name = '.text';  -- rebase
DELETE FROM memory_blocks WHERE name = 'SRAM';
```

Writes remain in the live Ghidra project until a checkpoint or shutdown.
Normal managed shutdown saves once by default; `SELECT save_database();` is an
optional periodic checkpoint. The identical operations work against `segments`
(same required/writable columns).

## relocations

| Column | Type | Notes |
|---|---|---|
| `addr` | int | Where the reloc fires |
| `target_addr` | int | Target address (may be 0 for unresolved) |
| `reloc_type` | text | Ghidra reloc type label |
| `width` | int | Bytes affected |
| `symbol_name` | text | Associated symbol if any |

The `relocation_map` view enriches this with module / segment context.

## memory_hexdump

Returns a one-row dump per requested address (block layout + bytes formatted as hex/ASCII columns):

```sql
SELECT * FROM memory_hexdump WHERE addr = 0x403000;
```

Related composition views:

- `memory_layout` — high-level block layout
- `memory_byte_detail` — per-byte detail with item attribution
- `memory_byte_items` — group bytes by their containing data item
- `typed_data_items` — `data_items` filtered to typed entries

## Stripped / packed PE fallback

If `SELECT COUNT(*) FROM imports;` returns 0 (the binary is stripped/packed/unusual), Ghidra often surfaces IAT entries as `data_items` named `PTR_<API>_<address>`. Use them as proxy import rows:

```sql
SELECT printf('0x%X', addr) AS addr, name
FROM data_items
WHERE name LIKE 'PTR_%'
ORDER BY name;
```

When this fallback is needed, you'll see `imports = 0` rows but a non-trivial count of `data_items` matching `name LIKE 'PTR_%'`.
