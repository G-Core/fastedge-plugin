<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-18
-->

---
type: example
app_type: http
languages:
  - typescript
capabilities:
  - db-sql
  - drizzle-orm
  - postgresql
---

# Example: SQL Database (Drizzle) — TypeScript

Query a PostgreSQL Database bound to a FastEdge HTTP app using Drizzle ORM over `fastedge::db/sql`. The Rust SDK contains an example with the same table, data, and behaviour; the two can be compared side by side.

## File Layout

| File | Role |
|---|---|
| `src/index.ts` | App entry point; routes, error handling |
| `src/db.ts` | Drizzle `pg-proxy` driver over `SqlDatabase` |
| `src/schema.ts` | Drizzle table schema with TypeScript types |
| `src/setup.ts` | One-time table creation and sample data insertion |
| `.fastedge/build-config.js` | Build configuration |

## Prerequisites

A Database must be bound to the app under the Binding name `main` before deployment. The app never sees connection details; the host resolves `SqlDatabase.open('main')` to the bound database. Without this binding every request fails with `{"error":"no such database"}`.

After deployment, run `POST /setup` once to create the table and insert sample rows.

## Routes

| Method | Path | Status | Response |
|---|---|---|---|
| `GET` | `/` | 200 | Array of all users ordered by id |
| `GET` | `/?id=2` | 200 | Single user object |
| `GET` | `/?id=9` | 404 | `{"error":"not found"}` |
| `POST` | `/setup` | 200 | `{"ok":true}` |
| `GET` | `/setup` | 405 | `{"error":"use POST /setup"}` |

## Error Responses

| Condition | Status | Body |
|---|---|---|
| No Database bound to `main` | 500 | `{"error":"no such database"}` |
| `POST /setup` not yet run | 500 | `{"error":"relation \"example_users\" does not exist","code":"42P01"}` |
| `GET /setup` (wrong method) | 405 | `{"error":"use POST /setup"}` |

## API Reference

### `fastedge::db/sql` Module

#### `SqlDatabase`

**`SqlDatabase.open(name: string): SqlDatabase`**
- Opens the database bound to the app under the given binding name.
- `name`: The binding name as configured in the app settings (e.g. `'main'`).
- Returns a `SqlDatabase` instance. Synchronous.
- Throws if no database is bound under that name.

**`sqlDb.query<T>(sql: string, params: unknown[], options: QueryOptions): Promise<QueryResult<T>>`**
- Executes a single SQL query.
- `options.rowMode`: `'object'` returns rows as objects; `'array'` returns rows as arrays with a `columns` field.
- Returns `{ rows: T[], columns?: Column[] }`.
- `Column` has `typeName: string` (PostgreSQL type name, e.g. `'json'`, `'jsonb'`).

**`sqlDb.batch(statements: Array<{ sql: string, params?: unknown[] }>): Promise<void>`**
- Executes multiple SQL statements in one transaction.
- Use for atomic multi-statement work (e.g. DDL + DML in setup).
- `db.transaction()` is **not** supported; `batch` is the correct alternative.

#### `SqlError`

```ts
import { SqlError } from 'fastedge::db/sql';
```

- Represents a database-level error.
- `cause.message: string` — human-readable error message.
- `cause.code: string` — PostgreSQL SQLSTATE code (e.g. `'42P01'` for undefined table).
- Drizzle wraps driver errors; access via `(error as { cause?: unknown }).cause`.

## Code Patterns

### Opening the Database and Running Drizzle Queries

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
    // The SDK already parses json/jsonb cells; re-encode string cells so Drizzle's parse restores them correctly.
    const isJson = columns.map((c) => c.typeName === 'json' || c.typeName === 'jsonb');
    return {
      rows: rows.map((row) =>
        row.map((cell, i) => (isJson[i] && typeof cell === 'string' ? JSON.stringify(cell) : cell)),
      ),
    };
  });
}
```

**JSON/JSONB gotcha**: The SDK parses `json`/`jsonb` cells before they reach Drizzle. If a string cell is of those types, `db.ts` re-encodes it with `JSON.stringify` so Drizzle's own parse correctly restores the original value. Without this, a JSON string like `"123"` would become a number.

### Querying Through Drizzle

```ts
import { eq } from 'drizzle-orm';
import { openDb } from './db';
import { users } from './schema';

const db = openDb('main');

// Fetch all users
const allUsers = await db.select().from(users).orderBy(users.id);

// Fetch single user by id
const [user] = await db.select().from(users).where(eq(users.id, id));
if (!user) return Response.json({ error: 'not found' }, { status: 404 });
```

### Error Handling

```ts
import { SqlError } from 'fastedge::db/sql';

try {
  // ... database operations
} catch (error) {
  // Drizzle wraps driver errors; SqlError is the cause.
  const cause = (error as { cause?: unknown }).cause ?? error;
  if (cause instanceof SqlError) {
    // e.g. code '42P01' means table doesn't exist (run POST /setup)
    return Response.json({ error: cause.message, code: cause.code }, { status: 500 });
  }
  return Response.json({ error: String(error) }, { status: 500 });
}
```

### Atomic Setup with `batch`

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

`batch` runs all statements in a single transaction. `CREATE TABLE IF NOT EXISTS` and idempotent `INSERT … ON CONFLICT DO NOTHING` make it safe to run multiple times.

## Schema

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

The table name is `example_users`. The same schema is used in the Rust SDK equivalent example.

## Setup Endpoint Caveats

- `POST /setup` takes no input and all its statements are fixed (idempotent), so it is safe to leave in an example app.
- In a production app: put schema changes behind authentication or run them from your own tooling. Do not call setup from several places at once.

## Build Configuration

```js
// .fastedge/build-config.js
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

## Dependencies

```json
{
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0",
    "drizzle-orm": "~0.44.7"
  }
}
```

Tested with `drizzle-orm` 0.44.7.

## Build

```sh
npm run build
# Output: dist/db-sql.wasm
```

## Constraints and Limitations

- `db.transaction()` is not supported. Each Drizzle query is a separate request to the Database. For atomic multi-statement work, use `SqlDatabase.batch([{ sql, params }, …])`.
- The Database binding must exist before the app handles any request. There is no dynamic binding; the binding name is passed as a string literal to `SqlDatabase.open`.
- The example does not cover how to create or attach a Database binding; that is done in the FastEdge platform outside the app.

## See Also

- fastedge::db/sql host-services reference (Rust)
- FastEdge SDK JS platform overview
- FastEdge SDK JS best practices
- FastEdge HTTP app deploy reference
