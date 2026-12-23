<!-- langchain-docs: Send a test alert | https://docs.langchain.com/langsmith/smith-api/alert_rules/send-a-test-alert -->

# Send a test alert

/langsmith/langsmith-platform-openapi.json post /api/v1/platform/alerts/{session_id}/test
Sends a test notification to each action in the request body, with [Test] before the rule's name and description, so you can check the configuration before saving. Nothing is saved, and Engine is never notified. Requires runs:read on the project; a Dynatrace or PagerDuty action that uses a workspace secret also requires workspaces:manage-secrets.