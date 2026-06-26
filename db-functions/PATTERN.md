# Pattern: Database Functions (Squirrel + pog + database.gleam)

## When to use

Any persisted data: CRUD, lookups, joins. HTTP handlers call **`database.*` only** — never raw SQL outside generated `sql.*` functions.

## Prerequisites

Assumes this schema exists (see db-migrations pattern):

```sql
-- workspaces: id uuid, slug, name, created_at
-- items: id uuid, workspace_id → workspaces, title, description, status, created_at, updated_at
```

## Packages

```toml
# gleam.toml
pog = ">= 4.1.0 and < 5.0.0"
youid = ">= 1.5.0 and < 2.0.0"

[dev-dependencies]
squirrel = ">= 4.5.0 and < 5.0.0"
```

Squirrel codegen script (package.json):

```json
{
  "scripts": {
    "db:gen:sql": "gleam run -m squirrel",
    "db:gen:sql:check": "gleam run -m squirrel check"
  }
}
```

## Squirrel codegen (critical)

**You write `.sql` files. Squirrel writes `src/sql.gleam`.**

After every new or edited file in `src/sql/`:

```bash
gleam run -m squirrel
```

Or via npm script: `npm run db:gen:sql` (which runs the same command).

CI check (fails if generated code is stale):

```bash
gleam run -m squirrel check
# or: npm run db:gen:sql:check
```

### Never create manually

Do **not** hand-write any of the following — Squirrel generates them from your `.sql` files:

- `src/sql.gleam` (entire file)
- `sql.*` query functions (e.g. `sql.item_get/3`)
- Squirrel row types (e.g. `sql.ItemGetRow`)
- pog parameter wiring for those queries

If you add a query, create `src/sql/item_get.sql`, run `gleam run -m squirrel`, then reference the generated `sql.item_get` from `database.gleam`.

## Files

| File | Role |
|------|------|
| `src/sql/<name>_<action>.sql` | **You write this** — one query per file; filename = generated function name |
| `src/sql.gleam` | **Squirrel generates this** — never create or edit |
| `src/database.gleam` | **You write this** — domain row types, errors, functions wrapping generated `sql.*` |

## Workflow

1. Migration applied.
2. Add or edit a `.sql` file in `src/sql/`.
3. **Run `gleam run -m squirrel`** — required before writing Gleam that calls `sql.*`.
4. Add domain row types + public functions in `database.gleam` (map from generated Squirrel row types).

---

## Squirrel SQL — get by scoped key

**File:** `src/sql/item_get.sql`

```sql
SELECT
  i.id::text,
  i.title,
  i.description,
  i.status,
  i.created_at::text,
  i.updated_at::text
FROM items i
INNER JOIN workspaces w ON w.id = i.workspace_id
WHERE w.slug = $1 AND i.id::text = $2;
```

Generates: `sql.item_get(db, workspace_slug, item_id) -> Result(pog.Returned(ItemGetRow), pog.QueryError)`

**Conventions:**
- `$1`, `$2`, … → positional function args in generated Gleam
- Cast UUIDs to text: `id::text`
- Use `RETURNING` on INSERT/UPDATE when you need the row back
- Filename = function name (`item_get.sql` → `sql.item_get`)

---

## Squirrel SQL — list by workspace

**File:** `src/sql/item_list.sql`

```sql
SELECT
  i.id::text,
  i.title,
  i.description,
  i.status,
  i.created_at::text,
  i.updated_at::text
FROM items i
INNER JOIN workspaces w ON w.id = i.workspace_id
WHERE w.slug = $1
ORDER BY i.created_at DESC;
```

---

## Squirrel SQL — insert

**File:** `src/sql/item_insert.sql`

```sql
INSERT INTO items (workspace_id, title, description)
SELECT w.id, $2, NULLIF($3, '')
FROM workspaces w
WHERE w.slug = $1
RETURNING
  id::text,
  title,
  description,
  status,
  created_at::text,
  updated_at::text;
```

---

## Generated code usage

These functions exist only **after** you run `gleam run -m squirrel`. Do not write `sql.item_get` or `sql.ItemGetRow` yourself.

```gleam
import pog
import sql

case sql.item_get(db, workspace_slug, item_id) {
  Ok(returned) ->
    case returned.rows {
      [row] -> // row.id, row.title, ...
      _ -> // not found
    }
  Error(e) -> // pog.QueryError
}
```

---

## database.gleam layer

### Row and error types

