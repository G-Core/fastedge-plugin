<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-rust
      ref: v0.5.0
      commit: d591570df5ceaa1b36ec7305da16feeabdef8720
      updated: 2026-12-29
-->

---
type: example
app_type: cdn
languages: [rust]
capabilities: [auth, jwt, bearer-token, secrets]
---

# JWT Authentication — CDN App (Rust)

Validates a Bearer JWT on every incoming CDN request using the proxy-wasm filter model. Requests with missing, malformed, or expired tokens are rejected before reaching the origin.

---

## Dependencies

```toml
proxy-wasm = "0.2.6"
fastedge = { version = "0.5", features = ["proxywasm"] }
jsonwebtoken = { version = "10", features = ["rust_crypto"] }
serde = { version = "1", features = ["derive"] }
headers = "0.4"
```

Crate type must be `cdylib`. Edition `2024`. The `rust_crypto` feature is required for `jsonwebtoken` to compile in WASM targets.

---

## Crate-type Declaration

```toml
[lib]
crate-type = ["cdylib"]
```

---

## Entry Point

```rust
proxy_wasm::main! {{
    proxy_wasm::set_log_level(LogLevel::Trace);
    proxy_wasm::set_root_context(|_| -> Box<dyn RootContext> { Box::new(HttpHeadersRoot) });
}}
```

- `set_root_context` registers the root context factory.
- `set_log_level(LogLevel::Trace)` enables full trace logging.

---

## Context Hierarchy

| Type | Struct | Trait |
|---|---|---|
| Root context | `HttpHeadersRoot` | `RootContext` |
| Per-request context | `HttpHeaders` | `HttpContext` |

`HttpHeadersRoot::create_http_context` returns a new `HttpHeaders` instance for each request.

`HttpHeadersRoot` also implements `get_type`, returning `Some(ContextType::HttpContext)`.

Both `HttpHeadersRoot` and `HttpHeaders` implement `Context` (the base trait required by proxy-wasm).

---

## Claims Schema

```rust
#[derive(Debug, Deserialize, Default)]
struct Claims {
    exp: u64,  // Unix timestamp (seconds)
    #[serde(default)]
    #[allow(dead_code)]
    aud: Option<Audience>,
}

#[derive(Debug, Deserialize)]
#[serde(untagged)]
enum Audience {
    One(String),
    Many(Vec<String>),
}
```

- `exp` is extracted and validated (required claim).
- `aud` is declared to force deserialization failure on malformed `aud` values (e.g., `["other-service", 1]`). Without this field, `jsonwebtoken` skips its audience check for an `aud` it cannot parse, so such tokens would be accepted.
- `Audience` handles both RFC 7519 forms: a single string or an array of strings.

---

## Request Filter Logic

### Hook

```rust
fn on_http_request_headers(&mut self, _: usize, _: bool) -> Action
```

Called on every inbound CDN request. Returns `Action::Continue` on success or `Action::Pause` after sending an HTTP error response.

### Validation Steps (in order)

| Step | Failure condition | Response code | Body |
|---|---|---|---|
| 1. Fetch secret | `secret::get("secret")` returns `Err` or `None` | 500 | `App misconfigured` |
| 2. Get Authorization header | Header absent | 401 | `No Authorization header` |
| 3. Check header non-empty | Header value is empty string | 401 | `No Authorization header` |
| 4. Parse header as `HeaderValue` | Parse fails | 401 | `Invalid Authorization header` |
| 5. Decode Bearer scheme | `Bearer::decode` returns `None` | 403 | `Token not found` |
| 6. Decode JWT | `jsonwebtoken::decode` returns `Err` | 403 | `Invalid token` |
| 7. Check expiration | `now >= claims.exp` | 403 | `Token expired` |

All rejection branches call `self.send_http_response(...)` and return `Action::Pause`. Each rejection branch also calls `println!` with a diagnostic message (logged at trace level). On success, logs `"Token ok"` and returns `Action::Continue`.

**Security note**: JWT decode errors are logged internally (`println!`) but the token is never echoed back to the caller in the response body.

---

## Secret Management

```rust
use fastedge::proxywasm::secret;

let Ok(Some(secret)) = secret::get("secret") else { /* 500 */ };
```

- Secret name: `"secret"` — the HMAC signing key stored as a FastEdge secret.
- `secret::get` signature: `fn get(name: &str) -> Result<Option<Vec<u8>>, _>`.
- A missing or unset secret (`Ok(None)`) causes a 500 response; the app is considered misconfigured.
- An error result (`Err`) also causes a 500 response.
- Do NOT pass signing keys via environment variables for CDN apps — use the secrets API.

---

## Bearer Token Extraction

```rust
use headers::HeaderValue;
use headers::authorization::{Bearer, Credentials};

let Ok(header) = value.parse::<HeaderValue>() else { /* 401 */ };
let Some(bearer) = Bearer::decode(&header) else { /* 403 */ };
let token: &str = bearer.token();
```

Uses the `headers` crate (`0.4`) to parse and decode the `Authorization: Bearer <token>` header. `Bearer::decode` returns `Option<Bearer>`; `None` indicates the scheme is not `Bearer` or the header is malformed. `bearer.token()` returns a `&str` slice of the token portion.

