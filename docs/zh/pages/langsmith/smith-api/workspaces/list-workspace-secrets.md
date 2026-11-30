<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List workspace secrets | https://docs.langchain.com/langsmith/smith-api/workspaces/list-workspace-secrets -->

# 列出工作区秘密

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/workspaces/current/secrets
按密钥升序列出当前工作区的密钥。秘密值永远不会返回。设置 include_configs 以包含允许的主机和标头配置。传递 next_cursor 作为光标以检索下一页，保持 include_configs 不变。分页反映每个请求的当前机密，而不是快照。