<!-- langchain-docs: Start a streamed sandbox command | https://docs.langchain.com/langsmith/smith-api/sandboxes/start-a-streamed-sandbox-command -->

# Start a streamed sandbox command

/langsmith/langsmith-platform-openapi.json post /api/v2/sandboxes/{sandbox_id}/execute/stream/start
Execute a command inside a sandbox and stream stdout/stderr as Server-Sent Events with base64 payloads. Requires a sandbox on the v2 runtime. Passing a command_id reuses a running command instead of starting a second one. The response ends with an ack_required event when the sandbox's output buffer needs an ack; continue from the reported offsets with the resume endpoint. Set stdin_open to keep stdin open after the stdin given here, and write more with the stream stdin endpoint. Set kill_on_disconnect to kill the command once no client has streamed it for 30 seconds, the time a client has to resume after an ack_required or a broken stream.