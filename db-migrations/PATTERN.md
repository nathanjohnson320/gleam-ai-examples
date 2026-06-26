# Pattern: Database Migrations (dbmate)

## When to use

Any schema change: new tables, columns, indexes, constraints.

## Prerequisites

- Postgres (local Docker or managed)
- [dbmate](https://github.com/amacneil/dbmate) via npm:

```json
{
  "scripts": {
    "db:up": "dbmate up",
    "db:down": "dbmate down",
    "db:new": "dbmate new",
    "db:status": "dbmate status"
  },
  "devDependencies": {
    "dbmate": "^2.15.0"
  }
}
```

Set `DATABASE_URL` in `.env` (or export it):

```
DATABASE_URL=postgres://postgres:postgres@127.0.0.1:5432/myapp?sslmode=disable
```

Migrations live in `db/migrations/`.

## Commands

```bash
npm run db:new add_items_table
# edit db/migrations/YYYYMMDDHHMMSS_add_items_table.sql
npm run db:up
npm run db:down      # rollback one migration
npm run db:status
```

## File format

Each migration has `-- migrate:up` and `-- migrate:down`.

---

## Example schema (used across other patterns)

### Parent table — workspaces

**File:** `db/migrations/20260101000000_workspaces.sql`

```sql
-- migrate:up
create table workspaces (
  id uuid primary key default gen_random_uuid(),
  slug varchar(64) not null unique,
  name varchar(255) not null,
  created_at timestamptz not null default now()
);

-- migrate:down
drop table if exists workspaces;
```

### Child table — items

**File:** `db/migrations/20260102000000_items.sql`

```sql
-- migrate:up
create table items (
  id uuid primary key default gen_random_uuid(),
  workspace_id uuid not null references workspaces(id) on delete cascade,
  title varchar(255) not null,
  description text,
  status varchar(32) not null default 'active',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create index items_workspace_id_idx on items(workspace_id);
create index items_status_idx on items(status);

-- migrate:down
drop index if exists items_status_idx;
drop index if exists items_workspace_id_idx;
drop table if exists items;
```

---

## Conventions

| Rule | Example |
|------|---------|
| UUID primary keys | `id uuid primary key default gen_random_uuid()` |
| Scope with FK + cascade | `references workspaces(id) on delete cascade` |
| Timestamps | `created_at timestamptz not null default now()` |
| Index FK/filter columns | `create index items_workspace_id_idx ...` |
| Always write `-- migrate:down` | Enables safe rollback in dev |

---

## Workflow after a migration

```
1. npm run db:new my_feature
2. Write up/down SQL
3. npm run db:up
4. Add .sql query files in src/sql/ (see db-functions pattern)
5. gleam run -m squirrel          ← regenerates src/sql.gleam — never write it by hand
6. Add wrappers in database.gleam
```

Step 5 is **required** every time you add or change a file in `src/sql/`. Squirrel generates all `sql.*` functions and row types; do not create those manually.

For tests, point a separate `DATABASE_URL` at a test database (e.g. port 5433, database `myapp_test`) and reset between tests.

---

## Checklist

- [ ] Up migration creates schema
- [ ] Down migration reverses up exactly
- [ ] Indexes on columns used in WHERE/JOIN
- [ ] `db:up` applied before adding `.sql` query files
- [ ] `gleam run -m squirrel` run after any new/changed `.sql` file

## Anti-patterns

- Editing migrations that have already been applied in shared environments (add a new migration instead)
- Schema changes without a migration file
- Manually writing `src/sql.gleam` or generated `sql.*` functions instead of running Squirrel
