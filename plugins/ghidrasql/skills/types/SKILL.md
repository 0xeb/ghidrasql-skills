---
name: types
description: "Import, inspect, and apply Ghidra types through ghidrasql — structs, unions, enums, typedefs, and function signatures."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

# Types

## Trigger Intents

Use this skill when the user asks to:
- create or import structs, enums, unions, typedefs
- inspect type members or enum values
- apply a function signature or parameter type
- recover or refine data types

Route to:
- `annotations` for the broader rename/comment workflow that wraps a type apply
- `decompiler` to verify the effect in pseudocode
- `re-source` for iterative cross-function struct recovery

## Writable Type Surface

| Table | UPDATE columns | INSERT (required positional) | DELETE |
|---|---|---|---|
| `types` | `name` | `name`, `kind` (size, declaration optional) | yes |
| `type_members` | `member_name`, `member_type`, `comment` | `parent_type_id`, `member_name`, `member_type` | yes |
| `type_enums` | `name` | `name` (width default 4, is_signed default 0) | yes |
| `type_enum_members` | `name`, `value`, `comment` | `type_id`, `name`, `value` | yes |
| `type_unions` | `name` | `name` (size, declaration optional) | yes |
| `type_aliases` | `name`, `target_type` | `name`, `target_type` | yes |
| `signatures` | `name` (function rows only), `prototype` | – | – |
| `function_params` | `param_name`, `param_type` | – | – |

**Important:** UPDATE on `kind`, `size`, `declaration`, `width`, `is_signed`, `target_type.declaration`, etc. is **not implemented** — those columns are read-only post-INSERT. To change a struct's layout or kind, delete and re-create (or use `parse_decls()`).

INSERT-only views: `apply_type_data`, `apply_type_param`, `apply_type_local` — see [references/type-workflows.md](references/type-workflows.md).

## Do This First

Inspect the existing type surface:

```sql
SELECT name, kind, size
FROM types
ORDER BY name
LIMIT 50;
```

Discover the real `kind` values on this binary (don't hard-code — values come from Ghidra):

```sql
SELECT DISTINCT kind FROM types;
```

For new declarations, `parse_decls()`:

```sql
SELECT parse_decls('typedef struct { int flags; char tag[8]; } Session;');
```

Returns the count of newly created types (0 if everything already existed) or `-1` on parse error. Standard C only — no preprocessor, no `#include`. Verify by re-reading `types`.

## type_family() classifier

`type_family(decl)` returns exactly one of these 10 strings:

```
aggregate | enum | alias | function | pointer | boolean
floating  | integral | void | unknown
```

```sql
SELECT name, type_family(declaration) AS fam
FROM types
WHERE name LIKE '%Context%';
```

Two helpers built on the same logic:

- `type_is_pointer(decl)` returns `0`/`1`.
- `type_strip_cv(decl)` removes `const`/`volatile`/`restrict`/`mutable`, preserves `*` and `&`.

## Common Patterns

Apply a function signature (writes through `funcs.prototype`):

```sql
UPDATE funcs
SET prototype = 'int processCommand(Command *cmd, Result *out)'
WHERE addr = 0x401200;
```

If `__cdecl` (or any explicit calling-convention prefix) causes a vague `set_function_signature` error, drop it and retry. Calling-convention parsing in Ghidra can reject otherwise-valid prototypes.

Inspect struct members. The `type_members` table column is `parent_type_name` (and `parent_type_id`); the `types_members` view exposes a friendlier resolved alias `type_name` plus extra metadata (`mt_is_struct`, ...):

```sql
-- Direct table
SELECT parent_type_name, member_name, member_type, offset, size, comment
FROM type_members
WHERE parent_type_name = 'Session'
ORDER BY offset;

-- View with resolved type_name + extra metadata
SELECT type_name, member_name, member_type, offset
FROM types_members
WHERE type_name = 'Session'
ORDER BY offset;
```

Add a member. **INSERT requires `parent_type_id` (not `parent_type_name`)** — look it up from `types` first. The C++ insertable handler reads `parent_type_id` (column 0), `member_name` (column 2), `member_type` (column 3), `size` (column 5). Other columns including `offset` are ignored on INSERT — Ghidra computes offset from existing layout:

```sql
INSERT INTO type_members (parent_type_id, member_name, member_type, size)
  SELECT type_id, 'last_seen', 'uint32_t', 4
  FROM types WHERE name = 'Session';
```

`member_type` must name a type Ghidra can already resolve — a base type
(`uint32_t`, `char`, …), a pointer/array of one, or a type you created earlier.
A bare `typedef` name that isn't in the archive yet (e.g. `time_t` before any
`<time.h>` parse) is rejected; `parse_decls()` a declaration for it first, or use
a base type as above. For non-trivial layouts, use `parse_decls()` instead — it goes through Ghidra's CParser which handles offsets and alignment.

Update a member's name, type, or comment (offset and size are read-only post-INSERT):

```sql
UPDATE type_members
SET member_type = 'uint32_t',
    comment = 'flags bitfield'
WHERE parent_type_name = 'Session' AND member_name = 'flags';
```

Create an enum and add values:

```sql
INSERT INTO type_enums (name, width, is_signed) VALUES ('CmdType', 4, 0);
INSERT INTO type_enum_members (type_id, name, value)
  SELECT type_id, 'CMD_INIT', 0 FROM type_enums WHERE name = 'CmdType';
INSERT INTO type_enum_members (type_id, name, value)
  SELECT type_id, 'CMD_RUN', 1 FROM type_enums WHERE name = 'CmdType';

SELECT value_name, value, comment
FROM types_enum_values
WHERE type_name = 'CmdType'
ORDER BY value;
```

