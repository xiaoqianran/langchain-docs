<!-- langchain-docs: List bulk export destinations | https://docs.langchain.com/langsmith/smith-api/bulk-exports/list-bulk-export-destinations -->

# List bulk export destinations

/langsmith/langsmith-platform-openapi.json get /api/v2/platform/bulk-exports/destinations
Lists the current workspace's bulk export destinations, newest first. Credentials are never returned; credentials_keys names the ones that are set. Pass next_cursor as cursor to read the next page, until next_cursor is null.