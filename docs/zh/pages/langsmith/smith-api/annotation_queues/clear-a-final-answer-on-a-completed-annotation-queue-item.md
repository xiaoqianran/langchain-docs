<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Clear a final answer on a completed annotation queue item | https://docs.langchain.com/langsmith/smith-api/annotation_queues/clear-a-final-answer-on-a-completed-annotation-queue-item -->

# 清除已完成注释队列项目的最终答案

/langsmith/langsmith-platform-openapi.json 删除 /api/v1/platform/annotation-queues/{queue_id}/items/{item_id}/finals/{key}
删除一个标题键的最后一个。关键的答案取决于评审者的多数，或者当他们不同意时为空。清除没有结尾的密钥成功。同时删除项目的 {key}.final 反馈。