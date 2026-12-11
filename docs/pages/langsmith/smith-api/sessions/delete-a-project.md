<!-- langchain-docs: Delete a project | https://docs.langchain.com/langsmith/smith-api/sessions/delete-a-project -->

# Delete a project

/langsmith/langsmith-platform-openapi.json delete /api/v2/sessions/{session_id}
Deletes a tracing project or experiment. The project is removed before the response; its runs, feedback and stored files are cleaned up in the background shortly after.
Deleting a project that does not exist, including one already deleted, also returns 204, so the request is safe to retry.