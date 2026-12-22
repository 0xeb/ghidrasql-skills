---
name: analysis
description: "Analyze binaries with ghidrasql using safe, high-signal query patterns."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

# Analysis

## Trigger Intents

Use this skill when the user asks:
- what a binary or component appears to do
- which functions are largest, hottest, or most connected
- which imports, strings, or tags stand out
- for a quick triage or suspiciousness pass
- to see, tune, or re-run Ghidra's own auto-analysis (analyzer options, analysis
  jobs, transaction history)

Route to:
- `xrefs` for deeper caller/callee tracing
- `decompiler` for concrete function interpretation
- `annotations` once a function is understood well enough to clean up
- `debugger` when triage uncovers patches or breakpoints worth inspecting
- `re-source` for a structured bottom-up campaign over the binary

## Do This First

For interactive windows on large programs, prefer the source-bound address
scan when `/status.query_capabilities` includes `function_scan.address.v1`:

```sql
SELECT addr,address_key,name,size,namespace,prototype
FROM function_scan WHERE _start=0 AND _end=-1 AND _limit=128
ORDER BY address_key;
```

`_start`/`_end` are inclusive uint64 bits stored as signed int64. `_limit` is
a window bound (1..4096); continue at unsigned last address+1 and terminate at
UINT64_MAX. Ordinary `funcs` LIMIT/sort/name filters still acquire the whole
catalog. The scan does not establish global name/size ordering, rank seek or a
cheap total count. Do not run the diagnostic scans below on every scroll or as
a connection preflight. Use bound values through a capable HTTP executor.

For global address/name/body-size ordering and rank seek, check the separate
`function_index.rank.v1` capability. Build `function_indexes` explicitly, then
prepare immutable `function_queries`; both are asynchronous O(N) disk work.
Poll state/error and unknown/SQL-NULL counts until ready/exact. Read rank windows
through `function_query_rows` and locate through `function_query_locations`.
These operations use disk B-trees without OFFSET or a full client inventory.
Source changes make handles stale; cancel/release owned resources and rebuild
explicitly. Read status after idle to validate the resource lease.

The separate `function_index.literal_name_sensitive.v1` operation accepts only
filter_fields `name` and case_mode `sensitive`. It is literal UTF-8 name search,
not a replacement for a GUI's case-insensitive, all-column, regex or fuzzy
filter. Name ordering is declared BINARY and is not a claim about GUI collation.

Get a quick structural snapshot:

```sql
SELECT * FROM binary;

SELECT COUNT(*) AS funcs, SUM(size) AS total_bytes
FROM funcs;
```

Then use bounded, high-signal summaries:

```sql
SELECT name, printf('0x%X', addr) AS addr, size
FROM funcs
ORDER BY size DESC
LIMIT 20;
```

```sql
SELECT func_name, printf('0x%X', func_addr) AS addr, hotness_score
FROM function_metrics_scored
ORDER BY hotness_score DESC
LIMIT 20;

-- Or the ranked projection (hot_rank = DENSE_RANK over hotness_score):
SELECT func_name, printf('0x%X', func_addr) AS addr, hot_rank, hotness_score
FROM function_metrics_ranked
ORDER BY hot_rank
LIMIT 20;
```

## Practical Query Patterns

Most called functions:

```sql
SELECT dst_func_name, printf('0x%X', dst_func_addr) AS addr, COUNT(*) AS caller_count
FROM callgraph_edges
GROUP BY dst_func_addr, dst_func_name
ORDER BY caller_count DESC
LIMIT 20;
```

String-heavy functions:

```sql
SELECT func_name, printf('0x%X', func_addr) AS addr, COUNT(*) AS string_count
FROM string_refs
GROUP BY func_addr, func_name
ORDER BY string_count DESC
LIMIT 20;
```

Functions calling a suspicious import:

```sql
SELECT DISTINCT src_func_name, printf('0x%X', src_func_addr) AS addr
FROM callgraph_edges
WHERE dst_func_name LIKE '%Crypt%'
ORDER BY src_func_name;
```

## Tuning and Re-running Ghidra Analysis

