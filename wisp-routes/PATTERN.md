# Pattern: Wisp Route Handlers

## When to use

Every HTTP API endpoint. Handlers live in `src/http/*_routes.gleam` — not in `router.gleam`.

## Layering

```
router.gleam       → dispatch only (path + method)
*_routes.gleam     → HTTP: method guard, auth, parse body/query, status codes
database.gleam     → Postgres access
json/api.gleam     → response encoders
```

Route handlers parse requests and call `database.*`. They do not contain SQL or core business rules.

## Prerequisites

Assumes:
- `database.get_item`, `database.list_items`, `database.insert_item` exist (db-functions pattern)
- `json_api.item_json`, `json_api.items_json` exist (json-api pattern)
- Request `Context` has `db: fn() -> pog.Connection` and `user_id: Option(String)` (wisp-auth pattern)

---

## Example module: item_routes.gleam

### Helpers

```gleam
import database.{type ItemError}
import gleam/dynamic/decode
import gleam/http
import gleam/json
import gleam/option
import http/web.{type Context}
import json/api as json_api
import wisp.{type Request, type Response}

fn ensure_user(ctx: Context) -> Result(Nil, Response) {
  case ctx.user_id {
    option.Some(_) -> Ok(Nil)
    option.None -> Error(wisp.response(401))
  }
}

fn json_ok(body: json.Json, status: Int) -> Response {
  json.to_string(body) |> wisp.json_response(status)
}

fn item_error_response(error: ItemError) -> Response {
  let message = case error {
    database.InvalidTitle -> "Invalid title"
    database.ItemNotFound -> "Item not found"
    database.WorkspaceNotFound -> "Workspace not found"
  }
  let status = case error {
    database.ItemNotFound -> 404
    database.WorkspaceNotFound -> 404
    _ -> 400
  }
  json.object([#("error", json.string(message))])
  |> json.to_string
  |> wisp.json_response(status)
}

fn with_workspace(
  ctx: Context,
  workspace_slug: String,
  run: fn() -> Response,
) -> Response {
  case database.workspace_exists(ctx.db(), workspace_slug) {
    True -> run()
    False -> wisp.not_found()
  }
}
```

### GET list

```gleam
pub fn list_workspace_items(
  req: Request,
  ctx: Context,
  workspace_slug: String,
) -> Response {
  use <- wisp.require_method(req, http.Get)
  case ensure_user(ctx) {
    Error(r) -> r
    Ok(_) ->
      with_workspace(ctx, workspace_slug, fn() {
        case database.list_items(ctx.db(), workspace_slug) {
          Ok(items) -> json_ok(json_api.items_json(items), 200)
          Error(_) -> wisp.internal_server_error()
        }
      })
  }
}
```

### GET one

```gleam
pub fn get_item(
  req: Request,
  ctx: Context,
  workspace_slug: String,
  item_id: String,
) -> Response {
  use <- wisp.require_method(req, http.Get)
  case ensure_user(ctx) {
    Error(r) -> r
    Ok(_) ->
      with_workspace(ctx, workspace_slug, fn() {
        case database.get_item(ctx.db(), workspace_slug, item_id) {
          Ok(option.None) -> wisp.not_found()
          Ok(option.Some(item)) -> json_ok(json_api.item_json(item), 200)
          Error(_) -> wisp.internal_server_error()
        }
      })
  }
}
```

### POST create

```gleam
pub fn create_item(
  req: Request,
  ctx: Context,
  workspace_slug: String,
) -> Response {
  use <- wisp.require_method(req, http.Post)
  use json_body <- wisp.require_json(req)
  case ensure_user(ctx) {
    Error(r) -> r
    Ok(_) ->
      let decoder = {
        use title <- decode.field("title", decode.string)
        use description <- decode.optional_field(
          "description",
          option.None,
          decode.optional(decode.string),
        )
        decode.success(#(title, description))
      }
      case decode.run(json_body, decoder) {
        Error(_) -> wisp.bad_request("Invalid JSON body")
        Ok(#(title, description)) ->
          with_workspace(ctx, workspace_slug, fn() {
            case database.insert_item(ctx.db(), workspace_slug, title, description) {
              Ok(item) -> json_ok(json_api.item_json(item), 201)
              Error(e) -> item_error_response(e)
            }
          })
      }
  }
}
```

---

## Handler template

```gleam
pub fn my_action(req: Request, ctx: Context, ...path_args) -> Response {
  use <- wisp.require_method(req, http.Post)
  use json_body <- wisp.require_json(req)   // if body expected

  case ensure_user(ctx) {
    Error(r) -> r
    Ok(_) ->
      // parse path params, decode body, check access
      case database.my_function(ctx.db(), ...) {
        Ok(value) -> json_ok(json_api.my_json(value), 200)
        Error(err) -> my_error_response(err)
      }
  }
}
```

---

## Common Wisp responses

| Situation | Helper |
|-----------|--------|
| Wrong method | `wisp.method_not_allowed([http.Get, http.Post])` |
| Not found | `wisp.not_found()` |
| Bad input | `wisp.bad_request("message")` |
| Unauthorized | `wisp.response(401)` |
| Forbidden | `wisp.response(403)` |
| Server error | `wisp.internal_server_error()` |
| JSON success | `json.to_string(body) \|> wisp.json_response(status)` |

---

## Checklist

- [ ] Handler in dedicated `*_routes.gleam`
- [ ] `use <- wisp.require_method` first
- [ ] Auth via `ensure_user` (+ scoped access checks if needed)
- [ ] Call `database.*`, not `sql.*`
- [ ] Encode with `json/api.gleam`
- [ ] Route wired in `router.gleam`

## Anti-patterns

- SQL or business logic in route handlers
- Calling generated `sql.*` directly from handlers
