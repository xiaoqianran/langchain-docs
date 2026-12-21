<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Kill a streamed sandbox command | https://docs.langchain.com/langsmith/smith-api/sandboxes/kill-a-streamed-sandbox-command -->

# 终止流式沙箱命令

/langsmith/langsmith-platform-openapi.json 发布 /api/v2/sandboxes/{sandbox_id}/execute/stream/kill
将 SIGKILL 发送到由流启动端点启动的命令的进程组，并在退出后用其退出代码进行应答。已退出的命令以其退出代码进行应答。