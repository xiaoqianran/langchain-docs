<!-- langchain-docs: List a bulk export's runs | https://docs.langchain.com/langsmith/smith-api/bulk-exports/list-a-bulk-exports-runs -->

# List a bulk export's runs

/langsmith/langsmith-platform-openapi.json get /api/v2/platform/bulk-exports/{bulk_export_id}/runs
Lists the runs of one bulk export in the order of their partitions, by start_time. A run exports one partition of the export's time range. Pass next_cursor as cursor to read the next page, until next_cursor is null.