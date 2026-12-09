<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Delete Run | https://docs.langchain.com/langsmith/agent-server-api/thread-runs/delete-run -->

# 删除运行

/langsmith/agent-server-openapi.json 删除 /threads/{thread_id}/runs/{run_id}
按 ID 删除运行。

已弃用。要停止运行并丢弃其写入的内容，请使用 `action=rollback` 取消它。已完成的运行将保留在其线程的历史记录中，直到该线程被删除。