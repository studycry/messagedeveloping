# ProjectAtlas Service — API Contract

**Project:** ProjectAtlas
**Component:** Service / Backend API
**Status:** initial contract
**Related:** `requirements.md` (§3, §5, §6), `database.md`, `shared/da-system-protocol.md` (v2.1), `shared/rack.md`

## 1. Authority

`requirements.md` states what the service must do. This document states what goes
on the wire. If the two disagree, the requirements win and this document is
wrong.

The database layout and the enforcement of each storage rule are in
`database.md` and are not repeated here.

## 2. Configuration

The Worker is configured entirely through environment bindings and secrets. No
source change is needed to deploy it for a different owner.

| Name | Kind | Meaning |
|---|---|---|
| `OWNER_TOKEN` | secret | Bearer token accepted on `/api` and `/meta` |
| `RACK_URL` | var | Base URL of the owner's Rack deployment, for example `https://rack.example.workers.dev` |
| `RACK_READ_TOKEN` | secret | Rack token allowing `get`, `list_tables`, `list_indices` |
| `RACK_WRITE_TOKEN` | secret | Rack token allowing every action |
| `INSTANCE_ID` | var | Instance name used in `responder_id`; default `default` |
| `APP_VERSION` | var | Application version reported by `/meta`; injected from `package.json` at build |

Rules:

- `OWNER_TOKEN` and the Rack tokens are never interchangeable and never equal.
  Startup validation rejects a deployment where they are, rather than running.
- Read operations use `RACK_READ_TOKEN`; write operations use
  `RACK_WRITE_TOKEN`. A read never uses the write token.
- No binding is exposed through the API. `get_settings` returns application
  settings, never configuration.
- The Worker has no D1 binding and no R2 binding.

## 3. Transport

| Request | Result |
|---|---|
| `POST /api` | DA request/response, `application/json` |
| `GET /api` | `405`, `Allow: POST` |
| `GET /meta` | Service descriptor, `application/json` |
| `POST /meta` | `405`, `Allow: GET` |
| `POST /raw`, `GET /raw` | `501` `NOT_IMPLEMENTED` — the service stores no files |
| any other path | `404` `NOT_FOUND` |

- Requests and responses are JSON, `Content-Type: application/json; charset=utf-8`.
- Request bodies above 4 MB are rejected with `413` `PAYLOAD_TOO_LARGE` before
  parsing.
- `Authorization: Bearer <OWNER_TOKEN>` is required on `/api` and `/meta`. It is
  compared in constant time. A missing, malformed, or wrong token returns `401`
  `UNAUTHORIZED` before any other processing.
- No CORS headers are emitted. Clients call the service from a Cloudflare Pages
  Function or another server-side process, never from browser JavaScript, so no
  browser ever holds the token and no preflight is needed.
- The service sets no cookies and keeps no session state.

## 4. Envelope

```json
{
  "version": "v1",
  "type": "request",
  "request_id": "req-001",
  "service": "project-atlas",
  "action": "list_projects",
  "payload": {}
}
```

| Field | Required | Rule |
|---|---|---|
| `version` | no | Defaults to `v1`. Any value other than `v1` returns `400` `UNSUPPORTED_VERSION` |
| `type` | yes | Must be `request` |
| `request_id` | yes | String, 1–128 characters, echoed unchanged |
| `service` | no | Accepted and ignored. One service answers on this endpoint; gateways use the field for routing |
| `action` | yes | One of the actions in §9 |
| `payload` | yes | Object. An action with no parameters takes `{}` |

Envelope violations return `400` `INVALID_REQUEST` with `request_id` echoed when
it was readable, and `null` when it was not.

## 5. Responses

Success:

```json
{
  "type": "ack",
  "request_id": "req-001",
  "responder_id": "project-atlas/default",
  "payload": { }
}
```

Failure:

```json
{
  "type": "nack",
  "request_id": "req-001",
  "responder_id": "project-atlas/default",
  "payload": {
    "status": "error",
    "code": "NOT_FOUND",
    "message": "project not found",
    "details": []
  }
}
```

- `responder_id` is always `project-atlas/<INSTANCE_ID>`. It is the service's own
  identity; the service never rewrites the identity of an upstream response.
