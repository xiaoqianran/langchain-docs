<!-- langchain-docs: List repos | https://docs.langchain.com/langsmith/smith-api/repos/list-repos -->

# List repos

/langsmith/langsmith-platform-openapi.json get /api/v1/repos
List the prompt, file, agent and skill repos the caller can read.

Returns the current workspace's repos and public repos, sorted by likes
by default. Only prompt repos are returned unless repo_types is set, and
archived repos are hidden unless is_archived is set.

Page with page_size and cursor: pass next_cursor from the previous response
as cursor until next_cursor is null. The limit and offset parameters are
still accepted but cannot be combined with cursor.