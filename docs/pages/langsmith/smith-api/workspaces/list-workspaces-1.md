<!-- langchain-docs: List workspaces | https://docs.langchain.com/langsmith/smith-api/workspaces/list-workspaces-1 -->

# List workspaces

/langsmith/langsmith-platform-openapi.json get /api/v2/workspaces
List the workspaces in the current organization where the caller has a role, with the caller's role and permissions in each. Workspaces are sorted by sort_by, then by id. Pass next_cursor as cursor to retrieve the next page, keeping the other query parameters unchanged. Pagination reflects the current workspaces on each request, rather than a snapshot.