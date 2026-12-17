<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-17
-->

# Cache Purge — Bulk Invalidation (JS)

Bulk cache invalidation using `Cache.purge` and `Cache.purgePrefix`. Both operations remove large sets of keys at once without requiring knowledge of individual key names.

## Import

```js
import { Cache } from 'fastedge::cache';
```

## API Reference

### `Cache.purgePrefix(prefix)`

Deletes all keys belonging to this application that begin with `prefix`.

| Parameter | Type   | Description                             |
| --------- | ------ | --------------------------------------- |
| `prefix`  | string | Key prefix to match; empty string matches all keys |

**Returns:** `Promise<number>` — count of keys deleted.

**Scope:** Affects only keys owned by this application. Cannot reach another application's cache entries.

---

### `Cache.purge()`

Deletes every key owned by this application and tears down the application's key index entirely.

**Parameters:** none

**Returns:** `Promise<number>` — count of keys deleted.

**Scope:** Affects only keys owned by this application. Cannot reach another application's cache entries.

---

## Three-Step Sequence

The canonical usage pattern seeds keys across two namespaces, selectively purges one namespace by prefix, then wipes what remains.

```js
const SEED_ENTRIES = [
  { key: 'user:1', value: 'Alice' },
  { key: 'user:2', value: 'Bob' },
  { key: 'user:3', value: 'Carol' },
  { key: 'product:1', value: 'Widget' },
  { key: 'product:2', value: 'Gadget' },
];

const SEED_TTL = 300; // seconds
```

**Step 1 — Seed (`GET /?action=seed`)**

```js
await Promise.all(
  SEED_ENTRIES.map(({ key, value }) =>
    Cache.set(key, value, { ttl: SEED_TTL }),
  ),
);
// Response: { "action": "seed", "seeded": 5 }
```

**Step 2 — Purge prefix (`GET /?action=purge-prefix&prefix=user:`)**

```js
const prefix = url.searchParams.get('prefix') ?? '';
const purged = await Cache.purgePrefix(prefix);
// Response: { "action": "purge-prefix", "prefix": "user:", "purged": 3 }
// product:1 and product:2 are still cached.
```

**Step 3 — Full purge (`GET /?action=purge`)**

```js
const purged = await Cache.purge();
// Response: { "action": "purge", "purged": 2 }
```

---

## Common Patterns

**Invalidate a namespace after a content change**

```js
const purged = await Cache.purgePrefix('user:');
console.log(`Invalidated ${purged} user entries`);
```

**Wipe the cache on deploy or config change**

```js
const purged = await Cache.purge();
console.log(`Cache cleared: ${purged} keys removed`);
```

**Log the returned count for monitoring and audit**

```js
const purged = await Cache.purgePrefix(prefix);
return Response.json({ prefix, purged }); // structured for downstream logging
```

---

## Full Handler Example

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

- **Application scope only.** Both `purge` and `purgePrefix` are scoped to this application's key index. They cannot access or delete keys belonging to another application.
- **POP-local consistency.** The cache is strongly consistent within a single POP but is not replicated between POPs. Purging in one data center does not clear cached values in other data centers.
- **Global replication.** For globally replicated key/value storage, use `fastedge::kv` instead of `fastedge::cache`.
- **Single-key operations.** When the specific key is known, use `Cache.set`, `Cache.get`, `Cache.exists`, and `Cache.delete` instead of a bulk purge. See the cache-basic and cache references for those operations.

---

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

---

## See Also

- cache-basic reference — single-key operations: `set`, `get`, `exists`, `delete`
- cache reference — atomic counters, `getOrSet`, and rate-limiting patterns
- fastedge::kv reference — globally replicated key/value storage
- platform-overview reference — POP topology and consistency model
