<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Add a reviewer to an annotation queue | https://docs.langchain.com/langsmith/smith-api/annotation_queues/add-a-reviewer-to-an-annotation-queue -->

# 将审阅者添加到注释队列中

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/platform/annotation-queues/{queue_id}/reviewers
按身份 ID 将工作区成员添加到队列分配的审阅者中。添加已经是审阅者的人员不会改变任何内容，并且仍然返回 201。需要更新队列的权限。当工作区启用多审阅者队列并且队列是单个队列时，该人员必须是可以更新队列并创建反馈的活动工作区成员，否则请求将失败并显示 400；如果设置了队列的每个项目的评论，则可以为新审阅者提供无人打开的待审评论（请参阅should_redistribute）。