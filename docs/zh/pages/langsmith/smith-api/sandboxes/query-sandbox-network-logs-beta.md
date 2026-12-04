<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Query sandbox network logs (Beta) | https://docs.langchain.com/langsmith/smith-api/sandboxes/query-sandbox-network-logs-beta -->

# 查询沙盒网络日志（Beta）

/langsmith/langsmith-platform-openapi.json 发布 /api/v2/sandboxes/{sandbox_id}/network-logs/query
使用正文有效负载进行 GET — 未创建资源。返回与作为请求负载传递的查询匹配的网络活动。 Beta：在正式发布之前，这些日志读取可能会以不兼容的方式发生变化。使用有界结构化过滤器和快照游标搜索保留的网络元数据，最新的首先按开始。即使是短页或空页也可能返回 next_cursor；继续直到 next_cursor 为空。每个响应都带有一个tail_cursor；设置了since的请求会返回自此开始或更改的活动，当更改超过page_size时，会出现tail_overflow；当 tail_overflow 为 true 时重新加载第一页。沙箱停止时可读。仅返回保留的流量元数据，而不返回请求或响应正文、标头、URL 路径或查询字符串。捕获可能不完整；空结果并不能证明没有发生流量。访问需要沙箱创建者或 sandboxes:exec。