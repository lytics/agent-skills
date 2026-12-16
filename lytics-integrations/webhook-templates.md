# Webhook templates

Use to send audience triggers or enrichment requests to a custom webhook destination (Qualtrics, Slack, a custom CRM, ...), or to list, get, create, update, delete or test webhook templates. A template is the server-side transform that reshapes a user profile into the body the destination expects.

The headline flow is `build`: the user names a destination or pastes a docs URL; you fetch its API docs, infer payload + headers + auth model, draft a template, iterate against `POST /v2/template/test` without saving, save it, and emit a webhook job payload. This mode never creates auths, connections or jobs itself: after the save, hand off to `connections.md` (auth) and `jobs.md` (job).

Two webhook workflows:
- **`webhook_triggers`** (default): event-based; fires on segment enter/exit.
- **`webhook_enrichment`**: request/response; sends a profile and lands the response in a stream.

API quirks, the job payloads and error handling are in `webhook-templates-reference.md` -- read it before emitting a job payload or when a call misbehaves.

## Operations

| Operation | Request |
|---|---|
| list | `GET /v2/template` |
| get | `GET /v2/template/{id}` -- metadata |
| source | `GET /v2/template/{id}/definition` -- the template source, as a string in `data` |
| create | `POST /v2/template` -- metadata in the query string, raw source as the body |
| update | `PUT /v2/template/{id}` -- **PUT, not POST** (the API reference is wrong) |
| delete | `DELETE /v2/template/{id}` |
| test | `POST /v2/template/test` (unsaved source) or `POST /v2/template/{id}/test` (saved), with `--profile=<field>=<value>`, `--synthetic` or `--json=<file-or-paste>` |
| build | `<destination-name or docs-URL>`, trigger (default) or enrichment workflow |
| draft | Same as build, but stops before the save |

Reads (list, get, source) run immediately; show templates as a table of id, name, type, description, updated. Writes (create, update, delete, and the save in `build`) go through `references/confirmation-gate.md`: show the full payload (raw source plus query-param metadata) and the resolved curl, and require an explicit `yes`. A test needs no confirmation (it only renders; nothing is sent to the destination); render the response inline.

**list / get return metadata** (`id`, `name`, `type`, `description`, `target`, `field_filter`, `desired_format`, `reference_tables`, `created`, `updated`, `author_id`). Read the source with `GET /v2/template/{id}/definition` before editing a saved template.

### Create and update

```bash
curl -sS -X POST \
  "${LYTICS_API_URL:-https://api.lytics.io}/v2/template?name=${NAME}&type=${TYPE}&description=${DESCRIPTION}" \
  -H "Authorization: ${LYTICS_API_TOKEN}" \
  -H "Content-Type: text/plain" \
  --data-binary @template.js
```

- Metadata (`name`, `type`, `description`, optional `desired_format` and `reference_tables`) goes in the **query string**; the template source goes in the **body** as raw text (`text/plain` works for `js1` and `jsonnet`).
- `type` enum: `js1`, `jsonnet`, `handlebars`. The API reference omits `js1`, but production accepts it.
- `desired_format` (optional) is a JSON sample of the destination's expected payload, URL-encoded, stored with the template. `/test` does not use it.
- `reference_tables=<slug>,<slug>` (at most 5) lets the template read those reference tables (see Template language). An unknown slug returns 400 `Reference table "<slug>" does not exist.` Only templates with an empty (payload) or `enrich` target can declare tables. To create a table or check its rows, see [reference-tables.md](reference-tables.md).
- Update is the same request with `-X PUT` to `/v2/template/{id}?...`. Omitted query params and an empty body keep the stored values; an empty `reference_tables=` clears the list. `POST` on that route returns `405 Method Not Allowed` (`Allow: GET, OPTIONS, DELETE, PUT, HEAD`). Don't "correct" it back to POST.

### Test

```bash
jq -n --rawfile src template.js '{
  template_type: "js1",
  template_definition: $src,
  job_config: {audience_events: "enters_only", webhook_url: "https://example.com/webhook"},
  entity: {email: "test@example.com", first_name: "Ada", last_name: "Lovelace", _segments: ["high_value_customers"]}
}' > test.json
curl -sS -X POST "${LYTICS_API_URL:-https://api.lytics.io}/v2/template/test" \
  -H "Authorization: ${LYTICS_API_TOKEN}" \
  -H "Content-Type: application/json" \
  --data-binary @test.json
```

