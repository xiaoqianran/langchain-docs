<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Add an MCP server | https://docs.langchain.com/langsmith/tool-gateway-api/adding-tools/add-an-mcp-server -->

# 添加MCP服务器

/langsmith/tool-gateway-openapi.json 发布 /v1/managed-tools/servers
注册公共或使用 OAuth 或每用户标头凭据的 HTTPS MCP 服务器。需要 mcp-servers:create 用于工作区服务器（默认设置，对工作区可见），或 mcp-servers:create-personal 或 mcp-servers:create 用于个人服务器（仅对您可见）。以您自己的身份调用，或使用未命名用户的工作区 API 密钥进行调用；只有用户才能注册个人服务器。选择共享 OAuth 连接还需要工作空间：集成：管理，客户端凭据连接也需要工作空间：凭据：管理。共享 OAuth 连接上的服务器可以从其提供者的 allowed_scopes 中声明 connection.scopes。工作区秘密服务器可以包含工作区凭证，每个调用者都可以使用该凭证并阻止其他凭证；这需要工作空间：凭据：管理。 OAuth MCP 服务器可以声明 connection.headers，在每次调用时与 OAuth 令牌一起发送；它们的值永远不会被返回。凭证值永远不会返回。使用 openapi 或 openapi_url 而不是 MCP URL，注册其工具调用 OpenAPI 操作的服务器3.0 或 3.1 文档或 Google API Discovery 文档；然后，连接秘密字段可以使用注入类型查询。需要为组织启用 OpenAPI 服务器。