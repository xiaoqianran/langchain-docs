<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create rule | https://docs.langchain.com/langsmith/smith-api/run/create-rule -->

# 创建规则

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/runs/rules
在跟踪项目或数据集上创建运行规则（自动化）。

该规则按过滤器和采样率选择运行，然后评估它们，将它们相加
到注释队列或数据集，或将它们发送到 webhooks。准确设置其中之一
session_id 和 dataset_id。需要规则：创建权限。