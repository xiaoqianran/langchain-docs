<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Send a test alert | https://docs.langchain.com/langsmith/smith-api/alert_rules/send-a-test-alert -->

# 发送测试警报

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/platform/alerts/{session_id}/test
向请求正文中的每个操作发送测试通知，在规则名称和描述之前添加 [Test]，以便您可以在保存之前检查配置。不会保存任何内容，也不会通知引擎。需要运行：读取项目；使用工作空间机密的 Dynatrace 或 PagerDuty 操作也需要工作空间：管理机密。