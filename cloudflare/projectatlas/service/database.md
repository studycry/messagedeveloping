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
service (`shared/rack.md`). The Worker holds no D1 binding. Every statement in
this document is issued as a Rack action over `POST /api`.

## 2. Layout

Every table uses the Rack standard column layout. The columns are fixed; a table
cannot add, rename, or retype one.

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER | Primary key, assigned by Rack |
| `c1`–`c3` | VARCHAR(255) | Strings, maximum 255 characters |
| `i1`–`i3` | INTEGER | Integers only |
| `d1`–`d3` | DOUBLE | Numbers only |
| `t1`–`t3` | TEXT | Strings of unbounded length |
| `v1` | TIMESTAMP | Written by Rack on insert, never changed |
| `v2` | TIMESTAMP | Written by Rack on update |
| `v3` | TIMESTAMP | Free for the application |

Two consequences drive the whole design:

- **Only one free timestamp per table.** `v1` and `v2` are server-managed, so a
  table can carry exactly one application timestamp in `v3`. Any further
  timestamp is stored as an ISO 8601 UTC string in a `t*` slot. ISO 8601 UTC
  strings sort correctly as text, so ordering by them still works.
- **No `CHECK`, `NOT NULL`, foreign key, or `AUTOINCREMENT`.** `create_table`
  produces none of these. Uniqueness exists only where an index provides it.

Slots not listed as used by a table are **reserved**. Consuming a reserved slot
requires updating this document first (§14).

## 3. Tables

| Table | Purpose | Part of the owner's data |
|---|---|---|
| `atlas_meta` | Schema version and service bookkeeping | no |
| `settings` | Application settings, one row per key | yes |
| `categories` | Project categories | yes |
| `tags` | Tags | yes |
| `projects` | Projects | yes |
| `project_tags` | Project ↔ tag | yes |
| `project_technologies` | Technologies and frameworks of a project | yes |
| `ai_platforms` | AI platforms | yes |
| `ai_accounts` | Accounts under a platform | yes |
| `project_ai_accounts` | Project ↔ AI account | yes |
| `project_links` | External links of a project | yes |
| `project_notes` | Notes and development history of a project | yes |
| `project_milestones` | Milestones of a project | yes |

`atlas_meta` is not owner data. It can be recreated at any time by `init_database`
and is never included in an export.

## 4. Identity and keys

- `id` is the only public identifier. Clients address rows by it. Rack assigns it
  and never reuses a value, so an `id` that once named a row never names a
  different one. An import deletes and re-creates rows, which assigns new `id`s;
  that is why export references use keys, not ids.
- Named entities also carry a **key**: `c1` holds a normalized form of the name,
  and `c2` holds the name as the owner typed it. Normalization is:

  1. Unicode NFKC.
  2. Trim, then collapse every run of whitespace to one space.
  3. Lowercase.

  The key is what the unique index protects, so names are unique
  case-insensitively: `Work`, `work`, and ` work ` are the same key. The name is
  what responses return and what the owner sees.
- Because the key is derived from the name, **renaming changes the key**. A
  rename is written as `update_c1` (new key) followed by `put` (new name), after
  the Worker has confirmed the new key is free. See `api.md` §9.
- `project_technologies.c1` holds the technology name and `c3` its key, so the
  same rule applies inside a project.
- `ai_accounts` uses `c1` (label) and `c2` (label key). Its uniqueness is per
  platform, not global, so the Worker checks it (§12).

## 5. Table definitions

### 5.1 `atlas_meta`

| Slot | Meaning |
|---|---|
| `c1` | Meta key, unique. Currently only `schema_version` |
| `c2` | Value. Currently `1` |
| `v1`, `v2` | Bookkeeping |

`schema_version` is written by `init_database` and read on every startup check.
It is not exposed through the API.

### 5.2 `settings`

| Slot | Meaning |
|---|---|
| `c1` | Setting key, unique, 1–64 characters, `[a-z0-9_]` |
| `t1` | Setting value as JSON text |
| `v1`, `v2` | Bookkeeping |

Values are JSON so a setting can be a string, number, boolean, object, or array.
The Worker parses the stored text and returns the decoded value. A row whose
text is not valid JSON is returned as the raw string, so a hand-edited row
cannot break `get_settings`.

