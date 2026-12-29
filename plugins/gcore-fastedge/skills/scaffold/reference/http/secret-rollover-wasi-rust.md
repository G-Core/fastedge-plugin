<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-rust
      ref: v0.5.0
      commit: d591570df5ceaa1b36ec7305da16feeabdef8720
      updated: 2026-12-29
-->

---
type: feature
app_type: http
languages: [rust]
capabilities: [secrets, secret-rollover]
base_skeleton: http-base
source_example: FastEdge-sdk-rust/examples/http/wasi/secret_rollover
---

# Secret Rollover (WASI, Rust)

Slot-based secret retrieval for zero-downtime secret rotation. Uses `secret::get_effective_at()` to look up which secret value was active at a given slot, enabling backward-compatible token validation after rotation. Secret values are never returned in responses — only metadata (whether set, length, equality) is reported.

## When to Use

Use this pattern when:
- Rotating secrets (e.g. signing keys, passwords) without invalidating tokens issued before the rotation
- Tokens carry an `iat` (issued-at) timestamp and must be validated against the secret that was active at issuance
- You need to verify that rotation is working before removing the old slot

## Slot Mechanics

Slots use a **greatest-match rule**: the slot with the highest value `<= effective_at` is returned.

```
Secret slots: { 0: "old-password", 1741790697: "new-password" }

get_effective_at("TOKEN_SECRET", 0)          → "old-password"
get_effective_at("TOKEN_SECRET", 100)        → "old-password"
get_effective_at("TOKEN_SECRET", 1741790697) → "new-password"
get_effective_at("TOKEN_SECRET", 9999999999) → "new-password"
```

Slot `0` serves as the baseline — always matched when no higher slot qualifies.

Usage as indices:
```
get_effective_at("token-secret", 0) -> "original_password"
get_effective_at("token-secret", 3) -> "original_password"
get_effective_at("token-secret", 5) -> slot 5's value (if exists)
```

Usage as timestamps: a token's `iat` claim determines which password to validate against. `get_effective_at("token-secret", claims.iat)` returns the password that was effective when the token was issued.

## Security Design

The secret name is fixed to `"TOKEN_SECRET"` in code and is not taken from the request. Accepting the name from a request header would allow any caller to probe arbitrary secrets configured in the app. Secret values are never included in responses — the response reports only whether each value is set, its length, and whether the two are identical.

## API Reference

### `secret::get`

```rust
fastedge::secret::get(name: &str) -> Result<Option<String>, ...>
```

Returns the current (latest-slot) value of the named secret.

| Parameter | Type | Description |
|---|---|---|
| `name` | `&str` | Secret name as configured in the FastEdge dashboard |

**Returns**: `Ok(Some(value))` if the secret exists, `Ok(None)` if not found, `Err` on retrieval failure.

---

### `secret::get_effective_at`

```rust
fastedge::secret::get_effective_at(name: &str, slot: u32) -> Result<Option<String>, ...>
```

Returns the secret value whose slot is the highest value `<= slot` (greatest-match rule).

| Parameter | Type | Description |
|---|---|---|
| `name` | `&str` | Secret name as configured in the FastEdge dashboard |
| `slot` | `u32` | Slot index or Unix timestamp (seconds) to query |

**Returns**: `Ok(Some(value))` for the matched slot, `Ok(None)` if no slot matches, `Err` on retrieval failure.

**Slot-as-timestamp pattern**: Pass a JWT `iat` claim (Unix timestamp as `u32`) to retrieve the secret that was active when the token was issued.

## Request Interface

| Header | Default | Description |
|---|---|---|
| `x-slot` | current Unix timestamp (`u32`) | Slot passed to `get_effective_at` |

The `x-slot` header is parsed as `u32`. If absent or unparseable, falls back to `SystemTime::now()` converted to Unix seconds cast to `u32`. The secret name is fixed to `TOKEN_SECRET` and cannot be overridden via request headers.

## Response

HTTP 200, `content-type: application/json`.

```json
{
  "secret_name": "TOKEN_SECRET",
  "slot": 0,
  "current": { "set": true, "length": 12 },
  "effective_at_slot": { "set": true, "length": 15 },
  "is_same": false
}
```

