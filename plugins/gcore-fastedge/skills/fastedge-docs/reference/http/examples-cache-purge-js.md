<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-17
-->

# Cache Purge — Bulk Invalidation (JavaScript)

Bulk cache invalidation using `Cache.purge` and `Cache.purgePrefix`. Both operations remove large sets of keys at once without requiring knowledge of individual key names.

## Import

```js
import { Cache } from 'fastedge::cache';
```

## API Reference

### `Cache.purgePrefix(prefix)`

Deletes all cache keys owned by this application that begin with `prefix`.

| Parameter | Type   | Required | Description                                |
|-----------|--------|----------|--------------------------------------------|
| `prefix`  | string | yes      | Key prefix to match; empty string matches all keys |

**Returns**: `Promise<number>` — the count of keys deleted.

**Scope**: Only keys belonging to this application are affected. Cannot reach another application's cache entries.

---

### `Cache.purge()`

Deletes every cache key owned by this application and tears down the application's key index entirely.

**Parameters**: none

**Returns**: `Promise<number>` — the count of keys deleted.

**Scope**: Only keys belonging to this application are affected. Cannot reach another application's cache entries.

---

## Three-Step Sequence

The canonical usage pattern seeds keys across two namespaces, then invalidates them in stages:

```sh
# 1. Populate the cache with keys across two namespaces (user: and product:)
GET /?action=seed
# → { "action": "seed", "seeded": 5 }

# 2. Invalidate only the user: keys (leaves product: keys intact)
GET /?action=purge-prefix&prefix=user:
# → { "action": "purge-prefix", "prefix": "user:", "purged": 3 }

# 3. Wipe all remaining keys
GET /?action=purge
# → { "action": "purge", "purged": 2 }
```

## Code Pattern

```js
import { Cache } from 'fastedge::cache';

async function eventHandler(event) {
  const url = new URL(event.request.url);
  const action = url.searchParams.get('action');

  switch (action) {
    case 'seed': {
      await Promise.all(
        entries.map(({ key, value }) =>
          Cache.set(key, value, { ttl: 300 }),
        ),
      );
      return Response.json({ action, seeded: entries.length });
    }

    case 'purge-prefix': {
      const prefix = url.searchParams.get('prefix') ?? '';
      const purged = await Cache.purgePrefix(prefix);
      return Response.json({ action, prefix, purged });
    }

    case 'purge': {
      const purged = await Cache.purge();
      return Response.json({ action, purged });
    }
  }
}

addEventListener('fetch', (event) => {
  event.respondWith(eventHandler(event));
});
```

## Common Patterns

| Use case | Method |
|----------|--------|
| Invalidate a namespace after a content change | `Cache.purgePrefix('namespace:')` |
| Wipe the cache on deploy or config change | `Cache.purge()` |
| Log deleted count for monitoring and audit | `const purged = await Cache.purge(); log(purged)` |
| Selective invalidation leaving other namespaces intact | `Cache.purgePrefix('user:')` — `product:` keys remain |

## Constraints and Gotchas

- **Application scope**: Both `purge` and `purgePrefix` affect only the current application's keys. They cannot reach another application's cache entries.
- **POP-local consistency**: The cache is strongly consistent within a POP but not replicated between POPs. Purging in one data center does not clear cached values in other data centers. For globally replicated key/value storage, use `fastedge::kv`.
- **Single-key operations**: When the key name is known, prefer single-key operations (`set`, `get`, `exists`, `delete`). Those are covered by the cache-basic and cache examples — refer to those references rather than using bulk purge for single-key invalidation.
- **Empty prefix**: Passing an empty string to `purgePrefix` matches all keys (equivalent behavior to `purge`).
- **Return value**: Both methods resolve with the number of keys deleted; use this value for monitoring, audit logging, or conditional logic.

## Build

```json
{
  "scripts": {
    "build": "fastedge-build src/index.js dist/cache-purge.wasm"
  },
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0"
  }
}
```

## See Also

- cache-basic — single-key operations: `set`, `get`, `exists`, `delete`
- cache — atomic counters, `getOrSet`, and rate-limiting patterns
- fastedge::kv — globally replicated key/value storage (cross-POP)
- examples-cache-js — JavaScript cache example with advanced patterns