### 5.3 `categories`

| Slot | Meaning |
|---|---|
| `c1` | Key, unique |
| `c2` | Name |
| `t1` | Description |
| `v1`, `v2` | Bookkeeping |

### 5.4 `tags`

| Slot | Meaning |
|---|---|
| `c1` | Key, unique |
| `c2` | Name |
| `v1`, `v2` | Bookkeeping |

### 5.5 `projects`

| Slot | Meaning |
|---|---|
| `c1` | Key, unique |
| `c2` | Name |
| `c3` | Status: `active`, `paused`, `completed`, `abandoned`, `archived` |
| `i1` | `categories.id`, or `0` for uncategorized |
| `i2`, `i3` | Reserved |
| `d1`–`d3` | Reserved |
| `t1` | Description |
| `t2` | Purpose |
| `t3` | Development information |
| `v1` | Creation time |
| `v2` | Last update time |
| `v3` | Completion time; empty unless status is `completed` |

Rules:

- `i1` uses `0` rather than `NULL` because Rack stores no `NULL` through its
  row actions. `0` means "no category", and no category can have `id` `0`.
- `v3` is managed by the Worker: set when the status becomes `completed`, cleared
  when the status leaves `completed`. It is never accepted from a payload.
- Technologies, tags, AI accounts, links, notes, and milestones are **not**
  stored here. They live in their own tables so they can be filtered and
  paginated.

### 5.6 `project_tags`

| Slot | Meaning |
|---|---|
| `i1` | `projects.id` |
| `i2` | `tags.id` |
| `v1` | Bookkeeping |

Rules:

- One row per association. The pair `(i1, i2)` is unique; the Worker enforces it
  by replacing the whole set for a project in one operation rather than by
  adding single rows (§12).
- Deleting a tag deletes its rows here first.
- Deleting a project deletes its rows here first.

### 5.7 `project_technologies`

| Slot | Meaning |
|---|---|
| `i1` | `projects.id` |
| `c1` | Technology name as typed |
| `c2` | Kind: `language`, `framework`, `library`, `tool`, `database`, `platform`, `other` |
| `c3` | Name key (normalized), unique per project |
| `v1` | Bookkeeping |

Technologies are stored per project, not as a shared catalogue. Two projects can
each list `TypeScript`; they are separate rows. The list is replaced as a whole
by `set_project_technologies`, so no single-row add or remove exists.

### 5.8 `ai_platforms`

| Slot | Meaning |
|---|---|
| `c1` | Key, unique |
| `c2` | Name |
| `t1` | Description |
| `t2` | Website URL |
| `v1`, `v2` | Bookkeeping |

### 5.9 `ai_accounts`

| Slot | Meaning |
|---|---|
| `i1` | `ai_platforms.id` |
| `c1` | Label, as typed |
| `c2` | Label key (normalized) |
| `t1` | Description |
| `v1`, `v2` | Bookkeeping |

Rules:

- An account always belongs to exactly one platform. The Worker resolves the
  platform before writing and rejects an unknown one.
- The label is unique per platform, case-insensitively. Uniqueness is
  **Worker-enforced**: it is not a database guarantee, because a unique index on
  the pair `(i1, c2)` cannot be created through Rack's `create_index`, which
  indexes one column.
- **No credentials, ever.** No password, API key, token, or session value is
  stored in any slot of this table. `t1` is prose written by the owner. The
  Worker rejects any payload field whose name looks like a credential
  (`password`, `passwd`, `secret`, `token`, `api_key`, `apikey`, `key`,
  `credential`, `credentials`, `auth`, `bearer`, `cookie`, `session`,
  `private_key`), at any depth.

### 5.10 `project_ai_accounts`

| Slot | Meaning |
|---|---|
| `i1` | `projects.id` |
| `i2` | `ai_accounts.id` |
| `v1` | Bookkeeping |

Rules: one row per association; replaced as a whole per project. Deleting an
account or a project deletes the rows here first.

### 5.11 `project_links`

