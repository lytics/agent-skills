# Dependencies

Dependency traversal, natural keys and classification, cross-reference remapping, dependency conflicts, and `--deep` transitive equivalence. Read before building a plan for any object that references another.

## End-to-End Steps 3-4

These are Steps 3 and 4 of the flow in [workflow.md](workflow.md).

### Step 3: Build Dependency Graph
Walk references from each selected object to find deps that must exist in the destination. Deps are transitive -- if a flow references a segment that INCLUDEs another segment, all three are nodes.

Every reference below must be **walked** (traversed as a dep edge). Whether it also needs **remapping** (rewriting the value before the destination write) is a separate question, handled in Cross-Reference Remapping (below).

**Reference map:**

| Object | Reference | How to extract | Walk? | Remap? |
|--------|-----------|----------------|-------|--------|
| Segment | `INCLUDE <slug>` inside `segment_ql` | Regex over the FilterQL text; see `references/filterql-grammar.md` | Yes -- verify slug exists in dst | No (slugs are account-stable) |
| Segment | `INCLUDE \`<32-char hex>\`` inside `segment_ql` | Regex over the FilterQL text | Yes -- resolve src hex to source slug, verify slug in dst | Yes -- rewrite to dst's own hex for that slug |
| Segment | Schema fields referenced in FilterQL identifiers | Parse FilterQL identifiers against `GET /v2/schema/{table}/field` | Yes -- verify each referenced field exists in dst | No |
| Segment | Prediction refs (e.g., `segment_prediction.\`Premier Likelihood\``) | Parse FilterQL; identifiers namespaced to `segment_prediction.*` indicate model deps | Yes -- verify model/prediction exists in dst via its registry endpoint; if missing, block | No |
| Flow | `entry_segment_id` | On the trigger node (`nodes[]` with `sequence_id` 0) | Yes | Yes -- via segment map |
| Flow | `delay_until_enters[]` | Segment ids on wait nodes | Yes | Yes -- via segment map |
| Flow | Segments in `edges[].condition.definition` and `nodes[].delay_condition` | Parse the FilterQL | Yes | Slugs no; hex IDs yes |
| Flow | `nodes[].delay_until_events[].stream` | Stream an event wait listens on | Yes -- verify stream exists in dst; if missing, block | No |
| Flow | Export step jobs | `work_id` on the node | Yes -- read the step's job; walk its `auth_ids` and `config` as a job's | Not remapped: sent as `work_config` ([writes.md](writes.md#flows)) |
| Job | Segment ids in `config` (`segment_id`, `segment_ids[]`, `additional_membership_segment_ids[]`, and `segments[]` where it holds Lytics segment ids) | Workflow-specific | Yes | Yes -- via segment map |
| Job | `config.template_id`, `config.enrichment_template_id` | Only when the id is a template in the source's `GET /v2/template` (otherwise a Lytics-managed default) | Yes -- verify the referenced template exists in dst by `(name, type)` | Yes -- via template map |
| Job | `auth_ids[]` | Every job dep-links its auth providers | Yes -- verify each auth exists in dst by `(label, type)` | Yes |
| Schema mapping | `field` | Mapping target field | Yes -- verify field exists in dst schema | No (field names are stable) |
| Schema mapping | `stream` | Mapping source stream | Yes -- verify stream exists in dst (`GET /v2/stream/names`); if missing, block | No |
| Schema mapping | Fields referenced inside `expr` | LQL expression; parse identifiers (e.g., `` `ltv` ``, `email(email_address)`) | Yes -- verify each referenced field exists in dst | No |
| Connection | `auth_ids[]` | Top-level on the connection | Yes | Yes |
| Data model | `connection_id` | Top-level | Yes -- verify the connection exists in dst by `(label, provider_slug)` | Yes -- via connection map |
| Data model | `mappings[].target` | Each mapping's Lytics field | Yes -- verify it exists in dst's **published** schema and is not an identity field | No |
| Data model | `joined_to.foreign_key` | The identity field rows join on | Yes -- verify it is a `by` field on `joined_to.foreign_table` in dst | No |
| Template | `reference_tables[]` | Reference table slugs | Yes -- each table is a node, matched by `slug` and written before the template | No (slugs are account-stable) |
| Reference table | `connection_id` | Top-level | Yes -- verify the connection exists in dst by `(label, provider_slug)` | Yes -- via connection map |
| Account idconfig / rank | Field names | idconfig `field`, rank `fields[]` | Yes -- verify each field exists in dst, or is created earlier in the run | No |

Topologically sort so deps precede dependents. Detect cycles and fail with a clear listing if found (cycles are rare in real accounts but possible if two segments `INCLUDE` each other).

**Walking vs remapping (why both matter):**

- Walking confirms the dep is reachable in the destination before the parent write runs. A missed walk turns into a runtime validation failure after writes have already started.
- Remapping rewrites account-scoped IDs to the destination's IDs. A missed remap silently writes broken references (e.g., a flow whose `entry_segment_id` points to a segment that doesn't exist in dst).

### Step 4: Resolve Destination State Per Object
For each node in the graph, look up the destination by natural key:

| Type | Natural key | Destination lookup |
|------|-------------|---------------------|
| Segment | `slug_name` | `GET /v2/segment` then filter |
| Schema field | `id` (the field name is stored as the `id` key in read/patch responses) | `GET /v2/schema/{table}/field` then filter |
| Schema mapping | `(field, stream, guard_expr)` -- `guard_expr` is the disambiguator when multiple mappings share `(field, stream)`; `expr` is the value being compared, not part of the key | `GET /v2/schema/{table}/mapping` then filter |
| Flow | `label` (unique per account) | `GET /v2/flow/ui` (every version of every flow), filter by `label`; for that `flow_id`, the version with the highest numeric `version` is current |
| Job | `(name, workflow)` | `GET /v2/job?show_all=true` then filter, skipping `status: "deleted"` and jobs with `config.flow_progress` (flow step jobs) |
| Connection | `(label, provider_slug)` | `GET /v2/connection` then filter. The user-facing name is stored as `label`, not `name` |
| Data model | `slug` (unique per account) | `GET /v2/datamodel` then filter on `slug` |
| Reference table | `slug` (unique per account) | `GET /v2/reftable` then filter on `slug` |
| Auth | `(label, type)` | `GET /v2/auth` then filter. The user-facing name is stored as `label`, not `name` |
| Template | `(name, type)` | `GET /v2/template` then filter. Two templates of the same name but different `type` could collide on `name` alone, so `type` is part of the key |
| Account setting | `slug` (e.g., `onboarding_question_vertical`) | `GET /api/account/setting` then filter, or `GET /api/account/setting/{slug}` for a single key. Flat key/value on the account; no surrogate ID |
| Account idconfig | `(table)` | `GET /v2/schema/{table}/idconfig`. Table-scoped singleton. 404 means not set on this account (treat as empty, not an error) |
| Account rank | `(table)` | `GET /v2/schema/{table}/rank`. Table-scoped singleton |

Classify each node:
- **create** -- not present in destination.
- **update** -- present; source differs from destination (upsert mode).
- **skip** -- present; source and destination are equivalent (after stripping traceability line; see [normalization.md](normalization.md)).
- **conflict** -- present with same natural key but differing definition while running under `--create-only`, or a dep conflict under any mode. Terminal classification -- the plan surfaces it; see Dependency-Conflict Handling (below).
- **drift-readonly** -- settings only; source and destination differ but `can_be_assigned: false` so the skill cannot write. Informational; surfaced in the plan but never executed.
- **excluded** -- settings only; writable, but in the **Writable is not the same as safe to copy** table ([sync-settings.md](sync-settings.md#writable-is-not-the-same-as-safe-to-copy)), so `sync settings` never writes it. Surfaced with its reason; only an explicit `sync setting <slug>` with a retype gate writes it.

## Cross-Reference Remapping

Keep an in-run `Map<(type, src_natural_key), dst_id>`. Populate as each node is created or matched to an existing destination. When writing a dependent object, rewrite every recognized reference field from source IDs to destination IDs:

| Field | Object type | Remap? |
|-------|-------------|--------|
| `entry_segment_id`, `delay_until_enters[]` | flow node | Yes, via segment map |
| `edges[].condition.definition`, `nodes[].delay_condition` FilterQL | flow | Slugs no; hex-ID INCLUDEs yes (same rules as segment `segment_ql`) |
| Node `work_id` | flow export step | No: replaced by the source step's job as `work_config` ([writes.md](writes.md#flows)) |
| Segment ids in `config` | job | Yes, via segment map ([writes.md](writes.md#jobs) lists the keys) |
| `config.template_id`, `config.enrichment_template_id` | job | Yes, via template map (`(name, type)` lookup), when the id is a source account template; a Lytics-managed default copies as-is |
| `auth_ids[]` | job, connection | Yes, via auth map (`(label, type)` lookup) |
| `connection_id` | data model, reference table | Yes, via connection map (`(label, provider_slug)` lookup) |
| `mapping.field` | schema mapping | No -- field names are stable |
| `mapping.stream` | schema mapping | No -- stream names are stable; require dest stream to exist |
| `mapping.expr` field identifiers | schema mapping | No -- field names are stable; but verify each referenced field exists in dst |
| Segment `segment_ql` `INCLUDE <slug>` | segment | No -- slug is the reference |
| Segment `segment_ql` `INCLUDE \`<hex>\`` | segment | Yes -- resolve src hex to its slug, then rewrite to dst's own hex for that slug (dst must have the slug, enforced by the dep graph in Step 3). Backticks around the hex are optional -- the server accepts both forms and may re-serialize without them. Normalize backticks on compare. |

Also persist the map in the manifest for audit.

## Dependency-Conflict Handling

When a traversed dependency exists in the destination with the same natural key but a different definition:

- **upsert (default)**: classify the dep as `update`. The plan renders it as an update; on approval, the dep is overwritten with the source version. Show this prominently in the plan -- user should see that their `sync segment X` is about to change the definition of a dep.
- **create-only (`--create-only`)**: classify the dep as `conflict`. The plan lists every conflict and refuses to proceed. Instruct the user to either (a) re-run without `--create-only`, (b) resolve the deps manually, or (c) re-run with a narrower selector.

## Transitive Equivalence

By default, segment equality is **shallow**: `seg_src` matches `seg_dst` when their normalized non-reference fields match, regardless of whether referenced (INCLUDEd) segments agree.

Shallow equality is the right default for the dry-run plan because it keeps the plan focused on what the skill will write. But it can hide semantic drift: `seg_src` and `seg_dst` both contain `INCLUDE premier_customer`, but `premier_customer` itself has a different FilterQL in each account -- so `seg_src` and `seg_dst` behave differently even though they "match."

With `--deep`, perform a recursive equivalence check:

1. For each referenced slug in `seg_src.segment_ql`:
   1. Look up the same slug in destination.
   2. If missing, mark the referenced dep as `missing` (a blocker).
   3. If present, recursively normalize+compare `dep_src` to `dep_dst`.
4. If any referenced dep is `missing` or not equivalent, classify the parent as `differs-transitively` -- a distinct category from `update` (the parent's own normalized content is unchanged) and from `skip` (runtime behavior differs).
5. Render `differs-transitively` in the plan with the specific dep(s) that diverge, so the user can decide whether to also sync those deps.

Cycles: if the recursion reaches a segment already in the stack, treat it as equivalent for the cycle branch (avoids infinite recursion; same-structure cycles are rare but not impossible).

Performance: `--deep` adds O(number of referenced segments) extra GETs per segment. For large accounts use it on a narrow selector.