- `payload` on an `ack` is the action result object described in §9. There is no
  wrapper inside it.
- `payload` on a `nack` is always `{status: "error", code, message}` plus
  `details` when the failure is a validation failure. `details` is an array of at
  most 20 `{field, message}` objects, where `field` is a JSON path such as
  `payload.links[3].url`.
- `message` is a short human-readable sentence. It never contains SQL, a stack
  trace, a column name, an environment value, a token, or a Rack error string.
- The HTTP status matches the outcome: `200` for `ack`, the status from §7 for
  `nack`.

## 6. Common value rules

### 6.1 Identity

- `id` is a positive integer. `0`, negative, fractional, string, or absent values
  are `INVALID_REQUEST`.
- `key` is a read-only, normalized form of a name (`database.md` §4). Clients
  never send it. It appears in responses and in export files as a stable
  reference.

### 6.2 Text

- Lengths count Unicode code points, as JSON Schema does. A JavaScript
  `string.length` counts UTF-16 code units and disagrees for emoji, so the Worker
  counts code points explicitly.
- Names, labels, and titles are trimmed at the edges; inner whitespace is kept in
  the stored value and collapsed in the key.
- Prose — descriptions, purposes, note bodies, development information — is
  stored verbatim. It is never trimmed, normalized, or truncated. Trimming is
  used only for the emptiness check.
- Empty optional text is stored and returned as `""`, never as `null`. A slot the
  owner never filled reads back as `""`.
- `null` for an optional field means "absent" in a create payload and "clear" in
  an update payload. `null` for a required field is `INVALID_REQUEST`.

| Field | Limit |
|---|---|
| name, label, title | 1–255 |
| category, tag, platform, project key | 1–255 (derived) |
| description | ≤ 10,000 |
| purpose, development information | ≤ 20,000 |
| note body | ≤ 100,000 |
| milestone description | ≤ 5,000 |
| URL | ≤ 2,048, absolute `http` or `https` |
| technology name | 1–100 |
| setting key | 1–64, `[a-z0-9_]` |
| setting value | ≤ 10,000 serialized |

### 6.3 Timestamps

- ISO 8601 UTC with a `Z` suffix, second precision, exactly
  `YYYY-MM-DDTHH:MM:SSZ`. Any other form is `INVALID_REQUEST`.
- `created_at`, `updated_at`, and `completed_at` are assigned by the service and
  are never accepted from a payload.
- `occurred_at` (history notes) and `due_at` (milestones) are supplied by the
  client in the form above.
- Rack stores `created_at` and `updated_at` itself; the Worker converts them to
  this form at the response boundary.

### 6.4 Enumerations

| Field | Values |
|---|---|
| project `status` | `active`, `paused`, `completed`, `abandoned`, `archived` |
| milestone `status` | `planned`, `in_progress`, `completed`, `cancelled` |
| link `kind` | `repository`, `deployment`, `documentation`, `ai_conversation`, `other` |
| note `kind` | `note`, `history` |
| technology `kind` | `language`, `framework`, `library`, `tool`, `database`, `platform`, `other` |

An unknown value is `INVALID_REQUEST`. Values are matched case-sensitively.

### 6.5 Payload strictness

- Every payload field must be declared for its action. An undeclared field is
  `INVALID_REQUEST`; the service does not silently ignore typos.
- Numbers must be JSON numbers, not numeric strings.
- Arrays are bounded: `tag_ids` and `account_ids` ≤ 200 entries, `technologies` ≤
  100 entries, `settings` ≤ 50 keys.
- Duplicate entries inside one array are collapsed, not rejected.
- No payload of any action accepts a credential. Field names matching
  `password`, `passwd`, `secret`, `token`, `api_key`, `apikey`, `credential`,
  `credentials`, `auth`, `bearer`, `cookie`, `session`, `private_key` are
  rejected at any depth, including inside `ai_accounts` payloads. This is how
  `requirements.md` §5.2 is enforced on the wire.

## 7. Errors

