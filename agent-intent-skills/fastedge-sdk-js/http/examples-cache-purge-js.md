# Synthesis Instructions: examples-cache-purge-js.md

> For shared output format, sections, extraction rules, and exclusions see [_docs-pattern-http.md](./_docs-pattern-http.md)

## Target file
`plugins/gcore-fastedge/skills/fastedge-docs/reference/http/examples-cache-purge-js.md`

## Example-specific extraction hints
- API focus: `import { Cache } from "fastedge::cache"` — static methods only
  - `Cache.purgePrefix(prefix)` — delete all keys beginning with `prefix`; resolves with the count deleted
  - `Cache.purge()` — delete every key owned by this application; resolves with the count deleted
- Every code snippet must be self-contained: declare `SEED_ENTRIES` (and `SEED_TTL`) as the example does before using them; do not introduce names such as `entries` that the example does not define
- Show the three-step sequence from the example's README with its responses: `seed` (populate keys in two namespaces), `purge-prefix` (remove only `user:` keys), `purge` (wipe what remains)
- Common patterns: invalidate a namespace after a content change (`purgePrefix`), wipe the cache on deploy or config change (`purge`), log the returned count for monitoring and audit
- Gotchas:
  - Both operations affect **only this application's keys**; they cannot reach another application's entries
  - The cache is **POP-local**: purging in one data center does not clear other POPs; for globally replicated storage use `fastedge::kv`
  - Use the single-key operations (`set`, `get`, `exists`, `delete`) when the key is known; the cache-basic and cache examples cover them, so point to those references instead of repeating them
