<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Set a final answer on a completed annotation queue item | https://docs.langchain.com/langsmith/smith-api/annotation_queues/set-a-final-answer-on-a-completed-annotation-queue-item -->

# 对已完成的注释队列项设置最终答案

/langsmith/langsmith-platform-openapi.json 把 /api/v1/platform/annotation-queues/{queue_id}/items/{item_id}/finals/{key}
当项目的审阅者不同意时，设置下游使用一个标题键的答案。即使在审阅者同意后，已经有最终的密钥也可以更改。多选键采用值中的类别标签列表。对于 API 密钥调用者来说，final_set_by 为空。 Final 还会在项目的运行或其线程的最新运行中使用键 {key}.final 保存为反馈。