| HTTP | `code` | Cause |
|---|---|---|
| 400 | `INVALID_JSON` | Body is not valid JSON |
| 400 | `INVALID_REQUEST` | Envelope or payload missing, malformed, out of range, or undeclared |
| 400 | `UNKNOWN_ACTION` | `action` is not one of §9 |
| 400 | `UNSUPPORTED_VERSION` | `version` is not `v1` |
| 401 | `UNAUTHORIZED` | Missing or invalid bearer token |
| 404 | `NOT_FOUND` | The addressed row, or the requested path, does not exist |
| 405 | `METHOD_NOT_ALLOWED` | Wrong method for the path |
| 409 | `DUPLICATE` | A name or key already exists |
| 409 | `CONFLICT` | The row is referenced and cannot be deleted |
| 413 | `PAYLOAD_TOO_LARGE` | Body above 4 MB |
| 413 | `IMPORT_TOO_LARGE` | Import above the record limit (§11) |
| 500 | `INTERNAL_ERROR` | Unexpected failure |
| 501 | `NOT_IMPLEMENTED` | `/raw`, which this service does not provide |
| 502 | `UPSTREAM_ERROR` | Rack failed, was unreachable, or rejected its credentials |

Mapping from Rack:

| Rack outcome | Service response |
|---|---|
| `ack` | continue |
| `DUPLICATE_KEY` | `409` `DUPLICATE` |
| `NOT_FOUND` | `404` `NOT_FOUND` |
| `INVALID_TABLE`, `INVALID_FIELD`, `INVALID_COLUMN`, `INVALID_VALUE`, `EXEC_FAILED`, `FORBIDDEN_SQL`, `UNKNOWN_ACTION`, `REQUEST_FAILED`, `INVALID_JSON` | `502` `UPSTREAM_ERROR` — a payload the Worker built should always be valid, so this is a defect, not a client error |
| `UNAUTHORIZED`, `FORBIDDEN`, `CONFIGURATION_ERROR` | `502` `UPSTREAM_ERROR`. A Rack credential problem is a deployment fault and must never surface as `401` to the client |
| `INTERNAL_ERROR` or a transport failure | `502` `UPSTREAM_ERROR` |

A Rack `message` is never forwarded. The service writes its own message and, for
`UPSTREAM_ERROR`, one fixed sentence.

## 8. Lists, filtering, pagination

Every list action returns:

```json
{ "total": 42, "limit": 20, "offset": 0, "items": [] }
```

- `limit` is 1–100, default 20.
- `offset` is ≥ 0, default 0.
- `total` is the number of rows matching the filters, ignoring `limit` and
  `offset`.
- `items` is ordered and may be empty. `offset` past the end returns
  `{total, limit, offset, items: []}` with `200`, not `NOT_FOUND`.
- Pagination is `limit`/`offset` rather than a cursor. Every list is ordered by a
  column the owner can change (`updated_at`, `name`), and cursor paging over a
  mutable sort column silently skips or repeats rows. Offset paging tolerates
  ties.
- Each list action declares its own `sort` whitelist and its default. `sort` is
  never taken from the request as a SQL fragment.
- Filtering is equality on declared fields only, except `list_projects`, which
  also supports free-text search and a tag or technology filter (§9.2).

## 9. Actions

Fifty actions in eleven groups. `payload` is an object in every case.

| Group | Actions |
|---|---|
| Service | `init_database`, `get_dashboard`, `get_settings`, `update_settings`, `export_data`, `import_data` |
| Projects | `create_project`, `get_project`, `list_projects`, `update_project`, `delete_project` |
| Categories | `create_category`, `get_category`, `list_categories`, `update_category`, `delete_category` |
| Tags | `create_tag`, `get_tag`, `list_tags`, `update_tag`, `delete_tag` |
| Technologies | `list_technologies` |
| AI platforms | `create_platform`, `get_platform`, `list_platforms`, `update_platform`, `delete_platform` |
| AI accounts | `create_account`, `get_account`, `list_accounts`, `update_account`, `delete_account` |
| Project relations | `set_project_tags`, `set_project_accounts`, `set_project_technologies` |
| Links | `create_link`, `get_link`, `list_links`, `update_link`, `delete_link` |
| Notes | `create_note`, `get_note`, `list_notes`, `update_note`, `delete_note` |
| Milestones | `create_milestone`, `get_milestone`, `list_milestones`, `update_milestone`, `delete_milestone` |

### 9.1 Service

**`init_database`** — payload `{}`. Creates missing tables and indexes, then
records `schema_version`. Idempotent and non-destructive (`database.md` §7).