```gleam
import gleam/option.{type Option}
import pog

pub type ItemRow {
  ItemRow(
    id: String,
    title: String,
    description: Option(String),
    status: String,
    created_at: String,
    updated_at: String,
  )
}

pub type ItemError {
  InvalidTitle
  ItemNotFound
  WorkspaceNotFound
}
```

### Result helpers (private)

```gleam
fn result_map_rows(
  returned: Result(pog.Returned(a), pog.QueryError),
) -> Result(List(a), pog.QueryError) {
  case returned {
    Ok(r) -> Ok(r.rows)
    Error(e) -> Error(e)
  }
}

fn result_map_first_row(
  returned: Result(pog.Returned(a), pog.QueryError),
) -> Result(a, pog.QueryError) {
  case returned {
    Ok(r) ->
      case r.rows {
        [row] -> Ok(row)
        _ -> Error(pog.ConstraintViolated("no row", "query", ""))
      }
    Error(e) -> Error(e)
  }
}

fn result_map_optional_row(
  returned: Result(pog.Returned(a), pog.QueryError),
) -> Result(Option(a), pog.QueryError) {
  case returned {
    Ok(r) ->
      case r.rows {
        [row] -> Ok(option.Some(row))
        _ -> Ok(option.None)
      }
    Error(e) -> Error(e)
  }
}

fn empty_to_none(text: String) -> Option(String) {
  case text {
    "" -> option.None
    other -> option.Some(other)
  }
}

fn nullable_text(value: Option(String)) -> String {
  case value {
    option.Some(text) -> text
    option.None -> ""
  }
}
```

### Row mapping

Map **generated** Squirrel row types (e.g. `sql.ItemGetRow`) to your **domain** types (e.g. `ItemRow`) in `database.gleam`. The Squirrel types are created by codegen — never define them manually.

```gleam
fn item_from_get_row(row: sql.ItemGetRow) -> ItemRow {
  ItemRow(
    id: row.id,
    title: row.title,
    description: empty_to_none(row.description),
    status: row.status,
    created_at: row.created_at,
    updated_at: row.updated_at,
  )
}

fn item_from_list_row(row: sql.ItemListRow) -> ItemRow {
  ItemRow(
    id: row.id,
    title: row.title,
    description: empty_to_none(row.description),
    status: row.status,
    created_at: row.created_at,
    updated_at: row.updated_at,
  )
}
```

### Public functions

```gleam
pub fn get_item(
  db: pog.Connection,
  workspace_slug: String,
  item_id: String,
) -> Result(Option(ItemRow), pog.QueryError) {
  sql.item_get(db, workspace_slug, item_id)
  |> result_map_optional_row
  |> result.map(option.map(_, item_from_get_row))
}

pub fn list_items(
  db: pog.Connection,
  workspace_slug: String,
) -> Result(List(ItemRow), pog.QueryError) {
  sql.item_list(db, workspace_slug)
  |> result_map_rows
  |> result.map(list.map(_, item_from_list_row))
}

pub fn insert_item(
  db: pog.Connection,
  workspace_slug: String,
  title: String,
  description: Option(String),
) -> Result(ItemRow, ItemError) {
  case string.trim(title) {
    "" -> Error(InvalidTitle)
    normalized_title ->
      case
        sql.item_insert(db, workspace_slug, normalized_title, nullable_text(description))
        |> result_map_first_row
      {
        Ok(row) -> Ok(item_from_get_row(row))
        Error(_) -> Error(WorkspaceNotFound)
      }
  }
}
```

---

## Usage from route handler

```gleam
case database.get_item(ctx.db(), workspace_slug, item_id) {
  Ok(option.None) -> wisp.not_found()
  Ok(option.Some(item)) ->
    json.to_string(json_api.item_json(item))
    |> wisp.json_response(200)
  Error(_) -> wisp.internal_server_error()
}
```

Pass `db: pog.Connection` as the first argument to every public database function.

---

## Multi-step orchestration

Combine several `sql.*` calls inside `database.gleam` (e.g. create workspace + default item). Keep route handlers thin.

---

## Checklist

- [ ] Migration applied
- [ ] SQL file(s) added/edited in `src/sql/`
- [ ] **`gleam run -m squirrel` run** (generated `src/sql.gleam` updated)
- [ ] Domain `*Row` and `*Error` types in `database.gleam` (separate from Squirrel row types)
- [ ] Public functions take `pog.Connection` first and call generated `sql.*`
- [ ] Integration test (see integration-tests pattern)

## Anti-patterns

- Manually creating or editing `src/sql.gleam`
- Manually writing `sql.*` functions or `sql.*Row` types
- Using `sql.item_get` in Gleam before running Squirrel
- SQL strings in route handlers
- Skipping migration for schema changes
