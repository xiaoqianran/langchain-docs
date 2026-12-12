<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List runs in a trace | https://docs.langchain.com/langsmith/smith-api/runs/list-runs-in-a-trace -->

# 列出跟踪中的运行

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/traces/{trace_id}/runs
返回最小/最大开始时间内跟踪 ID 的运行。可选`filter`；可重复的`selects`来选择要返回的字段。

如果没有 `page_size` 或 `cursor`，跟踪中的每次运行都会在一个响应中返回。设置 `page_size` 来获取运行页面，然后将每个响应的 `next_cursor` 作为 `cursor` 传递，直到它为空。

自托管部署需要 LangSmith `v0.16` 或更高版本。