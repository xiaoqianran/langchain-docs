<!-- langchain-docs: List current workspace secrets | https://docs.langchain.com/langsmith/smith-api/workspaces/list-current-workspace-secrets -->

# List current workspace secrets

/langsmith/langsmith-platform-openapi.json get /api/v1/workspaces/current/secrets
List the current workspace's secret keys. Values are never returned.

Deprecated: use GET /api/v2/workspaces/current/secrets, which returns an
object with items and next_cursor. Pass next_cursor as cursor until it is
null. The include_configs option is supported on both versions.