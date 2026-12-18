<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create federation rule | https://docs.langchain.com/langsmith/smith-api/service-accounts/create-federation-rule -->

# 创建联邦规则

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/service-accounts/{service_account_id}/federation-rules
让来自身份提供商的令牌通过此主题和声明起作用
作为服务帐户。

需要使用帐户的权限创建服务密钥
访问。该帐户将一直保留到被删除为止，即使在最后一次删除之后也是如此
钥匙被移除。一个服务帐户最多可以有 20 条规则。