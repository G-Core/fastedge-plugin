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
app_type: http
languages:
  - rust
capabilities:
  - cache
  - outbound-http
  - environment-variables
  - secrets
---

# Cache (WASI) — Rust HTTP Example

Cache-aside pattern with origin forwarding using `fastedge::cache`. Forwards incoming requests to an upstream origin, caches successful response bodies (status, headers, and body) keyed by path and query string, and serves cached responses directly on subsequent matching requests. Admin routes for cache management require a bearer token.

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `ORIGIN_HOST` | Yes | — | Base URL of the upstream origin (e.g. `https://api.example.com`). Handler errors immediately if unset. |
| `CACHE_TTL_MS` | No | `60000` | How long to cache responses in milliseconds. Falls back to `60000` (60 s) if absent or unparseable. |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `ADMIN_TOKEN` | No | Bearer token for admin routes (`/purge`, `/delete`). While unset, admin routes answer `403`. |

`CACHE_TTL_MS` can be overridden per-request via the `cache-ttl-ms` request header, but only for requests that carry a valid `ADMIN_TOKEN`; other callers always use the configured TTL.

## Request Routing

| Method | Path | Auth Required | Behavior |
|---|---|---|---|
| `GET` | `/purge` | Yes (Bearer) | Purge all cached keys; returns `204` with deleted count logged |
| `GET` | `/purge/<path_and_query>` | Yes (Bearer) | Purge keys whose cache key starts with `cache:v2:/<path_and_query>`; returns `204` |
| `GET` | `/delete/<path_and_query>` | Yes (Bearer) | Delete a single cache key `cache:v2:/<path_and_query>`; returns `204` |
| `GET` | `<any other path>` | No | Cache-aside lookup → origin forward → cache write on eligible 2xx |

Admin routes without a valid token respond `401` (token provided but wrong) or `403` (`ADMIN_TOKEN` secret not set).

## Cache Key Format

```
cache:v2:<path_and_query>
```

The `v2` prefix distinguishes entries in the current format (status + headers + body) from raw body bytes stored under `cache:` by older versions of this app, which could otherwise be misread as status and headers.

Example: request to `/data?id=1` uses key `cache:v2:/data?id=1`.

## Cache Entry Encoding

Each entry is stored as:

```
<status>\n<name>: <value>\n…\n\n<body>
```

An entry that does not decode (e.g. written by an older version of this app) is treated as a cache miss. The following headers are **not** stored with the cached entry:

- `Set-Cookie` — belongs to the caller who caused the miss
- Hop-by-hop headers: `Connection`, `Keep-Alive`, `Proxy-Authenticate`, `Proxy-Authorization`, `Proxy-Connection`, `TE`, `Trailer`, `Transfer-Encoding`, `Upgrade`
- Any header named in the `Connection` header value
- `Content-Length` — recalculated per response
- `x-cache` — set for each response

## Caching Eligibility

A response from the origin is cached only if **all** of the following are true:

- Status is `2xx` (`status.is_success()`)
- No `Set-Cookie` header present (may carry per-user data)
- `Cache-Control` does not contain `private` or `no-store` (case-insensitive directive matching)

Error responses and ineligible 2xx responses pass through without being stored.

## Request Flow

```
GET /data?id=1
  → cache::get("cache:v2:/data?id=1")
      ├─ hit  → replay cached status + headers, x-cache: hit
      └─ miss → forward to ORIGIN_HOST/data?id=1
                  → if 2xx and shareable: cache::set("cache:v2:/data?id=1", encoded_entry, Some(ttl_ms))
                  → replay original status + headers, x-cache: miss

GET /purge  (Authorization: Bearer <ADMIN_TOKEN>)
  → cache::purge() → 204

GET /purge/<prefix>  (Authorization: Bearer <ADMIN_TOKEN>)
  → cache::purge_prefix("cache:v2:/<prefix>") → 204

GET /delete/<path>  (Authorization: Bearer <ADMIN_TOKEN>)
  → cache::delete("cache:v2:/<path>") → 204
```

## Admin Authorization

Admin routes check `Authorization: Bearer <token>` against the `ADMIN_TOKEN` secret using a constant-time comparison (`constant_time_eq`) to prevent timing attacks. Access states:

- `AdminAccess::Granted` — secret is set and token matches
- `AdminAccess::Denied` — secret is set but token does not match → `401`
- `AdminAccess::Disabled` — secret is not set → `403`

