<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Put file | https://docs.langchain.com/langsmith/smith-api/directories/put-file -->

# 放置文件

/langsmith/langsmith-platform-openapi.json 把 /api/v1/platform/hub/repos/{owner}/{repo}/files/{commit}/{file_path}
使用请求正文的字节创建或替换代理或技能存储库的一个文件，作为新提交。任何内容都按原样接受，无论是文本还是二进制，最大为 25 MiB。写入“最新”或更改所基于的提交，如果存储库已移过它，则会失败并返回 409。