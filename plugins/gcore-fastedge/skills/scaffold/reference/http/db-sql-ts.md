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

# Feature Blueprint: SQL Database (TypeScript)

## When to Use

Use this blueprint when the user wants to read from or write to a PostgreSQL database from a FastEdge TypeScript HTTP app, with or without an ORM. This example uses Drizzle ORM over the `fastedge::db/sql` host service.

---

## Capability Summary

- Query a bound PostgreSQL database using `SqlDatabase` from `fastedge::db/sql`
- Use Drizzle ORM (`drizzle-orm`) via the `pg-proxy` driver adapter
- Handle SQL errors via `SqlError` (SQLSTATE code available)
- Run multiple statements in a single transaction using `SqlDatabase.batch`

---

## Database API

### Import

```ts
import { SqlDatabase, SqlError } from 'fastedge::db/sql';
import type { SqlValue } from 'fastedge::db/sql';
```

### `SqlDatabase.open(name: string): SqlDatabase`

Opens the database bound to the app under the given binding name. The binding name (e.g. `"main"`) is resolved by the host; the app never sees connection strings or credentials.

### `sqlDb.query<T>(sql: string, params: unknown[], options: { rowMode: 'object' | 'array' }): Promise<{ rows: T[]; columns: ColumnInfo[] }>`

Executes a parameterized query. Placeholders use PostgreSQL syntax (`$1`, `$2`, ...).

- `rowMode: 'object'` — rows returned as `Record<string, unknown>`
- `rowMode: 'array'` — rows returned as arrays; `columns` contains column metadata including `typeName`

The SDK parses `json`/`jsonb` cells automatically.

### `sqlDb.batch(statements: { sql: string; params?: unknown[] }[]): Promise<void>`

Runs multiple statements in a single transaction. Use this instead of `db.transaction()` (Drizzle's `transaction()` is not supported).

### `SqlError`

Thrown (or set as `error.cause`) when a database error occurs.

| Property | Type | Description |
|---|---|---|
| `message` | `string` | Human-readable error message |
| `code` | `string` | SQLSTATE code (e.g. `42P01` = `undefined_table`) |

---

## Drizzle Adapter (`src/db.ts`)

```ts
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

**Note on JSON/JSONB handling**: The SDK already parses `json`/`jsonb` cells. When `rowMode` is `'array'`, the adapter re-encodes already-parsed string values in those columns before returning to Drizzle, so Drizzle's own parse restores them correctly without double-parsing.

---

## Schema (`src/schema.ts`)

```ts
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

---

## Setup Utility (`src/setup.ts`)

```ts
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

`batch` runs all statements in one transaction. The statements use `IF NOT EXISTS` and `ON CONFLICT DO NOTHING`, making them safe to call repeatedly.

---

## Application Entry Point (`src/index.ts`)

```ts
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

### Routes

| Method | Path | Behaviour |
|---|---|---|
| `POST` | `/setup` | Creates table and inserts sample rows via `SqlDatabase.batch` |
| any other method | `/setup` | Returns `405` with `Allow: POST` header |
| `GET` | `/?id=<n>` | Returns the user with the given id; `404` if not found |
| `GET` | `/` | Returns all users ordered by `id` |

### Error Handling

Drizzle wraps driver errors; the actual `SqlError` is on `error.cause`. The catch block unwraps it:

```ts
const cause = (error as { cause?: unknown }).cause ?? error;
if (cause instanceof SqlError) {
  return Response.json({ error: cause.message, code: cause.code }, { status: 500 });
}
```

The `code` field contains the SQLSTATE string (e.g. `42P01` when the table does not exist — migrations not yet applied).

---

## Dependencies to Add

```json
{
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0",
    "drizzle-orm": "~0.44.7"
  }
}
```

Add these to the project's `package.json`. Do not change the pinned versions.

---

## Build Notes

### `.fastedge/build-config.js`

```js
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

### `tsconfig.json`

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

### Database Binding Requirement

The app requires a Database bound under the binding name `main` before it will work. This binding is configured in the FastEdge platform (not in the app code). The app never sees connection strings or credentials — only the binding name.

### `db.transaction()` Not Supported

Drizzle's `transaction()` method is not supported. Use `SqlDatabase.batch(statements)` to run multiple statements atomically.

### `/setup` Route in Production

The `POST /setup` route is safe for this example (idempotent statements). In a real application, table creation and seeding belong behind authentication or in the developer's own migration tooling — not in a publicly accessible route.

---

## See Also

- fastedge-docs skill reference: host-services for the `fastedge::db/sql` host service
- Rust equivalent: db-sql-rs blueprint (same schema, same table)
- BUILD_CLI reference for `fastedge-build` options
- platform-overview reference for binding configuration
