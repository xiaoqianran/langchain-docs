<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create service account API key | https://docs.langchain.com/langsmith/smith-api/service-accounts/create-service-account-api-key -->

# 创建服务帐户 API 密钥

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/service-accounts/{service_account_id}/api-keys
将 API 密钥添加到服务帐户。

密钥充当帐户并具有访问权限。然后该帐户将保留
直到它被删除，即使在它的最后一个键被删除之后。需要
使用帐户的访问权限创建服务密钥的权限。