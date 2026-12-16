# Connections

Use to browse and manage connections (how Lytics talks to an external system), auth providers (credentials/tokens), and the list of available providers.

Reads (list, get, schema, scan) run immediately; show connections as a table of id, `label`, `provider_slug` and `connection_config_slug`. Create, update and delete go through the confirmation gate. Auth credentials are sensitive: never log or display full credential values.

## Connections

```bash
curl -sS -w '\n%{http_code}\n' "${LYTICS_API_URL:-https://api.lytics.io}/v2/connection" \
  -H "Authorization: ${LYTICS_API_TOKEN}"
```

| Operation | Request |
|---|---|
| List | `GET /v2/connection` |
| Get | `GET /v2/connection/{connection_id}` |
| Create | `POST /v2/connection` with the body below |
| Update | `PUT /v2/connection/{connection_id}`: changes only `label`, `description` and `auth_ids`; `config` and everything else in the body is ignored |
| Delete | `DELETE /v2/connection/{connection_id}`. Refused while a data model or reference table uses the connection (`Cannot delete connection that is in use by N Data Model(s).` / `... N Reference Table(s).`) |
| Scan (discover available data) | `POST /v2/connection/{connection_id}/scan` -- optional body `{"query": "SELECT * FROM table LIMIT 5", "primary_keys": ["user_id"]}` to sample rows |
| List tables | `GET /v2/connection/{connection_id}/schema` |
| Table columns | `GET /v2/connection/{connection_id}/schema/{table}` |
| Connection types | `GET /v2/connectionconfig` or `GET /v2/connectionconfig/{id}`: each type's `slug`, `provider_slug`, `auth_names` (auth types it accepts), `config_routes` (its form fields) and `sql_dialect` |

Create body:

```json
{
  "label": "Analytics warehouse",
  "description": "",
  "provider_slug": "<the connection type's provider_slug>",
  "connection_config_slug": "<slug from GET /v2/connectionconfig>",
  "auth_ids": ["<auth id>"],
  "config": {"project": "<project>", "dataset": "<dataset>"}
}
```

`label`, `provider_slug` (or `provider_id`), `connection_config_slug` (or `connection_config_id`) and at least one `auth_ids` entry are required; a missing one is 400 naming it. `config` keeps only `project`, `dataset`, `database`, `connection_url`, `ssl_mode`, `bucket` and `file`, and drops any other key without an error; the type's `config_routes` says which it uses. Since an update can't change `config`, pointing at another project or dataset means a new connection, and a data model can't move to it either ([data-models.md](data-models.md#update)).

Connection test or scan failure: check the auth credentials and network access to the external system.

## Auth providers

| Operation | Request |
|---|---|
| List | `GET /v2/auth` |
| Get by id | `GET /v2/auth/{auth_id}` |
| Get by type and id | `GET /v2/auth/{type}/{auth_id}` |
| Create | `POST /v2/auth/{v2_type}` with the body below |
| Update | `PUT /v2/auth/{v2_type}/{auth_id}` with the same body shape |
| Delete | `DELETE /v2/auth/{auth_id}` |

`{v2_type}` is the auth type's `v2_type` from `GET /v2/provider` (`auths[]`), e.g. `header-param-auth`; the snake-case `name` returns 404 `could not find auth type`. Body:

```json
{
  "type": "<auths[].name, e.g. header_param_auth>",
  "label": "Qualtrics token",
  "provider_slug": "<provider slug, e.g. webhook>",
  "config": {"<field from auths[].config[].name>": "<value>"}
}
```

Without `provider_slug` (or `provider_id`) the create fails with 400 `That provider id was not found`. Send credential bodies from a file (`--data-binary @auth.json`, see `references/api.md`) so secrets don't land in shell history or the transcript. OAuth auth cannot be created from the CLI: the user authorizes in the Lytics UI (Settings > Integrations > [Platform]) and you pick up the new id from `GET /v2/auth`. Expired auth: suggest re-creating (or, for OAuth, re-authorizing) it.

## Providers

`GET /v2/provider` lists the available integration types; `connected: true` means auth already exists for that provider. Each provider's `auths[]` lists its auth types (`name`, `v2_type`, `config` fields). `GET /api/workflow` lists the workflows; match `provider_id` to the provider's `id`. Provider not found: list the available providers.

## Discovery flow for a new data-source integration

1. List providers (`GET /v2/provider`).
2. Create auth for the chosen provider.
3. Create a connection using that auth.
4. Scan the connection to discover available data.
5. Review the connection schema.
6. For a warehouse, bring rows onto profiles with a data model ([data-models.md](data-models.md)), or store a lookup table for webhook templates with a reference table ([reference-tables.md](reference-tables.md)).
