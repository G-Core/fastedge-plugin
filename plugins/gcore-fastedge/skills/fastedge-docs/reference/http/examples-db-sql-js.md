<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-21
-->

---
type: example
app_type: http
languages: [js, ts]
capabilities: [db-sql, drizzle, pg-proxy]
---

# SQL Database (Drizzle) — JS Example

Query a PostgreSQL database bound to a FastEdge HTTP app using Drizzle ORM over `fastedge::db/sql`. The app reads and returns user rows. An equivalent example exists in the Rust SDK with the same table schema, data, and behaviour.

## Source Files

| File | Role |
|---|---|
| `src/index.ts` | App entry point; routing and error handling |
| `src/db.ts` | Drizzle `pg-proxy` driver over `SqlDatabase` |
| `src/schema.ts` | Drizzle table definition (`example_users`) |
| `src/setup.ts` | One-time table creation and sample data insertion |
| `.fastedge/build-config.js` | Build configuration |

## Dependencies

```json
{
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0",
    "drizzle-orm": "~0.44.7"
  }
}
```

## API Surface

### `fastedge::db/sql` Imports

```ts
import { SqlDatabase, type SqlValue } from 'fastedge::db/sql';
import { SqlError } from 'fastedge::db/sql';
```

### `SqlDatabase.open(name: string): SqlDatabase`

Opens the database bound to the app under the given Binding name. Synchronous. The host resolves the connection; the app only knows the Binding name.

```ts
const sqlDb = SqlDatabase.open('main');
```

- `name` — the Binding name configured in the FastEdge app settings (e.g. `'main'`)
- Returns a `SqlDatabase` instance
- Throws if no database is bound under that name (surfaces as `no such database` error)

### `sqlDb.query<T>(sql: string, params: unknown[], options: QueryOptions): Promise<QueryResult<T>>`

Executes a single SQL statement.

**`QueryOptions`**

| Field | Type | Description |
|---|---|---|
| `rowMode` | `'object'` \| `'array'` | `'object'` returns rows as `Record<string, SqlValue>`; `'array'` returns rows as `SqlValue[]` with a `columns` field |

**`QueryResult<T>` (rowMode `'array'`)**

| Field | Type | Description |
|---|---|---|
| `rows` | `T[]` | Result rows |
| `columns` | `{ typeName: string }[]` | Column metadata; `typeName` includes `'json'` and `'jsonb'` |

**`QueryResult<T>` (rowMode `'object'`)**

| Field | Type | Description |
|---|---|---|
| `rows` | `T[]` | Result rows as objects |

### `sqlDb.batch(statements: { sql: string; params?: unknown[] }[]): Promise<void>`

Runs multiple statements in one transaction. Use for atomic multi-statement work. `db.transaction()` from Drizzle is NOT supported.

```ts
await SqlDatabase.open('main').batch([
  { sql: 'CREATE TABLE IF NOT EXISTS ...' },
  { sql: 'INSERT INTO ... ON CONFLICT DO NOTHING' },
]);
```

### `SqlError`

Thrown (as `error.cause`) when a database error occurs. Properties on the `SqlError` instance:

| Property | Type | Description |
|---|---|---|
| `message` | `string` | Human-readable error description |
| `kind` | `string` | Error category |
| `code` | `string` | PostgreSQL SQLSTATE code (e.g. `'42P01'` for undefined table) |

## Drizzle Integration (`src/db.ts`)

Drizzle's `pg-proxy` driver is used as the bridge between Drizzle ORM and `SqlDatabase`.

```ts
import { drizzle } from 'drizzle-orm/pg-proxy';
import { SqlDatabase, type SqlValue } from 'fastedge::db/sql';

export function openDb(name: string) {
  const sqlDb = SqlDatabase.open(name);
  return drizzle(async (sql, params, method) => {
    if (method !== 'all') {
      const result = await sqlDb.query(sql, params, { rowMode: 'object' });
      return { rows: result.rows };
    }
    const { rows, columns } = await sqlDb.query<SqlValue[]>(sql, params, { rowMode: 'array' });
    const isJson = columns.map((c) => c.typeName === 'json' || c.typeName === 'jsonb');
    return {
      rows: rows.map((row) =>
        row.map((cell, i) => (isJson[i] && typeof cell === 'string' ? JSON.stringify(cell) : cell)),
      ),
    };
  });
}
```

**JSON/JSONB handling**: The SDK already parses `json`/`jsonb` cells. When `rowMode` is `'array'`, `src/db.ts` re-encodes string cells from those columns (`JSON.stringify`) so Drizzle's own parse can restore them correctly. Without this, Drizzle would double-parse (e.g. a JSON string `"123"` would become a number).

