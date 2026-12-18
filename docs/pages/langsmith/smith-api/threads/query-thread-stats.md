<!-- langchain-docs: Query thread stats | https://docs.langchain.com/langsmith/smith-api/threads/query-thread-stats -->

# Query thread stats

/langsmith/langsmith-platform-openapi.json post /api/v2/threads/stats
GET with body payload — no resources created. Returns aggregate statistics for threads in a tracing project.
The response includes the thread counts, run counts, latency percentiles, rates, token totals, and cost totals requested in `select`.
Set `stride` to return the statistics as a time series in `buckets`.

Use `trace_filter` with v2 syntax. For example, `status:error` matches traces whose root run has an error.

**Self-hosted LangSmith.** If your deployment uses the legacy query backend, use [legacy function-style filters](https://docs.langchain.com/langsmith/trace-query-syntax#filter-query-language) in the `filter` field. The equivalent filter is `eq(status, "error")`.

Self-hosted deployments require LangSmith `v0.17` or later.