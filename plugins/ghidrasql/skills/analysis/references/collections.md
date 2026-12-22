# Durable partitioned key collections

Capability: `collections.partitioned_keys.v1`, advertised only after
all these operations and gates are implemented. Four public tables suffice;
existing function index/query/set tables supply facts and result windows.
Visible fields below precede semicolon-separated hidden equality inputs. SQL
INTEGER counters are signed64-bit nonnegative; canonical HTTP JSON uses decimal
strings for versions/ranks/counts. Opaque IDs are bounded ASCII identifiers, never
paths. JSON objects have strict allowlists outside the opaque metadata/lineage
payloads. Limits below are the supported initial profile.

```text
collection_partitions(
  partition_id, workspace_id, namespace_version, entity_profile, key_profile,
  lineage_json, root_bucket_id, bucket_count, intent_count,
  unresolved_count, resolution_state, resolution_id, index_id, source_context,
  error;
  _partition_id)

collection_buckets(
  bucket_id, group_key, order_key, metadata_json, is_root, state, intent_count,
  namespace_version, next_cursor_json;
  _partition_id, _expected_version, _cursor_json, _limit, _bucket_id, _group_key)

collection_intents(
  intent_id, bucket_id, locator_json, resolution_state, address_key,
  namespace_version, next_intent_id;
  _partition_id, _expected_version, _after_intent_id, _limit,
  _bucket_id, _resolution_state)

collection_jobs(
  job_id, partition_id, idempotency_key, expected_version, request_json,
  budget_json, action, state, phase, scanned_count, staged_count,
  changed_assignment_count, changed_metadata_count, total_kind, total_count,
  committed_version, result_set_id, resolution_id, index_id, source_context,
  error_code, error, expires_unix_ms;
  _job_id, _partition_id, _idempotency_key)
```

`collection_partitions` requires `_partition_id` and returns at most one row.
No default full-store scan or unbounded JSON inventory. Unknown counts are NULL,
never zero. Initial resolution states are `resolved`, `resolution_required`,
`ambiguous`, `stale`, `unavailable`; only `resolved` permits hierarchy reads.
The source/context fields describe a certified live resolution, are NULL when
none exists, and do not turn persisted lineage_json into proof. Reads freshly
check the provider before claiming `resolved`. Durable metadata remains readable
when the native source is disconnected. Missing partitions return no row.

`collection_buckets` requires partition/version and exactly one of three modes:

- Point: `_bucket_id`, no group/cursor/limit; at most one version-fenced row.
- Group page: exact `_group_key`, `_cursor_json` and `_limit`1..4096. Seek an index
  on `(partition_id,group_key,order_key,bucket_id)` and order by
  `(order_key COLLATE BINARY,bucket_id COLLATE BINARY)`.
- Global diagnostic page: `_cursor_json` and `_limit`, without bucket/group;
  seek an index on `(partition_id,bucket_id)` in BINARY bucket-ID order.

Group/order strings are required,1..128 ASCII bytes from `[A-Za-z0-9_.:-]`, no
NUL, whitespace, normalization or case folding. They are compared as stored,
case-sensitive BINARY. Duplicate order keys are valid; bucket ID is the mandatory
unique tie-breaker. The caller allocates sortable creation-order tokens (for example,
fixed-width hex); the service does not parse numbers or infer chronology. The caller
chooses group tokens for top-level/root presentation. The service does not
require a group token to name an existing bucket, validate cycles or recursively
traverse a tree. An atomic replacement changes metadata/group/order together.

Cursor framing is JSON, never delimiter concatenation. `_cursor_json` is text
`"null"` for the first page, otherwise the exact previous next_cursor_json.
The producer emits one of these objects (outer SQL string quoting omitted):

```json
{"version":"bucket_cursor.v1","partition_id":"p","namespace_version":"7","mode":"group","group_key":"parent","order_key":"0000000a","bucket_id":"b"}
```

```json
{"version":"bucket_cursor.v1","partition_id":"p","namespace_version":"7","mode":"global","bucket_id":"b"}
```

