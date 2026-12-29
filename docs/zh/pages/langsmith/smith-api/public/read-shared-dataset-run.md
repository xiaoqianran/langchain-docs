<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Read shared dataset run | https://docs.langchain.com/langsmith/smith-api/public/read-shared-dataset-run -->

# 读取共享数据集运行

/langsmith/langsmith-platform-openapi.json 获取 /api/v1/public/{share_token}/datasets/runs/{run_id}
在已共享的数据集上运行的项目中获取运行。

已弃用：使用
POST /api/v1/platform/public/{share_token}/datasets/runs/v2/query 与
ids 中的运行 ID。