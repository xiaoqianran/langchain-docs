<!-- langchain-docs: Create rule | https://docs.langchain.com/langsmith/smith-api/run/create-rule -->

# Create rule

/langsmith/langsmith-platform-openapi.json post /api/v1/runs/rules
Create a run rule (automation) on a tracing project or dataset.

The rule picks runs by filter and sampling rate, then evaluates them, adds them
to an annotation queue or dataset, or sends them to webhooks. Set exactly one of
session_id and dataset_id. Requires the rules:create permission.