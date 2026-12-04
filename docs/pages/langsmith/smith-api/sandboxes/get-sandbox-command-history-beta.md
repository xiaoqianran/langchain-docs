<!-- langchain-docs: Get sandbox command history (Beta) | https://docs.langchain.com/langsmith/smith-api/sandboxes/get-sandbox-command-history-beta -->

# Get sandbox command history (Beta)

/langsmith/langsmith-platform-openapi.json get /api/v2/sandboxes/{sandbox_id}/commands/{command_id}
Beta: these log reads may change in incompatible ways before general availability. Return metadata for one retained Execute API command. History remains readable while the sandbox is stopped. Access requires the sandbox creator or sandboxes:exec. Capture and retention may be incomplete; UNKNOWN status has no known exit result.