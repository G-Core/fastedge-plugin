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

# Feature Blueprint: SQL Database (TypeScript)

## When to Use

Use this blueprint when the user wants to read or write a PostgreSQL database from a FastEdge TypeScript app, with or without an ORM. This example uses Drizzle ORM over the `fastedge::db/sql` host binding.

## Dependencies to Add

Add to `package.json` `dependencies` (exact versions from the example):

```json
"drizzle-orm": "~0.44.7"
```

The `@gcoredev/fastedge-sdk-js` peer dependency is already present in the base skeleton.

## Database API

### Import

```ts
import { SqlDatabase, SqlError, type SqlValue } from 'fastedge::db/sql';
```

`SqlDatabase` and `SqlError` are host-provided. The app never sees a connection string — the host resolves the binding name to the actual database.

### `SqlDatabase.open(name: string): SqlDatabase`

Opens the database bound to the app under `name`. The binding name must match the name configured in the Gcore portal or API when creating the app. In this example the binding name is `"main"`.

### `sqlDb.query<T>(sql: string, params: unknown[], options: { rowMode: 'object' | 'array' }): Promise<{ rows: T[]; columns: ColumnMeta[] }>`

Executes a parameterised query. Placeholders are PostgreSQL-style (`$1`, `$2`, …).

- `rowMode: 'object'` — rows are plain objects keyed by column name.
- `rowMode: 'array'` — rows are arrays of values; `columns` contains metadata (including `typeName`).
- The SDK automatically parses `json` and `jsonb` cells before returning them.

### `sqlDb.batch(statements: Array<{ sql: string; params?: unknown[] }>): Promise<void>`

Runs an array of statements in one transaction. Use `batch` for multi-statement operations. `db.transaction()` from Drizzle is **not** supported — use `SqlDatabase.batch` instead.

### `SqlError`

Thrown (or set as `error.cause`) when the database returns an error.

| Property | Type | Description |
|---|---|---|
| `message` | `string` | Human-readable error message |
| `code` | `string` | SQLSTATE code (e.g. `42P01` = `undefined_table`) |

## Source Files

### `src/db.ts` — Drizzle pg-proxy driver over `SqlDatabase`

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

**Note on json/jsonb re-encoding**: The SDK parses `json`/`jsonb` cells before Drizzle sees them. For `rowMode: 'array'` (used by Drizzle's `select`), cells that are already-parsed strings are re-encoded with `JSON.stringify` so Drizzle's own parser restores the correct type. This is not needed for `rowMode: 'object'`.

### `src/schema.ts` — Drizzle table definition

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

### `src/setup.ts` — Table creation and seed data via `batch`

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

### `src/index.ts` — Request handler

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

## Routes

| Method | Path | Behaviour |
|---|---|---|
| `POST` | `/setup` | Creates `example_users` table and inserts seed rows via `SqlDatabase.batch`. Returns `{ ok: true }`. |
| `GET` | `/setup` (or non-POST) | Returns `405` with `Allow: POST` header. |
| `GET` | `/?id=<n>` | Returns the user row with matching `id`, or `404` `{ error: 'not found' }`. |
| `GET` | `/` | Returns all rows ordered by `id`. |

## Error Handling

Drizzle wraps driver errors — the actual `SqlError` is on `error.cause`. The handler unwraps it:

```ts
const cause = (error as { cause?: unknown }).cause ?? error;
if (cause instanceof SqlError) {
  return Response.json({ error: cause.message, code: cause.code }, { status: 500 });
}
```

The `code` field contains the SQLSTATE string (e.g. `42P01` when migrations have not been applied yet).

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

### Database binding requirement

The app requires a PostgreSQL Database bound under the binding name `main` before it will work. Configure the binding in the Gcore portal or via the FastEdge API when creating or updating the app. Without this binding, all queries will fail at runtime.

### `POST /setup` safety note

The `/setup` route is safe to call repeatedly (uses `CREATE TABLE IF NOT EXISTS` and `ON CONFLICT DO NOTHING`). It is intentionally unprotected in this example for ease of demonstration. In a production app, table creation and migrations belong behind authentication or in the developer's own tooling — not in an unauthenticated HTTP route.

### `db.transaction()` not supported

Drizzle's `db.transaction()` is not supported in the FastEdge environment. Use `SqlDatabase.batch` for multi-statement atomic operations instead.

### Build command

```bash
npm run build
# expands to: fastedge-build -c
```

Output binary: `dist/db-sql.wasm`

## See Also

- fastedge-sdk-js SDK reference (TypeScript API surface for `fastedge::db/sql`)
- http-base blueprint (base skeleton this feature extends)
- db-sql Rust example (equivalent Rust implementation with the same schema)
- FastEdge deploy skill reference (binding configuration, upload, app creation)
