<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Update federation rule | https://docs.langchain.com/langsmith/smith-api/service-accounts/update-federation-rule -->

# 更新联邦规则

/langsmith/langsmith-platform-openapi.json 补丁 /api/v1/service-accounts/{service_account_id}/federation-rules/{rule_id}
重命名联合规则或将其打开或关闭。

重命名或关闭规则需要管理该规则的权限
帐户密钥；将其关闭会在大约 30 秒内停止其令牌。
打开它需要使用该帐户的密钥创建密钥的权限
访问，就像创建规则一样。