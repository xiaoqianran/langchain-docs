<!-- langchain-docs: Create an alert rule | https://docs.langchain.com/langsmith/smith-api/alert_rules/create-an-alert-rule -->

# Create an alert rule

/langsmith/langsmith-platform-openapi.json post /api/v1/platform/alerts/{session_id}
Creates an alert rule on a tracing project, with the actions it notifies when it fires. A project can have at most 30 rules by default. Requires runs:read on the project; a Dynatrace or PagerDuty action that uses a workspace secret also requires workspaces:manage-secrets.