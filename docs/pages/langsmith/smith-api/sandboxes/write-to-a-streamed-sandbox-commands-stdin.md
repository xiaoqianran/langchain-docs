<!-- langchain-docs: Write to a streamed sandbox command's stdin | https://docs.langchain.com/langsmith/smith-api/sandboxes/write-to-a-streamed-sandbox-commands-stdin -->

# Write to a streamed sandbox command's stdin

/langsmith/langsmith-platform-openapi.json post /api/v2/sandboxes/{sandbox_id}/execute/stream/stdin
Write data to the stdin of a command started by the stream start endpoint with stdin_open, and optionally close stdin after it. Send either a JSON body with base64 data, or an application/octet-stream body of the raw data (at most 6 MiB) with command_id and close as query parameters. Writes are applied in the order they arrive and are not deduplicated: retrying a failed write may write its data twice, and a write that failed may have written part of its data. A process that does not read the data within 30 seconds fails the write with 503.