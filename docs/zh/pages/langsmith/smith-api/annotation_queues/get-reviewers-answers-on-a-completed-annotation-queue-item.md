<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Get reviewers' answers on a completed annotation queue item | https://docs.langchain.com/langsmith/smith-api/annotation_queues/get-reviewers-answers-on-a-completed-annotation-queue-item -->

# 获取审阅者对已完成注释队列项目的答案

/langsmith/langsmith-platform-openapi.json 获取 /api/v1/platform/annotation-queues/{queue_id}/items/{item_id}/reviews
对于每个评分标准键：审阅者是否同意，最终是否已设置，以及每个审阅者的答案。审阅者按照他们完成项目的顺序列出。当呼叫者看不到其他工作区成员时，他们的姓名和电子邮件为空。除非该项目已完成，否则返回 404。