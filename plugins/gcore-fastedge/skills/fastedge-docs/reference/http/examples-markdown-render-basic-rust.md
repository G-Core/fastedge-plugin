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
capabilities: [outbound-fetch, env-vars, content-transformation, redirect-following, markdown-rendering]
---

# HTTP Example: Markdown Render (Rust, Basic)

Fetches a Markdown file from a configurable origin URL and renders it as an HTML page. Demonstrates outbound HTTP requests, origin-restricted redirect following, body transformation, Markdown sanitization, and environment variable configuration.

Handler type: `#[fastedge::http]` (synchronous, `wasm32-wasip1`). For new apps, prefer the async `#[wstd::http_server]` handler.

---

## Environment Variables

| Variable | Required | Type   | Description |
|----------|----------|--------|-------------|
| `BASE`   | Yes      | String | Origin base URL. Request path is appended: `BASE + path`. Trailing slash is stripped automatically. Must be a valid URL (parsed at request time). |
| `HEAD`   | No       | String | Raw HTML string injected inside `<head>...</head>` (e.g. a `<link>` stylesheet tag). Inserted as-is — it comes from app configuration, not from the fetched document. Omit to skip `<head>` entirely. |

---

## Request Handling

### Method Guard

Only `GET` and `HEAD` are accepted.

- Any other method → `405 METHOD_NOT_ALLOWED`, `Allow: GET, HEAD` header, body: `This method is not allowed\n`

### Path Validation

- Empty path or `/` → `400 BAD_REQUEST`, body: `Missing file path\n`

### Env Var Validation

- `BASE` not set → `500 INTERNAL_SERVER_ERROR`, body: `Misconfigured app\n`
- `BASE` set but not a valid URL (fails `Url::parse`) → `500 INTERNAL_SERVER_ERROR`, body: `Misconfigured app\n`

---

## Core Flow

1. Read `BASE` env var; strip trailing `/` via `base.trim_end_matches('/')`.
2. Parse `BASE` as `url::Url`; extract `.origin()` as `allowed_origin` for redirect validation. If parsing fails → `500 Misconfigured app\n`.
3. Validate request path is non-empty and not `/`.
4. Construct outbound `GET` request: `BASE + path`, `User-Agent: fastedge`.
5. Call `request(sub_req, &allowed_origin)` → `request_inner(req, allowed_origin, 0)`.
6. Follow redirects up to `MAX_REDIRECTS = 5` hops via `request_inner(req, allowed_origin, depth)`.
7. Decode response body as UTF-8 via `String::from_utf8(rsp.body().to_vec())`; failure → `500`.
8. Parse Markdown with `Parser::new_ext(md.as_str(), Options::ENABLE_TABLES | Options::ENABLE_FOOTNOTES)`.
9. Apply `.map(sanitize)` over parser events to escape raw HTML and drop unsafe link schemes.
10. Render HTML with `pulldown_cmark::html::push_html(&mut html, parser)`.
11. Wrap in `<!DOCTYPE html><html><body>...</body></html>`; optionally inject `HEAD` env var into `<head>`.
12. Return `200 OK`, `Content-Type: text/html`.

---

## APIs Used

### `fastedge::send_request`

```rust
fastedge::send_request(req: Request<Body>) -> Result<Response<Body>, fastedge::Error>
```

Makes an outbound HTTP request. Errors are mapped to `StatusCode`:

| `fastedge::Error` variant      | Mapped `StatusCode`         |
|-------------------------------|------------------------------|
| `UnsupportedMethod(_)`        | `405 METHOD_NOT_ALLOWED`     |
| `BindgenHttpError(_)`         | `500 INTERNAL_SERVER_ERROR`  |
| `HttpError(_)`                | `500 INTERNAL_SERVER_ERROR`  |
| `InvalidBody`                 | `400 BAD_REQUEST`            |
| `InvalidStatusCode(_)`        | `400 BAD_REQUEST`            |