The `pg-proxy` callback is called once per query:
- `method === 'all'` → use `rowMode: 'array'` (Drizzle maps columns itself)
- Other methods → use `rowMode: 'object'`

## Schema (`src/schema.ts`)

```ts
import { sql } from 'drizzle-orm';
import { bigint, jsonb, pgTable, text, timestamp } from 'drizzle-orm/pg-core';

export const users = pgTable('example_users', {
  id: bigint('id', { mode: 'number' }).primaryKey(),
  email: text('email').notNull().unique(),
  nickname: text('nickname'),
  created: timestamp('created', { withTimezone: true, mode: 'string' }).notNull().defaultNow(),
  meta: jsonb('meta')
    .$type<{ plan: string }>()
    .notNull()
    .default(sql`'{}'::jsonb`),
});

export type User = typeof users.$inferSelect;
```

The table definition mirrors the `CREATE TABLE` in `setup.ts`. Keep them in sync.

## Setup (`src/setup.ts`)

```ts
import { SqlDatabase } from 'fastedge::db/sql';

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

Both statements run in one `SqlDatabase.batch` transaction. `CREATE TABLE IF NOT EXISTS` and the `INSERT ... ON CONFLICT DO NOTHING` make the function idempotent and safe to call more than once.

**Caveats for real apps**: `POST /setup` takes no input and its statements are fixed, so it is safe to leave in an example. In production, put schema changes behind authentication or run them from your own tooling. Do not call setup from several places at once.

## Routes and Responses

| Method | Path | Response | Body |
|---|---|---|---|
| `GET` | `/` | 200 | Array of all users ordered by id |
| `GET` | `/?id=<n>` | 200 | Single user object |
| `GET` | `/?id=<n>` (not found) | 404 | `{"error":"not found"}` |
| `POST` | `/setup` | 200 | `{"ok":true}` |
| `GET` | `/setup` | 405 | `{"error":"use POST /setup"}` (header: `allow: POST`) |

**Example responses:**

```
GET /
→ 200 [{"id":1,"email":"ann@example.com","nickname":null,"created":"…+00","meta":{"plan":"pro"}}, …]

GET /?id=2
→ 200 {"id":2,"email":"bob@example.com","nickname":"bobby","created":"…+00","meta":{"plan":"free"}}

GET /?id=9
→ 404 {"error":"not found"}
```

## Error Responses

| Condition | Status | Body |
|---|---|---|
| No Database bound to `'main'` | 500 | `{"error":"no such database"}` |
| `POST /setup` not run yet | 500 | `{"error":"relation \"example_users\" does not exist","code":"42P01"}` |
| `GET /setup` (wrong method) | 405 | `{"error":"use POST /setup"}` |

## Error Handling Pattern

Drizzle wraps driver errors; the `SqlError` is the `cause` of the thrown error. Unwrap and check:

```ts
} catch (error) {
  const cause = (error as { cause?: unknown }).cause ?? error;
  if (cause instanceof SqlError) {
    // cause.message  — human-readable description
    // cause.kind     — error category
    // cause.code     — PostgreSQL SQLSTATE (e.g. '42P01' = undefined_table)
    return Response.json({ error: cause.message, code: cause.code }, { status: 500 });
  }
  return Response.json({ error: String(error) }, { status: 500 });
}
```

`message`, `kind`, and `code` are properties of the `SqlError` instance (the local variable `cause`), not of a further nested `cause` property.

## Common Patterns

### Query through Drizzle

```ts
const db = openDb('main');

// All users
const allUsers = await db.select().from(users).orderBy(users.id);

