# Synthesis Instructions: cache-purge-ts.md

> For shared output format, sections, extraction rules, and exclusions see [_scaffold-blueprint-http.md](./_scaffold-blueprint-http.md)

## Target file
`plugins/gcore-fastedge/skills/scaffold/reference/http/cache-purge-ts.md`

## Frontmatter
```yaml
type: feature
app_type: http
languages: [typescript, javascript]
capabilities: [cache, cache-purge, invalidation]
base_skeleton: http-base
source_example: FastEdge-sdk-js/examples/cache-purge
```

## Example-specific extraction hints
- Extract the two bulk operations: `import { Cache } from "fastedge::cache"`, `Cache.purgePrefix(prefix)` (delete keys starting with a prefix) and `Cache.purge()` (delete every key owned by this application); both resolve with the number of keys deleted
- Preserve the `?action=seed|purge-prefix|purge` router, with `prefix` from `?prefix=`, and the seed data across the `user:` and `product:` namespaces, so the blueprint compiles as a single working app the user can curl against
- Preserve the top-level `try/catch` in the handler — Cache validation errors throw synchronously, host errors arrive as rejections; both must be caught
- Call out that both operations affect only this application's keys, and that the cache is POP-local: purging in one data center does not affect other POPs
- Error Handling: the handler is an `async` function, so a synchronous throw inside it becomes a rejection of the returned Promise. Explain the top-level `try/catch` as turning both kinds of failure (validation errors thrown before the first `await`, host errors arriving as rejections) into one JSON 500. Do not claim a synchronous error cannot be caught by `.catch()` on the returned Promise
- If `.fastedge/build-config.js` exists, include it in Build Notes
- "When to Use" hint: user wants to invalidate many cached entries at once (a namespace by prefix, or everything) without knowing each key
- Keep `package.json` exactly as in the example, including `"build": "fastedge-build src/index.js dist/cache-purge.wasm"`; the example has no `.fastedge/build-config.js`, so do not switch to `fastedge-build -c`
- Describe `purge` and `purgePrefix` only as the example's README and comments do (delete every key, or keys with a prefix, owned by this application, and resolve with the count); do not describe how the host implements them
