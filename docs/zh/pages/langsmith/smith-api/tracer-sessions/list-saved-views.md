<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List saved views | https://docs.langchain.com/langsmith/smith-api/tracer-sessions/list-saved-views -->

# 列出已保存的视图

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/sessions/{session_id}/views
列出项目的已保存视图，最新的在前，一次一页。将响应中的 next_cursor 作为光标传递以获取下一页；最后一页为空。如果项目不在工作区中，则返回 404。需要项目：阅读项目。