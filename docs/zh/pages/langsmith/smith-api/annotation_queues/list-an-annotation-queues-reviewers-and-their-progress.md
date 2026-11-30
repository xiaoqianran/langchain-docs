<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List an annotation queue's reviewers and their progress | https://docs.langchain.com/langsmith/smith-api/annotation_queues/list-an-annotation-queues-reviewers-and-their-progress -->

# 列出注释队列的审阅者及其进度

/langsmith/langsmith-platform-openapi.json 获取 /api/v1/platform/annotation-queues/{queue_id}/reviewers
列出队列的审阅者，其中包含每个审阅者等待的审阅数量、已完成的审阅数量以及他们上次完成审阅的时间。包括队列名册上的每个人以及在队列中查看过的任何其他人，例如从名册中删除的人员； is_on_roster 可以区分它们。当无法查找审稿人时，姓名和电子邮件将被省略。仅支持单个队列，除非工作区启用了多审阅者，否则端点将返回 501。