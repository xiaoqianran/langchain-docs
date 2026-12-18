<!-- langchain-docs: List bulk exports | https://docs.langchain.com/langsmith/smith-api/bulk-exports/list-bulk-exports -->

# List bulk exports

/langsmith/langsmith-platform-openapi.json get /api/v2/platform/bulk-exports
Lists the current workspace's bulk exports, newest first. Pass next_cursor as cursor to read the next page, until next_cursor is null.