<!-- langchain-docs: Create service account API key | https://docs.langchain.com/langsmith/smith-api/service-accounts/create-service-account-api-key -->

# Create service account API key

/langsmith/langsmith-platform-openapi.json post /api/v1/service-accounts/{service_account_id}/api-keys
Add an API key to a service account.

The key acts as the account, with its access. The account then stays
until it is deleted, even after its last key is removed. Requires the
permissions to create a service key with the account's access.