### `pulldown_cmark::Parser::new_ext`

```rust
Parser::new_ext(text: &str, options: Options) -> Parser<'_>
```

Parses Markdown with extensions. Options used:

- `Options::ENABLE_TABLES` — GFM-style tables
- `Options::ENABLE_FOOTNOTES` — footnote syntax

The returned iterator is mapped through `sanitize` before rendering.

### `pulldown_cmark::html::push_html`

```rust
pulldown_cmark::html::push_html(s: &mut String, iter: impl Iterator<Item = Event<'_>>)
```

Renders parsed Markdown events into an HTML string appended to `s`. Receives the sanitized iterator, not the raw parser output.

### `std::env::var`

```rust
std::env::var(key: &str) -> Result<String, VarError>
```

Reads environment variables at request time. `BASE` is required; `HEAD` is optional via `.ok()`.

### `url::Url::parse`

```rust
url::Url::parse(input: &str) -> Result<Url, ParseError>
```

Used to parse and validate `BASE` at request start, extract its `Origin`, and resolve relative `Location` headers on redirect responses.

### `url::Url::join`

```rust
Url::join(&self, input: &str) -> Result<Url, ParseError>
```

Resolves a potentially relative `Location` header value against the URL of the most recently fetched request. Handles both absolute and relative redirect targets.

### `url::Url::origin` / `url::Origin`

```rust
Url::origin(&self) -> Origin
```

Extracts the origin (scheme + host + port) of a URL. Used to enforce that redirects stay within `BASE`'s origin. Cross-origin redirects are rejected with `502 BAD_GATEWAY`.

---

## Redirect Handling

Internal `request_inner(req, allowed_origin, depth)` follows redirects recursively.

**Accepted redirect status codes:**
- `301 MOVED_PERMANENTLY`
- `302 FOUND`
- `303 SEE_OTHER`
- `307 TEMPORARY_REDIRECT`
- `308 PERMANENT_REDIRECT`

**Limit:** `MAX_REDIRECTS = 5`. After 5 hops, the current redirect response status is returned as an error (forwarded as empty-body response to the client).

**On redirect:**
1. Read `Location` header.
2. Resolve as potentially relative URL against the current request URL via `Url::parse(&current_url).and_then(|u| u.join(location))`. Failure → `500`.
3. Check `new_url.origin() == *allowed_origin`. If the redirect targets a different origin (different scheme, host, or port) → `502 BAD_GATEWAY`. The refused origin is logged to stdout (ASCII-serialized, no path or credentials).
4. Issue new `GET` request to the new URL with empty body and `depth + 1`.

If `Location` is missing or unparseable → `500 INTERNAL_SERVER_ERROR`.

Non-200, non-redirect upstream responses are returned as `Err(status)` and forwarded to the client as empty-body responses.

---

## Markdown Sanitization

The `sanitize(event: Event<'_>) -> Event<'_>` function is applied via `.map(sanitize)` over parser events before rendering. This prevents XSS from untrusted Markdown content, since the rendered page is served from the app's own origin.

**Rules:**
- `Event::Html` and `Event::InlineHtml` — raw HTML passthrough is converted to `Event::Text` (displayed as escaped text, not rendered as HTML).
- `Tag::Link { dest_url, .. }` — `dest_url` is passed through `safe_url`.
- `Tag::Image { dest_url, .. }` — `dest_url` is passed through `safe_url`.
- All other events pass through unchanged.

### `safe_url` logic

```rust
fn safe_url(url: CowStr<'_>) -> CowStr<'_>
```

Keeps relative URLs and `http`, `https`, `mailto` schemes. Any other scheme is replaced with `#`.

**Scheme detection:** A URL has a scheme if `:` appears before any `/`, `?`, or `#`. Before comparison, the scheme is lowercased and all whitespace and control characters are removed (prevents bypasses like `java\tscript:`).