Ghidra's analyzer set is program data, exposed as three tables:

| Table | Columns | Writes |
|---|---|---|
| `program_options` | `option_key`, `option_value`, `value_type`, `option_scope`, `description`, `default_value`, `settable`, `allowed_values` | `UPDATE option_value` on `settable = 1` rows |
| `analysis_passes` | `pass_id`, `mode`, `state`, `started_unix_ms`, `ended_unix_ms`, `elapsed_ms`, `message` | `INSERT (mode)` starts a job; `DELETE` of the running row cancels it |
| `transactions` | `tx_position`, `tx_name`, `tx_kind`, `open_subtransactions` | read-only |

- `option_scope` is the Ghidra option category. Analyzer settings are the
  `'Analyzers'` rows: an analyzer's on/off toggle is the `boolean` row whose key
  has no `.`; dotted keys (`Decompiler Parameter ID.Analysis Decompiler Timeout
  (sec)`) are its sub-options. Other categories (`Program Information`, ...) are
  read-only.
- `value_type` is `boolean`, `int`, `long`, `double`, `float`, `string`, `enum`,
  `file`, ... An `enum` takes one of the constants in `allowed_values` (a JSON
  array — `json_each(allowed_values)` expands it). A value the type rejects fails
  the statement; nothing is silently ignored.
- `mode` is `'all'` (re-run every enabled analyzer over the whole program) or
  `'changed'` (the default: only the work queued by edits made since the program
  was opened — usually nothing right after opening).

See what can be tuned:

```sql
SELECT option_key, option_value, value_type, description
FROM program_options
WHERE option_scope = 'Analyzers' AND settable = 1
  AND value_type = 'boolean' AND option_key NOT LIKE '%.%'
ORDER BY option_key;
```

Switch off analyzers that do not apply to the target and re-analyze:

```sql
UPDATE program_options SET option_value = 'false'
WHERE option_scope = 'Analyzers' AND option_key LIKE 'Objective-C%';

INSERT INTO analysis_passes(mode) VALUES ('all');

SELECT pass_id, state, elapsed_ms, message
FROM analysis_passes ORDER BY pass_id DESC LIMIT 1;   -- repeat until not 'running'

SELECT save_database();                               -- keep the new options
```

Set a typed sub-option or an enum:

```sql
UPDATE program_options SET option_value = '120'
WHERE option_key = 'Decompiler Parameter ID.Analysis Decompiler Timeout (sec)';

SELECT allowed_values FROM program_options
WHERE option_key = 'ASCII Strings.Minimum String Length';
```

Audit what changed in this session:

```sql
SELECT tx_position, tx_name FROM transactions
WHERE tx_kind = 'undo' ORDER BY tx_position LIMIT 10;
```

For a fresh import, pass the same choice up front instead:
`--binary target --analyzers-off 'Objective-C,Shared Return'` (see `connect`).

**Performance.** A job holds the program exclusively: until it finishes, every
query except `analysis_passes` fails fast with `analysis_running`. A full pass on
a large binary can take many minutes, so start it deliberately and poll. Cancel
with `DELETE FROM analysis_passes WHERE state = 'running';` — the work already
done is kept.

**Do not strip analyzers blindly.** Turning off parameter/type recovery (for
example `Decompiler Parameter ID`) makes functions decompile with `undefined8`
and `unaff_*` noise. Disable what demonstrably does not apply to the target.

## Critical Rules

- Prefer `callgraph_edges`, `callers`, `callees`, and `string_refs` over rebuilding those joins yourself.
- Start broad with summary views, then narrow down to specific functions.
- Once a function looks important, hand off to `decompiler` or `annotations`.
- Imports of a freshly `--binary`-imported PE resolve by name by default, but external
  system libraries are **not** loaded (fast imports). If an import shows as an ordinal
  or a callee to a library function is unresolved, re-import with `--load-libraries`.

## Failure and Recovery

- If a query fans out too widely:
  - add `LIMIT`
  - switch to a summary view instead of a raw table
- If the next step is "what does this function really do?":
  - stop broad triage and move to `decompiler`
