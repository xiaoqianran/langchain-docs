<!-- langchain-docs: Update an alert rule | https://docs.langchain.com/langsmith/smith-api/alert_rules/update-an-alert-rule -->

# Update an alert rule

/langsmith/langsmith-platform-openapi.json patch /api/v1/platform/alerts/{session_id}/{alert_rule_id}
Replaces an alert rule and its actions. Send every rule field; actions not sent back are deleted, and an action resent with its ID is kept. Saving clears any suspended actions. Changing what the rule counts restarts the data a change rule needs before it can fire. To mute or unmute without changing the rule or actions, send only status (muted or active) and, for a timed mute, a future muted_until timestamp.