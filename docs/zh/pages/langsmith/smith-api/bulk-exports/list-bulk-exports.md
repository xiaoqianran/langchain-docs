<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List bulk exports | https://docs.langchain.com/langsmith/smith-api/bulk-exports/list-bulk-exports -->

# 列出批量导出

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/platform/bulk-exports
列出当前工作区的批量导出，最新的在前。传递next_cursor作为光标来读取下一页，直到next_cursor为null。