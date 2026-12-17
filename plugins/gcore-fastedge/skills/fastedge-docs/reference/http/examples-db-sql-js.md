Now I have all the context needed. Here is the generated reference document:

---

<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-17
-->

## SQL Database with Drizzle — Example Reference (JS/TS)

### Overview

Demonstrates querying a PostgreSQL-compatible Database bound to a FastEdge HTTP app using [Drizzle ORM](https://orm.drizzle.team) over `fastedge::db/sql`. The host resolves the database connection; the app only knows the Binding name. The same table, data, and behaviour are available in a Rust SDK example for direct side-by-side comparison.

---

### API Patterns

#### Import

```ts
import { SqlDatabase, SqlError, type SqlValue } from 'fastedge::db/sql';
```

#### `SqlDatabase.open(name: string): SqlDatabase`

Static factory. Opens the database bound to the app under Binding name `name`. Synchronous — no `await`.

| Parameter | Type     | Required | Description                         |
|-----------|----------|----------|-------------------------------------|
| `name`    | `string` | Yes      | Binding name configured for the app |

**Returns:** `SqlDatabase`

```ts
const sqlDb = SqlDatabase.open('main');
```

---

#### `sqlDb.query<T>(sql: string, params: unknown[], options: { rowMode: 'object' | 'array' }): Promise<QueryResult<T>>`

Executes a parameterised SQL query.

| Parameter        | Type                            | Required | Description                                              |
|------------------|---------------------------------|----------|----------------------------------------------------------|
| `sql`            | `string`                        | Yes      | SQL statement with `$1`, `$2`, … placeholders            |
| `params`         | `unknown[]`                     | Yes      | Positional parameter values                              |
| `options.rowMode`| `'object'` \| `'array'`         | Yes      | `'object'` → rows as `Record<string, SqlValue>`; `'array'` → rows as `SqlValue[]` |

**Returns:** `Promise<QueryResult<T>>`

`QueryResult` shape (when `rowMode: 'array'`):
- `rows: T[]` — result rows
- `columns: Array<{ typeName: string; … }>` — column metadata; `typeName` is the PostgreSQL type name (e.g. `'json'`, `'jsonb'`, `'text'`)

```ts
const { rows, columns } = await sqlDb.query<SqlValue[]>(sql, params, { rowMode: 'array' });
```

---

#### `sqlDb.batch(statements: Array<{ sql: string; params?: unknown[] }>): Promise<void>`

Runs multiple statements in a single transaction.

| Parameter    | Type                                            | Required | Description                                   |
|--------------|-------------------------------------------------|----------|-----------------------------------------------|
| `statements` | `Array<{ sql: string; params?: unknown[] }>`    | Yes      | Ordered list of statements to run atomically  |

**Returns:** `Promise<void>`

```ts
await SqlDatabase.open('main').batch([
  { sql: 'CREATE TABLE IF NOT EXISTS …' },
  { sql: 'INSERT INTO … ON CONFLICT DO NOTHING' },
]);
```

---

#### `SqlError`

Error class thrown (as `error.cause`) by the driver when the database returns an error.

| Property  | Type     | Description                                      |
|-----------|----------|--------------------------------------------------|
| `message` | `string` | Human-readable error message                     |
| `code`    | `string` | PostgreSQL SQLSTATE code (e.g. `'42P01'`)        |
| `kind`    | `string` | Error kind classifier                            |

```ts
import { SqlError } from 'fastedge::db/sql';
```

---

### Drizzle Integration (`pg-proxy` driver)

The `pg-proxy` driver adapter bridges Drizzle's query engine to `SqlDatabase`. Drizzle calls the adapter once per query:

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
    // The SDK already parses json/jsonb cells. Re-encode string cells so Drizzle's
    // own parse restores them without double-parsing (e.g. JSON string "123" → number).
    const isJson = columns.map((c) => c.typeName === 'json' || c.typeName === 'jsonb');
    return {
      rows: rows.map((row) =>
        row.map((cell, i) => (isJson[i] && typeof cell === 'string' ? JSON.stringify(cell) : cell)),
      ),
    };
  });
}
```

- `method === 'all'` → Drizzle wants rows as arrays and maps columns itself; use `rowMode: 'array'` and return `rows`.
- All other methods → Drizzle wants rows as objects; use `rowMode: 'object'` and return `rows`.

---

### Example Schema (`drizzle-orm/pg-core`)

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

---

### Routes and Responses

| Method | Path       | Query   | Status | Body                                                   |
|--------|------------|---------|--------|--------------------------------------------------------|
| GET    | `/`        | —       | 200    | `[{ "id": 1, "email": "ann@example.com", … }, …]`      |
| GET    | `/`        | `?id=2` | 200    | `{ "id": 2, "email": "bob@example.com", … }`           |
| GET    | `/`        | `?id=9` | 404    | `{ "error": "not found" }`                             |
| POST   | `/setup`   | —       | 200    | `{ "ok": true }`                                       |
| GET    | `/setup`   | —       | 405    | `{ "error": "use POST /setup" }`                       |

#### Error Responses

| Condition                        | Status | Body                                                                       |
|----------------------------------|--------|----------------------------------------------------------------------------|
| No Database bound to `main`      | 500    | `{ "error": "no such database" }`                                          |
| `POST /setup` not yet run        | 500    | `{ "error": "relation \"example_users\" does not exist", "code": "42P01" }` |
| `GET /setup` (wrong method)      | 405    | `{ "error": "use POST /setup" }`                                           |

---

### Common Patterns

#### 1. Query through Drizzle

```ts
import { eq } from 'drizzle-orm';
import { openDb } from './db';
import { users } from './schema';

