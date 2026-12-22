# Decompiler Surfaces

## Primary Reads

Full-function text:

```sql
SELECT text FROM pseudocode WHERE func_addr = 0x401000;
```

Name-scoped pseudocode:

```sql
SELECT func_addr, text FROM pseudocode WHERE func_name = 'main';
```

`pseudocode` returns at most one row per function. Prefer `func_addr` when you
already know the address. Exact `func_name = ...` enumerates the function catalog,
then decompiles matching functions; it can return multiple rows if names collide.

For a libghidra live source, one address-scoped row maps directly to
`GetDecompilation(address, timeout_ms)`, which the extension implements with
`DecompilerService/DecompileFunction`. On success, `text` is the unchanged
Ghidra `DecompiledFunction.getC()` string. No SQL or agent anchors are inserted.
The SQL `func_addr` predicate is entry-point exact: an address inside a function
does not produce a row under a different canonical entry point.

The full status-preserving read is:

```sql
SELECT func_addr, func_name, prototype, text,
       completed, is_fallback, error_message, is_stale
FROM pseudocode
WHERE func_addr = 0x401000;
```

`completed = 1 AND is_fallback = 0` proves `text` is the native successful C
result. A failed/incomplete decompile can carry a synthetic diagnostic comment
in `text`; `is_fallback = 1` and `error_message` distinguish it. `is_stale` is a
compatibility summary that is 1 for incomplete or fallback results.

There is no separate extended-decompile variant. `pseudocode.text` remains the
verbatim artifact, while `decomp_tokens`, `decomp_lvars`, and
`decompiler_listing` expose structured agent-facing context without inserting
anchors into the C text.

## Local Variables

```sql
SELECT local_id, name, type, storage
FROM decomp_lvars
WHERE func_addr = 0x401000;

SELECT func_addr, local_id, name, type, storage
FROM decomp_lvars
WHERE func_name = 'main';
```

`decomp_lvars` supports the same exact name-scoped read pattern as `pseudocode`; it can return multiple functions if names collide. `local_id` is an opaque, stable key (`local:Stack[-0x18]` for a stack variable, `local:<storage>:<first-use offset>` for a register one): read it from `decomp_lvars` and pass it back unchanged. `storage` looks like `"Stack[0x4]:4"` for stack locals or a register name (`"EAX:4"`) for register-allocated locals.

Use the exact `local_id` you just read for writes:

```sql
SELECT rename_local(0x401000, '<local_id>', 'configHandle');
SELECT set_local_type(0x401000, '<local_id>', 'HANDLE');

-- Or via direct UPDATE (works for name; may fail for type on array locals):
UPDATE decomp_lvars
SET name = 'configHandle'
WHERE func_addr = 0x401000 AND local_id = '<local_id>';
```

## Decompiler Tokens

`decomp_tokens` is the decompiler's tokenized output — the closest thing ghidrasql exposes to a real AST. Each row is one syntactic token.

```sql
SELECT text, kind, var_name, var_type, var_storage, line, column
FROM decomp_tokens
WHERE func_addr = 0x401000
ORDER BY token_index;
```

Token `kind` values:

`keyword`, `variable`, `type`, `function`, `parameter`, `global`, `const`, `comment`, `default`, `error`, `special`.

Filter to a specific kind:

```sql
SELECT DISTINCT var_name, var_type
FROM decomp_tokens
WHERE func_addr = 0x401000 AND kind = 'variable';
```

## Low-IR: P-code Ops

`pcode_ops` is Ghidra's **P-code** op stream — the real register-transfer IR below the
token/AST layer, and the Ghidra leg of the cross-tool low-IR. By default the **high**
(refined SSA) rung; add `AND maturity='raw'` for **raw** per-instruction, non-SSA P-code
(~3.5× more ops, no MULTIEQUAL/INDIRECT/CAST/PTRADD — machine-level). Each row is one
`PcodeOp` in intra-function order, canonical mnemonic in `op`.

```sql
SELECT seq, addr, op, has_output, output_kind, input_count
FROM pcode_ops
WHERE func_addr = 0x401000
ORDER BY seq;

-- Raw (non-SSA) machine-level P-code of the same function
SELECT seq, op FROM pcode_ops WHERE func_addr = 0x401000 AND maturity = 'raw' ORDER BY seq;
```

