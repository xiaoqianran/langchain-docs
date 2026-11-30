<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List current workspace secrets | https://docs.langchain.com/langsmith/smith-api/workspaces/list-current-workspace-secrets -->

# 列出当前工作区秘密

/langsmith/langsmith-platform-openapi.json 获取 /api/v1/workspaces/current/secrets
列出当前工作区的密钥。值永远不会返回。

已弃用：使用 GET /api/v2/workspaces/current/secrets，它会返回
带有 items 和 next_cursor 的对象。将 next_cursor 作为光标传递，直到它成为
空。两个版本都支持 include_configs 选项。