<!-- langchain-docs: Start a detached sandbox command | https://docs.langchain.com/langsmith/smith-api/sandboxes/start-a-detached-sandbox-command -->

# Start a detached sandbox command

/langsmith/langsmith-platform-openapi.json post /api/v2/sandboxes/{sandbox_id}/commands
Start a non-blocking detached command inside a sandbox and return immediately with its command ID and PID. Output is captured to command history without pausing when no stream client is attached. Set keep_alive=true (with timeout_seconds between 1 and 86400) to hold the sandbox's idle timeout while the command runs; keep_alive defaults to false. When on_exit is provided, LangSmith POSTs a signed command.exited webhook (with X-LangSmith-Signature-JWT, verifiable via SandboxTokenVerifier) when the command finishes or if the sandbox stops before completion. Inspect status and output with GET /commands/{command_id} and GET /commands/{command_id}/output, or terminate with POST /execute/stream/kill.