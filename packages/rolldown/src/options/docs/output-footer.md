:::warning

When using `output.footer` with minification enabled, the footer content may be stripped out unless it is formatted as a legal comment. To ensure your footer persists through minification, do either:

- Use [`output.postFooter`](/reference/OutputOptions.postFooter) instead, which is added after minification, or
- Use one of these comment formats:
  - Comments starting with `/*!` (e.g., `/*! My footer */`)
  - Comments containing `@license` (e.g., `/* @license My footer */`)
  - Comments containing `@preserve` (e.g., `/* @preserve My footer */`)
  - Comments starting with `//!` (for single-line comments)

后一种方式的行为由 [`output.comments`](/reference/OutputOptions.comments) 选项控制，该选项默认保留这些特殊格式的注释。

:::

#### Examples

##### Expose the default export as `module.exports` for CJS output with all named exports as properties

```js
export default {
  output: {
    format: 'cjs',
    exports: 'named',
    footer: (chunk) => {
      if (chunk.isEntry) {
        return `
module.exports = exports.default;
module.exports.default = module.exports;
module.exports.foo = module.exports.default.foo;`;
      }
      return '';
    },
  },
};
```
