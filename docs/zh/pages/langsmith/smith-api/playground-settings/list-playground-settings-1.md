<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List playground settings | https://docs.langchain.com/langsmith/smith-api/playground-settings/list-playground-settings-1 -->

# 列出游乐场设置

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/playground-settings
按升序创建顺序列出调用者可以使用的已保存模型配置（游乐场设置）：当前工作区及其组织的，或仅其中之一具有范围。对于 X-Tenant-Id 标头，这需要提示：在工作区中读取。如果没有，则仅允许范围=组织，并且需要组织：读取。 OAuth 客户端机密始终被屏蔽，并且对于没有管理模型配置权限的调用者，OAuth 标头值也会被屏蔽。简单配置作为 LangChain 构造函数返回。传递 next_cursor 作为光标以获取下一页，保持范围不变。每个页面都反映当前设置而不是快照。