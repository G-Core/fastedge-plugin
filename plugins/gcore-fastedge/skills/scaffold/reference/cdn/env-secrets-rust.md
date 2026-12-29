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
app_type: cdn
languages: [rust]
capabilities: [env-vars, secrets]
base_skeleton: cdn-base
source_example: FastEdge-sdk-rust/examples/cdn/variables_and_secrets
---

# Feature: Environment Variables and Secrets (CDN, Rust)

## When to Use

Use this feature when a CDN app must read runtime configuration from environment variables or secrets — for example, to forward credentials or config values as upstream request headers.

## Dependencies

```toml
[dependencies]
proxy-wasm = "0.2.6"
fastedge = { version = "0.5", features = ["proxywasm"] }
```

Crate type must be `cdylib`:

```toml
[lib]
crate-type = ["cdylib"]
```

## Imports

```rust
use fastedge::proxywasm::secret;
use std::env;
use proxy_wasm::traits::*;
use proxy_wasm::types::*;
```

## Entrypoint

```rust
proxy_wasm::main! {{
    proxy_wasm::set_log_level(LogLevel::Info);
    proxy_wasm::set_root_context(|_| -> Box<dyn RootContext> { Box::new(VariablesRoot) });
}}
```

## Root Context

```rust
struct VariablesRoot;

impl Context for VariablesRoot {}

impl RootContext for VariablesRoot {
    fn get_type(&self) -> Option<ContextType> {
        Some(ContextType::HttpContext)
    }

    fn create_http_context(&self, _: u32) -> Option<Box<dyn HttpContext>> {
        Some(Box::new(VariablesContext))
    }
}
```

## HTTP Context

```rust
struct VariablesContext;

impl Context for VariablesContext {}

impl HttpContext for VariablesContext {
    fn on_http_request_headers(&mut self, _: usize, _: bool) -> Action {
        let username = env::var("USERNAME").unwrap_or_default();
        let password = secret::get("PASSWORD")
            .ok()
            .flatten()
            .and_then(|v| String::from_utf8(v).ok())
            .unwrap_or_default();

        println!("USERNAME: {}", username);
        // Never log a secret's value: platform logs are visible to operators and may be
        // persisted. Log only whether it is set.
        if password.is_empty() {
            println!("PASSWORD: not set");
        } else {
            println!("PASSWORD: set ({} bytes)", password.len());
        }

        self.add_http_request_header("x-env-username", &username);
        // WARNING: Forwarding a secret in a request header exposes it to the upstream origin
        // and any intermediary that can inspect headers. Only do this when the upstream
        // channel is trusted and the header is required by the destination API.
        self.add_http_request_header("x-env-password", &password);

        Action::Continue
    }
}
```

## API Reference

### `std::env::var`

```rust
env::var(key: &str) -> Result<String, VarError>
```

- Reads an environment variable by name.
- Use `.unwrap_or_default()` for safe fallback to an empty string when the variable is absent.

### `fastedge::proxywasm::secret::get`

```rust
secret::get(name: &str) -> Result<Option<Vec<u8>>, u32>
```

- Reads a secret by name from the FastEdge secrets store.
- Returns `Ok(Some(bytes))` on success, `Ok(None)` if not found, `Err(u32)` on error.
- Convert bytes to `String`:

```rust
secret::get("PASSWORD")
    .ok()           // discard Err, yield Option<Option<Vec<u8>>>
    .flatten()      // yield Option<Vec<u8>>
    .and_then(|v| String::from_utf8(v).ok())  // yield Option<String>
    .unwrap_or_default()  // yield String, empty on any failure
```

### `HttpContext::add_http_request_header`

```rust
self.add_http_request_header(name: &str, value: &str)
```

- Adds a header to the outgoing request sent to the upstream origin.
- Called within `on_http_request_headers`; changes take effect before the request is forwarded.

## CDN Hook Pattern

All reads and header mutations occur in `on_http_request_headers`. No body hooks are required for this feature.

| Hook | Purpose |
|---|---|
| `on_http_request_headers` | Read env vars and secrets; set upstream request headers |

## Required App Configuration

| Type | Key | Description |
|---|---|---|
| Environment variable | `USERNAME` | Forwarded as `x-env-username` header |
| Secret | `PASSWORD` | Forwarded as `x-env-password` header |

