<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create service account | https://docs.langchain.com/langsmith/smith-api/service-accounts/create-service-account -->

# 创建服务帐户

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/service-accounts
创建一个服务帐户。

该帐户获得具有相同字段的服务密钥的访问权限，
并需要相同的权限。添加密钥到它
POST /service-accounts/{service_account_id}/api-keys。