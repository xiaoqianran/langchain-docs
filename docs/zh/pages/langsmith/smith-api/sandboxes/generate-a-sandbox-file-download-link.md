<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Generate a sandbox file download link | https://docs.langchain.com/langsmith/smith-api/sandboxes/generate-a-sandbox-file-download-link -->

# 生成沙盒文件下载链接

/langsmith/langsmith-platform-openapi.json 发布 /api/v2/sandboxes/boxes/{name}/download-url
从沙箱中复制文件并生成令牌化链接，该链接无需进一步身份验证即可下载该副本。生成链接时，文件会被复制到 LangSmith 的 blob 存储中，因此链接始终按当时的样子提供文件，在沙箱停止时继续工作，并且从不启动沙箱；之后更改或删除沙箱中的文件不会更改链接。最大可复制 512 MiB 的文件；不存在的路径或命名目录的答案为 400。默认情况下，链接永远不会过期：它及​​其副本的有效期与沙箱一样长，并会随沙箱一起删除。 expires_in_seconds 使链接更快停止工作。这会创建一个令牌而不是创建一个可寻址资源，因此它返回 200 且没有 Location 标头。该副本保留响应内容类型和配置以及沙箱标志，因此链接无法重新指向另一个文件或在较弱的策略下提供服务。该文件始终提供 Content-Security-Policy：一个沙箱指令，加上一个 default-src，用于保存对文件自己的下载的每次提取 host 和一组预先批准的第三方来源。 csp_sandbox_flags 可能会通过允许下载、允许表单、允许模态、允许方向锁定、允许指针锁定、允许弹出窗口、允许演示、允许同源、允许脚本或允许用户激活来放松沙箱。沙箱文件的每个链接均由该沙箱自己的主机提供，因此页面可以通过链接路径 (/<token>) 加载沙箱的其他链接文件（样式表、脚本、图像），并且allow-same-origin 为沙箱页面提供其他沙箱文件无法读取的 localStorage 和 IndexedDB。 csp_sandbox 设置为 false 会完全删除沙箱指令，并且必须省略 csp_sandbox_flags。 csp_source_bundles 选择第三方来源：当省略该字段时，cdnjs、google-fonts、jsdelivr 和 unpkg 都允许，“none”将文件保存到其自己的主机，“any”根本不发送默认 src。该链接由沙箱服务域提供，而不是 API 主机。