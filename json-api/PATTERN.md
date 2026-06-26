# Pattern: JSON API (server encoders + UI decoders)

## When to use

Every API response and UI fetch. Server encodes in `json/api.gleam`; UI decodes in `http/api.gleam`. **Field names and optionality must match exactly.**

## Prerequisites

Domain type from database layer:

```gleam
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
```

API paths: `/api/workspaces/:slug/items`, `/api/workspaces/:slug/items/:id`

---

## Server: encoders

**File:** `server/src/json/api.gleam`

```gleam
import database.{type ItemRow}
import gleam/json
import gleam/list
import gleam/option.{type Option}

fn optional_string(value: Option(String)) -> json.Json {
  case value {
    option.Some(s) -> json.string(s)
    option.None -> json.null()
  }
}

pub fn item_json(item: ItemRow) -> json.Json {
  json.object([
    #("id", json.string(item.id)),
    #("title", json.string(item.title)),
    #("description", optional_string(item.description)),
    #("status", json.string(item.status)),
    #("created_at", json.string(item.created_at)),
    #("updated_at", json.string(item.updated_at)),
  ])
}

pub fn items_json(items: List(ItemRow)) -> json.Json {
  json.object([
    #("items", json.array(items, of: item_json)),
  ])
}
```

### Usage in route handler

```gleam
json.to_string(json_api.item_json(item))
|> wisp.json_response(200)
```

List responses wrap the array in a named key (`{"items": [...]}`), not a bare array.

---

## UI: types + decoders

**File:** `ui/src/http/api.gleam`

```gleam
import gleam/dynamic/decode
import gleam/int
import gleam/list
import gleam/option.{type Option}

pub type Item {
  Item(
    id: String,
    title: String,
    description: Option(String),
    status: String,
    created_at: String,
    updated_at: String,
  )
}

pub fn item_decoder() -> decode.Decoder(Item) {
  use id <- decode.field("id", decode.string)
  use title <- decode.field("title", decode.string)
  use description <- decode.field("description", decode.optional(decode.string))
  use status <- decode.field("status", decode.string)
  use created_at <- decode.field("created_at", decode.string)
  use updated_at <- decode.field("updated_at", decode.string)
  decode.success(Item(
    id:, title:, description:, status:, created_at:, updated_at:,
  ))
}

pub fn items_decoder() -> decode.Decoder(List(Item)) {
  use items <- decode.field("items", decode.list(item_decoder()))
  decode.success(items)
}
```

### URL helpers (alongside decoders)

```gleam
pub fn workspace_items_path(workspace_slug: String) -> String {
  "/api/workspaces/" <> workspace_slug <> "/items"
}

pub fn workspace_item_path(workspace_slug: String, item_id: String) -> String {
  workspace_items_path(workspace_slug) <> "/" <> item_id
}
```

---

## Error responses (server)

```gleam
json.object([#("error", json.string("Item not found"))])
|> json.to_string
|> wisp.json_response(404)
```

UI handles non-2xx in `lustre_http` expect handlers (see lustre-http pattern).

---

## Conventions

| Rule | Detail |
|------|--------|
| Field names | snake_case JSON keys |
| Optional fields | `json.null()` on server, `decode.optional` on UI |
| List wrappers | `{"items": [...]}` not bare arrays |
| UUIDs | strings in JSON |
| Timestamps | ISO strings (cast in SQL: `created_at::text`) |

---

## Checklist

- [ ] Encoder in `server/src/json/api.gleam`
- [ ] Type + decoder in `ui/src/http/api.gleam`
- [ ] Every field name and optionality matches
- [ ] URL helper for each endpoint the UI calls

## Anti-patterns

- Different JSON shapes on server vs UI
- Manual string parsing in UI instead of `gleam/dynamic/decode`