For a saved template, `POST /v2/template/{id}/test` with the same body minus `template_type` and `template_definition` (sending both an id and a definition returns 400). Synthesize `job_config` from a stripped-down version of the eventual webhook job config (field names in `webhook-templates-reference.md`) so the template runs against the config it will see in production. Optional: `reference_tables` (unsaved source only; a saved template uses its own), and `sample_segments` -- `{"as": "entity", "names": ["High Value"]}` puts slugs derived from the names in `_segments`, `"as": "env"` sets `ly_segment_association` instead. Response: `{data: "<rendered string>", status: 200, request_id: "..."}` -- the rendered string is the body that would be POSTed to the destination.

| Test source | Flag | How |
|---|---|---|
| Real profile | `--profile=<field>=<value>` | `GET /api/entity/user/<field>/<value>` (the `lytics-profiles` skill); use the returned profile as `entity` |
| Synthetic profile | `--synthetic` | Omit `entity`: the server fills a dummy profile from the account's user schema (`GET /v2/template/testing/entity` returns one to inspect) |
| User-supplied JSON | `--json=<file-or-paste>` | Accept a literal JSON entity blob; validate it parses |

Test-endpoint quirks:
- **A template that threw still returns HTTP 200**: `{data: "<error message>", status: 200}`. Inspect `data` for the prefix `"evaluating snippet: RUNTIME ERROR"` (jsonnet) or `"error executing javascript template:"` (js1). A js1 source with no `template` function ends in `js template must define a function named 'template'`.
- A template that returns `{"ly_template_error": "<reason>"}` comes back as `data: "<reason>"`.
- `job_config` missing or `{}` -> the runtime does not pass `ly_job_config` as a global, and an unguarded `JSON.parse(ly_job_config || "{}")` throws `ReferenceError: ly_job_config is not defined`. `/test` never passes `ly_auth_config`. Guard as in the Step 5 scaffold.

## Template language

Default to `js1` (JavaScript). The js1 runtime expects the entry point **`function template(data) { ... }`** -- not `transformData`, which appears in some external docs but does not match the runtime. Globals: `ly_auth_config` and `ly_job_config` (both JSON strings; parse defensively). Helper: `hmacSha256(message, key)` for signed requests.

- **Skip a user**: return `{"ly_template_error": "<reason>"}`. The webhook job omits that user and its log names the reason.
- **Reference tables** (declared with `reference_tables`, listed at `GET /v2/reftable`): js1 `lytics.ref.get(table, key)` (`null` for a missing key), `lytics.ref.getMany(table, keys)`, `lytics.ref.columns(table)`; jsonnet `lyt.ref.get(...)` etc. after `local lyt = import 'lytemplates.libsonnet';`; handlebars `refGet`, `refGetMany`, `refColumns`.

**Do not pivot languages without confirming.** If js1 returns an error you cannot explain, do not silently switch to `jsonnet`. Diagnose first: confirm the function is named `template`; run `/test` against an existing js1 template on the same account to rule out platform issues. Switch to `jsonnet` only after surfacing the failure and getting explicit approval -- the switch rewrites the whole template body.

Use `jsonnet` when the user explicitly requests it, when the destination needs a feature easier in jsonnet (heavy use of `event.inSeg`, `event.segSlug`, etc.), or when the user approved the switch after a confirmed js1 runtime issue.

## Build flow

### Step 1: Identify the destination

Input is a name ("Qualtrics", "Slack"), a docs URL, or a free-form description ("post a Slack message to #alerts when a user enters segment X"). For a bare name, `WebSearch` for `<destination> webhook events API reference` and confirm the top result with the user before continuing.

### Step 2: Fetch the destination docs

