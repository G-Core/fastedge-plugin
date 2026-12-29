<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-rust
      ref: v0.5.0
      commit: d591570df5ceaa1b36ec7305da16feeabdef8720
      updated: 2026-12-29
-->

---
capabilities:
  - large-env-var
  - dictionary
type: example
app_type: cdn
languages:
  - rust
---

## Large Environment Variable — CDN (Rust)

### Overview

Demonstrates how to read environment variable values that may exceed the 64KB WASI environment variable size limit using `fastedge::proxywasm::dictionary::get`. For values under 64KB, use the standard `std::env::var()` instead.

---

### API Patterns

#### `fastedge::proxywasm::dictionary::get`

```rust
use fastedge::proxywasm::dictionary;

pub fn get(name: &str) -> Result<Option<String>, u32>
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `&str` | Environment variable name to read |

**Return type**: `Result<Option<String>, u32>`
- `Ok(Some(value))` — variable exists and was read successfully
- `Ok(None)` — variable is not set; `.unwrap_or_default()` on the inner `Option` returns an empty `String`
- `Err(status)` — host returned an error; `status` is the host status code as `u32`

**Proxy-wasm hook**: `on_http_request_headers` (`HttpContext`)

**Key distinction from `secret::get`**: both return `Result`, but `dictionary::get` returns `Result<Option<String>, u32>` (value is already a `String`) while `secret::get` returns `Result<Option<Vec<u8>>, u32>` (value is raw bytes requiring UTF-8 conversion).

#### When to use each API

| Method | Use when |
|--------|----------|
| `std::env::var("KEY")` | Variable value is under 64KB (most cases) |
| `fastedge::proxywasm::dictionary::get("KEY")` | Variable value may exceed the 64KB WASI env var size limit |

---

### Common Patterns

#### Read large config and forward size as a request header

```rust
use fastedge::proxywasm::dictionary;
use proxy_wasm::traits::*;
use proxy_wasm::types::*;

impl HttpContext for LargeEnvContext {
    fn on_http_request_headers(&mut self, _: usize, _: bool) -> Action {
        let config = match dictionary::get("LARGE_CONFIG") {
            Ok(value) => value.unwrap_or_default(),
            Err(status) => {
                println!("dictionary::get failed: host status {}", status);
                String::new()
            }
        };

        let size = config.len();
        println!("LARGE_CONFIG size: {} bytes", size);

        self.add_http_request_header("x-config-size", &size.to_string());

        Action::Continue
    }
}
```

#### Handling the Result and missing values

```rust
// Ok(None) means variable is not set — unwrap_or_default() returns empty String
// Err(status) means the host call failed — handle or fall back
let config = match dictionary::get("LARGE_CONFIG") {
    Ok(value) => value.unwrap_or_default(),
    Err(status) => {
        println!("dictionary::get failed: host status {}", status);
        String::new()
    }
};
```

---

### Full Example Structure

```rust
use fastedge::proxywasm::dictionary;
use proxy_wasm::traits::*;
use proxy_wasm::types::*;

proxy_wasm::main! {{
    proxy_wasm::set_log_level(LogLevel::Info);
    proxy_wasm::set_root_context(|_| -> Box<dyn RootContext> { Box::new(LargeEnvRoot) });
}}

struct LargeEnvRoot;

impl Context for LargeEnvRoot {}

impl RootContext for LargeEnvRoot {
    fn get_type(&self) -> Option<ContextType> {
        Some(ContextType::HttpContext)
    }

    fn create_http_context(&self, _: u32) -> Option<Box<dyn HttpContext>> {
        Some(Box::new(LargeEnvContext))
    }
}

struct LargeEnvContext;

impl Context for LargeEnvContext {}

impl HttpContext for LargeEnvContext {
    fn on_http_request_headers(&mut self, _: usize, _: bool) -> Action {
        // Use dictionary::get for environment variables that may exceed 64KB.
        // For normal-sized env vars, use std::env::var() instead.
        // `Ok(None)` means the variable is not set; `Err` carries the host status.
        let config = match dictionary::get("LARGE_CONFIG") {
            Ok(value) => value.unwrap_or_default(),
            Err(status) => {
                println!("dictionary::get failed: host status {}", status);
                String::new()
            }
        };

        let size = config.len();
        println!("LARGE_CONFIG size: {} bytes", size);

        self.add_http_request_header("x-config-size", &size.to_string());

        Action::Continue
    }
}
```

---

### Cargo.toml

```toml
[workspace]

[package]
name = "large_env_variable"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]

[dependencies]
proxy-wasm = "0.2.6"
fastedge = { version = "0.5", features = ["proxywasm"] }
```

---

### Gotchas

- **`dictionary::get` returns `Result<Option<String>, u32>`, not `Option<String>`**: always match on `Ok`/`Err`; an `Err` variant carries the host status code and must be handled or fallen back from.
- **`Ok(None)` means variable is not set**: `.unwrap_or_default()` on the inner `Option` produces an empty `String`. Code consuming the value must distinguish between "not set" and "set to empty" if that distinction matters.
- **No UTF-8 conversion required**: the `Ok` value is already `Option<String>`, not `Option<Vec<u8>>`. Do not apply `String::from_utf8` chains. This differs from `secret::get` which returns `Result<Option<Vec<u8>>, u32>`.
- **64KB limit is per-variable on the WASI env interface**: this limit applies only to `std::env::var()`. The `dictionary` API bypasses it. For values under 64KB, `std::env::var()` is simpler and more idiomatic.
- **Only available in CDN (proxy-wasm) apps**: `fastedge::proxywasm::dictionary` is specific to the proxy-wasm runtime. HTTP Component Model apps use `std::env::var()` only.

---

### Required Configuration

- **Environment variable**: `LARGE_CONFIG` — a large configuration payload (e.g. JSON, PEM certificate, policy document)

---

### See Also

- Host services reference — secret, dictionary, and key-value store APIs for CDN (proxy-wasm) apps
- CDN apps reference — proxy-wasm lifecycle hooks, context setup, and request/response header manipulation
- SDK API reference (Rust) — `fastedge` crate features and HTTP vs CDN runtime differences
