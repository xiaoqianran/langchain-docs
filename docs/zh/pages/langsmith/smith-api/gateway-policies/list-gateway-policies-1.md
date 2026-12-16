<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List gateway policies | https://docs.langchain.com/langsmith/smith-api/gateway-policies/list-gateway-policies-1 -->

# 列出网关策略

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/platform/gateway-policies
列出当前组织中的网关策略，按优先级排序，然后是最新的。
该列表包括 default_spend_cap 和 default_rate_limit 的运行时具体化子项
策略，带有parent_policy_id。每个支出上限政策均包含 current_spend_usd，
在其活动窗口中花费。
带有 page_size 和光标的页面：将上一个响应中的 next_cursor 作为光标传递，直到
next_cursor 为空。在请求之间创建或删除的策略可能会改变后面页面所保存的内容。