- If queries fail with `analysis_running`:
  - an analysis job owns the program; poll `analysis_passes` until it is `done`,
    or cancel it with `DELETE FROM analysis_passes WHERE state = 'running'`
- If `UPDATE program_options` fails:
  - check `settable` and `value_type` for that row; an enum needs one of its
    `allowed_values`, and only `Analyzers` options are writable

## Additional Resources

- Query recipes: [references/query-patterns.md](references/query-patterns.md)

## Typed metadata, formatted filters and selection sets

No-return/signature-source facts are nullable native annotations on funcs,
function_scan and function_query_rows. primary_symbols with required _addr is a
bounded primary-name/source/observational-ID read. Program widths and default
space come from the thin program_info row; a symbol ID is not stable across
arbitrary undo/history. Use memory_block_at for bounded qualified block labels.

For global formatted literal filtering, require
function_index.formatted_literal.v2 and submit the adapter's versioned spec_json
projection/filter/order/budgets on function_queries. Identity coverage v3 retains
one exact optional entry_scope; numeric keys require that original descriptor
for qualified native targets. Empty/v2/NULL scopes cannot invent a space.
Validate fact_coverage:
unavailable fields need explicit unavailable literals matching the renderer.
Typed fact order and formatted display order differ; null sorting is independent
of blank rendering. Per-cell OR includes explicitly selected hidden fields.
Only exact sensitive bytes and strict ASCII-insensitive profiles are supported.

query_sets.same_snapshot.v1 permits compact all/range/key/algebra membership.
Different query definitions can intersect on exactly the same index generation;
sets retain referenced immutable content after a view releases its query.
Visible membership reads are bounded; count/intersection and sparse selected
iteration require explicit server-side materialization. Any source revision
stales the graph. Never rebind an old address under a new source implicitly.
Guarded rename acknowledgments belong to the originating statement's versioned
extensions. A receipt is historical until exact effect context and subject ID
are verified under fresh fences; inspect acknowledged effects even on failure.


For sparse selected-row export, require query_sets.materialized_rows.v1 and
select the needed payload directly from query_set_rows. It uses retained target
files after public query/index release; verify the returned spec_hash/profile
against that target's immutable descriptor. Avoid a native read or network
request per selected key. Window fences are constant per batch, colUsed skips
unrequested fields, and32MiB bounds payload. Nonempty text with no enabled filter
fields prepares an exact-zero result; empty text is no filter.
The exact-zero case validates the entire spec and compiles its SQL expressions,
then skips snapshot row scanning/rendering. It retains source/index fences and
preparation budgets. Unreachable row expressions are not evaluated, but malformed
expressions and unsupported facts still fail. The base snapshot remains O(N).


For persistent user organization, require collections.partitioned_keys.v1 and
follow the [collection SQL contract](references/collections.md). The external
store owns atomic bucket metadata/group/order and compact-set assignment. Reads
use bounded version-fenced point/keyset inputs; no client-expanded selected keys
or per-entry native requests. Resolve only a fully proven namespace to an
independently owned query set, then reuse existing query membership/intersection
and payload windows. Same full-context reindex is allowed within a live service;
restart/unrelated revisions preserve unresolved intent and refuse hierarchy.
Retiring buckets never deletes native functions. Rename continuation and global
filtered-tree aggregation are unsupported. Preserve committed_version on a
committed_stale result rather than describing it as rollback.

For bounded first/last sibling reads, require `collections.bucket_keyset.v2` and
use an explicit `bucket_cursor.v2` direction with `after:null` for its first page.
Continue from the producer's last-returned tuple; compare direction and scope.
V1 cursors remain ASC. Outer SQL ORDER BY sorts only the already selected page,
so DESC over an ASC page does not discover the group's tail. Keys remain opaque;
the service does not allocate an append token or interpret numeric order strings.


Prepared hierarchy/view, typed mixed-row selection and metadata-label index
surfaces are described in [collection projection](references/collection-projection.md).
Ordinary builds keep the separate candidate capabilities disabled pending promotion; do not
infer them from the base collection capability or table registration.


