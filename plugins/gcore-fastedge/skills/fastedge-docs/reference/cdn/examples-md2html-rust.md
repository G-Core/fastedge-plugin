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
capabilities: [response-body-transform, request-path-rewrite, content-type-detection, cross-hook-state, html-sanitization]
---

# CDN Example: Markdown to HTML (Rust)

Converts Markdown documents returned by the origin server to HTML. Uses three CDN hook phases: request headers, response headers, and response body. Sanitizes rendered HTML to prevent XSS from untrusted Markdown content.

## Overview

| Property | Value |
|---|---|
| Example | `examples/cdn/md2html` |
| Crate type | `cdylib` |
| Dependencies | `proxy-wasm = "0.2.6"`, `pulldown-cmark = "0.11"` |
| Edition | 2024 |

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `BASE` | Optional | URL prefix prepended to the incoming request path. Trailing slashes are trimmed before concatenation. If absent, path is not modified and a log line is emitted. |

## Hook Implementations

### `on_http_request_headers`

**Purpose**: Request identity encoding from origin; optionally rewrite request path.

**Steps**:
1. Sets `Accept-Encoding` header to `Some("identity")` to ask the origin for an uncompressed body. The origin may still return a compressed body; `on_http_response_headers` checks for this and skips conversion if encoding is non-identity.
2. Reads `BASE` from environment via `env::var("BASE")`. If absent, logs and returns `Action::Continue` with no path change.
3. Reads `request.path` via `self.get_property(vec!["request.path"])`. If missing (should not occur), defaults to `"/"`.
4. Constructs new path: `format!("{}{}", base.trim_end_matches('/'), url)`.
5. Writes new path via `self.set_property(vec!["request.path"], Some(new_url.as_bytes()))`.
6. Returns `Action::Continue`.

**Error handling**: If `request.path` bytes cannot be decoded as UTF-8, sends `400 Bad Request` via `self.send_http_response(400, vec![], None)` and returns `Action::Pause`.

**Key API calls**:
```rust
self.set_http_request_header("Accept-Encoding", Some("identity"));
self.get_property(vec!["request.path"]) -> Option<Vec<u8>>
self.set_property(vec!["request.path"], Some(new_url.as_bytes()));
self.send_http_response(BAD_REQUEST, vec![], None);
```

---

### `on_http_response_headers`

**Purpose**: Skip conversion for encoded bodies; detect Markdown content type; configure headers for chunked HTML output; set cross-hook processing flag.

**Steps**:
1. Reads `Content-Encoding` response header via `self.get_http_response_header("Content-Encoding")`. If present and not `"identity"` (case-insensitive, whitespace-trimmed), logs and returns `Action::Continue` immediately — the encoded body is passed through unchanged to avoid corruption.
2. Reads `Content-Type` response header via `self.get_http_response_header("Content-Type")`.
3. Checks if value starts with `"text/plain"` or `"text/markdown"`. Both trigger Markdown conversion. Detection uses `starts_with`, so parameters (e.g. `text/plain; charset=utf-8`) are also matched.
4. If matched:
   - Removes `Content-Length` by setting to `None` (required before body replacement to avoid length mismatch).
   - Sets `Transfer-Encoding` to `"Chunked"`.
   - Sets `Content-Type` to `"text/html"`.
   - Sets cross-hook flag: `self.set_property(vec!["response.markdown"], Some(b"true"))`.
5. Returns `Action::Continue` unconditionally.

**Key API calls**:
```rust
self.get_http_response_header("Content-Encoding") -> Option<String>
self.get_http_response_header("Content-Type") -> Option<String>
self.set_http_response_header("Content-Length", None);
self.set_http_response_header("Transfer-Encoding", Some("Chunked"));
self.set_http_response_header("Content-Type", Some("text/html"));
self.set_property(vec!["response.markdown"], Some(b"true"));
```

---

### `on_http_response_body`

**Purpose**: Buffer the full response body, parse Markdown, sanitize output, and replace with rendered HTML.

**Steps**:
1. Checks cross-hook flag: `self.get_property(vec!["response.markdown"])`. If `None`, returns `Action::Continue` immediately (non-Markdown response; no transformation).
2. If `end_of_stream` is false, returns `Action::Pause` to buffer additional chunks.
3. Retrieves full body: `self.get_http_response_body(0, body_size)`. If `None`, returns `Action::Continue`.
4. Decodes bytes to `Cow<str>` via `String::from_utf8_lossy(&body_bytes)`. Invalid UTF-8 sequences are replaced with the Unicode replacement character — the body is never passed through raw.
5. Parses Markdown using `pulldown_cmark::Parser::new_ext` with `Options::ENABLE_TABLES | Options::ENABLE_FOOTNOTES`, then maps each event through `sanitize` to prevent XSS.
6. Renders HTML into a `String`, wrapping output with `<!DOCTYPE html><html><body>` and `</body></html>`.
7. Writes back via `self.set_http_response_body(0, body_size, body)`.
8. Returns `Action::Continue`.

**Key API calls**:
```rust
self.get_property(vec!["response.markdown"]) -> Option<Vec<u8>>
self.get_http_response_body(0, body_size) -> Option<Vec<u8>>
self.set_http_response_body(0, body_size, body);
```

