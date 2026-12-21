<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-21
-->

---
type: feature
app_type: http
languages: [typescript, javascript]
capabilities: [cache, cache-purge, invalidation]
base_skeleton: http-base
source_example: FastEdge-sdk-js/examples/cache-purge
---

# Feature Blueprint: Cache Bulk Invalidation (cache-purge)

## Purpose

Invalidate large sets of cache keys at once — by prefix or entirely — without knowing every individual key. Use when a user wants to clear a namespace of entries (e.g., all `user:*` keys) or wipe the entire application cache in one operation.

## When to Use

- Invalidating many cached entries at once without knowing each key individually
- Clearing a logical namespace (e.g., all keys starting with `user:` or `product:`)
- Wiping the full application cache on a deployment or data reset event

## Import

```js
import { Cache } from 'fastedge::cache';
```

## API

### `Cache.purge()`

Deletes every key owned by this application and tears down the application's key index entirely.

- **Parameters**: none
- **Returns**: `Promise<number>` — count of keys deleted
- **Scope**: affects only this application's keys; cannot touch another application's cache entries
- **POP-locality**: the cache is POP-local; purging in one data center does not affect other POPs

### `Cache.purgePrefix(prefix)`

Deletes only keys that begin with `prefix`.

- **Parameters**: `prefix: string` — the key prefix to match
- **Returns**: `Promise<number>` — count of keys deleted
- **Scope**: affects only this application's keys; cannot touch another application's cache entries
- **POP-locality**: the cache is POP-local; purging in one data center does not affect other POPs

### `Cache.set(key, value, options)`

Used in the seed action to populate keys before demonstrating purge behaviour.

- **Parameters**:
  - `key: string`
  - `value: string`
  - `options.ttl: number` — time-to-live in seconds
- **Returns**: `Promise<void>`

## Request Router

The handler dispatches on the `?action=` query parameter:

| `action`          | Additional param   | Behaviour                                               |
|-------------------|--------------------|---------------------------------------------------------|
| `seed`            | —                  | Writes 5 keys across `user:` and `product:` namespaces  |
| `purge-prefix`    | `?prefix=<string>` | Calls `Cache.purgePrefix(prefix)`                       |
| `purge`           | —                  | Calls `Cache.purge()`                                   |
| _(anything else)_ | —                  | Throws; returns `{ error }` with status 500             |

### Seed Data

```js
const SEED_ENTRIES = [
  { key: 'user:1',    value: 'Alice'  },
  { key: 'user:2',    value: 'Bob'    },
  { key: 'user:3',    value: 'Carol'  },
  { key: 'product:1', value: 'Widget' },
  { key: 'product:2', value: 'Gadget' },
];

const SEED_TTL = 300; // seconds
```

## Complete Handler

```js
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

## Error Handling

The handler is an `async` function, so a synchronous `throw` inside it (e.g., from an unknown action) becomes a rejection of the returned Promise. The top-level `try/catch` converts both kinds of failure into a single JSON 500 response:

- **Validation errors** thrown synchronously before the first `await` (e.g., unknown action string) — caught by the `catch` block because the `async` wrapper turns them into rejections.
- **Host errors** arriving as Promise rejections from `Cache.*` calls — also caught by the same `catch` block.

Both are serialised as `{ error: error.message }` with HTTP status 500.

## Response Shape

```json
// seed
{ "action": "seed", "seeded": 5 }

// purge-prefix
{ "action": "purge-prefix", "prefix": "user:", "purged": 3 }

// purge
{ "action": "purge", "purged": 2 }

// error
{ "error": "<message>" }
```

The `purged` count is useful for monitoring and audit logging.

## Build Notes

### `package.json`

```json
{
  "name": "fastedge-example-cache-purge",
  "version": "1.0.0",
  "description": "FastEdge JS example: bulk cache invalidation with Cache.purge and Cache.purgePrefix",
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

No `.fastedge/build-config.js` is present in this example; do not switch to `fastedge-build -c`.

## Constraints

- Both `Cache.purge()` and `Cache.purgePrefix()` operate only on keys owned by this application; they cannot touch another application's cache entries.
- The cache is POP-local: a purge operation in one data center does not propagate to other POPs.
- The `purged` return value reflects the number of keys deleted at the time of the call.

## See Also

- cache-read-write reference (Cache.get / Cache.set / Cache.delete basics)
- http-base skeleton (base handler structure, addEventListener pattern)
- fastedge-sdk-js SDK reference (full Cache API surface)
- platform-overview reference (POP-local caching model)