Explore signatures (read-mostly — only `name`, function rows only, and `prototype` are writable):

```sql
SELECT name, prototype, return_type, calling_convention, is_variadic
FROM signatures
WHERE name LIKE '%parse%';
```

## Apply-Type Views (INSERT-only shorthand)

Three views with INSTEAD OF INSERT triggers for compositional type application:

```sql
-- Apply a global data type at an address
INSERT INTO apply_type_data  (addr, type_name)             VALUES (0x404000, 'IMAGE_DOS_HEADER');

-- Apply a parameter type by ordinal
INSERT INTO apply_type_param (func_addr, ordinal, type_name)  VALUES (0x401200, 0, 'Command *');

-- Apply a local-variable type by local_id (calls set_local_type underneath)
INSERT INTO apply_type_local (func_addr, local_id, type_name) VALUES (0x401200, '<local_id>', 'Result *');
```

UPDATE/DELETE on these views is not implemented — they are write-paths only.

## parse_decls() Semantics

- Standard C only. No `#include`, no `#define`, no comments-as-pragmas.
- `parse_decls()` does not provide `<stdint.h>` or preseed fixed-width names.
  Names such as `uint32_t`, `size_t`, and `ptrdiff_t` must already exist in
  the program type manager or be declared in the input text. For example,
  `typedef unsigned int uint32_t;` fits a target with 32-bit `unsigned int`;
  verify the target's data organization. The writable-type resolver creates
  fixed-width typedef identities on demand for direct type applications, which
  is a separate path from parsing declarations.
- Returns the count of newly created types. Text that does not parse fails the statement with a SQL error carrying `[parse_error]: <reason>` (other failures carry their own code, e.g. `[not_loaded]`). The import is **all or nothing**: after an error no type from the text was created, so fix the declaration and re-run the whole text.
- Re-running `parse_decls()` for an already-imported declaration returns `0`, not an error. It is idempotent for the no-op case.

```sql
-- Bulk import with verification:
SELECT parse_decls('
typedef enum { CMD_INIT=0, CMD_RUN=1, CMD_STOP=2 } CmdType;
typedef struct {
  CmdType type;
  int     flags;
  char    tag[8];
} Command;
');

SELECT name, kind FROM types WHERE name IN ('Command', 'CmdType');
```

## Critical Rules

- Use standard C declarations with `parse_decls()` — preprocessor directives are not supported.
- Import declarations **before** applying signatures or member types that depend on them.
- Re-read `pseudocode` after type changes that affect decompilation. The next statement reads/decompiles fresh, including inside a batch; no cache invalidation call is required.
- **`signatures` writes only `name` and `prototype`** — `UPDATE signatures SET name = ...` works for function rows only (it renames the owning function, same as writing `funcs.name`); other columns (`calling_convention`, `return_type`, ...) are read-only.

## Failure and Recovery

- **`parse_decls()` failed with `[parse_error]`.** The text did not parse and nothing was imported. Simplify the declaration (drop anything a preprocessor would handle, and a bare `restrict`, which Ghidra's C parser does not know) and re-run the whole text.
- **`parse_decls()` returned 0 but the type didn't appear.** The text declared no new type: the declaration was already imported, or it is only a forward declaration. Re-read `types`; if the type is absent, give it a full definition.
- **`apply_type_param` INSERT raises 'apply_type_param requires func_addr, ordinal, and type_name'.** All three must be non-NULL; `type_name` must be non-empty.
- **Editing an implicit C++ `this` materializes the signature's auto-parameters.** Direct name/type writes through `UPDATE function_params` or `apply_type_param` convert the function to custom variable storage, preserve its current parameter locations, refetch the editable parameter, and apply the edit in one transaction. Explicit-parameter edits leave dynamic storage alone. A failed edit rolls back the conversion. Review the complete signature and re-read the parameter list and pseudocode afterward: future signature edits now use custom storage. Older hosts that report `Auto-parameter may not be modified` require the whole-prototype workflow (`UPDATE funcs SET prototype = ...`) or a host update.
- **Array local types apply directly: `UPDATE decomp_lvars SET type = 'wchar_t[128]'` works.** The writable-type resolver handles array (`T[N]`, multi-dimensional `T[N][M]`), pointer, and array-of-pointer (`void *[4]`) declarators. The `apply_type_local` view / `set_local_type()` SQL function remain available for scripted, all-or-nothing application.
- **Pointer-return signature update fails with `Can't parse name: *fn`.** Ghidra's CParser tokenises `<type> *fn(...)` as a name `*fn` instead of a return-type pointer. Workaround: write the asterisk on the type, not the name — `char* fn(...)`, `void** fn(...)`. Same trap on parameter lists; prefer `T* name` over `T *name` when authoring prototypes.
- **Applied type over-propagates to other locals.** The decompiler reuses register/stack slots across source-level variables, so applying a type at one site can affect unrelated ones rendered with the same storage. Keep recovered structs on prototypes/parameters; for individual locals, back out to a neutral type (`char *`, `int`) and verify each apply in `pseudocode`.

## Additional Resources

- Type import and application patterns: [references/type-workflows.md](references/type-workflows.md)
