<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-rust
      ref: v0.5.0
      commit: d591570df5ceaa1b36ec7305da16feeabdef8720
      updated: 2026-12-29
-->

# Secret Access — Rust HTTP Example

Access encrypted secrets injected by the FastEdge platform using `secret::get()` and `secret::get_effective_at()`. Covers all error variants and the time-based secret versioning API.

## Metadata

| Field | Value |
|---|---|
| App type | HTTP |
| Language | Rust |
| SDK | `fastedge = "0.5"` |
| Example path | `examples/http/basic/secret/` |
| Handler macro | `#[fastedge::http]` |

## APIs Used

### `secret::get`

```rust
pub fn get(name: &str) -> Result<Option<Vec<u8>>, secret::Error>
```

Retrieves the current value of a named secret.

| Parameter | Type | Description |
|---|---|---|
| `name` | `&str` | The secret name as configured on the platform |

**Returns:** `Ok(Some(value))` if found, `Ok(None)` if the secret name is valid but not set, or `Err(secret::Error)` on failure.

---

### `secret::get_effective_at`

```rust
pub fn get_effective_at(name: &str, timestamp: u32) -> Result<Option<Vec<u8>>, secret::Error>
```

Retrieves the secret value that was effective at a specific Unix timestamp. Used for scheduled rotation and versioning — returns the version of the secret active at the given point in time.

| Parameter | Type | Description |
|---|---|---|
| `name` | `&str` | The secret name as configured on the platform |
| `timestamp` | `u32` | Unix timestamp (seconds); note this is `u32`, not `u64` |

**Returns:** Same as `secret::get` — `Ok(Some(value))`, `Ok(None)`, or `Err(secret::Error)`.

---

### `secret::Error` Variants

| Variant | Meaning |
|---|---|
| `AccessDenied` | App is not permitted to read this secret |
| `Other(String)` | Denial with a human-readable message |
| `DecryptError` | Secret exists but could not be decrypted |

Note: `secret::Error` is its own type, distinct from `anyhow::Error`. To use it with `Response::builder()`, convert with `.map_err(Error::msg)`.

## Error-to-Response Mapping

| Result | HTTP Status | Body |
|---|---|---|
| `Ok(Some(value))` | 200 | Length of both values and whether they are equal |
| `Ok(None)` | 404 | Empty |
| `Err(AccessDenied)` | 403 | Empty |
| `Err(Other(msg))` | 403 | `msg` as body |
| `Err(DecryptError)` | 500 | Empty |

## Handler Flow

```
request received
  │
  ├─ secret::get("SECRET")
  │     ├─ Err(AccessDenied)  → 403 empty
  │     ├─ Err(Other(msg))    → 403 with msg body
  │     ├─ Err(DecryptError)  → 500 empty
  │     ├─ Ok(None)           → 404 empty
  │     └─ Ok(Some(value))    → continue
  │
  ├─ SystemTime::now() → unix_ts as u32
  │
  ├─ secret::get_effective_at("SECRET", unix_ts)
  │     ├─ Err(AccessDenied)  → 403 empty
  │     ├─ Err(Other(msg))    → 403 with msg body
  │     ├─ Err(DecryptError)  → 500 empty
  │     ├─ Ok(None)           → 404 empty
  │     └─ Ok(Some(value))    → continue
  │
  └─ 200 with length of both values and whether they are equal
       (secret values are never returned or logged)
```

## Complete Example

