<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Get sandbox network activity (Beta) | https://docs.langchain.com/langsmith/smith-api/sandboxes/get-sandbox-network-activity-beta -->

# 获取沙盒网络活动（测试版）

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/sandboxes/{sandbox_id}/network-logs/{activity_id}
Beta：在正式发布之前，这些日志读取可能会以不兼容的方式发生变化。返回一项网络活动的保留元数据。沙箱停止时可读。仅返回保留的流量元数据，而不返回请求或响应正文、标头、URL 路径或查询字符串。捕获可能不完整；空结果并不能证明没有发生流量。访问需要沙箱创建者或 sandboxes:exec。