<!-- langchain-docs: Delete repo | https://docs.langchain.com/langsmith/smith-api/repos/delete-repo -->

# Delete repo

/langsmith/langsmith-platform-openapi.json delete /api/v1/repos/{owner}/{repo}
Delete a repo with all its commits and tags.

Deleting a repo that does not exist succeeds. In restricted mode only the
repo's owners can delete it.