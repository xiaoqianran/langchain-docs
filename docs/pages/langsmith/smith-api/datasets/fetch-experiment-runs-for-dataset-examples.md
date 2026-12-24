<!-- langchain-docs: Fetch experiment runs for dataset examples | https://docs.langchain.com/langsmith/smith-api/datasets/fetch-experiment-runs-for-dataset-examples -->

# Fetch experiment runs for dataset examples

/langsmith/langsmith-platform-openapi.json post /api/v2/datasets/{dataset_id}/experiment-runs
Returns a paginated page of dataset examples with runs from the requested experiments.
Response uses the canonical `{items, next_cursor}` envelope.

`example_filter` restricts the page to examples whose reference outputs match all of its conditions, matched like a run's output key filter, for example `{"outputs": [{"key": {"operator": "eq", "value": "shouldDelegate"}, "value": {"operator": "contains", "value": "true"}}]}`. It uses only the first 1000 matching examples, by example ID. It returns 400 when the dataset is too large to filter, and 503 when the filter takes too long to evaluate.

Self-hosted deployments require LangSmith `v0.16` or later.