**Allowed schemes:** `http`, `https`, `mailto`.

**Blocked schemes (examples):** `javascript`, `data`, `vbscript`, and anything else not in the allowlist → replaced with `CowStr::Borrowed("#")`.

---

## Response Behavior

| Condition | Status | Body / Headers |
|-----------|--------|----------------|
| `BASE` not set | 500 | `Misconfigured app\n` |
| `BASE` not a valid URL | 500 | `Misconfigured app\n` |
| Non-GET/HEAD method | 405 | `This method is not allowed\n`; `Allow: GET, HEAD` |
| Path empty or `/` | 400 | `Missing file path\n` |
| Outbound request error | Mapped status | Empty body |
| Upstream non-200 response | Upstream status | Empty body |
| Redirect to different origin | 502 | Empty body |
| More than 5 redirects | Last redirect status | Empty body |
| Body not valid UTF-8 | 500 | Empty body |
| Normal request | 200 | Full HTML page; `Content-Type: text/html` |

---

## HTML Output Structure

Without `HEAD` env var:
```html
<!DOCTYPE html><html><body><!-- rendered markdown --></body></html>
```

With `HEAD` env var set to e.g. `<link rel="stylesheet" href="...">`:
```html
<!DOCTYPE html><html><head><link rel="stylesheet" href="..."></head><body><!-- rendered markdown --></body></html>
```

---

## Dependencies (`Cargo.toml`)

| Crate           | Version | Purpose |
|-----------------|---------|---------|
| `fastedge`      | `0.5`   | Runtime handler macro, `send_request`, HTTP types |
| `pulldown-cmark`| `0.11`  | Markdown parsing and HTML rendering |
| `mime`          | `0.3`   | `mime::TEXT_HTML` constant for `Content-Type` |
| `url`           | `2.5`   | Redirect `Location` URL parsing, relative resolution, and origin enforcement |

Crate type: `cdylib` (required for WASM output).

Build target: `wasm32-wasip1`.

---

## Gotchas

- `base.trim_end_matches('/')` prevents a double-slash when concatenating `BASE` with the path (e.g. `https://example.com/` + `/README.md` → `https://example.com//README.md` without trim).
- `BASE` must be a valid URL — it is now parsed at request start. Invalid `BASE` → `500 Misconfigured app\n`.
- Path must be non-empty and not `/` — the app has no index/directory listing behavior.
- `String::from_utf8(rsp.body().to_vec())` fails on binary responses (e.g. images) — returns `500`. Ensure `BASE` points to a text/Markdown origin.
- Redirect following is implemented manually; `fastedge::send_request` does not auto-follow redirects.
- Redirects are restricted to `BASE`'s origin (same scheme, host, and port). Cross-origin redirects are rejected with `502`, not silently followed.
- `Location` headers may be relative. The app resolves them against the current request URL using `Url::join` before origin-checking.
- After `MAX_REDIRECTS = 5` hops, the last redirect response status is forwarded as an error (not an infinite loop).
- `HEAD` env var content is injected as raw HTML — no escaping or validation. Only inject trusted configuration values, not user-supplied content.
- The `sanitize` function protects against XSS from the fetched Markdown document. Without it, raw `<script>` tags or `javascript:` links in the Markdown would execute in the user's browser.
- `safe_url` strips whitespace and control characters from the scheme before comparing, preventing obfuscation bypasses like `java\tscript:alert(1)`.
- `request_inner` returns `Ok(rsp)` only for `200 OK`; all other non-redirect status codes are returned as `Err(status)` and forwarded as empty-body responses.

---

## See Also

- fastedge-sdk-rust HTTP examples overview
- platform-overview (FastEdge runtime, env var model)
- sdk-reference-rust (full API surface for `fastedge` crate)
- host-services-rust (`fastedge::send_request` host service details)
- best-practices (outbound fetch patterns, error handling)