**Pulldown-cmark usage**:
```rust
let parser =
    Parser::new_ext(&md, Options::ENABLE_TABLES | Options::ENABLE_FOOTNOTES).map(sanitize);
let mut html = String::new();
html.push_str("<!DOCTYPE html><html><body>");
pulldown_cmark::html::push_html(&mut html, parser);
html.push_str("</body></html>");
```

Note: `pulldown-cmark` implements CommonMark. GFM extensions (tables, footnotes) must be explicitly enabled via `Options` bitflags. Extensions not listed in `Options` are not parsed.

---

## Sanitization

The rendered HTML is served from the CDN resource's origin, so Markdown content is treated as untrusted. Two functions enforce safety:

### `sanitize(event: Event<'_>) -> Event<'_>`

Applied to every `pulldown-cmark` event via `.map(sanitize)` on the parser iterator. Rules:

| Event | Transformation |
|---|---|
| `Event::Html(html)` | Converted to `Event::Text(html)` — raw HTML tags are shown as escaped text |
| `Event::InlineHtml(html)` | Converted to `Event::Text(html)` — same as above |
| `Event::Start(Tag::Link { dest_url, .. })` | `dest_url` passed through `safe_url` |
| `Event::Start(Tag::Image { dest_url, .. })` | `dest_url` passed through `safe_url` |
| All other events | Passed through unchanged |

### `safe_url(url: CowStr<'_>) -> CowStr<'_>`

Validates URL scheme. Rules:
1. If no `:` found before any `/`, `?`, or `#`, the URL is relative — returned unchanged.
2. Extracts scheme (characters before `:`), strips whitespace and control characters, lowercases.
3. Allowed schemes: `"http"`, `"https"`, `"mailto"` — returned unchanged.
4. Any other scheme (e.g. `javascript:`, `data:`) — replaced with `CowStr::Borrowed("#")`.

**Whitespace and control character stripping**: Browsers may ignore whitespace and control characters inside a scheme (e.g. `"java\tscript:"`). `safe_url` filters these before comparing to prevent bypass.

---

## Cross-Hook State

| Property key | Set in | Read in | Value |
|---|---|---|---|
| `response.markdown` | `on_http_response_headers` | `on_http_response_body` | `b"true"` — signals body hook to apply transformation |

State is passed via `set_property` / `get_property` on the per-request context. Presence of the key (not its value) is the signal; absence means skip.

---

## Struct Layout

```
proxy_wasm::main! {
    set_root_context -> HttpBodyRoot (RootContext)
        create_http_context -> HttpBody (HttpContext)
            on_http_request_headers
            on_http_response_headers
            on_http_response_body
}
```

`HttpBodyRoot` implements `RootContext` and returns `ContextType::HttpContext`.  
`HttpBody` implements `HttpContext` and holds no state (state crosses hooks via properties).

Helper functions `sanitize` and `safe_url` are free functions, not methods on `HttpBody`.

---

## Cargo.toml

```toml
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

---

## Gotchas and Constraints

| Gotcha | Detail |
|---|---|
| `Accept-Encoding: identity` | Sets header to `Some("identity")` to request an uncompressed body. The origin may still return a compressed response; `on_http_response_headers` detects this via `Content-Encoding` and skips conversion rather than corrupting the body. |
| Encoded response passthrough | If `Content-Encoding` is present and not `identity` (case-insensitive), `on_http_response_headers` returns immediately without setting the cross-hook flag. The body hook skips transformation for these responses. |
| `Content-Length` removal | Must be set to `None` before body replacement. If left in place, length mismatch corrupts the response. |
| UTF-8 decode | `String::from_utf8_lossy` replaces invalid bytes with `U+FFFD` rather than failing. Because `Content-Type` is already `text/html`, the original body is never passed through — lossy decode ensures something is always sanitized and rendered. |
| `end_of_stream` buffering | `Action::Pause` is returned for every partial chunk until the stream ends. Transformation only runs once `end_of_stream == true`. |
| `pulldown-cmark` options | Tables and footnotes are not enabled by default. Must pass `Options::ENABLE_TABLES \| Options::ENABLE_FOOTNOTES` explicitly. |
| XSS via raw HTML | `<script>`, `<img onerror=…>` and similar tags in the Markdown source are converted to escaped text by `sanitize`. Without this, `pulldown-cmark` passes raw HTML events through to the output unchanged. |
| XSS via unsafe URLs | `javascript:`, `data:` and other non-allowlisted schemes in link and image `href`/`src` are replaced with `#` by `safe_url`. Scheme detection strips whitespace and control characters before comparison to handle obfuscated variants. |
| `BASE` trailing slash | `base.trim_end_matches('/')` prevents double slashes when `BASE` ends with `/`. |
| Content-type detection | Both `text/plain` and `text/markdown` trigger conversion. Detection uses `starts_with`, so parameters (e.g. `text/plain; charset=utf-8`) are also matched. |

---

## See Also

- CDN app type overview: see platform-overview reference
- proxy-wasm HttpContext trait: see sdk-reference-rust reference
- Other CDN examples: see the cdn examples references
- HOST services available in CDN hooks: see host-services-rust reference
