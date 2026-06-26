# Pattern: Wisp Auth (JWT, internal token, scoped access)

## When to use

- User-facing `/api/*` → Bearer JWT
- Service-to-service `/internal/*` → shared secret header
- Tenant-scoped resources → membership / permission checks

Works with any JWT issuer (Auth0, Clerk, custom) — decode `sub` as your user ID.

---

## Context

**File:** `src/http/web.gleam`

```gleam
import gleam/option.{type Option}
import pog
import ywt/verify_key.{type VerifyKey}

pub type Context {
  Context(
    db: fn() -> pog.Connection,
    user_id: Option(String),
    jwt_keys: List(VerifyKey),
    internal_api_token: String,
  )
}
```

Call `ctx.db()` per request. Do not cache the connection in handlers.

Boot: load `jwt_keys` from your identity provider's JWKS or generate test keys in dev.

---

## JWT Bearer middleware

**File:** `src/http/auth.gleam`

```gleam
import gleam/dynamic/decode
import gleam/http/request
import gleam/list
import gleam/option
import gleam/time/duration
import http/web.{type Context}
import wisp.{type Request, type Response}
import ywt
import ywt/claim

fn user_id_decoder() {
  use id <- decode.field("sub", decode.string)
  decode.success(id)
}

fn auth_claims() -> List(claim.Claim) {
  [claim.expires_at(max_age: duration.hours(1), leeway: duration.minutes(5))]
}

fn bearer_token(req: Request) -> Option(String) {
  case request.get_header(req, "authorization") {
    Ok("Bearer " <> token) -> option.Some(token)
    _ -> option.None
  }
}

fn verify_token(token: String, ctx: Context) -> Result(Context, Response) {
  case ywt.decode(token, using: user_id_decoder(), claims: auth_claims(), keys: ctx.jwt_keys) {
    Ok(user_id) ->
      case database.upsert_user(ctx.db(), user_id) {
        Ok(_) -> Ok(Context(..ctx, user_id: option.Some(user_id)))
        Error(_) -> Error(wisp.internal_server_error())
      }
    Error(_) -> Error(wisp.response(401))
  }
}

pub fn middleware(
  req: Request,
  ctx: Context,
  handler: fn(Context) -> Response,
) -> Response {
  case bearer_token(req) {
    option.None -> wisp.response(401)
    option.Some(token) ->
      case verify_token(token, ctx) {
        Ok(authenticated) -> handler(authenticated)
        Error(r) -> r
      }
  }
}
```

Apply globally in middleware stack, or per-route:

```gleam
auth.middleware(req, ctx, fn(ctx) { my_handler(req, ctx) })
```

### Route-level guard (when middleware already set user_id)

```gleam
fn ensure_user(ctx: Context) -> Result(Nil, Response) {
  case ctx.user_id {
    option.Some(_) -> Ok(Nil)
    option.None -> Error(wisp.response(401))
  }
}
```

---

## Internal API token

**File:** `src/http/internal_auth.gleam`

For workers, webhooks, or other backend services — not browser clients.

```gleam
pub fn with_token(
  req: Request,
  ctx: Context,
  handler: fn() -> Response,
) -> Response {
  case request.get_header(req, "x-internal-token") {
    Ok(token) if token == ctx.internal_api_token -> handler()
    _ -> wisp.response(401)
  }
}
```

Load `internal_api_token` from env at boot; never hardcode in source.

---

## Scoped access checks

**File:** `src/http/access.gleam`

```gleam
pub fn require_workspace_member(
  ctx: Context,
  user_id: String,
  workspace_slug: String,
) -> Result(Nil, Nil) {
  case database.is_workspace_member(ctx.db(), user_id, workspace_slug) {
    True -> Ok(Nil)
    False -> Error(Nil)
  }
}

pub fn require_workspace_admin(
  ctx: Context,
  user_id: String,
  workspace_slug: String,
) -> Result(Nil, Nil) {
  case database.is_workspace_admin(ctx.db(), user_id, workspace_slug) {
    True -> Ok(Nil)
    False -> Error(Nil)
  }
}
```

In route handlers:

```gleam
case access.require_workspace_member(ctx, user_id(ctx), workspace_slug) {
  Error(_) -> wisp.response(403)
  Ok(_) -> // proceed
}
```

Map auth failures to **401**, permission failures to **403**.

---

## Usage summary

| Route type | Pattern |
|------------|---------|
| Public read | No auth or optional auth |
| User API | JWT middleware → `ensure_user` |
| Tenant-scoped | + `require_workspace_member` / role check |
| Internal | `internal_auth.with_token` |
| Query-string token (downloads) | Parse token from query param, same verify logic |

---

## Checklist

- [ ] JWT keys loaded at boot into `Context`
- [ ] Upsert user on first JWT verify (for FK references)
- [ ] Env-based secrets, not hardcoded tokens
- [ ] 401 vs 403 used consistently

## Anti-patterns

- Reading env vars inside individual handlers
- Storing auth state in module-level mutable variables
