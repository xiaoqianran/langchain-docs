<!-- langchain-docs: Delete projects | https://docs.langchain.com/langsmith/smith-api/sessions/delete-projects -->

# Delete projects

/langsmith/langsmith-platform-openapi.json delete /api/v2/sessions
Deletes up to 100 tracing projects or experiments, each independently: a project that cannot be deleted is kept and reported as FAILED without stopping the others.
Returns one status per distinct ID, in request order. A project that does not exist, including one already deleted, is reported as DELETED, so the request is safe to retry.
Deleted projects are removed before the response; their runs, feedback and stored files are cleaned up in the background shortly after.