```json
{
  "schema_version": 1,
  "tables_created": ["projects"],
  "tables_present": ["settings", "categories", "..."],
  "indexes_created": ["idx_projects_c3"],
  "indexes_present": ["idx_projects_v2", "idx_projects_c1"]
}
```

**`get_dashboard`** — payload `{}`. Two Rack calls, never a full scan of a table.

```json
{
  "projects": {
    "total": 12,
    "by_status": {"active": 5, "paused": 2, "completed": 3, "abandoned": 1, "archived": 1}
  },
  "categories": 3,
  "tags": 8,
  "platforms": 2,
  "accounts": 4,
  "links": 20,
  "notes": 15,
  "milestones": {
    "total": 9,
    "by_status": {"planned": 4, "in_progress": 2, "completed": 3, "cancelled": 0},
    "overdue": 1,
    "due_soon": 2
  },
  "recent_projects": []
}
```

`overdue` counts milestones whose status is not `completed` or `cancelled` and
whose `due_at` is in the past. `due_soon` counts those due within the next 14
days. `recent_projects` holds up to 5 `ProjectSummary` objects ordered by
`updated_at` descending.

**`get_settings`** — payload `{}`.

```json
{"settings": {"theme": "dark", "default_status": "active"}}
```

**`update_settings`** — payload `{"settings": {"key": value, "gone": null}}`.
Merge semantics: a key with a value is created or replaced, a key with `null` is
deleted, an absent key is untouched. At most 50 keys per request. Returns the full
settings object after the change.

**`export_data`** — payload `{}`. Returns the structure in §11.1.

**`import_data`** — payload `{"data": {…}, "replace": true}`. Replaces the
owner's data with the payload. `replace` must be exactly `true`; its absence is
`INVALID_REQUEST`, so no accidental wipe is possible. See §11.2.

### 9.2 Projects

**`create_project`**

| Field | Required | Rule |
|---|---|---|
| `name` | yes | 1–255, unique case-insensitively |
| `description` | no | ≤ 10,000, default `""` |
| `purpose` | no | ≤ 20,000, default `""` |
| `development_info` | no | ≤ 20,000, default `""` |
| `status` | no | enum, default `active` |
| `category_id` | no | must exist; absent or `null` means uncategorized |

Returns the new `ProjectSummary`. `409` `DUPLICATE` when the key exists.

**`get_project`** — `{"id": 1}`. Returns `Project`: the summary fields plus
`purpose`, `development_info`, `technologies`, `accounts`, `links`, and
`milestones`. Notes are **not** inline, because a note body is unbounded; use
`list_notes`. `404` when unknown.

**`list_projects`**

| Field | Rule |
|---|---|
| `q` | Free-text search, 1–100 characters, case-insensitive `LIKE` over `name`, `description`, and `purpose` |
| `status` | enum |
| `category_id` | integer; `0` selects uncategorized projects |
| `tag_id` | integer; projects carrying that tag |
| `technology` | technology name, matched on its normalized key |
| `sort` | `updated` (default), `created`, `name` |
| `order` | `desc` (default) or `asc`. For `name` the default is `asc` |
| `limit`, `offset` | §8 |

Returns `{total, limit, offset, items: [ProjectSummary]}`. `ProjectSummary`
carries `tags` and `category` so a list page renders without further calls.

**`update_project`** — `{"id": 1, …}` with any subset of `name`, `description`,
`purpose`, `development_info`, `status`, `category_id`. Omitted fields are
untouched; `null` clears an optional field. Returns the updated `ProjectSummary`.

- Changing `status` to `completed` sets `completed_at` to now.
- Changing `status` away from `completed` clears `completed_at`.
- Renaming writes the new key first (`update_c1`) and the new name second, after
  confirming the new key is free. A key clash is `409` `DUPLICATE` and nothing is
  written.

**`delete_project`** — `{"id": 1}`. Removes the project and its tags,
technologies, accounts, links, notes, and milestones (`database.md` §10). Returns
`{"deleted": true, "id": 1}`. `404` when unknown.

### 9.3 Categories

