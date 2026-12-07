<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create annotation queue item status | https://docs.langchain.com/langsmith/smith-api/annotation_queues/create-annotation-queue-item-status -->

# 创建注释队列项状态

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/platform/annotation-queues/items/{queue_item_id}/status
记录 RUN 或 THREAD 注释队列项的调用者的审阅者状态。空状态会重新显示该审阅者的项目。当此状态关闭项目时，响应中的 `is_archived` 为 true。服务帐户不是审阅者。服务帐户的 `completed` 仅关闭队列中的项目，每个项目有 1 个审阅且没有分配审阅者。在所有其他队列中，仅计算人员的完成情况，而服务帐户的 `completed` 返回 409 并且不记录任何内容。