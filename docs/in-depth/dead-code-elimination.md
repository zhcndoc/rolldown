# 死代码消除

死代码消除（DCE）是一种优化技术，它会从你的包中移除未使用的代码，使其体积更小、加载更快。

Rolldown 会移除同时满足以下两个条件的代码：

1. **未被使用** - 该值从未被使用
2. **没有副作用** - 移除该代码不会改变程序行为

下面是一个简单示例：

```js
// math.js
export function add(a, b) {
  return a + b;
}

export function multiply(a, b) {
  return a * b;
}

// main.js
import { add } from './math.js';
console.log(add(2, 3));
```

在这个示例中，`multiply` 从未被导入，并且没有副作用，因此 Rolldown 会将它从最终 bundle 中移除。

::: tip Tree-Shaking
Tree-shaking 是一个相关术语，[由 Rollup 推广](https://rollupjs.org/faqs/#what-is-tree-shaking)。它指的是一种通过“摇动”语法树来移除未使用代码的特定死代码消除技术。
:::

## 什么是副作用？

副作用是指任何会影响自身作用域之外内容的操作。常见的副作用包括：

- 修改全局变量或 DOM
- 导入 CSS 文件（会将样式应用到页面）
- 修改原型或全局对象的 polyfill

```js
// 副作用：应用样式
import './styles.css';
// 副作用：修改全局变量
window.API_URL = '/api';
// 副作用：修改原型
Array.prototype.first = function () {
  return this[0];
};
```

## Rolldown 如何检测副作用

Rolldown 会通过分析以下内容自动检测你的代码是否有副作用：

- 模块是否包含在导入时执行的顶层代码
- 函数调用是否可能修改外部状态
- 属性访问是否可能触发带有副作用的 getter

不过，静态分析有其局限性。有些模式过于动态，无法分析，因此当 Rolldown 不确定时，可能会保守地保留代码。你可以通过 [`treeshake.unknownGlobalSideEffects`](/reference/InputOptions.treeshake#unknownglobalsideeffects) 和 [`treeshake.propertyReadSideEffects`](/reference/InputOptions.treeshake#propertyreadsideeffects) 来调整这一行为。

你也可以通过显式标记代码为无副作用，帮助 Rolldown 执行更激进的死代码消除。

## 将代码标记为无副作用

你可以使用注释标记告诉 Rolldown 某段代码是无副作用的。这些注释默认启用，可通过 [`treeshake.annotations`](/reference/InputOptions.treeshake#annotations) 关闭。

### `@__PURE__`

`@__PURE__` 注释告诉 bundler，函数调用或 `new` 表达式没有副作用。如果结果未被使用，整个调用都可以被移除。

```js
const button = /* @__PURE__ */ createButton();
const widget = /* @__PURE__ */ new Widget();
```

如果 `button` 和 `widget` 从未被使用，Rolldown 会将这两个调用完全移除。如果没有这些注释，Rolldown 会保留它们，因为它无法确定 `createButton()` 和 `new Widget()` 没有副作用。

该注释必须**紧邻**调用或 `new` 表达式之前才能生效。如果放在其他位置，Rolldown 会发出 `INVALID_ANNOTATION` 警告。

::: warning 常见的无效位置

```js
// 放在非调用表达式之前
/* @__PURE__ */ globalThis.createElement;

// 放在声明之前
/* @__PURE__ */ function foo() {}

// 放在变量声明中标识符和 `=` 之间
const foo /* @__PURE__ */ = bar();
```

:::

::: tip
为了兼容其他工具，这个注释也可以写成 `/* #__PURE__ */`（使用 `#` 而不是 `@`）。
:::

### `@__NO_SIDE_EFFECTS__`

`@__NO_SIDE_EFFECTS__` 注释告诉 bundler，该函数声明的任何调用都没有副作用。

```js
/* @__NO_SIDE_EFFECTS__ */
function createComponent(name) {
  return {
    name,
    render() {
      return `<${name}></${name}>`;
    },
  };
}

// 如果 `button` 未使用，这个调用将被移除
const button = createComponent('button');
// 如果 `input` 未使用，这个调用也将被移除
const input = createComponent('input');
```

当你知道函数本身始终是纯函数时，这种方式可能比在每个调用点都添加 `@__PURE__` 更方便。

## 将整个模块标记为无副作用

将模块标记为无副作用后，Rolldown 可以移除 `import './setup.js'` 这类不绑定名称的导入。当 Rolldown 跳过某个模块的求值时，只能通过该模块求值触达的依赖也会被跳过，即使这些依赖有副作用。

如果模块是入口，或必须执行才能提供模块自身定义的导出或命名空间对象，Rolldown 会保留其顶层副作用，并照常通过 tree-shaking 移除未使用的纯语句。

### 导出与重新导出 {#exports-and-re-exports}

Rolldown 可以沿着无副作用模块中的具名重新导出、`export *` 或对已导入绑定的导出，找到定义该绑定的模块。

```js [utils.js]
// utils.js is marked as side-effect-free
console.log('utils initialized');

import { multiply } from './math.js';
export { multiply };

export function add(a, b) {
  return a + b;
}
```

将 `utils.js` 标记为无副作用后有以下行为。

- 如果没有其他代码需要 `utils.js`，不绑定名称的 `import './utils.js'` 会被移除。
- 如果只使用了 `utils.js` 的 `multiply`，Rolldown 会直接将其解析到 `math.js`，跳过 `utils.js` 中的日志输出。
- 如果通过 `import { add } from './utils.js'` 导入并使用 `add`，则会保留 `utils.js` 及其日志输出。
- 如果通过 `import * as utils from './utils.js'` 导入并调用 `Object.keys(utils)`，就会使用命名空间对象，因此会保留 `utils.js` 及其日志输出。`utils.multiply` 这类可静态解析的属性访问则可以直接沿着重新导出找到定义。

对于已导入的 `multiply`，`export { multiply as default }` 会转发该导入绑定。`export default multiply` 表达式会创建一个本地默认导出，并以 `multiply` 的值初始化。

::: details 关于 `import()` 呢？

同样的规则也适用于 `import()`。如果导入的模块被标记为无副作用，`import()` 位于模块顶层，并且它解析出的值未被使用，Rolldown 会让 `import()` 解析为空对象，而不加载该模块。即使模块导出了 `then` 也一样；否则解析 `import()` 时会调用这个函数。

```js
// lib.js (marked as side-effect-free)
export function then(resolve) {
  console.log('then');
  resolve({});
}

// main.js
import('./lib.js');
console.log('main');
```

输出为：

```js
Promise.resolve().then(() => /* @__PURE__ */ Object.freeze({ __proto__: null }));
console.log('main');
```

这里 `lib.js` 不会打包，且 `import()` 会解析为空对象，因此不会运行 `then`。如果使用了 `import()` 解析出的值、`import()` 位于函数内部，或模块未被标记为无副作用，`then` 仍会运行。

:::

### 重新导出与代码分割 {#re-exports-and-code-splitting}

当多个入口从同一个无副作用的 [Barrel 模块](/glossary/barrel-module) 导入时，如果某个入口只使用转发的绑定，Rolldown 可以跳过该 Barrel 模块。其他入口如果使用在该模块中定义的绑定，仍可加载它。

```js
// barrel.js (marked as side-effect-free)
import { HeavyService } from './heavy.js';

console.log('barrel initialized');

export const createService = () => new HeavyService();
export { light } from './light.js';

// entry-light.js
import { light } from './barrel.js';
console.log(light());

// entry-heavy.js
import { createService } from './barrel.js';
console.log(createService().run());
```

将 `barrel.js` 标记为无副作用后，`entry-light.js` 会直接加载 `light.js`。`entry-heavy.js` 会加载 Barrel 模块及 `heavy.js`，并输出 `barrel initialized`。采用默认的副作用分析时，Rolldown 会检测到这条日志输出，两个入口都会加载 Barrel 模块。

### 如何将模块标记为无副作用 {#how-to-mark-a-module-as-side-effect-free}

可以使用 `package.json` 中的 `sideEffects` 字段、[`treeshake.moduleSideEffects`](/reference/InputOptions.treeshake#modulesideeffects) 或插件钩子返回的 `moduleSideEffects`。

#### `package.json` 中的 `sideEffects`

`package.json` 中的 `sideEffects` 字段会告诉 bundler 你包里的哪些文件具有副作用：

```json [package.json]
{
  "name": "my-library",
  "sideEffects": false
}
```

将 `sideEffects: false` 会把包中的所有文件都标记为无副作用，这在工具库中很常见。

你也可以指定一个包含具有副作用文件的数组：

```json [package.json]
{
  "name": "my-library",
  "sideEffects": ["./src/polyfill.js", "**/*.css"]
}
```

这会将 `polyfill.js` 和匹配的 CSS 文件标记为有副作用。包中的其余文件都会被标记为无副作用。

该数组支持 glob 模式（支持 `*`、`**`、`{a,b}`、`[a-z]`）。像 `*.css` 这样不包含 `/` 的模式会被视为 `**/*.css`。

::: warning CSS 文件
如果你的库导入了 CSS 文件，请务必将它们包含在 `sideEffects` 数组中。否则，CSS 导入可能会被移除：

```json [package.json]
{
  "name": "my-component-library",
  "sideEffects": ["**/*.css", "**/*.scss"]
}
```

:::

#### 插件钩子：`moduleSideEffects`

插件可以在 `resolveId`、`load` 或 `transform` 钩子中返回 [`moduleSideEffects`](/reference/Interface.SourceDescription#modulesideeffects)，以覆盖特定模块的副作用检测：

```js [rolldown.config.js]
export default {
  plugins: [
    {
      name: 'my-plugin',
      async resolveId(source, importer) {
        if (source === 'my-pure-module') {
          const resolved = await this.resolve(source, importer, { skipSelf: true });
          if (resolved === null) return null;
          return {
            ...resolved,
            moduleSideEffects: false,
          };
        }
        return null;
      },
    },
  ],
};
```

Rolldown 按以下顺序判断模块的副作用。

1. `transform` 钩子返回的 `moduleSideEffects`
2. `load` 钩子返回的 `moduleSideEffects`
3. 首次加载该模块时，`resolveId` 钩子为该次解析返回的 `moduleSideEffects`。
4. [`treeshake.moduleSideEffects`](/reference/InputOptions.treeshake#modulesideeffects)，前提是该选项对当前模块给出了判断结果
5. 被打包模块的 `package.json` 中的 `sideEffects` 字段。仅当模块由 Rolldown 自己的解析器解析时才会使用此字段。如果 `resolveId` 钩子返回的是 Rolldown 解析器通过 `this.resolve` 给出的结果，也适用。若钩子自行返回了 ID，例如虚拟模块的 ID，Rolldown 就不会使用该字段。
6. 对被打包模块使用静态分析，对外部模块使用 Rolldown 默认的副作用假设

选项值为默认的 `true`、规则未匹配或回调返回 `undefined` 时，Rolldown 会继续检查后续来源。如果钩子返回 `moduleSideEffects: true`，被打包的模块会直接进入静态分析，跳过选项和包的元数据。

## 示例：优化组件库

考虑一个具有如下结构的组件库：

```
my-component-lib/
├── package.json
└── src/
     ├── index.js
     └── components/
         ├── Button.js
         ├── Button.css
         ├── Modal.js
         └── Modal.css
```

::: code-group

```js [src/index.js]
export { Button } from './components/Button.js';
export { Modal } from './components/Modal.js';
```

```js [src/components/Button.js]
import './Button.css';
export function Button(props) {
  /* ... */
}
```

:::

为了确保未使用的组件可以被移除，只将 CSS 文件标记为有副作用：

```json [package.json]
{
  "name": "my-component-lib",
  "sideEffects": ["**/*.css"]
}
```

现在，当使用者只导入 `Button` 时：

```js
import { Button } from 'my-component-lib';

render(<Button />);
```

Rolldown 将会：

1. 包含 `components/Button.js`（因为使用了 `Button`）
2. 包含 `components/Button.css`（因为它被 `components/Button.js` 导入，并且被标记为有副作用）
3. 排除 `components/Modal.js`（因为没有使用 `Modal`）
4. 排除 `components/Modal.css`（因为 `components/Modal.js` 被排除）
