<!-- langchain-docs: List workspaces | https://docs.langchain.com/langsmith/smith-api/workspaces/list-workspaces -->

# List workspaces

/langsmith/langsmith-platform-openapi.json get /api/v1/workspaces
Get all workspaces visible to this auth in the current org. Does not create a new workspace/org.

Deprecated: use GET /api/v2/workspaces, which returns an object with items
and next_cursor. Pass next_cursor as cursor until it is null. The
include_deleted option is supported on both versions.