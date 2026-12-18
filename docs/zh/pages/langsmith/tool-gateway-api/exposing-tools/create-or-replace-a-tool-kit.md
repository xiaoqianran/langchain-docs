<!-- langchain-docs: translation failed; English fallback -->

<!-- langchain-docs: Create or replace a tool kit | https://docs.langchain.com/langsmith/tool-gateway-api/exposing-tools/create-or-replace-a-tool-kit -->

# Create or replace a tool kit

/langsmith/tool-gateway-openapi.json put /v1/managed-tools/kits/{kit_id}
Creates a tool kit under the kit_id you choose, or replaces the one you already have under it, so repeating the same request gives the same tool kit. The body is the whole tool kit, as for create; omitted fields take their defaults. Requires mcp-servers:invoke, plus mcp-servers:create to create a workspace kit and mcp-servers:update to replace one, or mcp-servers:create-personal or mcp-servers:create for a personal kit (scope personal). Call as yourself. A tool kit keeps its scope. Tool kit IDs are unique across all workspaces, so choose a kit_id for each workspace, not one ID for all. Returns 409 if the kit_id is in use by a tool kit you can't see.