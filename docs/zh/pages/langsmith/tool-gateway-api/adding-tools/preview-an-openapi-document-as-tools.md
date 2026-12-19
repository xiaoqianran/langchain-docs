<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Preview an OpenAPI document as tools | https://docs.langchain.com/langsmith/tool-gateway-api/adding-tools/preview-an-openapi-document-as-tools -->

# 将 OpenAPI 文档预览为工具

/langsmith/tool-gateway-openapi.json 发布 /v1/managed-tools/openapi-previews
读取粘贴或来自 HTTPS URL 的 OpenAPI 3.0 或 3.1 文档或 Google API Discovery 文档，并列出其操作、服务器和身份验证选项，以便您可以选择操作。什么都没有保存；使用 POST /v1/managed-tools/servers 注册服务器。需要 mcp-servers:create 或 mcp-servers:create-personal，并且为组织启用 OpenAPI 服务器。