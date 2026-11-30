<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Get a user | https://docs.langchain.com/langsmith/smith-api/users/get-a-user -->

# 获取一个用户

/langsmith/langsmith-platform-openapi.json 获取 /api/v1/platform/sessions/{session_id}/users/{user_id}
返回应用程序的一名用户及其在跟踪项目中的特征。对路径中的 `user_id` 进行 URL 编码，但按原样在其中发送 `/`，而不是 `%2F`。带有 `.` 或 `..` 部分、`//` 或前导 `/` 的用户 ID 不能在路径中使用：代理将其重写到不同的路径。