<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Remove a reviewer from an annotation queue | https://docs.langchain.com/langsmith/smith-api/annotation_queues/remove-a-reviewer-from-an-annotation-queue -->

# 从注释队列中删除审阅者

/langsmith/langsmith-platform-openapi.json 删除 /api/v1/platform/annotation-queues/{queue_id}/reviewers/{identity_id}
根据身份 ID 从队列指定的审阅者中删除人员。删除非审阅者不会改变任何内容，并且仍然返回 204。需要更新队列的权限。当工作区启用多审阅者队列并且队列是单个队列时，其未完成的审阅将转至其余审阅者，如果留下的审阅者数量少于队列中每个项目的审阅数量，则请求将失败并返回 400。