# ProjectAtlas Service — Database

**Project:** ProjectAtlas
**Component:** Service / Backend API
**Status:** initial schema
**Related:** `requirements.md` (§4), `api.md`, `shared/rack.md`

## 1. Authority

`requirements.md` states what the system must do. This document states where the
data lives and where each rule is enforced. If the two disagree, the requirements
win and this document is wrong.

The database is a Cloudflare D1 database reached **only** through the DA Rack
service. The Worker holds no D1 binding, and every operation below is a Rack
action over `POST /api`.

## 2. Layout

One table, `projects`. Rack gives every table the same fixed slots, so the table
exists in full whether a slot is used or not.

| Slot | Type | Use |
|---|---|---|
| `id` | INTEGER | Primary key, assigned by Rack |
| `c1` | VARCHAR(255) | Project name, unique |
| `c2` | VARCHAR(255) | Category, `""` when uncategorized |
| `t1` | TEXT | Project payload as JSON |
| `v1` | TIMESTAMP | Created, written by Rack |
| `v2` | TIMESTAMP | Updated, written by Rack |
| `c3`, `i1`–`i3`, `d1`–`d3`, `t2`, `t3`, `v3` | | Empty |

One row is one project. Everything a project holds beyond its name and category
lives in `t1`, because the alternative — a table per kind of information — costs
thirteen tables, thirteen initialisations, and joins Rack cannot perform.

## 3. `projects`

### 3.1 `c1` — name

- Trimmed at the edges; inner whitespace kept as typed; 1–255 code points.
- Unique, enforced by a unique index. Comparison is case-sensitive, so `Work` and
  `work` are two names. A client avoids the trap by offering the names that
  already exist instead of letting the owner retype them.
- Renaming is `update_c1` followed by `put`, because `put` cannot change `c1`.

### 3.2 `c2` — category

- Trimmed at the edges; 0–100 code points; `""` means uncategorized.
- One category per project. There is no category record: a category exists while
  some project uses it and disappears when none does.
- `/` is an ordinary character and is not interpreted, so `Work/Client` is a
  single category whose name contains a slash. If folders are ever wanted, the
  column already holds the paths and only the filter changes.
- Filtering is exact match on the whole value.

### 3.3 `t1` — payload

JSON object, four fields. An absent field is stored empty, never `null`, so a row
always reads back in the same shape.

```json
{
  "description": "",
  "purpose": "",
  "links": [
    {"kind": "repository", "label": "GitHub", "url": "https://example.com/repo"}
  ],
  "notes": [
    {"kind": "note", "title": "Design", "body": "# Heading", "occurred_at": null}
  ]
}
```

| Field | Rule |
|---|---|
| `description` | String, ≤ 10,000 code points |
| `purpose` | String, ≤ 20,000 code points |
| `links` | ≤ 50 entries of `{kind, label, url}` |
| `notes` | ≤ 100 entries of `{kind, title, body, occurred_at}` |

`link.kind` is one of `repository`, `deployment`, `documentation`,
`ai_conversation`, `other`. `link.url` is an absolute `http` or `https` URL of at
most 2,048 characters. `link.label` is at most 255 characters and may be empty.

`note.kind` is `note` or `history`. `note.title` is 1–255 characters.
`note.body` is at most 20,000 characters and is stored verbatim — never trimmed,
normalised, or truncated; trimming is used only for the emptiness check.
`note.occurred_at` is an ISO 8601 UTC timestamp, required for `history` and
`null` for `note`.

Rules:

- `t1` is written whole. There is no partial update of the JSON: `update_project`
  reads the row, merges the supplied fields, and writes `t1` back.
- The caps keep one row bounded. At the limits a project holds roughly 2 MB,
  which D1 and Rack carry without trouble. Notes are the only field that can
  approach it.
- The payload is validated before it is written. An unknown field, a wrong type,
  an out-of-range length, or an unknown `kind` rejects the whole request.
- Links and notes carry no identifier. They are addressed by position inside the
  project, which is what a client editing one project at a time needs.

### 3.4 `v1`, `v2` — timestamps

