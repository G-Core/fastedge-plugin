<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-17
-->

## SQL Database (Drizzle) — Example Reference

### Overview

Demonstrates querying a PostgreSQL database bound to a FastEdge HTTP app using Drizzle ORM over the `fastedge::db/sql` host API. The app reads from an `example_users` table and exposes a minimal REST-style interface. An equivalent example with the same table, data, and behaviour exists in the FastEdge Rust SDK.

---

### Imports

```ts
import { SqlDatabase, SqlError, type SqlValue } from 'fastedge::db/sql';
import { drizzle } from 'drizzle-orm/pg-proxy';
```

---

### `fastedge::db/sql` API

#### `SqlDatabase.open(name: string): SqlDatabase`

Static factory. Opens the database bound to the app under the given Binding name. Synchronous. The host resolves the connection details; the app only knows the name.

| Parameter | Type     | Required | Description                    |
|-----------|----------|----------|--------------------------------|
| `name`    | `string` | Yes      | Binding name (e.g. `'main'`)   |

**Returns:** `SqlDatabase`

**Constraint:** A Database must be bound to the app under the specified Binding name before deployment. Without it, every call fails with `no such database` (HTTP 500).

---

#### `sqlDb.query<T>(sql: string, params: unknown[], options: QueryOptions): Promise<QueryResult<T>>`

Executes a parameterized SQL query. Called once per Drizzle query.

| Parameter        | Type            | Required | Description                                          |
|------------------|-----------------|----------|------------------------------------------------------|
| `sql`            | `string`        | Yes      | Parameterized SQL statement                          |
| `params`         | `unknown[]`     | Yes      | Positional parameter values                          |
| `options`        | `QueryOptions`  | Yes      | Options object                                       |
| `options.rowMode`| `'object' \| 'array'` | Yes | `'object'` returns rows as `Record<string, unknown>`; `'array'` returns rows as arrays with a `columns` descriptor |

**Returns:** `Promise<QueryResult<T>>`

`QueryResult` shape:
- `rowMode: 'object'` → `{ rows: Record<string, unknown>[] }`
- `rowMode: 'array'` → `{ rows: T[], columns: Array<{ typeName: string }> }`

**SDK behaviour:** The SDK pre-parses `json` and `jsonb` column values. When `rowMode: 'array'`, string cells in those columns must be re-encoded before passing to Drizzle (see Gotchas).

---

#### `sqlDb.batch(statements: Array<{ sql: string; params?: unknown[] }>): Promise<void>`

Executes multiple SQL statements in a single transaction. Used for atomic setup operations (DDL + DML together).

| Parameter    | Type                                        | Required | Description                              |
|--------------|---------------------------------------------|----------|------------------------------------------|
| `statements` | `Array<{ sql: string; params?: unknown[] }>` | Yes      | Ordered list of statements to run        |

**Returns:** `Promise<void>`

**Atomicity:** All statements run in one database transaction. Any failure rolls back the entire batch.

---

#### `SqlError`

Thrown (as `error.cause`) when the database returns an error. Drizzle wraps driver errors; unwrap with `(error as { cause?: unknown }).cause`.

| Property | Type     | Description                              |
|----------|----------|------------------------------------------|
| `message`| `string` | Human-readable error description         |
| `code`   | `string` | PostgreSQL SQLSTATE code (e.g. `42P01`)  |
| `kind`   | `string` | Error kind string                        |

**Common code:** `42P01` — `undefined_table` — means the setup migration has not run.

---

### Drizzle Integration (`pg-proxy`)

The example wraps `SqlDatabase` in a Drizzle `pg-proxy` driver. The driver adapter is defined in `src/db.ts`:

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

- `method === 'all'` (Drizzle `select`) → `rowMode: 'array'` with column-mapping
- All other methods → `rowMode: 'object'`
- JSON/JSONB re-encoding: cells in `json`/`jsonb` columns that are already strings are re-encoded with `JSON.stringify` before Drizzle's own parse runs, restoring them faithfully

---

### Schema (`src/schema.ts`)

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

| Column     | Type                               | Constraints                |
|------------|------------------------------------|----------------------------|
| `id`       | `bigint` (`mode: 'number'`)        | Primary key                |
| `email`    | `text`                             | Not null, unique           |
| `nickname` | `text`                             | Nullable                   |
| `created`  | `timestamp with time zone`         | Not null, default `now()`  |
| `meta`     | `jsonb` (`{ plan: string }`)       | Not null, default `'{}'`   |

---

### Setup (`POST /setup`)

Runs `CREATE TABLE IF NOT EXISTS` and a sample `INSERT` in one `SqlDatabase.batch` transaction. Safe to call more than once (idempotent DDL; `ON CONFLICT (id) DO NOTHING` on the insert).

