# Pattern: Lustre HTTP Client

## When to use

All frontend API calls. Wraps `fetch` as Lustre `Effect(Msg)` with typed response handling.

## File

`src/http/lustre_http.gleam` (JavaScript target)

Based on the [lustre_http](https://github.com/lustre-labs/lustre_http) pattern: async IO returns effects, not promises in your update loop.

---

## Core API

```gleam
pub fn get(config, url, expect) -> Effect(msg)
pub fn post_json(config, url, body, expect) -> Effect(msg)
pub fn patch_json(config, url, body, expect) -> Effect(msg)
pub fn delete(config, url, expect) -> Effect(msg)
```

### Expect handlers

```gleam
lustre_http.expect_json(decoder, MyMsgConstructor)
lustre_http.expect_text(MyMsgConstructor)
lustre_http.expect_empty(MyMsgConstructor)
```

Each wraps the result as `Result(T, HttpError)` in your Msg:

```gleam
pub type HttpError {
  BadUrl(String)
  NetworkError(String)
  BadStatus(Int)
  BadBody(String)
  Unauthorized
}
```

---

## Config

**File:** `src/config.gleam`

```gleam
import gleam/option.{type Option}

pub type Config {
  Config(api_url: String, token: Option(String))
}
```

- **Dev:** `api_url = ""` — same-origin requests via Vite proxy to backend
- **Prod:** set full API origin (e.g. `"https://api.example.com"`)

The app shell sets `token` from your auth provider session. Pages read it from `config`, never store JWT in page Model.

---

## Auth header injection

```gleam
import gleam/http/request.{type Request}
import gleam/option

fn with_token(req: Request(String), config: Config) -> Request(String) {
  case config.token {
    option.Some(token) ->
      request.set_header(req, "authorization", "Bearer " <> token)
    option.None -> req
  }
}
```

Every `get`/`post_json`/etc. applies `with_token` before sending.

---

## Minimal implementation sketch

```gleam
import config.{type Config}
import gleam/dynamic/decode.{type Decoder}
import gleam/fetch
import gleam/http/request
import gleam/http/response
import gleam/javascript/promise
import gleam/json
import gleam/option
import gleam/result
import lustre/effect.{type Effect}

pub type Expect(msg) {
  Expect(run: fn(Result(String, HttpError)) -> msg)
}

pub fn expect_json(decoder: Decoder(a), tag: fn(Result(a, HttpError)) -> msg) -> Expect(msg) {
  Expect(fn(raw) {
    case raw {
      Ok(body) ->
        case json.parse(body, decoder) {
          Ok(value) -> tag(Ok(value))
          Error(_) -> tag(Error(BadBody(body)))
        }
      Error(e) -> tag(Error(e))
    }
  })
}

pub fn get(config: Config, url: String, expect: Expect(msg)) -> Effect(msg) {
  effect.from(fn(dispatch) {
    case request.to(url) {
      Ok(req) -> do_send(with_token(req, config), expect, dispatch)
      Error(_) -> dispatch(expect.run(Error(BadUrl(url))))
    }
  })
}

fn do_send(req, expect, dispatch) {
  fetch.send(req)
  |> promise.map(response.body_string)
  |> promise.map(fn(body_result) {
    // map status codes, network errors → HttpError
    expect.run(body_result)
  })
  |> promise.then(fn(msg) { promise.resolve(dispatch(msg)) })
}
```

Use the published `lustre_http` package or copy/adapt this wrapper into your project.

---

## Usage in page on_load / update

```gleam
import http/api
import http/lustre_http
import lustre/effect.{type Effect, none}

type Msg {
  ItemsLoaded(Result(List(api.Item), lustre_http.HttpError))
}

fn load_items(config: Config, workspace_slug: String) -> Effect(Msg) {
  lustre_http.get(
    config,
    config.api_url <> api.workspace_items_path(workspace_slug),
    lustre_http.expect_json(api.items_decoder(), ItemsLoaded),
  )
}

fn update(msg, model, config) {
  case msg {
    ItemsLoaded(Ok(items)) -> #(Model(..model, items:), none())
    ItemsLoaded(Error(lustre_http.Unauthorized)) ->
      #(Model(..model, error: option.Some("Please sign in")), none())
    ItemsLoaded(Error(err)) ->
      #(Model(..model, error: option.Some(format_http_error(err))), none())
  }
}
```

### POST with JSON body

```gleam
lustre_http.post_json(
  config,
  config.api_url <> api.workspace_items_path(workspace_slug),
  json.object([#("title", json.string(title))]),
  lustre_http.expect_json(api.item_decoder(), ItemCreated),
)
```

---

## Batch effects

```gleam
import lustre/effect.{batch, none}

effect.batch([
  load_items(config, slug),
  load_workspace(config, slug),
])
```

---

## Checklist

- [ ] Pages never call `fetch` directly
- [ ] Decoders live in `http/api.gleam`
- [ ] Handle `Unauthorized` explicitly
- [ ] Prefix paths with `config.api_url`

## Anti-patterns

- Storing JWT in page Model
- Parsing JSON manually in pages instead of shared decoders
