# Reference Tables

Use to list, read, create, update, sync and delete Cloud Connect reference tables, and to look rows up in one. A reference table is a SQL query that runs against a warehouse connection on a schedule and stores the result in Lytics as a lookup table keyed by one column. Webhook templates read it by key while they render (`webhook-templates.md`); nothing is written to profiles. It needs a connection first ([connections.md](connections.md)).

Reads run immediately; show reference tables as a table of name, slug, health, `row_count`, `used_by` and connection. Create, update, delete and a manual sync go through the confirmation gate.

## Endpoints

```bash
curl -sS -w '\n%{http_code}\n' "${LYTICS_API_URL:-https://api.lytics.io}/v2/reftable" \
  -H "Authorization: ${LYTICS_API_TOKEN}"
```

| Operation | Request |
|---|---|
| List | `GET /v2/reftable` |
| Get | `GET /v2/reftable/{id}`. Takes the id only: to find a table by slug, list and filter. |
| Create | `POST /v2/reftable` with the body below; returns 201 |
| Update | `PUT /v2/reftable/{id}`, partial ([Update](#update)) |
| Sync now | `POST /v2/reftable/{id}/sync`; returns 202 |
| Look up one key | `GET /v2/reftable/{id}/row/{key}` (URL-encode the key) |
| Browse rows | `GET /v2/reftable/{id}/rows?limit=50&offset=0` |
| Templates using it | `GET /v2/reftable/{id}/usedby` |
| Delete | `DELETE /v2/reftable/{id}` |

## Before creating: check the query

1. Find the connection: `GET /v2/connection`. Look at its tables and columns with `GET /v2/connection/{connection_id}/schema` and `.../schema/{table}`.
2. Run the query on a sample: `POST /v2/connection/{connection_id}/scan` with `{"query": "<the SQL>"}`. Check that the lookup key column is there and that keys are unique and not empty.
3. Count its rows: `POST /v2/connection/{connection_id}/count` with `{"query": "<the SQL>"}` returns `{"row_count": N}`. More than 100,000 rows can't be stored ([Limits](#limits)).

Both reject a query containing `DROP`, `INSERT`, `UPDATE`, or a top-level `LIMIT` or `ORDER BY`. Both are rate limited per account; a 429 means wait and retry.

## Create

| Field | Required | Description |
|---|---|---|
| `name` | yes | Display name. |
| `connection_id` | yes | The warehouse connection. It must exist on the account. |
| `sql` | yes | The query. |
| `lookup_key` | yes | The query column rows are looked up by. If `columns` is set, it must be one of them. |
| `slug` | no | What templates use to name the table. Lowercase letters, digits and underscores, at most 64 characters; defaults to a slug of `name` (`Store regions` -> `store_regions`). Must be unique among the account's reference tables; can't change after creation. |
| `description` | no | |
| `columns` | no | `[{"name": "<column>", "type": "<type>"}]`: the columns to store. Left out or empty, every column the query returns is stored. `type` is optional: `string`, `int`, `number`, `bool`, `date` or `json`; a column typed `int`, `number`, `bool` or `json` whose warehouse value is text is parsed into that type. |
| `schedule` | no | [Schedule](#schedule). |
| `sync_enabled` | no | `true` syncs on the schedule, starting with one sync right away. Default `false`: the table is saved, with no rows, until a manual sync. |

Leave `sql_dialect` out.

Send the body from a file (`references/api.md`):

```bash
cat > reftable.json <<'EOF'
{
  "name": "Store regions",
  "connection_id": "<connection id>",
  "sql": "SELECT store_id, region, manager_email FROM analytics.stores",
  "lookup_key": "store_id",
  "columns": [
    {"name": "store_id", "type": "string"},
    {"name": "region", "type": "string"},
    {"name": "manager_email", "type": "string"}
  ],
  "schedule": {"run_frequency": "Daily", "time_of_day": "2:00am", "timezone": "Europe/Zurich"},
  "sync_enabled": true
}
EOF
curl -sS -w '\n%{http_code}\n' -X POST "${LYTICS_API_URL:-https://api.lytics.io}/v2/reftable" \
  -H "Authorization: ${LYTICS_API_TOKEN}" -H "Content-Type: application/json" \
  --data-binary @reftable.json
```

The response's `.data.id` is the table id. A sync reads only the warehouse and writes only the table, so enabling it is safe; the table changes what a job sends only once a template declares it. If the sync can't be scheduled, the create is undone and the response says `Could not schedule the sync for this reference table.`

## Update

`PUT /v2/reftable/{id}` keeps every field the body leaves out:

- `name`, `connection_id`, `sql`, `lookup_key` and `columns` replace the stored value when present. `columns: []` means "store every column".
- `description` and `sync_enabled` replace the stored value when present; `"description": ""` clears it.
- `schedule` replaces all four keys at once, so a body with only `{"run_frequency": "Weekly"}` clears the time, zone and day. GET the table first and send `schedule` complete.
- A different `slug` is 400 `slug is immutable`. Templates name the table by slug, so a new slug needs a new table, and every template that declares the old one must change.
- Changes to the query, key or columns take effect at the next sync. Run one with `POST /v2/reftable/{id}/sync` if the user wants them now.

After an update, compare the returned `.data` with what you meant to change.

## Schedule

| Key | Values |
|---|---|
| `run_frequency` | `Hourly`, `Daily` or `Weekly`; anything else, including `daily` or `Monthly`, is 400. Left out, the table syncs daily. |
| `time_of_day` | `Midnight`, `Noon`, `3pm` or `3:04pm`. Default midnight. Leave it empty for `Hourly`. |
| `timezone` | A time zone name: `UTC`, `Europe/Zurich`, `America/New_York`. Default `UTC`. |
| `day_of_week` | `Sunday` ... `Saturday`, with `Weekly` only. Anything else is 400. |

## Syncs

- Each sync replaces the whole table with the query's result. Templates see the new rows within about a minute.
- One row per lookup key: the first row with a key wins. Rows with an empty or missing key, or a key already seen, are skipped and counted in `last_sync.skipped_missing_key` and `last_sync.skipped_duplicate_key`.
- Keys are text. A numeric key is stored in plain decimal (`42`, `1.5`), so look it up the same way.
- `POST /v2/reftable/{id}/sync` runs one sync now, whether or not `sync_enabled` is set.
- A failed sync leaves the previous rows in place, so templates keep reading the last good data. `last_sync.error` says why.

`health`:

| Value | Meaning |
|---|---|
| `pending` | Never synced. |
| `healthy` | The last sync succeeded. |
| `warning` | The last sync succeeded but skipped rows (missing or repeated keys). |
| `error` | The last sync failed; `last_sync.error` has the reason. |

`row_count` is the live row count; `last_sync` also has `scanned`, `rows`, `bytes` and `at`.

## Limits

A table holds at most **100,000 rows**, **64 MB** in total, and **64 KB** per row. A query over any of them fails the sync (the previous rows stay live), and the table doesn't retry until its next scheduled run, since the same query would fail again. Narrow the query or store fewer columns. Check with `count` before creating ([Before creating](#before-creating-check-the-query)).

## Reading rows

- `GET /v2/reftable/{id}/row/{key}` returns `{"key": ..., "data": {<column>: <value>}}`, or 404 `No row with that key.`
- `GET /v2/reftable/{id}/rows` returns `{"rows": [...], "total": N, "limit": ..., "offset": ...}` in key order. `limit` defaults to 50; a value above 500 or at most 0 is treated as 500.

## Using a table in a template

A template declares the tables it reads with `reference_tables` and looks rows up while it renders ([webhook-templates.md](webhook-templates.md)):

- js1, jsonnet and handlebars templates can declare tables, with an empty (payload) or `enrich` target; other targets are refused.
- At most 5 tables per template, and at most 500 keys per `getMany`.
- Declaring tables needs permission to read reference tables, since the template can then send their rows.

`GET /v2/reftable/{id}/usedby` lists the templates that declare a table; `used_by` on the table is their count.

## Delete

`DELETE /v2/reftable/{id}` deletes the table, all its rows and its sync. It can't be undone; the rows come back only by recreating the table and syncing it. A table that any template declares is refused with 400 `Reference table "<slug>" is used by templates: <names>. Remove it from those templates first.`

## Errors worth recognizing

| Response | Cause |
|---|---|
| 400 `A reference table with this slug already exists.` | Slug already used on this account |
| 400 `Connection not found.` | `connection_id` isn't a connection on this account |
| 400 `lookup_key "<col>" must be one of the stored columns` | `columns` doesn't include the lookup key |
| 400 `schedule.run_frequency "<value>" must be Hourly, Daily or Weekly` | Lowercase or unsupported frequency |
| 400 `slug is immutable` | An update changed the slug |
| 400 `Reference table "<slug>" is used by templates: ...` | Delete of a table a template declares |
| 404 `The reference table you requested could not be found.` | Wrong id, or a deleted table |
