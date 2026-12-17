<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-17
-->

# Cache Purge — Bulk Cache Invalidation (JS)

Bulk cache invalidation using `Cache.purge` and `Cache.purgePrefix`. Both operations remove large sets of keys at once without requiring knowledge of individual key names.

## Import

```js
import { Cache } from 'fastedge::cache';
```

## API Reference

### `Cache.purgePrefix(prefix)`

Deletes all cache keys belonging to this application that begin with `prefix`.

| Parameter | Type   | Required | Description                        |
|-----------|--------|----------|------------------------------------|
| `prefix`  | string | yes      | Key prefix to match for deletion   |

**Returns**: `Promise<number>` — count of keys deleted.

**Scope**: Only affects keys owned by this application. Cannot reach another application's cache entries.

---

### `Cache.purge()`

Deletes every cache key owned by this application and tears down the application's key index entirely.

**Parameters**: none

**Returns**: `Promise<number>` — count of keys deleted.

**Scope**: Only affects keys owned by this application. Cannot reach another application's cache entries.

---

## Three-Step Usage Pattern

The canonical sequence: seed keys, purge by prefix, then purge all remaining.

```js
import { Cache } from 'fastedge::cache';

const SEED_ENTRIES = [
  { key: 'user:1', value: 'Alice' },
  { key: 'user:2', value: 'Bob' },
  { key: 'user:3', value: 'Carol' },
  { key: 'product:1', value: 'Widget' },
  { key: 'product:2', value: 'Gadget' },
];

const SEED_TTL = 300; // seconds

// Step 1 — Populate keys across two namespaces
await Promise.all(
  SEED_ENTRIES.map(({ key, value }) =>
    Cache.set(key, value, { ttl: SEED_TTL }),
  ),
);
// → { action: 'seed', seeded: 5 }

// Step 2 — Invalidate only user: keys (product: keys remain)
const purgedPrefix = await Cache.purgePrefix('user:');
// → { action: 'purge-prefix', prefix: 'user:', purged: 3 }

// Step 3 — Wipe all remaining keys
const purgedAll = await Cache.purge();
// → { action: 'purge', purged: 2 }
```

---

## Common Patterns

### Invalidate a namespace after a content change

```js
// After updating all user records, invalidate the user: namespace
const purged = await Cache.purgePrefix('user:');
console.log(`Invalidated ${purged} user cache entries`);
```

### Wipe the cache on deploy or config change

```js
// On startup or config reload, clear all stale entries
const purged = await Cache.purge();
console.log(`Cache wiped: ${purged} entries removed`);
```

### Log the returned count for monitoring and audit

```js
const purged = await Cache.purgePrefix(prefix);
return Response.json({ action: 'purge-prefix', prefix, purged });
```

---

## Full Request-Dispatching Example

```js
import { Cache } from 'fastedge::cache';

const SEED_ENTRIES = [
  { key: 'user:1', value: 'Alice' },
  { key: 'user:2', value: 'Bob' },
  { key: 'user:3', value: 'Carol' },
  { key: 'product:1', value: 'Widget' },
  { key: 'product:2', value: 'Gadget' },
];

const SEED_TTL = 300;

async function eventHandler(event) {
  try {
    const url = new URL(event.request.url);
    const action = url.searchParams.get('action');

    switch (action) {
      case 'seed': {
        await Promise.all(
          SEED_ENTRIES.map(({ key, value }) =>
            Cache.set(key, value, { ttl: SEED_TTL }),
          ),
        );
        return Response.json({ action, seeded: SEED_ENTRIES.length });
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

## Constraints and Gotchas

- **Application-scoped only**: Both `purge` and `purgePrefix` are strictly scoped to the calling application's key index. They cannot read, modify, or delete another application's cache entries.
- **POP-local consistency**: The cache is strongly consistent within a single POP (Point of Presence) but is not replicated between POPs. Purging in one data center does not clear cached values in other data centers. For globally replicated key/value storage, use `fastedge::kv`.
- **Index teardown on full purge**: `Cache.purge()` does not merely empty keys — it tears down the application's key index entirely. The index is recreated on the next write.
- **Empty prefix behavior**: Passing an empty string `''` to `Cache.purgePrefix('')` matches all keys (every key begins with the empty string). This is effectively equivalent to `Cache.purge()`.
- **Return value**: Both methods resolve with the integer count of keys actually deleted, not a boolean. A return value of `0` indicates no matching keys existed at the time of the call.
- **Single-key operations**: When the specific key is known, prefer single-key operations (`set`, `get`, `exists`, `delete`) over bulk purge. See the cache-basic and cache references for those patterns.

---

## Build Configuration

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

---

## See Also

- cache-basic reference — single-key operations: `set`, `get`, `exists`, `delete`
- cache reference — atomic counters, `getOrSet`, and rate-limiting patterns
- fastedge::kv reference — globally replicated key/value storage across POPs
