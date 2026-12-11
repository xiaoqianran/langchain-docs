<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Delete a project | https://docs.langchain.com/langsmith/smith-api/sessions/delete-a-project -->

# 删除项目

/langsmith/langsmith-platform-openapi.json 删除 /api/v2/sessions/{session_id}
删除跟踪项目或实验。响应前项目已被删除；其运行、反馈和存储的文件不久后就会在后台清理。
删除不存在的项目（包括已删除的项目）也会返回 204，因此可以安全地重试该请求。