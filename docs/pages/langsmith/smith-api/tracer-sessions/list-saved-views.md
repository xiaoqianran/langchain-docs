<!-- langchain-docs: List saved views | https://docs.langchain.com/langsmith/smith-api/tracer-sessions/list-saved-views -->

# List saved views

/langsmith/langsmith-platform-openapi.json get /api/v2/sessions/{session_id}/views
Lists a project's saved views, newest first, a page at a time. Pass next_cursor from a response as cursor to get the next page; it is null on the last page. Returns 404 if the project is not in the workspace. Requires projects:read on the project.