---
name: ts-grm
description: "Use when designing, implementing, reviewing, or debugging TypeScript data access with ts-grm: model/prop declarations, DTO views, typed query DSL, SQL clients, schemas, transactions, filters, or ts-grm-patches."
metadata:
  short-description: "Build with ts-grm"
---

# ts-grm

ts-grm is a type-driven TypeScript data-access framework. Treat the model as the database shape and a `dto.view` as the exact shape requested by a query. Query results are DTOs; do not introduce entity instances, lazy-loading state, reflection, or a code-generation step.

## Choose the integration mode

- In the ts-grm documentation sandbox, import the prepared `sqlClient` from `./infra/sql-client`. The browser owns a local PGlite database; use `schemaClient` for an in-memory `EntityManager`, and never assume a filesystem or a server connection. Read [sandbox-runtime.md](references/sandbox-runtime.md) when moving a sandbox example into a project.
- In a local application, install matching `@ts-grm/core` and `@ts-grm/sql` versions, construct a driver-backed client with `newSqlClient`, and pass an `EntityManager` when using `createSchema()` or model discovery. Read [core-api.md](references/core-api.md) for the canonical wiring.
- `ts-grm-patches` is optional. It adds expression chaining, dialect clients, filters, and column metadata; it does not replace the native core. Call `applyPatches()` before importing model modules, then use the dialect-specific client only when those enhancements are required.

## Implement models and views

1. Declare models with `model(name, primaryKeyProperty, class { ... })`; each class field is a column. Use `prop.i8/i16/i32/i64`, `prop.num`, `prop.str`, `prop.text`, `prop.bool`, `prop.dt`, `prop.json/jsonb`, `prop.enum`, or `prop.embedded`. Add `.nullable()` deliberately. Use `i64().asString()` when bigint values can exceed JavaScript's safe integer range.
2. Put the foreign key on the owning side: `prop.m2o(Target).nullable()` creates a nullable many-to-one; pair a reverse collection with `prop.o2m(Source).mappedBy("ownerProperty")`. The `mappedBy` value must be the real owning property name. Definitions may refer to models declared later because model resolution is lazy.
3. Declare `dto.view(Model, c => [...])` for every read shape. Select scalar properties, `c.$allScalars`, reference keys such as `c.storeId`, and nested associations with `c.store.with(...)` or collection `.with(...)`. Avoid returning a model directly; the view controls both SQL projection and the inferred DTO type.

## Build and execute queries

Start with `sqlClient.createQuery(Model, (q, table) => { ... })`. Add `q.where(...)`, `q.orderBy(...)`, grouping, or pagination before the final `q.select(...)`. Conditions are expressions on table properties (`book.price.gt(40)`, `book.name.ilike("sql")`), not object-shaped filters. Use `dsl.and/or/not` when composing predicates and `xxxIf` methods for optional input values.

Use `table.fetch(View)` for a DTO projection, then choose exactly one terminal method:

- `fetchList()` for many rows;
- `fetchRequired()` for exactly one row (throws on zero or multiple);
- `fetchOptional()` for zero or one row;
- `fetchPage({ pageNo, pageSize })`, `fetchRange({ limit, offset })`, or `fetchCount()` when that is the stated result contract.

Keep pagination deterministic by ordering on a stable key. Do not write a `fetchOne()` call; it is not the ts-grm API.

## SQL, schema, and transactions

- PostgreSQL wiring is `newSqlClient(new PostgresDriver(pool), { entityManager })`; use the driver matching the database for other dialects. Keep the core and SQL package versions aligned.
- `EntityManager.combine(...models)` is the in-memory form for scripts/tests. `EntityManager.of(baseDir, compiledModelPaths...)` is the filesystem form for an application.
- `createSchema()` returns `creationSqlArray`, `deletionSqlArray`, and `toString()`; it generates DDL. Treat `schema.execute()` as a destructive rebuild that drops existing tables first. For production evolution, hand the creation statements to a migration tool instead of executing a rebuild.
- Use `sqlClient.execute(fn)` for the default `REQUIRED` transaction, or pass the documented propagation/isolation/timeout options. Keep writes and dependent reads in the same transaction callback.
- Attach `filterManager` when every query for an entity needs a global condition such as soft delete or tenant isolation. Prefer the filter mechanism over repeating a predicate in each query.

## Review and debugging checklist

- Check that each selected field exists on the model and that the DTO view contains every field the caller needs.
- Check nullable associations and the result shape (`null` object versus array) before adding application-level assertions.
- Check that the owning side and `mappedBy` agree, and that entity discovery includes association targets.
- Inspect generated SQL and parameters when diagnosing joins, batch loading, pagination, or dialect behavior.
- Keep sandbox-only imports (`./infra/sql-client`, `globalThis.__tsgrmPgPool`) out of production application code.
- Verify the installed package version before using newer APIs. The source documentation linked below targets the 0.0.14 API and explicitly marks save/Input runtime behavior as unavailable.

Canonical source: [ts-grm documentation](https://ts-grmd.guico.top/docs/about/sandbox) and its [full LLM reference](https://ts-grmd.guico.top/llms-full.txt).