```rust
use anyhow::{Error, Result};
use std::time::SystemTime;

use fastedge::body::Body;
use fastedge::http::{Request, Response, StatusCode};
use fastedge::secret;

#[allow(dead_code)]
#[fastedge::http]
fn main(_req: Request<Body>) -> Result<Response<Body>> {
    let value = match secret::get("SECRET") {
        Ok(value) => value,
        Err(secret::Error::AccessDenied) => {
            return Response::builder()
                .status(StatusCode::FORBIDDEN)
                .body(Body::empty())
                .map_err(Error::msg);
        }
        Err(secret::Error::Other(msg)) => {
            return Response::builder()
                .status(StatusCode::FORBIDDEN)
                .body(Body::from(msg))
                .map_err(Error::msg);
        }
        Err(secret::Error::DecryptError) => {
            return Response::builder()
                .status(StatusCode::INTERNAL_SERVER_ERROR)
                .body(Body::empty())
                .map_err(Error::msg);
        }
    };

    if value.is_none() {
        return Response::builder()
            .status(StatusCode::NOT_FOUND)
            .body(Body::empty())
            .map_err(Error::msg);
    }

    let ts = SystemTime::now()
        .duration_since(SystemTime::UNIX_EPOCH)
        .expect("Time went backwards")
        .as_secs();
    let effective_at_value = match secret::get_effective_at("SECRET", ts as u32) {
        Ok(value) => value,
        Err(secret::Error::AccessDenied) => {
            return Response::builder()
                .status(StatusCode::FORBIDDEN)
                .body(Body::empty())
                .map_err(Error::msg);
        }
        Err(secret::Error::Other(msg)) => {
            return Response::builder()
                .status(StatusCode::FORBIDDEN)
                .body(Body::from(msg))
                .map_err(Error::msg);
        }
        Err(secret::Error::DecryptError) => {
            return Response::builder()
                .status(StatusCode::INTERNAL_SERVER_ERROR)
                .body(Body::empty())
                .map_err(Error::msg);
        }
    };

    if effective_at_value.is_none() {
        return Response::builder()
            .status(StatusCode::NOT_FOUND)
            .body(Body::empty())
            .map_err(Error::msg);
    }

    // Never return or log a secret's value: report only its length and whether
    // the current and effective values are the same.
    let (value, effective_at_value) = (
        value.unwrap_or_default(),
        effective_at_value.unwrap_or_default(),
    );
    Response::builder()
        .status(StatusCode::OK)
        .body(Body::from(format!(
            "get=set ({} bytes)\nget_effective_at=set ({} bytes)\nsame={}\n",
            value.len(),
            effective_at_value.len(),
            value == effective_at_value
        )))
        .map_err(Error::msg)
}
```

## Cargo.toml

```toml
[workspace]

[package]
name = "secret"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
fastedge = "0.5"
anyhow = "1"
```

## Build

```sh
cargo build --release
# Output: target/wasm32-wasip1/release/secret.wasm
```

## Gotchas

- `secret::get` returns `Option` — `Ok(None)` means the secret name is valid but no value is set. This is distinct from an error.
- `get_effective_at` takes a `u32` timestamp, not `u64`. Cast with `as u32` after calling `.as_secs()` on the `Duration`.
- `secret::Error` is not `anyhow::Error`. Use `.map_err(Error::msg)` to convert when returning from a function typed `Result<Response<Body>>`.
- Both `get` and `get_effective_at` must be independently error-handled — each can fail independently.
- Secret values must never be returned or logged in the response body. The response reports only the byte length of each value and whether the two values are equal.
- `unwrap_or_default()` is used after the `None` check to safely unwrap the `Option<Vec<u8>>` before comparison and length reporting.

## Local Testing

Inject the secret via a `.env` file in your fixtures directory using the `FASTEDGE_VAR_SECRET_<NAME>` prefix:

```
# fixtures/.env
FASTEDGE_VAR_SECRET_SECRET=my-test-value
```

Run with the fixture validator:

```sh
node tools/fixture-validator/index.mjs \
  examples/http/basic/secret/ \
  --wasm examples/http/basic/secret/target/wasm32-wasip1/release/secret.wasm
```

## Expected Behavior

| Scenario | Secret `SECRET` | Response status | Response body |
|---|---|---|---|
| Happy path | `"my-value"` | 200 | `get=set (8 bytes)\nget_effective_at=set (8 bytes)\nsame=true\n` |
| Secret not set | (absent) | 404 | (empty) |
| Access denied | — | 403 | (empty) |
| Decrypt failure | — | 500 | (empty) |

## See Also

- fastedge-docs skill reference: platform-overview
- fastedge-docs skill reference: sdk-reference-rust
- fastedge-docs skill reference: error-codes
- manage skill: secret management subcommands (set, list, delete)

## Source Material

### FILE: examples/http/basic/secret/src/lib.rs

