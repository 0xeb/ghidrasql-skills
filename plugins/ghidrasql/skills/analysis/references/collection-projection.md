# Collection projection and typed selection

These surfaces are implemented; ordinary product builds keep their candidate
capabilities disabled pending promotion. Explicit experimental test builds also
report `experimental.collections.projection.lab.v1` during qualification. Require
`collections.hierarchy_projection.v1`, `collections.typed_row_selection.v1` or
`collections.metadata_label_index.v1` for the corresponding operation before use.
Ordered sequence operations additionally require `collections.ordered_row_selection.v1`.
The base `collections.partitioned_keys.v1` capability does not imply them.

Use typed bound queries and the externally configured collection workspace.
Only `collection_projection_jobs` and `collection_row_selections` accept controls.
All other relations are read-only. Hidden equality inputs are mandatory, with
point versus page alternatives described below. No unrestricted scan is supplied.

## Exact schemas

Visible columns precede the semicolon and hidden inputs follow it.

```text
collection_projection_jobs(
 job_id,idempotency_key,request_json,budget_json,action,state,phase,
 entries_scanned,groups_scanned,count_kind,
 result_projection_id,result_view_id,result_view_version,result_set_id,
 result_selection_id,result_index_id,error_code,error,expires_unix_ms;
 _job_id,_idempotency_key)
collection_projection_info(
 projection_id,partition_id,root_bucket_id,namespace_version,query_id,index_id,spec_hash,
 source_context,fact_coverage,policy_json,state,matching_entry_count,
 eligible_group_count,structural_group_count,namespace_is_current,error,
 expires_unix_ms;_projection_id)
collection_projection_groups(
 group_rank,bucket_id,parent_bucket_id,label,order_key,metadata_json,eligible,
 direct_match_count,subtree_match_count,eligible_child_group_count,
 projection_id,namespace_version;
 _projection_id,_bucket_id,_parent_bucket_id,_start_rank,_limit)
collection_view_info(
 view_id,view_version,projection_id,default_expanded,state,count_kind,
 visible_row_count,visible_entry_count,namespace_is_current,error,
 expires_unix_ms;_view_id,_view_version)
collection_view_rows(
 visible_rank,row_kind,bucket_id,parent_bucket_id,address_key,group_rank,
 member_rank,query_rank,label,expanded,metadata_json,
 depth,parent_visible_rank,child_row_count,has_next_sibling,ancestor_next_siblings_json,
 addr,name,size,end_addr,flags,namespace,prototype,no_return,signature_source,
 segment_name,display_fields,projection_id,namespace_version,view_id,view_version,
 query_id,spec_hash,fact_coverage,source_context;
 _view_id,_view_version,_start_rank,_limit)
collection_view_locations(
 row_kind,bucket_id,address_key,location_state,visible_rank,expanded,
 ancestor_label_path_json,projection_id,namespace_version,view_id,view_version;
 _view_id,_view_version,_bucket_id,_address_key)
collection_row_selections(
 selection_id,definition_json,action,state,count_kind,row_count,group_count,
 entry_count,error,expires_unix_ms,enumeration_profile,projection_id;_selection_id)
collection_row_selection_membership(
 visible_rank,row_kind,bucket_id,address_key,member;
 _selection_id,_view_id,_view_version,_start_rank,_limit)
collection_row_selection_rows(
 member_rank,visible_rank,row_kind,bucket_id,address_key,label,metadata_json,
 display_fields,query_rank,spec_hash,projection_id,namespace_version,view_id,
 view_version,source_context;
 _materialized_selection_id,_start_rank,_limit)
collection_metadata_indexes(
 index_id,partition_id,profile_json,state,namespace_version,error;
 _index_id,_partition_id)
collection_label_lookups(
 bucket_id,group_key,label,metadata_json,namespace_version,index_id;
 _partition_id,_expected_version,_index_id,_group_key,_label)
```

Job lookup requires exactly one job ID or idempotency key. Jobs INSERT accepts
job_id, idempotency_key, request_json, budget_json and action=start; UPDATE accepts
only action=cancel|release on an exact job. Row selections INSERT accepts
selection_id, definition_json, action=create; UPDATE accepts only cancel|release
on an exact selection. DELETE is rejected. Released job statuses may be evicted
under the128-status bound; their reserved keys then report unknown and never create
a second resource. Unobserved outcomes keep their lease. Releasing a job hides its result IDs
and does not release published resources. Observe and adopt results before job
release; a cancellation acknowledgment alone does not prove the job stopped.

