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
languages: [rust]
capabilities: [env-vars, secrets]
---

# Variables and Secrets — WASI (Rust)

Demonstrates reading an environment variable and a secret from a FastEdge HTTP app. Returns the username and reports whether the password is set — the secret value itself is never returned.

## Overview

- Reads `USERNAME` from environment variables via `std::env::var`
- Reads `PASSWORD` from encrypted secrets via `fastedge::secret::get`
- Returns the username and a status string for the password (`set (<n> bytes)` or `not set`) in a plain-text `200 OK` response body
- The secret value is never included in the response or logs

Environment variables are set in the FastEdge app configuration and are visible in the platform UI. Secrets are stored encrypted and are never exposed in logs or configuration UIs.

## Package

```toml
[package]
name = "variables_and_secrets"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
wstd = "0.6"
fastedge = "0.5"
anyhow = "1"
```

## Entry Point

```rust
#[wstd::http_server]
async fn main(_request: Request<Body>) -> anyhow::Result<Response<Body>>
```

The request parameter is accepted but unused. The handler returns a fixed `200 OK` response regardless of the request content.

## APIs Used

### `std::env::var`

```rust
std::env::var(key: &str) -> Result<String, std::env::VarError>
```

- Reads an environment variable by name.
- `.unwrap_or_default()` returns an empty string if the variable is absent or invalid UTF-8.
- Environment variables are plain-text; set via FastEdge app configuration; visible in the platform UI.
- Available in WASI apps via the standard `std::env` module.

**Pattern used:**

```rust
let username = env::var("USERNAME").unwrap_or_default();
```

### `fastedge::secret::get`

```rust
fastedge::secret::get(name: &str) -> Result<Option<String>, ...>
```

- Reads an encrypted secret by name.
- Return type is `Result<Option<String>>` — both layers must be handled explicitly.
- `Ok(Some(value))` — secret exists and was retrieved successfully; `value` is the decrypted string.
- All other arms (`Ok(None)`, `Err(_)`) — secret is absent or retrieval failed; return a fallback.
- Secrets are never exposed in platform logs or configuration UIs.
- Requires the `fastedge` crate in `Cargo.toml` alongside `wstd`.

**Pattern used:**

```rust
let password = match secret::get("PASSWORD") {
    Ok(Some(value)) => value,
    _ => String::new(),
};
```

**Safe reporting pattern (never return the secret value):**

```rust
let password_status = if password.is_empty() {
    "not set".to_string()
} else {
    format!("set ({} bytes)", password.len())
};
```

## Configuration

| Key | Type | Required | Description |
|---|---|---|---|
| `USERNAME` | Environment variable | No | Username to include in response. Empty string if unset. |
| `PASSWORD` | Secret | No | Reported as `set (<n> bytes)`, or `not set` if unset or retrieval fails. |

## Response

```
HTTP/1.1 200 OK

Username: <USERNAME value>, Password: set (<n> bytes)
```

or if the secret is unset:

```
HTTP/1.1 200 OK

Username: <USERNAME value>, Password: not set
```

## Build

```sh
cargo build --release
# Output: target/wasm32-wasip2/release/variables_and_secrets.wasm
```

## Full Source

### `src/lib.rs`

```rust
use fastedge::secret;
use std::env;
use wstd::http::body::Body;
use wstd::http::{Request, Response};

#[wstd::http_server]
async fn main(_request: Request<Body>) -> anyhow::Result<Response<Body>> {
    let username = env::var("USERNAME").unwrap_or_default();
    let password = match secret::get("PASSWORD") {
        Ok(Some(value)) => value,
        _ => String::new(),
    };

    // Never return or log a secret's value: report only whether it is set.
    let password_status = if password.is_empty() {
        "not set".to_string()
    } else {
        format!("set ({} bytes)", password.len())
    };

    Ok(Response::builder().status(200).body(Body::from(format!(
        "Username: {username}, Password: {password_status}"
    )))?)
}
```

### `Cargo.toml`

```toml
[workspace]

[package]
name = "variables_and_secrets"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
wstd = "0.6"
fastedge = "0.5"
anyhow = "1"
```

## Gotchas

- `fastedge::secret::get` returns `Result<Option<String>>`, not `Option<String>`. The outer `Result` must be handled before the inner `Option`. Matching only on `Some(v)` without the outer `Ok(...)` is a type error.
- The `fastedge` crate must be declared in `Cargo.toml` explicitly; it is not included transitively via `wstd`.
- Environment variables are plain-text and visible in the FastEdge app configuration UI. Use secrets for any sensitive values.
- `std::env` is available in WASI apps. This differs from some other WASM targets where `std::env` is unavailable.
- Never return or log a secret's raw value. Report only whether the secret is set and its byte length, as shown in the `password_status` pattern above.

## See Also

- fastedge-sdk-rust secret API reference
- platform-overview (app configuration and secrets management)
- examples-hello-world-wasi-rust (minimal HTTP handler baseline)
