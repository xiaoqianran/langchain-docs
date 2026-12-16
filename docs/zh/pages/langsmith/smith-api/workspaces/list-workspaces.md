<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List workspaces | https://docs.langchain.com/langsmith/smith-api/workspaces/list-workspaces -->

# 列出工作空间

/langsmith/langsmith-platform-openapi.json 获取 /api/v1/workspaces
获取当前组织中此身份验证可见的所有工作区。不创建新的工作区/组织。

已弃用：使用 GET /api/v2/workspaces，它返回包含项目的对象
和下一个光标。传递 next_cursor 作为游标，直到它为空。的
两个版本都支持 include_deleted 选项。