<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Delete projects | https://docs.langchain.com/langsmith/smith-api/sessions/delete-projects -->

# 删除项目

/langsmith/langsmith-platform-openapi.json 删除 /api/v2/sessions
删除最多 100 个跟踪项目或实验，每个项目或实验都是独立的：无法删除的项目将被保留并报告为“失败”，而不会停止其他项目。
按请求顺序返回每个不同 ID 的一种状态。不存在的项目（包括已删除的项目）将报告为“已删除”，因此可以安全地重试该请求。
删除的项目在回复前被删除；他们的运行、反馈和存储的文件很快就会在后台被清理。