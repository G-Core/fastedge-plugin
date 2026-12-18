Now I have the structure. Let me produce the document.

<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-18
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

Feature blueprint for bulk cache invalidation. Provides two operations — `Cache.purgePrefix` (delete all keys sharing a namespace prefix) and `Cache.purge` (delete every key owned by this application) — without requiring knowledge of individual key names.

## When to Use

- Invalidating an entire namespace of cached entries at once (e.g. all `user:` keys after a user data update)
- Wiping the entire application cache on a deployment, config change, or scheduled flush
- Any scenario where enumerating individual keys to delete them is impractical or impossible

## Cache Purge API Reference

### Import

```javascript
import { Cache } from 'fastedge::cache';
```

### Methods

#### `Cache.purgePrefix(prefix: string): Promise<number>`

Deletes all keys owned by this application that begin with `prefix`. Only keys belonging to this application are affected — another application's keys with the same prefix are not reachable. Returns the count of keys deleted. Resolves to `0` if no keys match.

#### `Cache.purge(): Promise<number>`

Deletes every key owned by this application and tears down the application's key index entirely. Only keys belonging to this application are affected. Returns the count of keys deleted. Resolves to `0` if the application has no cached keys.

### Cache Semantics

- **Application-scoped** — `purge` and `purgePrefix` operate only on the calling application's key index. Keys from other applications are never accessible or removable.
- **POP-local** — the cache (and therefore purge operations) is local to a single data center. Purging at one POP does not affect cached entries at other POPs.
- Both methods resolve with the number of keys deleted, which is suitable for monitoring and audit logging.
- Cache errors (e.g. invalid arguments) throw synchronously. Host errors arrive as Promise rejections. Both must be caught in the event handler.

---

## Complete Router (Compiles as Single Working App)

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

**Curl examples:**
```bash
# Seed keys across user: and product: namespaces
curl "https://<app-url>/?action=seed"

# Purge only user: keys
curl "https://<app-url>/?action=purge-prefix&prefix=user:"

# Purge all remaining keys
curl "https://<app-url>/?action=purge"
```

**Error handling:** `eventHandler` is an `async` function, so a synchronous `throw` inside it (e.g. from the `default` branch, or from Cache validation before the first `await`) becomes a rejection of the returned Promise. The top-level `try/catch` turns both kinds of failure — synchronous throws and host-level Promise rejections — into a single JSON 500 response. Both are caught by this handler.

---

## Build Notes

**package.json**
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

No `.fastedge/build-config.js` is present in this example. The build command is explicit — do not substitute `fastedge-build -c`.

---

## See Also

- fastedge-sdk-js SDK reference (Cache module API, including `Cache.set`, `Cache.get`, `Cache.incr`)
- cache-ts blueprint (Cache patterns — rate limiting, proxy, memoisation)
- http-base skeleton (base event listener and fetch handler structure)
- platform-overview (POP-local vs. global state trade-offs)
- best-practices (key naming conventions, TTL selection, error handling)
