<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-17
-->

---
app_type: http
type: example
languages: [js, ts]
capabilities: [db-sql, drizzle, postgresql]
---

# SQL Database with Drizzle (JS)

Queries a PostgreSQL Database bound to the app using Drizzle ORM over the `fastedge::db/sql` host service. The app reads and lists users from a single table, with a setup endpoint that creates the table and inserts sample rows.

The Rust SDK includes an example with the same table schema, column types, sample data, and behaviour; the two can be compared side by side.

---

## File Structure

| File             | Role                                                                     |
| ---------------- | ------------------------------------------------------------------------ |
| `src/index.ts`   | App entry point; routes, error handling, event listener                  |
| `src/db.ts`      | Drizzle `pg-proxy` driver over `SqlDatabase` (the glue layer)            |
| `src/schema.ts`  | Drizzle table schema; TypeScript types for query results                 |
| `src/setup.ts`   | Creates the table and two sample rows via `SqlDatabase.batch`            |

---

## Package

```json
{
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0",
    "drizzle-orm": "~0.44.7"
  }
}
```

Tested with `drizzle-orm` 0.44.7.

---

## Build Configuration

```js
// .fastedge/build-config.js
const config = {
  type: 'http',
  tsConfigPath: './tsconfig.json',
  entryPoint: 'src/index.ts',
  wasmOutput: 'dist/db-sql.wasm',
};

const serverConfig = { type: 'http' };
```

Build command: `npm run build` → `dist/db-sql.wasm`

---

## API: `fastedge::db/sql`

### `SqlDatabase`

**`SqlDatabase.open(name: string): SqlDatabase`**
- Opens the database bound to the app under the given Binding name.
- Synchronous; does not establish a network connection. The host resolves the Binding name to the actual database.
- `name` must match the Binding name configured for the app (e.g. `'main'`).
- Throws if no database is bound under that name.

**`sqlDb.query<T>(sql: string, params: unknown[], options: QueryOptions): Promise<QueryResult<T>>`**
- Executes a single parameterized SQL statement.
- `options.rowMode`:
  - `'object'` — rows as `Record<string, SqlValue>[]`
  - `'array'` — rows as `SqlValue[][]`; result also includes `columns: { typeName: string }[]`
- Returns `{ rows, columns? }`.
- Each call is a separate request to the database (no connection pooling or session state).

**`sqlDb.batch(statements: { sql: string; params?: unknown[] }[]): Promise<void>`**
- Executes multiple statements in one transaction.
- Used for atomic multi-statement work (e.g. DDL + seed inserts).
- Returns `Promise<void>`.

### `SqlError`

Imported from `fastedge::db/sql`.

| Property | Type     | Description                              |
| -------- | -------- | ---------------------------------------- |
| `message`| `string` | Human-readable error description         |
| `code`   | `string` | PostgreSQL SQLSTATE code (e.g. `42P01`)  |
| `kind`   | `string` | Error kind                               |

When Drizzle throws, the `SqlError` is on `error.cause`, not `error` itself.

---

## Drizzle Integration (`src/db.ts`)

Uses the `drizzle-orm/pg-proxy` adapter. The proxy function is called once per Drizzle query.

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

**`method` values and row modes:**
- `'all'` → Drizzle wants rows as arrays; use `rowMode: 'array'`
- other → Drizzle wants rows as objects; use `rowMode: 'object'`

**JSON/JSONB re-encoding:** The SDK already parses `json`/`jsonb` cells into JavaScript values. For `rowMode: 'array'`, string cells in those columns are re-serialized with `JSON.stringify` so Drizzle's own parse step restores them correctly. Without this, a JSON string like `"123"` would be parsed to a number.

---

## Table Schema (`src/schema.ts`)

```ts
export const users = pgTable('example_users', {
  id: bigint('id', { mode: 'number' }).primaryKey(),
  email: text('email').notNull().unique(),
  nickname: text('nickname'),
  created: timestamp('created', { withTimezone: true, mode: 'string' }).notNull().defaultNow(),
  meta: jsonb('meta').$type<{ plan: string }>().notNull().default(sql`'{}'::jsonb`),
});

export type User = typeof users.$inferSelect;
```

