# Gleam AI Examples

Self-contained Gleam patterns for building a Wisp + Lustre + Postgres app. Each directory has one `PATTERN.md` you can paste into an AI session when implementing a feature.

## How to use with AI

1. Pick the pattern(s) for the work you are doing.
2. Paste the relevant `PATTERN.md` into context (or add as a Cursor rule).
3. Tell the agent your entity names (e.g. swap `items` for `notifications`).
4. Every doc includes its own schema, SQL, Gleam, and usage — no external repo required.

## Canonical example domain

Most docs use the same minimal model so you can follow one vertical slice:

```
workspaces (slug, name)
  └── items (title, description, status, timestamps)
```

API shape: `/api/workspaces/:slug/items`

Swap `workspace` / `item` for your domain (`team` / `task`, `project` / `issue`, etc.).

## Patterns

| Directory | When to use |
|-----------|-------------|
| [db-migrations](db-migrations/PATTERN.md) | New tables or schema changes (dbmate) |
| [db-functions](db-functions/PATTERN.md) | Squirrel SQL → pog → `database.gleam` data layer |
| [db-list-filtering](db-list-filtering/PATTERN.md) | Sorted/filtered list endpoints with query params |
| [wisp-routes](wisp-routes/PATTERN.md) | HTTP handlers (auth, parse, status codes) |
| [wisp-router](wisp-router/PATTERN.md) | Path dispatch in `router.gleam` |
| [wisp-auth](wisp-auth/PATTERN.md) | JWT Bearer auth, internal token, scoped access |
| [json-api](json-api/PATTERN.md) | Server JSON encoders + UI decoders |
| [integration-tests](integration-tests/PATTERN.md) | Postgres + HTTP integration tests |
| [lustre-pages](lustre-pages/PATTERN.md) | Lustre page modules (Model/Msg/on_load/update/view) |
| [lustre-http](lustre-http/PATTERN.md) | Frontend HTTP client via `Effect` |
| [beam-actors](beam-actors/PATTERN.md) | `gleam_otp` actors for pub/sub and background work |

## Typical feature order

```
db-migrations → add src/sql/*.sql → gleam run -m squirrel → database.gleam
                                              ↓
                         json-api → wisp-routes → wisp-router
                                              ↓
                                    integration-tests
                                              ↓
                         lustre-http → lustre-pages (wire into app shell)
```

### Squirrel rule

**Write `.sql` files only. Never create `src/sql.gleam` or `sql.*` functions by hand.**

After every new or edited file in `src/sql/`:

```bash
gleam run -m squirrel
```

Squirrel generates `src/sql.gleam` (query functions + row types). Your code goes in `database.gleam`, which wraps the generated `sql.*` calls.

## Suggested project layout

```
server/
  db/migrations/
  src/sql/*.sql
  src/sql.gleam              # Squirrel-generated — run `gleam run -m squirrel`, never edit
  src/database.gleam
  src/database/list_filter.gleam
  src/http/*_routes.gleam
  src/http/router.gleam
  src/json/api.gleam
  test/db_test_support.gleam
  test/route_test_support.gleam
ui/
  src/http/api.gleam
  src/http/lustre_http.gleam
  src/pages/*.gleam
  src/routes.gleam
  src/ui.gleam               # app shell dispatch
```

## Stack

| Layer | Packages |
|-------|----------|
| HTTP server | `wisp`, `mist`, `gleam_http` |
| Database | `pog`, `squirrel` (dev), dbmate |
| Auth | `ywt`, `ywt_erlang` (or your JWT library) |
| UI | `lustre`, `modem`, JavaScript target |
| Tests | `gleeunit`, `wisp/simulate`, Docker Postgres |
