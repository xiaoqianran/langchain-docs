<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Replace a model price | https://docs.langchain.com/langsmith/smith-api/model-price-map/replace-a-model-price -->

# 替换模型价格

/langsmith/langsmith-platform-openapi.json 把 /api/v1/model-price-map/{id}
替换此工作区中自定义模型价格的每个字段。

请求正文是完整条目，而不是部分更新：省略
可选字段将重置为默认值。仅工作区自己的
条目可以更新； LangSmith 默认条目不能。成本已经
现有运行中记录的数据不会重新计算。

如果工作区没有该 ID 的条目，则返回 404，包括
LangSmith 默认条目。如果更改重复，则返回 409
另一个条目的匹配条件。

模型配置的价格保持其`model_config_id`，并更新它
需要权限才能编辑该配置。