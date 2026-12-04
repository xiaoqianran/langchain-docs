<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Read a thread's share state | https://docs.langchain.com/langsmith/smith-api/threads/read-a-threads-share-state -->

# 读取线程的共享状态

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/threads/{thread_id}/share
返回线程的共享令牌。当以下情况时，令牌被省略
该线程不共享。门控运行：create-public-link 因此控件的
状态与控件的权限相匹配。