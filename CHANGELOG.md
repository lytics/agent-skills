# Changelog

All notable changes to this skills repo are documented here.
The format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.8.0] - 2026-12-16

Run against a live account (an internal analytics account, through a
schema patch that was never applied) on 2026-12-16.

### Added

- **Schema preview** (`lytics-schema`): `POST /v2/schema/{table}/evaluate`
  runs a patch, the draft or a published version against events you
  supply and returns the profiles they would build, without writing
  anything. `POST /v2/schema/expression/evaluate` checks one expression
  against one event. The patch workflow now previews before it asks to
  apply.
- **Field size limits** (`lytics-schema`): `capacity` and `keep_days` on set
  and map fields.

### Fixed

- **Scalar counters** (`lytics-schema`): an `int` sum mapped from a bare `1`
  stays empty; the skill now says to use `toint(1)`.
- **Boolean operators in mappings** (`lytics-schema`): `IN`, `or()` and
  infix `OR` leave the mapped field empty with no configuration error,
  though the expression evaluator accepts them. The skill now says to use
  a single `eq` and confirm with a patch preview.
- **Hidden stream fields** (`lytics-schema`, `lytics-data-health`):
  `GET /api/schema/_streams` leaves out internal fields such as `_ip`, so a
  key missing from it may still be on every event. Both skills now say to
  check a raw event before calling a key absent.

## [0.7.1] - 2026-12-16

Checked against the Lytics API as deployed on 2026-12-16. None of it has
been run against a live account yet.

### Fixed

- **Flow event waits** (`lytics-flows`) now carry the caveats that decide
  whether a wait can work: only live-collected events release one (import
  jobs and bulk uploads may never do so, depending on the account); the
  event that released a user isn't on the profile, so only a timeout edge
  separates released users from timed-out ones; and an event that doesn't
  fit the 64 KB per-update batch is skipped.

## [0.7.0] - 2026-12-16

Checked against the Lytics API as deployed on 2026-12-16. None of it has
been run against a live account yet.

### Added

- **Cloud Connect reference tables** (`lytics-integrations`, new
  `reference-tables` mode): list, create, update, sync, delete, look up a
  key, browse rows, and see which templates use a table. Covers checking a
  query's size with the connection `count` endpoint before creating, the
  100,000-row / 64 MB / 64 KB-a-row limits, how a sync keeps one row per
  key and leaves the last good rows in place when it fails, `schedule`
  replacing all four keys on update, and the refusal to delete a table a
  template declares.
- **`reftable` sync type** (`lytics-account`): copies reference tables by
  `slug` and remaps `connection_id`. A synced template now brings the tables
  it declares along, written before it, where the run used to stop on a
  blocker.

### Changed

- **Connections**: delete is refused while a data model or reference table
  uses the connection; the mode now says so.

## [0.6.0] - 2026-12-16

Checked against the Lytics API as deployed on 2026-12-16. None of it has
been run against a live account yet.

### Added

- **Cloud Connect data models** (`lytics-integrations`, new `data-models`
  mode): list, create, update, run, delete, logs and health. Covers the v2
  request body (`is_v2: true` is what makes a create v2), the nested
  `config` form, schedule values (`run_frequency` is case-sensitive), how a
  partial update replaces each setting whole, and how array and JSON columns
  become list and map fields, including JSON-text arrays of numbers or
  objects, which currently land as one element.
- **`datamodel` sync type** (`lytics-account`): copies v2 data models by
  `slug`, remaps `connection_id`, checks mapping targets and the identity
  field in the destination, creates them `disabled`, and reports the two
  differences the API can't write (target table, connection) as conflicts.

### Fixed

- **Connection updates** said `PUT /v2/connection/{id}` takes an updated
  config. It changes only `label`, `description` and `auth_ids`, so account
  sync now reports a differing connection config as a conflict instead of
  claiming to copy it. Connection create now lists its required fields
  (`connection_config_slug` and at least one auth among them) and the
  `config` keys the API keeps; connection types are listed with
  `GET /v2/connectionconfig`.
