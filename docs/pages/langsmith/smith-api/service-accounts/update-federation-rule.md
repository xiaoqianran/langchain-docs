<!-- langchain-docs: Update federation rule | https://docs.langchain.com/langsmith/smith-api/service-accounts/update-federation-rule -->

# Update federation rule

/langsmith/langsmith-platform-openapi.json patch /api/v1/service-accounts/{service_account_id}/federation-rules/{rule_id}
Rename a federation rule or switch it on or off.

Renaming or switching a rule off requires the rights to manage the
account's keys; switching it off stops its tokens within about 30 seconds.
Switching it on requires the rights to create a key with the account's
access, as creating a rule does.