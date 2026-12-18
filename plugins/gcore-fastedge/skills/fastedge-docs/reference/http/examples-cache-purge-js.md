<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-18
-->

# FastEdge Cache Purge — JavaScript Examples

**Module**: `fastedge::cache`
**Import**: `import { Cache } from 'fastedge::cache';`
**SDK**: `@gcoredev/fastedge-sdk-js` `^2.8.0`
**App type**: HTTP
**Language**: TypeScript / JavaScript

---

## Overview

`Cache.purge` and `Cache.purgePrefix` perform bulk cache invalidation — removing large sets of keys at once without needing to enumerate every key name individually. Both operate on the calling application's own key index; they cannot reach another application's cache entries.

Use these operations when:
- Invalidating a namespace of keys after a content change (`purgePrefix`)
- Wiping the entire cache on deploy or configuration change (`purge`)
- Logging the number of evicted keys for monitoring and audit

---

## API Reference

### `Cache.purgePrefix(prefix)`

```ts
Cache.purgePrefix(prefix: string): Promise<number>
```

Deletes all keys owned by this application that begin with `prefix`. Only keys belonging to the calling application are affected.

**Parameters**:
- `prefix` — string prefix to match against; all keys beginning with this value are deleted

**Returns**: `Promise<number>` — the count of keys deleted

**Use for**: namespace invalidation (e.g., invalidate all `user:` keys after a user update without touching `product:` keys).

---

### `Cache.purge()`

```ts
Cache.purge(): Promise<number>
```

Deletes every key owned by this application and tears down the application's key index entirely.

**Parameters**: none

**Returns**: `Promise<number>` — the count of keys deleted

**Use for**: full cache wipe on deploy, configuration change, or data migration.

---

## Patterns

### Pattern 1 — Seed keys across two namespaces

Populate the cache with keys in separate namespaces before demonstrating selective purge.

```js
import { Cache } from 'fastedge::cache';

const SEED_ENTRIES = [
  { key: 'user:1', value: 'Alice' },
  { key: 'user:2', value: 'Bob' },
  { key: 'user:3', value: 'Carol' },
  { key: 'product:1', value: 'Widget' },
  { key: 'product:2', value: 'Gadget' },
];

const SEED_TTL = 300; // 5 minutes

async function seed() {
  await Promise.all(
    SEED_ENTRIES.map(({ key, value }) =>
      Cache.set(key, value, { ttl: SEED_TTL }),
    ),
  );
  return Response.json({ action: 'seed', seeded: SEED_ENTRIES.length });
}
// Response: { "action": "seed", "seeded": 5 }
```

---

### Pattern 2 — Invalidate a namespace with `purgePrefix`

Remove only keys that begin with `user:` while leaving `product:` keys intact.

```js
import { Cache } from 'fastedge::cache';

async function purgeNamespace(prefix) {
  // Only keys belonging to this application that begin with prefix are deleted.
  const purged = await Cache.purgePrefix(prefix);
  return Response.json({ action: 'purge-prefix', prefix, purged });
}
// GET /?action=purge-prefix&prefix=user:
// Response: { "action": "purge-prefix", "prefix": "user:", "purged": 3 }
```

**When to use**: After a content change that affects one namespace (e.g., user profile update) — avoid invalidating unrelated keys.

---

### Pattern 3 — Full cache wipe with `purge`

Wipe all remaining keys after selective invalidation, or as a deploy-time reset.

```js
import { Cache } from 'fastedge::cache';

async function purgeAll() {
  // Removes every key owned by this application; tears down the key index.
  const purged = await Cache.purge();
  return Response.json({ action: 'purge', purged });
}
// GET /?action=purge
// Response: { "action": "purge", "purged": 2 }
```

**Three-step sequence** (seed → purge-prefix → purge):

```
GET /?action=seed
→ { "action": "seed", "seeded": 5 }

GET /?action=purge-prefix&prefix=user:
→ { "action": "purge-prefix", "prefix": "user:", "purged": 3 }

GET /?action=purge
→ { "action": "purge", "purged": 2 }
```

**When to use**: On deploy, full configuration change, or data migration where all cached state is stale.

---

## Gotchas and Constraints

| Constraint | Detail |
|---|---|
| Application-scoped only | Both operations affect **only this application's keys**. They cannot reach another application's cache entries. |
| POP-local consistency | The cache is strongly consistent within a POP but not replicated between POPs. Purging in one data center does not clear cached values in another. |
| Globally-replicated storage | For globally replicated key-value storage that spans POPs, use `fastedge::kv` instead of `fastedge::cache`. |
| Return value is key count | Both operations resolve with the number of keys deleted. Use this for monitoring and audit logging. |
| Single-key operations | `Cache.purge` and `Cache.purgePrefix` are for bulk invalidation. When the key name is known, use the single-key operations (`set`, `get`, `exists`, `delete`) covered in the cache-basic and cache examples. |

---

## Error Handling

Wrap all `Cache.*` call sites in a single `try/catch`:

```js
try {
  // Cache operations
} catch (error) {
  return Response.json({ error: error.message }, { status: 500 });
}
```

Both synchronous validation errors and async host-level rejections are caught by the same handler.

---

## See Also

- cache examples (JavaScript) — atomic counters, `getOrSet`, rate-limiting patterns, single-key `set`/`get`/`exists`/`delete`
- cache-basic examples (JavaScript) — simple single-key read/write operations
- fastedge::kv reference — globally-replicated key-value storage that spans POPs
- platform-overview — POP topology, consistency model, request lifecycle
- best-practices — error handling patterns, response construction
