#### 深入了解

Rolldown 在底层使用 Oxc 进行转换。

将 `transform.target` 设置为 `es2026` 等具体目标时，Rolldown 会将标准装饰器和自动访问器降级转换为兼容语法。使用 `esnext` 或未设置目标时，会保留这些语法。将 `transform.decorator.lower` 设为 `true` 可始终执行降级转换，设为 `false` 则保留语法以便后续转换。启用 `transform.decorator.legacy` 时，它具有更高优先级。

请为装饰器使用默认的运行时辅助函数。Babel 的外部辅助函数无法提供 Oxc 需要的所有辅助函数。
