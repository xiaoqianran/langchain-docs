<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Edit your answer on a completed annotation queue item | https://docs.langchain.com/langsmith/smith-api/annotation_queues/edit-your-answer-on-a-completed-annotation-queue-item -->

# 编辑已完成注释队列项目的答案

/langsmith/langsmith-platform-openapi.json 把 /api/v1/platform/annotation-queues/{queue_id}/items/{item_id}/reviews/{key}
将您自己的答案替换为一个评分标准键并更新该项目的协议。只有完成该项目的审阅者才能编辑他们的答案。多选键采用值中的类别标签列表；自由文本键采用文本值。一个空荡荡的身体就清除了你的答案。