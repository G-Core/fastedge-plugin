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
capabilities: [response-body-transformation, content-type-rewriting, markdown-rendering]
base_skeleton: cdn-base
source_example: FastEdge-sdk-rust/examples/cdn/md2html
---

# md2html (CDN, Rust)

Converts Markdown documents returned by an origin server to HTML at the CDN edge using the proxy-wasm ABI. Optionally rewrites the upstream request path with a configurable base prefix. Sanitizes the rendered HTML to prevent XSS from untrusted Markdown content.

## When to Use

Use this blueprint when you want to serve Markdown files from an origin as rendered HTML without modifying the origin, with optional base-path rewriting to locate raw `.md` files, and with safety guarantees against untrusted Markdown content.

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `BASE` | No | URL prefix prepended to the upstream request path. Trailing `/` is trimmed automatically. If absent, the request path is forwarded unchanged. |

## Dependencies

```toml
proxy-wasm = "0.2.6"
pulldown-cmark = "0.11"
```

Crate type must be `cdylib`.

## Hook Pipeline

This example implements three hooks in sequence across the CDN request/response lifecycle.

### 1. `on_http_request_headers`

**Purpose:** Request an uncompressed response body from the origin; optionally prepend `BASE` to the request path.

**Behavior:**

1. Sets `Accept-Encoding` to `identity` to request an uncompressed body:
   ```rust
   self.set_http_request_header("Accept-Encoding", Some("identity"));
   ```
   Note: The origin may still compress the response despite this header; `on_http_response_headers` checks the actual `Content-Encoding` to handle that case.

2. Reads the `BASE` environment variable. If absent, logs a message and returns `Action::Continue` without modifying the path.

3. Reads the current request path from the `request.path` property:
   ```rust
   self.get_property(vec!["request.path"])
   ```

4. Constructs the new path by concatenating `BASE` (trailing `/` trimmed) with the original path:
   ```rust
   let new_url = format!("{}{}", base.trim_end_matches('/'), url);
   ```

5. Writes the new path back:
   ```rust
   self.set_property(vec!["request.path"], Some(new_url.as_bytes()));
   ```

6. Returns `Action::Continue`.

**Error handling:**
- If reading the path as UTF-8 fails, sends a `400 Bad Request` response and returns `Action::Pause`.
- If the `request.path` property is missing (should never occur), defaults to `"/"`.

### 2. `on_http_response_headers`

**Purpose:** Detect Markdown responses, skip encoded bodies that cannot be processed, and configure the response for body transformation.

**Behavior:**

1. Checks the `Content-Encoding` response header. If the encoding is present and is not `identity` (e.g., `gzip`), logs a message and returns `Action::Continue` without converting — the body is passed through unchanged to avoid corruption:
   ```rust
   if let Some(encoding) = self
       .get_http_response_header("Content-Encoding")
       .filter(|encoding| !encoding.trim().eq_ignore_ascii_case("identity"))
   {
       println!("Response is {} encoded, not converting", encoding);
       return Action::Continue;
   }
   ```

2. Reads the `Content-Type` response header.
3. If `Content-Type` starts with `text/plain` or `text/markdown`:
   - Clears `Content-Length` (set to `None`) to allow body size change.
   - Sets `Transfer-Encoding` to `Chunked`.
   - Rewrites `Content-Type` to `text/html`.
   - Sets a cross-hook signal property:
     ```rust
     self.set_property(vec!["response.markdown"], Some(b"true"));
     ```
4. Returns `Action::Continue` in all cases.

**Cross-hook signalling:** The `response.markdown` property is a processing flag checked in `on_http_response_body`. Its presence (regardless of value) indicates conversion should proceed.

### 3. `on_http_response_body`

**Purpose:** Buffer the full response body, sanitize and convert Markdown to HTML, and write the result back.

**Behavior:**

1. Checks for the `response.markdown` property:
   ```rust
   if None == self.get_property(vec!["response.markdown"]) {
       return Action::Continue;
   }
   ```
   If absent, passes the body through unchanged.

