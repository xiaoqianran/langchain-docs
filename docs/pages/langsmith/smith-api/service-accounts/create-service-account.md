<!-- langchain-docs: Create service account | https://docs.langchain.com/langsmith/smith-api/service-accounts/create-service-account -->

# Create service account

/langsmith/langsmith-platform-openapi.json post /api/v1/service-accounts
Create a service account.

The account gets the access a service key with the same fields would get,
and requires the same permissions. Add keys to it with
POST /service-accounts/{service_account_id}/api-keys.