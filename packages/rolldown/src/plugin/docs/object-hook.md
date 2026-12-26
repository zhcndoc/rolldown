## Additional Properties

### order

- Type: `"pre" | "post" | null`

If there are several plugins implementing this hook, either run this plugin first (`"pre"`), last (`"post"`), or in the user-specified position (no value or `null`).

If several plugins use `"pre"` or `"post"`, Rolldown runs them in the user-specified order. This option can be used for all plugin hooks.

#### Example

```js
export default function resolveFirst() {
  return {
    name: 'resolve-first',
    resolveId: {
      order: 'pre',
      handler(source) {
        if (source === 'external') {
          return { id: source, external: true };
        }
        return null;
      },
    },
  };
}
```

### filter

- Type: [`HookFilter`](/reference/Interface.HookFilter) | `TopLevelFilterExpression`[] (depends on hook)

Run this plugin hook only when the specified filter returns true. This property is only available for [`resolveId`](/reference/Interface.Plugin#resolveid), [`load`](/reference/Interface.Plugin#load), [`transform`](/reference/Interface.Plugin#transform), and [`renderChunk`](/reference/Interface.Plugin#renderchunk) hooks. See [Plugin Hook Filters](/apis/plugin-api/hook-filters) for the properties supported by each hook.

#### Example

```js
export default function jsxAdditionalTransform() {
  return {
    name: 'jsxAdditionalTransform',
    transform: {
      filter: {
        id: '*.jsx',
        code: '<Custom',
      },
      handler(code) {
        // transform <Custom /> here
      },
    },
  };
}
```

### cache

- Type: `boolean`

`true` 允许 Rolldown 跳过此钩子并复用之前构建时保存的结果。该属性仅适用于 [`resolveId`](/reference/Interface.Plugin#resolveid)、[`resolveDynamicImport`](/reference/Interface.Plugin#resolvedynamicimport)、[`load`](/reference/Interface.Plugin#load) 和 [`transform`](/reference/Interface.Plugin#transform) 钩子。只有设置了 `experimental.cache` 选项时才会生效。

缓存默认关闭：未设置 `cache: true` 时，每次构建都会运行该钩子。`experimental.cache.assumeCacheableHooks` 选项可以将未设置 `cache` 的钩子视为已设置 `cache: true`，但绝不会更改设置了 `cache: false` 的钩子。

只有为模块运行过的上述钩子全都设置了 `cache: true`，该模块才会获得保存的结果。因 `filter` 而针对该模块跳过的钩子不计入内。

设置 `cache: true` 说明插件保证，跳过该钩子不会丢失其他钩子需要的任何内容。例如，如果 `transform` 钩子将数据存储到变量中供后续 `renderChunk` 钩子使用，就不能设置 `cache: true`，因为跳过 `transform` 钩子时该变量为空。

这类钩子可以改为通过 `meta` 返回数据。Rolldown 会保存钩子返回的 `meta` 和 `moduleSideEffects`，并在跳过钩子时还原它们。后续钩子可以通过 `this.getModuleInfo(id)` 读取这些数据，与不使用缓存的构建相同。

在设置了 `cache: true` 的钩子中，不要通过 `this.getModuleInfo(id)` 读取或更改任何 `id` 的 `meta` 或 `moduleSideEffects`。例如，不要写入 `this.getModuleInfo(id).meta.icons = ['search']`。这样做或调用 `this.load` 都会使该钩子调用对应的模块无法获得保存的结果。

Rolldown 将 `meta` 保存为 JSON。其中的值必须是字符串、有限数值、布尔值、`null`、数组或普通对象。同一个对象不能在一份 `meta` 中使用两次。`undefined` 仅可用作 `meta` 的顶层键值。值内部的 getter、setter、冻结或密封的对象也无法保存。如果钩子返回了其他值，例如 `Set` 或函数，Rolldown 不会为该模块保存结果，并打印警告 `PERSISTENT_CACHE_UNSAVABLE_META`。Rolldown 不支持在多个模块的 `meta` 中使用同一个对象：请为每个模块返回一个新对象，例如 `meta: { icons: [...icons] }`。重启后，每个模块都有自己保存值的副本。Rolldown 同样会将钩子的日志保存为 JSON。如果日志保存为 JSON 后会发生变化，例如包含 `Error` 的日志，则不会为该模块保存结果。

#### Example

```js
export default function replaceVersion() {
  return {
    name: 'replace-version',
    transform: {
      cache: true,
      filter: { id: /\.js$/, code: '__VERSION__' },
      handler(code) {
        // The result depends only on `code`, so the saved result is always correct.
        return code.replaceAll('__VERSION__', '"1.0.0"');
      },
    },
  };
}
```

### ~~sequential~~

- Type: `boolean`

#### Deprecated

This option is only for Rollup plugin compatibility. Hooks always work as `sequential: true`.
