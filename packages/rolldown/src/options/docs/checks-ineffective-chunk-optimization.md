::: code-group

```js [main.js]
import { service } from './barrel.js';

console.log(service);
import('./splash.js').then((m) => console.log(m.splash));
import('./barrel.js').then((m) => console.log(m.service));
```

```js [barrel.js]
export { slug } from './slug.js';
export const service = 'service';
```

```js [splash.js]
import { service } from './barrel.js';
import { slug } from './slug.js';

export const splash = service + slug;
```

```js [slug.js]
export const slug = 'slug';
```

:::

`barrel.js` 被动态导入，因此其所在的 chunk 保留了所有导出，包括从 `slug.js` 重新导出但没有任何地方通过它读取的值。只有 `splash.js` 使用 `slug.js`，所以 `slug.js` 属于 `splash.js` 的 chunk，而 `barrel.js` 的 chunk 为了重新导出又会导入这个 chunk。`splash.js` 又反过来导入了 `barrel.js`，因此 `avoidRedundantChunkLoads` 规划时使用的 chunk 图从一开始就有环，本次构建中该优化不会合并任何模块：

```text
[INEFFECTIVE_CHUNK_OPTIMIZATION] `avoidRedundantChunkLoads` cannot fold modules into the chunks that already load them: the chunk graph it plans on has 1 import cycle(s) before any fold. ...
  Cycle 1:
    barrel.js re-exports from slug.js
    splash.js imports barrel.js
```

从 `barrel.js` 移除未使用的重新导出即可打破循环。也可以直接动态导入声明该值的模块，避免通过 Barrel 模块导入，这样 Barrel 模块就不会成为入口。

只有在循环导致优化无法合并至少一个模块时，才会发出警告。如果构建的 chunk 图中有这样的环，但没有可合并的模块，则不会发出警告。