```ts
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

**Invoke after deployment:**
```sh
curl -X POST https://<your-app-url>/setup
# {"ok":true}
```

---

### Routes and Responses

| Method | Path      | Query params | Status | Response body                                                                                                      |
|--------|-----------|--------------|--------|--------------------------------------------------------------------------------------------------------------------|
| `GET`  | `/`       | —            | 200    | `[{"id":1,"email":"ann@example.com","nickname":null,"created":"…+00","meta":{"plan":"pro"}}, …]`                   |
| `GET`  | `/`       | `?id=2`      | 200    | `{"id":2,"email":"bob@example.com","nickname":"bobby","created":"…+00","meta":{"plan":"free"}}`                    |
| `GET`  | `/`       | `?id=9`      | 404    | `{"error":"not found"}`                                                                                            |
| `POST` | `/setup`  | —            | 200    | `{"ok":true}`                                                                                                      |
| `GET`  | `/setup`  | —            | 405    | `{"error":"use POST /setup"}` (header: `allow: POST`)                                                              |

---

### Error Responses

| Condition                            | Status | Response body                                                                      |
|--------------------------------------|--------|------------------------------------------------------------------------------------|
| No Database bound to `main`          | 500    | `{"error":"no such database"}`                                                     |
| Table does not exist (`42P01`)       | 500    | `{"error":"relation \"example_users\" does not exist","code":"42P01"}`             |
| `GET /setup` (method not `POST`)     | 405    | `{"error":"use POST /setup"}`                                                      |
| Any other `SqlError`                 | 500    | `{"error":"<cause.message>","code":"<cause.code>"}`                                |
| Non-`SqlError` exception             | 500    | `{"error":"<String(error)>"}`                                                      |

---

### Error Handling Pattern

```ts
} catch (error) {
  const cause = (error as { cause?: unknown }).cause ?? error;
  if (cause instanceof SqlError) {
    return Response.json({ error: cause.message, code: cause.code }, { status: 500 });
  }
  return Response.json({ error: String(error) }, { status: 500 });
}
```

Drizzle wraps driver errors; the `SqlError` is at `error.cause`, not on `error` itself. Always unwrap before checking `instanceof SqlError`.

---

### Full App (`src/index.ts`)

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

    const db = openDb('main');

    if (id !== null) {
      const [user] = await db.select().from(users).where(eq(users.id, id));
      return user ? Response.json(user) : Response.json({ error: 'not found' }, { status: 404 });
    }
    return Response.json(await db.select().from(users).orderBy(users.id));
  } catch (error) {
    const cause = (error as { cause?: unknown }).cause ?? error;
    if (cause instanceof SqlError) {
      return Response.json({ error: cause.message, code: cause.code }, { status: 500 });
    }
    return Response.json({ error: String(error) }, { status: 500 });
  }
}

addEventListener('fetch', (event: FetchEvent) => {
  event.respondWith(app(event));
});
```

---

### Build Configuration

**`package.json`**
```json
{
  "name": "fastedge-example-db-sql",
  "version": "1.0.0",
  "type": "module",
  "scripts": { "build": "fastedge-build -c" },
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0",
    "drizzle-orm": "~0.44.7"
  }
}
```

**`tsconfig.json`**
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

**`.fastedge/build-config.js`**
```js
export const config = {
  type: 'http',
  tsConfigPath: './tsconfig.json',
  entryPoint: 'src/index.ts',
  wasmOutput: 'dist/db-sql.wasm',
};
export const serverConfig = { type: 'http' };
```

Build output: `dist/db-sql.wasm`

```sh
npm run build
```

---

### Constraints and Gotchas

- A Database must be bound to the app under the Binding name `main` before deployment. Without the binding, every request fails with `no such database`. The example does not cover how to create or bind a Database.
- `POST /setup` must be called once after deployment to create the table. A `42P01` SQLSTATE error on any `GET` request means setup has not run.
- `db.transaction()` is not supported. Each Drizzle query is a separate round-trip to the database. For atomic multi-statement work, use `SqlDatabase.batch([{ sql, params }, …])` directly.
- The SDK pre-parses `json` and `jsonb` column cells. In `rowMode: 'array'`, string cells in those columns are re-encoded via `JSON.stringify` before being returned to Drizzle, so Drizzle's own parse restores the original value. Without this, a JSON string such as `"123"` would be re-parsed as the number `123`.
- Drizzle wraps driver errors; `SqlError` is at `error.cause`, not at `error`. Always unwrap before `instanceof SqlError`.
- Tested with `drizzle-orm` 0.44.7.
- `"type": "module"` is required in `package.json` for ESM compatibility with `fastedge-build`.
- TypeScript types for `FetchEvent` and other FastEdge globals are provided by `@gcoredev/fastedge-sdk-js` via the `types` field in `tsconfig.json`.

---

### See Also

- fastedge::db/sql SDK reference
- FastEdge-sdk-js SDK reference
- FastEdge HTTP app deploy reference
- FastEdge Rust SDK — db_sql example (same table, data, and behaviour as this example)
