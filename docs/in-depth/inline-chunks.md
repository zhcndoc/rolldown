# 内联 chunk

Rolldown 可以将小型[公共 chunk](./automatic-code-splitting.md#common-chunks) 复制到使用它们的文件中。这样，公共代码就会和导入它的文件一起在同一个请求中加载。共享运行时让各个副本拥有相同的模块状态和导出。

<a id="usage"></a>

## 用法

```js [rolldown.config.mjs]
import { defineConfig } from 'rolldown';

export default defineConfig({
  input: ['src/a.js', 'src/b.js', 'src/c.js'],
  preserveEntrySignatures: false,
  output: {
    dir: 'dist',
    format: 'es',
    codeSplitting: {
      inlineChunks: {
        maxSize: 10 * 1024,
      },
    },
  },
});
```

此示例会内联符合条件且小于 10 KiB 的公共 chunk。

[`maxSize`](/reference/TypeAlias.InlineChunksOptions#maxsize) 限制的是公共 chunk 在渲染和压缩前的模块大小之和。如果 `load` 或 `transform` 钩子为模块返回了 `declaredModuleSize`，Rolldown 就使用该值。否则，Rolldown 会计算转换后源码的 UTF-8 字节数。默认值 `0` 表示禁用内联。使用 `Infinity` 可取消大小限制。

::: tip
[配置内联 chunk 的提示词](/prompts/inline-chunks)会让编程智能体用多个 `maxSize` 值构建项目，并根据测量结果选择一个值。
:::

配置中指定的入口、插件生成的入口和手动分割的 chunk 绝不会被内联。[由 `import()` 加载](#modules-loaded-with-import)的公共 chunk 也可以内联。只要任一模块匹配 [`exclude`](/reference/TypeAlias.InlineChunksOptions#exclude)，其所在的整个公共 chunk 就会保留为独立文件。

当 `maxSize` 大于 `0` 时，除非满足以下所有条件，否则构建会失败。

- ESM 输出（[`output.format: 'es'`](/reference/OutputOptions.format)）。
- 将 [`preserveEntrySignatures`](/reference/InputOptions.preserveEntrySignatures) 显式设为 `false`，允许 Rolldown 移除未使用的入口导出，或设为 `'exports-only'`，保留这些导出。
- [`output.preserveModules`](/reference/OutputOptions.preserveModules) 和 `experimental.onDemandWrapping` 均已关闭。
- 已启用 [`strictExecutionOrder`](/reference/OutputOptions.strictExecutionOrder)。

如果未设置 `strictExecutionOrder`，启用内联时会自动开启它。

::: info 严格执行顺序产生的额外文件
无论是否开启内联，`strictExecutionOrder` 都可能增加文件。当其他 chunk 导入某个入口的 chunk 时，该入口会变成一个小型外观文件，其代码移至单独的 chunk 中。对于配置中指定或插件生成的入口，内联绝不会移除这个 chunk。Rolldown 运行时也可能有自己的文件。因此，与关闭 `strictExecutionOrder` 时相比，构建可能产生更多文件和更多初始请求。Rolldown 团队正在着手减少 `strictExecutionOrder` 产生的额外文件。
:::

启用内联时，Rolldown 绝不会将运行时合并到其他 chunk 中，即使单独启用 `strictExecutionOrder` 时会进行合并。

在严格执行顺序下，如果静态循环导入涉及含有顶层 `await` 的模块，初始化可能会卡住。[#9548](https://github.com/rolldown/rolldown/issues/9548)

使用 `'exports-only'` 时，如果某个入口导出了在公共 chunk 中声明的绑定，该公共 chunk 就会保留自己的文件，因此使用 `false` 能让 Rolldown 内联更多 chunk。React Router 的框架模式使用 `'exports-only'`，与内联兼容。

## 迁移 {#migration}

将 `output.codeSplitting.experimentalInlineCommonChunks` 重命名为 `output.codeSplitting.inlineChunks`。

如果将新旧两个选项都设为对象，Rolldown 会使用整个 `inlineChunks` 对象，并打印以下警告。

> 由于设置了 `output.codeSplitting.inlineChunks`，`output.codeSplitting.experimentalInlineCommonChunks` 选项将被忽略。

如果设置了旧选项，且 `inlineChunks` 未定义，Rolldown 会使用旧对象并打印以下警告。

> `output.codeSplitting.experimentalInlineCommonChunks` 已弃用。请使用 `output.codeSplitting.inlineChunks`。

## 工作原理

自动代码分割遵循从 Rollup 输出模型继承的两条规则：

1. 一个模块的代码只会出现在一个输出 chunk 中。
2. 一个入口只会加载从该入口可达的应用模块。

[用法](#usage)中的入口 A、B 和 C 都导入了同一个大型库。A 和 B 还导入了一个带计数器的小型辅助模块：

::: code-group

```js [src/a.js and src/b.js]
import './library.js';
import { inc } from './helper.js';

console.log(inc());
```

```js [src/c.js]
import './library.js';
```

```js [src/helper.js]
console.log('helper initialized');
let count = 0;
export function inc() {
  return ++count;
}
```

:::

无论大小如何，库和辅助模块都会进入不同的公共 chunk，因为导入它们的入口集合不同。动态导入目标也会被视为入口，因此惰性加载的路由之间也会出现相同的情况。

[手动代码分割](./manual-code-splitting.md)可以将它们合并，但这样 C 也会加载辅助模块。内联会把辅助模块复制到 A 和 B 中。假设辅助模块小于 `maxSize`，而库大于该值：

```dot
digraph {
    bgcolor="transparent";
    rankdir=TB;
    node [shape=box, style="filled,rounded", fontname="Arial", fontsize=12, margin="0.2,0.1", color="${#3c3c43|#dfdfd6}", fontcolor="${#3c3c43|#dfdfd6}"];
    edge [color="${#3c3c43|#dfdfd6}"];

    subgraph cluster_before {
        label="Separate common chunks";
        fontname="Arial";
        fontcolor="${#3c3c43|#dfdfd6}";
        color="${#3c3c43|#dfdfd6}";
        a [label="A", fillcolor="${#fff0e0|#4a2a0a}"];
        b [label="B", fillcolor="${#fff0e0|#4a2a0a}"];
        c [label="C", fillcolor="${#fff0e0|#4a2a0a}"];
        helper [label="helper", fillcolor="${#dcfce7|#14532d}"];
        library [label="library", fillcolor="${#dbeafe|#1e3a5f}"];
        a -> helper;
        b -> helper;
        { a b c } -> library;
    }

    subgraph cluster_after {
        label="Helper inlined";
        fontname="Arial";
        fontcolor="${#3c3c43|#dfdfd6}";
        color="${#3c3c43|#dfdfd6}";
        a_inline [label="A + helper", fillcolor="${#fff0e0|#4a2a0a}"];
        b_inline [label="B + helper", fillcolor="${#fff0e0|#4a2a0a}"];
        c_inline [label="C", fillcolor="${#fff0e0|#4a2a0a}"];
        library_inline [label="library", fillcolor="${#dbeafe|#1e3a5f}"];
        { a_inline b_inline c_inline } -> library_inline;
    }
}
```

图中省略了共享运行时。

### 在副本之间共享状态

在同一个 JavaScript 环境中先加载 A 再加载 B，会得到以下输出：

```text
helper initialized
1
2
```

如果将辅助模块的代码分别粘贴到两个文件中，就会创建两个计数器，且初始值都是 `0`。每个文件都会输出 `helper initialized` 和 `1`。导出的对象和函数也会具有不同的身份。

Rolldown 会用一个 _工厂函数_ 包装公共 chunk，并通过共享运行时注册每个副本。A 和 B 中都包含以下代码（名称已简化；省略了库导入和入口包装代码）：

<!-- prettier-ignore -->
```js
import {
  __share,
  __share_require,
  __share_export,
  __esmMin,
} from './rolldown-runtime.js';

__share('helper', (exports) => {
  let count;
  function inc() {
    return ++count;
  }
  const init_helper = __esmMin(() => {
    console.log('helper initialized');
    count = 0;
  });
  __share_export(exports, {
    inc: () => inc,
    init_helper: () => init_helper,
  });
});

const helper = __share_require('helper');
helper.init_helper();
console.log((0, helper.inc)());
```

| 运行时辅助函数    | 行为                                                   |
| ----------------- | -------------------------------------------------------------------------------------- |
| `__share`         | 注册工厂函数，但不调用它。同一标识符的首次注册会生效。 |
| `__share_require` | 首次使用时运行工厂函数，并缓存其导出对象。             |
| `__esmMin`        | 确保模块初始化函数只运行一次。                         |
| `__share_export`  | 通过 getter 暴露导出，从而保留实时绑定。               |

A 调用 `init_helper` 时会初始化共享的 `count`，`inc()` 返回 `1`。B 获得的是相同的函数，因此它的初始化函数不执行任何操作，`inc()` 返回 `2`。

将注册与模块初始化分开，可以在使用方运行之前提供工厂函数；`strictExecutionOrder` 则控制模块顶层代码的执行时机。

所有副本都必须导入同一个运行时 chunk，才能共享状态。

### 加载与缓存

| 加载场景                               | 独立的辅助 chunk       | 内联到 A 和 B 中的辅助模块    |
| ------------------------------------------------- | ---------------------------- | ---------------------------------------- |
| 首次加载 A                             | 单独获取辅助模块。     | 在 A 中获取辅助模块。         |
| 随后加载 B                             | 复用已加载的辅助模块。 | 在 B 中获取另一个副本。       |
| 加载已更新的 A，未变更的辅助模块已缓存 | 复用缓存的辅助模块。   | 在新的 A 中再次获取辅助模块。 |

为了节省一次请求，复制一个小型辅助模块可能是值得的。

当 `maxSize: Infinity` 时，A、B 和 C 共享的大型库也面临相同的取舍：如果该库符合内联条件，加载全部三个入口就会传输该库的三份副本。运行时还会增加一个共享文件和执行开销。

多个文件都可能包含符合 `maxSize` 限制的同一个 chunk 的副本。如果除第一份之外的所有副本的源码总大小达到 [`maxDuplicatedSize`](/reference/TypeAlias.InlineChunksOptions#maxduplicatedsize)，Rolldown 就会保留独立的 chunk。此限制默认为 50 KiB，设为 `Infinity` 可取消限制。内联不保证减少 chunk 数量或提高加载速度。选择 `maxSize` 和 `maxDuplicatedSize` 前，请对比启用和禁用内联时的初始加载与后续导航表现。

## 优化

### 避免不必要的副本

A 和 B 都需要一个工厂函数，因为任一入口都可能先加载。在下例中，两者都动态导入了 `detail.js`，而该文件也使用了这个辅助模块。等到任一导入开始时，A 或 B 已经注册了工厂函数，因此 `detail.js` 不需要再包含一份副本：

```dot
digraph {
    bgcolor="transparent";
    rankdir=TB;
    node [shape=box, style="filled,rounded", fontname="Arial", fontsize=12, margin="0.2,0.1", color="${#3c3c43|#dfdfd6}", fontcolor="${#3c3c43|#dfdfd6}"];
    edge [fontname="Arial", fontsize=10, color="${#3c3c43|#dfdfd6}", fontcolor="${#3c3c43|#dfdfd6}"];

    a [label="A + helper factory", fillcolor="${#fff0e0|#4a2a0a}"];
    b [label="B + helper factory", fillcolor="${#fff0e0|#4a2a0a}"];
    detail [label="detail.js\nuses the registered factory", fillcolor="${#dcfce7|#14532d}"];
    { rank=same; a; b; }
    a -> detail [label="import()"];
    b -> detail [label="import()"];
}
```

```js [detail.js]
import { __share_require } from './rolldown-runtime.js';

const helper = __share_require('helper');
helper.init_helper();
console.log((0, helper.inc)());
```

只有当从已配置入口或插件生成的入口出发的每条已知路径都会先提供工厂函数时，Rolldown 才会省略副本。更早加载的静态依赖也可以提供它。

<a id="modules-loaded-with-import"></a>
### 由 `import()` 加载的模块

一个入口可以静态导入某个模块，而另一个入口通过 `import()` 加载它：

::: code-group

```js [src/a.js]
import { inc } from './helper.js';

console.log(inc());
```

```js [src/d.js]
button.onclick = () => import('./helper.js').then((helper) => helper.inc());
```

:::

辅助模块的代码会进入一个公共 chunk，供入口 A 和 `import()` 加载。内联该 chunk 后，A 会包含一份辅助模块副本，而 `import()` 加载的文件只会注册该模块，不导出任何内容。调用位置随后会从共享运行时读取辅助模块（名称已简化）：

```js [d.js]
import { __share_require } from './rolldown-runtime.js';

button.onclick = () =>
  import('./helper.js')
    .then((n) => ((n = __share_require('helper')), n.init_helper(), n.helper_namespace))
    .then((helper) => helper.inc());
```

哪个副本先完成注册，所有调用方就会使用哪个副本，因此辅助模块只运行一次，其命名空间对象也会共享。A 不会请求辅助模块文件；只有在执行 `import()` 时，D 才会请求该文件，即使 A 已经注册了辅助模块也是如此。当所有调用 `import()` 的文件都已注册该辅助模块时，Rolldown 不会为它生成文件。

当 `import()` 的目标能合并到公共 chunk 中时，上述行为才适用。如果目标同时也是配置中指定或插件生成的入口，就会保留自己的文件。只要任一参与打包的模块使用了顶层 `await`，每个参与打包的 `import()` 目标就都会保留自己的文件。如果目标代码位于公共 chunk 中，目标文件会重新导出其绑定。这种重新导出会使公共 chunk 保持独立。

### 让模块保持在同一作用域中

Rolldown 会用一个工厂函数包装整个公共 chunk，因此其中的模块可以直接相互引用。压缩器可以在该作用域内重命名并内联代码。来自工厂函数外部的引用需要经过它的导出对象，这会限制跨越边界的优化。

## 兼容性

### chunk 选择

即使公共 chunk 小于 `maxSize`，在以下情况下也不会内联：

- 包含顶层 await，或静态依赖包含顶层 await 的模块。
- 它包含 `import.defer()` 调用的目标。
- 包含 tree shaking 后仍保留的 `import.meta`，但不包括 `import.meta.ROLLDOWN_FILE_URL_referenceId`。
- 包含尚未解析的动态导入，或导入外部模块。
- 另一个输出 chunk 重新导出了它的某个绑定。
- 包含声明模块或内置的 `asset`、`copy` 模块。

涉及未内联 chunk 的直接 `eval` 和静态循环也可能阻止内联。

立即加载的入口和使用静态 `import defer` 的入口可以共享一个内联模块。该模块只会求值一次，发生在立即加载的入口被加载时，或延迟加载的入口首次读取某个导出时，以先发生者为准。

### 插件

- 一个内联模块会出现在每个包含其副本的 chunk 的 [`moduleIds`](/reference/Interface.RenderedChunk#moduleids) 和 [`modules`](/reference/Interface.RenderedChunk#modules) 中。CSS 提取和 SSR 清单插件必须考虑到一个模块可能属于多个 chunk。

  ::: tip Vite
  Vite 默认在应用构建中启用 `build.cssCodeSplit`。启用 CSS 分割后，Vite 会将内联公共 chunk 的 CSS 放到每个包含其代码的 chunk 的样式表中。这些副本会替代公共 chunk 自己的样式表。Vite 8.4.1 及更高版本会将这部分 CSS 计入 `maxSize`。

  请确保样式不依赖规则顺序。较晚出现的共享规则副本可能会覆盖较早样式表中优先级相同的规则。对于应覆盖共享样式的规则，请使用优先级更高的选择器。

  如果样式依赖规则顺序，请使用 `inlineChunks` 中的 `exclude` 让包含样式的公共 chunk 保持独立。要匹配 Vite 处理的所有样式扩展名，包括预处理器文件。

  ```js
  exclude: /\.(css|scss|sass|less|styl|stylus|pcss|postcss|sss)(\?|$)/,
  ```

  :::

- Rolldown 会针对每个副本调用一次 [`resolveFileUrl`](/reference/Interface.Plugin#resolvefileurl)，并传入包含该副本的 chunk 的 `chunkId` 和 `relativePath`。

- 如果 `renderChunk` 或 `resolveFileUrl` 钩子为不同副本提供了不同的值，最先注册的副本会决定所有使用方获得的值。请对受影响的模块使用 [`exclude`](/reference/TypeAlias.InlineChunksOptions#exclude)。

更多背景信息请参阅[设计 RFC](https://github.com/rolldown/rolldown/discussions/10693)。欢迎在[反馈 issue](https://github.com/rolldown/rolldown/issues/11040)中分享应用效果和问题报告。
