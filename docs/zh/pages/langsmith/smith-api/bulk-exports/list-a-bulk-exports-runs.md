<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List a bulk export's runs | https://docs.langchain.com/langsmith/smith-api/bulk-exports/list-a-bulk-exports-runs -->

# 列出批量导出的运行

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/platform/bulk-exports/{bulk_export_id}/runs
按 start_time 按分区顺序列出一次批量导出的运行。一次运行会导出导出时间范围的一个分区。传递next_cursor作为光标来读取下一页，直到next_cursor为null。