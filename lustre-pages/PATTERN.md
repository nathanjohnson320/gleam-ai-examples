# Pattern: Lustre Page Modules

## When to use

Every UI screen. One module per feature in `src/pages/`. A single app shell in `ui.gleam` dispatches to pages.

## Stack

- **Lustre** — Model / Msg / update / view / Effect
- **Modem** — client-side routing
- **Config** — API base URL + optional JWT token

## Prerequisites

- API decoders in `http/api.gleam` (json-api pattern)
- HTTP client in `http/lustre_http.gleam` (lustre-http pattern)
- Route ADT in `routes.gleam`

---

## Page module contract

Each page **must** export:

| Export | Signature | Purpose |
|--------|-----------|---------|
| `Model` | type | Page state |
| `Msg` | type | Page messages |
| `init(...)` | `-> Model` | Initial model (no effects) |
| `on_load(config, model)` | `-> Effect(Msg)` | Fetch when route becomes active |
| `update(msg, model, config)` | `#(Model, Effect(Msg))` | State transitions |
| `view(model, config)` | `Element(Msg)` | Pure render |

The app shell wraps page messages: `ItemsMsg(items.Msg)`, etc.

---

## Example: items page

**File:** `src/pages/items.gleam`

### Model and Msg

```gleam
import config.{type Config}
import gleam/option.{type Option}
import http/api.{type Item}
import http/lustre_http
import lustre/effect.{type Effect}

pub type Mode {
  List
  New
  Detail(String)
}

pub type Model {
  Model(
    workspace_slug: String,
    mode: Mode,
    items: List(Item),
    detail: Option(Item),
    title: String,
    description: String,
    loading: Bool,
    saving: Bool,
    error: Option(String),
  )
}

pub type Msg {
  ItemsLoaded(Result(List(Item), lustre_http.HttpError))
  DetailLoaded(Result(Item, lustre_http.HttpError))
  TitleChanged(String)
  DescriptionChanged(String)
  Create
  Created(Result(Item, lustre_http.HttpError))
}
```

### init

```gleam
pub fn init(workspace_slug: String, mode: Mode) -> Model {
  Model(
    workspace_slug:,
    mode:,
    items: [],
    detail: option.None,
    title: "",
    description: "",
    loading: False,
    saving: False,
    error: option.None,
  )
}
```

### on_load

```gleam
import http/api
import lustre/effect.{batch, none}

pub fn on_load(config: Config, model: Model) -> Effect(Msg) {
  case model.mode {
    List | New -> load_items(config, model)
    Detail(item_id) -> load_detail(config, model, item_id)
  }
}

fn load_items(config: Config, model: Model) -> Effect(Msg) {
  lustre_http.get(
    config,
    config.api_url <> api.workspace_items_path(model.workspace_slug),
    lustre_http.expect_json(api.items_decoder(), ItemsLoaded),
  )
}

fn load_detail(config: Config, model: Model, item_id: String) -> Effect(Msg) {
  lustre_http.get(
    config,
    config.api_url <> api.workspace_item_path(model.workspace_slug, item_id),
    lustre_http.expect_json(api.item_decoder(), DetailLoaded),
  )
}
```

### update

```gleam
import gleam/json
import lustre/effect.{type Effect, none}

pub fn update(msg: Msg, model: Model, config: Config) -> #(Model, Effect(Msg)) {
  case msg {
    ItemsLoaded(Ok(items)) ->
      #(Model(..model, items:, loading: False, error: option.None), none())
    ItemsLoaded(Error(err)) ->
      #(Model(..model, loading: False, error: option.Some(format_error(err))), none())
    TitleChanged(title) ->
      #(Model(..model, title:), none())
    DescriptionChanged(description) ->
      #(Model(..model, description:), none())
    Create ->
      #(
        Model(..model, saving: True),
        lustre_http.post_json(
          config,
          config.api_url <> api.workspace_items_path(model.workspace_slug),
          json.object([
            #("title", json.string(model.title)),
            #("description", json.string(model.description)),
          ]),
          lustre_http.expect_json(api.item_decoder(), Created),
        ),
      )
    Created(Ok(item)) ->
      #(
        Model(..model, saving: False, items: [item, ..model.items], title: "", description: ""),
        none(),
      )
    Created(Error(err)) ->
      #(Model(..model, saving: False, error: option.Some(format_error(err))), none())
    DetailLoaded(Ok(item)) ->
      #(Model(..model, detail: option.Some(item), loading: False), none())
    DetailLoaded(Error(err)) ->
      #(Model(..model, loading: False, error: option.Some(format_error(err))), none())
  }
}
```

### view (sketch)

```gleam
import lustre/element.{type Element, text}
import lustre/element/html.{div, h2, button, input}

pub fn view(model: Model, _config: Config) -> Element(Msg) {
  div([], [
    h2([], [text("Items")]),
    case model.error {
      option.Some(msg) -> div([], [text(msg)])
      option.None -> div([], [])
    },
    // list items, forms, etc.
  ])
}
```

---

## Wiring into app shell (`ui.gleam`)

For every new page:

1. Add `Route` variant in `routes.gleam` + `from_uri` parser + path helper
2. Add `option.Option(pages.items.Model)` slot in shell `Model`
3. Add `ItemsMsg(pages.items.Msg)` to shell `Msg`
4. In `route_effect`: call `items.on_load` when route matches
5. In `update`: delegate `ItemsMsg` to `items.update`
6. In `view`: render `items.view` when route is active

```gleam
// routes.gleam
pub type Route {
  Home
  Items(workspace_slug: String, mode: items.Mode)
}

// ui.gleam (sketch)
pub type Model {
  Model(route: Route, items: option.Option(items.Model), ...)
}

pub type Msg {
  ItemsMsg(items.Msg)
  RouteChanged(Route)
}

fn route_effect(config, route, model) {
  case route {
    Route.Items(slug, mode) ->
      lustre/effect.map(items.on_load(config, items.init(slug, mode)), ItemsMsg)
    _ -> lustre/effect.none()
  }
}
```

---

## Conventions

- JWT lives in `config.token` — never store in page Model
- All async IO returns `Effect(Msg)` from `update` or `on_load`
- `view` is pure — no fetch, no side effects
- Handle `Unauthorized` from `lustre_http` explicitly
- Reuse shared layout/button components

---

## Checklist

- [ ] Page exports full contract (Model, Msg, init, on_load, update, view)
- [ ] Decoders + URL helpers in `http/api.gleam`
- [ ] Route variant + parser in `routes.gleam`
- [ ] Shell wiring in `ui.gleam`
- [ ] Tests for route parsing and decoders in `test/`

## Anti-patterns

- Second Lustre application root
- Direct `fetch` from pages
- Duplicating server authorization rules in UI
