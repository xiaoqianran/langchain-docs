<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Get sandbox command output (Beta) | https://docs.langchain.com/langsmith/smith-api/sandboxes/get-sandbox-command-output-beta -->

# 获取沙箱命令输出（测试版）

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/sandboxes/{sandbox_id}/commands/{command_id}/output
Beta：在正式发布之前，这些日志读取可能会以不兼容的方式发生变化。返回保留的 stdout 和 stderr 以及时间跨度，从不透明字节位置游标继续。每个流的数据都是base64编码的任意字节；偏移量和大小是指解码后的字节。事件描述这些字节内的跨度，并具有以 Unix 微秒为单位的可选观察时间戳。截断的流可能会跳过字节。 is_eof描述当前捕获的输出，而不是命令完成；更多输出可能会稍后到达。当沙箱停止时，输出仍然可读。访问需要沙箱创建者或 sandboxes:exec。