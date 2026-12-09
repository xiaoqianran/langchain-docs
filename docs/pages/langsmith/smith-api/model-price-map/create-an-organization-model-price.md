<!-- langchain-docs: Create an organization model price | https://docs.langchain.com/langsmith/smith-api/model-price-map/create-an-organization-model-price -->

# Create an organization model price

/langsmith/langsmith-platform-openapi.json post /api/v1/orgs/current/model-price-map
Price a model for every workspace in the organization.

To price one of the organization's saved model configurations instead,
set `model_config_id` and leave out `match_pattern`. The caller also needs
`organization:manage-model-configs`.