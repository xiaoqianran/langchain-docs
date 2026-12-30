<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Start a detached sandbox command | https://docs.langchain.com/langsmith/smith-api/sandboxes/start-a-detached-sandbox-command -->

# 启动一个分离的沙箱命令

/langsmith/langsmith-platform-openapi.json 发布 /api/v2/sandboxes/{sandbox_id}/commands
在沙箱内启动非阻塞分离命令并立即返回其命令 ID 和 PID。当没有连接流客户端时，输出将被捕获到命令历史记录中，而不会暂停。设置 keep_alive=true （timeout_seconds 介于 1 到 86400 之间）以在命令运行时保持沙箱的空闲超时； keep_alive 默认为 false。当提供 on_exit 时，当命令完成或沙箱在完成之前停止时，LangSmith 会发布签名的 command.exited webhook（使用 X-LangSmith-Signature-JWT，可通过 SandboxTokenVerifier 进行验证）。使用 GET /commands/{command_id} 和 GET /commands/{command_id}/output 检查状态和输出，或使用 POST /execute/stream/kill 终止。