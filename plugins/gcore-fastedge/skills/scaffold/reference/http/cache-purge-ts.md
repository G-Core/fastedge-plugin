Now I have enough context to generate the document. Here is the output:

<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-17
-->

---
type: feature
app_type: http
languages: [typescript, javascript]
capabilities: [cache, cache-purge, invalidation]
base_skeleton: http-base
source_example: FastEdge-sdk-js/examples/cache-purge
---

# Cache Purge — Bulk Invalidation (TypeScript/JavaScript)

Feature blueprint for bulk cache invalidation using `Cache.purge` and `Cache.purgePrefix`. Provides two operations to delete large sets of keys at once without enumerating them individually. Demonstrates a three-action `?action=` router: seed keys across two namespaces, invalidate by prefix, and wipe all keys.

## When to Use

- Invalidating a namespace of related keys at once (e.g. all `user:*` entries after a data migration)
- Wiping the entire application cache on a configuration change or deployment
- Any pattern where the set of keys to remove is known by prefix rather than by exact key
- Testing or observability workflows that need a clean-slate cache state between runs

**Not appropriate when** only one or a small number of specific keys need removing — use `Cache.delete` for that case.

## Cache Purge API Reference

### Import

```javascript
import { Cache } from 'fastedge::cache';
```

---

### `Cache.purgePrefix(prefix)`

Deletes all cache keys belonging to this application that begin with `prefix`.

**Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `prefix` | `string` | yes | Key prefix to match. All keys stored by this application whose names start with this string are removed. |

**Returns**: `Promise<number>` — the count of keys deleted. Useful for monitoring and audit logging.

**Constraints:**
- Affects only keys owned by this application. Keys belonging to other FastEdge applications are never touched.
- The cache is POP-local: purging at one data center does not affect keys stored at other POPs.
- An empty string prefix (`""`) matches all keys, equivalent in effect to `Cache.purge()`.

---

### `Cache.purge()`

Deletes every cache key owned by this application and tears down the application's key index entirely.

**Parameters**: none

**Returns**: `Promise<number>` — the count of keys deleted.

**Constraints:**
- Affects only this application's keys. Cannot access or remove keys of another application.
- The cache is POP-local: the purge applies only to the POP that handles the request. Other POPs retain their own cached entries.
- After `Cache.purge()` completes, the application's key index is fully removed. Subsequent reads return `null`; new writes reinitialise the index.

---

## Blueprint Code (Compiles as Single Working App)

```javascript
import { Cache } from 'fastedge::cache';

// Keys seeded by the `seed` action, grouped by namespace prefix.
const SEED_ENTRIES = [
  { key: 'user:1', value: 'Alice' },
  { key: 'user:2', value: 'Bob' },
  { key: 'user:3', value: 'Carol' },
  { key: 'product:1', value: 'Widget' },
  { key: 'product:2', value: 'Gadget' },
];

const SEED_TTL = 300; // 5 minutes — long enough to observe purge behaviour

async function eventHandler(event) {
  try {
    const url = new URL(event.request.url);
    const action = url.searchParams.get('action');

    switch (action) {
      case 'seed': {
        // Write a set of keys across two namespaces (user: and product:) so
        // that the purge-prefix action has something to selectively remove.
        await Promise.all(
          SEED_ENTRIES.map(({ key, value }) =>
            Cache.set(key, value, { ttl: SEED_TTL }),
          ),
        );
        return Response.json({ action, seeded: SEED_ENTRIES.length });
      }

      case 'purge-prefix': {
        // Cache.purgePrefix removes all keys that begin with `prefix`.
        // Only keys belonging to this application are affected.
        // The return value is the count of keys deleted.
        const prefix = url.searchParams.get('prefix') ?? '';
        const purged = await Cache.purgePrefix(prefix);
        return Response.json({ action, prefix, purged });
      }

      case 'purge': {
        // Cache.purge removes every key owned by this application and
        // tears down the application's key index entirely.
        // The return value is the count of keys deleted.
        const purged = await Cache.purge();
        return Response.json({ action, purged });
      }

      default:
        throw new Error(
          `Unknown action: "${action}". Use one of: seed, purge-prefix, purge.`,
        );
    }
  } catch (error) {
    return Response.json({ error: error.message }, { status: 500 });
  }
}

addEventListener('fetch', (event) => {
  event.respondWith(eventHandler(event));
});
```

---

## URL Contract

| Query string | Cache operation | Response fields |
|---|---|---|
| `?action=seed` | `Cache.set` for each of 5 entries (3 `user:*`, 2 `product:*`) with TTL 300 s | `{ action, seeded: 5 }` |
| `?action=purge-prefix&prefix=user:` | `Cache.purgePrefix("user:")` — removes the 3 `user:*` keys | `{ action, prefix, purged: <count> }` |
| `?action=purge` | `Cache.purge()` — removes all remaining keys | `{ action, purged: <count> }` |

**Recommended test sequence:**
1. `GET /?action=seed` — populate both namespaces
2. `GET /?action=purge-prefix&prefix=user:` — confirm `purged: 3`
3. `GET /?action=purge` — confirm `purged: 2` (only `product:*` keys remain)

---

## Error Handling

The blueprint wraps the entire handler in a top-level `try/catch`. Both error categories are caught:

| Error category | Origin | Delivery mechanism |
|----------------|--------|--------------------|
| Validation errors | Wrong types, conflicting `WriteOptions` fields | Thrown **synchronously** |
| Host errors | Access denied, internal POP error | Arrive as **Promise rejections** (caught by `await` inside `try/catch`) |

Both categories produce a `{ error: string }` JSON response with HTTP 500.

The top-level `try/catch` is mandatory: `Cache.*` validation errors are thrown synchronously before the first `await`, so they cannot be caught by an outer `.catch()` on the returned Promise alone. This single handler catches both synchronous throws and async rejections.

---

## Cache Scope Constraints

- **Application-isolated**: `Cache.purge()` and `Cache.purgePrefix()` operate on this application's key index only. No other application's keys are reachable.
- **POP-local**: each FastEdge point of presence maintains its own independent cache. A purge request handled at POP-A removes keys at POP-A; POP-B retains its own entries unchanged. To purge at all POPs, requests must reach each POP (e.g. via a multi-region invocation pattern).
- **Return value semantics**: the integer returned by both operations is the count of keys deleted at the POP that handled the request. It reflects the state of that POP's index only.

---

## Build Notes

**package.json**

```json
{
  "name": "fastedge-example-cache-purge",
  "type": "module",
  "scripts": {
    "build": "fastedge-build src/index.js dist/cache-purge.wasm"
  },
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0"
  }
}
```

Build command: `fastedge-build src/index.js dist/cache-purge.wasm`

SDK version constraint: `@gcoredev/fastedge-sdk-js ^2.8.0`

**TypeScript usage**: Replace `src/index.js` with `src/index.ts`, add type annotations (`event: FetchEvent`), change the build command to `fastedge-build -c`, and add a standard `tsconfig.json` targeting `ES2023` with `types: ["@gcoredev/fastedge-sdk-js"]`. The runtime semantics are identical.

---

## See Also

- fastedge::cache full API reference — `Cache.set`, `Cache.get`, `Cache.delete`, `Cache.incr`, `Cache.getOrSet`, `CacheEntry` interface
- cache-basic-ts blueprint — single-key CRUD operations (`set`, `get`, `exists`, `delete`)
- cache-ts blueprint — advanced patterns (rate limiting, origin-cache proxy, JSON memoisation)
- http-base skeleton — base HTTP handler structure this feature extends
- platform-overview — POP-local vs. global state trade-offs
