# Pattern: Integration Tests (Postgres + HTTP)

## When to use

Test database functions and full HTTP request/response cycles against real Postgres — not mocks.

## Requirements

- Docker running Postgres for tests
- dbmate migrations applied to test database
- `gleeunit` test runner

Test database URL (separate from dev):

```
DATABASE_URL=postgres://postgres:postgres@127.0.0.1:5433/myapp_test?sslmode=disable
```

---

## Database test harness

**File:** `test/db_test_support.gleam`

Responsibilities:
1. Start test Postgres (Docker) once before all tests
2. Run migrations
3. Reset schema/data between tests
4. Provide a `pog.Connection`

```gleam
import pog

pub fn require_db() -> Nil {
  // Start Docker Postgres + pog pool — call from gleeunit main
  Nil
}

pub fn with_db(run: fn(pog.Connection) -> Nil) -> Nil {
  reset_test_database()
  run(pog.named_connection(test_pool_name()))
}
```

Implementation typically uses a small Erlang FFI module to shell out to Docker and dbmate. The exact FFI is project-specific; the **contract** is `require_db()` + `with_db(fn(db) { ... })`.

---

## Fixtures

**File:** `test/fixtures.gleam`

Seed through `database.*` — not raw SQL in tests.

```gleam
import database
import pog

pub fn seed_workspace(db: pog.Connection, slug: String) -> database.WorkspaceRow {
  let assert Ok(workspace) = database.create_workspace(db, slug, "Workspace " <> slug)
  workspace
}

pub fn seed_item(
  db: pog.Connection,
  workspace_slug: String,
  title: String,
) -> database.ItemRow {
  let assert Ok(item) = database.insert_item(db, workspace_slug, title, option.None)
  item
}
```

---

## Route test support

**File:** `test/route_test_support.gleam`

Builds `Context`, simulates HTTP requests, dispatches through router.

```gleam
import gleam/http
import gleam/json
import gleam/option
import gleam/string
import gleam/time/duration
import http/router
import http/web
import pog
import wisp
import wisp/simulate
import ywt
import ywt/algorithm
import ywt/claim
import ywt/sign_key.{type SignKey}
import ywt/verify_key

const internal_api_token = "test-internal-token"

fn context(db: pog.Connection, verify: VerifyKey) -> web.Context {
  web.Context(
    db: fn() { db },
    user_id: option.None,
    jwt_keys: [verify],
    internal_api_token:,
  )
}

pub fn authenticated(db: pog.Connection) -> #(web.Context, SignKey) {
  let sign = ywt.generate_key(algorithm.rs256)
  let verify = verify_key.derived(sign)
  #(context(db, verify), sign)
}

pub fn bearer_token(sign: SignKey, user_id: String) -> String {
  ywt.encode(
    payload: [#("sub", json.string(user_id))],
    claims: [claim.expires_at(max_age: duration.hours(1), leeway: duration.minutes(5))],
    key: sign,
  )
}

pub fn get(path: String, token: option.Option(String)) -> wisp.Request {
  let req = simulate.request(http.Get, path)
  case token {
    option.Some(t) -> simulate.header(req, "authorization", "Bearer " <> t)
    option.None -> req
  }
}

pub fn post_json(path: String, token: String, body: json.Json) -> wisp.Request {
  simulate.request(http.Post, path)
  |> simulate.header("authorization", "Bearer " <> token)
  |> simulate.json_body(body)
}

pub fn internal_get(path: String) -> wisp.Request {
  simulate.request(http.Get, path)
  |> simulate.header("x-internal-token", internal_api_token)
}

pub fn dispatch(req: wisp.Request, ctx: web.Context) -> wisp.Response {
  router.handle_request(req, ctx)
}

pub fn status(response: wisp.Response) -> Int {
  response.status
}

pub fn body(response: wisp.Response) -> String {
  simulate.read_body(response)
}

pub fn contains(response: wisp.Response, text: String) -> Bool {
  string.contains(body(response), text)
}
```

---

## Example: database integration test

```gleam
import database
import db_test_support
import fixtures
import gleam/option

pub fn insert_item_test() {
  db_test_support.with_db(fn(db) {
    let _ = fixtures.seed_workspace(db, "acme")
    let assert Ok(item) = database.insert_item(db, "acme", "First item", option.None)
    let assert "First item" = item.title
    Nil
  })
}
```

---

## Example: full HTTP lifecycle test

```gleam
import database
import db_test_support
import fixtures
import gleam/json
import gleam/option
import route_test_support

pub fn item_routes_lifecycle_test() {
  db_test_support.with_db(fn(db) {
    let #(ctx, sign) = route_test_support.authenticated(db)
    let token = route_test_support.bearer_token(sign, "user-1")
    let _ = fixtures.seed_workspace(db, "acme")

    // List (empty)
    let empty = route_test_support.dispatch(
      route_test_support.get("/api/workspaces/acme/items", option.Some(token)),
      ctx,
    )
    let assert 200 = route_test_support.status(empty)
    let assert True = route_test_support.contains(empty, "\"items\":[]")

    // Create
    let created = route_test_support.dispatch(
      route_test_support.post_json(
        "/api/workspaces/acme/items",
        token,
        json.object([
          #("title", json.string("Hello")),
          #("description", json.string("World")),
        ]),
      ),
      ctx,
    )
    let assert 201 = route_test_support.status(created)
    let assert True = route_test_support.contains(created, "\"title\":\"Hello\"")

    // Get detail (parse id from create response or query list)
    Nil
  })
}
```

---

## Internal route tests

```gleam
route_test_support.dispatch(
  route_test_support.internal_get("/internal/jobs/next"),
  ctx,
)
```

Uses `x-internal-token` header matching `Context.internal_api_token`.

---

## gleeunit entry point

```gleam
import db_test_support
import gleeunit

pub fn main() {
  db_test_support.require_db()
  gleeunit.main()
}
```

Call `db_test_support.stop()` in a teardown hook if your harness supports it.

---

## Checklist

- [ ] Every integration test wrapped in `with_db`
- [ ] Fixtures seed via `database.*`
- [ ] Assert HTTP status + body substrings or parsed JSON
- [ ] Separate test database from dev
- [ ] HTTP integration tests live in server crate, not UI

## Anti-patterns

- Mocking Postgres when a real connection is available
- Raw SQL inserts in tests bypassing the data layer
- Integration-testing HTTP from the JavaScript UI target
