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

# Cache Purge — TypeScript/JavaScript

Feature blueprint for bulk cache invalidation using `Cache.purge()` and `Cache.purgePrefix()`. Provides a ready-to-deploy HTTP app that seeds keys across two namespaces and exposes endpoints to selectively or fully invalidate them.

## When to Use

- Invalidating many cached entries at once without knowing every individual key
- Clearing a logical namespace of keys (e.g. all `user:*` entries) while leaving others intact
- Wiping the entire application cache in one operation (e.g. on a full content refresh or deployment)
- Any scenario where individual `Cache.delete(key)` calls would be impractical due to unknown or large key sets

## Cache Purge API Reference

### Import

```typescript
import { Cache } from 'fastedge::cache';
```

### Methods

#### `Cache.purgePrefix(prefix: string): Promise<number>`

Deletes all cache keys belonging to this application that begin with `prefix`. Only keys owned by this application are affected — entries from other applications are never touched. Returns the number of keys deleted. If no keys match the prefix, resolves with `0`.

**Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `prefix` | `string` | yes | Key prefix to match. All keys starting with this string are deleted. |

**Returns**: `Promise<number>` — count of keys deleted.

---

#### `Cache.purge(): Promise<number>`

Deletes every cache key owned by this application and tears down the application's key index entirely. Only keys belonging to this application are affected. Returns the number of keys deleted. If the cache is already empty, resolves with `0`.

**Returns**: `Promise<number>` — count of keys deleted.

---

### Cache Semantics

- **Application-scoped**: Both `purge` and `purgePrefix` operate on this application's own key index only. They cannot read or delete another application's cache entries.
- **POP-local**: The cache is specific to the Point of Presence (POP) handling the request. Purging at one data center does not affect keys stored at other POPs. All purge operations are local to the POP that executes the request.
- **Bulk invalidation**: Both operations are designed for mass deletion. Use them in preference to looping over individual `Cache.delete(key)` calls when the full set of keys is unknown or large.
- **Return value**: The count of deleted keys is useful for monitoring, audit logging, and verifying that the purge reached the expected number of entries.

---

## Blueprint Code

```typescript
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

async function eventHandler(event: FetchEvent): Promise<Response> {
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
  } catch (error: unknown) {
    // Cache validation errors throw synchronously (before the first await).
    // Because eventHandler is async, synchronous throws become rejected Promises,
    // which the runtime catches via the Promise returned to event.respondWith.
    // The top-level try/catch here captures both kinds of failure — synchronous
    // validation throws and host-level Promise rejections — in one place.
    return Response.json({ error: (error as Error).message }, { status: 500 });
  }
}

addEventListener('fetch', (event: FetchEvent) => {
  event.respondWith(eventHandler(event));
});
```

---

## URL Contract

| Query string | Operation |
|---|---|
| `?action=seed` | Writes 5 entries across `user:` and `product:` namespaces with TTL 300s |
| `?action=purge-prefix&prefix=user:` | Deletes all keys starting with `user:` |
| `?action=purge-prefix&prefix=product:` | Deletes all keys starting with `product:` |
| `?action=purge` | Deletes every key owned by this application |

**Recommended test sequence:**

1. `GET /?action=seed` — populate keys
2. `GET /?action=purge-prefix&prefix=user:` — remove only the `user:*` keys (expect `purged: 3`)
3. `GET /?action=purge` — wipe remaining `product:*` keys (expect `purged: 2`)

---

## Error Handling

The handler is an `async` function. Any synchronous throw inside it (e.g. a `Cache.*` validation error from wrong argument types or conflicting `WriteOptions` fields) is converted by the async machinery into a rejected Promise. The top-level `try/catch` wrapping the entire handler body catches both:

| Error category | Delivery mechanism | Example |
|----------------|-------------------|---------|
| Validation errors | Thrown synchronously → becomes a rejection of the returned Promise | Conflicting `WriteOptions` fields, bad argument types |
| Host errors | Arrive as Promise rejections (caught by `await` inside `try/catch`) | POP-level access denied, internal store error |

Both categories produce `{ "error": "<message>" }` with HTTP 500. A synchronous throw inside an `async` function is fully catchable by `.catch()` on the returned Promise — the `try/catch` here simply centralises that handling.

---

## Build Notes

**package.json**
```json
{
  "name": "fastedge-example-cache-purge",
  "type": "module",
  "scripts": {
    "build": "fastedge-build -c"
  },
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0"
  }
}
```

**tsconfig.json**
```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "skipLibCheck": true,
    "noEmit": true,
    "lib": ["ES2023"],
    "types": ["@gcoredev/fastedge-sdk-js"]
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

Build command: `fastedge-build -c`

SDK version constraint: `@gcoredev/fastedge-sdk-js ^2.8.0`

---

## See Also

- fastedge::cache SDK reference — full Cache module API including `get`, `set`, `incr`, `expire`, `getOrSet`, `delete`, `exists`
- cache-basic-ts blueprint — single-key CRUD operations (`get`, `set`, `exists`, `delete`)
- cache-ts blueprint — advanced cache patterns (rate limiting, origin-cache proxy, JSON memoisation)
- http-base skeleton — base event listener and fetch handler structure
- platform-overview — POP-local vs. global state trade-offs
- best-practices — key naming conventions, TTL selection, error handling