Info/view points require every listed input. Group lookup requires projection
plus bucket point, or projection plus parent/start/limit. Pages return eligible
direct children. View rows and selection membership require their exact view
version/start/limit. Locations require exactly one bucket or entry key. Selection
row windows require an explicitly materialized selection. Limits are 1..4096,
with a 32 MiB value-payload cap. Metadata indexes require an index point or a
partition lookup (at most eight live registrations). Label lookup requires all
inputs and performs indexed LIMIT 2; duplicates conflict.

## Requests

Every request includes version=collection_projection_request.v1 and op. Exactly
the fields below are accepted; nullable choices must be explicit nulls.

```text
prepare_projection {
 partition_id,expected_namespace_version,resolution_id,query_id,
 hierarchy:{version:group_parent_bucket.v1,max_depth:"256"},
 label:{version:metadata_text_path.v1,path:["name"],missing:"error"},
 group_order:{version:group_order.v1,primary:label|order_key,
              direction:asc|desc,nulls:first|last,collation:binary},
 include_empty_groups:BOOLEAN
}
create_view {
 projection_id,view_id,
 seed:{op:default,expanded:BOOLEAN}|{op:copy,view_id,view_version}
}
set_expansion {
 view_id,expected_view_version,default_expanded:null|BOOLEAN,
 changes:[{bucket_id,expanded:BOOLEAN}]
}
materialize_row_selection {
 selection_id,target_projection_id,view_id:null|ID,view_version:null|VERSION,
 order:eligible_preorder|visible,visibility:eligible|visible
}
retarget_row_selection {selection_id,target_projection_id}
entries_from_visible_ranges {view_id,view_version,ranges:[[start,end],...]}
entries_from_row_selection {selection_id}
entries_in_group_subtrees {
 projection_id,bucket_ids:[...],universe:query_matches|visible_entries,
 view_id:null|ID,view_version:null|VERSION
}
prepare_metadata_index {
 index_id,partition_id,expected_namespace_version,
 profile:{version:metadata_text_index.v1,path:["name"],missing:error,collation:binary}
}
drop_metadata_index {index_id,partition_id,expected_namespace_version}
release {resource_kind:projection|view,resource_id}
```

Jobs use the base collection_budget.v1 object, with canonical positive decimal
strings: timeout_ms 1..3600000, max_work_steps 1000..1e12,
max_memory_bytes 16..256 MiB, max_durable_growth_bytes 4096..64 GiB,
max_scratch_bytes 65536..128 GiB. Requests/definitions are bounded to 64 KiB,
4096 JSON nodes and depth 16; duplicate and unknown keys are rejected. Echoes
preserve required fields, explicit nulls, arrays and input strings, with canonical
object-key order and no Unicode normalization. Idempotency is workspace-scoped.

Prepare returns result_projection_id; create/set-expansion returns result_view_id
and result_view_version; materialize/retarget returns result_selection_id; entry
extraction returns result_set_id; index preparation returns the requested
result_index_id. Drop/release returns no result IDs. Nonterminal and failed jobs
have all result IDs NULL. States are queued, preparing, committing, ready,
cancelled, stale, conflict, resource_exhausted, error and released.

## Identity, ranks and lifetime

Preparation captures one fully resolved namespace version plus the exact ready
query and full source token. Missing parents, cycles and depth above 256 fail.
Group labels use the requested metadata path and nonnormalizing BINARY UTF-8
ordering. Missing/nontext labels fail. include_empty_groups is explicit; never
infer it from matching count. Folders do not satisfy the leaf filter themselves.
Per-parent order places child groups before that parent's query-ordered entries.

policy_json has version=collection_projection_policy.v1 and exactly hierarchy,
label, group_order and include_empty_groups copied from the accepted request.
Info/view states are ready|stale. Count kind is exact|unknown; compact algebra and
retarget cardinality stays unknown until materialized. SQL booleans are INTEGER
0|1, or NULL for unknown authority. Ranks/counts are INTEGER; opaque versions and
address keys remain lossless decimal/hex text as appropriate.

