<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Get sandbox command history (Beta) | https://docs.langchain.com/langsmith/smith-api/sandboxes/get-sandbox-command-history-beta -->

# 获取沙箱命令历史记录（测试版）

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/sandboxes/{sandbox_id}/commands/{command_id}
Beta：在正式发布之前，这些日志读取可能会以不兼容的方式发生变化。返回一个保留的执行 API 命令的元数据。当沙箱停止时，历史记录仍然可读。访问需要沙箱创建者或 sandboxes:exec。捕获和保留可能不完整； UNKNOWN 状态没有已知的退出结果。