| Slot | Meaning |
|---|---|
| `i1` | `projects.id` |
| `c1` | Kind: `repository`, `deployment`, `documentation`, `ai_conversation`, `other` |
| `c2` | Label |
| `t1` | URL |
| `v1`, `v2` | Bookkeeping |

Links are addressed by their own `id` because a project can hold many links of
the same kind.

### 5.12 `project_notes`

| Slot | Meaning |
|---|---|
| `i1` | `projects.id` |
| `c1` | Kind: `note` or `history` |
| `c2` | Title |
| `t1` | Body, Markdown text stored verbatim |
| `v1` | Creation time |
| `v2` | Last update time |
| `v3` | `occurred_at`, used by `history` entries; empty for `note` |

Notes and development history share one table. They differ only in `c1` and in
whether `v3` is set, so listing either kind is an equality filter.

Rules:

- `kind` defaults to `note`.
- `occurred_at` is required for `history` and rejected for `note`.
- The body is stored verbatim. The Worker never trims, normalizes, or truncates
  it; trimming is used only for the emptiness check.

### 5.13 `project_milestones`

| Slot | Meaning |
|---|---|
| `i1` | `projects.id` |
| `c1` | Title |
| `c2` | Status: `planned`, `in_progress`, `completed`, `cancelled` |
| `t1` | Description |
| `t2` | `completed_at` as an ISO 8601 UTC string |
| `v1`, `v2` | Bookkeeping |
| `v3` | `due_at` |

Rules:

- `v3` (`due_at`) is the sort column for milestone lists, so it is the typed
  timestamp slot.
- `completed_at` therefore lives in `t2` as ISO 8601 text. It is set by the
  Worker when the status becomes `completed` and cleared otherwise; it is never
  accepted from a payload.
- Milestone titles are not unique. A project may plan the same title twice.

## 6. Indexes

`create_table` always produces an index on `v2`, plus an index on `c1` — unique
when `c1_unique` was requested. Everything else is created explicitly.

| Table | `c1_unique` | Additional indexes |
|---|---|---|
| `atlas_meta` | yes | — |
| `settings` | yes | — |
| `categories` | yes | — |
| `tags` | yes | — |
| `projects` | yes | `c3` (status), `i1` (category) |
| `project_tags` | no | `i1`, `i2` |
| `project_technologies` | no | `i1`, `c3` |
| `ai_platforms` | yes | — |
| `ai_accounts` | no | `i1` |
| `project_ai_accounts` | no | `i1`, `i2` |
| `project_links` | no | `i1` |
| `project_notes` | no | `i1` |
| `project_milestones` | no | `i1`, `c2` |

Indexes are created with `create_index` only after `list_indices` shows the
index is absent. `exec` is not used for schema work, so the approved statement
list in §11 stays read-only.

`(i1, id)` is not needed anywhere: SQLite appends the rowid to every index and
`id` is the rowid, so `(i1)` already serves `WHERE i1 = ? ORDER BY id`.

## 7. Initialization

`init_database` is idempotent and never destroys data. It performs:

1. `list_tables` once.
2. For each table in §3 that is missing, `create_table` with the `c1_unique`
   value from §6.
3. For each table, `list_indices` once, then `create_index` for each index in §6
   that is missing.
4. Read `atlas_meta` for `schema_version`; write `1` with `post` when absent, or
   `put` when it differs.
5. Return the report described in `api.md` §8.1.

It does **not**:

- call `drop_table` or `delete` under any circumstance;
- call `init_system` (the Rack internal table belongs to the Rack deployment);
- alter an existing table. Rack has no `ALTER`, and rebuilding a table would
  destroy data. A column-meaning change is an owner decision recorded in §14.

Running it twice produces the same database and reports every table and index as
already present.

## 8. Timestamps and ordering

- Rack writes `v1` and `v2` as `YYYY-MM-DD HH:MM:SS` in UTC. The Worker converts
  them to ISO 8601 UTC with a `Z` suffix at the response boundary and never
  returns the raw form.
- Application timestamps (`v3`, and `completed_at` in `t2`) are written as
  ISO 8601 UTC with a `Z` suffix, second precision.
- Row order is defined by `id`. `v2` is used for "recently updated" ordering.
  Timestamps are never used to derive identity.

## 9. Enforcement

