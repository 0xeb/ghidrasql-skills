# SQL Surface Catalog

Compact owner-mapping index for ghidrasql surfaces. For column details, use `PRAGMA table_xinfo(<surface>)` at runtime.

Manual refresh procedure:
1. `SELECT type, name, ncol FROM pragma_table_list WHERE schema='main' ORDER BY type, name;`
2. `PRAGMA table_xinfo(<surface>);`
3. Update owner mapping here when new surfaces appear.

## Tables (115)

| Surface | Kind | Owner Skill | Cols | Writable | Notes |
|---------|------|-------------|------|----------|-------|
| `program_info` | generator | connect | 21 | — | Thin freshly fenced program/default-space metadata; nullable pointer/language/space facts; no block catalog |
| `state_info` | virtual | connect | 5 | — | Auxiliary sidecar store status (`configured`, `directory`, `max_bytes`, `used_bytes`, `subsystems_json`); requires `--state-dir` or `GHIDRASQL_STATE_DIR` |
| `state_kv` | virtual | connect / analysis | 6 | INSERT / UPDATE (`value`, `value_type`) / DELETE | Persistent auxiliary key-value store (`namespace`, `program_scope`, `key`, `value`, `value_type`, `updated_unix_ms`) in `state.sqlite`; writes rejected under `--readonly` or when unconfigured |
| `deep_links` | generator | deep-links | 10 | — | Constrained `ghidrasql://` deep-link generator (`resource` + `addr`/`rva`/`name` required); validates targets and emits canonical percent-encoded URIs |
| `deep_link_parse` | generator | deep-links | 12 | — | Parses and validates any `ghidrasql://` URI (`WHERE uri = '...'` required) |
| `ghidra_instances` | virtual | deep-links | 11 | — | Live Ghidra GUI `LibGhidraHost` instances (`pid`, `url`, `project_path`, `project_name`, `program_path`, `program_name`, `sha256`, `self`) |
| `primary_symbols` | generator | analysis | 8 | — | Required _addr; one primary nonexternal native symbol, observational ID/name provenance |
| `memory_block_at` | generator | data | 16 | — | Required _addr, optional _space; negotiated qualified point containment, no inventory fallback |
| `collection_partitions` | bounded control | analysis | 16 | — | Required partition point lookup; durable version, profile and live resolution status |
| `collection_buckets` | bounded control | analysis | 15 | — | Version-fenced point/group/global keyset pages; v1 ASC, negotiated v2 explicit ASC/DESC; opaque group/order and metadata |
| `collection_intents` | bounded control | analysis | 13 | — | Versioned indexed diagnostic intent pages; unresolved keys remain SQL NULL |
| `collection_jobs` | bounded control | analysis | 26 | INSERT / UPDATE action | External durable store opt-in; atomic metadata/assignment jobs and bucket-to-set resolution; indexed status/idempotency lookup |
| `collection_projection_jobs` | bounded control | analysis | 21 | INSERT / UPDATE action | Capability gated prepared projection/selection/index surface; explicit point/window inputs |
| `collection_projection_info` | bounded control | analysis | 18 | — | Capability gated prepared projection/selection/index surface; explicit point/window inputs |
| `collection_projection_groups` | bounded control | analysis | 17 | — | Capability gated prepared projection/selection/index surface; explicit point/window inputs |
| `collection_view_info` | bounded control | analysis | 13 | — | Capability gated prepared projection/selection/index surface; explicit point/window inputs |
| `collection_view_rows` | bounded control | analysis | 39 | — | Capability gated prepared projection/selection/index surface; explicit point/window inputs |
| `collection_view_locations` | bounded control | analysis | 15 | — | Capability gated prepared projection/selection/index surface; explicit point/window inputs |
| `collection_row_selections` | bounded control | analysis | 13 | INSERT / UPDATE action | Capability gated selection surface; ordered profile/projection descriptors require ordered capability |
| `collection_row_selection_membership` | bounded control | analysis | 10 | — | Capability gated prepared projection/selection/index surface; explicit point/window inputs |
| `collection_row_selection_rows` | bounded control | analysis | 18 | — | Capability gated prepared projection/selection/index surface; explicit point/window inputs |
| `collection_metadata_indexes` | bounded control | analysis | 8 | — | Capability gated prepared projection/selection/index surface; explicit point/window inputs |
| `collection_label_lookups` | bounded control | analysis | 11 | — | Capability gated prepared projection/selection/index surface; explicit point/window inputs |
| `collection_label_presence` | bounded point | analysis | 10 | — | Experimental exact indexed INTEGER0/1 presence; one frame; errors never absence; explicit lab capability; ordinary builds disabled |
| `collection_metadata_jobs` | bounded control | analysis | 21 | INSERT / UPDATE action | Experimental staged bucket metadata; explicit lab capability; ordinary builds disabled, explicit lab only; exact point/window inputs |
| `collection_metadata_tree_namespaces` | bounded point | analysis | 7 | — | Experimental metadata-only namespace/root/count point; no native identity |
| `collection_metadata_tree_jobs` | bounded control | analysis | 21 | INSERT / UPDATE action | Experimental metadata index/query/immutable view jobs; explicit lab capability; ordinary builds disabled |
| `collection_metadata_tree_indexes` | bounded point | analysis | 14 | — | Captured live folder metadata; implicit root; original namespace version |
| `collection_metadata_tree_queries` | bounded point | analysis | 14 | — | Literal label match plus ancestors, exact sibling order and dense eligible ranks |
| `collection_metadata_tree_views` | bounded point | analysis | 15 | — | Immutable expansion roots; query/index leases retained |
| `collection_metadata_tree_rows` | bounded window | analysis | 17 | — | Dense visible/eligible folder ranks, explicit window1..4096; root excluded |
| `collection_metadata_tree_groups` | bounded point | analysis | 11 | — | Exact captured UUID lookup, including an explicit root descriptor |
| `collection_metadata_tree_locations` | bounded point | analysis | 13 | — | One visible/hidden/outside_query/implicit_root/absent frame; bounded ancestors |
| `collection_metadata_tree_row_contexts` | bounded window | analysis | 13 | — | Experimental; configured experimental capability required; immutable parent rank/sibling context, limit1..256 |
| `collection_bucket_sets` | bounded control | analysis | 14 | — | Experimental staged bucket metadata; explicit lab capability; ordinary builds disabled, explicit lab only; exact point/window inputs |
| `collection_bucket_set_rows` | bounded control | analysis | 10 | — | Experimental staged bucket metadata; explicit lab capability; ordinary builds disabled, explicit lab only; exact point/window inputs |
| `collection_metadata_plans` | bounded control | analysis | 16 | — | Experimental staged bucket metadata; explicit lab capability; ordinary builds disabled, explicit lab only; exact point/window inputs |
| `collection_metadata_plan_rows` | bounded control | analysis | 14 | — | Experimental staged bucket metadata; explicit lab capability; ordinary builds disabled, explicit lab only; exact point/window inputs |
| `query_sets` | control | analysis | 9 | INSERT / UPDATE action | Immutable same-index all/ranges/keys/algebra, pinned dependencies and renewable leases |
| `query_set_membership` | generator | analysis | 7 | — | Required set/query/start/limit; bounded target ranks with membership BOOLEAN |
| `query_set_intersections` | control | analysis | 11 | INSERT / UPDATE action | Explicit asynchronous cross-filter disk materialization with budgets and exact ready count |
| `query_set_rows` | generator | analysis | 21 | — | Dense selected member_rank/query_rank/address_key; materialized sets only |
| `analysis_passes` | virtual | analysis | 7 | INSERT (`mode`) / DELETE (running row) | Background analysis jobs of the active program: `pass_id`, `mode` (`changed`\|`all`), `state` (`running`\|`done`\|`error`\|`cancelled`), `started_unix_ms`, `ended_unix_ms` (0 while running), `elapsed_ms`, `message`. `INSERT INTO analysis_passes(mode) VALUES ('all')` starts a job and returns at once; while it runs every other query fails with `analysis_running` (this table stays readable for polling); `DELETE ... WHERE state = 'running'` cancels it |
| `binary` | virtual | connect | 3 | — | Key/value program metadata: `(key, value, type)`, one row per fact, `type ∈ {string, hex, bool, int}` (family-canonical shape, summary row first). Canonical keys `tool_name`, `tool_version`, `processor`, `filetype`, `image_base`, `entry_point`, `min_addr`, `max_addr`, `is_64bit`, `bits`, `endianness`, `filename`, `summary`, `md5`, `sha256` (best-effort rows omitted when unreported); ghidrasql extras `program_name`, `program_path`, `language_id`, `compiler_spec`, `analysis_id`, `host_service`, `is_headless`, `revision` |
| `blocks` | virtual | disassembly | 6 | — | Filter by `func_addr` |
| `bookmarks` | virtual | annotations | 4 | INSERT / UPDATE (`type`, `category`, `comment`) / DELETE | Key: addr + type + category |
| `breakpoints` | virtual | debugger | 11 | INSERT / UPDATE (`enabled`, `type`, `size`, `condition`, `group`) / DELETE | Key: addr; `flags`, `pass_count`, `loc_type`, `loc_type_name` are read-only |
| `call_edges` | virtual | xrefs | 7 | — | Raw call edges (src_func_addr/name, call_site, dst_addr, dst_func_addr/name, kind); exact source/destination-function, raw `dst_addr`, and exact call-site reads are bounded; `call_site IN (...)` performs one exact lookup per value |
| `cfg_edges` | virtual | disassembly | 4 | — | Control-flow edges; filter by `func_addr` |
| `comments` | virtual | annotations | 4 | INSERT / UPDATE (`comment`, `repeatable`, `source`) / DELETE | Key: addr + source + repeatable |
| `constants` | virtual | disassembly | 6 | — | Constant value references |
| `data_items` | virtual | data | 8 | INSERT / UPDATE (`name`, `data_type`) / DELETE | Key: addr |
| `decomp_comments` | virtual | annotations | 4 | INSERT / UPDATE (`comment`, `source`) / DELETE | Key: func_addr + addr + source |
| `decomp_lvars` | virtual | decompiler | 7 | UPDATE (`name`, `type`) | Filter by `func_addr` or `func_name` |
| `decomp_tokens` | virtual | decompiler | 9 | — | Decompiler token stream; filter by `func_addr` |
| `dominators` | virtual | disassembly | 5 | — | Filter by `func_addr` |
| `equates` | virtual | disassembly | 5 | — | Symbolic constants |
| `entries` | virtual | disassembly | 3 | — | Loader entry point plus local symbols marked as external entry points/exports (addr, name, module); ordinary primary symbols and imports are excluded |
| `function_calls` | virtual | xrefs | 5 | — | Aggregated call summary (src/dst names + edge_count) |
| `function_chunks` | virtual | disassembly | 6 | — | Non-contiguous function chunks |
| `function_frames` | virtual | disassembly | 7 | — | Stack frame layout (`func_addr`, `frame_size`, `arg_size`, `local_size`, `saved_reg_size`, `stack_base_reg`, `has_frame_pointer`); decompiler-free. `stack_base_reg` is the compiler-spec **stack pointer** register name (e.g. `RSP`), not a frame-base register. `saved_reg_size`/`stack_base_reg`/`has_frame_pointer` are NULL when unknown (never fabricated). Filter by `func_addr` |
| `function_locals` | virtual | decompiler | 7 | UPDATE (`name`, `local_type`) | Function local variables (stack-based); UPDATE routes through the decompiler rename/retype path |
| `function_metrics` | virtual | disassembly | 11 | — | Complexity: instruction_count, block_count, cyclomatic_complexity, etc. |
| `function_params` | virtual | decompiler | 6 | UPDATE (`param_name`, `param_type`) | Filter by `func_addr` |
| `function_tag_mappings` | virtual | annotations | 2 | INSERT / DELETE | Key: func_addr + tag_name; auto-creates tag if absent |
| `function_tags` | virtual | annotations | 2 | INSERT / DELETE | Key: name; DELETE cascades through mappings |
| `function_scan` | virtual | analysis | 13 | — | Read-only source-bound function window: addr,address_key,name,size,end_addr,flags,namespace,prototype,no_return,signature_source; required hidden inclusive uint64-bit `_start`,`_end`, and `_limit` 1..4096. `ORDER BY address_key` consumes native unsigned order; no name/size/rank capability. |
| `function_facts` | virtual | analysis | 3 (one hidden) | — | Guarded scalar read: source_context_json,report_json and hidden _request_json. Requires an original qualified request. Schema presence is not forwarding readiness; require functions.facts.forward.v1, currently withheld. |
| `function_indexes` | virtual | analysis | 10 | INSERT/UPDATE action | Explicit asynchronous disk snapshot: index_id,state,rows_scanned,count_kind,row_count,error,source_context,action,expires_unix_ms. Build/cancel/release; no implicit catalog download. |
| `function_queries` | virtual | analysis | 18 | INSERT/UPDATE action | Immutable prepared global sort/filter/rank membership. query_id,index_id,sort,direction,literal,filter_fields,case_mode,state,rows_scanned,count_kind,row_count,error,source_context,action,expires_unix_ms. Count NULL/unknown until ready/exact. |
| `function_query_rows` | virtual | analysis | 16 | — | Indexed rank window: rank,addr,address_key,name,size,end_addr,flags,namespace,prototype; required hidden query_id/start_rank/limit inputs prefixed `_`. Stale/nonready handles error. |
| `function_query_locations` | virtual | analysis | 3 | — | Locate rank in a prepared query via required hidden `_query_id`,`_address_key`; no row for an absent subject in a valid ready query. |
| `funcs` | virtual | disassembly / annotations | 16 | UPDATE (`name`, `prototype`) | Main function table |
| `imports` | virtual | disassembly | 3 | — | External imports; `addr` is the import's IAT/GOT slot (joins `xrefs.to_addr`, `call_edges.dst_addr`) |
| `instructions` | virtual | disassembly | 7 | — | Filter by `func_addr`, `addr`, or `mnemonic` |
| `instruction_operands` | virtual | disassembly | 6 | — | One row per decoded operand (`addr`, `func_addr`, `operand_index`, `text`, `type_name`, `ref_type`); filter by `addr` or `func_addr` |
| `live_meta` | virtual | connect | 7 | — | Live shared-host metadata |
| `loops` | virtual | disassembly | 8 | — | Detected loop structures (header, latch, depth, kind) |
| `memory_blocks` | virtual | data | 18 | INSERT / UPDATE (`start_addr`) / DELETE | Same map as `segments`; UPDATE `start_addr` rebases/moves block. Resize/rename/perm writes go through `segments`; required: `start_addr`, `end_addr` [, `name`, `perm`] |
| `bytes` | virtual | data / debugger | 10 | UPDATE (`value` — single-byte patch) | Every mapped byte, served by a streaming windowed generator; `value` NULL + `is_initialized=0` for uninitialized bytes. Point (`addr =`) and range predicates stream only the requested window; `WHERE is_initialized=1` = initialized-only view; UPDATE patches one initialized byte |
| `byte_search` | virtual | data | 4 (+ hidden `pattern`, `start_addr`, `end_addr`, `max_results`) | — | Canonical cross-tool byte-pattern search (idasql shape). **Requires** `WHERE pattern = '<FlexHex>'` (or `byte_search('<FlexHex>')`); a bare scan errors. Visible: `addr`, `matched_hex` (spaced lowercase), `matched_bytes` (BLOB), `size`. Pure client-side over bounded 32 Ki candidate pages from `read_bytes`; `end_addr` is exclusive, overlap preserves cross-page matches, and `max_results`/SQL `LIMIT` stop future reads |
| `names` | virtual | annotations | 9 | INSERT / UPDATE (`name`) / DELETE | Key: addr + name |
| `parity_findings` | virtual | connect | 8 | — | Cross-tool parity analysis findings |
| `perf_benchmarks` | virtual | connect | 10 | INSERT / DELETE | INSERT requires non-empty `bench_id` and **upserts by `bench_id`** (a second INSERT with the same `bench_id` replaces the record); each DELETE by `bench_id` is one host-side RPC; `DELETE FROM perf_benchmarks` (no WHERE) removes every row (one RPC per row); normal shutdown saves program Options |
| `pcode_ops` | virtual | decompiler | 11 | — | P-code op stream per function (default high/SSA) — the low-IR surface: `func_addr`, `seq`, nullable `addr` (NULL only when absent; a real address 0 stays 0), `op` (canonical P-code mnemonic), `has_output`, `output_kind`, `output_size`, `input_count`, `is_ssa`, `maturity`, `stage`. Filter by `func_addr` plus optional `maturity = high\|raw` or `stage = ssa\|raw` for an O(1) single-function RPC |
| `pcode_varnodes` | virtual | decompiler | 10 | — | P-code value operands (5-kind): `func_addr`, `op_seq` (joins `pcode_ops.seq`), `operand_index`, `role` (out\|in), `kind` (reg\|imm\|mem\|result\|var), `space`, `offset`, `size`, `maturity`, `stage`. Filter by `func_addr` plus optional `maturity = high\|raw` or `stage = ssa\|raw` |
| `post_dominators` | virtual | disassembly | 5 | — | Post-dominator tree; filter by `func_addr` |
| `program_options` | virtual | analysis | 8 | UPDATE (`option_value`) | The program's real Ghidra options, every category: `option_key`, `option_value`, `value_type` (`boolean`, `int`, `long`, `double`, `float`, `string`, `enum`, `file`, ...), `option_scope` (Ghidra category: `Analyzers`, `Program Information`, ...), `description`, `default_value`, `settable`, `allowed_values` (JSON array of enum constants, NULL otherwise). UPDATE only `settable = 1` rows (scalar/enum `Analyzers` options); the host types the value and rejects what the type cannot take |
| `project_files` | virtual | connect | 7 | — | Project files and folders (`path`, `folder_path`, `content_type`, `is_program`) |
| `project_programs` | virtual | connect | 7 | — | Program-only project files; use before switching active programs |
| `project_properties` | virtual | connect | 3 | — | Project metadata |
| `pseudocode` | virtual | decompiler | 8 | — | Exact C plus native status; filter by `func_addr` (mandatory) |
| `register_vars` | virtual | decompiler | 7 | — | Register variables |
| `relocations` | virtual | disassembly | 5 | — | Relocation entries |
| `runtime_settings` | virtual | connect | 6 | UPDATE (`value`) | Writable live view over the runtime controls: `(key, value, type, scope, kind, settable)`, one row per runtime knob. `kind` is `value`/`action` and `settable` is 1 only when `UPDATE` is accepted, so writable knobs are discoverable with `WHERE settable = 1` rather than inferred from `scope`. Lists the 8 shared keys (`query_timeout_ms`, `queue_admission_timeout_ms`, `max_queue`, `hints_enabled`, `timeout_stack_depth`, `max_timeout_stack_depth`, plus the `timeout_push`/`timeout_pop` action verbs). Change a value with `UPDATE runtime_settings SET value=... WHERE key=...`; `key`/`type`/`scope`, the read-only rows and the action verbs reject writes; INSERT/DELETE are rejected. `timeout_push`/`timeout_pop` are PRAGMAs |
| `search_index` | virtual | grep | 7 | — | Search term index |
| `segments` | virtual | data | 14 | INSERT / UPDATE (`start_addr`, `end_addr`, `name`, `perm`) / DELETE | Same map as `memory_blocks`; UPDATE `start_addr` rebases/moves, `end_addr` resizes (grow appends+joins, shrink splits and DISCARDS the tail), `name` renames, `perm` sets R=4/W=2/X=1; each column writes independently; required: `start_addr`, `end_addr` [, `name`, `perm`] |
| `signatures` | virtual | annotations | 9 | UPDATE (`name` — function rows only, `prototype`) | UPDATE `name` renames the owning function (rejected for non-function rows); UPDATE `prototype` reapplies the signature |
| `sql_capabilities` | virtual | connect | 5 | — | Feature capability matrix |
| `stack_vars` | virtual | disassembly | 7 | — | Stack variables (`func_addr`, `var_id`, `name`, `var_type`, `stack_offset`, `size`, `is_param`); decompiler-free listing-layer frame. Filter by `func_addr` |
| `strings` | virtual | data | 10 | — | Use `COUNT(*)` for counts; filter recommended |
| `switch_tables` | virtual | disassembly | 7 | — | Switch/case jump tables |
| `tail_calls` | virtual | disassembly | 5 | — | Tail call optimizations |
| `text_index` | virtual | grep | 6 | — | Full-text search index |
| `transactions` | virtual | analysis | 4 | — | Transaction history: `tx_position`, `tx_name`, `tx_kind` (`undo`: position 1 = most recent; `redo`; `open`: the transaction in progress, position 0), `open_subtransactions` (JSON array, NULL when none) |
| `type_aliases` | virtual | types | 4 | INSERT / UPDATE (`name`, `target_type`) / DELETE | Key: type_id |
| `type_enum_members` | virtual | types | 5 | INSERT / UPDATE (`name`, `value`, `comment`) / DELETE | Key: type_id + ordinal |
| `type_enums` | virtual | types | 5 | INSERT / UPDATE (`name`) / DELETE | Key: type_id |
| `type_members` | virtual | types | 8 | INSERT / UPDATE (`member_name`, `member_type`, `comment`) / DELETE | Key: parent_type_id + ordinal |
| `type_unions` | virtual | types | 4 | INSERT / UPDATE (`name`) / DELETE | Key: type_id |
| `types` | virtual | types | 16 | INSERT / UPDATE (`name`) / DELETE | Key: type_id |
| `string_refs` | virtual | xrefs | 6 | — | Now a TABLE (was a view): bounded per-function lookup. Filter by `func_addr` |
| `leaf_funcs` | virtual | functions | 6 | — | Host-native leaf listing (no outgoing calls): addr, name, size, end_addr, namespace, prototype |
| `xref_index` | virtual | xrefs | 7 | — | Pre-attributed xrefs: from_addr, to_addr, src_func_addr, dst_func_addr, kind, is_code, is_data |
| `xrefs` | virtual | xrefs | 5 | — | Filter by `from_addr` or `to_addr` |

