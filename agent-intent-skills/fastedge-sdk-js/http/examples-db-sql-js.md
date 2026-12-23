# Synthesis Instructions: examples-db-sql-js.md

> For shared output format, sections, extraction rules, and exclusions see [_docs-pattern-http.md](./_docs-pattern-http.md)

## Target file
`plugins/gcore-fastedge/skills/fastedge-docs/reference/http/examples-db-sql-js.md`

## Example-specific extraction hints
- API focus: `import { SqlDatabase, SqlError } from 'fastedge::db/sql'`; `SqlDatabase.open('main')` (synchronous), `.query(sql, params, options)`, `.batch([{ sql, params }, …])`; Drizzle through the `pg-proxy` driver (`src/db.ts`)
- Show the example's routes and responses as in its README (`GET /`, `GET /?id=2`, `GET /?id=9` → 404, `POST /setup`) and its error-response table
- Common patterns (pull from the example):
  1. **Query through Drizzle** — `db.select().from(users).where(eq(users.id, id))`
  2. **Error handling** — unwrap `error.cause`, check `instanceof SqlError`, return `cause.code` (SQLSTATE, e.g. `42P01` undefined table). State that a `SqlError` carries `kind` (the error category) as well as `code`, and that `message`, `kind` and `code` are properties of that `SqlError` instance (the example's local variable `cause`), not of a nested `cause` property
  3. **Atomic setup** — `POST /setup` runs `CREATE TABLE IF NOT EXISTS` and the sample `INSERT` in one `SqlDatabase.batch`
- Gotchas:
  - A Database must be bound to the app under the Binding name `main` first; without it every request fails with `no such database`
  - The table must exist: a `42P01` error means `POST /setup` has not run
  - `db.transaction()` is not supported (each query is a separate request to the Database); use `SqlDatabase.batch` for atomic work
  - The SDK already parses json/jsonb cells; `src/db.ts` re-encodes string cells of those columns so Drizzle's own parse restores them
  - Do not describe how the Binding is created; the example does not cover it
- Show `.fastedge/build-config.js` complete as in the example, including `serverConfig` and the final `export { config, serverConfig };` line
- Mention that the Rust SDK has an example with the same table, data and behaviour, without linking to it
- End the Setup section with this sentence: "`POST /setup` takes no input and its statements are fixed, so it is safe to leave in this example." Then the README's caveats: `POST /setup` takes no input and its statements are fixed, so it is safe to leave in an example, but in a real app put schema changes behind authentication or run them from your own tooling, and do not call it from several places at once
