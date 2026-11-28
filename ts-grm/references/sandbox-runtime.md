# 文档沙盒运行时

`https://ts-grmd.guico.top/docs/about/sandbox` 的工作区不是普通 Node 项目。数据库是浏览器内的 PGlite，文件系统和服务器连接由站点托管。示例默认有以下只读文件：

- `infra/sql-client.ts`：原生 `sqlClient`、组合模型的 `schemaClient`、实体过滤用 `createFilteredClient`、按需加载补丁 client 的 `loadPatchesClient`；
- `infra/patches-client.ts`：连接同一份 PGlite 的 `patchesClient`；
- `main.ts`：当前章节示例入口。

平台入口的核心形状如下，生产项目不能复制 `globalThis.__tsgrmPgPool`：

```ts
import { EntityManager } from '@ts-grm/core'
import { newSqlClient, PostgresDriver, type FilterManager } from '@ts-grm/sql'

const driver = () => new PostgresDriver((globalThis as any).__tsgrmPgPool)
export const sqlClient = newSqlClient(driver(), {})

export function schemaClient(...models: any[]) {
  return newSqlClient(driver(), {
    entityManager: (EntityManager.combine as (...xs: any[]) => EntityManager)(...models),
  })
}

export function createFilteredClient(options?: { filterManager?: FilterManager }) {
  return newSqlClient(driver(), { filterManager: options?.filterManager })
}
```

迁移沙盒示例时：

1. 保留 `model/prop/dto` 和查询主体；
2. 把 `./infra/sql-client` 换成项目自己的 client；
3. 把模型放到正常源码目录，并用 `EntityManager.combine` 或 `EntityManager.of` 接线；
4. 若示例依赖 `patchesClient`，先安装并执行 `applyPatches()`，再导入模型；
5. 把 seed 数据、数据库重置按钮和结果面板行为改成本地测试/迁移流程。

沙盒中的 `schemaClient(...models)` 仅用于演示内存模型的 DDL 生成。`createSchema()` 生成脚本；不要在教程示例中执行重建，因为 `schema.execute()` 的顺序是先删除再创建。
