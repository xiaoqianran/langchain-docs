<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List workspaces | https://docs.langchain.com/langsmith/smith-api/workspaces/list-workspaces-1 -->

# 列出工作空间

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/workspaces
列出当前组织中调用者具有角色的工作区，以及每个工作区中调用者的角色和权限。工作空间先按 sort_by 排序，然后按 id 排序。传递 next_cursor 作为光标来检索下一页，保持其他查询参数不变。分页反映每个请求的当前工作区，而不是快照。