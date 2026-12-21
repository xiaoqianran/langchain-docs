<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Delete annotation queue items | https://docs.langchain.com/langsmith/smith-api/annotation_queues/delete-annotation-queue-items -->

# 删除注释队列项

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/platform/annotation-queues/{queue_id}/items/delete
按项目 ID 从单个注释队列中删除 RUN 或 THREAD 项目，或按运行 ID 删除 RUN 项目。提供 item_ids 或 run_ids，但不能同时提供两者。活动的和已完成的项目都可以删除。使用 run_ids，每次运行的每个项目都会被删除。