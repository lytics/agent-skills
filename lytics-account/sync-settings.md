# Sync: account settings

`account.setting`, per-table `idconfig`, and per-table `rank`: endpoints, writability, the exclusion table, the idconfig retype gate, and phase ordering. Read before any `sync settings`, `sync setting`, `sync idconfig`, or `sync rank`.

Account settings are a different shape from everything else in this skill: flat key/value on the account (for `account.setting`) or a table-scoped singleton (for `idconfig` and `rank`). They have no surrogate IDs, no cross-references to other objects, and no `description` field for a trace line. The manifest is the sole audit record.

### Endpoints

**Path is `/api/account/setting` (singular; `/api/` not `/v2/`).**

```bash
# List the settings this token may read (each is {slug, category, sub_category, value, field, can_be_assigned, subject})
src /api/account/setting      # or: dst /api/account/setting

# Get one setting
dst "/api/account/setting/${SLUG}"

# Update one setting -- body is the raw JSON VALUE (not wrapped in an object)
dst "/api/account/setting/${SLUG}" -X PUT -H "Content-Type: application/json" \
  -d 'true'                             # boolean
dst ... -d '"finance"'                   # string
dst ... -d '["mobile","web"]'            # array
dst ... -d '500'                         # number

# Delete (reset to unset)
dst "/api/account/setting/${SLUG}" -X DELETE
```

