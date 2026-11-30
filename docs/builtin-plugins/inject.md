# 注入插件 {#inject-plugin}

`injectPlugin` 是 Rolldown 的内置插件，会为模块使用的每个全局变量添加导入语句。它的作用与 [`transform.inject`](/reference/InputOptions.transform#inject) 相同，但只处理通过 `include` 和 `exclude` 选定的模块。它相当于 [`@rollup/plugin-inject`](https://github.com/rollup/plugins/tree/master/packages/inject)。

## 用法 {#usage}

从 Rolldown 的插件导出中导入并使用该插件。

```js
import { defineConfig } from 'rolldown';
import { injectPlugin } from 'rolldown/plugins';

export default defineConfig({
  input: 'src/index.js',
  plugins: [
    injectPlugin(
      {
        // import { useState } from '#app'
        useState: ['#app', 'useState'],
      },
      {
        exclude: /node_modules/,
      },
    ),
  ],
});
```

第一个参数接受与 [`transform.inject`](/reference/InputOptions.transform#inject) 相同的模式。

```js
import path from 'node:path';

injectPlugin({
  // import { Promise } from 'es6-promise'
  Promise: ['es6-promise', 'Promise'],

  // import { Promise as P } from 'es6-promise'
  P: ['es6-promise', 'Promise'],

  // import $ from 'jquery'
  $: 'jquery',

  // import * as fs from 'node:fs'
  fs: ['node:fs', '*'],

  // Inject shims for property access pattern
  'Object.assign': path.resolve('src/helpers/object-assign.js'),
});
```

只有模块在值的位置使用某个名称，且没有自行声明或导入该名称时，插件才会为它添加导入。与 Rollup 的 `createFilter` 一样，插件始终会跳过 ID 包含空字节（`\0`）的模块，例如虚拟模块和 Rolldown 的运行时模块。

## 选项 {#options}

### `include`

- **类型** `string | RegExp | (string | RegExp)[]`

仅对 ID 匹配其中任一模式的模块执行注入。字符串是 glob 模式。相对模式以 [`cwd`](/reference/InputOptions.cwd) 选项为基准解析。如果插件在 Rolldown 构建之外被调用，例如由 Vite 调用，则以 `process.cwd()` 为基准。

### `exclude`

- **类型** `string | RegExp | (string | RegExp)[]`

不会对 ID 匹配其中任一模式的模块执行注入，即使该模块也匹配 `include`。

## 为不同模块注入不同的值 {#different-values-per-module}

每个 `injectPlugin` 实例都有自己的值和过滤器，因此可以在不同模块中为同一个名称注入不同的值。插件按顺序运行，模块如果已经导入了某个名称，就会保留该导入。

```js
export default defineConfig({
  plugins: [
    // app code gets the framework's `foo`
    injectPlugin({ foo: ['framework', 'foo'] }, { exclude: /node_modules/ }),
    // other modules get the shim
    injectPlugin({ foo: ['foo-shim', 'foo'] }),
  ],
});
```

## 与 `transform.inject` 的区别 {#differences-from-transform-inject}

`injectPlugin` 在 `transform` 钩子中运行，此时 Rolldown 尚未转换 JSX 和 TypeScript，也尚未应用 [`transform.define`](/reference/InputOptions.transform#define)。

- 如果注入的对象恰好是某个 `define` 键的起始部分，例如向使用 `process.env.NODE_ENV` 的模块注入 `process`，那么 `process` 就不再是全局变量，该 `define` 规则也就无法匹配。请用 [`replacePlugin`](/builtin-plugins/replace) 替换这些值，或将负责替换的插件放在 `injectPlugin` 之前。
- 使用经典 JSX 运行时时，注入 `React` 不会生效，因为 `<div />` 此时还未转换为 `React.createElement(...)`。
- 在 TS 模块中，`declare const useKey: () => string` 这样的环境声明会计为声明，因此 `useKey` 不会被注入。`transform.inject` 在该声明被移除后运行，因此会注入 `useKey`。
- Rolldown 会将 `.cjs` 模块解析为 CommonJS，其中的 `import` 语句无效，因此插件会跳过这些模块。如果这些模块需要相应名称，请使用 `transform.inject`。
