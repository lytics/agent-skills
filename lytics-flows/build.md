# Build

Use when the user describes a campaign or journey to create: go from business intent to a validated node/edge flow, create it, configure its export steps, and activate it. Follow the advisor pattern: understand the goal, suggest a structure, iterate, then create.

## Flow format

`/v2/flow/ui` takes a **node/edge graph** (TranslatedFlow format):
```json
{"label": "Welcome Series", "description": "Three emails over 10 days", "nodes": [...], "edges": [...]}
```
- **`label`**: the flow's name. It must be unique in the account (400 `a flow named "..." already exists; choose a unique name`). Leave out `id` and `version` on create.
- **Nodes**: steps in the journey (trigger, delay/wait, export, conditional split, exit).
- **Edges**: connections between steps, optionally carrying a condition. Edge `probability` is ignored.

## Step 1: Understand the campaign goal

Classify the intent:
- "Welcome email series" -> trigger on segment entry, delays between emails.
- "Re-engagement campaign" -> trigger on lapsed users, conditional check, export.
- "Remind them unless they buy" -> a wait on a purchase event, capped by a delay, with a timeout edge to the reminder.
- "A/B test two offers" -> **not buildable here**: A/B split probabilities are ignored by the API (see A/B test below).
- "Multi-channel nurture" -> trigger, delays, conditionals, multiple export channels.

Ask:
- What triggers entry? (entering a segment, being in a segment)
- How many steps/touchpoints?
- Any branching logic? (VIP vs standard, engaged vs not)
- What timing between steps? Fixed delays, a time of day or weekday, or until something happens?
- Can users re-enter?

## Step 2: Verify the entry segment

```bash
curl -sS -w '\n%{http_code}\n' "${LYTICS_API_URL:-https://api.lytics.io}/v2/segment?table=user&sizes=true" \
  -H "Authorization: ${LYTICS_API_TOKEN}"
```

If no suitable segment exists, hand off to the `lytics-audiences` skill to create one, then continue.

## Step 3: Design the structure

Present a text diagram and iterate until the user is happy:

```
TRIGGER: On entry to "New Signups" segment
  |
  v
[Send Welcome Email] (export)
  |
  v
[Wait 3 days] (delay)
  |
  v
[Opened Welcome?] (conditional split)
  |           |
  YES         NO
  |           |
  v           v
[Send Offer] [Send Reminder]
  |           |
  v           v
[EXIT]       [EXIT]
```

## Step 4: Build the payload

### Nodes

**Trigger** (always `sequence_id: 0`):
```json
{
  "sequence_id": 0,
  "type": "trigger",
  "entry_segment_id": "segment-uuid-here",
  "entry_condition": "on_segment_entry",
  "reentry_allowed": false,
  "reentry_delay": 86400
}
```
- `entry_condition`: `"on_segment_entry"` fires when a user enters the segment (event-based, most common); `"in_segment"` fires for users currently in the segment (snapshot).
- `reentry_delay` is in **seconds**. Minimum 3600 (1 hour).
- `reentry_condition` (same two values) decides how a user who finished re-enters when `reentry_allowed` is true; it defaults to `entry_condition`.

**Export** (send to an external platform):
```json
{"sequence_id": 1000, "type": "export", "label": "Send Welcome Email", "work_config": {}}
```
`work_config` is configured separately after the flow is created, via the work endpoint (Step 6).

**Delay / wait** (`"type": "delay"`), set with one or more of these fields:
```json
{"sequence_id": 2000, "type": "delay", "label": "Wait 3 days", "delay": 259200000000000}
```

| Field | Waits for |
|---|---|
| `delay` | A fixed time passes. **Nanoseconds**: 1 hour `3600000000000`, 24 hours `86400000000000`, 3 days `259200000000000`, 7 days `604800000000000`. |
| `delay_until` | The next calendar slot after the user arrives: `{"kind": "time_of_day", "time_of_day": "09:00", "timezone": "America/New_York"}`, or the same with `"kind": "day_of_week"` and `"day_of_week": 0`-`6` (0 = Sunday). Use instead of `delay`, never both. |
| `delay_condition` | A FilterQL condition on the profile is true. |
| `delay_until_enters` | The user has entered every listed segment id. |
| `delay_until_events` | An event arrives after the user reached the step and matches any entry: `[{"stream": "web", "filter": "FILTER event = \"purchase\""}]`. The stream name ignores case; `filter` is FilterQL over the event's raw fields and is optional (no filter = any event on the stream). Cannot be combined with `delay_condition` or `delay_until_enters`. |