| Field | Type | Description |
|---|---|---|
| `secret_name` | string | Name of the queried secret (always `"TOKEN_SECRET"`) |
| `slot` | number | Slot value used for the lookup |
| `current` | object | Descriptor for `secret::get` result — `{ "set": bool, "length": number }` or `{ "set": false }` |
| `effective_at_slot` | object | Descriptor for `secret::get_effective_at` result — `{ "set": bool, "length": number }` or `{ "set": false }` |
| `is_same` | boolean | Whether the value from `secret::get` equals the value from `secret::get_effective_at` |

Secret values are never included in the response. The `describe()` helper converts `Option<String>` to `{ "set": true, "length": N }` or `{ "set": false }`.

## Secret Configuration Format

```json
{
  "secret": {
    "name": "token-secret",
    "secret_slots": [
      { "slot": 0, "value": "original_password" },
      { "slot": 1741790697, "value": "new_password" }
    ]
  }
}
```

## Dependencies (`Cargo.toml`)

```toml
[dependencies]
wstd = "0.6"
fastedge = "0.5"
anyhow = "1"
serde_json = "1"

[lib]
crate-type = ["cdylib"]
```

Required additions beyond the base HTTP skeleton:
- `fastedge = "0.5"` — provides `fastedge::secret` module
- `serde_json = "1"` — JSON response serialization

## Implementation Pattern

```rust
use fastedge::secret;
use serde_json::{json, Value};
use std::time::{SystemTime, UNIX_EPOCH};

// Read slot from header, default to current Unix timestamp
let slot: u32 = request
    .headers()
    .get("x-slot")
    .and_then(|v| v.to_str().ok())
    .and_then(|v| v.parse().ok())
    .unwrap_or_else(|| {
        SystemTime::now()
            .duration_since(UNIX_EPOCH)
            .expect("Time went backwards")
            .as_secs() as u32
    });

// Secret name is fixed — not taken from request to prevent secret probing
let secret_name = "TOKEN_SECRET";

// Current (latest) value
let current = secret::get(secret_name)
    .map_err(|e| anyhow!("secret::get failed: {e}"))?;

// Value effective at the given slot
let effective = secret::get_effective_at(secret_name, slot)
    .map_err(|e| anyhow!("secret::get_effective_at failed: {e}"))?;

let result = json!({
    "secret_name": secret_name,
    "slot": slot,
    "current": describe(&current),
    "effective_at_slot": describe(&effective),
    "is_same": current == effective,
});

/// Describes a secret value without revealing it.
fn describe(value: &Option<String>) -> Value {
    match value {
        Some(v) => json!({ "set": true, "length": v.len() }),
        None => json!({ "set": false }),
    }
}
```

## Full Source

```rust
use std::time::{SystemTime, UNIX_EPOCH};

use anyhow::anyhow;
use fastedge::secret;
use serde_json::{json, Value};
use wstd::http::body::Body;
use wstd::http::{Request, Response};

#[wstd::http_server]
async fn main(request: Request<Body>) -> anyhow::Result<Response<Body>> {
    // Read the slot from the x-slot header, defaulting to current timestamp
    let slot: u32 = request
        .headers()
        .get("x-slot")
        .and_then(|v| v.to_str().ok())
        .and_then(|v| v.parse().ok())
        .unwrap_or_else(|| {
            SystemTime::now()
                .duration_since(UNIX_EPOCH)
                .expect("Time went backwards")
                .as_secs() as u32
        });

    let secret_name = "TOKEN_SECRET";

    // Get the current secret value (latest slot)
    let current = secret::get(secret_name).map_err(|e| anyhow!("secret::get failed: {e}"))?;

    // Get the secret effective at the requested slot
    let effective = secret::get_effective_at(secret_name, slot)
        .map_err(|e| anyhow!("secret::get_effective_at failed: {e}"))?;

    let result = json!({
        "secret_name": secret_name,
        "slot": slot,
        "current": describe(&current),
        "effective_at_slot": describe(&effective),
        "is_same": current == effective,
    });

    Ok(Response::builder()
        .status(200)
        .header("content-type", "application/json")
        .body(Body::from(result.to_string()))?)
}

/// Describes a secret value without revealing it.
fn describe(value: &Option<String>) -> Value {
    match value {
        Some(v) => json!({ "set": true, "length": v.len() }),
        None => json!({ "set": false }),
    }
}
```

## Build

```sh
cargo build --release
# Output: target/wasm32-wasip2/release/secret_rollover.wasm
```

## See Also

- fastedge::secret module reference (Rust SDK reference)
- http-base skeleton (base HTTP app structure)
- platform-overview (secret management configuration)
- best-practices (secret rotation strategies)
