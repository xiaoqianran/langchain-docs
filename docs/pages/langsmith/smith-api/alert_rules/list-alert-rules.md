<!-- langchain-docs: List alert rules | https://docs.langchain.com/langsmith/smith-api/alert_rules/list-alert-rules -->

# List alert rules

/langsmith/langsmith-platform-openapi.json get /api/v1/platform/alerts
Lists the workspace's alert rules, newest first, each with its actions. Only rules on tracing projects the caller can read are listed.
Page with page_size and cursor: pass next_cursor from the previous response as cursor, until next_cursor is null.
The limit and offset parameters are still accepted but cannot be combined with page_size or cursor.