A step with a condition moves on as soon as the condition is met. Add `delay` or `delay_until` to cap the wait; without one it waits indefinitely. When the cap runs out first, the user follows the step's timeout edge (see Edges) if it has one, otherwise its normal edge.

Before building an event wait, check where the stream's events come from and what the steps after it need:
- **Only events collected live release a wait**: the JavaScript tag and the collect API (`/collect/json/{stream}`). Events written by an import job or sent to `/collect/bulk/{stream}` may never release one. Some accounts route those through a separate pipeline that flows don't watch, and the API doesn't show which accounts do. For a stream filled by an import, prefer a `delay_condition` on the field the import maps, and say why in the plan. A profile condition that is already true when the user arrives releases them at once. Build an event wait on an imported stream only if the user has seen one release on this account.
- **The event is not stored on the profile.** Steps after the wait see only the profile, so a conditional split can't branch on what the event contained, and can't tell a released user from one whose wait timed out. Use a timeout edge for that (see Edges and "Remind unless they buy").
- **Very large events can be missed.** A profile's new events reach its flows in batches of at most 64 KB, and an event that doesn't fit is skipped. An event over 64 KB never releases a wait, and a matching event in a large burst can be missed; the user then follows the timeout path.

Test an event filter on sample events before saving it (read-only; run immediately). `events` takes up to 50 events as `GET /v2/stream/{stream}/events` returns them:
```bash
curl -sS -w '\n%{http_code}\n' -X POST "${LYTICS_API_URL:-https://api.lytics.io}/v2/flow/ui/event-filter/test" \
  -H "Authorization: ${LYTICS_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data-binary @filter-test.json
```
Body `{"stream": "web", "filter": "FILTER event = \"purchase\"", "events": [...]}`; `.data.results[]` has `matches` per event, or an `error` for an event it could not test.

**Conditional split** (if/else):
```json
{"sequence_id": 3000, "type": "conditional_split", "label": "Opened Welcome?"}
```
Conditions live on the **edges**, not the node.

**A/B test** (`"type": "ab_test"`): **not supported through this API.** `/v2/flow/ui` ignores edge `probability`, so an `ab_test` node saves without error and then sends **every** user down a single branch. Do not build A/B splits; tell the user the split must be set up another way and verified before the flow runs.

**Exit**:
```json
{"sequence_id": 9999, "type": "exit"}
```

### Edges

Simple connection:
```json
{"id": "0-1000", "source": 0, "target": 1000, "type": "connected"}
```

Conditional split edge (FilterQL, see `references/filterql-grammar.md`):
```json
{
  "id": "3000-4000",
  "source": 3000,
  "target": 4000,
  "type": "connected",
  "condition": {
    "definition": "FILTER AND (email_opened = true) FROM user",
    "label": "Yes",
    "priority": 2
  }
}
```
**Lower** priority numbers are checked first, and the first matching condition wins, so give the most specific condition the smallest number. The default/fallback edge has `"definition": ""` and `"priority": 1`; it is taken out of the ordering and used only when no other condition matches.

Step conditions (`condition.definition`, `delay_condition`) cannot use `_segments` or `_flow_stages`: the save fails with 400 `Invalid flow.` To act on audience membership, use the entry segment or `delay_until_enters`.

Timeout edge (from a wait that has a condition and a `delay` or `delay_until`; taken when the cap runs out before the condition is met). For an event wait it is the only way to send released and timed-out users down different paths:
```json
{"id": "2000-5000-timeout", "source": 2000, "target": 5000, "type": "connected", "timeout": true}
```

### Step IDs

- Trigger is always `sequence_id: 0`.
- All other IDs are caller-assigned positive integers, unique within the flow.
- Convention: multiples of 1000 (1000, 2000, 3000) for readability.

### Validate before creating

- Every condition's FilterQL is valid, and none uses `_segments` or `_flow_stages`.
- No duplicate step IDs (regenerate if so).
- The entry segment exists.
- No other flow has the same `label` (`GET /v2/flow/ui`).
- No `ab_test` node and no edge relying on `probability`.