| Action | Payload | Result |
|---|---|---|
| `create_category` | `{name, description?}` | `Category` |
| `get_category` | `{id}` | `Category` |
| `list_categories` | `{sort?, order?, limit?, offset?}` | `{total, limit, offset, items: [Category]}` |
| `update_category` | `{id, name?, description?}` | `Category` |
| `delete_category` | `{id}` | `{deleted: true, id}` |

- `sort` is `name` (default, `asc`) or `created` (`desc`).
- `Category` carries `project_count`, computed with one grouped count.
- Deleting a category that any project uses returns `409` `CONFLICT` and changes
  nothing. The owner reassigns those projects first.
- Deleting a category that no project uses deletes it. No project row is
  rewritten.

### 9.4 Tags

| Action | Payload | Result |
|---|---|---|
| `create_tag` | `{name}` | `Tag` |
| `get_tag` | `{id}` | `Tag` |
| `list_tags` | `{sort?, order?, limit?, offset?}` | `{total, limit, offset, items: [Tag]}` |
| `update_tag` | `{id, name}` | `Tag` |
| `delete_tag` | `{id}` | `{deleted: true, id}` |

- `sort` is `name` (default, `asc`) or `created` (`desc`).
- Deleting a tag removes it from every project first, then deletes it.
- Tag lists are not searchable. A tag list is small, so a client filters the page
  it already holds.

### 9.5 Technologies

**`list_technologies`** — payload `{}`. Returns the distinct technologies in use,
with how many projects use each.

```json
{"items": [{"name": "TypeScript", "project_count": 4}], "truncated": false}
```

Ordered by name ascending, capped at 500 rows; `truncated` reports the cap. This
is the only source of the values accepted by the `technology` filter of
`list_projects`. There is no create, update, or delete action: technologies
belong to a project and are replaced by `set_project_technologies`.

### 9.6 AI platforms

| Action | Payload | Result |
|---|---|---|
| `create_platform` | `{name, description?, url?}` | `Platform` |
| `get_platform` | `{id}` | `Platform` |
| `list_platforms` | `{sort?, order?, limit?, offset?}` | `{total, limit, offset, items: [Platform]}` |
| `update_platform` | `{id, name?, description?, url?}` | `Platform` |
| `delete_platform` | `{id}` | `{deleted: true, id}` |

- `sort` is `name` (default, `asc`) or `created` (`desc`).
- `Platform` carries `account_count`, computed with one grouped count.
- Deleting a platform that still has accounts returns `409` `CONFLICT`. Delete
  its accounts first, so no account is silently orphaned.

### 9.7 AI accounts

| Action | Payload | Result |
|---|---|---|
| `create_account` | `{platform_id, label, description?}` | `Account` |
| `get_account` | `{id}` | `Account` |
| `list_accounts` | `{platform_id?, sort?, order?, limit?, offset?}` | `{total, limit, offset, items: [Account]}` |
| `update_account` | `{id, label?, description?}` | `Account` |
| `delete_account` | `{id}` | `{deleted: true, id}` |

- `label` is unique per platform, case-insensitively; a clash is `409`
  `DUPLICATE`. The same label on another platform is allowed.
- `platform_id` is not changeable. An account belongs to the platform it was
  created under; moving it means deleting and recreating it.
- `sort` is `label` (default, `asc`) or `created` (`desc`).
- `description` is prose about the account — plan name, usage, purpose. It is the
  only free-text field. Credentials are rejected on the wire (§6.5) and no
  credential slot exists in `database.md` §5.9.
- Deleting an account removes it from every project first, then deletes it.

### 9.8 Project relations

These three actions replace a whole set. They are idempotent: sending the same
set twice leaves the same rows.

| Action | Payload | Result |
|---|---|---|
| `set_project_tags` | `{project_id, tag_ids}` | `{"project_id": 1, "tags": [Tag]}` |
| `set_project_accounts` | `{project_id, account_ids}` | `{"project_id": 1, "accounts": [Account]}` |
| `set_project_technologies` | `{project_id, technologies}` | `{"project_id": 1, "technologies": [Technology]}` |

- `tag_ids` and `account_ids` are arrays of positive integers, at most 200 each.
  Duplicates are collapsed. Every id must exist; one unknown id is
  `INVALID_REQUEST` and nothing is written.