Staged bucket metadata relations are experimental and advertised only by configured explicit lab builds;
table presence is insufficient authority to use them. On a qualified producer,
collection_metadata_jobs captures dense typed bucket sets and prepares immutable
bucket metadata plans, with exact descriptor counts and bounded rank windows.
Use the original partition/V, explicit enumeration, overlap and label policy;
never expand a large selection into client-side UUID patch arrays. Depth256 is a
hierarchy limit, not a total bucket limit. Bucket append keys order headers only.
Function assignment uses a separate explicit compact set and never implicit subtree
subtraction. Apply the exact plan ID/hash through collection_request.v2 in
collection_jobs, with required nullable assignment/resolution_guard fields. Pure
metadata apply cannot carry native authority; an explicit guarded operation may
validate resolution. All publication is one CAS, with no chunks or automatic V refresh.

For v2 apply, publication_unknown is uncertain recovery state. Keep original
admission/request/key; never auto-release, retry effects, or claim zero publication.
Known committed_stale keeps the original committed V. Durable replay must precede
plan/set lookup so expired handles cannot cause reapplication. Transient request
keys also remain reserved after expiry/restart; recovery_required does not permit
creating a replacement resource under an old key. Never infer support from a lab
build or treat prepared plans/hashes as native mutation authority.


A qualified collection_label_presence point can establish exact indexed name
presence even among duplicates. Require its negotiated capability; a successful
one-frame present INTEGER0|1 is distinct from legacy identity lookup. Missing,
stale, dropped or malformed cases are errors. Legacy ambiguity cannot be coerced
to true/false, and outer LIMIT1 cannot make its producer return a first match.
The presence capability is advertised only by configured explicit lab builds.

The experimental metadata-only hierarchy has eight collection_metadata_tree_*
relations: namespaces/jobs/indexes/queries/views/rows/groups/locations. Its explicit lab
collections.metadata_tree.v1 capability must be positively negotiated. It captures
folder metadata independently of function indexes, native context, intents and facts;
metadata IDs never substitute for mixed-row handles. Query literal UTF-8 labels with
contains|prefix, include matches and ancestors, and preserve binary UUID ties.
Immutable expansion returns a new view; root has no server rank. Read only explicit
points/windows and preserve each resource's original namespace version. Retain the
original job on publication_unknown/recovery_required; status-driven original-marker
recovery is required, without release, retry or guessed absence.

Pure metadata staged/presence/tree paths require their corresponding positive lab
capability and configured metadata authority, without a second positive
collections.partitioned_keys.v1/function_index.rank.v1 gate. Existing namespace and
metadata label-index requirements remain; native guarded assignment/extraction has
separate full-token/index/coverage/set or selection checks. Do not fabricate native
partition/resolution fields or infer metadata-only namespace creation.

Optional metadata branch context is experimental. Require positive
`collections.metadata_tree_branch_context.v1` before reading
`collection_metadata_tree_row_contexts`; only configured explicit lab builds
advertise this capability. Ordinary builds reject the operation.
Use exact `_view_id`, `_start_rank`, `_limit1..256` inputs. Join its ten visible
fields to the same immutable row envelope/ranks/UUID. `parent_visible_rank` is NULL
for depth1 rows; `has_next_sibling` is INTEGER0|1 for the next eligible sibling;
`ancestor_has_next_sibling_json` is a root-to-parent JSON boolean array excluding
root/self, length depth-1. Do not infer these flags from a viewport tail or fetch
a folder inventory. Reads poll request cancellation/deadline and meter private
SQLite with ceilings10M mixed metered work units,30s,32MiB; stricter request limits
win. Work units combine producer checks and1000-unit progress callbacks, not a strict
total VM-opcode count: short statements can finish/reset before a callback.

For qualified scalar function facts, schema presence alone is insufficient.
Require `functions.facts.forward.v1` before using `function_facts`; its ordinary
advertisement is currently withheld. Preserve original Source/entry/context and
complete public evidence separately from SQL outcome. Read readiness never grants
mutation authority, and unknown annotation values never become false.
