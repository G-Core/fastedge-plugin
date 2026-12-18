Now I have enough context to generate the document. Here it is:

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
languages: [typescript]
capabilities: [database, sql, postgres, drizzle]
base_skeleton: http-base
source_example: FastEdge-sdk-js/examples/db-sql
---

# Feature: SQL Database (HTTP TypeScript)

## When to Use

Use this blueprint when the user wants to read or write a PostgreSQL database from a FastEdge TypeScript app, with or without an ORM. This example uses Drizzle ORM over the `fastedge::db/sql` host module. The app never sees connection details — only the binding name that the host resolves to the provisioned database.

## Dependencies to Add

```json
{
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0",
    "drizzle-orm": "~0.44.7"
  }
}
```

`fastedge::db/sql` is a host-provided module. It is NOT an npm package. Do not install it via npm.

## Files to Create

### src/db.ts

```typescript
import { drizzle } from 'drizzle-orm/pg-proxy';
import { SqlDatabase, type SqlValue } from 'fastedge::db/sql';

/**
 * Drizzle over the database bound to the app as `name`. The connection string stays with the
 * host; the app only knows the binding name.
 *
 * pg-proxy calls this once per query. `method === 'all'` wants rows as arrays (Drizzle maps the
 * columns), otherwise rows as objects.
 */
export function openDb(name: string) {
  const sqlDb = SqlDatabase.open(name);
  return drizzle(async (sql, params, method) => {
    if (method !== 'all') {
      const result = await sqlDb.query(sql, params, { rowMode: 'object' });
      return { rows: result.rows };
    }
    const { rows, columns } = await sqlDb.query<SqlValue[]>(sql, params, { rowMode: 'array' });
    // The SDK already parses json/jsonb cells; Drizzle parses string cells again, which would turn
    // a JSON string such as "123" into a number. Re-encode those so Drizzle's parse restores them.
    const isJson = columns.map((c) => c.typeName === 'json' || c.typeName === 'jsonb');
    return {
      rows: rows.map((row) =>
        row.map((cell, i) => (isJson[i] && typeof cell === 'string' ? JSON.stringify(cell) : cell)),
      ),
    };
  });
}
```

### src/schema.ts

```typescript
import { sql } from 'drizzle-orm';
import { bigint, jsonb, pgTable, text, timestamp } from 'drizzle-orm/pg-core';

// Same table as the Rust example's schema.sql. Gives Drizzle its query types; keep it in step with
// the CREATE TABLE in setup.ts.
export const users = pgTable('example_users', {
  id: bigint('id', { mode: 'number' }).primaryKey(),
  email: text('email').notNull().unique(),
  nickname: text('nickname'),
  created: timestamp('created', { withTimezone: true, mode: 'string' }).notNull().defaultNow(), // UTC text
  meta: jsonb('meta')
    .$type<{ plan: string }>()
    .notNull()
    .default(sql`'{}'::jsonb`),
});

export type User = typeof users.$inferSelect;
```

### src/setup.ts

```typescript
import { SqlDatabase } from 'fastedge::db/sql';

// Creates the example table and sample rows. Fixed statements, safe to run again; the same rows
// as the Rust example's schema.sql. `batch` runs them in one transaction.
const statements = [
  {
    sql: `CREATE TABLE IF NOT EXISTS example_users (
      id bigint PRIMARY KEY NOT NULL,
      email text NOT NULL UNIQUE,
      nickname text,
      created timestamp with time zone DEFAULT now() NOT NULL,
      meta jsonb DEFAULT '{}'::jsonb NOT NULL
    )`,
  },
  {
    sql: `INSERT INTO example_users (id, email, nickname, meta) VALUES
      (1, 'ann@example.com', NULL, '{"plan": "pro"}'),
      (2, 'bob@example.com', 'bobby', '{"plan": "free"}')
    ON CONFLICT (id) DO NOTHING`,
  },
];

export async function setup(name: string): Promise<void> {
  await SqlDatabase.open(name).batch(statements);
}
```

### .fastedge/build-config.js

```javascript
const config = {
  type: 'http',
  tsConfigPath: './tsconfig.json',
  entryPoint: 'src/index.ts',
  wasmOutput: 'dist/db-sql.wasm',
};

const serverConfig = {
  type: 'http',
};

export { config, serverConfig };
```

### tsconfig.json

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

## Files to Modify

### src/index.ts

**Replace handler body with:**

```typescript
import { eq } from 'drizzle-orm';
import { SqlError } from 'fastedge::db/sql';

import { openDb } from './db';
import { users } from './schema';
import { setup } from './setup';

async function app(event: FetchEvent): Promise<Response> {
  const url = new URL(event.request.url);
  const idParam = url.searchParams.get('id');
  const id = idParam === null ? null : Number.parseInt(idParam, 10);

  try {
    if (url.pathname === '/setup') {
      if (event.request.method !== 'POST') {
        return Response.json(
          { error: 'use POST /setup' },
          { status: 405, headers: { allow: 'POST' } },
        );
      }
      await setup('main');
      return Response.json({ ok: true });
    }

    // "main" is the binding name; the host resolves it to the app's database.
    const db = openDb('main');

    if (id !== null) {
      const [user] = await db.select().from(users).where(eq(users.id, id));
      return user ? Response.json(user) : Response.json({ error: 'not found' }, { status: 404 });
    }
    return Response.json(await db.select().from(users).orderBy(users.id));
  } catch (error) {
    // Drizzle wraps driver errors; the SqlError is the cause.
    const cause = (error as { cause?: unknown }).cause ?? error;
    if (cause instanceof SqlError) {
      // e.g. 42P01 (undefined_table): migrations not applied yet
      return Response.json({ error: cause.message, code: cause.code }, { status: 500 });
    }
    return Response.json({ error: String(error) }, { status: 500 });
  }
}

addEventListener('fetch', (event: FetchEvent) => {
  event.respondWith(app(event));
});
```