- `technologies` is an array of at most 100 objects `{name, kind?}`, `kind`
  defaulting to `other`. Names are unique inside the array after normalization; a
  repeat is collapsed into one entry. Unknown `kind` is `INVALID_REQUEST`.
- An empty array clears the set.
- Replacing a set deletes the old rows, then inserts the new ones. An
  interruption between the two leaves fewer associations, never duplicates, and
  re-sending the request repairs it.
- Each action returns the resulting set in the same shape a project detail uses,
  so a client does not need a second read.

### 9.9 Links

| Action | Payload | Result |
|---|---|---|
| `create_link` | `{project_id, kind, url, label?}` | `Link` |
| `get_link` | `{id}` | `Link` |
| `list_links` | `{project_id?, kind?, sort?, order?, limit?, offset?}` | `{total, limit, offset, items: [Link]}` |
| `update_link` | `{id, kind?, url?, label?}` | `Link` |
| `delete_link` | `{id}` | `{deleted: true, id}` |

- `kind` is required on create and has no default, because a link with an unknown
  purpose is not useful.
- `label` defaults to `""`. A project may hold many links of the same kind.
- `sort` is `created` (default, `asc`) or `updated` (`desc`). A manual order does
  not exist; `database.md` §15 records the unused slot for it.
- `project_id` is not changeable.

### 9.10 Notes

| Action | Payload | Result |
|---|---|---|
| `create_note` | `{project_id, title, kind?, body?, occurred_at?}` | `Note` |
| `get_note` | `{id}` | `Note` |
| `list_notes` | `{project_id?, kind?, sort?, order?, limit?, offset?}` | `{total, limit, offset, items: [Note]}` |
| `update_note` | `{id, title?, kind?, body?, occurred_at?}` | `Note` |
| `delete_note` | `{id}` | `{deleted: true, id}` |

- `kind` defaults to `note`. `occurred_at` is required for `history` and rejected
  for `note`.
- `body` defaults to `""` and is stored verbatim, up to 100,000 characters.
- `sort` is `created` (default, `desc`), `updated` (`desc`), or `occurred`
  (`desc`). `occurred` orders by `occurred_at` as text, so entries without it
  sort last in the default direction and first with `order: asc`.
- `list_notes` without `project_id` lists across all projects, which is what a
  global history view needs.
- Notes are listed and read one at a time on purpose. `get_project` does not
  embed them.

### 9.11 Milestones

| Action | Payload | Result |
|---|---|---|
| `create_milestone` | `{project_id, title, description?, status?, due_at?}` | `Milestone` |
| `get_milestone` | `{id}` | `Milestone` |
| `list_milestones` | `{project_id?, status?, sort?, order?, limit?, offset?}` | `{total, limit, offset, items: [Milestone]}` |
| `update_milestone` | `{id, title?, description?, status?, due_at?}` | `Milestone` |
| `delete_milestone` | `{id}` | `{deleted: true, id}` |

- `status` defaults to `planned`. Moving to `completed` sets `completed_at` to
  now; moving away from it clears `completed_at`. `completed_at` is never
  accepted from a payload.
- `due_at` is optional. `sort` is `due` (default, `asc`), `created` (`asc`), or
  `status`. `due` orders by `due_at` as text, so milestones without a due date
  sort first; a client that wants them last pages with `order: desc` or filters
  them out.
- Milestone titles are not unique.

## 10. Objects

`ProjectSummary`:

```json
{
  "id": 1,
  "key": "my-project",
  "name": "My Project",
  "status": "active",
  "category": {"id": 2, "key": "work", "name": "Work"},
  "description": "",
  "tags": [{"id": 3, "key": "backend", "name": "backend"}],
  "created_at": "2026-01-01T09:00:00Z",
  "updated_at": "2026-01-02T10:30:00Z",
  "completed_at": null
}
```

`Project` — everything in `ProjectSummary` plus:

```json
{
  "purpose": "",
  "development_info": "",
  "technologies": [{"name": "TypeScript", "kind": "language"}],
  "accounts": [{"id": 4, "label": "work", "platform": {"id": 5, "name": "ChatGPT"}}],
  "links": [{"id": 6, "kind": "repository", "label": "GitHub", "url": "https://…", "created_at": "…", "updated_at": "…"}],
  "milestones": [{"id": 7, "title": "v1", "status": "planned", "description": "", "due_at": null, "completed_at": null, "created_at": "…", "updated_at": "…"}]
}
```

