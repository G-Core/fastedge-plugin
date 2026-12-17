Now I have enough context. I'll generate the reference document:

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
languages: [typescript]
capabilities: [database, sql, postgres, drizzle]
base_skeleton: http-base
source_example: FastEdge-sdk-js/examples/db-sql
---

# Feature Blueprint: db-sql

Query a host-bound PostgreSQL database from a FastEdge TypeScript HTTP app, using Drizzle ORM over the `fastedge::db/sql` host module. The app never sees a connection string — it only knows a binding name that the host resolves to the database.

## When to Use

Use this blueprint when the user wants to read from or write to a PostgreSQL database from a FastEdge TypeScript app. Applies both to users who want an ORM (Drizzle) and those who want to use the raw `SqlDatabase` API directly. The host-managed binding means no credentials are embedded in the WASM binary.

## Dependencies to Add

```json
{
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0",
    "drizzle-orm": "~0.44.7"
  }
}
```

Build script: `fastedge-build -c` (the `-c` flag reads `.fastedge/build-config.js`).

## Files to Create

### src/db.ts

Drizzle `pg-proxy` driver backed by `SqlDatabase`. The connection is resolved by the host from the binding name; the app never sees credentials.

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

Drizzle table definition. Must be kept in sync with the `CREATE TABLE` in `src/setup.ts`.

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

Creates the example table and inserts sample rows using `SqlDatabase.batch` (single transaction). Statements are idempotent — safe to call multiple times.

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

**Replace with:**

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

### Imports

```typescript
import { SqlDatabase, SqlError, type SqlValue } from 'fastedge::db/sql';
```

`fastedge::db/sql` is a **host-provided module**. It is NOT an npm package. It is available at runtime in the FastEdge WASM environment only.

### SqlDatabase.open(name: string): SqlDatabase

Opens the database bound to the app under the given binding name. The host resolves the name to the actual connection; the app never sees the connection string or credentials.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Binding name configured in the Gcore portal or API for this app |

Returns: `SqlDatabase` instance.

### SqlDatabase instance methods

#### query\<T\>(sql: string, params: unknown[], options?: QueryOptions): Promise\<QueryResult\<T\>\>

Executes a parameterized SQL statement.

| Parameter | Type | Description |
|-----------|------|-------------|
| `sql` | `string` | SQL statement with positional placeholders (`$1`, `$2`, ...) — PostgreSQL placeholder style |
| `params` | `unknown[]` | Positional parameter values |
| `options` | `QueryOptions` (optional) | `{ rowMode: 'object' \| 'array' }` — controls row shape in the result |

- `rowMode: 'object'` — rows returned as objects keyed by column name
- `rowMode: 'array'` — rows returned as arrays of values; `columns` array is populated with column metadata (each entry has `typeName` for the PostgreSQL type name)

Returns: `Promise<QueryResult<T>>` where `QueryResult` has:
- `rows: T[]` — result rows
- `columns` — column metadata array (populated when `rowMode: 'array'`)

#### batch(statements: { sql: string; params?: unknown[] }[]): Promise\<void\>

Executes multiple SQL statements in a single transaction. Used for setup/migration-style workloads where all statements must succeed or all roll back.

| Parameter | Type | Description |
|-----------|------|-------------|
| `statements` | `{ sql: string; params?: unknown[] }[]` | Ordered list of statements to execute in one transaction |

Returns: `Promise<void>`.

**Important:** `db.transaction()` (the Drizzle ORM method) is **not supported**. Use `SqlDatabase.batch` for multi-statement transactions.

### SqlValue type

`SqlValue` is the union type for values returned from the host in `rowMode: 'array'`. The SDK automatically parses `json` and `jsonb` column values into JavaScript values. When these parsed values are passed back to Drizzle (which also parses string cells), re-encode them with `JSON.stringify` to avoid double-parse corruption (see `src/db.ts` for the pattern).

### SqlError class

```typescript
import { SqlError } from 'fastedge::db/sql';
```

Thrown (or set as the `cause` of a Drizzle-wrapped error) when the database returns an error.

| Property | Type | Description |
|----------|------|-------------|
| `message` | `string` | Human-readable error description |
| `code` | `string` | PostgreSQL SQLSTATE code (e.g. `42P01` for `undefined_table`) |

**Error unwrapping pattern:** Drizzle wraps driver errors — the `SqlError` is on `error.cause`, not on the error itself:

```typescript
const cause = (error as { cause?: unknown }).cause ?? error;
if (cause instanceof SqlError) {
  // cause.message, cause.code (SQLSTATE)
}
```

### Query parameter placeholders

Parameterized queries use **PostgreSQL positional placeholders**: `$1`, `$2`, etc. This matches the `pg-proxy` protocol used by Drizzle's driver adapter.

## Route Contract (example app)

| Method | Path | Behaviour |
|--------|------|-----------|
| `POST` | `/setup` | Runs `SqlDatabase.batch` to create the table and insert sample rows. Returns `{ ok: true }`. Any other method returns 405 with `Allow: POST`. |
| `GET` | `/?id=<n>` | Returns the single row with `id = n` as JSON, or 404 `{ error: 'not found' }` |
| `GET` | `/` (no `id`) | Returns all rows ordered by `id` as a JSON array |

All `SqlError` conditions return 500 with `{ error: string, code: string }` (the SQLSTATE). Other errors return 500 with `{ error: string }`.

## Build Notes

- **Build command:** `fastedge-build -c` — the `-c` flag reads `.fastedge/build-config.js`.
- **Entry point:** `src/index.ts`; **output:** `dist/db-sql.wasm`.
- **Database binding required:** Before the app can serve any database request, a PostgreSQL database must be provisioned in the Gcore portal and bound to the app under the binding name `main`. The app will fail at runtime if the binding does not exist.
- **`/setup` route in production:** The `/setup` route is included as a convenience in the example. It is safe to call repeatedly (all statements are idempotent), but in a real application this kind of schema migration belongs behind authentication or in separate developer tooling — not exposed as an unauthenticated HTTP endpoint.
- **Transactions:** `db.transaction()` (Drizzle ORM API) is not supported. Use `SqlDatabase.batch` for multi-statement atomic operations.
- **`fastedge::db/sql` is not an npm package.** Do not attempt to install it. It is provided by the FastEdge host runtime.
- **`tsconfig.json`** uses `"moduleResolution": "Bundler"` and `"target": "ES2023"`. Do not change to `"Node"` resolution or older ES targets.
- **`drizzle-orm` version:** pin to `~0.44.7` as specified — patch updates only.
- **JSON/JSONB double-parse:** When using `rowMode: 'array'`, the SDK pre-parses `json`/`jsonb` columns. The `openDb` adapter in `src/db.ts` re-encodes these as `JSON.stringify(cell)` before returning to Drizzle, preventing Drizzle's own parser from corrupting the values.

## See Also

- fastedge::db/sql host module reference (SqlDatabase, SqlError, SqlValue)
- drizzle-orm pg-proxy adapter documentation
- http-base skeleton (base event listener, FetchEvent, Response patterns)
- FastEdge deploy skill (building WASM, binding a database to an app, configuring the binding name)
- fastedge-test reference (writing tests for database-backed handlers)
