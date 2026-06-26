# Pattern: Wisp Router Dispatch

## When to use

Wire new endpoints into the central request dispatcher. `router.gleam` matches paths and methods only — no business logic.

## File

`src/http/router.gleam` — matches `wisp.path_segments(req)`.

---

## Example: item routes

```gleam
import gleam/http
import http/item_routes
import wisp.{type Request, type Response}

pub fn handle_request(req: Request, ctx: Context) -> Response {
  case wisp.path_segments(req) {
    ["api", "workspaces", slug, "items"] -> {
      case req.method {
        http.Get -> item_routes.list_workspace_items(req, ctx, slug)
        http.Post -> item_routes.create_item(req, ctx, slug)
        _ -> wisp.method_not_allowed([http.Get, http.Post])
      }
    }
    ["api", "workspaces", slug, "items", item_id] ->
      item_routes.item_by_id(req, ctx, slug, item_id)
    _ -> wisp.not_found()
  }
}
```

`item_by_id` dispatches GET/PATCH/DELETE by method internally:

```gleam
pub fn item_by_id(req, ctx, workspace_slug, item_id) -> Response {
  case req.method {
    http.Get -> get_item(req, ctx, workspace_slug, item_id)
    http.Patch -> update_item(req, ctx, workspace_slug, item_id)
    http.Delete -> delete_item(req, ctx, workspace_slug, item_id)
    _ -> wisp.method_not_allowed([http.Get, http.Patch, http.Delete])
  }
}
```

---

## Router conventions

| Pattern | Example |
|---------|---------|
| Nested REST resources | `["api", "workspaces", slug, "items"]` |
| Action suffix | `["...", item_id, "archive"]` for non-CRUD actions |
| Method dispatch | `case req.method { http.Get -> ... }` |
| Internal routes | `["internal", ...]` wrapped with token auth |
| SPA fallback | non-API paths → serve static `index.html` |

---

## Route ordering

Place **more specific** paths before general ones:

```gleam
// ✅ correct order
["api", "workspaces", slug, "items", id, "archive"] -> ...
["api", "workspaces", slug, "items", id] -> ...

// ❌ wrong — archive arm never reached
["api", "workspaces", slug, "items", id] -> ...
["api", "workspaces", slug, "items", id, "archive"] -> ...
```

---

## Internal routes

Wrap service-to-service endpoints with shared-secret auth:

```gleam
["internal", "jobs", "next"] ->
  internal_auth.with_token(req, ctx, fn() {
    job_routes.claim_next(req, ctx)
  })
```

---

## Adding a new route

1. Implement handler(s) in `src/http/my_feature_routes.gleam`
2. Import module in `router.gleam`
3. Add match arm(s) in `handle_request`
4. Order specific paths before catch-all segments

---

## Checklist

- [ ] Router only dispatches — no database calls
- [ ] Method not allowed returns correct `Allow` semantics via Wisp helper
- [ ] Internal routes protected with token middleware

## Anti-patterns

- Business logic or SQL in `router.gleam`
- Duplicate path matching logic across modules