---

## JWT Decoding and Validation

Validation configuration is extracted into a dedicated `validation()` function:

```rust
use std::env;

fn validation() -> Validation {
    let issuer = env::var("JWT_ISSUER").ok().filter(|v| !v.is_empty());
    let audience = env::var("JWT_AUDIENCE").ok().filter(|v| !v.is_empty());

    let mut validation = Validation::default();
    let mut required = vec!["exp"];
    validation.validate_exp = false; // checked separately, rejecting now == exp
    validation.validate_nbf = true;
    validation.leeway = 0;
    validation.validate_aud = true;
    if let Some(issuer) = &issuer {
        validation.set_issuer(&[issuer]);
        required.push("iss");
    }
    if let Some(audience) = &audience {
        validation.set_audience(&[audience]);
        required.push("aud");
    }
    validation.set_required_spec_claims(&required);
    validation
}
```

- `DecodingKey::from_secret(&[u8])` — HMAC shared-secret key derived from the fetched secret bytes.
- `Validation::default()` uses HS256 by default.
- `validate_nbf` is **enabled** (`true`).
- `validate_aud` is **enabled** (`true`). A token naming an audience is rejected unless that audience matches.
- `validate_exp` is disabled because expiration is checked manually using the system clock, with strict `>=` semantics.
- `leeway` is explicitly set to `0` — no clock skew tolerance.
- Required claims always include `"exp"`. If `JWT_ISSUER` is set, `"iss"` is added. If `JWT_AUDIENCE` is set, `"aud"` is added.
- `JWT_ISSUER` and `JWT_AUDIENCE` are read from environment variables. If either is set and non-empty, the corresponding claim is validated and required. Set both in production: without them, a token signed with the same key for another service is accepted.

```rust
let decoding_key = DecodingKey::from_secret(&secret);
let validation = validation();

let token_data = match decode::<Claims>(token, &decoding_key, &validation) {
    Ok(token_data) => token_data,
    Err(error) => {
        println!("Token is invalid: {}", error);
        self.send_http_response(FORBIDDEN, vec![], Some(b"Invalid token"));
        return Action::Pause;
    }
};
let claims = token_data.claims;
```

---

## Manual Expiration Check

```rust
use std::time::{SystemTime, UNIX_EPOCH};

let now = SystemTime::now()
    .duration_since(UNIX_EPOCH)
    .unwrap()
    .as_secs();

// RFC 7519: the token must not be accepted on or after its `exp`.
if now >= claims.exp {
    self.send_http_response(FORBIDDEN, vec![], Some(b"Token expired"));
    return Action::Pause;
}
```

- Clock source: `SystemTime::now()` — host-provided wall clock via WASM.
- Comparison is `>=` (strict RFC 7519 compliance); tokens expiring at exactly `now` are **rejected**.
- No clock skew tolerance (`leeway = 0`).

---

## HTTP Status Constants

```rust
const UNAUTHORIZED: u32 = 401;
const FORBIDDEN: u32 = 403;
const INTERNAL_SERVER_ERROR: u32 = 500;
```

Passed as the first argument to `self.send_http_response(code, headers, body)`.

`send_http_response` signature (proxy-wasm): `fn send_http_response(&self, status_code: u32, headers: Vec<(&str, &str)>, body: Option<&[u8]>)`.

---

## Gotchas

- **Algorithm constraints**: `Validation::default()` uses HS256. To support RS256 or ES256, construct `Validation::new(Algorithm::RS256)` explicitly — not all algorithm/key combos are available in every WASM runtime.
- **No algorithm pinning in source**: `Validation::default()` implicitly accepts the algorithm declared in the JWT header. Pin the algorithm explicitly in production to prevent algorithm-substitution attacks.
- **Audience / issuer validation disabled by default**: Without `JWT_AUDIENCE` and `JWT_ISSUER` env vars set, a token signed with the same key for another service is accepted. Always set both in production.
- **Malformed `aud` field**: The `Audience` enum and `aud: Option<Audience>` field in `Claims` force deserialization failure on non-string `aud` values (e.g., mixed arrays). Without this, `jsonwebtoken` may silently skip audience validation for unparseable `aud` values.
- **Clock skew**: `leeway` is explicitly `0`. Add a non-zero value if upstream clocks may drift.
- **Expiration boundary**: Tokens expiring exactly at `now` are rejected (`>=`), per RFC 7519.
- **Token size**: Large JWTs (many claims, RS256 public key metadata) may exceed proxy-wasm header buffer limits. Keep tokens small.
- **Secret rotation**: Rotating `"secret"` immediately invalidates all outstanding tokens signed with the previous key.
- **Empty header handling**: An empty `Authorization` header value is treated the same as a missing header (401), checked explicitly before parsing.
- **Token not echoed in errors**: JWT decode failures log the error internally but respond with the generic body `Invalid token`. Never echo token contents back to callers.

---

## See Also

- fastedge proxywasm secret API reference
- proxy-wasm HttpContext trait reference
- jsonwebtoken crate documentation
- FastEdge secrets management guide
- examples-auth-jwt-http-rust (HTTP variant of this pattern)