group_rank is global structural group preorder excluding virtual root, including
filtered groups; the root point has NULL group_rank. Child-page start rank is an
eligible direct sibling ordinal. visible_rank addresses the global mixed-row
view, member_rank addresses that bucket's leaves, and query_rank addresses Q.
Location state is visible|hidden|filtered|absent; only visible has a rank.

A namespace edit preserves existing snapshots with namespace_is_current=false;
new view creation/expansion requires the captured namespace current. A source
change stales the graph. View versions are immutable and begin at 1. Updating
expansion swaps one public head; old versions survive only through already
accepted pins. Every new direct view request requires the public head, even
when another selection retains an older root. Group UUIDs, rather than old ranks, carry copied expansion intent.
Root has no header. Window ancestry contains generic hierarchy facts; location
label paths contain at most 256 real ancestors. No appearance data is encoded.

Selection definitions have version=collection_row_selection.v1 and op:
all_visible{view_id,view_version}, ranges{view_id,view_version,ranges},
keys{projection_id,keys}, or union/intersect/difference{left_selection_id,
right_selection_id}. Typed keys are {kind:group,bucket_id} or
{kind:entry,address_key}. At most 4096 ranges/keys and 64 DAG nodes/depth 16 are
accepted. Group selection does not imply descendants. Collapse retains eligible
selected hidden identities. Explicit retarget intersects target eligibility only
under the same validated source token, partition and row profile. No source
revision migration occurs.

Materialize eligible_preorder/eligible for selected hidden+visible clipboard
rows, or visible/visible with an exact view/version. Entry extraction discards
headers and returns ordinary query_sets keys; use the existing explicit set
intersection/materialization before reading dense query_set_rows. Subtree
extraction is separate and bounded to 256 groups, with an explicit query_matches
or visible_entries universe. No unfiltered native deletion operation is supplied.

Metadata indexes are durable registrations, independent of native source
resolution. Preparation scans metadata under version CAS. Ready indexes join the
same register/replace/retire transaction, updating covered version atomically;
invalid labels or quotas roll back the entire edit. Duplicates are allowed in
storage and reported as conflicts at lookup. Registration/drop does not advance
namespace version. Dropped IDs remain point tombstones and cannot be reused.

Transient resources use the configured function-index TTL (default 30 minutes).
The shared 64-resource quota includes projections, view roots and selection
nodes, including pinned old versions. Jobs permit 16 active/128 retained status
entries. Resource expiry never deletes durable organization or index registrations.


The current job executor serializes heavy export and later expansion jobs. Ready
window/status/cancel reads stay bounded, but concurrent expansion latency during
large export is not qualified. Dense export is explicit background O(N) work;
ordinary collapse/filter/selection transitions should retain compact resources.

## Ordered mixed-row selections

Require collections.ordered_row_selection.v1. This is immutable membership plus
enumeration order, separate from current/focus and clipboard traversal. Selection
points expose read-only enumeration_profile and projection_id. Profiles are
unordered.v1 (legacy compact membership), eligible_preorder.v1/visible_order.v1
(explicit legacy dense traversal), or selection_order.v1 (ordered sequence).
Use the target projection point for namespace/source/query provenance.

Create through a normal budgeted projection job:

```json
{"version":"collection_projection_request.v1","op":"create_ordered_row_selection","definition":{"version":"ordered_row_selection.v1","op":"keys","projection_id":"P","keys":[{"kind":"group","bucket_id":"B"},{"kind":"entry","address_key":"0000000000000130"}]}}
```

Exact definition alternatives, with every field required:

```text
keys {projection_id,keys:[typed key,...]}
all_visible {view_id,view_version,direction:asc|desc,traversal:preorder|postorder}
runs {view_id,view_version,traversal:preorder|postorder,
      runs:[{start:DECIMAL,end:DECIMAL,direction:asc|desc},...]}
append|remove|intersect|toggle {left_selection_id,right_selection_id}
copy {selection_id}
```

All contain version=ordered_row_selection.v1 and op. Keys preserve first surviving
occurrence; absent/ineligible keys are excluded. Empty keys/runs are valid. Runs
use nonempty half-open captured VISIBLE PREORDER rank masks, independently of
traversal. Each run enumerates its selected rows in the declared tree traversal;
desc reverses that sequence. Postorder emits visible children before their header,
with the same child ordering and collapse profile as the captured view. Runs are
visited in array order, deduplicating first occurrences across overlaps. Missing
traversal is rejected; no gesture order is inferred. ALL stays compact for millions.

