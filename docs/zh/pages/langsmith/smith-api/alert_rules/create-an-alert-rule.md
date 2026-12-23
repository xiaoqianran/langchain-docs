<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create an alert rule | https://docs.langchain.com/langsmith/smith-api/alert_rules/create-an-alert-rule -->

# 创建警报规则

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/platform/alerts/{session_id}
在跟踪项目上创建警报规则，并在其触发时通知操作。默认情况下，一个项目最多可以有 30 条规则。需要运行：读取项目；使用工作空间机密的 Dynatrace 或 PagerDuty 操作也需要工作空间：管理机密。