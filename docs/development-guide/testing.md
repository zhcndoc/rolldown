# 测试

## 快速指南

:::tip 简而言之
运行 `just test-update` 来运行所有 Rust 和 Node.js 测试，并自动更新快照
:::

我们有两组测试套件：一组用于 Rust，另一组用于 Node.js。

:::warning 你应该遵守的测试原则

1. 当添加带选项的新功能时，如果可能，请始终确保在 JavaScript 侧添加相关测试。

这里有一些关于如何选择测试技术的细节 [细节](#how-to-choose-test-technique)
:::

- `just test` 用于运行所有测试。
- `just test-update` 用于运行所有测试并自动更新快照
- `just test-rust` 用于运行所有 Rust 测试。
- `just test-node` 用于运行所有 Node.js 测试。
- `just test-node-rolldown` 用于仅运行 Rolldown 的 Node.js 测试。
- `just test-node-rollup` 用于仅运行 Rollup 的测试。

## 概念

测试是 Rolldown 开发过程中的关键部分。随着我们添加新功能和进行更改，它帮助我们确保打包器的正确性、稳定性和性能。

由于 Rolldown 的本质是一个 **bundler**，我们更倾向于使用覆盖端到端场景的集成测试，而不是测试单个组件的单元测试。这使我们能够验证整个打包过程是否按预期工作，从输入文件到输出包。

通常，我们使用两种类型的测试：

- 数据驱动测试：测试运行器会查找符合特定约定（例如文件夹结构、文件命名）的测试用例并自动运行它们。这是我们添加新测试的主要方式。
- 手动测试：对于无法轻松以数据驱动方式表达的更复杂场景，我们会编写手动测试代码来设置测试环境、使用特定选项运行打包器，并以程序方式验证输出。

## Rust

我们使用 Rust 内置的测试框架来编写和运行测试。测试用例存放在 `crates/rolldown/tests` 文件夹中。

### 数据驱动测试

数据驱动测试用例是一个包含 `_config.json` 文件的文件夹。测试运行器会从 `_config.json` 读取配置，打包输入文件，并执行输出文件以验证行为。

`_config.json` 包含测试套件的配置。如果一切正常，你应该能够在编辑 `_config.json` 时获得自动补全，这是由于[配置](https://github.com/rolldown/rolldown/blob/main/.vscode/settings.json#L40-L43)的作用。

对于所有可用选项，你可以参考

- [打包器选项](https://github.com/rolldown/rolldown/blob/100c6ee13cef9c50529b8d6425292378ea99eae9/crates/rolldown_common/src/inner_bundler_options/mod.rs#L53)
- [JSON Schema 文件](https://github.com/rolldown/rolldown/blob/main/crates/rolldown_testing/_config.schema.json)

#### 数据驱动测试做什么？

- 它会生成构建产物的快照，包括：
  - 打包后的输出文件
  - 打包过程中发出的警告和错误

- 如果 `_test.mjs` 不存在，则在 Node.js 环境中运行输出文件以验证运行时行为。你可以把它理解为运行 `node --import ./dist/entry1.mjs --import ./dist/entry2.mjs --import ./dist/entry3.mjs --eval ""`。

- 如果存在 `_test.mjs`，则运行它以验证更复杂的行为。

#### 提示

- 当你运行 Rust 测试时，快照会自动更新。不需要额外命令。

#### 功能完整的数据驱动测试

`_config.json` 有其局限性，因此我们也支持直接使用 Rust 编写测试。你可以参考

[`crates/rolldown/tests/rolldown/errors/plugin_error`](https://github.com/rolldown/rolldown/blob/86c7aa6557a2bb7eef03133b148b1703f4e21167/crates/rolldown/tests/rolldown/errors/plugin_error)

它本质上只是用 Rust 代码替换 `_config.json`，由 Rust 代码直接配置打包器。其余部分的工作方式与数据驱动测试相同。

#### esbuild

Rolldown 也会运行源自 esbuild 打包器测试套件的测试，以验证兼容性。这些测试位于 `crates/rolldown/tests/esbuild`。

`scripts` 目录包含用于管理 esbuild 测试的工具：

- **`gen-esbuild-tests`** - 从 esbuild 的 Go 测试文件生成测试用例。
- **`esbuild-snap-diff`** - 将 Rolldown 的输出快照与 esbuild 的预期输出进行比较。它会生成差异报告和兼容性统计信息，帮助跟踪 Rolldown 的行为与 esbuild 的接近程度。

  该脚本会在 `scripts/src/esbuild-tests/snap-diff/summary/` 中生成汇总 markdown 文件，并在 `scripts/src/esbuild-tests/snap-diff/stats/stats.md` 中生成整体统计信息。

可以通过在文件夹名前加上 `.` 来跳过测试用例（例如 `.test_case_name`）。被跳过的测试必须在 `scripts/src/esbuild-tests/reasons.ts` 中记录原因。

#### HMR 测试

如果测试用例目录中存在任何名为 `<name>.hmr-<step>.<ext>` 的文件，例如 `main.hmr-0.js` 或 `tsconfig.hmr-1.json`，则测试会通过开发引擎以 HMR 模式运行。

##### HMR 编辑文件

- 匹配 `*.hmr-<step>.*` 模式的文件称为 **HMR 编辑文件**。
- 这些文件表示对源文件的更改。如果编辑文件对应的源文件尚不存在，就会添加该源文件。
- `hmr-` 后的数字是变更的**步骤编号**，从 0 开始。例如，`main.hmr-1.js` 会在**步骤 1** 中替换 `main.js`。

##### 测试如何工作

1. 所有非 HMR 文件都会被复制到一个临时目录。
2. 开发引擎使用这些文件进行初始构建。
3. 一个 Node.js 进程像单个浏览器标签页那样运行构建输出，这就是**测试客户端**（`crates/rolldown_testing/src/hmr_test_client.rs` 和 `hmr-client-driver.js`）。在所有步骤中，客户端都保持运行。
4. 在步骤 0 中，带 `.hmr-0.` 的文件会覆盖临时目录中对应的文件。引擎将更新推送给客户端。客户端像 Vite 客户端一样遍历模块图，从 `DevEngine::render_patch` 拉取所需代码。随后应用热更新。
5. 步骤 1、2 及后续步骤重复上述过程。

快照针对每个步骤展示更新内容、客户端的每次拉取（解码后的请求和补丁代码）以及客户端的执行结果。

:::details 示例

如果测试文件夹包含这些文件：

- `main.js`
- `sub.js`
- `main.hmr-0.js`
- `sub.hmr-0.js`
- `sub2.hmr-1.js`

测试将按以下步骤进行：

1. **初始构建**：`main.js`、`sub.js`
2. **步骤 0**：
   - `main.js` 被 `main.hmr-0.js` 替换
   - `sub.js` 被 `sub.hmr-0.js` 替换
3. **步骤 1**：
   - `main.js` 和 `sub.js` 保持步骤 0 时的状态
   - 使用 `sub2.hmr-1.js` 的内容添加 `sub2.js`

:::

##### 运行测试客户端的测试夹具所需遵循的规则 {#rules-for-fixtures-that-run-the-test-client}

- 将检查放在入口的 `process.on('beforeExit', ...)` 处理程序中。客户端在最后一步后结束，因此检查可以看到所有热更新完成后的状态。如果退出码不为 0，则提前返回，以便显示失败步骤自身的错误。
- 进程必须能够自行退出。`setInterval` 等持续运行的定时器会使进程一直存活，测试在等待较长时间后会因“the client did not exit”而失败。
- 不支持 `_test.mjs` 和 `_test.cjs`。只要其中一个文件存在，测试就会触发 panic。
- 如果客户端决定完全重新加载，则视为测试失败，因为需要执行的测试夹具检查的是热更新。服务器要求的重新加载（拉取失败或返回 Reload 响应）会被记录下来，下一次成功构建会启动一个新客户端。
- 同时执行的 `import()` 调用可以按任意顺序拉取代码，导致每次运行的快照不同。请依次执行这些调用。

设置 `"expectExecuted": false` 后不会运行客户端。测试框架会为每个 `Changed` 更新执行一次拉取：该请求表明已执行上一次完整构建的所有模块，且不持有任何工厂函数。快照仍会显示补丁代码。

`_config.json` 中 `dev` 下的选项可以更改这些步骤：

- `fullBuildAfterSteps` — 在列出的每个步骤之后运行完整构建。构建成功后，客户端重新加载其输出。
- `lostPushSteps` — 客户端收不到所列步骤的更新，模拟连接短暂中断的情形。下一次拉取会携带旧的代次编号，因此服务器会返回补齐更新的响应或 Reload。
- `ensureLatestBuildOutputForEachStep` — 每个步骤之后，都等待构建输出更新到最新状态，让快照显示每次构建。
- `checkStateParity`（默认为 `true`）— 每个步骤之后，将扫描状态与对相同文件重新执行完整构建得到的状态进行比较。

### 手动测试

对于无法轻松用数据驱动方式表达的更复杂场景，我们会编写手动测试代码来设置测试环境、使用特定选项运行打包器，并以程序方式验证输出。

这里没什么特别的，基本上就是编写正常的 Rust 测试代码，使用 Rolldown 来执行打包和验证。

### test262 集成测试

Rolldown 集成了 [test262](https://github.com/tc39/test262) 测试套件，以验证 ECMAScript 规范符合性。只运行 `test/language/module-code` 下的测试用例，因为其他测试用例应由 Oxc 侧覆盖。

在设置项目时，运行 `just setup` 后应该已经初始化了 git 子模块，但你还应该在运行集成测试之前执行 `just update-submodule` 来更新该子模块。

你可以使用以下命令运行 test262 集成测试：

```shell
TEST262_FILTER="attribute" cargo test --test integration test262_module_code -- --no-capture
```

- `TEST262_FILTER` 允许你按名称过滤测试（例如 `"attribute"`）。如果省略此环境变量，将运行所有测试用例。注意，如果设置了该环境变量，将不会更新结果快照。
- `--no-capture` 选项会显示所有测试输出。

预期会失败的测试用例列在 [`crates/rolldown/tests/test262_failures.json`](https://github.com/rolldown/rolldown/blob/main/crates/rolldown/tests/test262_failures.json) 中。

## Node.js

Rolldown 使用 [Vitest](https://vitest.dev/) 来测试 Node.js 侧代码。

位于 `packages/rolldown/tests` 的测试用于测试 Rolldown 的 Node.js API（即 NPM 上发布的 `rolldown` 包的 API）。

- `just test-node-rolldown` 将运行 rolldown 测试。
- `just test-node-rolldown --update` 将运行测试并更新快照。

### 数据驱动测试

数据驱动测试位于 `packages/rolldown/tests/fixtures`。

数据驱动测试用例是一个包含 `_config.ts` 文件的文件夹。测试运行器会从 `_config.ts` 读取配置，打包输入文件，并将输出与预期结果进行验证。

### 手动测试

这里也没什么特别的，基本上就是编写正常的 JavaScript/TypeScript 测试代码，使用 Rolldown 来执行打包和验证。

### 运行特定文件的测试

要运行特定文件的测试，你可以使用

```shell
just test-node-rolldown test-file-name
```

例如，要运行 `fixtures.test.ts` 中的测试，可以使用 `just test-node-rolldown fixture`。

### 提示

#### 运行特定测试

要运行特定测试，你可以使用

```shell
just test-node-rolldown -t test-name
```

`fixtures.test.ts` 中的测试按文件夹命名。`tests/fixtures/resolve/alias` 对应的测试名为 `resolve/alias`。

要运行 `tests/fixtures/resolve/alias` 测试，你可以使用 `just test-node-rolldown -t resolve/alias`。

:::info

- `just test-node-rolldown -t aaa bbb` 与 `just test-node-rolldown -t "aaa bbb"` 不同。前者将运行名称包含 `aaa` 或 `bbb` 的测试，而后者将运行名称包含 `aaa bbb` 的测试。

- 如需更高级的用法，请参考 https://vitest.dev/guide/filtering。

:::

## 开发服务器测试

[`@rolldown/test-dev-server`](https://github.com/rolldown/rolldown/tree/main/packages/test-dev-server) 是 rolldown **开发引擎** 的测试支架——HMR、延迟编译和错误恢复。它的测试位于 `packages/test-dev-server/tests`，分为两个套件：

| 套件         | 平台      | 驱动对象                                                                                                    |
| ------------ | --------- | ----------------------------------------------------------------------------------------------------------------- |
| **browser**  | `browser` | 运行在进程内 Vite full-bundle-mode 开发服务器之上的真实 Chromium 页面。大多数开发引擎测试都在这里。 |
| **fixtures** | `node`    | 一个自定义开发服务器构建到**磁盘**，并将构建产物作为 `node` 子进程运行。                  |

浏览器套件运行在 Vite 本身上（`experimental.bundledDev`），由位于 `vite/` 的 Vite checkout 提供服务（仓库根目录下一个被 gitignore 的 vitejs/vite 克隆，`rolldown-canary` 已 rebase 到 `main`），并将其 `rolldown` 依赖链接到工作区的 `packages/rolldown`，因此测试会通过真实的 Vite 集成来验证本地 rolldown 绑定。该支架的架构和设计思路记录在 [开发服务器测试支架设计文档](https://github.com/rolldown/rolldown/blob/main/internal-docs/dev-server-test-harness/implementation.md) 中。修改支架本身之前请先阅读它。

### 浏览器 playground

大多数开发引擎回归测试都作为 **浏览器 playground** 进行测试，而不是单元测试。playground 是一个很小的应用，由进程内开发服务器提供给一个真实的 Chromium 页面，位于：

```text
playground/<name>/
```

每个 playground 通常包含：

```text
dev.config.mjs            # rolldown dev 配置（browser 平台，无 dev.port）
index.html                # 在 / 提供；其模块脚本标签是构建入口
main.js                   # 入口，从 index.html 引用
package.json              # 工作区成员（复制一个已有的）
__tests__/<name>.spec.ts  # 规范文件（保留在源码中，永不复制）
```

Vite 从 `index.html` 的 `<script type="module">` 标签中发现入口（`dev.config.mjs` 中的 `input` 字段只适用于 node 平台），并且在浏览器运行中始终启用延迟编译——full bundle 模式会强制 `devMode.lazy: true`。

支架会根据规范文件的路径找到 playground，将其复制到 `playground-temp/<name>/`，在操作系统分配的端口上启动进程内开发服务器，打开一个 Chromium 页面并导航到它——因此**新增一个测试就是一个文件夹加一个规范文件，不需要编辑中央注册表**。

规范文件从 `~utils` 别名导入辅助函数；在运行时，测试支架已经启动服务器并导航了 `page`：

```ts
import { describe, expect, test } from 'vitest';
import { editFile, page, waitForBuildStable } from '~utils';

describe('<name>', () => {
  test('应用一次 HMR 更新', async () => {
    editFile('main.js', (code) => code.replace('hello', 'world'));
    await expect.poll(() => page.textContent('h1')).toBe('world');
  });
});
```

:::warning 与服务器的异步工作同步——绝不要 sleep
使用 `expect.poll` 轮询 DOM，在后续编辑前 `await waitForBuildStable()`，或者使用 `untilBrowserLogAfter` 等待浏览器日志。固定的 `sleep` 既不稳定又慢。
:::

#### 断言 Vite 的信号

服务器和客户端都是 Vite 的，因此规范应当对 Vite 自身的信号进行断言：

- **错误覆盖层**：Vite 的 `<vite-error-overlay>` 自定义元素渲染在一个 **shadow root** 中，因此对宿主元素调用 `locator(...).textContent()` 会返回空——请使用 `~utils` 中的 `errorOverlay()` 和 `errorOverlayText()` 辅助函数。
- **服务器日志**（收集到 `serverLogs` 中）：`✘ Build error: …`、`hmr update …`、`hmr invalidate …`、`page reload`。
- **浏览器日志**（收集到 `browserLogs` 中）：`[vite] connected.`、`[vite] hot updated: …`。

#### 构建与运行

在修改 Rust 或 dev-server 的 `src/` 之后，重新构建一次——测试导入的是编译后的 `dist/`，而不是 TypeScript 源码：

```sh
just build-rolldown
pnpm --filter @rolldown/test-dev-server build
```

浏览器套件还需要先配置好 Vite checkout（克隆或更新 vitejs/vite `rolldown-canary` 并 rebase 到 `main`，然后安装、构建，并将工作区的 rolldown 链接进去）。如果你接手的是一个已有的 checkout（脏工作区，或切换到了另一个分支），它会按原样构建。在 checkout 内部运行过 install 之后，请重新执行一次 setup（install 会重置 rolldown 链接）：

```sh
just setup-vite
```

然后，从 `packages/test-dev-server/tests/` 目录下运行：

```sh
# 单个 playground
pnpm exec vitest run --config=vitest.config.e2e.mts playground/<name>

# 整个 browser 套件
pnpm test:browser
```

#### 一个规范文件 vs. 多个规范文件

**同一个 playground 中的多个规范文件会并发运行**（文件级并行），每个都会基于共享的 `playground-temp/<name>/` 副本 fork 出自己的开发服务器。只有在场景彼此**独立**时这才是安全的——每个规范文件只导航自己的 DOM，并且只编辑自己的文件（这就是 `lazy-compilation` 的四个规范如何共存的原因）。当多个场景共享同一个 bundle/入口，以至于一个场景的编辑会重建另一个规范文件的页面时，就应该把它们放在**单个规范文件**中（这就是 `hmr-full-bundle-mode` 的场景为何是一个规范文件）。

同一个规范文件中的测试共享一个 `page` 并按顺序运行，因此不要让它们相互干扰。保持**编辑只向前推进**——或者恢复它们所做的更改，因为后面的测试不能依赖前一个测试的编辑已经被回滚。并且在任何 reload 之后都要**重新获取元素句柄**（`page.locator(...)` / 重新 `page.$`）；reload 会使旧句柄失效。

最好为每个场景提供**自己独立的 DOM 节点**，这样一个测试的编辑就不会干扰另一个测试的断言——`hmr-full-bundle-mode` 将 `.app`、`.hmr`、`.hmr-error` 和 `.rebuild-error` 分开，每个场景一个。

#### 冷启动 playground

有些延迟编译 bug 只有在新服务器的**第一次**请求中才能复现。添加 `__tests__/serve.ts`，这样测试支架会启动服务器但不会导航，从而让规范文件自己发起第一次请求：

```ts
import type { DevServerHandle, ServeContext } from '~utils';

export async function serve(ctx: ServeContext): Promise<DevServerHandle> {
  return ctx.createServer();
}
```

### Node fixtures

对于 **node** 平台，使用 `fixtures/<name>/` 加上 `fixtures.test.ts`（通过 `pnpm test:fixtures` 运行）——开发服务器构建到磁盘，并将构建产物作为 `node` 子进程运行。当浏览器 playground 已经可以覆盖行为时，不要在那里添加普通的 HMR / lazy / overlay 回归测试。

## Rollup 行为对齐测试

我们也通过将 Rollup 自身的测试运行在 Rolldown 上，来实现与 Rollup 的行为对齐。

为此，`packages/rollup-tests/test` 中的每个测试用例都会代理到项目根目录中 `rollup` git 子模块里的对应测试。

在设置项目时，运行 `just setup` 后应该已经初始化了 git 子模块，但你还应该在运行 Rollup 测试之前执行 `just update-submodule` 来更新该子模块。

在 `/packages/rollup-tests` 中：

- `just test-node-rollup` 将运行 rollup 测试。
- `just test-node-rollup --update` 将运行并更新测试状态。

要运行特定测试，请在 `just test-node-rollup` 中使用 `--grep` 选项：

```shell
just test-node-rollup --grep "function"
```

这将只运行名称匹配 "function" 的测试。有关更多过滤选项，请参阅 [Mocha 的 grep 文档](https://mochajs.org/#grep)。

> [!NOTE]
> 某些 Rollup 测试需要特定版本的 Node.js 才能运行。测试会在其 `_config.js` 文件中指定 `minNodeVersion`，当运行的 Node 版本低于所需版本时会自动跳过。除非你的 Node 版本是 24 或更高，否则通过的测试数量会不同。

## 如何选择测试技术

我们的 Rust 测试基础设施已经强大到足以覆盖 JavaScript 的大多数情况（插件、在配置中传入函数）。
但由于 JavaScript 侧用户仍然是我们的第一类用户，如果可能的话，尽量把测试放在 JavaScript 侧。
以下是一些关于你应该使用哪种测试技术的经验。

:::tip TLDR
如果你不想把时间浪费在决定该用哪种方式上，就在 JavaScript 侧添加测试。
:::

#### 优先使用 Rust

1. 测试由 rolldown core 发出的 warning 或 error。
   - [错误](https://github.com/rolldown/rolldown/blob/568197a06444809bf44642d88509313ee2735594/crates/rolldown/tests/rolldown/errors/assign_to_import/artifacts.snap?plain=1#L2-L54)
   - [警告](https://github.com/rolldown/rolldown/blob/568197a06444809bf44642d88509313ee2735594/crates/rolldown/tests/rolldown/warnings/eval/artifacts.snap?plain=1#L1-L28)
2. 矩阵测试，假设你想测试一组不同的 [format](https://github.com/rolldown/rolldown/blob/568197a06444809bf44642d88509313ee2735594/crates/rolldown/tests/rolldown/topics/bundler_esm_cjs_tests/4/_config.json?plain=1#L1-L21)，使用 `configVariants` 你只需一个测试就能做到。
3. 与链接算法相关的测试（tree shaking、chunk splitting）。这些测试可能需要大量调试，在 Rust 侧添加测试可以减少编码-调试-编码循环的时间。

#### 优先使用 JavaScript

以上未提到的任何类别，都应放在 JavaScript 侧。