Append keeps L then R-minus-L. Remove/intersect retain L order. Toggle emits
L-minus-R then R-minus-L. Copy preserves sequence. Replace means adopting a new
seed, not union. L and copy input must have selection_order.v1; append/toggle also
require ordered R. Remove/intersect may use legacy R for membership alone. All
operands target the exact same projection; explicitly retarget first otherwise.
Legacy union/intersect/difference controls reject ordered operands.

Existing retarget_row_selection preserves ordered survivors under the same full
source E/partition/profile; metadata/filter intersection may remove identities,
never reorder or resurrect them. Ordered retarget definition_json echoes the
canonical job request. Legacy retarget keeps its existing collection_row_selection.v1
op=retarget definition object. There is no source/binding/Rename-effect migration.

Existing materialize_row_selection accepts order=selection with eligible or visible
visibility for ordered input. Eligible requires explicit null view_id/view_version;
visible requires the exact target view/version. It compacts to a dense ordered
resource with exact counts, without a per-identity consumer array. Inputs remain
valid if compaction fails. The new first reduction uses this exact request:

```json
{"version":"collection_projection_request.v1","op":"first_row_selection","selection_id":"S","target_projection_id":"P","kind":"any","visibility":"eligible","view_id":null,"view_version":null}
```

kind=any|group|entry; visibility/view pairing matches compaction. Ready publishes
only result_selection_id, a dense ordered resource with exact zero or one member.
Zero requires ready/exact counts all0 and no rows; presence has row_count1 and
member_rank0. Unknown/failed/cancelled jobs never mean absence. Head rank0 is output
rank, not the original input ordinal. Entry bucket is captured owner; group bucket
is its own identity, while the existing projection-group point supplies its parent
on the same target snapshot. Destination/subtree policy belongs to the consumer.

Membership paint reads can consume ordered handles without modifying their order.
Direct row windows still require explicit dense materialization/head results.
Clipboard eligible_preorder/visible materialization creates a separate legacy
traversal-profile result; retain original ordered capture for order-aware commands.
Entry extraction explicitly discards headers/order into ordinary query_sets.

Creation publishes canonical definition_json. Derived ordered results echo the
canonical job request. Unknown counts stay NULL until proved; dense/head results
have exact counts. Existing job result/null matrix, original request+budget
idempotency, input pinning, cancel/release, TTL and resource quotas apply. Retain
unobserved operation authority through lost replies; never resubmit a new key to
guess whether a delta happened. Two identical membership sets may have different
ordered definitions and idempotency contents.

All existing64KiB/4096 JSON-node/depth16 input bounds and4096-key/run limits apply.
DAG64/depth16 and shared64-resource limits still apply. Reserve space for explicit
order-preserving producer compaction before exhausting nodes/resources. Arbitrary
exclusion/retarget and sparse hierarchy searches can require substantial producer
work; budgets/cancellation/exhaustion remain explicit. No constant-time or
unbounded-history promise, native mutation, implicit GUI policy or automatic
source-identity continuation is provided.


Function index identity coverage uses `functions.facts.v3`. Its `entry_scope` is
NULL for legacy numeric producers, empty indexes and unavailable entry metadata.
A positive `functions.default_entry_scope.v1` descriptor carries the original full
Source, exact native entry-space name, `native_space_offset.v1` identity and the
explicit `native_default_space_entries.v1` producer contract. Every returned
entry must agree; mixed/missing/present or invalid metadata fails construction.
The descriptor is stored once per index and retained unchanged by query views,
sets and hierarchy projections. File readers verify its stored index/scope
identity and full Source against the original retained descriptor. Numeric row
keys and their equality stay unchanged: consumers must bind the exact descriptor
when composing a qualified target. Old v2 coverage cannot qualify an entry.
An empty index remains usable without inventing a space. A name qualifies entry
identity only; it does not prove body-space, mappedness, operation eligibility or
an all-space inventory. Formatted query semantic schema/hash stays v2, separate
from this v3 identity coverage. Native function-facts admission remains separately
gated; this metadata does not register or advertise a facts/mutation capability.