## Views (78)

| Surface | Owner Skill | Notes |
|---------|-------------|-------|
| `apply_type_data` | types | INSTEAD OF INSERT only — `UPDATE data_items SET data_type` at addr |
| `apply_type_local` | types | INSTEAD OF INSERT only — calls `set_local_type(func_addr, local_id, type_name)` |
| `apply_type_param` | types | INSTEAD OF INSERT only — `UPDATE function_params SET param_type` at func_addr+ordinal |
| `callers` | xrefs | Who calls each function (func_addr, caller_addr, caller_name, caller_func_addr) |
| `callgraph_edges` | xrefs | Named call graph (src_func_addr, src_func_name, dst_func_addr, dst_func_name, call_site) |
| `ctree` | decompiler | AST-like node view; filter by `func_addr` |
| `ctree_lvars` | decompiler | Writable alias of `decomp_lvars` (INSTEAD OF UPDATE `name`, `type`); filter by `func_addr` |
| `ctree_v_calls` | decompiler | Filter by `func_addr` |
| `disasm_blocks` | disassembly | Filter by `func_addr` |
| `disasm_calls` | disassembly | Filter by `func_addr` |
| `ir_ops` | decompiler | Canonical low-IR projection over `pcode_ops`: `func_addr`, `seq`, `addr`, `op` (canonical P-code), `native_op` (provenance == op here), `is_ssa` (maturity-dependent), `maturity`, `stage` (passthrough filters). Filter by `func_addr` (+`maturity` = high\|raw) |
| `ir_operands` | decompiler | Portable projection of `pcode_varnodes` (5-kind value operands): `func_addr`, `op_seq`, `operand_index`, `role`, `kind`, `text` (space), `value` (offset), `size`; join `op_seq = ir_ops.seq` |
| `ir_maturities` | decompiler | P-code ladder: `maturity`, `stage`, `ordinal`, `is_default`, `is_ssa` (2 rows: `high` default, `raw`) |
| `ir_v_calls` / `ir_v_mem_writes` / `ir_v_mem_reads` / `ir_v_branches` / `ir_v_arith` | decompiler | Portable low-IR semantic views over `pcode_ops` (`func_addr`, `seq`, `addr`, `op`); classify the op stream engine-agnostically. Filter by `func_addr` |
| *(60 additional views)* | various | Use `SELECT name FROM pragma_table_list WHERE type='view';` to enumerate at runtime |

