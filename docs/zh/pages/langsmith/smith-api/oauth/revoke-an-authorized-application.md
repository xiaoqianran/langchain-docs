<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Revoke an authorized application | https://docs.langchain.com/langsmith/smith-api/oauth/revoke-an-authorized-application -->

# 撤销授权应用

/langsmith/langsmith-platform-openapi.json 删除 /api/v1/platform/oauth/authorized-apps/{clientID}
撤销经过身份验证的用户对应用程序的授权，并使该应用程序的用户活动令牌无效。如果应用程序尚未获得授权，则成功。