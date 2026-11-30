<!-- langchain-docs: translation failed; English fallback -->

<!-- langchain-docs: Upload a logo for an MCP server | https://docs.langchain.com/langsmith/tool-gateway-api/adding-tools/upload-a-logo-for-an-mcp-server -->

# Upload a logo for an MCP server

/langsmith/tool-gateway-openapi.json put /v1/managed-tools/servers/{id}/icon
Sets the logo shown for a registered server in place of the icon the server advertises. Upload a PNG or JPEG of at most 1 MiB and 2048 by 2048 pixels as the multipart field file; it is stored as a PNG of at most 128 by 128 pixels. Requires the same access as deleting the server: mcp-servers:delete for a workspace server, or owning a personal server.