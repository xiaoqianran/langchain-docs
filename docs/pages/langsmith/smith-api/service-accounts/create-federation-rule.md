<!-- langchain-docs: Create federation rule | https://docs.langchain.com/langsmith/smith-api/service-accounts/create-federation-rule -->

# Create federation rule

/langsmith/langsmith-platform-openapi.json post /api/v1/service-accounts/{service_account_id}/federation-rules
Let tokens from an identity provider, with this subject and claims, act
as the service account.

Requires the permissions to create a service key with the account's
access. The account then stays until it is deleted, even after its last
key is removed. A service account can have at most 20 rules.