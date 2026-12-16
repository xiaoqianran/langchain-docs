<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Update service account | https://docs.langchain.com/langsmith/smith-api/service-accounts/update-service-account -->

# 更新服务帐户

/langsmith/langsmith-platform-openapi.json 补丁 /api/v1/service-accounts/{service_account_id}
重命名服务帐户或更改其角色和工作区。

更改适用于帐户的每个凭证。需要许可
管理帐户的密钥，并且对于访问更改，创建创建帐户的权限
服务密钥以及由此产生的访问权限。凭证不能更改其自身的凭证
帐户。