## SQL Functions (23)

23 distinct names, 24 registrations (`search_snippet` registers at arity 2 *and* 3).

| Family | Functions |
|--------|-----------|
| Utility | `hex(value)`, `normalize_text(text)` |
| GUI & Deep Links | `get_ui_context_json()`, `ghidra_open_link(uri)` |
| Search | `search_match(haystack, query)`, `search_score(haystack, query)`, `search_snippet(haystack, query[, radius])`, `search_rank(domain, haystack, query)` |
| Type analysis | `type_family(decl)`, `type_is_pointer(decl)`, `type_strip_cv(decl)` |
| Decompiler | `rename_local(func_addr, local_id, name)`, `set_local_type(func_addr, local_id, type_name)` |
| Parse | `parse_decls(c_source)` |
| Lifecycle | `save_database()`, `discard_changes()`, `refresh_database()`, `program_revision()` |
| Strings | `string_count()`, `rebuild_strings()` |
| Compatibility cache introspection | `cache_stats()`, `cache_invalidate(table)`, `cache_invalidate_all()`; materialisation itself is query scoped |

## Surface Tally Footer

Canonical write-support counts (source: `entities_tables.cpp`):

| Metric | Count |
|--------|-------|
| Tables with INSERT support (`.insertable(` count) | **18** |
| Tables with UPDATE-only support (no INSERT) | 8 (`decomp_lvars`, `function_locals`, `function_params`, `funcs`, `bytes`, `program_options`, `runtime_settings`, `signatures`) |

