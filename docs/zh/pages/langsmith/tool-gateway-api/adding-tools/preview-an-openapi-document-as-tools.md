<!-- langchain-docs: translation failed; English fallback -->

<!-- langchain-docs: Preview an OpenAPI document as tools | https://docs.langchain.com/langsmith/tool-gateway-api/adding-tools/preview-an-openapi-document-as-tools -->

# Preview an OpenAPI document as tools

/langsmith/tool-gateway-openapi.json post /v1/managed-tools/openapi-previews
Reads an OpenAPI 3.0 or 3.1 document, pasted or from an HTTPS URL, and lists its operations, servers, and auth options so you can pick operations. Nothing is saved; register the server with POST /v1/managed-tools/servers. Requires mcp-servers:create or mcp-servers:create-personal, and OpenAPI servers enabled for the organization.