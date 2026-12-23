<!-- langchain-docs: Revoke an authorized application | https://docs.langchain.com/langsmith/smith-api/oauth/revoke-an-authorized-application -->

# Revoke an authorized application

/langsmith/langsmith-platform-openapi.json delete /api/v1/platform/oauth/authorized-apps/{clientID}
Revokes the authenticated user's authorization for an application and invalidates that application's active tokens for the user. Succeeds if the application is already not authorized.