- **Schema sync** would copy the fields a data model creates for itself.
  It now leaves out fields and mappings with `managed_by: "Cloud Connect"`.

## [0.5.0] - 2026-12-15

Checked against the Lytics API as deployed on 2026-12-15. None of it has
been run against a live account yet.

### Fixed

Writes that did something other than what the user approved:

- **Flow updates** rebuilt the node/edge payload. On a draft that deleted every
  field the skill didn't know (a published step's job link, event waits,
  `delay_until`); on a running flow parts of it were silently ignored; and
  activating with only `{"state": "running"}` was a 400. Every change, state
  included, now reads the flow's highest version, edits it in place and sends
  the whole object back. The skill lists what a running or draining version
  accepts and how to make a new version.
- **Job updates** warn that an update currently resets `hidden`,
  `verbose_logging` and `meta` whatever the body says, and report config keys
  the server dropped without an error. Create no longer sends `tag`, `hidden`
  or `verbose_logging`, which the API ignores.
- **Account sync** never shipped idconfig or rank: they stayed in an
  unpublished draft, and the read-back check read that draft. They now go into
  the run's patch, or are published, and are checked at the published version.
  Flow sync sends a complete object from the source's newest version without
  its account id. Job and template sync remap multi-segment and template ids,
  read template bodies from `/definition`, and carry target, field filter,
  format and reference tables. Auth reads never return credentials, so auth
  sync no longer claims to copy them.

Calls that failed or returned something else:

- **Integrations**: auth create takes the provider's kebab-case `v2_type`
  (e.g. `header-param-auth`) and a body with `type`, `label`, `provider_slug`
  and `config`. Workflows are listed with `GET /api/workflow` (there is no
  `/v2/workflow`). The `?workflow=` filter and `GET /v2/job/{workflow}/{id}`
  need kebab case. The Meta audience workflow is `facebook_audience_populate`;
  `facebook_custom_audiences` doesn't exist. The provider flag is `connected`.
- **Flows**: delete takes `flow_id`, not `id` (`<flow_id>_<version>` is a 404);
  `_segments` and `_flow_stages` are rejected in step conditions; the vague
  `/v2` flow errors are mapped to their causes.
- **Audiences**: reevaluate sends FilterQL (`{"filter": ...}`), not a segment
  id. The warning that a segment update can create a new segment is gone:
  updates stay on the segment's table.
- **Data health**: `/v2/metric` calls carry the required `dimension_id`,
  `dimension_type` and `aggregation` and a duration `range`. The quota check
  read a list of alert levels; it now reports credits used, or event volume.
- **Profiles**: with a granular token, `/api/entity` reads need `v2_pii_view`
  (`v2_user_profile_*` alone gets 403) and no granular role can call its
  deletes, so the skill uses `/v2/identity` instead. `?explain=true` needs PII
  read (400 otherwise). Fragments that never merged are no longer shown as
  data sources. A "Not Found" from `/api/entity` gets one retry, since
  soft-deleted, culled and incompletely read profiles return the same 200.
- **Schema**: `fieldsuggest` returns 403 on private fields without PII access,
  which is no longer read as "no values". The merge-op table is rebuilt from
  the server's per-type list (`capped` is valid for no type). Patch writes can
  save with 200 and a `configuration_error`; apply then fails with 400, not 422.
- **Webhook templates**: the source is readable
  (`GET /v2/template/{id}/definition`); `desired_format` is optional; a js1
  template without a `template` function returns 200 with an error message,
  not an empty 500. Single-job logs are paged.

### Added

- **Schema patches**, on by default for new accounts: delete or undo an item,
  batch discard, copy mappings to another stream, rename a new field, and
  migrate an account to patches.
- **Custom roles**: list and holders, and a gated force-delete; create and edit
  need a user session. Also token `alert_enabled`, and `agentos_tos_accepted`
  as a high-risk setting.