Cursors are at most2048 bytes with strict variant fields, valid bounded keys and
canonical decimal version. Wrong partition/version/mode/group is an error; no
partial interpretation. They are seek positions, not authority or retained
snapshots. Group continuation uses strict tuple greater-than `(order_key,bucket_id)`;
global continuation uses strict bucket-ID greater-than. No prefix/LIKE search or
per-page OFFSET. A client-crafted valid position may seek but gains no access or
identity proof. `next_cursor_json` is the same producer cursor for a page's final
row on every returned row, SQL NULL when no later row exists. Empty pages have no
cursor. One bounded lookahead determines exhaustion; no total scan is needed.

With positive `collections.bucket_keyset.v2` negotiation, `_cursor_json` also
accepts these explicit bidirectional frames. Table columns and v1 ASC behavior
are unchanged. The v2 first page uses `after:null` in a complete frame, rather
than the v1 text `null` cursor:

```json
{"version":"bucket_cursor.v2","partition_id":"p","namespace_version":"7","mode":"group","group_key":"parent","direction":"desc","after":null}
```

```json
{"version":"bucket_cursor.v2","partition_id":"p","namespace_version":"7","mode":"group","group_key":"parent","direction":"desc","after":{"order_key":"z","bucket_id":"b"}}
```

Global mode omits group_key and uses `after:null` or `after:{"bucket_id":"b"}`.
All listed fields are required and extra/duplicate keys are rejected. Direction
is exactly asc or desc. Limits, key/cursor bounds and namespace-version fences
are the same as v1. Group ASC uses tuple greater-than and both keys ascending;
DESC uses tuple less-than and both keys descending. Global mode does the same
for bucket_id. A DESC first page with `_limit=1` is an indexed tail read. The
returned next cursor preserves version/direction/scope and points at the LAST
returned row, with one lookahead to determine exhaustion. A terminal page has
SQL NULL next cursor; an empty page has no row/cursor.

Cursors are unsigned seek positions. A caller may deliberately construct a
valid seek in either direction; they are not authenticated continuation tokens.
Consumers must compare returned direction/scope against their requested scope.
Changing a valid direction requests a different seek, not additional authority.
An outer SQL ORDER BY only sorts the selected page; it cannot reverse the source
page or discover the global tail. No native/fact/intent scan or ordering-token
allocation is implied. QueryEngine's common source guards remain independent of
this metadata paging operation. Order tokens remain opaque; allocation policy
and bounded key-space exhaustion belong to the caller's explicit contract.

Every page and point lookup checks expected namespace version before/after its
consistent store read; a concurrent change conflicts, never silently mixes a
tree. A32MiB output budget bounds payload even within the row limit. Consumers
can reduce limit on resource_exhausted. Indexed group pages make lazy child
navigation O(log B + P), B buckets/P returned rows, without scanning metadata JSON.
No all-folder cache builder, embedded children array or per-bucket native read.

`collection_intents` uses the same indexed seek rules with `_after_intent_id`
and `_limit`, plus optional indexed exact bucket/state filters. It exposes
historical locator provenance for diagnosis, not a per-row native resolver.
`address_key` is NULL unless the current namespace is fully resolved. Filter
values are allowlisted states. No intent JSON array is returned by inspection.
Bucket and intent row output share the32MiB ceiling. Pagination version conflicts
must be handled by restarting inspection or retaining a separately supported
immutable snapshot; an unbounded retained snapshot is not implicit.

`collection_jobs` is both bounded control and point status: INSERT accepts only
job_id, partition_id, idempotency_key, expected_version, request_json, budget_json
and action=`start`. All outputs are read-only. UPDATE permits only action=`cancel`
or `release` on one exact job; DELETE is rejected. SELECT requires `_job_id`, or
the pair `_partition_id`+`_idempotency_key`. No default historical job scan. A
released transient job can still be found through its durable mutation outcome
while retained. Expired/unknown idempotency state is explicit, not a fresh success.

Strict `collection_request.v1` variants:

