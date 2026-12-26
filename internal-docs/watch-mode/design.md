# 监听模式 — 设计与原则

> **实现**——actor 架构、API 合约、状态机、
> 去抖动、事件生命周期、NAPI 桥接以及迁移状态：见
> [implementation.md](./implementation.md)。

## 概要

监听模式会监视源文件，并在检测到变更时自动重新构建。`rolldown_watcher` crate 是基础，采用简洁的基于 actor 的架构。本文档记录了指导该设计的原则以及尚未解决的问题；具体机制见
[implementation.md](./implementation.md)。

## 设计原则

- **JS API 与 Rollup 保持一致** — TypeScript 层的表现（事件、选项、插件钩子、生命周期顺序）应当与 Rollup 的行为一致，除非存在技术原因不允许。任何差异都会被明确记录。
- **close 可重入** — 监听器事件监听函数可以调用并等待 `watcher.close()`。`close` 的 Promise 仍然表示清理已完成；协调器不能通过仅仅把请求入队后就解析它来规避死锁。
- **Rust 代码遵循 Rust 习惯** — Rust 核心应当具有原生感：由所有权驱动、使用枚举状态机、基于 trait 的可扩展性，除架构所需之外不应有不必要的 `Arc`/`Mutex`。
- **如果 `load` 钩子返回的模块 ID 是文件，则会监听该模块** — Rollup 4 监听它自行读取的模块文件（[rollup#5150](https://github.com/rollup/rollup/pull/5150)）以及输出资源的 `originalFileName`（`src/utils/FileEmitter.ts`）。它不会监听由 `load` 钩子返回代码的模块：插件必须调用 `this.addWatchFile`。Rolldown 监听相同的文件，对于由 `load` 钩子返回代码的模块，如果 ID 是不含 `?` 的绝对路径且文件存在，也会监听其文件。原因如下：
  - 在打包开发模式下，Rolldown 的监听器是文件变更的唯一来源。如果插件忘记调用 `addWatchFile`，该文件的 HMR 就会失效且不会报错。Vite 的 `vite:asset` 在导入图片时就存在这种情况（[#9730](https://github.com/rolldown/rolldown/issues/9730)）。
  - Rollup 在 4.0 之前会监听每个模块 ID。后来停止这样做，是因为一些不指向文件的 ID 被传给了监听器：`/vite.svg` 曾导致 Windows 上的 chokidar 崩溃（[rollup#5013](https://github.com/rollup/rollup/issues/5013)）。文件检查会过滤掉这些 ID，`rolldown_fs_watcher` 也会跳过无法添加的路径。
  - 开销：对于由 `load` 钩子提供代码的每个模块，最多调用一次 `metadata`，且仅在读取监听文件列表时调用；当插件忽略文件内容时，还会多一次不产生新结果的重新构建。
- **整个栈保持一致的命名** — Rollup 定义了规范的事件/概念名称（例如 `BUNDLE_START`/`BUNDLE_END`）。Rust 侧应使用相同术语，以便在 NAPI 边界形成清晰的一一映射，避免在脑中做额外翻译。

## 未解决的问题

- **构建不应阻塞协调器循环** —— 当前协调器会在构建上直接 `await`，从而阻塞整个事件循环。开发引擎（`BundleCoordinator`）通过对构建使用 `tokio::spawn` 解决了这一点——协调器循环在构建运行期间仍能对消息保持响应。在 `Close` 时，开发引擎仍会等待正在进行的构建优雅完成，但关键在于它会立即接收该消息，而不是被阻塞。监听器应遵循相同模式——启动构建、接收完成消息回传，并在构建期间保持循环可自由处理事件。

- **并行任务构建** —— `watch([configA, configB])` 会按顺序构建任务（与 Rollup 一致），而分别调用 `watch(configA); watch(configB)` 则会并行运行它们（不同的协调器）。这意味着顺序执行并不是一个有意义的保证——用户只需将调用拆开，就能轻易切换到并行模式。我们是否应该也在单个协调器内并行化任务？

- **共享的 FsWatcher 与每个任务独立的 FsWatcher** — 当前每个 `WatchTask` 都拥有自己的 `FsWatcher`。如果两个任务监视同一个文件，那么在操作系统层面会对它进行两次监视。协调器级别的单个共享 `FsWatcher` 可以对监视进行去重，并减少操作系统资源的使用。添加文件很简单。取消监视（尚未实现）则需要跨任务协调——只有在没有任务需要某个文件时，才能取消对它的监视（可以使用引用计数，或检查所有任务监视集的并集）。由于取消监视目前尚未实现，共享 watcher 在当前阶段实际上更简单。

- **watch 文件不会在构建之间持久化** —— `bundler.watch_files()` 返回的是最近一次构建的监视集，但这个集合不会在构建之间持久保存。对于完整重建来说这没问题（每次构建都会生成完整集合）。但对于增量构建，只有部分模块会被重新处理，因此增量构建的 `watch_files()` 会是不完整的——它不会包含那些未被重新访问的模块中的文件。监视集合需要在构建之间累积/持久化，而不是每次都替换。

## 相关内容

- [implementation.md](./implementation.md) — 监听模式实现总览
- [rust-bundler](../rust-bundler/implementation.md) — Core Bundler 结构与 `Bundle.close()` 设计
- [rust-classic-bundler](../rust-classic-bundler/implementation.md) — Rollup API 兼容封装
- [module-id](../module-id/implementation.md) — Module ID、路径身份与规范化
- [#6482](https://github.com/rolldown/rolldown/issues/6482) — 监听模式问题汇总（跟踪所有已知 bug）。
