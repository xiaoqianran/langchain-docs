<!-- langchain-docs: Put file | https://docs.langchain.com/langsmith/smith-api/directories/put-file -->

# Put file

/langsmith/langsmith-platform-openapi.json put /api/v1/platform/hub/repos/{owner}/{repo}/files/{commit}/{file_path}
Creates or replaces one file of an agent or skill repository with the request body's bytes, as a new commit. Any content is accepted as is, text or binary, up to 25 MiB. Write to "latest", or to the commit the change is based on, which fails with 409 if the repository has moved past it.