```text
create_partition {
  lineage_json, entity_profile, key_profile, root_bucket_id, root_metadata,
  root_group_key, root_order_key, index_id, source_context
}                                  expected_version="0", partition must not exist

mutate {
  metadata: [ register{bucket_id,group_key,order_key,metadata}
              | replace{bucket_id,group_key,order_key,metadata}
              | retire{bucket_id} ],
  assignment: null | {resolution_id,index_id,source_context,
                      set_id,destination_bucket_id}
}

resolve_bucket {resolution_id,index_id,source_context,bucket_id}
```

Every object also has `version:"collection_request.v1"` and its `op` tag; only
the fields for that variant are allowed. `metadata` is required (possibly empty),
at most256 distinct bucket patches; no duplicate ID/order-dependent repeated
operations. `assignment` is required and either null or one assignment. A
destination may be registered in that same request. Metadata replacements are
complete opaque JSON objects plus complete group/order keys, not unchecked JSON
merge patches. Register/replace require both keys; create_partition requires the
root keys with the same bounds. Each metadata
object is at most4096 serialized UTF-8 bytes/depth8; whole request at most64KiB
and4096 JSON nodes. lineage_json is bounded by the same4096-byte/depth8 rule and
has no service-interpreted identity assertion. Root metadata uses the same rules.
No client receipt/proof field exists. Unknown fields, invalid/nonfinite JSON,
bad lifecycle, existing partition on create or reused retired UUIDs fail closed.

`create_partition` establishes a deliberately new empty organization on the
supplied ready/fresh current index: no historical intent exists to reconcile and
all current entries begin at root by explicit creation. It does not reconnect
an older partition by matching lineage labels. Root registration, anchor and
idempotency result commit together. Existing partition reopen/reconciliation has
no public operation in this minimum; it returns resolution_required until a
separately reviewed identity policy is implemented. Creation cannot overwrite
old intent or claim to have recovered old placement.

Metadata-only mutate is allowed while unresolved; it cannot certify resolution.
Assignment and resolve_bucket require the exact fully resolved live anchor and
namespace version. Empty/unresolved non-root assignments cannot be guessed by
matching current keys. Retirement checks durable intent, including unresolved
intent, and cannot strand it. Namespace versions increment on metadata/assignment
changes or service-certified continuity publication. An internal metadata-only
version change may carry an unchanged already-proven membership anchor only
after freshness validation; otherwise the new version remains unresolved.

Successful resolve_bucket returns result_set_id plus resolution/index/context;
the handle is an existing same-snapshot query set, consumed by ordinary membership,
intersection and payload APIs. It does not mutate durable assignments or increment
namespace_version. Progress counts remain NULL where unavailable. Job release/expiry never deletes durable metadata or assignment. A ready result
set has independent public ownership: adopt its ID before releasing the job, then
release it through ordinary query_sets controls. Releasing a job does not release
that ready set. A job released before publication cancels unpublished work. This proposal intentionally
has no metadata column in funcs/function_query_rows, native endpoint, direct
membership INSERT loop or arbitrary SQL/path attachment.

`budget_json` is a strict `collection_budget.v1` object with positive decimal-string
`timeout_ms`, `max_work_steps`, `max_memory_bytes`, `max_durable_growth_bytes` and
`max_scratch_bytes`. Startup configuration publishes supported min/max values
and admission limits; a request outside them is rejected, never silently clamped.
No v1 capability until scratch/temp accounting enforces the promised limit.
Durable idempotency replay returns the original committed version/outcome, but
never resurrects a released/expired result set or treats an old source token as
current. Resolve again under the current fully proven anchor when possible;
otherwise expose unresolved/expired status alongside that historical outcome.



## Source authority and lifecycle

The private service authority retains the full certified source token/profile,
namespace version and resolution ID, not an index-file lease. A new ready index
may resolve or assign when its complete producer token/profile match that live
authority. The opaque source_context text alone is insufficient. Partition
index_id is a last-validated hint, not a lease; ready resolve jobs report the
actual index used. Restart or any observed source mismatch loses authority and
refuses all hierarchy/root results until explicit reconciliation. No automatic
reopen, address-only rebinding or collection rename continuation exists.

