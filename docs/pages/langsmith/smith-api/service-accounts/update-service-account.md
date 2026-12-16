<!-- langchain-docs: Update service account | https://docs.langchain.com/langsmith/smith-api/service-accounts/update-service-account -->

# Update service account

/langsmith/langsmith-platform-openapi.json patch /api/v1/service-accounts/{service_account_id}
Rename a service account or change its roles and workspaces.

Changes apply to every credential of the account. Requires permission to
manage the account's keys, and, for access changes, permission to create a
service key with the resulting access. A credential cannot change its own
account.