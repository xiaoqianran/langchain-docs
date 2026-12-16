<!-- langchain-docs: Revoke an OAuth2 token | https://docs.langchain.com/langsmith/smith-api/oauth/revoke-an-oauth2-token -->

# Revoke an OAuth2 token

/langsmith/langsmith-platform-openapi.json post /oauth/revoke
Revokes an access token or refresh token per RFC 7009. Unknown or already revoked tokens return 200. Retry if the revocation service is unavailable.