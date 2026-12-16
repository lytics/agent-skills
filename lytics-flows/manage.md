# Manage

Use for existing flows: list, view, read a version, update, create a new version, change state, delete, and list step slugs. To design a new journey from scratch, use `build.md`.

## Endpoints

```bash
curl -sS -w '\n%{http_code}\n' "${LYTICS_API_URL:-https://api.lytics.io}/v2/flow/ui" \
  -H "Authorization: ${LYTICS_API_TOKEN}"
```

`{FLOW_ID}` is a flow's `flow_id` field. Its `id` field is `<flow_id>_<version>`, which the delete endpoints don't accept.

| Operation | Request |
|---|---|
| List flows | `GET /v2/flow/ui` (every version of every flow) |
| Get a flow | `GET /v2/flow/ui/{FLOW_ID}` (an array of every version) |
| Get one version | `GET /v2/flow/ui/{FLOW_ID}/{VERSION}` |
| Create flow | `POST /v2/flow/ui` (node/edge payload, see `build.md`) |
| Update, activate, drain | `POST /v2/flow/ui/{FLOW_ID}` with the whole flow object (see Update) |
| New version | `POST /v2/flow/ui/{FLOW_ID}?flush=true` (see New version) |
| Read a step's work | `GET /v2/flow/ui/{FLOW_ID}/step/{STEP_ID}/work` |
| Configure a step's work | `POST /v2/flow/ui/{FLOW_ID}/step/{STEP_ID}/work` (see `build.md` Step 6) |
| Publish a step's work | `POST /v2/flow/ui/{FLOW_ID}/step/{STEP_ID}/work/publish` |
| Test an event filter | `POST /v2/flow/ui/event-filter/test` (read-only, see `build.md`) |
| Delete every version | `DELETE /v2/flow/ui/{FLOW_ID}` -- **permanent, see below** |
| Delete one version | `DELETE /v2/flow/ui/{FLOW_ID}/{VERSION}` |
| List step slugs | `GET /v2/flow/state`: the step slugs used across the account's flows, as a sorted list of strings (not lifecycle states) |

## Reads

Execute immediately. Display the flow as a visual step chain (trigger -> steps -> exits, with condition labels and priorities on each branch). Each node's `validation_state.errors` says what still blocks it (e.g. `Please configure and activate a valid export`).

## Writes

All go through `references/confirmation-gate.md`. Write the node/edge (TranslatedFlow) format, never the internal `steps` model below.

### Update

This is the only way to change a flow, its `state` included. Never rebuild the payload from scratch.

1. `GET /v2/flow/ui/${FLOW_ID}` and take the version to change (normally the one with the highest `version`).
2. Edit that object in place: change only what the user asked for and keep every other field as returned, including ones this skill doesn't describe. On a draft the nodes and edges you send replace the stored ones, so a dropped field is deleted (a published step's `work_id` orphans its job; a wait's `delay_until_events` is gone).
3. Check every edge's `source`/`target` is an existing `sequence_id`, condition FilterQL is valid, and no `ab_test` node or edge `probability` is relied on (it is ignored; one branch gets every user).
4. Through the confirmation gate, POST the whole object to `/v2/flow/ui/${FLOW_ID}`, then compare the response with what you sent.

```bash
curl -sS -w '\n%{http_code}\n' -X POST "${LYTICS_API_URL:-https://api.lytics.io}/v2/flow/ui/${FLOW_ID}" \
  -H "Authorization: ${LYTICS_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data-binary @flow.json
```

What each state accepts:

| State | Accepts |
|---|---|
| `draft` | Any change. |
| `running`, `draining` | The same step ids only (adding, removing or renumbering a step is 400 `unable to alter existing flow version`). Applied: flow `label` and `description`, step labels, export `work_config`, condition edges, and `delay_condition`/`delay_until_enters` on a step that has a `delay` (these can be changed, not cleared); `delay_until_events` and timeout edges exactly as sent (leaving one out removes it); `state`. **Ignored, with a 200**: `delay`, `delay_until`, plain and fallback edges, and the trigger's settings. For those, create a new version. |

**Condition priority**: lower numbers are checked first, first match wins; the fallback edge (`"definition": ""`, `"priority": 1`) is used only when nothing else matches. When editing conditions, re-check the order.

### New version

Use when a running or draining version needs a change it ignores.

