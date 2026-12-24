<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create or replace a tool kit | https://docs.langchain.com/langsmith/tool-gateway-api/exposing-tools/create-or-replace-a-tool-kit -->

# 创建或替换工具包

/langsmith/tool-gateway-openapi.json 把 /v1/managed-tools/kits/{kit_id}
在您选择的 kit_id 下创建一个工具包，或者替换您已经拥有的工具包，因此重复相同的请求会得到相同的工具包。主体是整个工具包，对于创建来说；省略的字段采用默认值。需要 tool-kits:create 或 mcp-servers:create 来创建工作区工具包，需要 tool-kits:update 或 mcp-servers:update 来替换工作区工具包，或者需要 mcp-servers:create-personal 或 mcp-servers:create 来创建个人工具包（范围为个人）。以您自己的身份打电话。工具包保持其范围。工具包 ID 在所有工作区中都是唯一的，因此请为每个工作区选择一个 kit_id，而不是为所有工作区选择一个 ID。如果 kit_id 正在被您看不到的工具包使用，则返回 409。