INSERT-capable tables (18): `analysis_passes`, `bookmarks`, `breakpoints`,
`comments`, `data_items`, `decomp_comments`, `function_tag_mappings`,
`function_tags`, `memory_blocks`, `names`, `perf_benchmarks`, `segments`,
`types`, `type_aliases`, `type_enum_members`, `type_enums`, `type_members`,
`type_unions`.

## Runtime Notes

- **High addresses (>= 2^63).** Every `addr`-like column holds an address at or
  above `0x8000000000000000` as a negative INTEGER, and every table returns and
  orders such rows the way SQLite does: `ORDER BY addr` lists the high half first
  (`bytes` and `byte_search` walk their windows in that order), including blocks
  and functions that straddle 2^63. Write those addresses as hex literals or the
  negative decimal, never as a decimal >= 2^63 (a REAL that matches nothing).
  `addr >= <high hex>` also includes the low half; the high half alone is
  `addr BETWEEN <high hex> AND -1`. `byte_search`'s hidden `start_addr` /
  `end_addr` are unsigned scan bounds. A block's `end_addr` is exclusive and
  modulo 2^64 (a block through `0xFFFFFFFFFFFFFFFF` reads `end_addr = 0`);
  `segments` / `memory_blocks` INSERT compare bounds unsigned and refuse a REAL.