`Category`:

```json
{"id": 2, "key": "work", "name": "Work", "description": "", "project_count": 4, "created_at": "…", "updated_at": "…"}
```

`Tag`:

```json
{"id": 3, "key": "backend", "name": "backend", "created_at": "…", "updated_at": "…"}
```

`Platform`:

```json
{"id": 5, "key": "chatgpt", "name": "ChatGPT", "description": "", "url": "", "account_count": 2, "created_at": "…", "updated_at": "…"}
```

`Account`:

```json
{"id": 4, "label": "work", "description": "", "platform": {"id": 5, "name": "ChatGPT"}, "created_at": "…", "updated_at": "…"}
```

`Technology`:

```json
{"name": "TypeScript", "kind": "language"}
```

`Link`:

```json
{"id": 6, "project_id": 1, "kind": "repository", "label": "GitHub", "url": "https://…", "created_at": "…", "updated_at": "…"}
```

`Note`:

```json
{"id": 8, "project_id": 1, "kind": "note", "title": "Design", "body": "# …", "occurred_at": null, "created_at": "…", "updated_at": "…"}
```

`Milestone`:

```json
{"id": 7, "project_id": 1, "title": "v1", "status": "planned", "description": "", "due_at": null, "completed_at": null, "created_at": "…", "updated_at": "…"}
```

Rules:

- `key` is read-only and stable for a given name. It changes only when the name
  changes, and it always equals the normalized current name.
- Timestamps in the `…` positions are ISO 8601 UTC with a `Z` suffix.
- An absent optional value is `null` for `category`, `completed_at`, `occurred_at`,
  and `due_at`, and `""` for text.
- No object ever carries a credential, an internal column name (`c1`, `i1`, `v2`),
  or a Rack identifier.

## 11. Export and import

### 11.1 Export

`export_data` returns one JSON document:

```json
{
  "format": "projectatlas-export",
  "schema_version": 1,
  "app_version": "1.0.0",
  "exported_at": "2026-01-02T11:00:00Z",
  "data": {
    "settings": {"theme": "dark"},
    "categories": [{"key": "work", "name": "Work", "description": ""}],
    "tags": [{"key": "backend", "name": "backend"}],
    "platforms": [{"key": "chatgpt", "name": "ChatGPT", "description": "", "url": ""}],
    "accounts": [{"platform_key": "chatgpt", "label": "work", "description": ""}],
    "projects": [
      {
        "key": "my-project",
        "name": "My Project",
        "status": "active",
        "category_key": "work",
        "description": "",
        "purpose": "",
        "development_info": "",
        "completed_at": null,
        "tags": ["backend"],
        "accounts": [{"platform_key": "chatgpt", "label": "work"}],
        "technologies": [{"name": "TypeScript", "kind": "language"}],
        "links": [{"kind": "repository", "label": "GitHub", "url": "https://…"}],
        "notes": [{"kind": "note", "title": "Design", "body": "# …", "occurred_at": null}],
        "milestones": [{"title": "v1", "status": "planned", "description": "", "due_at": null, "completed_at": null}]
      }
    ]
  }
}
```

- References use keys, not numeric ids, so a file is portable between
  deployments.
- `atlas_meta` is excluded. Everything else the owner can see is included.
- **`created_at` and `updated_at` are not exported per row.** Rack assigns them
  on insert and update, and the service cannot write them, so they could not be
  restored. Domain timestamps — `completed_at` on a project or milestone,
  `occurred_at` on a history note, `due_at` on a milestone — are exported and are
  restored.
- An export is a snapshot, taken with one read per table. It is not a
  transaction, so a write that lands during an export may be partially included.

### 11.2 Import

`import_data` payload: `{"data": <the "data" object of §11.1>, "replace": true}`.

The file's top-level `format`, `schema_version`, `app_version`, and `exported_at`
may be sent alongside as `data`'s siblings, or omitted; `format` and
`schema_version` are checked when present.

Procedure:

1. **Validate everything first.** Structure, types, lengths, enumerations,
   timestamp formats, duplicate keys, and every reference. Nothing is written
   while any problem exists. A failure returns `400` `INVALID_REQUEST` with
   `details` naming up to 20 offending paths.
