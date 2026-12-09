<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create a model price | https://docs.langchain.com/langsmith/smith-api/model-price-map/create-a-model-price -->

# 创建价格模型

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/model-price-map
为此工作区创建自定义模型价格。

模型名称与 `match_pattern` 匹配的 LLM 入门价格。它
适用于生效后摄取的运行，这可能需要一些时间
分钟；现有运行中已记录的成本不会重新计算。
成本以每个代币美元为单位。

如果工作区已有同名条目，则返回 409，
匹配模式、匹配路径、提供者、开始时间和提示令牌
阈值。

要对一个保存的模型配置而不是模型名称进行定价，请设置
`model_config_id` 并省略 `match_pattern`。配置必须
属于该工作空间，调用者也需要有编辑权限
它：`prompts:update`，加上`workspaces:manage-model-configs`，就可以了
配置。