const db = openDb('main');

// All users
const all = await db.select().from(users).orderBy(users.id);

// Single user by id
const [user] = await db.select().from(users).where(eq(users.id, id));
if (!user) return Response.json({ error: 'not found' }, { status: 404 });
return Response.json(user);
```

---

#### 2. Error handling — unwrap `SqlError`

```ts
import { SqlError } from 'fastedge::db/sql';

try {
  const db = openDb('main');
  // … queries …
} catch (error) {
  // Drizzle wraps driver errors; SqlError is the cause.
  const cause = (error as { cause?: unknown }).cause ?? error;
  if (cause instanceof SqlError) {
    return Response.json({ error: cause.message, code: cause.code }, { status: 500 });
  }
  return Response.json({ error: String(error) }, { status: 500 });
}
```

SQLSTATE `42P01` (`undefined_table`) signals that migrations have not been applied. `POST /setup` resolves it.

---

#### 3. Atomic setup with `SqlDatabase.batch`

```ts
import { SqlDatabase } from 'fastedge::db/sql';

export async function setup(name: string): Promise<void> {
  await SqlDatabase.open(name).batch([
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
  ]);
}
```

`batch` runs all statements in a single transaction. The statements are idempotent (`IF NOT EXISTS`, `ON CONFLICT DO NOTHING`), so running setup again is safe.

---

### Gotchas

- **Binding required before first request.** A Database must be bound to the app under the Binding name `main`. Without it every query throws and the app returns `{"error":"no such database"}` with HTTP 500.
- **Table must exist.** A `42P01` SQLSTATE in the error response means `POST /setup` has not run. Run it once after deploy.
- **`db.transaction()` is not supported.** Each Drizzle query is a separate round-trip to the host database; Drizzle's transaction wrapper does not map to a real transaction. For atomic multi-statement work, use `SqlDatabase.batch([{ sql, params? }, …])` directly — it runs in one transaction.
- **json/jsonb double-parse.** The SDK automatically parses `json`/`jsonb` column values into JavaScript values. When using the Drizzle `'all'` row mode (array rows), Drizzle also parses string cells. The `pg-proxy` adapter in `src/db.ts` re-encodes string cells from those columns with `JSON.stringify` so Drizzle's parse round-trips them back correctly, avoiding corruption of JSON strings like `"123"` being parsed into the number `123`.
- **SDK version.** This example targets `drizzle-orm` ~0.44.7 with `@gcoredev/fastedge-sdk-js` ^2.8.0.
- **`"type": "module"` required** in `package.json` for ESM compatibility with `fastedge-build`.

---

### Build Configuration

**`package.json` (key fields)**
```json
{
  "type": "module",
  "scripts": { "build": "fastedge-build -c" },
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0",
    "drizzle-orm": "~0.44.7"
  }
}
```

**`.fastedge/build-config.js`**
```js
const config = {
  type: 'http',
  tsConfigPath: './tsconfig.json',
  entryPoint: 'src/index.ts',
  wasmOutput: 'dist/db-sql.wasm',
};

const serverConfig = { type: 'http' };

export { config, serverConfig };
```

**`tsconfig.json` key options**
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
  }
}
```

Output: `dist/db-sql.wasm`

---

### Related

- SDK API reference — full `fastedge::db/sql` type declarations, `SqlDatabase`, `SqlError`, `SqlValue`
- FastEdge platform overview — Database Bindings, how the host resolves binding names to connection strings
- Build CLI reference — `fastedge-build -c` flag and build-config.js schema
- Databases reference — high-level guide to using SQL databases in FastEdge JS apps
- FastEdge-sdk-rust db_sql example — Rust equivalent with the same `example_users` table, same seed data, and same HTTP routes; useful for comparing language-specific patterns side by side
