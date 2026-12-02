<!-- langchain-docs: Get file | https://docs.langchain.com/langsmith/smith-api/directories/get-file -->

# Get file

/langsmith/langsmith-platform-openapi.json get /api/v1/platform/hub/repos/{owner}/{repo}/files/{commit}/{file_path}
Returns one file of an agent or skill repository as its bytes, at a commit, a tag, or "latest". Files in linked directories are read at the version that commit links to. Text is returned as text/plain; anything else as application/octet-stream. The ETag is the SHA-256 of the bytes.