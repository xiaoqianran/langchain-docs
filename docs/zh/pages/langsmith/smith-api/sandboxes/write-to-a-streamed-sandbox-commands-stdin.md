<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Write to a streamed sandbox command's stdin | https://docs.langchain.com/langsmith/smith-api/sandboxes/write-to-a-streamed-sandbox-commands-stdin -->

# 写入流式沙箱命令的标准输入

/langsmith/langsmith-platform-openapi.json 发布 /api/v2/sandboxes/{sandbox_id}/execute/stream/stdin
使用 stdin_open 将数据写入由流启动端点启动的命令的 stdin，并可选择在其后关闭 stdin。发送包含 base64 数据的 JSON 主体，或使用 command_id 和 close 作为查询参数的原始数据的应用程序/八位字节流主体（最多 6 MiB）。写入按照到达的顺序进行应用，并且不会进行重复数据删除：重试失败的写入可能会将其数据写入两次，而失败的写入可能会写入其部分数据。 30 秒内未读取数据的进程写入失败，返回 503。