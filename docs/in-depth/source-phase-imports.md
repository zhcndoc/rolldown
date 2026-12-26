# 源码阶段导入

[源码阶段导入](https://github.com/tc39/proposal-source-phase-imports)可以导入模块的 _源码_ 而不对模块求值。对于 WebAssembly 文件，源码是编译后的 [`WebAssembly.Module`](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/JavaScript_interface/Module)，你可以传入任意导入项，将其实例化任意多次：

```js
import source addModule from './add.wasm';

const { exports } = await WebAssembly.instantiate(addModule, {/* imports */});
console.log(exports.add(1, 2));

// The dynamic form returns a promise for the source.
const lazyModule = await import.source('./lazy.wasm');
```

这是在 Node.js、浏览器和 Cloudflare Workers 中加载 WebAssembly 的标准方式，可替代 `?init` 等工具专有的导入形式。

Rolldown 支持对以下内容进行源码阶段导入：

- 打包范围内的 **WebAssembly 文件**（`.wasm`）。
- **外部模块**，会按原样保留。

## WebAssembly 文件 {#webassembly-files}

在源码阶段导入 `.wasm` 文件时，Rolldown 会将该文件作为资源输出（使用 [`output.assetFileNames`](/reference/OutputOptions.assetFileNames) 命名），并生成代码供你获取 `WebAssembly.Module`。代码如何获取模块取决于目标运行时的支持情况，由 [`experimental.wasmSourcePhase`](/reference/InputOptions.experimental#wasmsourcephase) 控制：

| 值 | 输出 | 适用场景 |
| ---------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `preserve` | `import source addModule from './assets/add-[hash].wasm'` | 原生支持源码阶段导入的运行时，例如较新的 Node.js 版本和 Cloudflare Workers（`import.source()` 要求兼容性日期为 `2026-11-17` 或更晚） |
| `default-import` | `import addModule from './assets/add-[hash].wasm'` | 仅支持默认导入 `.wasm` 文件的运行时和工具 |
| `fetch` | `fetch(url)`，使用 `WebAssembly.compileStreaming` 并可回退到 `WebAssembly.compile` | 浏览器 |
| `fs` | `new WebAssembly.Module(readFileSync(url), compileOptions)`，使用 `node:fs` | 不具备原生支持的 Node.js 版本 |

`fetch` 和 `fs` 都会传入 `{ builtins: ['js-string'], importedStringConstants: 'wasm:js/string-constants' }` 作为编译选项，以启用 [JS 字符串内置函数](https://github.com/WebAssembly/js-string-builtins)和导入的字符串常量，与原生 `import source` 保持一致。不支持编译选项的运行时会忽略额外的参数。

默认值取决于 [`platform`](/reference/InputOptions.platform)：`browser` 使用 `fetch`，`node` 使用 `fs`，`neutral` 使用 `preserve`。

::: tip 为 Node.js 构建
对于 `cjs` 以外的所有输出格式，`platform` 默认为 `browser`。因此，`esm` 构建使用 `fetch` 策略，输出在 Node.js 上运行时会失败，因为 Node.js 无法对 `file:` URL 执行 `fetch`。要生成在 Node.js 上运行的 `esm` 构建，请设置 `platform: 'node'`，或自行设置 `experimental.wasmSourcePhase`。
:::

```js
// rolldown.config.js
export default {
  input: 'src/index.js',
  platform: 'node',
  experimental: {
    // The target Node.js version can load `import source` natively.
    wasmSourcePhase: 'preserve',
  },
};
```

需要注意以下几点：

- 除 `esm` 输出格式外，`fetch` 均不可用，因为它使用了顶层 await。`preserve` 和 `default-import` 也不可用，因为它们需要 `import` 声明。对于这些组合，Rolldown 会报告 `SOURCE_PHASE_FORMAT_UNSUPPORTED` 错误。自行加载源码的[插件](#plugins)不受这些限制。
- `fs` 适用于所有输出格式，但其默认的[文件 URL](/apis/plugin-api/file-urls) 需要 `import.meta.url`，而 Rolldown 只能在面向 Node.js 的 CommonJS 输出中替换它。对于其他格式，请通过 [`resolveFileUrl`](/reference/Interface.Plugin#resolvefileurl) 钩子提供 URL。如果没有这样的钩子，Rolldown 会发出 `EMPTY_IMPORT_META` 警告，输出在运行时会失败。
- 如果运行时支持 `WebAssembly.compileStreaming` 且服务器发送了 `application/wasm` MIME 类型，`fetch` 就会使用它。否则会回退到 `response.arrayBuffer()` 和 `WebAssembly.compile`。仍建议使用 `Content-Type: application/wasm` 提供 `.wasm` 文件，以便浏览器可以边下载边编译。
- 对已打包文件进行源码阶段导入没有副作用。如果没有任何地方读取导入的源码，Rolldown 就会移除生成的代码，即使[插件](#plugins)在未设置 `moduleSideEffects: false` 的情况下加载了源码也是如此。`.wasm` 资源仍会输出。如果设置了 `treeshake: false`，未使用的源码阶段导入会被保留，单独的 `import.source()` 调用也一样。
- Rolldown 会检查每个参与打包的 `.wasm` 文件是否以 WebAssembly 模块头开头：魔数 `\0asm` 和版本号 1。由于原生源码阶段导入会在任何模块运行前编译文件，即使 tree-shaking 移除了导入，错误的文件头仍会导致构建报错。Rolldown 不会校验文件的其余部分，因此如果未使用的文件头部正确、正文损坏，就不会报错。自行加载源码的[插件](#plugins)会跳过这项检查。
- 对同一个文件进行源码阶段导入和常规导入会产生不同的模块。在内部，存放源码的模块 ID 为 `<path>?phase=source`。启用 [`experimental.importAttributes`](/reference/InputOptions.experimental#importattributes) 时，属性会跟在其后（`<path>?phase=source&attributes=...`）。有关插件能看到的内容，请参阅[插件](#plugins)。

## 外部模块 {#external-modules}

对[外部模块](./external-modules.md)的源码阶段导入会保留在输出中：

```js
// input, with `external: ['wasm-pkg/add.wasm']`
import source addModule from 'wasm-pkg/add.wasm';
const load = () => import.source('wasm-pkg/add.wasm');

// output
import source addModule from 'wasm-pkg/add.wasm';
const load = () => import.source('wasm-pkg/add.wasm');
```

静态形式需要 `esm` 输出格式，因为其他格式无法表达它。否则，Rolldown 会报告 `SOURCE_PHASE_FORMAT_UNSUPPORTED` 错误。`import.source()` 是表达式，因此会在所有格式中保留。

源码阶段导入绝不会对外部模块求值。即使源码未被使用，Rolldown 也不会为它添加 `import 'wasm-pkg/add.wasm'` 语句。对于未使用的外部模块源码阶段导入，Rolldown 会保留 `import source`，而 Rollup 会为它保留 `import 'ext'`。只有在外部模块没有副作用（例如设置了 [`treeshake.moduleSideEffects: false`](/reference/InputOptions.treeshake#modulesideeffects)）且开启 tree-shaking 时，才会移除它。

与其他导入一样，即使未启用 [`experimental.importAttributes`](/reference/InputOptions.experimental#importattributes)，外部模块的导入属性也会保留：分别位于 `import source` 的 `with` 子句和 `import.source()` 的选项中（`import.source('ext', { with: { type: 'wasm' } })`）。提案中的 ECMA-262 文本允许这两种形式，但该文本尚未合入规范，Node.js 24 和 26 也无法解析它们。

## JavaScript 模块 {#javascript-modules}

JavaScript 模块没有源码表示形式，因此规范规定，对这类模块进行源码阶段导入会因 `SyntaxError` 而失败。Rolldown 遵循这条规则：

- 静态的 `import source x from './dep.js'` 会让整个模块图无法链接，因此 Rolldown 会在构建时报告 `NON_EXTERNAL_SOURCE_PHASE_IMPORT` 错误。
- `import.source('./dep.js')` 只在运行时才会失败，而且可以捕获该错误。Rolldown 会报告 `NON_EXTERNAL_SOURCE_PHASE_IMPORT` 警告，并将该调用替换为 `Promise.reject(new SyntaxError(...))`，使运行时行为与未打包时保持一致。

## 插件 {#plugins}

与 Rollup 一样，`resolveId` 和 `resolveDynamicImport` 钩子不会收到导入所处的阶段。对同一说明符进行源码阶段导入和常规导入会解析为相同的 ID。如果该 ID 是打包范围内的 `.wasm` 文件，源码阶段导入随后会指向 ID 为 `<path>?phase=source` 的单独模块。

插件获取模块阶段的方式与获取[导入属性](./import-attributes.md)相同：

- `load` 和 `transform` 钩子对存放源码的模块会收到 `phase: 'source'`，对其他模块会收到 `phase: 'evaluation'`（位于 `load` 的选项和 `transform` 的 `meta` 中）。它们的 `rawId` 是不带 `?phase=source` 的路径，因此请通过该路径读取文件。
- 当导入方是这类模块时，`resolveId` 和 `resolveDynamicImport` 钩子会收到 `importerPhase: 'source'`，对于其他导入方则会收到 `importerPhase: 'evaluation'`。它们的 `importerRawId` 是不带 `?phase=source` 的路径。
- `this.load({ id: { rawId, phase: 'source' } })` 加载存放 `rawId` 源码的模块，`this.resolve(source, { rawId, phase: 'source' })` 则从该模块开始解析。
- `rolldown/utils` 中的 `stringifyModuleId(rawId, attributes, phase)` 和 `parseModuleId(id)` 分别用于构造和拆分 ID。

::: warning 避免使用 `?phase=source`
只有 Rolldown 才能设置阶段。在说明符中写入或从 `resolveId` 返回的 `?phase=source` 只是普通查询参数：`import x from './a.wasm?phase=source'` 不会导入源码。
:::

要用自己的方式加载 `.wasm` 文件的源码，请使用 `load` 钩子：

```js
export default {
  name: 'load-wasm-source',
  load(id, { rawId, phase }) {
    if (phase === 'source' && rawId.endsWith('.wasm')) {
      // The generated module must have a `default` export that is the source.
      return `export default await loadWasmModule(${JSON.stringify(rawId)});`;
    }
  },
};
```

内置加载器在用户插件之后运行，因此你的插件还可以支持内置策略不支持的输出格式。

内置加载器从磁盘读取 `rawId` 对应的文件。对于 `\0foo.wasm` 这样的虚拟模块，你的插件在 `phase` 为 `'source'` 时也必须加载该模块。否则，构建会因 `UNLOADABLE_DEPENDENCY` 而失败。
