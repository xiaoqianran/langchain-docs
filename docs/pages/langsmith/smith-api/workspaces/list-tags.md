<!-- langchain-docs: List tags | https://docs.langchain.com/langsmith/smith-api/workspaces/list-tags -->

# List tags

/langsmith/langsmith-platform-openapi.json get /api/v1/workspaces/current/tags
List the workspace's tag keys, each with its values.

With resource_type, only values applied to at least one resource of that
type are returned, and keys with no such values are left out.