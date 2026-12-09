<!-- langchain-docs: Delete Run | https://docs.langchain.com/langsmith/agent-server-api/thread-runs/delete-run -->

# Delete Run

/langsmith/agent-server-openapi.json delete /threads/{thread_id}/runs/{run_id}
Delete a run by ID.

Deprecated. To stop a run and discard what it wrote, cancel it with `action=rollback`. A finished run stays in its thread's history until the thread is deleted.