Columns: `func_addr`, `seq`, `addr` (NULL only when no source address exists; a real address
zero remains integer `0`), `op` (canonical mnemonic),
`has_output`, `output_kind` (`reg`/`imm`/`mem`/`result`/`var` — NULL when no output),
`output_size`, `input_count`, `is_ssa` (1 high / 0 raw), `maturity` (`high`\|`raw`),
`stage` (`ssa`\|`raw`). `maturity`/`stage` are passthrough filters (push down through
`ir_ops`). Discover rungs with `SELECT * FROM ir_maturities`.

Always scope by `func_addr`: the filtered path is one `GetPcode` RPC for a single
function. An unfiltered scan decompiles every function once (P-code is per-function).

**`pcode_varnodes`** — the P-code value operands (one row per op output + each input),
projected onto the 5-kind model: `func_addr`, `op_seq` (joins `pcode_ops.seq`),
`operand_index`, `role` (`out`/`in`), `kind`, `space`, `offset`, `size`, `maturity`,
`stage`. The unified `ir_operands` view projects it.

### Canonical low-IR views (`ir_ops` + `ir_v_*` + `ir_operands` + `ir_maturities`)

`ir_ops` is the **canonical cross-tool projection** over `pcode_ops`: `func_addr`, `seq`,
`addr`, `op` (canonical), `native_op` (== `op` here, P-code is the anchor), `is_ssa`
(maturity-dependent), `maturity`, `stage`. The same `ir_ops` shape is meant to hold on
every family tool, so portable SQL can join/compare IR across engines.

```sql
SELECT op, native_op, is_ssa, maturity FROM ir_ops WHERE func_addr = 0x401000 ORDER BY seq;

-- Each op with its operands (engine-agnostic)
SELECT o.seq, o.op, p.role, p.kind FROM ir_ops o
JOIN ir_operands p ON p.func_addr = o.func_addr AND p.op_seq = o.seq
WHERE o.func_addr = 0x401000 ORDER BY o.seq, p.operand_index;
```

The `ir_v_*` **semantic views** classify the op stream engine-agnostically — each is
`func_addr`, `seq`, `addr`, `op`, scoped by `func_addr`:

- `ir_v_calls` — CALL / CALLIND / CALLOTHER
- `ir_v_mem_writes` — STORE
- `ir_v_mem_reads` — LOAD
- `ir_v_branches` — BRANCH / CBRANCH / BRANCHIND / RETURN
- `ir_v_arith` — integer/float arithmetic (INT_ADD, INT_SUB, FLOAT_MULT, ...)

`sql_capabilities` advertises `feature.ir_ops` so portable SQL can feature-detect the
surface (`SELECT state FROM sql_capabilities WHERE feature = 'feature.ir_ops';`).

## Parameters

```sql
SELECT ordinal, param_name, param_type, storage
FROM function_params
WHERE func_addr = 0x401000
ORDER BY ordinal;
```

Writable: `param_name`, `param_type`. Use the exact `ordinal` from the read.

## Decompiler Comments

`decomp_comments` carries comments anchored at decompiler tokens (separate from raw-address `comments`):

```sql
SELECT addr, comment, source
FROM decomp_comments
WHERE func_addr = 0x401000;
```

## ctree* Views

See the main skill file for the full table. Critical reminder: `ctree*` views are **not** Ghidra's real PcodeAST — they are SQL compositions over `call_edges`, `loops`, `blocks`, `funcs`, `leaf_funcs`, `instructions`, and `decomp_lvars`. `ctree_v_leaf_funcs` aliases the native leaf listing without decompilation. These views are useful for pattern catalogs (`ctree_v_calls_in_loops`, `ctree_v_leaf_funcs`, `ctree_v_call_chains`) but not for syntactically exact AST matching. For that, use `decomp_tokens`.

## Reminder

Decompiler-backed tables are on-demand surfaces. Keep them tightly scoped by `func_addr`; exact `func_name = ...` is also safe for `pseudocode` and `decomp_lvars`. Materialised rows live only for the current SQL statement and are destroyed when it closes, so a following statement—also inside a batch—always performs a fresh read/decompile without explicit invalidation.
