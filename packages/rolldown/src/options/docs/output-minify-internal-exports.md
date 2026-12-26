#### In-depth

For example, if you have the following code:

```js
// main.js
import './lib.js';

// lib.js
import('./dynamic.js');
export const importantValue = { answer: 42 };

// dynamic.js
import { importantValue } from './lib.js';
console.log(importantValue);
```

The output with `minifyInternalExports: false` will be:

```js
// main.js
import('./dynamic-CCJ-yTfk.js');
const importantValue = { answer: 42 };

export { importantValue };

// dynamic-CCJ-yTfk.js
import { importantValue } from './main.js';

console.log(importantValue);
```

On the other hand, the output with `minifyInternalExports: true` will be:

```js
// main.js
import('./dynamic-CCJ-yTfk.js');
const importantValue = { answer: 42 };

export { importantValue as t };

// dynamic-CCJ-yTfk.js
import { t as importantValue } from './main.js';

console.log(importantValue);
```

Even though it appears that setting this option to `true` makes the output larger, it actually makes it smaller if a minifier is used. In this case, `export { importantValue as t }` can become e.g., `export{t as e}` or even `export{t}`, while otherwise it would produce `export{ a as importantValue }` because a minifier usually will not change export signatures.

#### 使用 `experimental.chunkImportMap` 时

默认情况下，名称按顺序分配。添加或移除某个 chunk 的一项导出可能会让其他导出改名，进而改变所有导入它们的 chunk。

启用 [`experimental.chunkImportMap`](/reference/InputOptions.experimental) 后，每个名称会改为根据相应导出的哈希生成，因此在所导入的 chunk 中添加或移除其他导出不会导致当前 chunk 发生变化。这些名称在大多数情况下最长为 3 个字符，因此输出会稍大一些。
