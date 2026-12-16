<!-- langchain-docs: Delete service account | https://docs.langchain.com/langsmith/smith-api/service-accounts/delete-service-account -->

# Delete service account

/langsmith/langsmith-platform-openapi.json delete /api/v1/service-accounts/{service_account_id}
Delete a service account and every API key of it.

Requires organization:service-key:manage, or the rights to manage the
keys of a workspace account in all of its workspaces.