For idconfig and rank, see [idconfig and rank are schema writes](#idconfig-and-rank-are-schema-writes).

### Response Shape (account.setting)

```json
{
  "slug": "onboarding_question_vertical",
  "category": "onboarding",
  "sub_category": "...",
  "value": "finance",
  "field": {
    "type": "string",
    "label": "...",
    "name": "...",
    "description": "..."
  },
  "can_be_assigned": true,
  "subject": "account"
}
```

Only `value` is user-owned content. The rest (`field`, `category`, `sub_category`, `subject`, `can_be_assigned`) is server-derived descriptor metadata and is stripped during comparison (see Server-Assigned Field Registry in [normalization.md](normalization.md)).

### `can_be_assigned` governs writability

Each setting has a boolean `can_be_assigned`. Settings where this is `false` are read-only from the user's perspective -- the API returns **403** on attempted updates:

> `"Not authorized: This setting \"<slug>\" is not editable, talk to your account manager."`

Behavior in this skill:
- During compare, settings with `can_be_assigned: false` that differ are classified as `drift-readonly` (informational only) and surfaced in the plan -- never as `create` or `update`.
- The skill never attempts a write on `can_be_assigned: false`. If a user explicitly requests `sync setting <slug>` for a read-only setting, refuse with a clear message.

### Writable is not the same as safe to copy

`can_be_assigned: true` only means the API accepts a write. It says nothing about whether copying the value between accounts is safe, and the response does not say which settings are copyable or immutable. These settings are **excluded from `sync settings`** and only move via an explicit `sync setting <slug>` with a retype-to-confirm gate (same as `idconfig`):

| Setting | Why |
|---------|-----|
| category `security` (2FA, password policy, login, `agentos_tos_accepted`) | Copying can lock users out of the destination account, or accept the AgentOS terms on its behalf |
| category `API` (incl. `api_ip_whitelist`) | A sandbox IP allowlist can lock out prod API access -- including this run's own token, mid-run |
| `cull_user_filter` | Profiles matching it are dropped from the destination nightly |
| `workflow_exclude_segments` | Holds account-scoped segment ids, which mean nothing (or something else) in the destination |
| `enable_schema_patches` | Never PUT it. Switching on goes through `POST /v2/schema/patch/migrate`, which saves in-progress drafts into a patch first; a raw PUT skips that |
| `schema_user_private_fields` | Immutable: any write returns 400 `Could not update account: field schema_user_private_fields is immutable.` -- even re-submitting the current value |

A 400 `Could not update account: field <slug> is immutable.` means the setting cannot be written by anyone through the API; classify it as `drift-readonly`. Never pick `schema_user_private_fields` for the write-path probe below.

### The list depends on the token

The list omits non-public settings, and shows only what the token may read. With account-settings read it shows every public setting. Without it the list is cut down silently, not refused: it keeps only settings readable through another permission (the audience settings with segment read, `workflow_exclude_segments` with job read), and `GET /api/account/setting/{slug}` for any other slug returns 403 `Not authorized`. A cut-down list makes missing settings look like differences, so before comparing, `GET /api/account/setting/enable_schema_patches` on both sides; a 403 means that token lacks account-settings read. Halt and name the profile.

### Write-path probe

Before the first settings write of a run, probe one setting with a **no-op**: re-submit the destination's current value for a writable setting (pick one with `can_be_assigned: true` and a non-null value). Confirm the endpoint returns 200 and no side effects were logged. This validates the write shape (raw JSON value, not a wrapper) before committing to bulk changes. If the no-op fails, halt the settings phase before any real write.

### Write workflow per-setting

1. **Permission check** -- confirm `can_be_assigned: true` on the source setting. If false, classify as `drift-readonly` and skip.
2. **Validate** -- the server validates `value` against `field.type`; type mismatches return 400. The skill mirrors this check client-side where possible to avoid round-trips (boolean vs string vs array).
3. **Write** -- `PUT /api/account/setting/{slug}` with body = the raw value JSON.
4. **Side-effect awareness** -- some settings trigger platform-level side effects:
   - Some settings make the server reload the account's queries. Expect increased latency on the response.
   - `topic_whitelist` / `topic_blacklist` additionally sync content affinity config. Do not batch these with other settings in a way that would obscure a failure.
   - Every setting update and delete flushes the account's jstag cache; brief cache-coldness in the destination is expected.
5. **Read-after-write verification** -- GET the setting back and confirm `.value` matches the submitted value. This is especially important for settings with server-side transformation (e.g., the server may re-case or sort array elements).

### idconfig and rank are schema writes

Read them with `GET /v2/schema/{table}/idconfig` and `GET /v2/schema/{table}/rank`. Write them in the schema phase, through the destination's schema-write mode ([writes.md](writes.md#schema-fields-and-mappings)): in the run's patch, or in the draft that the run publishes. Nothing takes effect until that apply or publish succeeds.

| | Patch mode | Direct mode |
|---|---|---|
| idconfig | Per field whose config differs: `dst GET /v2/schema/patch/{table}/{patch_id}/field/{field}`, drop `mergeop`, set `id_config` to the source's `{compact_over, compact_after_days, many_to}`, POST the whole field back to the same path | Per field: `dst POST /v2/schema/{table}/idconfig` with `{field, compact_over, compact_after_days, many_to}` |
| rank | `dst POST /v2/schema/patch/{table}/{patch_id}/rank` with `{"fields": [...]}` | `dst POST /v2/schema/{table}/rank` with `{"fields": [...]}` |

- Write rank after the run's field ops. In a patch, every ranked field must exist in the patch or live (400 `Field '<f>' does not exist in the schema`).
- Sync only creates and updates idconfig. A field configured only in the destination is reported (`dst-only`), never removed.
- **Verify the published version, not the draft.** Apply and publish return the new live version in `.data`. Read `dst GET /v2/schema/{table}/idconfig?version_id=<.data.id>` (and `rank?version_id=`) and diff it against the source. A GET without `version_id` reads the draft, which shows the change before anything shipped.

### `idconfig` requires an extra confirmation gate

`idconfig` (identity config per table) controls which schema fields are treated as identity fields for profile matching and merging. Flipping it can re-merge profiles in the destination -- the blast radius is potentially every profile in the account, and the change is not straightforwardly reversible.

**Gate procedure, in addition to the standard confirmation gate:**

1. Render the current → proposed diff inside the plan preview as usual.
2. After the user approves the plan (the first `yes`), **prompt again**: `This will change profile identity/merge rules on <dst-profile>/<table>. Retype 'confirm idconfig <table>' to proceed.`
3. Accept only the exact literal string (case-sensitive, whole match). Any other input -- including plain `yes`, `y`, `confirm`, or near-matches -- aborts this `idconfig` write for that table but leaves other settings operations in the plan intact.

Ask this before adding idconfig to the patch or draft; if it aborts, leave idconfig out of the schema write. Other settings (`rank`, flat `account.setting` keys) go through the standard confirmation gate only.

### `idconfig` 404 handling

A 404 on `GET /v2/schema/{table}/idconfig` means the account has no idconfig set for that table -- not that the endpoint is broken. Error messages from the server may include the string `"Could not find rank settings for table <table>"` (the error message is imprecise; the status code is authoritative). Treat 404 as `idconfig = empty` during compare:
- If both sides are 404, classify as `skip`.
- If one side is 404 and the other has an idconfig, classify as `create` (idconfig will be written on the empty side) or `dst-only` (reported, not acted on).

### Settings phase ordering

When a run includes multiple types (e.g., `sync all`), flat `account.setting` keys are processed **first**, before segments/schema/flows/jobs, because a setting change can flip the destination's schema-write mode. `enable_schema_patches` itself is writable but excluded from settings sync (see **Writable is not the same as safe to copy**); a mode switch goes through `POST /v2/schema/patch/migrate` outside this skill.

idconfig and rank go with the schema phase (above). Apply or publish it before writing segments and flows: idconfig changes the profile merge rules they depend on.

**After the settings phase completes**, the schema-mode probe (see Schema Fields and Mappings in [writes.md](writes.md)) must be **re-run** before the schema phase executes. The cached pre-settings schema-mode decision is stale if any setting just altered the mode.

### Traceability

Account settings have no `description` or `notes` field in which to embed an `[account-sync]` trace line. The **manifest** is the sole audit record for settings ops. `--no-trace` has no effect on settings; accept the flag silently. This is a documented limitation, not a bug.

### Selectors

| Invocation | Behavior |
|------------|----------|
| `sync settings from <src> to <dst>` | All writable settings (`can_be_assigned: true`) that differ, **minus the exclusion table above**, plus per-table idconfig and rank for every schema table. Bulk-operation gate fires; excluded settings that differ are listed in the plan as `excluded` with the reason. |
| `sync setting <slug> from <src> to <dst>` | Single setting by slug. Refuses if `can_be_assigned: false`. Settings in the exclusion table need a retype-to-confirm gate. |
| `sync idconfig [<table>] from <src> to <dst>` | Per-table idconfig; `<table>` defaults to all tables. Extra confirmation gate fires per table. |
| `sync rank [<table>] from <src> to <dst>` | Per-table field rank; `<table>` defaults to all tables. Standard confirmation gate only. |

`compare` variants (`compare settings from <src> to <dst>`, etc.) are read-only per Compare Mode in [workflow.md](workflow.md).

### Manifest op types

Settings ops use these `type` values in the manifest:

- `account.setting` (natural_key = slug)
- `account.idconfig` (natural_key = table)
- `account.rank` (natural_key = table)

Same envelope as other ops: `{type, natural_key, op, src_id: null, dst_id: null, status, error, timestamp}`. `src_id` and `dst_id` are always `null` for settings -- no surrogate IDs.
