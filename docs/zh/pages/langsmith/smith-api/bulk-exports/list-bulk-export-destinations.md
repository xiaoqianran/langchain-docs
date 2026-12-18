<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List bulk export destinations | https://docs.langchain.com/langsmith/smith-api/bulk-exports/list-bulk-export-destinations -->

# 列出批量导出目的地

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/platform/bulk-exports/destinations
列出当前工作区的批量导出目标，最新的在前。凭证绝不会退回； credentials_keys 命名所设置的密钥。传递next_cursor作为光标来读取下一页，直到next_cursor为null。