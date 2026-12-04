<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Query sandbox command history (Beta) | https://docs.langchain.com/langsmith/smith-api/sandboxes/query-sandbox-command-history-beta -->

# 查询沙箱命令历史记录（Beta）

/langsmith/langsmith-platform-openapi.json 发布 /api/v2/sandboxes/{sandbox_id}/commands/query
使用正文有效负载进行 GET — 未创建资源。返回与作为请求负载传递的查询匹配的命令：保留执行 API 命令，最新的在前。 Beta：在正式发布之前，这些日志读取可能会以不兼容的方式发生变化。光标会继续第一页的列表；即使是短页或空页也可能返回 next_cursor。继续直到 next_cursor 为空。 cursor 和since 是互斥的。每个响应都带有一个tail_cursor；设置了since的请求会返回自此开始或更改的命令，当更改超过page_size时，会出现tail_overflow；当 tail_overflow 为 true 时重新加载第一页。当沙箱停止时，历史记录仍然可读。访问需要沙箱创建者或 sandboxes:exec。捕获和保留可能不完整； UNKNOWN 状态没有已知的退出结果。