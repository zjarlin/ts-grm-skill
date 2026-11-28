# ts-grm 核心接线参考

以下片段按 ts-grm 文档的 0.0.14 API 整理。`@ts-grm/core` 和 `@ts-grm/sql` 应保持同一版本。

## 最小模型、视图与查询

```ts
import { dto, model, prop } from '@ts-grm/core'
import { sqlClient } from './infra/db'

const BookStore = model('BookStore', 'id', class {
  id = prop.i64()
  name = prop.str(100)
})

const Book = model('Book', 'id', class {
  id = prop.i64()
  name = prop.str(50)
  edition = prop.i32()
  price = prop.num(10, 2)
  store = prop.m2o(BookStore).nullable()
})

const BookView = dto.view(Book, c => [
  c.id,
  c.name,
  c.price,
  c.store.with(c => [c.id, c.name]),
])

const rows = await sqlClient.createQuery(Book, (q, book) => {
  q.where(book.price.gt(40))
  q.orderBy(book.price.desc())
  return q.select(book.fetch(BookView))
}).fetchList()
```

`Book.store` owns the foreign key. A reverse collection, if needed, is declared on the target as `prop.o2m(Book).mappedBy('store')`; it does not create another column.

## Local PostgreSQL client

```ts
import { EntityManager } from '@ts-grm/core'
import { newSqlClient, PostgresDriver } from '@ts-grm/sql'
import { Pool } from 'pg'
import { Book, BookStore } from '../models/book'

const pool = new Pool({ connectionString: process.env.DATABASE_URL })
const entityManager = EntityManager.combine(Book, BookStore)
export const sqlClient = newSqlClient(
  new PostgresDriver(pool),
  { entityManager },
)
```

For a compiled model directory, replace `combine(...)` with `EntityManager.of(baseDir, './dist/models/book.js')`. `createSchema()` requires the client to carry an entity manager.

## DDL generation and transaction

```ts
const schema = await sqlClient.createSchema()
console.log(schema.creationSqlArray.join('\n\n'))
// Do not call schema.execute() in a migration path: it drops first and rebuilds.

await sqlClient.execute(async tx => {
  // use tx for all work that must commit or roll back together
})
```

## Optional patches

```ts
// src/infra/patches.ts
import { applyPatches } from 'ts-grm-patches'
applyPatches()
```

Import `./infra/patches` before model modules. If dialect-specific functions or `autoGroupBy()` are needed, use `ts-grm-patches/postgres`'s `newSqlClient`; otherwise native `@ts-grm/sql` remains sufficient.

## Common expression forms

```ts
book.id.eq(3)
book.price.between(30, 80)
book.name.ilike('sql')
book.id.in(1, 2, 3)
book.price.gteIf(filters.min) // omitted when null/undefined
q.where(book.price.gt(50), book.price.lt(80))
```

The full reference covers aggregates (`dsl.count`, `dsl.sum`), subqueries, CTEs, collection operators, and advanced shaping. Use the source docs rather than guessing overloads when a query uses those features.