2. **Delete** all rows in `project_tags`, `project_ai_accounts`,
   `project_technologies`, `project_links`, `project_notes`,
   `project_milestones`, `projects`, `categories`, `tags`, `ai_accounts`,
   `ai_platforms`, and `settings`.
3. **Insert** in dependency order: settings, categories, tags, platforms,
   accounts, projects, then associations, technologies, links, notes,
   milestones. Each table is written with `batch_post` in chunks, and the ids
   Rack returns are used to build the new associations.

Limits: 4 MB body, 5,000 records in total, 2,000 projects. Above that the request
is `413` `IMPORT_TOO_LARGE` and nothing is written.

Result:

```json
{"imported": {"categories": 3, "tags": 8, "platforms": 2, "accounts": 4, "projects": 12, "links": 20, "notes": 15, "milestones": 9, "settings": 2}, "warnings": []}
```

Honest failure modes, which the client must handle:

- Rack has no cross-action transaction, so a failure in step 2 or 3 leaves a
  partial dataset. The response is a `nack` and the previous data is gone. The
  only recovery is re-sending a valid import, or importing the export taken
  before.
- Import is therefore destructive by design. `replace: true` is required so it
  cannot happen by accident, and `export_data` is the documented backup step.
- `warnings` reports non-fatal normalization, such as a duplicate tag key in the
  file being collapsed.

## 12. Rack usage per action

Each row is the number of Rack calls in the normal path. The Cloudflare Workers
subrequest limit is 50 per request on the free plan and 1,000 on a paid plan.

| Action | Calls |
|---|---|
| `init_database` | ~30, once per deployment |
| `get_dashboard` | 2 |
| `get_settings` | 1 |
| `update_settings` | 1 + one per changed key (≤ 51) |
| `export_data` | 1 per 500 rows per table, plus joins |
| `import_data` | 1 per 500 rows per table for the deletes, plus one per 50-row chunk |
| `create_project` | 1–2 |
| `get_project` | 8 |
| `list_projects` | 4 |
| `update_project` | 1–3 |
| `delete_project` | 7 |
| `create_category`, `create_tag`, `create_platform` | 1 |
| `list_categories`, `list_platforms` | 3 |
| `list_tags` | 2 |
| `delete_tag` | 3 |
| `delete_category`, `delete_platform` | 2 |
| `create_account` | 3 |
| `list_accounts` | 2 |
| `set_project_tags`, `set_project_accounts` | 4 |
| `set_project_technologies` | 3 |
| `create_link`, `create_note`, `create_milestone` | 2 |
| `list_links`, `list_notes`, `list_milestones` | 2 |
| `list_technologies` | 1 |
| `get_*` and `update_*` on a single row | 1 |
| `delete_link`, `delete_note`, `delete_milestone` | 1 |
| `delete_account` | 2 |

No action exceeds 8 calls except the service-level ones. A dataset large enough
to push `export_data` or `import_data` past the free-plan limit needs the paid
plan; the service does not batch across requests.

## 13. Non-goals

- No REST resource API. Every operation is a DA action (§9).
- No `/raw` endpoint, no file upload, no file storage.
- No direct D1 access, no Rack proxy, no passthrough of a client payload to Rack.
- No multi-user model, no registration, no roles, no sharing, no per-client
  permissions.
- No realtime channel. The protocol mentions a future WebSocket; this service
  does not implement one.
- No server-side rendering, no frontend assets.

## 14. Pending decisions

- `/meta` requires the bearer token, following `requirements.md` §6. If a gateway
  must probe `/meta` unauthenticated, this becomes a two-path rule and the
  requirements need to allow it.
- `list_tags`, `list_categories`, `list_platforms`, and `list_accounts` have no
  free-text search. Their result sets are small. If one grows large, a search
  adds an approved statement to `database.md` §11.
- Export excludes `created_at` and `updated_at` per row (§11.1). Preserving them
  would need a client-managed timestamp column in every table, which costs a slot
  in each.
- Import has no dry-run mode. A `"dry_run": true` flag that validates and reports
  without writing is the obvious next addition.
- Settings have no declared schema. The owner decides the keys; the service only
  stores them.
