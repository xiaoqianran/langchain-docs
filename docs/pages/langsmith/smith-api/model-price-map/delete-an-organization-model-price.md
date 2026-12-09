<!-- langchain-docs: Delete an organization model price | https://docs.langchain.com/langsmith/smith-api/model-price-map/delete-an-organization-model-price -->

# Delete an organization model price

/langsmith/langsmith-platform-openapi.json delete /api/v1/orgs/current/model-price-map/{id}
Delete an organization model price, whether or not it exists.

Deleting a model config's price also needs
`organization:manage-model-configs`.