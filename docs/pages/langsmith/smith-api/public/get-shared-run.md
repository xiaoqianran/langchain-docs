<!-- langchain-docs: Get shared run | https://docs.langchain.com/langsmith/smith-api/public/get-shared-run -->

# Get shared run

/langsmith/langsmith-platform-openapi.json get /api/v1/public/{share_token}/run
Get the shared run.

Deprecated: use POST /api/v2/public/{share_token}/runs/query with ID,
START_TIME and IS_ROOT in selects to find the root run. For its full inputs
and outputs, then call GET /api/v2/public/{share_token}/run/{run_id} with that
start_time, and INPUTS and OUTPUTS in selects.