<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Update an alert rule | https://docs.langchain.com/langsmith/smith-api/alert_rules/update-an-alert-rule -->

# 更新一条警报规则

/langsmith/langsmith-platform-openapi.json 补丁 /api/v1/platform/alerts/{session_id}/{alert_rule_id}
替换警报规则及其操作。发送每个规则字段；未发回的操作将被删除，并保留重新发送的操作及其 ID。保存会清除所有暂停的操作。更改规则计数的内容会重新启动更改规则在触发之前所需的数据。要在不更改规则或操作的情况下静音或取消静音，请仅发送状态（静音或活动），并且对于定时静音，发送未来 muted_until 时间戳。