2. Buffers the complete body by pausing until `end_of_stream`:
   ```rust
   if !end_of_stream {
       return Action::Pause;
   }
   ```

3. Retrieves the full body:
   ```rust
   self.get_http_response_body(0, body_size)
   ```

4. Decodes bytes to string using lossy UTF-8 conversion (since `Content-Type` is already rewritten to `text/html`, the original body is never passed through):
   ```rust
   let md = String::from_utf8_lossy(&body_bytes);
   ```

5. Parses Markdown, applies the `sanitize` event mapper, and converts to HTML using `pulldown_cmark`:
   ```rust
   let parser =
       Parser::new_ext(&md, Options::ENABLE_TABLES | Options::ENABLE_FOOTNOTES).map(sanitize);
   let mut html = String::new();
   html.push_str("<!DOCTYPE html><html><body>");
   pulldown_cmark::html::push_html(&mut html, parser);
   html.push_str("</body></html>");
   ```
   Enabled extensions: `ENABLE_TABLES`, `ENABLE_FOOTNOTES`.

6. Writes the HTML back over the original body:
   ```rust
   self.set_http_response_body(0, body_size, body);
   ```

7. Returns `Action::Continue`.

## Safety

The Markdown is treated as untrusted (served from the CDN resource's origin). Two sanitization mechanisms are applied via the `sanitize` event mapper and `safe_url` helper:

### `sanitize(event: Event<'_>) -> Event<'_>`

Applied via `.map(sanitize)` on the parser iterator. Rewrites unsafe events:

- Raw HTML events (`Event::Html`, `Event::InlineHtml`) are converted to `Event::Text` — the HTML is shown as escaped text rather than rendered.
- Link start tags (`Tag::Link`) have their `dest_url` passed through `safe_url`.
- Image start tags (`Tag::Image`) have their `dest_url` passed through `safe_url`.
- All other events are passed through unchanged.

### `safe_url(url: CowStr<'_>) -> CowStr<'_>`

Allows relative URLs and `http`, `https`, `mailto` schemes; replaces all other schemes with `#`.

**Algorithm:**
1. If the URL contains no `:`, it is relative — return unchanged.
2. If a `/`, `?`, or `#` appears before the first `:`, it is relative — return unchanged.
3. Extract the scheme (characters before `:`), strip whitespace and control characters (to prevent bypass via `java\tscript:`), and lowercase.
4. If the scheme is `http`, `https`, or `mailto` — return unchanged.
5. Otherwise return `CowStr::Borrowed("#")`.

**Imports required for sanitization:**
```rust
use pulldown_cmark::{CowStr, Event, Options, Parser, Tag};
```

## Struct Layout

```
HttpBodyRoot        — RootContext; creates HttpBody per request
HttpBody            — HttpContext; implements all three hooks
```

Both structs implement `Context` (no-op). `HttpBodyRoot::get_type()` returns `Some(ContextType::HttpContext)`.

## Entry Point

```rust
proxy_wasm::main! {{
    proxy_wasm::set_log_level(LogLevel::Trace);
    proxy_wasm::set_root_context(|_| -> Box<dyn RootContext> { Box::new(HttpBodyRoot) });
}}
```

## Constraints and Notes

- `Accept-Encoding: identity` is set in the request hook to prefer an uncompressed body. However, if the origin returns a compressed body (non-identity `Content-Encoding`), `on_http_response_headers` detects it and passes the response through unchanged rather than attempting to parse a compressed body as Markdown.
- Body buffering via `Action::Pause` means the full Markdown body is held in memory before conversion. Large documents increase memory pressure.
- The `Content-Length` header must be cleared before `on_http_response_body` writes a body of different size; failure to do so causes a content-length mismatch.
- `Transfer-Encoding: Chunked` is set in response headers to signal that the body length is not predetermined.
- Path rewriting only occurs when `BASE` is set. The hook always sets `Accept-Encoding: identity` regardless.
- Because `Content-Type` is rewritten to `text/html` in `on_http_response_headers`, `String::from_utf8_lossy` is used in the body hook — the original body is never passed through on UTF-8 failure; invalid bytes are replaced with the Unicode replacement character.
- Sanitization prevents XSS: raw `<script>` tags and `javascript:` links in Markdown source are neutralized before the HTML reaches the client.

## See Also

- cdn-base skeleton reference
- proxy-wasm CDN context API reference (HttpContext trait)
- FastEdge CDN platform overview
- scaffold blueprint CDN shared rules (_scaffold-blueprint-cdn)

## Source Material

### FILE: examples/cdn/md2html/src/lib.rs

```rust
use proxy_wasm::traits::*;
use proxy_wasm::types::*;
use pulldown_cmark::{CowStr, Event, Options, Parser, Tag};
use std::env;

const BAD_REQUEST: u32 = 400;

proxy_wasm::main! {{
    proxy_wasm::set_log_level(LogLevel::Trace);
    proxy_wasm::set_root_context(|_| -> Box<dyn RootContext> { Box::new(HttpBodyRoot) });
}}

struct HttpBodyRoot;

impl Context for HttpBodyRoot {}

impl RootContext for HttpBodyRoot {
    fn get_type(&self) -> Option<ContextType> {
        Some(ContextType::HttpContext)
    }

    fn create_http_context(&self, _: u32) -> Option<Box<dyn HttpContext>> {
        Some(Box::new(HttpBody))
    }
}

struct HttpBody;

impl Context for HttpBody {}

impl HttpContext for HttpBody {
    fn on_http_request_headers(&mut self, _: usize, _: bool) -> Action {
        // Ask for an uncompressed body; the origin may still compress, which
        // on_http_response_headers checks.
        self.set_http_request_header("Accept-Encoding", Some("identity"));
        let Ok(base) = env::var("BASE") else {
            println!("BASE is not set - URL is not modified");
            return Action::Continue;
        };
        let url = match self.get_property(vec!["request.path"]) {
            Some(url) => match std::str::from_utf8(&url) {
                Ok(u) => u.to_string(),
                Err(e) => {
                    println!("Error parsing URL path: {}", e);
                    self.send_http_response(BAD_REQUEST, vec![], None);
                    return Action::Pause;
                }
            },
            None => {
                // should never happen
                println!("URL path is missing");
                "/".to_string()
            }
        };
        let new_url = format!("{}{}", base.trim_end_matches('/'), url);
        self.set_property(vec!["request.path"], Some(new_url.as_bytes()));
        println!("URL modified: {} -> {}", url, new_url);
        Action::Continue
    }

    fn on_http_response_headers(&mut self, _: usize, _: bool) -> Action {
        println!("On response headers");
        // The body is converted as text, so an encoded (e.g. gzip) body would
        // be corrupted: pass it through unchanged instead.
        if let Some(encoding) = self
            .get_http_response_header("Content-Encoding")
            .filter(|encoding| !encoding.trim().eq_ignore_ascii_case("identity"))
        {
            println!("Response is {} encoded, not converting", encoding);
            return Action::Continue;
        }
        if let Some(content_type) = self.get_http_response_header("Content-Type") {
            if content_type.starts_with("text/plain") || content_type.starts_with("text/markdown") {
                println!("Response is markdown, converting to HTML");
                self.set_http_response_header("Content-Length", None);
                self.set_http_response_header("Transfer-Encoding", Some("Chunked"));
                self.set_http_response_header("Content-Type", Some("text/html"));
                self.set_property(vec!["response.markdown"], Some(b"true"));
                println!("Response is markdown, converting to HTML");
            }
        }
        Action::Continue
    }

    fn on_http_response_body(&mut self, body_size: usize, end_of_stream: bool) -> Action {
        // only process markdown
        if None == self.get_property(vec!["response.markdown"]) {
            return Action::Continue;
        }

        if !end_of_stream {
            // wait for complete body
            return Action::Pause;
        }

        let Some(body_bytes) = self.get_http_response_body(0, body_size) else {
            return Action::Continue;
        };
        // Content-Type is already text/html, so never pass the original body
        // through: decode invalid UTF-8 lossily and sanitize it like the rest.
        let md = String::from_utf8_lossy(&body_bytes);

        let parser =
            Parser::new_ext(&md, Options::ENABLE_TABLES | Options::ENABLE_FOOTNOTES).map(sanitize);
        let mut html = String::new();
        html.push_str("<!DOCTYPE html><html><body>");
        pulldown_cmark::html::push_html(&mut html, parser);
        html.push_str("</body></html>");

        let body = html.as_bytes();
        self.set_http_response_body(0, body_size, body);
        println!("Converted");

        Action::Continue
    }
}

/// Makes Markdown safe to serve as HTML on this app's origin: raw HTML in the
/// document is shown as text, and links and images may only point to http(s),
/// mailto or relative URLs. Without this, a document containing `<script>` or
/// `[x](javascript:...)` runs script for anyone who opens the rendered page.
fn sanitize(event: Event<'_>) -> Event<'_> {
    match event {
        Event::Html(html) | Event::InlineHtml(html) => Event::Text(html),
        Event::Start(Tag::Link {
            link_type,
            dest_url,
            title,
            id,
        }) => Event::Start(Tag::Link {
            link_type,
            dest_url: safe_url(dest_url),
            title,
            id,
        }),
        Event::Start(Tag::Image {
            link_type,
            dest_url,
            title,
            id,
        }) => Event::Start(Tag::Image {
            link_type,
            dest_url: safe_url(dest_url),
            title,
            id,
        }),
        other => other,
    }
}

/// Keeps relative URLs and http, https and mailto ones; anything else becomes `#`.
fn safe_url(url: CowStr<'_>) -> CowStr<'_> {
    // A URL has a scheme only if a `:` comes before any `/`, `?` or `#`.
    let Some(colon) = url.find(':') else {
        return url;
    };
    if url[..colon].contains(['/', '?', '#']) {
        return url;
    }
    // Browsers ignore whitespace and control characters inside the scheme
    // ("java\tscript:"), so drop them before comparing.
    let scheme: String = url[..colon]
        .chars()
        .filter(|c| !c.is_whitespace() && !c.is_control())
        .collect::<String>()
        .to_ascii_lowercase();
    match scheme.as_str() {
        "http" | "https" | "mailto" => url,
        _ => CowStr::Borrowed("#"),
    }
}
```

### FILE: examples/cdn/md2html/Cargo.toml

```toml
[workspace]

[package]
name = "md2html"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]

[dependencies]
proxy-wasm = "0.2.6"
pulldown-cmark = "0.11"
```

### FILE: examples/cdn/md2html/README.md

```
[← Back to examples](../../README.md)

# Markdown to HTML (CDN)

Converts Markdown documents returned by the origin server to HTML using the proxy-wasm ABI.

## Configuration

- Environment variable: `BASE` — (optional) URL prefix to prepend to the request path

## How it works

Uses three CDN triggers:

1. **on_request_headers** — asks the origin for an uncompressed body (`Accept-Encoding: identity`) and optionally prepends `BASE` to the request path
2. **on_response_headers** — detects `text/plain` or `text/markdown` responses and sets `Content-Type` to `text/html`; a response with a `Content-Encoding` other than `identity` (e.g. gzip) is passed through unchanged
3. **on_response_body** — parses the Markdown body and converts it to HTML using pulldown-cmark

## Safety

The rendered page is served from the CDN resource's origin, so the Markdown is treated as untrusted:

- Raw HTML in the document (`<script>`, `<img onerror=…>`, …) is shown as escaped text, not passed through.
- Link and image URLs may only be `http`, `https`, `mailto` or relative; any other scheme (`javascript:`, `data:`, …) is replaced with `#`.
```