Configure `--state-dir` (or `GHIDRASQL_STATE_DIR`) at startup (CLI flags
override environment variables). The absolute directory must have an existing
parent, be owner-only, and contain no symlink/reparse ancestry. Only one service
owns a store at a time (`owner.sqlite`). `--state-max-bytes` /
`GHIDRASQL_STATE_MAX_BYTES` optionally caps total durable storage at 65536
bytes..64GiB (default 64GiB). Collections share `state.sqlite` as subsystem
`"collections"` alongside `"kv"` (`state_kv`, `state_info`). Mutation outcomes
remain for the store lifetime; transient job/result leases do not remove durable
metadata or intent.

Active job status/cancellation use a bounded in-memory registry, so a large
durable write cannot block its own progress polling. Other durable inspection
can return conflict during a writer's exclusive phase; retry with the same
expected version or reload after a version conflict. Do not expand selected
keys or hide an unbounded retry loop in the UI. Cancel is cooperative before
commit admission; after commit, return the durable committed outcome.

Per-bucket intersection is explicit target-query work. Whole-partition filtered
tree counts/ancestor projection are not supplied and must not be implemented
as F separate full scans. Bucket retirement never deletes source functions.
Native function deletion and global filtered-tree aggregation need separate
capabilities.

## Metadata-only folder hierarchy (experimental)

`collections.metadata_tree.v1` is advertised only by configured explicit lab builds. Ordinary builds reject this surface;
clients require positive negotiation. The eight `collection_metadata_tree_*` tables
are `namespaces`, `jobs`, `indexes`, `queries`, `views`, `rows`, `groups` and
`locations`. Metadata-only workspace/partition/original-version authority does not
include or fabricate native source identity, function snapshots, intents or facts.
Never pass these IDs to mixed-row selection/function operations.

Jobs accept `metadata_tree_request.v1` with `collection_budget.v1`: prepare_index,
prepare_query, create_view, expand_view, release. Each produces at most one index,
query or view. Capture supports live_nonroot.v1/group_parent_bucket.v1 depth256,
metadata_text_path.v1 path["name"], missing=error, binary labels. Query profiles are
metadata_bucket_query.v1/label_literal.v1 contains|prefix, binary UTF-8 bytes,
matches_and_ancestors closure, and metadata_group_order.v1 label|order_key asc|desc
with bucket_id_asc ties. Matching an ancestor does not select its descendants.

The implicit root has no visible/eligible row. Namespace/index descriptors give its
UUID; the root group point has NULL parent/label. Rows require _view_id,_start_rank
and _limit1..4096, capped at32MiB values. Groups require _index_id,_bucket_id;
locations require _view_id,_bucket_id and give one explicit visible, hidden,
outside_query, implicit_root or absent frame. Unknown handles and failed reads never
mean absent. Parent paths and both dense rank orders remain captured at original V.

create_view seeds optional metadata-view expansion by UUID intersection in the same
workspace/partition; old and target indexes retain their own versions. expand_view
returns a new immutable ID. A NULL default preserves flags; a bool resets them before
explicit changes. Reject root, duplicate, absent and ineligible changes. Release uses
the original resource version and an exact typed ID, even after namespace changes.
Index/query/view quotas8/8/16 also share64 physical/public slots,4GiB per resource and
8GiB total metadata storage. Shared rank files retain old roots until their query
cache is discarded, charging all bytes against these limits. Durable request-key
reservations survive transient cleanup/restart and cannot silently rebuild old IDs.

An uncertain private-cache COMMIT retains the original job as publication_unknown,
NULL result/count, recovery_required. Affected cache reads/edits are unavailable;
status recovery checks the original atomic job marker after supported journal
recovery. Release/retry is forbidden until the original outcome is classified;
cancel intent does not make the outcome clean. This does not certify or clear any
durable metadata-apply uncertainty latch.

Configured explicit lab builds advertise collections.bucket_sets.v1,
collections.bucket_metadata_plans.v1, collections.label_presence.v1 and
collections.metadata_tree.v1. Ordinary builds keep them disabled. A corresponding
positive metadata capability is sufficient for pure metadata operations without
positive collections.partitioned_keys.v1/function_index.rank.v1; those older native
gates keep their meaning. Existing workspace/namespace and required metadata label
indexes remain mandatory. No cold namespace creation or fabricated native fields
are granted; guarded assignment/extraction retains its separate native authority.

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
