<!-- langchain-docs: Get sandbox network activity (Beta) | https://docs.langchain.com/langsmith/smith-api/sandboxes/get-sandbox-network-activity-beta -->

# Get sandbox network activity (Beta)

/langsmith/langsmith-platform-openapi.json get /api/v2/sandboxes/{sandbox_id}/network-logs/{activity_id}
Beta: these log reads may change in incompatible ways before general availability. Return retained metadata for one network activity. Readable while the sandbox is stopped. Only retained traffic metadata is returned, not request or response bodies, headers, URL paths, or query strings. Capture may be incomplete; an empty result does not prove that no traffic occurred. Access requires the sandbox creator or sandboxes:exec.