1. GET as in Update and take the highest `version`. Set `version` to that number + 1 and `state` to `"draft"`, then make the edits.
2. Through the confirmation gate, POST it to `/v2/flow/ui/${FLOW_ID}?flush=true`. `flush` turns each published step's live job into a draft `work_config` on the new version; it needs permission to read jobs (403 `Copying a step's live job into a draft requires permission to read jobs.`). Only one version can be a draft: 400 `multiple draft versions not allowed`.
3. Publish each export step's work and activate the new version (`build.md` Steps 6 and 7). The version that was running becomes `draining`.

### State changes

Change `state` with the Update steps above. Warn explicitly: `running` starts processing users; `draining` stops new entries and re-entries while users already in the flow finish. A version can never go back to `draft` (400 `unable to alter existing flow version`). Only one version can be `running`; activating one sets the previously running version to `draining`.

### Delete

`DELETE /v2/flow/ui/{FLOW_ID}` without a version hard-deletes **every version** of the flow, including a running one. There is no soft delete and no undo. Say so in the confirmation gate, and offer `DELETE /v2/flow/ui/{FLOW_ID}/{VERSION}` if the user only means one version.

```bash
curl -sS -w '\n%{http_code}\n' -X DELETE "${LYTICS_API_URL:-https://api.lytics.io}/v2/flow/ui/${FLOW_ID}" \
  -H "Authorization: ${LYTICS_API_TOKEN}"
```

## Flow states

| State | Meaning | Editable? |
|---|---|---|
| `draft` | Not active, not processing | Fully (see Update) |
| `running` | Actively processing users | Partly (see Update) |
| `draining` | Stopping gracefully: no new entries, remaining users processed | Same as `running` |
| `deleted` | Marked deleted. Not the result of `DELETE /v2/flow/ui/{FLOW_ID}`, which removes the flow outright | No |

## Entry conditions

| Condition | Meaning |
|---|---|
| `on_segment_entry` | Fires only when a user enters the segment (event-based) |
| `in_segment` | Fires for users currently in the segment (snapshot) |

## Errors to expect

Check the entry segment exists before creating or changing the trigger (`GET /v2/segment`); create it with the `lytics-audiences` skill. The `/v2` error (`.errors[0].message`) does not say which rule failed:

| Message | Cause |
|---|---|
| `Unable to parse flow json.` | The body is not valid JSON for the node/edge format. |
| `Unable to convert flow json.` | The body doesn't form a flow: an edge without `source`/`target` or pointing at a missing node, unparseable FilterQL, an invalid `delay_until` or one combined with `delay`, or (outside draft) no steps, no edge from the trigger, or a condition with an empty `definition` other than the fallback. Includes a body that is only `{"state": "running"}`. |
| `Invalid flow.` | `_segments` or `_flow_stages` in a step condition; `delay_until_events` combined with `delay_condition` or `delay_until_enters`; or, outside draft, an event wait without `stream`, a timeout edge on a step without a wait condition and a `delay`/`delay_until`, or a cycle. |
| `unable to alter existing flow version` | Steps added, removed or renumbered on a running or draining version, or `state` set back to `draft`. |
| `multiple draft versions not allowed` | Another version of the flow is already a draft. |
| `a flow named "..." already exists; choose a unique name` | Another flow uses that `label`. |
| `invalid entry condition` | `entry_condition` is not `in_segment` or `on_segment_entry`. |

## Reference: internal `/v2/flow` representation (read-only)

The internal flow model uses a `steps` array with `type_hint`. It is documented here only so you can recognise it when reading; **do not send it to `/v2/flow/ui`** -- writes use the node/edge format in `build.md`. Field names and units differ: here `delay` and `reentry_delay` are both integer nanoseconds, while the node/edge format takes `reentry_delay` in seconds.

```json
{
  "id": "flow_name",
  "label": "Display Name",
  "description": "What this flow does",
  "entry_segment_id": "segment_id",
  "entry_condition": "on_segment_entry",
  "reentry_allowed": false,
  "reentry_delay": 86400000000000,
  "state": "draft",
  "steps": [
    {"id": 1, "label": "Step 1", "type_hint": "work_export", "slug": "step_1", "next": 2,
     "work_id": "work_id", "work_config": {}},
    {"id": 2, "label": "Wait 24 hours", "type_hint": "delay", "slug": "delay_step", "next": 3,
     "delay": 86400000000000}
  ]
}
```

| `type_hint` | Meaning | Key fields | Node/edge equivalent |
|---|---|---|---|
| `work_export` | Export to external system | `work_id`, `work_config` | `export` node |
| `delay` | Wait before next step | `delay`, `delay_until`, `delay_condition`, `delay_until_enters`, `delay_until_events`, `timeout_next` | `delay` node; `timeout_next` is a timeout edge |
| `conditional` | Split by FilterQL condition | `split_conditions` | `conditional_split` node + edge conditions |
| `affinity` | Route by content affinity | `split_affinities`, `affinity_config_id` | `affinity_split` node + edge `affinity` |
| `ab_testing` | Random split by probability | `split_probabilities` | `ab_test` -- unsupported via `/v2/flow/ui` (probability ignored) |
| `work_export_exit` | Export on flow exit | `work_id`, `work_config` | `export_exit` node |

In this model, each step's `next` must point to an existing step `id`.