- Analysis control is program data, not a session setting: `program_options`
  writes land in the program (saved by `save_database()` / normal shutdown,
  reverted by `discard_changes()`), and each committed write is the newest
  `transactions` undo entry. An analysis job holds the program exclusively, so
  queries other than `analysis_passes` fail fast with `analysis_running` until it
  finishes or is cancelled. `sql_capabilities` advertises
  `feature.analysis_control`.
- `perf_benchmarks` stores benchmark rows in Ghidra program Options (the
  `libghidra.PerfBenchmarks` option group). INSERT upserts by `bench_id` —
  re-inserting the same `bench_id` replaces the record — and DELETE by
  `bench_id` is atomic host-side. Changes remain in the live program;
  `save_database()` is an optional periodic checkpoint and normal managed
  shutdown saves once by default.
- `segments` and `memory_blocks` expose the same underlying memory map; writes on either table apply to both.
- `bytes` is a streaming windowed generator: point and range queries stream only the requested window (no image materialization); an unconstrained scan streams every mapped byte in bounded memory but still visits the whole image — keep `addr` constraints for speed.
- `apply_type_data`, `apply_type_param`, `apply_type_local` are INSTEAD OF INSERT views — UPDATE and DELETE are not implemented on them.
- `ctree_lvars` writes route to `decomp_lvars`; prefer `decomp_lvars` directly.
- `runtime_settings` is the writable SQL view over the runtime controls. Read a knob with `SELECT value FROM runtime_settings WHERE key='query_timeout_ms';`; change one with `UPDATE runtime_settings SET value='5000' WHERE key='query_timeout_ms';`. The two action verbs `timeout_push`/`timeout_pop` scope a temporary timeout (bounded stack, cap 64) and remain PRAGMAs. Only the `value` column is writable; `key`/`type`/`scope`/`kind`/`settable`, the read-only rows and the verbs reject writes, and INSERT/DELETE are rejected. `SELECT key FROM runtime_settings WHERE settable = 1` lists exactly the knobs an UPDATE will accept.
- For column-level details at runtime: `PRAGMA table_xinfo('<table>');` or `.schema <table>` in the REPL.
- View count (80) includes the `apply_type_*` INSTEAD OF INSERT views, the `ir_ops`/`ir_operands`/`ir_maturities`/`ir_v_*` low-IR views, and all named convenience views. Use `SELECT name FROM pragma_table_list WHERE type='view' ORDER BY name;` to enumerate at runtime.

`--gui --readonly` and connected sources configured with `read_only=true` reject
all program writes, including mutating SQL functions and save/discard, even when
the program was already open. Reads and runtime/cache controls remain available;
the GUI retains its normal save/discard behavior.

Ordinary builds keep projection candidate capabilities disabled pending promotion; follow the analysis [projection reference](../../analysis/references/collection-projection.md) before use.

The default schema excludes the embedding-only prepared annotation control. An
explicit prepared profile may add `function_annotation_requests(request_json TEXT)`
(one column, INSERT only). It admits only the canonical one-TEXT-bound INSERT,
requires `functions.no_return.forward.v1` plus `functions.authority.v1`, and keeps
native Source/E separate from SQL lifecycle authority. Native Sources currently
withhold prepared forwarding. This conditional table does not change the default
schema count. Missing transport delivery never establishes a safe retry.