## Step 5: Confirm and create

Through `references/confirmation-gate.md`, show: the flow diagram, entry segment name and size, step count and types, timing summary, and the raw payload. Then:

```bash
curl -sS -w '\n%{http_code}\n' -X POST "${LYTICS_API_URL:-https://api.lytics.io}/v2/flow/ui" \
  -H "Authorization: ${LYTICS_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data-binary @flow.json
```

The flow is created in `draft` state (201). Use `.data.flow_id` as `{FLOW_ID}` from here on. `.data.id` is `<flow_id>_<version>`; the delete endpoints don't accept it (they find no flow by that name).

## Step 6: Configure export steps

For each export step, save its job configuration, then publish it, which creates the job. If the export needs a connection set up first, use the `lytics-integrations` skill.

```bash
curl -sS -w '\n%{http_code}\n' -X POST "${LYTICS_API_URL:-https://api.lytics.io}/v2/flow/ui/${FLOW_ID}/step/${STEP_ID}/work" \
  -H "Authorization: ${LYTICS_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data-binary @work.json
curl -sS -w '\n%{http_code}\n' -X POST "${LYTICS_API_URL:-https://api.lytics.io}/v2/flow/ui/${FLOW_ID}/step/${STEP_ID}/work/publish" \
  -H "Authorization: ${LYTICS_API_TOKEN}"
```

- The body is the job payload from `lytics-integrations` (`workflow`, `name`, `config`, `auth_ids`, ...). `config` keys the workflow doesn't know are dropped without an error, so compare the response with what you sent. `GET .../step/${STEP_ID}/work` reads it back.
- Once a step is published, the same POST updates its live job.
- Saving before publishing needs permission to update flows, publishing needs permission to create jobs, and changing a published step's job needs permission to update jobs. Otherwise expect a 403 such as `Updating this step's job requires permission to update jobs.`

## Step 7: Activate

Activation sends the whole flow back with `state` set to `running`. Sending only `{"state": "running"}` fails with 400 `Unable to convert flow json.`

1. `GET /v2/flow/ui/${FLOW_ID}` returns every version; take the one with the highest `version`.
2. Every node's `validation_state.valid` must be `true`. Otherwise show its `validation_state.errors` (e.g. `Please configure and activate a valid export`) and fix them first.
3. Through the confirmation gate (warn that the flow starts processing users), set `state` and POST the whole object:

```bash
curl -sS "${LYTICS_API_URL:-https://api.lytics.io}/v2/flow/ui/${FLOW_ID}" \
  -H "Authorization: ${LYTICS_API_TOKEN}" | jq '.data | max_by(.version) | .state = "running"' > flow.json
curl -sS -w '\n%{http_code}\n' -X POST "${LYTICS_API_URL:-https://api.lytics.io}/v2/flow/ui/${FLOW_ID}" \
  -H "Authorization: ${LYTICS_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data-binary @flow.json
```

An `in_segment` flow enrolls the segment's current members on activation; an `on_segment_entry` flow waits for new entries. Only one version of a flow can be `running`: activating a version sets the previously running one to `draining`.

## Common campaign patterns

Welcome series:
```
TRIGGER (on_segment_entry: "New Signups")
  -> [Send Welcome] -> [Wait 3d] -> [Send Tips] -> [Wait 7d] -> [Send Offer] -> EXIT
```

Re-engagement:
```
TRIGGER (in_segment: "Lapsed 30d")
  -> [Send Win-Back] -> [Wait 7d]
  -> CONDITIONAL (opened email?)
     YES -> [Send Discount] -> EXIT
     NO  -> [Send Final Notice] -> EXIT
```

Remind unless they buy:
```
TRIGGER (on_segment_entry: "Cart Abandoners")
  -> [Wait for a purchase event, up to 2d]
     purchase  -> EXIT
     (timeout) -> [Send Reminder] -> EXIT
```

Multi-channel nurture:
```
TRIGGER (on_segment_entry: "High Intent")
  -> [Send Email] -> [Wait 2d]
  -> CONDITIONAL (converted?)
     YES -> EXIT
     NO  -> [Push Notification] -> [Wait 3d]
           -> [Retarget on Facebook] -> EXIT
```
