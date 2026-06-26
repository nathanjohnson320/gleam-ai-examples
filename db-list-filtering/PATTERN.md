# Pattern: Dynamic List Filtering (list_query + list_filter)

## When to use

List endpoints with query params: status filter, search text, sort, order. Use when WHERE/ORDER BY is too dynamic for a single Squirrel file.

Static lists (no filters) → Squirrel file (`item_list.sql`) instead.

## Prerequisites

Schema from db-migrations pattern:

```sql
-- items: id, workspace_id, title, description, status, created_at, updated_at
-- workspaces: id, slug
```

## Files

| File | Role |
|------|------|
| `src/http/list_query.gleam` | Parse request query params → typed ADT |
| `src/database/list_filter.gleam` | Build dynamic SQL + execute with pog |
| `src/database.gleam` | Wrap list_filter, map rows to domain types |

---

## Query type + parser

**File:** `src/http/list_query.gleam`

```gleam
import gleam/http/request
import gleam/list
import gleam/option.{type Option}
import gleam/result
import gleam/string
import wisp.{type Request}

pub type ItemListQuery {
  ItemListQuery(
    status: String,
    q: Option(String),
    sort: String,
    order: String,
  )
}

pub type ParseError {
  InvalidStatus
  InvalidSort
  InvalidOrder
}

fn query_param(req: Request, name: String) -> Option(String) {
  case request.get_query(req) {
    Ok(params) ->
      list.find_map(params, fn(pair) {
        let #(key, value) = pair
        case key == name {
          True -> option.Some(value)
          False -> option.None
        }
      })
    Error(_) -> option.None
  }
}

fn parse_allowed(value: Option(String), allowed: List(String), default: String) -> Result(String, ParseError) {
  case value {
    option.None -> Ok(default)
    option.Some(v) ->
      case list.contains(allowed, v) {
        True -> Ok(v)
        False -> Error(InvalidStatus)
      }
  }
}

pub fn parse_item_list_query(req: Request) -> Result(ItemListQuery, ParseError) {
  use status <- result.try(parse_allowed(
    query_param(req, "status"),
    ["active", "archived", "all"],
    "active",
  ))
  use sort <- result.try(parse_allowed(
    query_param(req, "sort"),
    ["created", "updated", "title"],
    "created",
  ))
  use order <- result.try(parse_allowed(
    query_param(req, "order"),
    ["asc", "desc"],
    "desc",
  ))
  let q = case query_param(req, "q") {
    option.None -> option.None
    option.Some(text) ->
      case string.trim(text) {
        "" -> option.None
        trimmed -> option.Some(trimmed)
      }
  }
  Ok(ItemListQuery(status:, q:, sort:, order:))
}
```

---

## Dynamic SQL builder

**File:** `src/database/list_filter.gleam`

```gleam
import gleam/list
import gleam/string
import http/list_query.{type ItemListQuery}
import pog

const item_select = "
SELECT
  i.id::text,
  i.title,
  i.description,
  i.status,
  i.created_at::text,
  i.updated_at::text
"

const item_from = "
FROM items i
INNER JOIN workspaces w ON w.id = i.workspace_id
"

pub fn list_items_filtered(
  db: pog.Connection,
  workspace_slug: String,
  query: ItemListQuery,
) -> Result(pog.Returned(ItemListRow), pog.QueryError) {
  let #(where_sql, params) = build_where(query)
  let order_sql = order_clause(query.sort, query.order)
  let sql_text = item_select <> item_from <> where_sql <> order_sql <> ";"
  pog.query(sql_text)
  |> pog.parameter(pog.text(workspace_slug))
  |> list.fold(params, _, pog.parameter)
  |> pog.execute(db)
}

type ItemListRow {
  ItemListRow(
    id: String,
    title: String,
    description: String,
    status: String,
    created_at: String,
    updated_at: String,
  )
}

fn build_where(
  query: ItemListQuery,
) -> #(String, List(pog.Value)) {
  let #(status_clause, status_params) = case query.status {
    "all" -> #("", [])
    status -> #(" AND i.status = $2", [pog.text(status)])
  }
  let param_index = 2 + list.length(status_params)
  let #(search_clause, search_params) = case query.q {
    option.None -> #("", [])
    option.Some(text) -> #(
      " AND i.title ILIKE $" <> int.to_string(param_index),
      [pog.text(like_pattern(text))],
    )
  }
  #(
    "WHERE w.slug = $1" <> status_clause <> search_clause,
    list.append(status_params, search_params),
  )
}

fn order_clause(sort: String, order: String) -> String {
  let column = case sort {
    "title" -> "i.title"
    "updated" -> "i.updated_at"
    _ -> "i.created_at"
  }
  let direction = case order {
    "asc" -> "ASC"
    _ -> "DESC"
  }
  " ORDER BY " <> column <> " " <> direction
}

fn like_pattern(query: String) -> String {
  "%" <> escape_like(query) <> "%"
}

fn escape_like(query: String) -> String {
  query
  |> string.replace(each: "\\", with: "\\\\")
  |> string.replace(each: "%", with: "\\%")
  |> string.replace(each: "_", with: "\\_")
}
```

> **Important:** Whitelist `sort`, `order`, and `status` values. Never interpolate raw user strings into `ORDER BY`.

---

## Usage in route handler

```gleam
case list_query.parse_item_list_query(req) {
  Error(_) -> wisp.bad_request("Invalid query parameters")
  Ok(parsed) ->
    case database.list_items_filtered(ctx.db(), workspace_slug, parsed) {
      Ok(items) -> json_ok(json_api.items_json(items), 200)
      Error(_) -> wisp.internal_server_error()
    }
}
```

---

## When NOT to use

- Fixed query with no filters → Squirrel `item_list.sql`
- Single-row get/insert/update → Squirrel + `database.gleam`

---

## Checklist

- [ ] Query ADT + parser with whitelisted enum values
- [ ] Parameterized filters via `pog.text`, `pog.int`, etc.
- [ ] Escape LIKE patterns
- [ ] Wrap in `database.gleam` for row mapping to domain types

## Anti-patterns

- Interpolating user input into column names or sort direction
- Building SQL in route handlers instead of `list_filter.gleam`