## Database API Reference

### Import

```typescript
import { SqlDatabase, SqlError, type SqlValue } from 'fastedge::db/sql';
```

`fastedge::db/sql` is a host-provided module. It is NOT an npm package. It is available at runtime in the FastEdge WASM environment only. The app never sees connection details — only the binding name.

### SqlDatabase.open(name: string): SqlDatabase

Opens the database bound to the app under `name`. The binding name is configured in the Gcore portal or API when the app is created; the app only uses the name, never the connection string.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Binding name of the database (e.g. `"main"`) |

Returns: `SqlDatabase` instance.

### SqlDatabase Instance Methods

#### query\<T\>(sql: string, params: unknown[], options?: QueryOptions): Promise\<QueryResult\<T\>\>

Executes a parameterized SQL query.

| Parameter | Type | Description |
|-----------|------|-------------|
| `sql` | `string` | SQL statement with positional placeholders (`$1`, `$2`, ...) |
| `params` | `unknown[]` | Positional parameter values |
| `options` | `QueryOptions` (optional) | `{ rowMode: 'object' \| 'array' }` |

- `rowMode: 'object'` — rows returned as objects keyed by column name
- `rowMode: 'array'` — rows returned as arrays of values; result also includes `columns` metadata

Returns: `Promise<QueryResult<T>>` where `QueryResult` contains:
- `rows: T[]` — result rows
- `columns` (when `rowMode: 'array'`) — array of column descriptors including `typeName` (e.g. `'json'`, `'jsonb'`, `'text'`)

**Parameter placeholders:** PostgreSQL-style positional placeholders (`$1`, `$2`, ...).

#### batch(statements: { sql: string; params?: unknown[] }[]): Promise\<void\>

Executes multiple SQL statements in a single transaction. All statements succeed or all are rolled back.

| Parameter | Type | Description |
|-----------|------|-------------|
| `statements` | `{ sql: string; params?: unknown[] }[]` | Ordered list of SQL statements with optional parameters |

Returns: `Promise<void>`.

**Note:** `db.transaction()` from Drizzle is NOT supported. Use `SqlDatabase.batch()` for transactional multi-statement execution.

### SqlError

Thrown (or set as `error.cause`) when the database returns an error.

| Property | Type | Description |
|----------|------|-------------|
| `message` | `string` | Human-readable error message |
| `code` | `string` | SQLSTATE code (e.g. `'42P01'` for `undefined_table`) |

Drizzle wraps driver errors — the `SqlError` is surfaced on `error.cause`, not `error` directly. Unwrap with:

```typescript
const cause = (error as { cause?: unknown }).cause ?? error;
if (cause instanceof SqlError) {
  // cause.code is the SQLSTATE
}
```

### SqlValue

Type alias for values that may appear in a database row when using `rowMode: 'array'`. The SDK automatically parses `json`/`jsonb` cells — do not double-parse them. When passing Drizzle results through, re-encode already-parsed JSON strings with `JSON.stringify` so Drizzle's parser can restore them correctly.

## Route Reference (Example App)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/setup` | Creates the `example_users` table and inserts sample rows using `SqlDatabase.batch`. Returns `405` for non-POST methods. |
| `GET` | `/?id=<n>` | Returns the user with the given numeric ID. Returns `404` if not found. |
| `GET` | `/` | Returns all users ordered by ID. |

Error responses: `{ "error": string, "code"?: string }` with HTTP 500.

## Build Notes

- Build command: `fastedge-build -c` (the `-c` flag loads `.fastedge/build-config.js`).
- `build-config.js` sets `entryPoint: "src/index.ts"` and `wasmOutput: "dist/db-sql.wasm"`.
- The app requires a **Database binding** named `main` to be provisioned and attached in the Gcore portal or API before it will work. Without the binding, all database calls will fail at runtime.
- `fastedge::db/sql` is a host-provided module — do not install it via npm.
- `db.transaction()` from Drizzle is NOT supported. Use `SqlDatabase.batch()` for multi-statement transactions.
- The `POST /setup` route is intentionally unprotected in this example — it is safe to run repeatedly (uses `CREATE TABLE IF NOT EXISTS` and `ON CONFLICT DO NOTHING`). In a real application, schema setup belongs behind authentication or in a developer-controlled migration tool, not an open HTTP endpoint.
- `tsconfig.json` uses `"moduleResolution": "Bundler"` and `"target": "ES2023"`. Do not use `"moduleResolution": "Node"` or older ES targets with this SDK version.
- Drizzle's `pg-proxy` adapter is used to bridge Drizzle's query builder to `SqlDatabase.query`. The adapter is called once per query; `method === 'all'` signals that rows should be returned as arrays (Drizzle handles column mapping). JSON/JSONB cells require re-encoding to prevent double-parse by Drizzle.

## See Also

- fastedge-sdk-js SDK reference (TypeScript HTTP apps)
- http-base blueprint (base skeleton for HTTP TypeScript apps)
- Platform overview (binding names, app provisioning)
- kv-store blueprint (host-provided KV Store module pattern)