Configure environment variables and secrets in the FastEdge app settings before deployment.

## Logging

```rust
println!("USERNAME: {}", username);
if password.is_empty() {
    println!("PASSWORD: not set");
} else {
    println!("PASSWORD: set ({} bytes)", password.len());
}
```

- `println!` maps to the platform log output in the proxy-wasm CDN context.
- Never log a secret's value: platform logs are visible to operators and may be persisted. Log only whether the secret is set and its byte length.
- WARNING: Forwarding a secret in a request header exposes it to the upstream origin and any intermediary that can inspect headers. Only do this when the upstream channel is trusted and the header is required by the destination API.

## Security Notes

- Secret values are retrieved as raw bytes (`Vec<u8>`) and must be explicitly converted to `String`. Conversion failure produces an empty string via `.unwrap_or_default()`.
- Do not log secret values in production code. Log only whether the secret is set (e.g. `PASSWORD: set (12 bytes)` or `PASSWORD: not set`).
- Only forward secrets as headers when the upstream channel is trusted and the destination API requires it.

## See Also

- cdn-base skeleton (base proxy-wasm CDN app structure)
- FastEdge app secrets management (platform docs)
- proxy-wasm HttpContext trait reference
- fastedge crate proxywasm feature documentation

## Source Material

### FILE: examples/cdn/variables_and_secrets/src/lib.rs

```rust
/*
* Copyright 2025 G-Core Innovations SARL
*/
/*
Example CDN app demonstrating environment variables and secrets access.

Reads USERNAME from environment variables and PASSWORD from secrets,
then forwards both as request headers to the upstream origin.

Required configuration:
  - Environment variable: USERNAME
  - Secret: PASSWORD
*/

use fastedge::proxywasm::secret;
use std::env;
use proxy_wasm::traits::*;
use proxy_wasm::types::*;

proxy_wasm::main! {{
    proxy_wasm::set_log_level(LogLevel::Info);
    proxy_wasm::set_root_context(|_| -> Box<dyn RootContext> { Box::new(VariablesRoot) });
}}

struct VariablesRoot;

impl Context for VariablesRoot {}

impl RootContext for VariablesRoot {
    fn get_type(&self) -> Option<ContextType> {
        Some(ContextType::HttpContext)
    }

    fn create_http_context(&self, _: u32) -> Option<Box<dyn HttpContext>> {
        Some(Box::new(VariablesContext))
    }
}

struct VariablesContext;

impl Context for VariablesContext {}

impl HttpContext for VariablesContext {
    fn on_http_request_headers(&mut self, _: usize, _: bool) -> Action {
        let username = env::var("USERNAME").unwrap_or_default();
        let password = secret::get("PASSWORD")
            .ok()
            .flatten()
            .and_then(|v| String::from_utf8(v).ok())
            .unwrap_or_default();

        println!("USERNAME: {}", username);
        // Never log a secret's value: platform logs are visible to operators and may be
        // persisted. Log only whether it is set.
        if password.is_empty() {
            println!("PASSWORD: not set");
        } else {
            println!("PASSWORD: set ({} bytes)", password.len());
        }

        self.add_http_request_header("x-env-username", &username);
        // WARNING: Forwarding a secret in a request header exposes it to the upstream origin
        // and any intermediary that can inspect headers. Only do this when the upstream
        // channel is trusted and the header is required by the destination API.
        self.add_http_request_header("x-env-password", &password);

        Action::Continue
    }
}
```

### FILE: examples/cdn/variables_and_secrets/Cargo.toml

```toml
[workspace]

[package]
name = "variables_and_secrets"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]

[dependencies]
proxy-wasm = "0.2.6"
fastedge = { version = "0.5", features = ["proxywasm"] }
```

### FILE: examples/cdn/variables_and_secrets/README.md

```
[← Back to examples](../../README.md)

# Variables and Secrets (CDN)

Reads `USERNAME` from environment variables and `PASSWORD` from secrets for request forwarding using the proxy-wasm ABI.

It logs the username and whether the password is set (`PASSWORD: set (<n> bytes)` or `PASSWORD: not set`), never the password itself. Both values are forwarded to the origin as `x-env-username` and `x-env-password` request headers, so only use this pattern when the upstream channel is trusted.
```
