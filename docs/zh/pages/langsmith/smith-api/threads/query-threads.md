<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Query threads | https://docs.langchain.com/langsmith/smith-api/threads/query-threads -->

# 查询线程

/langsmith/langsmith-platform-openapi.json 发布 /api/v2/threads/query
使用正文有效负载进行 GET — 未创建资源。返回跟踪项目中与作为请求负载传递的查询匹配的线程。
结果按给定时间范围和可选过滤器进行过滤，并使用基于光标的分页。

使用 `trace_filter` 要求线程中匹配的跟踪。它评估根运行字段（例如，`status:error`）和支持的跟踪范围聚合。例如，`total_tokens:>100` 使用该跟踪的令牌总数，而不仅仅是其根运行。使用 `tree_filter`（例如，`run_type:tool`）要求在线程中的任何位置进行匹配运行。这些过滤器可以在同一线程内的不同跟踪中进行匹配。使用 `thread_filter` 作为完整线程摘要的条件，例如 `turn_count:>2`。所有提供的过滤器必须匹配。

**自托管 LangSmith。** 如果您的部署使用旧版查询后端，请在 `filter` 中使用 [legacy function-style filters](https://docs.langchain.com/langsmith/trace-query-syntax#filter-query-language) 并省略 `trace_filter`、`tree_filter` 和 `thread_filter`。 V2 过滤器在这些部署上返回 HTTP 501。`ai_search` 不能与`sem_filter` 组合使用。启用完整的人工智能搜索后，`ai_search`将自然语言转换为查询过滤器和时间界限，并且不能与显式过滤器表达式组合。否则，`ai_search` 保留遗留的纯语义行为。使用 `sem_filter` 与结构化过滤器相结合进行纯语义匹配。人工智能搜索需要组织同意。
当需要语义匹配时，需要`Accept: text/event-stream`；没有它的请求将返回 406。AI 搜索在将查询路由到 v1 后端并在那里返回 501 的部署中不可用。

自托管部署需要 LangSmith `v0.16` 或更高版本。