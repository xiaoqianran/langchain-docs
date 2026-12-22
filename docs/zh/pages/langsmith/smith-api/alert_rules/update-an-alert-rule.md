<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Update an alert rule | https://docs.langchain.com/langsmith/smith-api/alert_rules/update-an-alert-rule -->

# 更新一条警报规则

/langsmith/langsmith-platform-openapi.json 补丁 /api/v1/platform/alerts/{session_id}/{alert_rule_id}
更新警报规则。要在不更改规则或操作的情况下静音或取消静音，请仅发送状态（静音或活动），并且对于定时静音，发送未来 muted_until 时间戳。