# Manage

Use to browse or change schema fields, mappings, identity configuration, and field rankings, and to publish those changes (directly or through a schema patch).

## Reads (execute immediately)

| Call | Returns |
|---|---|
| `GET /v2/schema` | All schemas (tables) |
| `GET /v2/schema/{table}` | One schema |
| `GET /v2/schema/{table}/field` | All fields |
| `GET /v2/schema/{table}/fieldnames` | Field names only |
| `GET /v2/schema/{table}/field/{field_id}` | One field |
| `GET /v2/schema/{table}/mapping` | All mappings |
| `GET /v2/schema/{table}/mapping/{mapping_id}` | One mapping |
| `GET /v2/schema/{table}/idconfig` | Identity configuration |
| `GET /v2/schema/{table}/rank` | Field rankings |
| `GET /v2/schema/{table}/compare` | The pending (unpublished) draft diff |
| `GET /v2/schema/{table}/version` | Schema versions: `id`, `version_number`, `tag`, `description` |
| `GET /v2/stream/names` | Available streams |

**The schema, field, mapping, idconfig and rank reads return the draft unless given a version**, so they include unpublished edits. To read a published version, add `?version_id=<id>`; publish and patch apply return the new live version's `id` in `.data`.

Present fields as a table: name, type, description, merge operation, identifier/PII flags. Types and the merge operations each accepts: `references/field-types.md` (scalar `string`, `bool`, `int`, `number`, `date`; complex `[]string`, `map[string]int`, `map[string]string`, ...; special `geolocation`, `membership`, `dynamic`).

## Step 0 for any write: which workflow?

Some accounts require schema patches; others use direct publish. Determine which **before** any change, from the setting itself:

```bash
curl -sS "${LYTICS_API_URL:-https://api.lytics.io}/api/account/setting/enable_schema_patches" \
  -H "Authorization: ${LYTICS_API_TOKEN}" | jq '.data.value'
```

`true` means patches (Workflow A); `false` or `null` means direct publish (Workflow B). New parent accounts start with it `true`. Reading settings needs a token with account-settings read access: if the read is refused (401/403), ask the user which mode the account uses rather than guessing. Do **not** probe by listing patches: `GET /v2/schema/patch/{table}` returns 200 on every account, so it reports patches even where they are off.

## Fields

Payload keys are lowercase: `id` (field name), `type`, `shortdesc`, `mergeop`, `is_identifier`, `is_pii`. Capitalized keys are not accepted.

```json
{"id": "field_name", "type": "string", "shortdesc": "Brief description", "mergeop": "latest", "is_identifier": false, "is_pii": false}
```

- **Create**: `POST /v2/schema/{table}/field`. This is an upsert; there is no 409. GET `/v2/schema/{table}/field/{id}` first, and if it exists, confirm the user means to replace it.
- **Update**: `POST /v2/schema/{table}/field/{field_id}`. A **full replace, not a merge**: any omitted key is reset, so `is_identifier` / `is_pii` silently become false. GET first, change only what the user asked for, POST the whole object back. GET reports a server-filled `mergeop` on identifier fields, but POST rejects a merge op on an identifier (`Identifier Field cannot define a Merge Operation.`), so drop it:

  ```bash
  curl -sS "${LYTICS_API_URL:-https://api.lytics.io}/v2/schema/${TABLE}/field/${FIELD_ID}" \
    -H "Authorization: ${LYTICS_API_TOKEN}" | jq '.data | if .is_identifier then del(.mergeop) else . end' > field.json
  # ...edit field.json...
  curl -sS -w '\n%{http_code}\n' -X POST "${LYTICS_API_URL:-https://api.lytics.io}/v2/schema/${TABLE}/field/${FIELD_ID}" \
    -H "Authorization: ${LYTICS_API_TOKEN}" -H "Content-Type: application/json" \
    --data-binary @field.json
  ```
- **Delete**: `DELETE /v2/schema/{table}/field/{field_id}`. In a patch: `POST /v2/schema/patch/{table}/{patch_id}/field/{field_id}?delete=true`.
- Invalid type: list the valid types from `references/field-types.md`.

## Mappings

A mapping connects a source stream field to a target schema field via an LQL expression. **A field without at least one mapping is inert**: it will never receive data.

| Key | Required | Description |
|---|---|---|
| `field` | yes | Target schema field; must reference an existing field |
| `stream` | yes | Source stream (e.g. `default`, `salesforce_contacts`) |
| `expr` | yes | LQL expression that extracts/transforms the value |
| `guard_expr` | no | Condition controlling when the mapping applies (do not prefix with `IF`) |

```json
{"field": "hashed_email", "stream": "click_stream", "expr": "hash.sha256(email(email))", "guard_expr": "email != ''"}
```

