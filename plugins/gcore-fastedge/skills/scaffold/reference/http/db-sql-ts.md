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

# Feature: db-sql (TypeScript)

## When to Use

Use this feature when the user wants to read or write a PostgreSQL database from a FastEdge TypeScript app, with or without an ORM. This example uses Drizzle ORM over the `fastedge::db/sql` host binding.

## Capability Summary

- Opens a named database binding provided by the FastEdge host
- Runs typed SQL queries via Drizzle ORM (`drizzle-orm/pg-proxy` adapter)
- Runs raw batch statements in a single transaction via `SqlDatabase.batch`
- Returns structured JSON responses; maps `SqlError` to SQLSTATE codes on failure

## Dependencies to Add

Add to `package.json` `dependencies` (do not change these versions):

```json
"drizzle-orm": "~0.44.7"
```

The SDK dependency `@gcoredev/fastedge-sdk-js` is already present in the base skeleton.

## Source Files

### `src/db.ts` — Drizzle adapter over `SqlDatabase`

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

### `src/schema.ts` — Drizzle table schema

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

### `src/setup.ts` — Table creation and seed data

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

### `src/index.ts` — Entry point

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

## API Reference

### `fastedge::db/sql` — Host Database Binding

#### `SqlDatabase.open(name: string): SqlDatabase`

Opens the database bound to the app under the binding name `name`. The host resolves the name to a connection; the app never sees connection details or credentials.

- `name` — the binding name configured in the FastEdge platform (e.g. `"main"`).
- Returns a `SqlDatabase` instance.

#### `SqlDatabase.query<T>(sql: string, params: unknown[], options: QueryOptions): Promise<QueryResult<T>>`

Executes a single parameterised SQL statement.

- `sql` — SQL text; positional placeholders use PostgreSQL syntax (`$1`, `$2`, ...).
- `params` — array of parameter values.
- `options.rowMode` — `'object'` returns rows as `Record<string, SqlValue>`; `'array'` returns rows as `SqlValue[]`.
- Returns `Promise<{ rows: T[]; columns: ColumnInfo[] }>`.
  - `columns[i].typeName` — PostgreSQL type name (e.g. `'json'`, `'jsonb'`, `'text'`).

#### `SqlDatabase.batch(statements: { sql: string; params?: unknown[] }[]): Promise<void>`

Executes multiple statements in a single transaction. All statements succeed or all fail together.

- `statements` — array of `{ sql, params? }` objects.
- Returns `Promise<void>`.

#### `SqlError`

Error class thrown (or set as `cause`) when the host returns a database error.

- `message: string` — human-readable error message.
- `code: string` — SQLSTATE code (e.g. `42P01` for `undefined_table`).

Drizzle wraps driver errors; unwrap via `(error as { cause?: unknown }).cause ?? error` before checking `instanceof SqlError`.

### `openDb(name: string)` — Drizzle Adapter

Defined in `src/db.ts`. Wraps `SqlDatabase` in a Drizzle `pg-proxy` instance. Use for all Drizzle query builder operations (`select`, `insert`, `update`, `delete`).

**JSON/JSONB handling**: The SDK parses `json`/`jsonb` cells automatically. The adapter re-encodes already-parsed string cells before handing them to Drizzle to prevent double-parsing (`"123"` becoming `123`).

**Transaction support**: `db.transaction()` is **not supported**. Use `SqlDatabase.batch` for multi-statement atomicity.

## Routes

| Method | Path     | Description                                                   | Success | Error              |
|--------|----------|---------------------------------------------------------------|---------|--------------------|
| `POST` | `/setup` | Creates the example table and inserts seed rows via `batch`   | 200 `{ ok: true }` | 500 `{ error, code }` |
| `GET`  | `/setup` | (any non-POST) — rejected                                     | —       | 405 `{ error: "use POST /setup" }` with `allow: POST` header |
| `GET`  | `/?id=N` | Returns the user row with the given integer id                | 200 user object | 404 `{ error: "not found" }` |
| `GET`  | `/`      | Returns all users ordered by `id`                             | 200 array | 500 `{ error, code }` |

## Error Handling Pattern

```ts
catch (error) {
  const cause = (error as { cause?: unknown }).cause ?? error;
  if (cause instanceof SqlError) {
    return Response.json({ error: cause.message, code: cause.code }, { status: 500 });
  }
  return Response.json({ error: String(error) }, { status: 500 });
}
```

Always unwrap `error.cause` before checking `instanceof SqlError` because Drizzle wraps driver errors.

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

The app requires a **Database** resource bound under the binding name **`main`** before it will function. Configure this binding in the FastEdge platform (Gcore Console or API) before deploying. Without it, all database calls fail.

### `/setup` Route

The `POST /setup` route is intentionally simple for the example: it uses `CREATE TABLE IF NOT EXISTS` and `ON CONFLICT DO NOTHING`, making it safe to call repeatedly. In a real application, table creation and seeding belong behind authentication or in the developer's own migration tooling — not in a publicly accessible route.

### `db.transaction()` Not Supported

Drizzle's `db.transaction()` method is not supported by the `fastedge::db/sql` host binding. Use `SqlDatabase.batch` for multi-statement atomic execution.

### Query Parameter Placeholders

SQL placeholder syntax follows PostgreSQL convention: `$1`, `$2`, etc. Standard ANSI `?` placeholders are not used.

## See Also

- fastedge-sdk-js SDK reference (TypeScript API types, `FetchEvent`, `Response`)
- host-services reference (Database binding configuration, binding names)
- http-base blueprint (base skeleton this feature extends)
- Drizzle ORM documentation (external: drizzle-orm, pg-proxy adapter)
