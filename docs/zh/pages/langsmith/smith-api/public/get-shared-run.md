<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Get shared run | https://docs.langchain.com/langsmith/smith-api/public/get-shared-run -->

# 获取共享运行

/langsmith/langsmith-platform-openapi.json 获取 /api/v1/public/{share_token}/run
获得共享运行。

已弃用：使用带有 ID 的 POST /api/v2/public/{share_token}/runs/query，
选择中的START_TIME和IS_ROOT来查找根运行。对于其完整的输入
和输出，然后调用 GET /api/v2/public/{share_token}/run/{run_id}
start_time，以及选择中的输入和输出。