<!-- langchain-docs: List workspace secrets | https://docs.langchain.com/langsmith/smith-api/workspaces/list-workspace-secrets -->

# List workspace secrets

/langsmith/langsmith-platform-openapi.json get /api/v2/workspaces/current/secrets
List the current workspace's secret keys in ascending key order. Secret values are never returned. Set include_configs to include allowed hosts and header configuration. Pass next_cursor as cursor to retrieve the next page, keeping include_configs unchanged. Pagination reflects the current secrets on each request, rather than a snapshot.