<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Revoke an OAuth2 token | https://docs.langchain.com/langsmith/smith-api/oauth/revoke-an-oauth2-token -->

# 撤销 OAuth2 令牌

/langsmith/langsmith-platform-openapi.json 发布 /oauth/revoke
根据 RFC 7009 撤销访问令牌或刷新令牌。未知或已撤销的令牌返回 200。如果撤销服务不可用，请重试。