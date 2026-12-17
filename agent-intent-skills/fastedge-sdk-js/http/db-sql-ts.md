# Synthesis Instructions: db-sql-ts.md

> For shared output format, sections, extraction rules, and exclusions see [_scaffold-blueprint-http.md](./_scaffold-blueprint-http.md)

## Target file
`plugins/gcore-fastedge/skills/scaffold/reference/http/db-sql-ts.md`

## Frontmatter
```yaml
type: feature
app_type: http
languages: [typescript]
capabilities: [database, sql, postgres, drizzle]
base_skeleton: http-base
source_example: FastEdge-sdk-js/examples/db-sql
```

## Example-specific extraction hints
- Extract the Database API usage: `import { SqlDatabase, SqlError } from 'fastedge::db/sql'`; the binding name `"main"` is resolved by the host, the app never sees connection details
- Include the complete content of `src/db.ts` (Drizzle `pg-proxy` driver over `SqlDatabase.query`), `src/schema.ts`, `src/setup.ts` and `src/index.ts`
- Dependencies to Add: take `drizzle-orm` (and any other runtime dependency) with the exact versions from the example's `package.json`; do not change the versions
- Preserve the `POST /setup` route (405 for other methods) that runs its fixed statements in one `SqlDatabase.batch`; in Build Notes say it is safe in an example, but in a real app it belongs behind authentication or in the developer's own tooling
- Preserve the `catch` that unwraps `error.cause` and checks `instanceof SqlError`, returning `error.code` (the SQLSTATE)
- Build Notes: include `.fastedge/build-config.js` and `tsconfig.json`; say the app needs a Database bound under the Binding name `main` before it works, and that `db.transaction()` is not supported (use `SqlDatabase.batch`)
- Placeholders are PostgreSQL's (`$1`, `$2`, ...)
- "When to Use" hint: user wants to read or write a PostgreSQL database from a FastEdge TypeScript app, with or without an ORM (Drizzle)
