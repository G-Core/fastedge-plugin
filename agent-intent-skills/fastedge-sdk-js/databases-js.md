# Synthesis Instructions: databases-js.md

> For shared cross-referencing rules, extraction rules, and accuracy constraints see [_docs-pattern-base.md](./_docs-pattern-base.md)

## Target file
`plugins/gcore-fastedge/skills/fastedge-docs/reference/databases-js.md`

## Audience
AI agents helping developers query a Database (PostgreSQL) bound to a FastEdge JavaScript/TypeScript app with `fastedge::db/sql`.

## Output goal
A reference agents use to open a bound Database, run queries and batches with the right placeholders and types, handle `SqlError` and SQLSTATE codes, and use Drizzle. Source: `docs/DATABASE.md`.

## Required sections (in this order)

1. **Overview** — a Database is bound to the app by a Binding name (for example `"main"`); the binding is part of the app's configuration, outside the code; the host holds the connection details, so the app never sees credentials or a connection string. The interface is dialect-neutral, the bound Database is PostgreSQL, so SQL, placeholders (`$1`, `$2`, ...) and error codes are PostgreSQL's. Include the import line (`import { SqlDatabase, SqlError } from 'fastedge::db/sql'`) and the `/// <reference types="@gcoredev/fastedge-sdk-js" />` line.

2. **`SqlDatabase`** — `SqlDatabase.open(name)` (synchronous; throws `SqlError` with `kind: 'config'` when nothing is bound to `name`), `query` (one auto-committed statement, positional params) and `batch` (several statements in one transaction: all commit or none; one result per statement, in order). Keep the signatures and parameter tables from the source.

3. **Ordering and concurrency** — calls start immediately and run concurrently with each other and with `fetch`; `Promise.all` of several queries takes about one round trip; await a write before relying on it; use `batch` for ordered or atomic work.

4. **Types** — `SqlQueryOptions`, `SqlStatement`, `SqlResult`, `SqlColumn`, `SqlParam`, `SqlValue`, `SqlJson`, with the source's type-mapping tables reproduced exactly. Do not add types or mappings the source does not list.

5. **Errors** — `SqlError` fields and the `SqlErrorKind` table (`config`, `access-denied`, `connection`, `timeout`, `limit`, `query`, `internal`), copied from the source. Keep the note that a `timeout` may or may not have applied the statement.

6. **Reading the SQLSTATE** — check `instanceof SqlError`, then compare `code` as a string (for example `'42P01'`, `'23505'`). There is no module of SQLSTATE constants. Keep the source's example.

7. **Example** — the source's complete example handler.

8. **Using Drizzle** — the `drizzle-orm/pg-proxy` driver with `SqlDatabase.query` as the proxy callback, the `rowMode` handling and the json/jsonb re-encode, kept verbatim from the source. Include the three notes: schema changes need care (the example creates its table with `POST /setup`), `db.transaction()` is not supported (use `SqlDatabase.batch`), and database errors arrive as `SqlError` in Drizzle's `error.cause`.

## What to exclude
- How a Database is created, how a Binding is attached to an app, or any portal or API steps — the source does not cover them; do not invent them. Say only that the binding is part of the app's configuration.
- Any database other than PostgreSQL, and any `fastedge::db` module other than `sql`.
- Local debugging of the Database: the source does not cover it.

## Quality bar
Signatures, the type-mapping tables and the error-kind table must match the source verbatim. Placeholders are `$1`, `$2`, ... — never `?`. Do not claim transactions beyond `batch`.
