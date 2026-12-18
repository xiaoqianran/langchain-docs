<!-- langchain-docs: List playground settings | https://docs.langchain.com/langsmith/smith-api/playground-settings/list-playground-settings-1 -->

# List playground settings

/langsmith/langsmith-platform-openapi.json get /api/v2/playground-settings
List the saved model configurations (playground settings) the caller can use, in ascending creation order: the current workspace's and its organization's, or only one of them with scope. With an X-Tenant-Id header this requires prompts:read in the workspace. Without one, only scope=organization is allowed, and it requires organization:read. OAuth client secrets are always masked, and OAuth header values are masked for callers without permission to manage model configurations. Simple configurations are returned as LangChain constructors. Pass next_cursor as cursor to get the next page, keeping scope unchanged. Each page reflects the current settings rather than a snapshot.