---
name: lytics-integrations
description: "Lytics CDP: plan, set up, manage and debug data integrations -- choose a provider and workflow, map fields, create auth and connections, set up Cloud Connect data models (warehouse SQL synced onto profiles) and reference tables (warehouse lookup tables templates read), run the job lifecycle (create, update, pause, resume, bounce, kill, logs), build and test webhook templates, and trace why a user was or wasn't exported. Use when the user wants to connect a platform (Facebook, Google, Salesforce, Klaviyo...) for import, export, enrichment, audience sync or conversion API (CAPI); wants integration or field-mapping advice or an end-to-end setup; wants to manage connections, auth credentials, or Cloud Connect data models or reference tables (BigQuery, Snowflake, Redshift); wants to manage jobs or check job status and logs; wants to send triggers or enrichment to a custom webhook (Qualtrics, Slack, a custom CRM) or edit or test webhook templates; or asks why a profile did or didn't reach a destination."
license: MIT
---

# Lytics Integrations

Everything between "I want to connect X" and a running job: picking the provider and workflow, field mapping, auth credentials, connections to external data sources, webhook templates for custom destinations, the job lifecycle (create, update, pause, resume, bounce, kill, logs), and debugging why one user did or didn't reach a destination. Integrations are layered: **Provider** (what platform) -> **Auth** (how to authenticate) -> **Connection** (optional, for data-source integrations) -> **Job** (runs one workflow), or, for a warehouse, -> **Data model** (a scheduled SQL query whose rows land on profiles) or **Reference table** (a scheduled SQL query stored as a lookup table that webhook templates read by key).

## Before you start

- Credentials: `references/auth.md`.
- Request conventions, URL-encoding and the `/v2` error shape (`.errors[0].message`): `references/api.md`.
- Every create, update, delete and lifecycle command goes through `references/confirmation-gate.md` (pause/resume may use a brief confirmation; kill needs explicit confirmation).
- Never log or display full credential values. OAuth cannot be completed from the CLI: send the user to the Lytics UI, then pick up the new `auth_id` via `GET /v2/auth`.

## Gotchas

- **Create starts the job.** `POST /v2/job` and `POST /v2/job/{workflow}` default `run_job` to `true`, so an export begins sending data the moment it is created. Say so in the gate; pass `?run_job=false` to create it without running.
- **Job update is a full replace, not a merge.** Omitted `description`, quiet-window fields and `expires_at` are reset; today an update also resets `hidden`, `verbose_logging` and `meta` whatever the body says. A sent `config` replaces the stored one wholesale, and config keys `/v2/job` does not know for that workflow are dropped without an error. GET the job, edit only what was asked, PUT the whole object back, then compare the returned `config` with what you sent.
- **Workflow and auth names have two spellings.** Responses use snake case (`webhook_triggers`, `header_param_auth`). The `?workflow=` filter and `GET /v2/job/{workflow}/{id}` need kebab case (`webhook-triggers`), and `POST /v2/auth/{type}` needs the provider's `auths[].v2_type` (e.g. `header-param-auth`); the snake form returns 404. List workflow slugs with `GET /api/workflow`.
- **Kill is a delete.** `POST /v2/job/{id}/kill` soft-deletes the job; it drops out of the job list and there is no API to undelete it. Offer pause as the reversible alternative.
- **Status values** are `running`, `sleeping`, `paused`, `pausing`, `initializing`, `failed`, `completed`, `deleted`, `deleting`, `unknown`, `fault-N`. Match faults by the `fault` prefix; the API never returns `runnable`, `fault` or `killed`.
- **Killed jobs are hidden by default.** List them with `show_all=true` (or `show_deleted=true&show_completed=true`); `show_deleted` alone does not show them. `/v2/job/logs` (account-wide) also excludes killed jobs.
- **`sleep_until` is only on the list.** `GET /v2/job/{id}` omits it; use `GET /v2/job?show_state=true`. With `drop_events_during_quiet_window: true`, quiet-time events are dropped, not queued.
- **Data models: send `"is_v2": true`.** Without it `POST /v2/datamodel` creates a legacy data model. A data model update replaces each setting it carries whole (`run_schedule`, `joined_to`, `mappings`), and `run_frequency` is case-sensitive (`Daily`, not `daily`) ([data-models.md](data-models.md)).
- **Reference tables hold at most 100,000 rows** (64 MB, 64 KB a row). A bigger result fails the sync and keeps the old rows; count first with `POST /v2/connection/{id}/count`. `schedule` on update replaces all four keys, and a table a template declares can't be deleted ([reference-tables.md](reference-tables.md)).
- **A connection's `config` can't be updated.** `PUT /v2/connection/{id}` changes only `label`, `description` and `auth_ids`; a different project or dataset needs a new connection.
- **Webhook templates:** update is `PUT /v2/template/{id}` (POST is 405); a template that threw still returns HTTP 200 with the error in `data`; `GET /v2/template/{id}/definition` returns the source. js1 entry point is `function template(data)`.
- **Webhook job config has no `headers` field** -- headers live on the webhook auth referenced by `auth_ids[]` (`header_param_auth`, or `linked_auth` to send another provider's credentials). Live names are `segment_ids`, `audience_events` (`""`/`enters_only`/`exits_only`), `do_not_retry` (array of ints), `withbackfill`.

## Modes

Read the mode file before acting in that mode.

| Mode | When | File |
|---|---|---|
| advise | Choosing a provider/workflow, weighing tradeoffs, planning field mappings, checking a segment for an export | `advise.md` |
| setup | End-to-end creation: auth -> connection -> job, in dependency order, behind one gate | `setup.md` |
| connections | List/get/create/update/delete connections and auth providers, list providers, scan a connection or read its schema | `connections.md` |
| data-models | List/get/create/update/delete Cloud Connect data models, run one now, read its logs and health | `data-models.md` |
| reference-tables | List/get/create/update/delete Cloud Connect reference tables, sync one now, look up or browse rows, see which templates use one | `reference-tables.md` |
| jobs | List/get/create/update jobs, pause/resume/bounce/kill/release, job logs | `jobs.md` |
| webhook-templates | Send triggers/enrichment to a custom webhook; list/get/create/update/delete/test templates; build one from the destination's docs | `webhook-templates.md` (+ `webhook-templates-reference.md`) |
| export-debug | Why one user was or wasn't exported: segment -> job status -> quiet window -> flow step -> logs (read-only) | `export-debug.md` |

A specific, well-defined request ("create a job with workflow X and auth Y") goes straight to `jobs` or `setup`. Bringing warehouse rows onto profiles on a schedule goes to `data-models`; a warehouse lookup table that a webhook template reads by key (a product catalog, store list, region codes) goes to `reference-tables`. Both come after `connections` if the warehouse has no connection yet. A request that involves choosing a workflow, mapping fields, or a new integration from scratch starts in `advise`, then continues in `setup`. An existing export that is failing or sending fewer users than expected goes to `export-debug`; a custom webhook destination goes to `webhook-templates`, which hands off to `connections` and `jobs`.

## Related skills

- `lytics-audiences` -- the export needs a segment that does not exist yet, or the user wants help choosing the audience.
- `lytics-schema` -- look up or add the Lytics fields an import or data model maps into, or an export maps from.
- `lytics-profiles` -- explain why a user is not in an export's segment, or pull a real profile to test a webhook template.
- `lytics-flows` -- an export driven by a flow step, when the user's flow position is the question.
- `lytics-account` -- copy jobs, connections, data models, reference tables or auth from one account to another.