- **Create**: `POST /v2/schema/{table}/mapping` (all of `field`, `stream`, `expr`).
- **Update**: `POST /v2/schema/{table}/mapping/{mapping_id}`. **`stream` cannot change** on an existing mapping (rejected with 400); to move a mapping to another stream, delete it and create a new one (in a patch, `copy-mappings` below).
- **Delete**: `DELETE /v2/schema/{table}/mapping/{mapping_id}`. In a patch: `POST /v2/schema/patch/{table}/{patch_id}/mapping/{mapping_id}?delete=true`.

Common expressions: pass-through `raw_field_name`; set/array `set(raw_field)`; email normalization `email(email_address)`; hashing `hash.sha256(email(email))`; URL parsing `url(page_url)`; type casting `todate(timestamp_field)`.

**A scalar counter needs `toint(1)`.** An `int` field with mergeop `sum` and expression `1` stays empty when the schema runs, although `1` evaluates on its own. `toint(1)` counts. Map counters such as `map(area, 1)` are unaffected.

**Sets and maps take a size limit on the field**: `capacity` (most entries kept) and `keep_days` (drop entries older than this), for example `{"id": "route_ts", "type": "map[string]time", "mergeop": "mapmax", "capacity": 200, "keep_days": 90}`.

## Preview before apply or publish

Run a schema version against events you supply, and see the profiles it would build. Nothing is written.

| Call | Does |
|---|---|
| `POST /v2/schema/{table}/evaluate?patch_id=<id>` | The patch merged onto the live schema. Without `patch_id` it runs the draft; `version_id=` runs a published version |
| `POST /v2/schema/expression/evaluate` | One expression against one event: `{"expression": "geocity(_ip)", "data": {...}}` |

The evaluate body maps stream names to arrays of events, and the response is the array of profiles they merge into:

```json
{"web_events": [{"user_id": "u1", "_e": "pv", "area": "home"}], "staging_events": [ ... ]}
```

- Use real events: `GET /v2/stream/{stream}/events` returns the 10 most recent. Include a stream that should build nothing, and check that it doesn't.
- To exercise a guard the sample never hits, send a copy of a real event with the guarded key changed.
- The preview sees only the events you send, so it can't measure a share across the whole stream. Measure that after apply.
- `epochms()` returns the time of the preview, not of the event.
- The responses hold real profile values. Summarize which fields filled; don't print identifiers or names.

## Rankings, identity, LQL

Rank and identity config are written like fields: into a patch, or into the draft and then published. Neither takes effect until apply or publish.

| | Patch (Workflow A) | Direct (Workflow B), then publish |
|---|---|---|
| Rank | `POST /v2/schema/patch/{table}/{patch_id}/rank` | `POST /v2/schema/{table}/rank` |
| Identity config | GET `/v2/schema/patch/{table}/{patch_id}/field/{field}` (it carries `id_config`), drop `mergeop`, set `id_config`, POST the whole field back to the same path | `POST /v2/schema/{table}/idconfig`; `DELETE /v2/schema/{table}/idconfig/{field}` removes it |

- Rank body: `{"fields": ["email", "user_id", ...]}`. An empty list is rejected. In a patch, every field must exist in the patch or live (`Field '<f>' does not exist in the schema`).
- Identity config body: `{"field": "email", "compact_over": 10, "compact_after_days": 30, "many_to": ["..."]}` direct; in a patch, the same keys inside the field's `id_config`. Only identifier fields take it (`IDConfig can only be set on Identifier Fields.`).
- `GET /v2/schema/{table}/idconfig` returns 404 `Could not find rank settings for table <table>.` when none is set.
- Verify with `GET /v2/schema/{table}/idconfig?version_id=<id>` (and `rank?version_id=`), using the `id` the apply or publish returned. The default GET reads the draft, so it shows the change before anything shipped.
- `POST /v2/schema/lql` with a schema config generates LQL from a schema.

## Workflow A: schema patches (`enable_schema_patches: true`)

A patch groups related changes into a named changeset that is reviewed and applied together, like a git branch for the schema. On these accounts make every change in a patch. The direct endpoints still accept writes, but they land in the shared draft, outside any patch.

