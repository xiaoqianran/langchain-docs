<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create an organization model price | https://docs.langchain.com/langsmith/smith-api/model-price-map/create-an-organization-model-price -->

# 创建组织模型价格

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/orgs/current/model-price-map
为组织中的每个工作空间定价一个模型。

要为组织保存的模型配置之一定价，
设置`model_config_id`并省略`match_pattern`。调用者还需要
`organization:manage-model-configs`。