`WebFetch` the destination's API reference and extract:
- HTTP method and URL pattern (note path parameters).
- Required headers (auth header style, `Content-Type`, signature/HMAC headers).
- Request body shape -- a full JSON example, nesting, required vs optional fields.
- Auth model (API key in header, bearer token, HMAC-signed body, OAuth).
- Rate limits and non-retry status codes (for the job's `do_not_retry`).

Paywalled, rate-limited, JS-rendered or empty page: ask the user to paste the relevant section.

### Step 3: Pull sample profile context

Ground field references in the real schema: a real profile via the `lytics-profiles` skill (user gives identity field + value), or the field list via the `lytics-schema` skill (`GET /v2/schema/user/field`). Confirm every Lytics field the draft references exists.

### Step 4: Show the inferred payload and headers

Let the user correct this before drafting code, and call out everything they must supply (datacenter, subscription ids, secret values):

```
Destination: Qualtrics XM Events API
Method: POST
URL pattern: https://{datacenter}.qualtrics.com/eventsubscriptions/{subscription}/events
Headers:
  - X-API-TOKEN: <secret>            -> needs auth provider
  - Content-Type: application/json
Body shape:
  { "events": [ { "type": "...", "user": { "email": "..." }, "data": { ... } } ] }
Auth model: API key in X-API-TOKEN header
Non-retry status codes: 400, 401, 403, 404
```

### Step 5: Draft the template

```javascript
// Drafted for <destination> on <YYYY-MM-DD>
function template(data) {
  // ly_auth_config / ly_job_config may be undefined globals at runtime
  // (e.g. when /test is called with an empty job_config). Always guard.
  var auth = {};
  var job  = {};
  try { if (typeof ly_auth_config === "string" && ly_auth_config) { auth = JSON.parse(ly_auth_config); } } catch (e) {}
  try { if (typeof ly_job_config  === "string" && ly_job_config)  { job  = JSON.parse(ly_job_config);  } } catch (e) {}

  return {
    events: [
      {
        type: "user_segment_enter",
        user: { email: data.email || "" },
        data: {
          first_name: data.first_name || "",
          last_name:  data.last_name  || "",
          ltv:        data.ltv        || 0
        }
      }
    ]
  };
}
```

Conventions:
- Entry point is `template`, not `transformData`.
- Use `data.<field>` only for fields confirmed in Step 3.
- Defaults: `|| ""` for strings, `|| 0` for numbers, `|| []` for arrays -- webhook destinations rarely tolerate `null`.
- Always guard `ly_auth_config` / `ly_job_config` with a `typeof === "string"` check plus `try/catch`.
- `hmacSha256(message, key)` if the destination signs requests.
- A header comment line for traceability.

Show the source and iterate on feedback in memory; do not write to the API yet.

### Step 6: /test loop

Test the unsaved source with `POST /v2/template/test` (see Test), revise on feedback, and re-test until the rendered output looks right. Nothing is written to the account until Step 7.

### Step 7: Save

Once tests pass, ask for the final name and description, then `create` the template -- full payload through the confirmation gate. Optionally set `desired_format` to the body shape inferred in Step 4 (URL-encoded). Capture the returned `id`.

### Step 8: Emit the job payload and hand off

Check the live config shape first (`webhook-templates-reference.md`), then print the full webhook job payload with `template_id` filled in, inferred values (`webhook_url`, `http_method`, `do_not_retry` from the rate-limit docs), and placeholders for the rest (`auth_ids: ["<TODO: auth id from connections.md>"]`, `segment_ids: ["<segment_id>"]`). Headers inferred in Step 4 go on the auth provider, not the job. Then hand off explicitly:

> Template saved as `<final_name>` (`<template_id>`). To wire up the job:
> 1. Create a `header_param_auth` webhook auth for the destination (`POST /v2/auth/header-param-auth`, see `connections.md`). Put every header the destination needs (`X-API-TOKEN`, `Content-Type`, ...) in `webhook_request_headers` as `key: value` lines, one per line. Capture the returned `auth_id`.
> 2. Create the job with the config below (`jobs.md`), substituting that `auth_id` into `auth_ids[]`. Lytics auto-injects the auth's headers into every outgoing request at runtime -- the job config itself has **no `headers` field**.

A destination returning 401 from the live job is an auth problem, not a template problem: fix the auth provider (`connections.md`).
