<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create trajectory model rule | https://docs.langchain.com/langsmith/smith-api/run/create-trajectory-model-rule -->

# 创建轨迹模型规则

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/runs/rules/trajectory-models
根据问题创建 raven-1 轨迹模型评估器，并附加
它到一个项目，以在线程运行后评估每个线程的轨迹
闲置。每个问题的关键都成为反馈关键。需要一个组织
管理员打开 raven-1。