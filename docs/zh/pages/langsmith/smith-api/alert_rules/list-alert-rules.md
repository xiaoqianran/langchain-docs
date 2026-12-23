<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List alert rules | https://docs.langchain.com/langsmith/smith-api/alert_rules/list-alert-rules -->

# 列出警报规则

/langsmith/langsmith-platform-openapi.json 获取 /api/v1/platform/alerts
列出工作区的警报规则（最新的在前），每个规则及其操作。仅列出调用者可以读取的跟踪项目的规则。
具有 page_size 和光标的页面：将上一个响应中的 next_cursor 作为光标传递，直到 next_cursor 为 null。
limit 和 offset 参数仍然被接受，但不能与 page_size 或游标结合使用。