---

## Setup (`src/setup.ts`)

`setup(name: string): Promise<void>` — runs in one `SqlDatabase.batch` transaction:

1. `CREATE TABLE IF NOT EXISTS example_users (…)` — idempotent
2. `INSERT … ON CONFLICT (id) DO NOTHING` — inserts two sample rows; safe to call again

**Production caveats:**
- Statements are fixed; it is safe to leave `POST /setup` in an example app.
- In a real app, put schema changes behind authentication or run them from dedicated tooling.
- Do not call `/setup` from several places concurrently.

---

## Routes

### `POST /setup`

Creates the `example_users` table and inserts sample rows.

```
POST /setup
→ 200  {"ok":true}
→ 405  {"error":"use POST /setup"}   (if method is not POST)
```

### `GET /`

Returns all users ordered by `id`.

```
GET /
→ 200  [{"id":1,"email":"ann@example.com","nickname":null,"created":"…+00","meta":{"plan":"pro"}}, …]
```

### `GET /?id=<n>`

Returns a single user by `id`.

```
GET /?id=2
→ 200  {"id":2,"email":"bob@example.com","nickname":"bobby","created":"…+00","meta":{"plan":"free"}}

GET /?id=9
→ 404  {"error":"not found"}
```

---

## Error Responses

| Condition                        | Status | Body                                                                       |
| -------------------------------- | ------ | -------------------------------------------------------------------------- |
| No Database bound to `main`      | 500    | `{"error":"no such database"}`                                             |
| `POST /setup` not run yet        | 500    | `{"error":"relation \"example_users\" does not exist","code":"42P01"}`     |
| `GET /setup` (wrong method)      | 405    | `{"error":"use POST /setup"}`                                              |
| Other `SqlError`                 | 500    | `{"error":"<message>","code":"<SQLSTATE>"}`                                |
| Non-SQL error                    | 500    | `{"error":"<String(error)>"}`                                              |

---

## Common Patterns

### Query through Drizzle

```ts
const db = openDb('main');

// All rows
const allUsers = await db.select().from(users).orderBy(users.id);

// Single row by id
const [user] = await db.select().from(users).where(eq(users.id, id));
if (!user) return Response.json({ error: 'not found' }, { status: 404 });
```

### Error handling (unwrap SqlError from Drizzle)

```ts
try {
  // ...Drizzle query...
} catch (error) {
  const cause = (error as { cause?: unknown }).cause ?? error;
  if (cause instanceof SqlError) {
    return Response.json({ error: cause.message, code: cause.code }, { status: 500 });
  }
  return Response.json({ error: String(error) }, { status: 500 });
}
```

### Atomic multi-statement work

```ts
await SqlDatabase.open('main').batch([
  { sql: 'CREATE TABLE IF NOT EXISTS …' },
  { sql: 'INSERT INTO … ON CONFLICT (id) DO NOTHING', params: [] },
]);
```

---

## Gotchas

- **Binding required before first request.** `SqlDatabase.open('main')` is called per request. If no database is bound under `main`, every request returns `{"error":"no such database"}`.
- **Table must exist.** A `42P01` SQLSTATE means `POST /setup` has not been run.
- **`db.transaction()` is not supported.** Each Drizzle query is a separate request to the database; there is no session. For atomic multi-statement work, use `SqlDatabase.batch([{ sql, params }, …])` instead.
- **JSON/JSONB double-parse.** The SDK parses `json`/`jsonb` cells before Drizzle sees them. `src/db.ts` re-encodes them for the `'all'` row mode so Drizzle's parse is a no-op. This is handled in the glue layer; application code does not need to account for it.
- **Do not describe how to create the Binding.** This is out of scope for this example; it is performed in the FastEdge platform, not in app code.

---

## Deployment Prerequisites

1. Create a PostgreSQL Database in the FastEdge platform.
2. Bind it to the app under the Binding name `main`.
3. Deploy the app.
4. Run `POST /setup` once to create the table and seed sample rows.

---

## See Also

- fastedge::db/sql host service reference
- Rust SDK db_sql example (same table, data, and behaviour)
- SqlDatabase batch reference
- Drizzle ORM pg-proxy adapter documentation
