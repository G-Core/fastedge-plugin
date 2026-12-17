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

# Feature Blueprint: Cache Bulk Invalidation (cache-purge)

## Purpose

Bulk-invalidate cached entries without knowing every individual key. Use when you need to remove an entire namespace (by prefix) or all keys owned by this application at once.

**When to use:** A user wants to invalidate many cached entries at once — a namespace by prefix, or everything — without iterating over each key individually.

---

## Import

```js
import { Cache } from 'fastedge::cache';
```

---

## API

### `Cache.purgePrefix(prefix)`

Deletes all keys owned by this application that begin with `prefix`.

| Parameter | Type   | Required | Description                        |
|-----------|--------|----------|------------------------------------|
| `prefix`  | string | yes      | Key prefix to match for deletion   |

**Returns:** `Promise<number>` — count of keys deleted.

**Scope:** Affects only keys belonging to this application. Keys from other applications are never affected.

**POP locality:** The cache is POP-local. Purging in one data center does not affect cached entries in other POPs.

---

### `Cache.purge()`

Deletes every key owned by this application and tears down the application's key index entirely.

**Parameters:** none

**Returns:** `Promise<number>` — count of keys deleted.

**Scope:** Affects only keys belonging to this application. Keys from other applications are never affected.

**POP locality:** The cache is POP-local. Purging in one data center does not affect cached entries in other POPs.

---

## Complete Working Example

### `src/index.js`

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

const SEED_TTL = 300; // 5 minutes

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

## Router

| Method | Path                               | Description                                           |
|--------|------------------------------------|-------------------------------------------------------|
| GET    | `/?action=seed`                    | Populate keys across `user:` and `product:` namespaces |
| GET    | `/?action=purge-prefix&prefix=...` | Delete all keys beginning with the given prefix       |
| GET    | `/?action=purge`                   | Delete every key owned by this application            |

**Query parameters:**

| Parameter | Used by action  | Description                             |
|-----------|-----------------|-----------------------------------------|
| `action`  | all             | One of: `seed`, `purge-prefix`, `purge` |
| `prefix`  | `purge-prefix`  | Key prefix to match; defaults to `""`  |

---

## Error Handling

The handler is an `async` function. This means:

- **Validation errors** thrown synchronously (e.g., invalid arguments before the first `await`) become rejections of the returned Promise.
- **Host errors** arrive as rejected Promises from `await` calls.

The top-level `try/catch` around the entire handler body catches both kinds of failure — synchronous throws and async rejections — and returns a unified JSON 500 response:

```js
return Response.json({ error: error.message }, { status: 500 });
```

This ensures callers always receive a well-formed JSON response regardless of where the error originates.

---

## Seed Data

The example seeds five entries across two namespace prefixes:

| Key         | Value    |
|-------------|----------|
| `user:1`    | `Alice`  |
| `user:2`    | `Bob`    |
| `user:3`    | `Carol`  |
| `product:1` | `Widget` |
| `product:2` | `Gadget` |

TTL: `300` seconds (5 minutes) — long enough to observe purge behaviour.

After seeding, `?action=purge-prefix&prefix=user:` removes the three `user:` keys; `?action=purge` removes all remaining keys.

---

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

No `.fastedge/build-config.js` is present in this example; do not substitute the `-c` flag form.

---

## Constraints

- Both `Cache.purge()` and `Cache.purgePrefix()` operate only on keys owned by the calling application. No cross-application invalidation is possible.
- Cache is POP-local. A purge call in one edge data center has no effect on entries cached in other POPs.
- The return value (number of keys deleted) is suitable for monitoring and audit logging.

---

## See Also

- Cache set/get/delete reference (basic Cache operations)
- fastedge::cache module reference
- FastEdge platform overview (POP architecture, cache scoping)