## APIs Used

### `fastedge::cache::get`

```rust
pub fn get(key: &str) -> Result<Option<Vec<u8>>>
```

Retrieve cached bytes by key. Returns `Ok(None)` on cache miss, `Ok(Some(bytes))` on hit. Synchronous — no `.await` required.

**Parameters:**
- `key: &str` — cache key string

**Returns:** `Result<Option<Vec<u8>>>`

---

### `fastedge::cache::set`

```rust
pub fn set(key: &str, value: &[u8], ttl_ms: Option<u64>) -> Result<()>
```

Store bytes under the given key with an optional TTL. Synchronous — no `.await` required.

**Parameters:**
- `key: &str` — cache key string
- `value: &[u8]` — raw bytes to store (encoded as `<status>\n<headers>\n\n<body>`)
- `ttl_ms: Option<u64>` — TTL in milliseconds; `None` means no expiry

**Returns:** `Result<()>`

---

### `fastedge::cache::purge`

```rust
pub fn purge() -> Result<u64>
```

Purge all cached keys. Returns the number of deleted keys.

**Returns:** `Result<u64>`

---

### `fastedge::cache::purge_prefix`

```rust
pub fn purge_prefix(prefix: &str) -> Result<u64>
```

Purge all cached keys whose key starts with `prefix`. Returns the number of deleted keys.

**Parameters:**
- `prefix: &str` — key prefix to match (e.g. `"cache:v2:/data"`)

**Returns:** `Result<u64>`

---

### `fastedge::cache::delete`

```rust
pub fn delete(key: &str) -> Result<()>
```

Delete a single cache entry by exact key.

**Parameters:**
- `key: &str` — exact cache key to delete

**Returns:** `Result<()>`

---

### `fastedge::secret::get`

```rust
pub fn get(name: &str) -> Result<Option<String>>
```

Retrieve a named secret value. Used to fetch `ADMIN_TOKEN` for admin route authorization.

**Parameters:**
- `name: &str` — secret name (e.g. `"ADMIN_TOKEN"`)

**Returns:** `Result<Option<String>>` — `Ok(None)` if the secret is not set

---

### `wstd::http::Client`

```rust
Client::new().send(req).await
```

Async outbound HTTP client used for origin forwarding. Requires `.await`. Used only on cache miss.

## Gotchas and Constraints

- `ORIGIN_HOST` must be set. The handler maps its absence to an immediate `Err`, resulting in a `500` response. There is no fallback.
- `CACHE_TTL_MS` fallback chain: request header `cache-ttl-ms` (admin only) → env var `CACHE_TTL_MS` → hardcoded `60_000`. Both the header and env var are parsed with `.parse::<u64>()`; parse failures fall through to the next level.
- `cache-ttl-ms` header override is restricted to requests with a valid `ADMIN_TOKEN`. Non-admin callers always use the configured TTL, regardless of whether they send this header.
- `fastedge::cache` functions are **synchronous**. Do not use `.await` on them, even though the surrounding handler is `async`.
- Body bytes must be fully read into a `Vec<u8>` via `body.contents().await?.to_vec()` before passing to `cache::set`. The async body must be awaited before the synchronous cache write.
- Cache-hit responses replay the original status code and stored headers. Hop-by-hop headers, `Set-Cookie`, `Content-Length`, and `x-cache` are excluded from stored headers and not replayed.
- Responses with `Cache-Control: private` or `no-store`, or with a `Set-Cookie` header, are never cached even when status is `2xx`.
- An entry that does not decode (e.g. stored by an older version of this app under `cache:` without `v2`) is treated as a miss. The `KEY_PREFIX = "cache:v2:"` constant ensures format isolation between versions.
- The `?` operator is used throughout for error propagation. Cache API errors propagate directly to the handler return, resulting in a `500` response.
- `constant_time_eq` is used for token comparison to prevent timing-based token oracle attacks.

## Cargo.toml

```toml
[package]
name = "cache_wasi"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
wstd = "0.6"
fastedge = "0.5"
anyhow = "1"
```

## Build

```sh
cargo build --release
# Output: target/wasm32-wasip2/release/cache_wasi.wasm
```

## See Also

- fastedge::cache API reference (host-services-rust)
- fastedge::secret API reference (host-services-rust)
- HTTP outbound requests via wstd (sdk-reference-rust)
- Environment variable configuration (platform-overview)
- HTTP app deploy workflow (deploy skill)