| Rule | Enforced by | How |
|---|---|---|
| Category, tag, platform, project, setting and meta keys are unique | database | unique index on `c1` |
| An AI account label is unique per platform | Worker | reads the platform's accounts and compares normalized labels |
| A project's category exists | Worker | resolves the category before writing; unknown is rejected |
| An association points at existing rows | Worker | resolves both sides before writing |
| Status values are from the declared sets | Worker | rejects any other string |
| `completed_at` matches the status | Worker | set and cleared with the status |
| A note of kind `history` has `occurred_at` | Worker | rejects the write otherwise |
| `(i1, i2)` pairs are unique | Worker | the set is replaced, not appended |
| Technology names are unique inside a project | Worker | compares keys before writing |
| No credentials are stored | Worker | rejects credential-shaped field names |
| Text lengths fit their slot | Worker | `c*` ≤ 255 code points, `t*` ≤ declared limits |

Only the first row is a database guarantee. Everything else is Worker behaviour,
and a direct write through Rack with the write token can break it. That is
accepted: the write token is the owner's own credential.

## 10. Write order

Rack has no transaction across actions, so multi-table writes are ordered so an
interruption leaves a readable state rather than a broken one.

- **Create** a row first, then its associations. A project with no tags is valid.
- **Delete** associations first, then the row. A link to a deleted row is worse
  than a missing link.
- **Delete a project** removes, in order: `project_tags`,
  `project_ai_accounts`, `project_technologies`, `project_links`,
  `project_notes`, `project_milestones`, then the `projects` row. Six deletes and
  the row, seven Rack calls.
- **Delete a tag** removes its `project_tags` rows, then the `tags` row.
- **Delete an account** removes its `project_ai_accounts` rows, then the row.
- **Delete a category** is refused while any project uses it (§12). The
  alternative — rewriting every affected project — costs one Rack call per
  project and can half-succeed, so it is not offered.
- **Delete a platform** is refused while it has accounts.
- **Replace a set** (`set_project_tags`, `set_project_accounts`,
  `set_project_technologies`) deletes the old rows, then inserts the new ones. A
  failure between the two leaves the project with fewer associations, never with
  duplicates.
- **Import** validates the whole payload before its first write, then deletes and
  rebuilds table by table (`api.md` §11).

## 11. Query rules

Every write goes through Rack row and schema actions: `post`, `batch_post`,
`put`, `update_c1`, `delete`, `create_table`, `create_index`. No write uses
`exec`.

Reads use `get`, `list_tables` and `list_indices`, plus the closed set of
`exec` statements below. Each one exists because `get` cannot express it: `get`
offers equality filters, one sort column, and cursor paging — no `LIKE`, no
`IN`, no `OR`, no `JOIN`, no `COUNT`, no `DISTINCT`.

| ID | Shape | Why `get` cannot do it | Used by |
|---|---|---|---|
| Q1 | `SELECT COUNT(*) AS n FROM <table> [WHERE <equalities>]` | `get` returns rows, not totals | every list action |
| Q2 | `SELECT <project columns> FROM projects [WHERE <equalities>] [(c2 LIKE ? ESCAPE '\' OR t1 LIKE ? ESCAPE '\' OR t2 LIKE ? ESCAPE '\')] [AND id IN (SELECT i1 FROM project_tags WHERE i2 = ?)] [AND id IN (SELECT i1 FROM project_technologies WHERE c3 = ?)] ORDER BY <whitelisted column> <dir> LIMIT ? OFFSET ?` | tag filter, technology filter, free-text search, offset paging | `list_projects` |
| Q3 | `SELECT COUNT(*) AS n FROM projects [WHERE ...]` (same predicate as Q2) | totals for a filtered list | `list_projects` |
| Q4 | `SELECT <columns> FROM <table> WHERE id IN (?,?,…)` | `get` has no `IN`; one call replaces N | `get_project`, batch lookups, import, association validation |
| Q5 | `SELECT pt.i1 AS project_id, t.id AS id, t.c2 AS name FROM project_tags pt JOIN tags t ON t.id = pt.i2 WHERE pt.i1 IN (?,?,…)` | `get` has no `JOIN` | `list_projects`, `export_data` |
| Q6 | `SELECT pa.i1 AS project_id, a.id AS id, a.c1 AS label, a.c2 AS label_key, a.i1 AS platform_id FROM project_ai_accounts pa JOIN ai_accounts a ON a.id = pa.i2 WHERE pa.i1 IN (?,?,…)` | `get` has no `JOIN` | `list_projects`, `export_data` |
| Q7 | One statement of scalar subqueries: `SELECT (SELECT COUNT(*) FROM projects) AS projects, (SELECT COUNT(*) FROM projects WHERE c3 = ?) AS active, …` | a dozen counts, including grouped status counts, in one call instead of a dozen | `get_dashboard` |
| Q8 | `SELECT <whitelisted column> AS key, COUNT(*) AS n FROM <whitelisted table> GROUP BY <whitelisted column>` — pairs: `projects.c3`, `projects.i1`, `ai_accounts.i1` | `get` cannot group | `list_categories`, `list_platforms` |
| Q9 | `SELECT c3 AS key, MIN(c1) AS name, COUNT(*) AS n FROM project_technologies GROUP BY c3 ORDER BY name LIMIT 501` | `get` cannot deduplicate or group | `list_technologies` |