Written by Rack: `v1` on insert and never again, `v2` on every update. The service
never writes them and never accepts them from a client. Rack stores
`YYYY-MM-DD HH:MM:SS` in UTC; the Worker converts to ISO 8601 with a `Z` suffix at
the response boundary and never returns the raw form.

`note.occurred_at` inside `t1` is written by the service as ISO 8601 UTC, second
precision. ISO strings sort correctly as text, so the notes array needs no
timestamp column.

### 3.5 Empty slots

`c3`, `i1`–`i3`, `d1`–`d3`, `t2`, `t3`, and `v3` are empty. They are room to grow
without a rebuild, which Rack cannot do: it has no `ALTER TABLE`. Using one is a
decision recorded here, not a migration.

## 4. Indexes

`create_table` produces an index on `v2` and, with `c1_unique: true`, a unique
index on `c1`. Nothing else is needed: with one table there is no foreign key to
index and no second sort column in use.

A further index would be created with `create_index`, called only after
`list_indices` shows it absent so a repeated run stays a no-op. `exec` is not used
for schema work.

## 5. Initialization

`init_database` is idempotent and never destroys data:

1. `list_tables`.
2. If `projects` is missing, `create_table` with `c1_unique: true`.
3. `list_indices` on `projects`, to report what exists.

Three Rack calls on a fresh database, two on a deployed one. It never calls
`drop_table` or `delete`, and it does not call `init_system` — that table belongs
to the Rack deployment, not to this service. Running it twice reports the same
table and indexes as present.

## 6. Query rules

Only these Rack actions are used: `list_tables`, `create_table` and
`list_indices` for initialisation; `get` to read one project or the whole list;
`post`, `put`, `update_c1`, and `delete` to write one.

**`exec` is not used at all.** With one table there is nothing to join, group, or
count in SQL: `list_projects` reads rows and filters, searches, sorts, and
paginates in the Worker, and `total` is the length of the filtered array. That
also removes every question about SQL injection from the service, because no SQL
text is ever built.

Reading the full list uses `get` with `limit: 500`, following `cursor` while a
full page comes back — one Rack call per 500 projects.

Rules:

- No request value reaches Rack as SQL; `get` filters are column values.
- Rack's `results` and `meta` are mapped to API objects in the Worker and never
  passed through to a client.
- A `put` sends only the columns being changed.
- `delete` always carries a filter. Deleting every row is not an operation this
  service performs.

## 7. Write order

One table means one call per write: `post` creates, `put` updates, `delete`
removes. A rename is the only two-call write, ordered key first, so a failure
leaves the row with its new name and its old payload rather than a name that
disagrees with its key.

Nothing spans tables, so nothing can half-succeed across tables. Rack has no
transaction, and with one table the service does not need one.

## 8. Enforcement

| Rule | Enforced by | How |
|---|---|---|
| Project names are unique | database | unique index on `c1` |
| A name is 1–255 code points | Worker | length check before the write |
| A category is ≤ 100 code points | Worker | length check before the write |
| `t1` matches the declared shape | Worker | full validation before the write |
| `link.kind` and `note.kind` are known values | Worker | rejected otherwise |
| A `history` note has `occurred_at` | Worker | rejected otherwise |
| Lengths are counted in code points | Worker | not UTF-16 units |
| `created_at` and `updated_at` are truthful | database | written by Rack, never by the service |

Only the first row is a database guarantee. Everything else is Worker behaviour,
and a direct write through Rack with the write token can break it. That is
accepted: the write token is the owner's own credential.

## 9. Schema changes

Rack has no `ALTER TABLE`, so a slot's meaning is a decision rather than a schema
change: start writing to an empty slot and record it here.

Adding a table is `create_table` in `init_database`. Rebuilding `projects`
destroys its data unless it is copied out through Rack first, and it is an owner
operation, never an automatic one. This document and the database must change
together, because there is no migration history to reconstruct either from.

## 10. Pending decisions

- Notes live inside the payload. If a project ever holds hundreds of KB, they move
  to `t2` as their own JSON — no schema change, since `t2` is already there.
- `t1` is written whole, so two simultaneous edits to one project lose the first.
  A single owner editing one project at a time makes this unlikely; the client
  re-reads before writing.
- The 50-link and 100-note caps are estimates. Raising them raises the row size
  proportionally.
