##### In-depth

Each chunk will include a comment explaining the reason why it was created:

| Reason                | Format                                                                 | Description                                                                                       |
| --------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| 用户定义的入口 | `User-defined Entry: [Entry-Module-Id: <path>] [Name: <name>]` | 在构建配置中显式指定的入口点 |
| 动态入口 | `Dynamic Entry: [Entry-Module-Id: <path>] [Name: <none>]` | 由 `import()` 表达式创建的 chunk |
| Common Chunk          | `Common Chunk: [Shared-By: <entry1>, <entry2>, ...]`                   | Shared modules extracted for multiple entries                                                     |
| Manual Code Splitting | `ManualCodeSplitting: [Group-Name: <name>]`                            | Chunk created by [`output.codeSplitting`](/reference/OutputOptions.codeSplitting) option          |
| Preserve Modules      | `Enabling Preserve Module: [User-defined: <bool>] [Module-Id: <path>]` | Per-module chunk from [`output.preserveModules`](/reference/OutputOptions.preserveModules) option |

当 Rolldown 优化掉空的外观 chunk（自身不包含任何模块的入口 chunk）时，目标 chunk 会包含 `Eliminated Facade Chunk: [Chunk-Name: <name>] [Entry-Module-Id: <path>] [Reason: <reason>]`。

启用 [`entriesAware`](/reference/TypeAlias.CodeSplittingGroup#entriesaware) 时，手动分割的 chunk 还会列出加载它的入口：`[Entries: <entry1>, <entry2>, ...]`。