| Call | Does |
|---|---|
| `GET /v2/schema/patch/{table}` | List patches |
| `POST /v2/schema/patch/{table}` | Create, with `{"tag": "...", "description": "..."}`; answers 201. Create checks only that `tag` is at most 264 characters, but apply needs a tag |
| `GET /v2/schema/patch/{table}/{patch_id}` | One patch, with diffs against the live schema |
| `POST /v2/schema/patch/{table}/{patch_id}` | Update patch metadata, e.g. `{"description": "..."}` |
| `DELETE /v2/schema/patch/{table}/{patch_id}` | Delete the patch (discard all its changes) |
| `POST /v2/schema/patch/{table}/{patch_id}/apply` | Publish a new live version with every change; returns it in `.data`. A `{"tag", "description"}` body overrides the stored ones |
| `POST /v2/schema/patch/{table}/{patch_id}/field` | Add a field (lowercase payload, as above) |
| `POST /v2/schema/patch/{table}/{patch_id}/field/{field_id}` | Update a field (full definition). `?remove=true` undoes the patch's change to it; `?delete=true` deletes it on apply |
| `GET /v2/schema/patch/{table}/{patch_id}/field/{field_id}` | The field as the patch has it (live if the patch doesn't touch it), with `id_config` on identifiers |
| `POST /v2/schema/patch/{table}/{patch_id}/field/{field_id}/rename` | `{"new_id": "..."}`. Only fields added in this patch; their pending mappings, rank and identity config follow. A live field or a taken id is 400 |
| `POST /v2/schema/patch/{table}/{patch_id}/mapping` | Add a mapping |
| `POST /v2/schema/patch/{table}/{patch_id}/mapping/{mapping_id}` | Update a mapping. `?remove=true` / `?delete=true` as for fields |
| `POST /v2/schema/patch/{table}/{patch_id}/discard` | `{"field_ids": [...], "mapping_ids": [...]}`: undo several changes at once (at most 500 ids; ids not in the patch are ignored) |
| `POST /v2/schema/patch/{table}/{patch_id}/copy-mappings` | `{"source_ids": [...], "target_stream": "...", "keep_originals": false, "skip_existing": true}` (at most 500). Copies mappings to another stream, skipping ones it already has. `keep_originals: false` discards originals added in this patch; published originals stay (`kept_live_sources`), so mark those `?delete=true` to finish a move |
| `POST /v2/schema/patch/{table}/{patch_id}/rank` | `{"fields": [...]}`; `?remove=true` drops the patch's rank change |

Patch endpoints return `Attribute 'Field' is required for Field` if you send capitalized keys.

**Patch writes don't validate.** An invalid field or mapping still saves with 200 and carries a `configuration_error` in the patch. Apply refuses while any remain (400, listed in `.errors`). Check the patch each write returns and fix every `configuration_error` before asking to apply. Apply without a tag is 400 `Publishing schema changes requires a tag.`

Edit statuses within a patch: `new` (not in live; will be created), `modified` (in live; properties changed), `deleted` (removed on apply), `unmodified` (included for context).

Adding a field with its mapping:

1. Create a patch with a descriptive tag and description (e.g. `add-purchase-fields`).
2. Add the field.
3. Add a mapping for it. Always ask: "Which stream should populate this field, and what is the source field name?" If the user doesn't know, list `GET /v2/stream/names`.
4. Review: GET the patch to see every change vs live, and clear any `configuration_error`.
5. Preview it against real events (`evaluate?patch_id=`, above) and check every new field fills.
6. Confirm with the user, showing the diff summary and what the preview filled (`references/confirmation-gate.md`).
7. Apply the patch, then read the change back with `?version_id=<.data.id>`.

**Turning patches on.** `POST /v2/schema/patch/migrate` moves each table's unpublished draft changes into a patch tagged `Migrated Draft Changes`, then sets `enable_schema_patches` to `true`. It returns `{"enable_schema_patches": true, "patches": [{"table", "patch_id"}]}` and is safe to repeat. It changes how every user edits the schema, so it goes through the confirmation gate; afterwards, review the migrated patches with the user. Never PUT the setting directly.

## Workflow B: direct publish (patches not enabled)

Edits go into a **shared unpublished draft** and take no effect until published. When creating a field, always prompt for a mapping, then publish both together.

1. **Confirm** via `references/confirmation-gate.md`. Publish ships the **whole shared draft**, including edits other users staged and have not published, so show the full pending diff, not just your change: `GET /v2/schema/{table}/compare`. If it contains changes you did not make, list them and ask whether to publish them too.
2. **Execute** the field/mapping change.
3. **Publish** immediately; `tag` and `description` are both mandatory (`Publishing schema changes requires a tag and a description.`):

   ```bash
   curl -sS -w '\n%{http_code}\n' -X POST "${LYTICS_API_URL:-https://api.lytics.io}/v2/schema/${TABLE}/publish" \
     -H "Authorization: ${LYTICS_API_TOKEN}" -H "Content-Type: application/json" \
     -d '{"tag": "add-phone-identifier", "description": "What changed and why"}'
   ```

   `tag` is a short identifier (kebab-case by convention); `description` explains the change for audit.
4. **Verify** publish succeeded: `.data.id` is the new live version; read the change back with `?version_id=<id>`. If publish failed, report the error (and suggest checking field validity): the changes are still staged and must be published before they take effect.

**A schema write is never complete without publishing.** Several changes may be batched and published once at the end, but always publish before reporting success.
