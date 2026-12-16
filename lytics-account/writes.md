# Per-Type Writes

How each object type is written to the destination: segments, schema, flows, jobs, connections, data models, reference tables, templates, auth. Read before executing Step 7 for that type.

## Per-Type Writes

### Segments
Use the `lytics-audiences` skill conventions (`POST /v2/segment` for create, `PUT /v2/segment/{id}` for update, `DELETE /v2/segment/{id}` never). Before writing:
1. Rewrite any internal-ID references: slug-based `INCLUDE <slug>` is account-stable (no remap); hex-based `INCLUDE \`<hex>\`` must be rewritten to the destination's own hex for that slug (see [Cross-Reference Remapping](dependencies.md#cross-reference-remapping)).
2. Validate the FilterQL against the destination (`POST /api/segment/validate`). If validation fails in destination but passed in source, surface the error and halt -- typically a missing schema field dep that should have been caught in Step 3 ([dependencies.md](dependencies.md)).
3. Apply traceability append.
4. Write (POST for create, PUT for update).
5. Read-after-write verification (GET and diff; see [normalization.md](normalization.md#read-after-write-verification)).

### Schema Fields and Mappings
Before any schema write, determine the destination's schema-write mode (from the `lytics-schema` skill):

```bash
dst /api/account/setting/enable_schema_patches | jq '.data.value'
```

If it is `true`, the destination uses **schema patches**. Otherwise (`false`, `null`) use **direct publish**. Do not probe by listing patches: `GET /v2/schema/patch/{table}` returns 200 on every account, patch-enabled or not.

**Schema-patches path:**
1. Create one patch per sync run: `POST /v2/schema/patch/{table}` with `tag: "sync-from-<src>-<ISO8601>"` and a description listing the run context. The key is `tag`, not `name` -- the server ignores `name`, and `/apply` rejects a patch without a tag.
2. Add every schema field op to the patch via `POST /v2/schema/patch/{table}/{patch_id}/field`.
3. Add every mapping op via `POST /v2/schema/patch/{table}/{patch_id}/mapping`.
4. Add idconfig and rank ops ([sync-settings.md](sync-settings.md#idconfig-and-rank-are-schema-writes)).
5. Patch writes return 200 even for an invalid item, which then carries a `configuration_error`. Before Step 6's confirmation ([workflow.md](workflow.md)), `GET /v2/schema/patch/{table}/{patch_id}`, include its diff in the rendered plan, and list every `configuration_error` as a blocker: apply will refuse with 400.
6. On approval, `POST /v2/schema/patch/{table}/{patch_id}/apply`. `.data.id` is the new live version; verify against it with `?version_id=`.
7. On abort, `DELETE /v2/schema/patch/{table}/{patch_id}` to discard.

**Direct-publish path:**
Write fields, mappings, idconfig and rank to the draft, then publish once per run (`POST /v2/schema/{table}/publish`) with a tag like `account-sync-<src>-to-<dst>-<ISO8601>` and a description; both are required. Publish ships the **whole shared draft**, so put `dst GET /v2/schema/{table}/compare` in the plan and list any change the run did not make. A schema write is NOT complete until publish succeeds -- same rule as the `lytics-schema` skill. `.data.id` is the new live version; verify against it with `?version_id=`, since a GET without it reads the draft.

**Cloud Connect fields are not schema sync's to write.** Leave out every field and mapping whose `managed_by` is `Cloud Connect`, and say in the plan how many were left out: a data model creates them in the destination when it is created ([Data Models](#data-models)).

**Streams are not created**. Mapping copies require the source stream to exist in the destination. If a referenced stream is absent, classify the mapping as `conflict` with reason "source stream not present in destination" and surface it in Blockers.

### Flows
A flow write is the **whole** node/edge object (the `lytics-flows` skill), never a partial one: on a draft, the nodes and edges sent replace every stored step. Build it from the source:

1. `src /v2/flow/ui/{flow_id}` returns every version. Take the one with the highest numeric `version`, not the last element.
2. Strip `aid` (the server fills in the caller's; a foreign `aid` is rejected with 401), `created`, `modified`, `state_modified_at`. On create, also strip `id`, `flow_id` and `version`.
3. Remap, via the in-run maps:
   - trigger node (`sequence_id` 0) `entry_segment_id`, and every node's `delay_until_enters[]`: segment ids, via the segment map;
   - FilterQL in `edges[].condition.definition` and `nodes[].delay_condition`: hex-ID `INCLUDE`s, same rules as segment `segment_ql`;
   - `nodes[].delay_until_events[].stream`: must exist in dst (`GET /v2/stream/names`), else a blocker.
   A segment with no mapping (not copied, not in dst by slug) is a blocker.
4. Export steps: a node's `work_id` names a job the flow created in the source, which means nothing in the destination. For each node with a `work_id`, read `src /v2/flow/ui/{flow_id}_{version}/step/{sequence_id}/work`, clear its `id`, remap its `auth_ids` and `config` references as for a job ([Jobs](#jobs)), put it in the node's `work_config`, and drop `work_id`. The destination creates the step's job when the user publishes the step's work (`lytics-flows`).
5. State: write `state: "draft"`. Source `running` is never copied as `running`. Surface this in the plan.
6. Apply traceability append to `description`.
7. Write:
   - Create: `dst POST /v2/flow/ui`. A `label` already in use is 400 `a flow named "<label>" already exists; choose a unique name`.
   - Update: read `dst /v2/flow/ui/{flow_id}` and take the highest `version`. If it is `draft`, send that `id`, `flow_id` and `version` and POST to `/v2/flow/ui/{flow_id}`; a dst node's `work_id` you don't send detaches its job, so list those steps in the plan. If it is `running` or `draining`, its steps can't change (400 `unable to alter existing flow version`): write a new draft version instead, with `version` set to that number + 1. Another draft version already present is 400 `multiple draft versions not allowed`; surface it as a blocker.
8. Live-promote only when the user explicitly asks, through the `lytics-flows` activation steps: publish each export step's work, then POST the whole object again with `state: "running"`. A body of only `{"state": "running"}` is rejected with 400.

### Jobs
A job whose `config.flow_progress` is set belongs to a flow step: never sync it as a job; it travels with its flow ([Flows](#flows)). Before writing any other job:
1. Remap Lytics segment ids in `config` via the segment map: `segment_id`, `segment_ids[]`, `additional_membership_segment_ids[]`. `segments[]` holds Lytics segment ids on some workflows and the vendor's lists on others: remap only values that match a source segment id. `audience_id` is the vendor's audience, not a Lytics segment: never remap it, and flag it in the plan, since a copied value points the destination job at the source's vendor audience.
2. Resolve `auth_ids`: look up each by `(label, type)` in the destination. If any is missing, treat the job as blocked and surface an auth blocker in the plan.
3. **Remap `config.template_id` (and `config.enrichment_template_id`) via the in-run template map** when it matches a template in the source's `GET /v2/template`. Any other value is a Lytics-managed default (e.g. `ga4_measurement_protocol`) and copies as-is. If the source template isn't in the destination map, halt with a blocker (the template should have synced earlier in topological order; if it didn't, it was excluded from the selector).
4. Copy the rest of `config` as-is, with a **"review config carefully"** note on the job's op line. Job configs are workflow-specific; the skill does not attempt to understand every workflow.
5. Never auto-start a job. `POST /v2/job` **starts the job immediately unless `?run_job=false` is passed** (`run_job` defaults to `true`), so a synced export would begin sending to the destination platform the moment it is created. Always create with `?run_job=false` and let the user start it via `lytics-integrations` separately. Surface this in the plan.
6. Apply traceability append.
7. Write via `POST /v2/job?run_job=false` or `PUT /v2/job/{workflow}/{id}`, always the complete object -- never a partial body. An update clears `description`, the quiet-window fields and `expires_at` when the body omits them, and a sent `config` replaces the stored one. Today it also resets `hidden`, `verbose_logging` and `meta` whatever the body says; say so in the plan for any job that has them set.
8. Both create and update read `config` through the workflow's own config shape and silently drop keys it doesn't know. Diff the returned `.data.config` against what was sent and report every dropped key.

### Connections
1. Resolve each of the connection's top-level `auth_ids` in the destination by `(label, type)`. If one is missing, block.
2. Create: `dst POST /v2/connection` with `label`, `description` (traceability append), `provider_slug`, `connection_config_slug`, the remapped `auth_ids` and the source `config`. `config` names the warehouse (`project`, `dataset`, `database`, ...): copied as-is, the destination connection reads the source's warehouse. Flag that on the op line so the user can say whether that is intended.
3. Update: `dst PUT /v2/connection/{id}` changes only `label`, `description` and `auth_ids`; the API ignores `config`. A connection whose `config` or `connection_config_slug` differs between the accounts can't be brought in line by sync: classify it `conflict` with that reason and list it in Blockers.

### Data Models
Only v2 data models (`is_v2: true`) are synced; a legacy data model in the source is a blocker. A data model writes after its connection, and after the schema phase has published every field its `mappings` target ([dependencies.md](dependencies.md)).

1. Resolve `connection_id` through the connection map. A connection missing from the destination is a blocker.
2. Build the body from the source's top-level settings: `is_v2: true`, `name`, `slug`, `description`, `sql`, `joined_to`, `create_profiles`, `activated_fields`, `mappings`, `run_schedule`, and the remapped `connection_id`. Don't also send `config`: when it is present the API ignores the top-level settings.
3. `sql` is copied verbatim and runs against the destination's connection. If the two accounts' connections read different projects, datasets or schemas, the table names in it may need changing: put a **"review SQL"** note on the op line.
4. Create: `dst POST /v2/datamodel` with `status: "disabled"`, whatever the source's status. An enabled data model starts syncing warehouse rows into the destination's profiles, and creates profiles when `create_profiles` is true; say so in the plan and leave enabling to the user (the `lytics-integrations` skill, `data-models.md`). With activated fields, create runs the query against the destination's warehouse to type them, so a query that fails there fails the create.
5. Update: `dst PUT /v2/datamodel/{id}` with every setting from step 2 except `slug`, `connection_id` and `status`. Each setting sent replaces that setting whole, so send them all, complete. Leave the destination's `status` alone. Two differences can't be written and are `conflict`s: `joined_to.foreign_table` (the API refuses to change the target table) and a destination `connection_id` other than the remapped source one (the API ignores `connection_id` on update; the fix is to recreate the data model in the destination by hand).
6. `mappings` need schema publish permission on the destination token: without it create and update are 403 `... User is not authorized to manage datamodel mappings.`
7. Read-after-write: GET, normalize ([normalization.md](normalization.md)), diff.
8. Creating the data model publishes its own schema fields in the destination: `cc_<slug>_<column>` for each activated field and the membership field `cc_<slug>`, all with `managed_by: "Cloud Connect"`. They belong to the data model, so schema sync never writes them ([Schema Fields and Mappings](#schema-fields-and-mappings)).

### Reference Tables
A reference table writes after its connection and before every template that declares it ([dependencies.md](dependencies.md)). Its rows are not copied: the destination fills the table by running the query itself.

1. Resolve `connection_id` through the connection map. A connection missing from the destination is a blocker, and so is every template that declares the table.
2. Build the body from the source: `name`, `slug`, `description`, `sql`, `lookup_key`, `columns`, `schedule`, the remapped `connection_id`, and `sql_dialect` when the source has one.
3. `sql` is copied verbatim and runs against the destination's connection. If the two accounts' connections read different projects, datasets or schemas, the table names in it may need changing: put a **"review SQL"** note on the op line.
4. Create: `dst POST /v2/reftable` with the source's `sync_enabled`. A sync only reads the warehouse into the table and touches no profiles, and a destination template that declares the table reads nothing until it has synced. With `sync_enabled: true` the first sync starts right away; say so in the plan. A source table with sync off has no rows in the destination until someone runs a sync (the `lytics-integrations` skill, `reference-tables.md`).
5. Update: `dst PUT /v2/reftable/{id}` with every field from step 2 except `slug`, sending `description` and `columns` even when empty and `schedule` complete (it replaces all four keys). Leave `sync_enabled` out so the destination keeps its own. A changed query, key or column set takes effect at the destination's next sync; say so in the plan rather than starting one.
6. Read-after-write: GET, normalize ([normalization.md](normalization.md)), diff.

### Templates
Templates (the `lytics-integrations` skill) are referenced by jobs via `config.template_id`. Templates therefore sync **before** any dependent job; the topological sort enforces this naturally via the dep edge added in Step 3 ([dependencies.md](dependencies.md)).

1. **Resolve destination by `(name, type)`** (`GET /v2/template`, filter). List and `GET /v2/template/{id}` return metadata only: `name`, `description`, `type`, `target`, `field_filter`, `desired_format`, `reference_tables`.
2. **Read the source body** from `GET /v2/template/{id}/definition` (a string in `.data`), on both sides.
3. **Compare metadata and body.** `target`, `field_filter`, `desired_format` and `reference_tables` are part of the template; a difference in any of them is an update. Each slug in `reference_tables` is a dependency node written before the template ([Reference Tables](#reference-tables)). If one is blocked, block the template too: the write would return 400 `Reference table "<slug>" does not exist.`
4. **Normalize source body on both sides** before diff:
   - Strip trailing whitespace per line
   - Normalize line endings to `\n`
   - Strip trailing blank lines
   - Strip server-assigned fields (`id`, `aid`, `account_id`, `author_id`, `created`, `updated`)
5. **Classify**: equal -> `skip`; differ -> `update` (or `conflict` under `--create-only`); missing in dst -> `create`.
6. **Write** -- metadata in the query string (URL-encoded; `field_filter` and `reference_tables` comma-separated), body raw via `--data-binary` with `Content-Type: text/plain` (see the `lytics-integrations` skill Probing Notes):
   - Create: `POST /v2/template?name=<>&type=<>&description=<>&target=<>&field_filter=<>&desired_format=<>&reference_tables=<>` (201).
   - Update: `PUT /v2/template/{id}?...` with the same parameters. An omitted or empty parameter keeps the stored value, so an update cannot clear `description`, `target`, `field_filter` or `desired_format`; read-after-write shows it. `reference_tables=` present but empty does clear the list.
7. **Read-after-write**: GET the metadata and `/definition` back, re-normalize, expect zero diff. If the server normalized whitespace differently than we did, record `server_normalized` (not `server_drift`).
8. **Update the in-run map** `(template, name, type) -> dst_id` so dependent jobs can remap `config.template_id` later in the topological order.

If a job's `config.template_id` references a source template that doesn't exist in the destination map (e.g., the user selected the job but excluded the template from the selector), halt with a blocker:
> "Job `<job-name>` references template `<src_template_name>` (`<src_template_id>`) which is not present in the destination. Re-run with `sync template <src_template_name> from <src> to <dst>` first, or include the template in your selector."

### Auth Providers
Auth is the trickiest type. Behavior:
- **Match-first**: For every auth referenced by any copied object, look up destination by `(label, type)`. If found, use its ID and proceed.
- **Missing auth**: halt before Step 7 ([workflow.md](workflow.md)) with a blocker listing:
  ```
  Destination is missing the following auth providers:
    - salesforce_prod (type: oauth_salesforce)
    - shopify_main    (type: apikey_shopify)

  Create them in the destination (UI, or the lytics-integrations skill),
  then re-run this sync.
  ```
- **Credentials cannot be copied.** No `/v2/auth` read returns an auth's `config`, so the source's secrets are never available to copy. `sync auth` creates only from values the user supplies: `dst POST /v2/auth/{v2_type}`, where `{v2_type}` is the kebab-case auth type from `GET /v2/provider` -> `auths[].v2_type` (e.g. `header-param-auth`; the snake_case name is 404 `could not find auth type <...>`). Body: `type` (the auth's name), `label`, `provider_slug` (or `provider_id`), and `config` with the user's values. A missing or wrong provider is 400 `That provider id was not found`. OAuth auths are always blockers: they need a completed authorization in the destination.

## Write-Format Notes

### `is_public` / `public_name` Interdependence

- Setting `is_public: true` auto-populates `public_name` from the slug. Sending your own `public_name` alongside `is_public: true` may or may not be respected.
- Toggling a segment from public -> private via `PUT /v2/segment/{id}` with `is_public: false` does NOT clear `public_name`. The value persists. Probably intentional (external references may depend on it) but worth being aware of.

### Tag / Identifier Format Rules

- Schema patch and publish tags are **kebab-case** by convention; the server checks only that a patch tag is at most 264 characters. Replace `:` with `-` before using an ISO timestamp as part of a tag (e.g., `2026-04-16T20-38-25Z`).
- Segment `slug_name` must be URL-safe; the skill copies it verbatim from source.
- Stream names are case-sensitive and must match exactly.
