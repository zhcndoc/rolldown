# 源代码转换

如果插件转换了源代码，它应该自动生成 sourcemap，除非有特定的 `sourceMap: false` 选项。对于只有一个来源的 sourcemap，Rolldown 只需要 `mappings` 属性，因为这个来源就是模块本身。Rolldown 会用模块 ID 为它命名，并在 `sourcesContent` 缺失或为空时填入钩子收到的代码。[magic-string](https://github.com/Rich-Harris/magic-string) 为诸如添加或删除代码片段之类的基础转换提供了一种简单的方法来生成这样的映射。

包含多个来源的 sourcemap 会保留自身的 `sources` 和 `sourcesContent`，包括 `''` 和 `null` 条目。Rolldown 只为指向该模块的来源填补缺失、为 `null` 或为空的内容。来源等于模块 ID，或其绝对路径与模块 ID 归一化后相等时，就会被视为指向该模块。相对路径则需要以模块所在目录和 `sourceRoot` 为基准解析，得到归一化后的模块 ID。

如果生成 sourcemap 没有意义，请返回一个空的 sourcemap：

```js
return {
  code: transformedCode,
  map: { mappings: '' },
};
```

这样一来，输出 sourcemap 会将该代码排除在 `sources`、`sourcesContent` 和 `names` 之外。

如果转换没有移动代码，你可以通过返回 `null` 来保留现有的 sourcemap：

```js
return {
  code: transformedCode,
  map: null,
};
```

## 修改 AST {#changing-the-ast}

要修改 AST 并将它重新转换为代码，可以使用 [`esrap`](https://npmx.dev/package/esrap) 这样的代码生成器。Rolldown 没有内置此类工具。

例如，下面的插件会删除 `.ts` 和 `.tsx` 文件中的 `debugger` 语句：

```js
import { print } from 'esrap';
import tsx from 'esrap/languages/tsx';
import { walk } from 'oxc-walker';
import { parseSync } from 'rolldown/utils';

export default function removeDebugger() {
  return {
    name: 'remove-debugger',
    transform: {
      filter: { id: /\.tsx?$/, code: 'debugger' },
      handler(code, id) {
        // Unlike `this.parse`, `parseSync` also returns the comments.
        const { program, comments, errors } = parseSync(id, code);
        // Leave the code as is, so that Rolldown reports the syntax errors.
        if (errors.length > 0) return;

        // The AST only has offsets. esrap needs lines and columns for the comments and the sourcemap.
        const lines = code.split('\n');
        const positions = lines.flatMap((text, i) =>
          Array.from({ length: text.length + 1 }, (_, column) => ({ line: i + 1, column })),
        );

        walk(program, {
          enter(node) {
            const loc = { start: positions[node.start], end: positions[node.end] };
            Object.assign(node, { loc });
            if (node.type === 'DebuggerStatement') {
              this.replace({ ...node, type: 'EmptyStatement' });
            }
          },
        });

        const commentsWithLoc = comments.map((comment) => ({
          ...comment,
          loc: { start: positions[comment.start], end: positions[comment.end] },
        }));
        return print(program, tsx({ comments: commentsWithLoc }));
      },
    },
  };
}
```

`esrap` 不会输出 `#!` 行，因此本示例会将其移除。

## 转换代码块

要转换代码块，可以使用 [`renderChunk`](/reference/Interface.Plugin#renderchunk)。如果返回所应用转换的源映射，Rolldown 会将该映射与之前的转换组合起来，并根据以下选项重新构建 `x_google_ignoreList` 字段：

```js
import MagicString from 'magic-string';

export default function myPlugin() {
  return {
    name: 'example',
    renderChunk(code) {
      const s = new MagicString(code);
      s.prepend('/* banner */\n');
      return { code: s.toString(), map: s.generateMap({ hires: 'boundary' }) };
    },
  };
}
```

我们不建议在 [`generateBundle`](/reference/Interface.Plugin#generatebundle) 中进行转换。它在哈希处理之后运行，因此输出文件名会保留未转换代码的哈希值。它也在构建 `.map` 资源之后运行，因此编辑 `chunk.map` 不会更改该文件。话虽如此，如果必须在那里进行转换，请组合源映射并自行写入资源：

```js
import remapping from '@jridgewell/remapping';
import MagicString from 'magic-string';

export default function myPlugin() {
  return {
    name: 'example',
    generateBundle(options, bundle) {
      for (const chunk of Object.values(bundle)) {
        if (chunk.type !== 'chunk') continue;

        const s = new MagicString(chunk.code);
        // ...你的转换...
        if (!s.hasChanged()) continue;

        // 低分辨率映射可能会组合为空，因此请保留边界处的映射。
        const step = s.generateMap({ source: chunk.fileName, hires: 'boundary' });
        chunk.code = s.toString();

        if (chunk.map) {
          // 组合源映射
          chunk.map = remapping([step, chunk.map], () => null);

          // 输出文件来自此资源，而不是来自 `chunk.map`。
          const asset = bundle[`${chunk.fileName}.map`];
          if (asset) asset.source = chunk.map.toString();
        }
      }
    },
  };
}
```
