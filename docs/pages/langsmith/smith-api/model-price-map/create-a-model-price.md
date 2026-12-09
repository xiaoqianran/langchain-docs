<!-- langchain-docs: Create a model price | https://docs.langchain.com/langsmith/smith-api/model-price-map/create-a-model-price -->

# Create a model price

/langsmith/langsmith-platform-openapi.json post /api/v1/model-price-map
Create a custom model price for this workspace.

The entry prices LLM runs whose model name matches `match_pattern`. It
applies to runs ingested after it takes effect, which can take a few
minutes; costs already recorded on existing runs are not recomputed.
Costs are in US dollars per token.

Returns 409 if the workspace already has an entry with the same name,
match pattern, match path, provider, start time, and prompt token
threshold.

To price one saved model configuration instead of a model name, set
`model_config_id` and leave out `match_pattern`. The configuration must
belong to this workspace, and the caller also needs permission to edit
it: `prompts:update`, plus `workspaces:manage-model-configs` for a simple
configuration.