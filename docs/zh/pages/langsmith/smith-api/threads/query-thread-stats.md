<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Query thread stats | https://docs.langchain.com/langsmith/smith-api/threads/query-thread-stats -->

# 查询线程统计信息

/langsmith/langsmith-platform-openapi.json 发布 /api/v2/threads/stats
使用正文有效负载进行 GET — 未创建资源。返回跟踪项目中线程的聚合统计信息。
响应包括 `select` 中请求的线程计数、运行计数、延迟百分位数、速率、令牌总计和成本总计。
设置`stride`以将统计数据作为时间序列返回`buckets`。

自托管部署需要 LangSmith `v0.17` 或更高版本。