如果此钩子抛出错误，Rolldown 会跳过其余的 `renderError` 钩子。报告的错误会在其 `errors` 数组中先列出原始输出生成错误，再列出该钩子的错误。
