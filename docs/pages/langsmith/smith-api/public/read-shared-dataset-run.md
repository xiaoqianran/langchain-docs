<!-- langchain-docs: Read shared dataset run | https://docs.langchain.com/langsmith/smith-api/public/read-shared-dataset-run -->

# Read shared dataset run

/langsmith/langsmith-platform-openapi.json get /api/v1/public/{share_token}/datasets/runs/{run_id}
Get runs in projects run over a dataset that has been shared.

Deprecated: use
POST /api/v1/platform/public/{share_token}/datasets/runs/v2/query with the
run ID in ids.