Rules for all of them:

- Every value is a bound parameter. No request value is ever concatenated into a
  SQL string.
- Column names, sort columns, and directions come from fixed whitelists in the
  Worker, never from the request.
- Results are mapped to API objects in the Worker. Rack's `results` and `meta`
  are never passed through to a client.
- Any new statement shape requires an entry in this table first.
- Every read is a single statement, so a read is always consistent within
  itself.

## 12. Referential checks the Worker performs

Rack has no foreign keys, so the Worker resolves references before writing:

| Write | Check |
|---|---|
| create or update a project with a category | `get` on `categories` by `id`; unknown → `INVALID_REQUEST` |
| create an account | `get` on `ai_platforms` by `id`; unknown → `INVALID_REQUEST` |
| set project tags | Q4 on `tags` for every id; a missing id → `INVALID_REQUEST` |
| set project accounts | Q4 on `ai_accounts` for every id; a missing id → `INVALID_REQUEST` |
| create a link, note, or milestone | `get` on `projects` by `id`; unknown → `INVALID_REQUEST` |
| delete a category | Q1 on `projects` where `i1 = ?`; non-zero → `CONFLICT` |
| delete a platform | `get` on `ai_accounts` where `i1 = ?`; any row → `CONFLICT` |
| rename any named entity | `get` on the table where `c1 = <new key>`; any row with another `id` → `DUPLICATE` |

## 13. Data integrity and recovery

- There are no migration files. Rack is the only path to the schema, and §7 is
  the only initializer.
- An interrupted multi-table write leaves a readable state (§10) but may lose an
  association. Re-running the client request repairs it, because the set
  operations are idempotent.
- The recovery path for a damaged dataset is `export_data` before any risky
  change, and `import_data` afterwards. Import replaces the owner's data, so an
  export taken first is the only backup.
- `atlas_meta` is excluded from export (§5.1, `api.md` §11.1). `settings` is owner
  data and is included.

## 14. Schema changes

- Adding meaning to a reserved slot: update this document first, then apply it
  through Rack.
- Adding a table: update this document and `requirements.md` if it changes an
  invariant, then add it to §3, §6, and §7 so `init_database` creates it.
- Renaming, retyping, or removing a used slot: Rack has no `ALTER`, so the table
  must be rebuilt. Rebuilding destroys data unless it is exported first, and it
  is an owner operation, not an automatic one.
- Changing `c1_unique` on an existing table: also an owner operation. A unique
  index cannot be added by `create_table` after the fact; use `create_index` with
  `unique: true` and record it in §6.

## 15. Pending decisions

- `schema_version` is `1` and no migration path exists yet. A second version will
  need a documented procedure here.
- `projects.i2`, `i3`, `d1`–`d3`, and `project_technologies` slot `v2` are unused.
  A "favourite" flag, a manual sort position, or a technology weight would take
  them if the owner asks.
- `ai_accounts` per-platform uniqueness is Worker-enforced. If Rack ever gains a
  composite unique index, it becomes a database guarantee.
