# ProjectAtlas Service — API

**Project:** ProjectAtlas
**Component:** Service / Backend API
**Status:** initial contract
**Related:** `requirements.md` (§3, §6), `database.md`, `shared/da-system-protocol.md` (v2.1), `shared/rack.md`

## 1. Scope

Six actions. Every operation the service offers is one of them. There is no REST
resource API alongside this one, and no action exists that `requirements.md` does
not ask for.

| Action | Kind | Rack calls |
|---|---|---|
| `init_database` | write | 2–3 |
| `list_projects` | read | 1 per 500 projects |
| `get_project` | read | 1 |
| `create_project` | write | 1 |
| `update_project` | write | 2–3 |
| `delete_project` | write | 1 |

Protocol version `v1`, service name `project-atlas`.

## 2. Endpoints

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api` | Every action |
| `GET` | `/meta` | Service metadata |

Both require `Authorization: Bearer <OWNER_TOKEN>`.

`/meta` returns:

```json
{
  "service_name": "project-atlas",
  "instance_id": "default",
  "app_version": "1.0.0",
  "protocol_version": "v1"
}
```

`app_version` comes from the `APP_VERSION` binding, `instance_id` from
`INSTANCE_ID`, and neither is derived from the request.

No CORS headers are sent. Clients are Cloudflare Pages Functions calling server
to server, so no browser origin reaches this service.

## 3. Envelope

### 3.1 Request

```json
{
  "version": "v1",
  "type": "request",
  "request_id": "req-001",
  "service": "project-atlas",
  "action": "list_projects",
  "payload": {"limit": 20}
}
```

| Field | Rule |
|---|---|
| `version` | Optional. Absent or `v1` is accepted; anything else is `INVALID_REQUEST` |
| `type` | Must be `request` |
| `request_id` | 1–128 characters, returned unchanged |
| `service` | Ignored for routing; a mismatch is not an error |
| `action` | Must be one of the six above |
| `payload` | Object. Required for every action; `{}` when the action takes nothing |

Unknown **envelope** fields are ignored, so a gateway may add its own. Unknown
**payload** fields are rejected, so a typo fails loudly instead of being dropped.

### 3.2 Response

Success:

```json
{
  "type": "ack",
  "request_id": "req-001",
  "responder_id": "project-atlas/default",
  "payload": {}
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
    "code": "VALIDATION_ERROR",
    "message": "name must be 1-255 characters"
  }
}
```

`responder_id` is `<service>/<instance_id>`. `request_id` is echoed exactly,
including when it is missing from the request — in that case it is `null` and the
request is rejected with `INVALID_REQUEST`.

The `payload` of an `ack` is the `result` object of the action, described per
action in §6. The HTTP status matches the error table in §4.

## 4. Errors

| Code | HTTP | When |
|---|---|---|
| `INVALID_JSON` | 400 | Body is not JSON |
| `INVALID_REQUEST` | 400 | Envelope is malformed, `type` is not `request`, `version` is unsupported, or `action` is unknown |
| `VALIDATION_ERROR` | 400 | A payload field is missing, unknown, the wrong type, or out of range |
| `UNAUTHORIZED` | 401 | Missing, malformed, or wrong bearer token |
| `NOT_FOUND` | 404 | No project with that `id` |
| `DUPLICATE_NAME` | 409 | Another project already uses that name |
| `CONFIGURATION_ERROR` | 500 | A required binding or secret is missing |
| `UPSTREAM_ERROR` | 502 | Rack failed, was unreachable, or returned an unexpected shape |
| `INTERNAL_ERROR` | 500 | A bug in the service |

Rules:

- A Rack credential failure is `UPSTREAM_ERROR` (502), never `UNAUTHORIZED` (401).
  A client must not be able to tell a bad token from a bad deployment.
- `message` is a short sentence naming the field at fault. It never contains a
  Rack message, a SQL fragment, a stack trace, a URL, or a token.
- Errors are raised before any Rack call when the request itself is invalid, and
  before any write when a value fails validation.
- An `id` that is not a positive integer is `VALIDATION_ERROR`, not `NOT_FOUND`.

## 5. Objects

### 5.1 Project

```json
{
  "id": 7,
  "name": "Atlas",
  "category": "Work",
  "description": "",
  "purpose": "",
  "links": [],
  "notes": [],
  "created_at": "2026-01-01T00:00:00Z",
  "updated_at": "2026-01-02T03:04:05Z"
}
```

`name` and `category` come from `c1` and `c2`; the rest come from `t1`. Every
field is always present: `category` is `""` when uncategorized, arrays are `[]`
when empty, and strings are `""` when unset. `created_at` and `updated_at` are
ISO 8601 UTC with a `Z` suffix, converted from Rack's `v1` and `v2`.

### 5.2 Link

```json
{"kind": "repository", "label": "GitHub", "url": "https://example.com/repo"}
```

`kind` is one of `repository`, `deployment`, `documentation`, `ai_conversation`,
`other`. `label` is at most 255 characters and may be empty. `url` is an absolute
`http` or `https` URL of at most 2,048 characters.

### 5.3 Note

```json
{"kind": "note", "title": "Design", "body": "# Heading", "occurred_at": null}
```

`kind` is `note` or `history`. `title` is 1–255 characters. `body` is at most
20,000 characters and is stored verbatim. `occurred_at` is an ISO 8601 UTC
timestamp for `history` and `null` for `note`.

Links and notes have no identifier. They are addressed by position within the
project's array, and the array order is the order the client sent.

## 6. Actions

### 6.1 `init_database`

Creates the table if it is missing. Idempotent, never destructive.

```json
{"action": "init_database", "payload": {}}
```

Result:

```json
{"table": "projects", "created": false, "indexes": ["projects_c1", "projects_v2"]}
```

`created` is `true` only on the run that created the table. `indexes` is passed
through from Rack's `list_indices`, so the names are whatever Rack assigned; the
service does not assume them. Rack calls: `list_tables`, then `create_table` when
missing, then `list_indices`.

### 6.2 `list_projects`

```json
{
  "action": "list_projects",
  "payload": {"q": "atlas", "category": "Work", "limit": 20, "offset": 0}
}
```

| Field | Rule |
|---|---|
| `q` | Optional string, ≤ 200 characters, trimmed; empty or absent means no search |
| `category` | Optional string, ≤ 100 characters; exact match on the whole value |
| `limit` | Optional integer, 1–200, default 50 |
| `offset` | Optional integer, ≥ 0, default 0 |

Result:

```json
{
  "items": [],
  "total": 0,
  "limit": 20,
  "offset": 0
}
```

`q` is a case-insensitive substring search over `name`, `description`, `purpose`,
note titles and note bodies. It is not a word search and has no operators: `q` is
matched literally, so `%` and `_` are ordinary characters.

`category` is compared exactly, case-sensitively. Filtering by `""` selects
uncategorized projects. `q` and `category` combine with AND.

`total` is the number of projects matching the filters before `limit` and
`offset` are applied, so a client can page without a second call.

Order is `name` ascending, compared case-insensitively, with `id` ascending as the
tiebreak. The order is total and stable, so paging cannot skip or repeat a row.
An `offset` past the end returns `items: []` and the true `total`.

Implementation: the service reads every row through `get` and filters, searches,
sorts, and slices in the Worker. One Rack call per 500 projects, regardless of
`limit`.

### 6.3 `get_project`

```json
{"action": "get_project", "payload": {"id": 7}}
```

Result: `{"project": {…}}`, the complete object from §5.1. `NOT_FOUND` when no
row has that `id`.

### 6.4 `create_project`

```json
{
  "action": "create_project",
  "payload": {
    "name": "Atlas",
    "category": "Work",
    "description": "",
    "purpose": "",
    "links": [],
    "notes": []
  }
}
```

Only `name` is required; every other field defaults to `""` or `[]`.

Result: `{"project": {…}}`, the project as stored, including `id`, `created_at`,
and `updated_at`.

Errors: `VALIDATION_ERROR` for a bad field, `DUPLICATE_NAME` when the name is
taken. A name is compared exactly, so `Atlas` and `atlas` are two projects.

### 6.5 `update_project`

```json
{
  "action": "update_project",
  "payload": {"id": 7, "category": "Personal", "notes": []}
}
```

`id` is required. Any other field may be present:

| Field | Effect |
|---|---|
| `name` | Renames the project; `DUPLICATE_NAME` if taken |
| `category`, `description`, `purpose` | Replaces the value |
| `links`, `notes` | Replaces the whole array |

An omitted field is unchanged. A present field is replaced, never merged: sending
`notes: []` deletes every note, and sending a two-item `links` array replaces a
five-item one. To change one note, send the whole array back with that note
changed, which is what a client holding the project already has.

A payload with only `id` is `VALIDATION_ERROR` — an update must change something.

Result: `{"project": {…}}`, the project as stored.

Rack calls: `get` to read the row, `update_c1` then `put` when the name changes,
`put` alone otherwise. The order matters: renaming first means a failure leaves
the row with its new name and its old payload, never a name that disagrees with
its key.

### 6.6 `delete_project`

```json
{"action": "delete_project", "payload": {"id": 7}}
```

Result: `{"deleted": true, "id": 7}`. `NOT_FOUND` when no row has that `id`.

Deletion is permanent. There is no archive, no soft delete, and no undo. The
service never deletes more than one project per call.

## 7. Validation

Applied to every request before a write, in this order: envelope, payload shape,
field values, then existence.

| Field | Rule |
|---|---|
| `name` | 1–255 code points after trimming; inner whitespace kept |
| `category` | 0–100 code points after trimming |
| `description` | ≤ 10,000 code points |
| `purpose` | ≤ 20,000 code points |
| `links` | ≤ 50 entries |
| `notes` | ≤ 100 entries |
| `link.kind` | one of the five values in §5.2 |
| `link.label` | ≤ 255 code points |
| `link.url` | absolute `http`/`https`, ≤ 2,048 characters |
| `note.kind` | `note` or `history` |
| `note.title` | 1–255 code points after trimming |
| `note.body` | ≤ 20,000 code points |
| `note.occurred_at` | ISO 8601 UTC, required for `history`, `null` for `note` |

Lengths are counted in code points, not UTF-16 units, so an emoji counts once.
Strings are trimmed at the edges for the length check and stored trimmed, except
`note.body`, which is stored exactly as sent and only trimmed to test emptiness.

## 8. Authentication

- `Authorization: Bearer <OWNER_TOKEN>` on `/api` and `/meta`.
- The token is compared in constant time against the `OWNER_TOKEN` secret.
- A missing or wrong token is rejected before the envelope is parsed and before
  any Rack call, with `UNAUTHORIZED`.
- Rack credentials (`RACK_READ_TOKEN`, `RACK_WRITE_TOKEN`) are never sent to a
  client, never logged, and never appear in an error.
- The service holds no session, cookie, or user record. One deployment, one owner.

## 9. Examples

List the work projects, twenty at a time:

```bash
curl -s https://atlas.example.com/api \
  -H "Authorization: Bearer $OWNER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"version":"v1","type":"request","request_id":"req-1",
       "service":"project-atlas","action":"list_projects",
       "payload":{"category":"Work","limit":20,"offset":0}}'
```

Create a project:

```bash
curl -s https://atlas.example.com/api \
  -H "Authorization: Bearer $OWNER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"version":"v1","type":"request","request_id":"req-2",
       "service":"project-atlas","action":"create_project",
       "payload":{"name":"Atlas","category":"Work",
                  "purpose":"One place for every project"}}'
```

## 10. Not in this API

Deliberately absent, because `requirements.md` no longer asks for them: project
status, tags, AI platforms and accounts, milestones, technologies, application
settings, statistics, and JSON export/import. Do not add an action for any of
them without a requirement behind it.

Two properties are known and accepted:

- Reads scale with the number of projects, one Rack call per 500. Past a few
  thousand projects this needs `exec` and an approved-statement list.
- `update_project` rewrites the whole payload, so two simultaneous edits to one
  project lose the first. A single owner editing one project at a time makes this
  unlikely; the client re-reads before writing.