// Single user by id
const [user] = await db.select().from(users).where(eq(users.id, id));
```

### Atomic setup with `SqlDatabase.batch`

```ts
await SqlDatabase.open('main').batch([
  { sql: 'CREATE TABLE IF NOT EXISTS ...' },
  { sql: 'INSERT INTO ... ON CONFLICT DO NOTHING' },
]);
```

`db.transaction()` is not supported; each Drizzle query is a separate request to the Database. For atomic multi-statement work, use `SqlDatabase.batch`.

## Gotchas

- A Database must be bound to the app under the Binding name `'main'` before deployment. Without it, every request fails with `{"error":"no such database"}`.
- The table must exist before any `GET` requests. A `42P01` SQLSTATE code means `POST /setup` has not been called.
- `db.transaction()` from Drizzle is not supported. Use `SqlDatabase.batch` for atomic work.
- The SDK parses `json`/`jsonb` cells automatically. `src/db.ts` re-encodes string cells of those columns to prevent Drizzle from double-parsing them. This logic must be preserved when adapting `openDb`.
- Do not describe or implement how the Database Binding is created; that is managed outside the app.

## Setup Instructions

1. Bind a Database to the app under the Binding name `main` in FastEdge app settings.
2. Deploy the app.
3. Create the table once:

```sh
curl -X POST https://<your-app-url>/setup
# {"ok":true}
```

## Build Configuration (`.fastedge/build-config.js`)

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

## Build

```sh
npm run build
# Output: dist/db-sql.wasm
```

Build script invokes `fastedge-build -c`, which reads `.fastedge/build-config.js`.

## TypeScript Configuration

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

## See Also

- sdk-reference-js (SqlDatabase, SqlError, SqlValue types)
- examples-db-sql-rust (same table schema, data, and behaviour in Rust SDK)
- platform-overview (Database Bindings, app configuration)
- deploy skill reference (build and deploy workflow)

## Source Material

### FILE: examples/db-sql/src/index.ts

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


### FILE: examples/db-sql/src/db.ts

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


### FILE: examples/db-sql/src/schema.ts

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


### FILE: examples/db-sql/src/setup.ts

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


### FILE: examples/db-sql/.fastedge/build-config.js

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


### FILE: examples/db-sql/package.json

```json
{
  "name": "fastedge-example-db-sql",
  "version": "1.0.0",
  "description": "FastEdge JS example: query a bound Database with Drizzle over fastedge::db/sql",
  "type": "module",
  "scripts": {
    "build": "fastedge-build -c"
  },
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0",
    "drizzle-orm": "~0.44.7"
  }
}
```


### FILE: examples/db-sql/tsconfig.json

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


### FILE: examples/db-sql/README.md

```
[← Back to examples](../README.md)

# SQL database (Drizzle)

Reads users from a Database bound to the app under the Binding name `main`, using
[Drizzle](https://orm.drizzle.team) over `fastedge::db/sql`. The Database is PostgreSQL, so the SQL
Drizzle sends is PostgreSQL's. Same table, data and behaviour as the Rust example
([`examples/http/wasi/db_sql`](https://github.com/G-Core/FastEdge-sdk-rust/tree/main/examples/http/wasi/db_sql)
in FastEdge-sdk-rust), so the two can be compared side by side.

| File            | Role                                                                       |
| --------------- | -------------------------------------------------------------------------- |
| `src/schema.ts` | The table, as TypeScript types for Drizzle queries                         |
| `src/setup.ts`  | Creates the table and two sample rows; fixed statements, safe to run again |
| `src/db.ts`     | Drizzle `pg-proxy` driver over `SqlDatabase` (the whole glue)              |
| `src/index.ts`  | The app                                                                    |

## Setup

1. Bind a Database to the app under the Binding name `main`. The app never sees the connection
   details; the host resolves `SqlDatabase.open('main')`.
2. Deploy the app, then create the table once:

```sh
curl -X POST https://<your-app-url>/setup
# {"ok":true}
```

`/setup` runs the `CREATE TABLE IF NOT EXISTS` and sample-row `INSERT` in one `SqlDatabase.batch`
transaction. It takes no input, so it is safe to leave in an example; in your own app, put schema
changes behind authentication or run them from your own tooling, and do not call it from several
places at once.

## Usage

```
GET /       → 200 [{"id":1,"email":"ann@example.com","nickname":null,"created":"…+00","meta":{"plan":"pro"}}, …]
GET /?id=2  → 200 {"id":2,"email":"bob@example.com","nickname":"bobby","created":"…+00","meta":{"plan":"free"}}
GET /?id=9  → 404 {"error":"not found"}
```

## Error responses

| Condition                   | Status | Body                                                                   |
| --------------------------- | ------ | ---------------------------------------------------------------------- |
| No Database bound to `main` | 500    | `{"error":"no such database"}`                                         |
| `POST /setup` not run yet   | 500    | `{"error":"relation \"example_users\" does not exist","code":"42P01"}` |
| `GET /setup` (not POST)     | 405    | `{"error":"use POST /setup"}`                                          |

## Notes

- Tested with `drizzle-orm` 0.44.7.
- `db.transaction()` is not supported (each query is a separate request to the database). For atomic
  multi-statement work use `SqlDatabase.batch([{ sql, params }, …])`, which runs in one transaction.
- Database errors arrive as `SqlError` (Drizzle's `error.cause`) with `kind` and the PostgreSQL
  SQLSTATE in `code`.

## Build

```sh
npm run build
# Output: dist/db-sql.wasm
```
```