- **Flow waits**: `delay_until` (time of day or weekday), waiting for an event
  (`delay_until_events`) with a timeout branch, and a read-only event-filter
  test.
- **FilterQL**: `recurring()` for birthdays and renewals, and field-to-field
  range comparisons. String values must be double-quoted: `country = US` is
  now rejected as a comparison between two fields.
- **Webhooks**: linked auth (another provider's credentials, sent only to that
  provider's hosts), `rate_limit`, `user_limit` with `user_limit_lifetime`,
  templates that read reference tables or skip a user with
  `ly_template_error`, server-built test profiles, and `sample_segments`.
  Export debugging covers a job completed at its lifetime cap, a per-period
  cap, and users a template omitted.
- **Profiles**: "where did this field come from" uses
  `/v2/identity/...?field_provenance=true`; `?hash_pii=true` returns PII the
  token can read as SHA-256.

### Changed

- **Building a webhook template no longer writes drafts**: iterations run
  unsaved through `POST /v2/template/test`, and the template is created once,
  behind the gate.
- **The settings list depends on the token's permissions**; sync checks that
  both tokens can read every setting before comparing.
- **`lytics-content`** names `v2_content_manage` as the role for custom topic
  rules, page topic edits and re-classification (previously "under review").
  They stay human hand-offs.
- **README**: a one-command upgrade from 0.3.x
  (`skills update --prune --discover`), and docs links point at
  contentstack.com/docs/lytics.

## [0.4.0] - 2026-10-09

### Added

- **Account management in `lytics-account`**: list users and their roles,
  invite users, change roles, remove users; list, create, rotate, and revoke
  API tokens; read and change single-account settings, with warnings for
  settings that can lock people out (IP allowlist, 2FA, password policy).
  Checked against the Lytics API; not yet exercised against a live account.

### Changed (breaking: every skill name)

- **24 skills merged into 8**, each named `lytics-*` with modes in separate
  files that the agent reads only when needed (see the README table for the
  old -> new mapping, and its upgrade note: installing does not remove the old
  names). Overlapping skills competed for the same requests; one skill per
  area now owns them.
- **`lytics-agent` (the keyword router) removed.** Agents choose skills from
  their descriptions; every description now names Lytics and lists the intents
  it covers.
- **`lytics-integrations` also owns webhook templates and export debugging**
  (formerly `webhook-template-builder` and `export-debugger`);
  **`lytics-content`** (formerly `content-affinity-advisor`) is the home for
  content work; **`lytics-account`** (formerly `account-sync`) is the home for
  account management. Its writes and cross-account sync run only when
  explicitly asked (stated in its description).
- **`references/api.md`** replaces `api-client.md` and
  `api-response-format.md`, and documents both response shapes as the live
  API returns them: `/v2` errors in `errors[0].message`, `/api` errors in
  `message`, and a rejected token in the `/api` shape on both.

### Fixed

- **Job list flags**: killed jobs appear with `show_all=true`, or with
  `show_deleted=true` and `show_completed=true` together, not with either flag
  alone; failed jobs are already in the default list.
- **Shared references were never installed** ([#1](https://github.com/lytics/agent-skills/issues/1)).
  `npx skills add` copies only each skill's own folder, so every
  `../references/*.md` link (auth rules, confirmation gate, FilterQL grammar,
  field types) pointed at nothing once installed. Each skill now ships the
  references it uses in its own `references/` folder, generated from the
  top-level `references/` by `scripts/sync-references.sh`; CI fails a PR whose
  copies are stale.
- **README install instructions**: a non-interactive install for one agent,
  how to pick several skills or agents (repeat the flag; comma lists are
  rejected), and what the "always included" agents list means.

## [0.3.1] - 2026-10-09

### Fixed

Instructions that made a write do something other than what the user approved,
each checked against the Lytics API and exercised against a running instance:

- **Multi-account calls hit the ambient account.** The `references/auth.md`
  env-prefix pattern expanded `${LYTICS_API_URL}` before the prefix applied, so
  `account-sync` could read from or write to the wrong account. Replaced with
  `src` / `dst` helpers and a same-account guard on resolved aids.
- **`account-sync`**: jobs are created with `?run_job=false` (they started
  immediately); `sync settings` no longer copies security/API settings,
  `cull_user_filter`, `workflow_exclude_segments`, `enable_schema_patches` or
  immutable settings; schema-mode probe reads the setting; patches use `tag`.
- **`schema-manager`**: field bodies use the real lowercase keys (the old keys
  reset `is_identifier` / `is_pii` on update); publish shows the whole shared
  draft first; mode probe reads the setting; mapping stream can't change.
- **`job-manager`**: create starts the job; update is a full replace; kill is a
  delete. Real status values in `job-manager`, `data-health-monitor`,
  `export-debugger`; no more "stale `updated` means stuck, bounce it".
- **Flows**: lower condition priority is checked first; A/B edge probability is
  ignored by the API, so A/B splits are no longer offered; flow DELETE removes
  every version permanently.
- **Segments**: a taken slug is silently renamed on create, so results report
  the returned slug/id; updates keep `FROM` / `ALIAS` and check the id.
- **Profiles**: `/api/entity` answers a missing profile with 200 and a
  placeholder, not 404; soft delete cannot be undone; value-only lookup is `_uid`.
- Dead cross-references in `references/`.

## [0.3.0] - 2026-10-09

### Added

- **`content-affinity-advisor` skill** -- assess, advise on, and maintain
  Lytics content affinity: context layers, topics, Supertopics (API:
  `Affinity`) and topic-based micro-audiences. Three modes:
  - `assess`: read-only scorecard and evidence on a view token, using
    GET-only query recipes, with a fallback for every content endpoint
    that returns 403. Optional live-site check (`site-assessment.md`).
  - `advise`: target taxonomy and a grouped, plain-language action plan
    (md, yaml, json). Makes no API writes.
  - `execute`: additive only. Never sends `DELETE`, changes only objects
    it created (ledger), and never shrinks live audiences. Domain and path
    blocks (which delete content records), custom topic rules, page edits
    and re-classification are UI or human-handoff steps.
  `api-notes.md` records where the public docs differ from the Lytics API.
  The skill was verified against the API and five blind test runs on a live
  account.
- **Router entry** in `lytics-agent/SKILL.md` for content and topic intents.

## [0.2.0] - 2026-05-01

### Added

- **`webhook-template-builder` skill** -- new skill for research-driven authoring
  of Lytics webhook templates (the JS/Jsonnet transforms that reshape profiles
  into the body shape an external webhook destination expects). Headline mode
  is `build`: name a destination (e.g. Qualtrics) or paste a docs URL, and the
  skill fetches the destination's API docs, infers the required payload +
  headers + auth model, drafts a `function template(data)` JS template,
  iterates against `/v2/template/{id}/test` (real profile via `entity-lookup`,
  synthetic fixture via `schema-discovery`, or user-supplied JSON), saves, and
  emits a webhook-job config blueprint for `job-manager skill` to consume.
  Supports both `webhook_triggers` (audience triggers) and
  `webhook_enrichment` (user enrichment) workflows. SKILL.md captures runtime
  drift from public docs that bit during end-to-end verification: `template`
  (not `transformData`) entry-point name, PUT (not POST) for update,
  required `desired_format` query param for `/test` to succeed, and
  `try/catch` guards on `ly_*_config` globals.
- **Account-sync `template` type** -- `account-sync` now copies webhook
  templates between accounts. Natural key is `(name, type)`. Source body is
  whitespace-normalized before diff (trailing whitespace trimmed, line endings
  normalized) so re-runs are idempotent. Webhook-workflow jobs
  (`webhook_triggers`, `webhook_enrichment`) now have `config.template_id`
  automatically remapped via the in-run template map; jobs synced without
  their template halt with a blocker rather than writing a broken reference.
- **Router entry** in `lytics-agent/SKILL.md` for webhook-template intents.

### Changed

- **Auth centralized in `references/auth.md`** -- one contract for CLI, SaaS,
  multi-agent, and multi-account (`~/.lytics/accounts.toml`) credential
  resolution; the per-skill auth blocks now point at it.
- **MIT license** added; README links to the access-token docs.

## [0.1.0] - 2026-04-20

First tagged release. Adds cross-account metadata coordination.

### Added

- **`account-sync` skill** -- new skill for copying segments, schema fields and
  mappings, flows, jobs, connections, and auth providers between two Lytics
  accounts (e.g., sandbox -> prod). Handles dependency traversal, cross-account
  hex-ID remapping in FilterQL `INCLUDE`s, upsert-by-natural-key, schema-patches
  integration, and OAuth auth pauses. Grammar: `sync | compare | resume`. Safety
  layers include `--dry-run`, a confirmation gate, a bulk-operation gate,
  stop-on-first-error, read-after-write verification, and a per-run JSON
  manifest at `~/.lytics/sync/`.
- **Account-settings sync** under the same skill: `sync settings`, `sync setting
  <key>`, `sync idconfig [<table>]`, `sync rank [<table>]`. Covers the 99-key
  `account.setting` block (via `/api/account/setting`), per-table `idconfig`,
  and per-table field rank. `can_be_assigned: false` settings classify as
  `drift-readonly` and are never written. `idconfig` writes require an extra
  retype-to-confirm gate beyond the standard confirmation.
- **Profile config** `~/.lytics/accounts.toml` for managing multiple account
  credentials in parallel. Documented in `README.md`.
- **Router entries** in `lytics-agent/SKILL.md` for cross-account sync / promote
  / copy intents, including account-settings keywords.

### Fixed

- **`schema-manager/SKILL.md`** schema-patch examples: patch creation requires
  `tag` (kebab-case), not `name`; patch field endpoints (add/update field
  within a patch) use lowercase keys (`id`, `type`, `shortdesc`, `mergeop`,
  `is_identifier`, `is_pii`). The capitalized shape shown previously is
  rejected by the patch endpoint with `Attribute 'Field' is required for
  Field`. Verified against api.lytics.io.

## [0.0.1] - 2026-04-02

Initial release. Retroactively tagged; see commit `8b9d0ae`. Restructured
from `drewlanenga/agent-skills` into top-level skill directories compatible
with `npx skills add lytics/agent-skills`.

### Added

- **21 agent skills** grouped by domain:
  - *Audiences & Segments*: `audience-advisor`, `audience-builder`,
    `audience-snapshot`, `segment-manager`, `filterql-builder`.
  - *Profiles & Identity*: `entity-lookup`, `profile-explorer`,
    `profile-investigator`.
  - *Data Integration*: `integration-advisor`, `integration-setup`,
    `connection-manager`, `job-manager`, `export-debugger`.
  - *Schema & Data*: `schema-discovery`, `schema-manager`,
    `schema-optimizer`, `stream-inspector`.
  - *Campaigns & Flows*: `campaign-flow-builder`, `flow-manager`.
  - *Monitoring & General*: `data-health-monitor`, `lytics-agent` (the
    top-level router skill).
- **5 shared references** under `references/`: `api-client.md`,
  `api-response-format.md`, `confirmation-gate.md`, `field-types.md`,
  `filterql-grammar.md`.
- **skills.sh-compatible layout** (top-level skill directories); installable
  via `npx skills add lytics/agent-skills`.
- **Environment setup** documented in `README.md`: `LYTICS_API_TOKEN`
  (required) and `LYTICS_API_URL` (optional, defaults to
  `https://api.lytics.io`).
- Frontmatter on every skill with trigger descriptions and metadata so
  `lytics-agent` can route intents to the right specialized skill.
