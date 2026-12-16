<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List repos | https://docs.langchain.com/langsmith/smith-api/repos/list-repos -->

# 列出存储库

/langsmith/langsmith-platform-openapi.json 获取 /api/v1/repos
列出调用者可以读取的提示、文件、代理和技能存储库。

返回当前工作区的存储库和公共存储库，按喜欢排序
默认情况下。除非设置了 repo_types，否则仅返回提示存储库，并且
除非设置了 is_archived ，否则存档的存储库将被隐藏。

带有 page_size 和光标的页面：从上一个响应传递 next_cursor
作为光标，直到 next_cursor 为空。限制和偏移参数是
仍然接受，但不能与光标组合。