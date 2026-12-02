<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Get file | https://docs.langchain.com/langsmith/smith-api/directories/get-file -->

# 获取文件

/langsmith/langsmith-platform-openapi.json 获取 /api/v1/platform/hub/repos/{owner}/{repo}/files/{commit}/{file_path}
返回代理或技能存储库的一个文件作为其字节、提交、标签或“最新”。链接目录中的文件在提交链接的版本中读取。文本以文本/纯文本形式返回；其他任何内容如应用程序/八位字节流。 ETag 是字节的 SHA-256。