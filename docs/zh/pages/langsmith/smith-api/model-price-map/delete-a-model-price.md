<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Delete a model price | https://docs.langchain.com/langsmith/smith-api/model-price-map/delete-a-model-price -->

# 删除型号价格

/langsmith/langsmith-platform-openapi.json 删除 /api/v1/model-price-map/{id}
从此工作区删除自定义模型价格。

只能删除工作区自己的条目； LangSmith 默认条目
不能。删除不属于工作空间的ID成功
不改变任何东西。不会重新计算现有运行成本。
删除模型配置的价格也需要编辑权限
配置。