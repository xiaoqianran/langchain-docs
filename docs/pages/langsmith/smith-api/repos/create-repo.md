<!-- langchain-docs: Create repo | https://docs.langchain.com/langsmith/smith-api/repos/create-repo -->

# Create repo

/langsmith/langsmith-platform-openapi.json post /api/v1/repos
Create an empty repo in the current workspace.

Push content to it with a commit. Returns 409 when the workspace already
has a repo with the same handle.