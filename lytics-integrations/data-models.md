# Data Models

Use to list, read, create, update, run and delete Cloud Connect data models. A data model is a SQL query that runs against a warehouse connection on a schedule and writes each result row onto the Lytics profile it matches. It needs a connection first ([connections.md](connections.md)).

Reads run immediately; show data models as a table of name, slug, status, health and connection. Create, update, delete and a manual run go through the confirmation gate.

## Endpoints

```bash
curl -sS -w '\n%{http_code}\n' "${LYTICS_API_URL:-https://api.lytics.io}/v2/datamodel" \
  -H "Authorization: ${LYTICS_API_TOKEN}"
```

| Operation | Request |
|---|---|
| List | `GET /v2/datamodel` (`?sizes=true` adds each model's size) |
| Get | `GET /v2/datamodel/{id}` |
| Create | `POST /v2/datamodel` with the body below; returns 201 |
| Update | `PUT /v2/datamodel/{id}`, partial ([Update](#update)) |
| Run now | `GET /v2/datamodel/{id}/sync/start` |
| Logs | `GET /v2/datamodel/{id}/logs` |
| Delete | `DELETE /v2/datamodel/{id}` |

Two versions of data model share these endpoints. The Lytics UI creates **v2** data models, which have `"is_v2": true` in responses; legacy (v1) data models still appear in the list. Everything in this file is v2. Treat a legacy data model as read-only here and send the user to the UI to change it: its body, its `sync/stop` and `POST /v2/datamodel/bounce` follow different rules.

## Before creating: check the query

1. Find the connection: `GET /v2/connection`.
2. Look at the warehouse: tables with `GET /v2/connection/{connection_id}/schema`, columns and their types with `GET /v2/connection/{connection_id}/schema/{table}`.
3. Run the query on a sample: `POST /v2/connection/{connection_id}/scan` with `{"query": "<the SQL>", "primary_keys": ["<primary key column>"]}`.
4. Check the join target: the identity field must be a `by` field on the Lytics table (`lytics-schema`), and every mapping target must already exist in the **published** schema.
5. Check every activated column is in the query's result. With activated fields, create runs the query against the warehouse to type them, so a missing column, a failing query or a broken connection fails the create.

## Create

| Field | Required | Description |
|---|---|---|
| `is_v2` | yes | `true`. Without it the request creates a legacy data model, with different required fields. |
| `name` | yes | Display name. |
| `connection_id` | yes | The warehouse connection. |
| `sql` | yes | The query. |
| `joined_to.primary_key` | yes | Query column that uniquely identifies each row. It can't also be an activated field. |
| `joined_to.foreign_key` | yes | Lytics identity (`by`) field the primary key matches, e.g. `email`. |
| `joined_to.foreign_table` | yes | Lytics table, usually `user`. Can't change after creation. |
| `slug` | no | Lowercase; defaults to a slug of `name` (`Loyalty members` -> `loyalty_members`). Must be unique among the account's data models; can't change after creation. |
| `description` | no | |
| `create_profiles` | no | `true` creates a profile for each row that matches none. Default `false`. |
| `activated_fields` | no | Query columns to activate. Lytics creates a field `cc_<slug>_<column>` (column lowercased) for each, typed from the column ([Column types](#column-types)). |
| `mappings` | no | `[{"source": "<column>", "target": "<lytics field>"}]`. Targets must exist in the published schema, can't be identity fields or Lytics-managed fields, and each appears once. Needs schema publish permission. |
| `run_schedule` | no | [Schedule](#schedule). |
| `status` | no | `enabled` starts scheduled syncs; `disabled` (default) saves without syncing. |

Send the body from a file (`references/api.md`):

```bash
cat > datamodel.json <<'EOF'
{
  "is_v2": true,
  "name": "Loyalty members",
  "connection_id": "<connection id>",
  "sql": "SELECT email, tier, interests FROM analytics.loyalty_members",
  "joined_to": {"primary_key": "email", "foreign_key": "email", "foreign_table": "user"},
  "activated_fields": ["tier", "interests"],
  "run_schedule": {"run_frequency": "Daily", "time_of_day": "2:00am", "timezone": "Europe/Zurich"},
  "status": "disabled"
}
EOF
curl -sS -w '\n%{http_code}\n' -X POST "${LYTICS_API_URL:-https://api.lytics.io}/v2/datamodel" \
  -H "Authorization: ${LYTICS_API_TOKEN}" -H "Content-Type: application/json" \
  --data-binary @datamodel.json
```

Create `disabled` unless the user asked for it to start syncing, then enable it with an update once they have checked it. The response's `.data.id` is the data model id.

**`config`, the nested form.** Responses also carry a `config` object with the same settings: `primary_key`, `identifier_field` (= `joined_to.foreign_key`), `table` (= `joined_to.foreign_table`), `create_profiles`, `activated_fields`, `mappings`, and the four schedule keys at its top level. Create and update accept `config` too. When it is present, the top-level `joined_to`, `create_profiles`, `activated_fields`, `mappings` and `run_schedule` are ignored. Pick one form per request; don't mix them.

## Update

`PUT /v2/datamodel/{id}` changes only what the body carries:

- `name`, `description`, `sql`, `status` replace the stored value.
- `joined_to`, `create_profiles`, `activated_fields`, `mappings` and `run_schedule` each replace the **whole** setting. `mappings` replaces the full list; `run_schedule` replaces all four keys, so a body with only `{"run_frequency": "Weekly"}` clears the time, zone and day. `joined_to` replaces all three keys, so a missing `foreign_table` reads as a table change and fails. GET the data model first and send each setting complete.
- `config` replaces every setting at once; a key it leaves out is cleared.
- A different `foreign_table` (or `config.table`) is 400 `... Changing the target table is not allowed.`
- `connection_id` and `slug` are ignored. To move a data model to another connection or slug, create a new one and delete the old one.
- Changing `mappings` without schema publish permission is 403 `... User is not authorized to manage datamodel mappings.`

After an update, compare the returned `.data` with what you meant to change.

## Schedule

| Key | Values |
|---|---|
| `run_frequency` | `Hourly`, `Daily`, `Weekly`, `Monthly`. **Case-sensitive**: `weekly` is stored and the model syncs daily. Default `Daily`. |
| `time_of_day` | `Midnight`, `Noon`, or `h:mmam` / `h:mmpm` (`2:00am`, `3:30pm`). Default midnight. Leave empty for `Hourly`, which runs at the top of each hour. |
| `timezone` | A time zone name: `UTC`, `Europe/Zurich`, `America/New_York`. Default `UTC`; `Hourly` always uses `UTC`. |
| `day_of_week` | `Sunday` ... `Saturday`, with `Weekly` only. |

## Status and running

- `enabled`: syncs run on the schedule and write to live profiles; with `create_profiles: true` they also create profiles. Say both in the gate.
- `disabled`: no scheduled syncs. Setting it does not interrupt a sync already running.
- `dropping`: set by `DELETE`. Lytics runs a final cleanup sync, then marks the data model deleted. Don't send it yourself.
- `GET /v2/datamodel/{id}/sync/start` runs a v2 model once, now, outside its schedule. `stop` works only on legacy data models; to stop a v2 model, set `status` to `disabled`.
- `health.status` is `healthy`, `unhealthy`, `pending` or `invalid`; read `health.details` and `GET /v2/datamodel/{id}/logs` when a sync fails.

## Column types

Array and JSON object columns land as list and map fields:

| Warehouse column | Lytics field |
|---|---|
| Snowflake `ARRAY`, a BigQuery repeated column, or a `VARIANT` / `JSON` / `SUPER` value holding a JSON list | `[]string` |
| Snowflake `OBJECT` / `VARIANT`, BigQuery `JSON`, Redshift `SUPER` holding a JSON object | `map[string]string`, `map[string]int`, `map[string]number`, `map[string]bool` or `map[string]time` |

- An activated field is typed from the column type plus an example value from the sample rows. A map gets the narrowest value type that fits every entry of that example. A `VARIANT` / `JSON` / `SUPER` column with no value in the sample is probed once for a non-null value; if there is none, the field is created as a string.
- A mapping converts each value to its target field's type, so create the target with the type you want first (`lytics-schema`). `map[string]value` and `map[string]intsum` targets aren't supported.
- List elements are stored as strings. When the warehouse returns an array as JSON text (Snowflake `ARRAY` / `VARIANT`, BigQuery `JSON`, Redshift `SUPER`), an array with any non-string element (numbers, objects) is currently stored as a single element holding the whole JSON text. Cast the elements to strings in the SQL.

## Errors worth recognizing

| Response | Cause |
|---|---|
| 400 `Bad Request: datamodel is missing required config fields: ...` | `joined_to` (or `config`) lacks the primary key, identity field or table |
| 400 `Cannot create a new Data Model with the same slug '<slug>' ...` | Slug already used on this account |
| 400 `Primary key <col> cannot be included in activated fields.` | Remove the primary key from `activated_fields` |
| 400 naming a mapping target | Target missing from the published schema, an identity field, a Lytics-managed field, or mapped twice |
| 403 `... not authorized to manage datamodel mappings.` | The token lacks schema publish permission |