```rust
use anyhow::{Error, Result};
use std::time::SystemTime;

use fastedge::body::Body;
use fastedge::http::{Request, Response, StatusCode};
use fastedge::secret;

#[allow(dead_code)]
#[fastedge::http]
fn main(_req: Request<Body>) -> Result<Response<Body>> {
    let value = match secret::get("SECRET") {
        Ok(value) => value,
        Err(secret::Error::AccessDenied) => {
            return Response::builder()
                .status(StatusCode::FORBIDDEN)
                .body(Body::empty())
                .map_err(Error::msg);
        }
        Err(secret::Error::Other(msg)) => {
            return Response::builder()
                .status(StatusCode::FORBIDDEN)
                .body(Body::from(msg))
                .map_err(Error::msg);
        }
        Err(secret::Error::DecryptError) => {
            return Response::builder()
                .status(StatusCode::INTERNAL_SERVER_ERROR)
                .body(Body::empty())
                .map_err(Error::msg);
        }
    };

    if value.is_none() {
        return Response::builder()
            .status(StatusCode::NOT_FOUND)
            .body(Body::empty())
            .map_err(Error::msg);
    }

    let ts = SystemTime::now()
        .duration_since(SystemTime::UNIX_EPOCH)
        .expect("Time went backwards")
        .as_secs();
    let effective_at_value = match secret::get_effective_at("SECRET", ts as u32) {
        Ok(value) => value,
        Err(secret::Error::AccessDenied) => {
            return Response::builder()
                .status(StatusCode::FORBIDDEN)
                .body(Body::empty())
                .map_err(Error::msg);
        }
        Err(secret::Error::Other(msg)) => {
            return Response::builder()
                .status(StatusCode::FORBIDDEN)
                .body(Body::from(msg))
                .map_err(Error::msg);
        }
        Err(secret::Error::DecryptError) => {
            return Response::builder()
                .status(StatusCode::INTERNAL_SERVER_ERROR)
                .body(Body::empty())
                .map_err(Error::msg);
        }
    };

    if effective_at_value.is_none() {
        return Response::builder()
            .status(StatusCode::NOT_FOUND)
            .body(Body::empty())
            .map_err(Error::msg);
    }

    // Never return or log a secret's value: report only its length and whether
    // the current and effective values are the same.
    let (value, effective_at_value) = (
        value.unwrap_or_default(),
        effective_at_value.unwrap_or_default(),
    );
    Response::builder()
        .status(StatusCode::OK)
        .body(Body::from(format!(
            "get=set ({} bytes)\nget_effective_at=set ({} bytes)\nsame={}\n",
            value.len(),
            effective_at_value.len(),
            value == effective_at_value
        )))
        .map_err(Error::msg)
}
```

### FILE: examples/http/basic/secret/Cargo.toml

```toml
[workspace]

[package]
name = "secret"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
fastedge = "0.5"
anyhow = "1"
```

### FILE: examples/http/basic/secret/README.md

```
[← Back to examples](../../../README.md)

# Secret

Demonstrates accessing encrypted secrets injected by the FastEdge platform using `secret::get()` and `secret::get_effective_at()`. Shows how to handle all error variants (access denied, decrypt error) and the time-based secret rotation API.

## What it does

On every request, the handler:

1. Calls `secret::get("SECRET")` — retrieves the current value of the secret named `SECRET`.
2. If the secret is missing (returned as `None`), returns **404**.
3. Calls `secret::get_effective_at("SECRET", <unix_ts>)` — retrieves the secret value effective at the current Unix timestamp, demonstrating the rotation/versioning API.
4. If that value is also missing, returns **404**.
5. On success, returns **200** with the length of both values and whether they are the same. Secret values are never returned.

## APIs used

| API | Purpose |
|---|---|
| `#[fastedge::http]` | Sync request-response handler macro |
| `fastedge::secret::get(key)` | Retrieve the current value of a named secret |
| `fastedge::secret::get_effective_at(key, timestamp)` | Retrieve the secret value effective at a specific Unix timestamp |
| `fastedge::secret::Error` | Error variants: `AccessDenied`, `Other(msg)`, `DecryptError` |
| `fastedge::http::{Request, Response, StatusCode}` | HTTP types |
| `fastedge::body::Body` | Response body |

## Secret error variants

| Variant | HTTP response | Meaning |
|---|---|---|
| `Ok(Some(value))` | 200 with body | Secret found (body reports its length, not its value) |
| `Ok(None)` | 404 empty | Secret name is valid but not set |
| `Err(AccessDenied)` | 403 empty | App is not permitted to read this secret |
| `Err(Other(msg))` | 403 with `msg` body | Other denial with a human-readable message |
| `Err(DecryptError)` | 500 empty | Secret exists but could not be decrypted |

## Build

```sh
cargo build --release
# Output: target/wasm32-wasip1/release/secret.wasm
```

## Expected behavior

| Scenario | Secret `SECRET` | Response status | Response body |
|---|---|---|---|
| Happy path | `"my-value"` | 200 | `get=set (8 bytes)\nget_effective_at=set (8 bytes)\nsame=true\n` |
| Secret not set | (absent) | 404 | (empty) |
| Access denied | — | 403 | (empty) |

## Local testing

Inject the secret via a `.env` file in your fixtures directory using the `FASTEDGE_VAR_SECRET_<NAME>` prefix:

```
# fixtures/.env
FASTEDGE_VAR_SECRET_SECRET=my-test-value
```

Run with the fixture validator:

```sh
node tools/fixture-validator/index.mjs \
  FastEdge-sdk-rust/examples/http/basic/secret/ \
  --wasm FastEdge-sdk-rust/examples/http/basic/secret/target/wasm32-wasip1/release/secret.wasm
```
```
