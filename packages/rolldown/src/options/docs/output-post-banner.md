#### Examples

##### Adding build info

```js
import pkg from './package.json' with { type: 'json' };
import { execSync } from 'node:child_process';

const gitHash = execSync('git rev-parse --short HEAD').toString().trim();

export default {
  output: {
    minify: true,
    postBanner: `/* ${pkg.name}@${pkg.version} (${gitHash}) */`,
  },
};
```

##### 为启动 chunk 添加 V8 编译提示

如果文件以[显式编译提示](https://v8.dev/blog/explicit-compile-hints) `//# allFunctionsCalledOnLoad` 开头，Chrome 就会在加载时编译文件中的每个函数。

请仅将它添加到启动时运行的 chunk，因为编译未使用的函数会消耗时间和内存。

与 `banner` 不同，`postBanner` 在压缩之后添加，因此压缩器不会移除该注释。

```js
export default {
  input: { startup: './src/startup.js', app: './src/app.js' },
  output: {
    postBanner: (chunk) => (chunk.name === 'startup' ? '//# allFunctionsCalledOnLoad' : ''),
  },
};
```
