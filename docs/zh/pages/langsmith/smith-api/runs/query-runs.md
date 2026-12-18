<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Query runs | https://docs.langchain.com/langsmith/smith-api/runs/query-runs -->

# 查询运行

/langsmith/langsmith-platform-openapi.json 发布 /api/v2/runs/query
使用正文有效负载进行 GET — 未创建资源。返回与作为请求负载传递的查询匹配的运行。

返回给定项目在最小/最大开始时间内运行的分页列表。支持过滤器、光标分页和`selects`选择要返回的字段。

使用 `filter` 匹配每个返回的运行，使用 `trace_filter` 匹配其跟踪根，使用 `tree_filter` 要求在其跟踪中的任何位置进行匹配运行。提供的过滤器通过 AND 进行组合。

使用 v2 过滤器语法，例如 `run_type:llm AND latency:>5`。
对于支持字面相等的字段，`field:value` 完全匹配（例如，`name:agent`）。输入和输出值使用标记匹配：`input.text:hello`可以匹配`hello world`。在冒号后使用 `>`、`>=`、`<` 或 `<=` 进行比较，并使用 `AND`、`OR`、`NOT` 和括号来组合条件。引用包含空格或冒号的值，如 `name:"My agent"` 中。对元数据使用点线路径，如 `metadata.env:prod` 中。

**自托管 LangSmith。** 如果您的部署使用旧版查询后端，请使用 [legacy function-style filters](https://docs.langchain.com/langsmith/trace-query-syntax#filter-query-language)，例如 `eq(run_type, "llm")`。 V2 过滤器在这些部署上返回 HTTP 501。`ai_search` 不能与`sem_filter` 组合使用。启用完整的人工智能搜索后，`ai_search`将自然语言转换为查询过滤器和时间范围，并且不能与显式过滤器表达式组合。否则，`ai_search` 保留遗留的纯语义行为。使用 `sem_filter` 与结构化过滤器相结合进行纯语义匹配。人工智能搜索需要组织同意。
当需要语义匹配时，需要`Accept: text/event-stream`；没有它的请求将返回 406。AI 搜索在将查询路由到 v1 后端并在那里返回 501 的部署中不可用。

自托管部署需要 LangSmith `v0.16` 或更高版本。