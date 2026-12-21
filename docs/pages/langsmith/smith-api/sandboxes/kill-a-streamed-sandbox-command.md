<!-- langchain-docs: Kill a streamed sandbox command | https://docs.langchain.com/langsmith/smith-api/sandboxes/kill-a-streamed-sandbox-command -->

# Kill a streamed sandbox command

/langsmith/langsmith-platform-openapi.json post /api/v2/sandboxes/{sandbox_id}/execute/stream/kill
Send SIGKILL to the process group of a command started by the stream start endpoint, and answer with its exit code once it has exited. A command that already exited answers with its exit code.