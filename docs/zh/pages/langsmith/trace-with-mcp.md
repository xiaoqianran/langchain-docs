<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Trace your MCP server | https://docs.langchain.com/langsmith/trace-with-mcp -->

# 跟踪你的 MCP 服务器

使用 Python 和 JavaScript SDK 跟踪 LangSmith 中的模型上下文协议服务器上的每个工具调用，而无需更改调用它的代理。

[Model Context Protocol (MCP)](https://modelcontextprotocol.io) 是一种开放协议，允许代理调用服务器公开的工具。当您构建 MCP 服务器时，LangSmith 可以帮助您了解代理如何在生产中使用您的工具：跟踪每个工具调用、监控使用情况和可靠性、查找故障以及评估工具质量。

本指南介绍如何使用 LangSmith Python 或 JavaScript SDK 跟踪 MCP 服务器，而无需更改调用它的代理。要跟踪不属于您的服务器，请参阅 [Trace servers you do not own](#trace-servers-you-do-not-own)。

## 为什么要跟踪您的 MCP 服务器

您的MCP服务器是一个产品，代理是它的用户。追踪它可以显示代理实际如何使用它：* **查看每个工具调用**：代理发送的参数和服务器返回的结果。
* **跟踪使用情况和可靠性**：预构建的 [dashboard](/langsmith/dashboards) 图表可显示您最常调用的工具的运行计数、错误率和延迟。
* **尽早捕获失败**：返回 MCP 错误结果的调用被标记为错误。设置 [alerts](/langsmith/alerts) 错误率或延迟。
* **改进您的工具**：当您更改工具描述、模式或响应时，使用 [online evaluators](/langsmith/evaluation-concepts#online-evaluations) 对工具结果进行评分。

## 它是如何工作的

您可以使用 LangSmith SDK 将跟踪添加到您的服务器。服务器运行的每个工具调用都会成为在 LangSmith 中运行的 `tool`，无论哪个代理或客户端进行了调用。调用您的服务器的代理无需更改。

```mermaid actions={false} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Inter, system-ui, sans-serif","lineColor":"#40668D","primaryColor":"#E5F4FF","primaryTextColor":"#030710","primaryBorderColor":"#006DDD","clusterBkg":"transparent"}}}%%
flowchart LR
    AG("<div style='padding:2px 6px'><b>Any agent or MCP client</b><br/>No changes needed</div>")
    SV("<div style='padding:2px 6px'><b>Your MCP server</b><br/>Traced with the LangSmith SDK</div>")
    LS("<div style='padding:2px 6px'><b>LangSmith</b><br/>Traces, dashboards, and alerts</div>")

    AG -->|"tools/call"| SV
    SV -->|"One tool run per call"| LS

    classDef neutral fill:#F2FAFF,stroke:#40668D,stroke-width:2px,color:#2F4B68,rx:10,ry:10
    classDef process fill:#E5F4FF,stroke:#006DDD,stroke-width:2px,color:#030710,rx:10,ry:10
    classDef output fill:#EBD0F0,stroke:#885270,stroke-width:2px,color:#441E33,rx:10,ry:10

    class AG neutral
    class SV process
    class LS output
```

> [!注意]
>
> [Create an agent](/langsmith/create-an-agent) 在发送跟踪之前一次。使用[agent addressing](/langsmith/log-traces-to-agent)选择其标识符和环境。如果集成需要 `project_name`，请使用所选环境的 [⟦T26⟧](/langsmith/create-an-agent#use-an-environment-project)。

## 设置跟踪

SDK 集成支持使用 [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) 和 [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) 构建的服务器。对于其他 MCP 库，请参阅[Instrument tool calls manually](#instrument-tool-calls-manually)。> [选项卡] Python
>
> ### 安装软件包
>
>> [!注意]
>>
>> 需要 `langsmith>=0.16.3` 和 `mcp>=2`。 `configure_mcp` 需要 `langsmith>=0.16.4`。对于`mcp` 1.x 上的服务器，升级到`mcp>=2` 或[instrument tool calls manually](#instrument-tool-calls-manually)。
>
> ```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pip install "langsmith>=0.16.4" "mcp>=2"
> ```
>
> ```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> uv add "langsmith>=0.16.4" "mcp>=2"
> ```
>
> ### 配置您的环境
>
> 在服务器进程中设置这些变量：
>
> ```bash Shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> export LANGSMITH_TRACING=true
> export LANGSMITH_API_KEY=<your-api-key>
>
> # Select the registered agent and environment
> export LANGSMITH_AGENT_ID="<your-agent-id>"
> export LANGSMITH_AGENT_ENVIRONMENT="local"
>
> # For LangSmith API keys linked to multiple workspaces, set the LANGSMITH_WORKSPACE_ID environment variable to specify which workspace to use.
> export LANGSMITH_WORKSPACE_ID=<your-workspace-id>
> ```
>
> ### 跟踪你的服务器
>
> 将 `MCPServer` 或低级 `mcp.server.lowlevel.Server` 传递给 `wrap_mcp_server`。服务器运行的每个工具调用都会成为一次 `tool` 运行：
>
> ```python server.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from mcp.server.mcpserver import MCPServer
>
> from langsmith.integrations.mcp import wrap_mcp_server
>
> mcp = wrap_mcp_server(MCPServer("weather"))
>
>
> @mcp.tool()
> def get_weather(city: str) -> str:
>     """Get the weather for a city."""
>     return f"It is sunny in {city}."
>
>
> if __name__ == "__main__":
>     mcp.run(transport="streamable-http")
> ```
>
> 要跟踪进程中的每个服务器而不包装每个服务器，请在创建服务器之前在启动时调用 `configure_mcp` 一次：
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langsmith.integrations.mcp import configure_mcp
>
> configure_mcp()
> ```
>
> `configure_mcp` 修补`mcp` 包，因此调用后创建的每个 `MCPServer` 或低级 `Server` 都会被跟踪。它还在同一进程中跟踪 `mcp.Client` 或 `mcp.ClientSession` 上的每个 `call_tool`。当`mcp>=2`未安装时，它返回`False`。
>
> ### 运行您的服务器并调用工具
>
> 启动服务器。它在 `http://localhost:8000/mcp` 监听：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> python server.py
> ```
>
> 从任何 MCP 客户端（例如您的代理）调用工具。该客户端没有跟踪代码：
>
> ```python call_tool.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import asyncio
>
> from mcp import Client
>
>
> async def main():
>     async with Client("http://localhost:8000/mcp") as client:
>         result = await client.call_tool("get_weather", {"city": "Paris"})
>         print(result.content[0].text)
>
>
> asyncio.run(main())
> ```> [选项卡] JavaScript
>
> ### 安装软件包
>
>> [!注意]
>>
>> 需要 `langsmith>=0.14.2` 和 `@modelcontextprotocol/sdk`。
>
> ```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install langsmith @modelcontextprotocol/sdk zod
> ```
>
> ```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> yarn add langsmith @modelcontextprotocol/sdk zod
> ```
>
> ```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pnpm add langsmith @modelcontextprotocol/sdk zod
> ```
>
> ### 配置您的环境
>
> 在服务器进程中设置这些变量：
>
> ```bash Shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> export LANGSMITH_TRACING=true
> export LANGSMITH_API_KEY=<your-api-key>
>
> # Select the registered agent and environment
> export LANGSMITH_AGENT_ID="<your-agent-id>"
> export LANGSMITH_AGENT_ENVIRONMENT="local"
>
> # For LangSmith API keys linked to multiple workspaces, set the LANGSMITH_WORKSPACE_ID environment variable to specify which workspace to use.
> export LANGSMITH_WORKSPACE_ID=<your-workspace-id>
> ```
>
> ### 跟踪你的服务器
>
> 将 `McpServer` 或低级 `Server` 传递给 `wrapMcpServer`。服务器运行的每个工具调用都会成为`tool`运行，包括包装后注册的工具：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
> import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
> import { wrapMcpServer } from "langsmith/wrappers/mcp";
> import { z } from "zod";
>
> const server = wrapMcpServer(
>   new McpServer({ name: "weather", version: "1.0.0" })
> );
>
> server.registerTool(
>   "get_weather",
>   { inputSchema: { city: z.string() } },
>   async ({ city }) => ({
>     content: [{ type: "text", text: `It is sunny in ${city}.` }],
>   })
> );
>
> await server.connect(new StdioServerTransport());
> ```
>
> 要跟踪进程中的每个服务器而不包装每个服务器，请在启动时调用 `configureMcp` 一次，然后再注册工具：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { configureMcp } from "langsmith/wrappers/mcp";
>
> await configureMcp();
> ```
>
> `configureMcp` 修补了 `@modelcontextprotocol/sdk` 的 ESM 和 CommonJS 版本，因此可以跟踪对 `McpServer` 或低级 `Server` 的每个工具调用。它还在同一进程中跟踪每个`Client.callTool`。当未安装 `@modelcontextprotocol/sdk` 时，它解析为 `false`。
>
> ### 运行您的服务器并调用工具
>
> 从任何 MCP 客户端（例如您的代理）调用工具。该客户端没有跟踪代码。它通过 stdio 从 `server.js` 启动编译的服务器：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { Client } from "@modelcontextprotocol/sdk/client/index.js";
> import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";
>
> const client = new Client({ name: "weather-agent", version: "1.0.0" });
> await client.connect(
>   new StdioClientTransport({
>     command: "node",
>     args: ["server.js"],
>     // Pass LANGSMITH_* variables through to the server process
>     env: process.env as Record<string, string>,
>   })
> );
>
> const result = await client.callTool({
>   name: "get_weather",
>   arguments: { city: "Paris" },
> });
> console.log(result.content);
> await client.close();
> ```
>
>> [!注意]
>>>> stdio 客户端仅将一些默认环境变量（例如 `PATH` 和 `HOME`）传递给它启动的服务器进程。如图所示传递 `env`，或在客户端的服务器配置中设置 `LANGSMITH_*` 变量。否则服务器不会跟踪。

## 查看LangSmith中的踪迹

打开 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-trace-with-mcp) 并查看代理环境的跟踪。对 `get_weather` 的每次调用都显示为其自己的跟踪，并运行一次 `tool`：

```txt theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
get_weather      tool run from your MCP server
```

每个工具运行都会显示：

* **输入和输出**：工具参数和完整的工具结果。
* **延迟**：工具调用花费的时间。
* **错误**：设置了`isError`的工具结果显示为错误，并带有消息`MCP tool returned an error`。

从 SDK 集成运行带有元数据 `ls_integration: mcp`。对其进行过滤以仅查看项目中的 MCP 工具调用。要查看调用之间的趋势，请打开环境的预构建[dashboard](/langsmith/dashboards)，其中包括五个最常调用的工具的运行计数、错误率和延迟。当服务器发出 MCP 会话 ID 时，就像有状态流式 HTTP 服务器一样，每个启动其自己跟踪的工具运行都会获得从该会话派生的 `thread_id`，因此会话的调用将分组为一个 [thread](/langsmith/threads)。通过 stdio 进行的调用、无状态请求以及继续客户端跟踪的运行不会从服务器获取任何线程 ID。此页面上的示例服务器不发出会话 ID，因此每个调用都显示为单独的跟踪。

## 高级追踪

上面的设置就是跟踪服务器所需的全部内容。如果您还拥有 MCP 客户端，也请跟踪它，并将客户端和服务器的运行连接到一个跟踪中。客户端通过每个请求发送其跟踪上下文，并且服务器继续相同的跟踪，即使两者在单独的进程中运行时也是如此：

```mermaid actions={false} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Inter, system-ui, sans-serif","lineColor":"#40668D","primaryColor":"#E5F4FF","primaryTextColor":"#030710","primaryBorderColor":"#006DDD","clusterBkg":"transparent"}}}%%
flowchart LR
    AG("<div style='padding:2px 6px'><b>Your agent</b></div>")
    CL("<div style='padding:2px 6px'><b>MCP client</b><br/>Traced with the LangSmith SDK</div>")
    SV("<div style='padding:2px 6px'><b>MCP server</b><br/>Traced with the LangSmith SDK</div>")
    LS("<div style='padding:2px 6px'><b>LangSmith</b><br/>One trace</div>")

    AG --> CL
    CL -->|"tools/call + trace context"| SV
    CL -.->|"Client tool run"| LS
    SV -.->|"Server tool run"| LS

    classDef neutral fill:#F2FAFF,stroke:#40668D,stroke-width:2px,color:#2F4B68,rx:10,ry:10
    classDef process fill:#E5F4FF,stroke:#006DDD,stroke-width:2px,color:#030710,rx:10,ry:10
    classDef output fill:#EBD0F0,stroke:#885270,stroke-width:2px,color:#441E33,rx:10,ry:10

    class AG neutral
    class CL,SV process
    class LS output
```

双方都被跟踪并连接后，调用 `get_weather` 会产生以下跟踪：

```txt theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
weather_agent            your agent
└── get_weather          tool run from the MCP client
    └── get_weather      tool run from the MCP server
```> [选项卡] Python
>
> ### 追踪您的客户
>
> 将 `mcp.Client` 或 `mcp.ClientSession` 传递给 `wrap_mcp_client`。每个 `call_tool` 都会成为 `tool` 运行。当调用发生在跟踪函数内部时，运行嵌套在该函数的运行下：
>
> ```python client.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import asyncio
>
> from mcp import Client
>
> from langsmith import traceable
> from langsmith.integrations.mcp import wrap_mcp_client
>
>
> @traceable(name="weather_agent")
> async def main():
>     async with Client("http://localhost:8000/mcp") as client:
>         client = wrap_mcp_client(client)
>         result = await client.call_tool("get_weather", {"city": "Paris"})
>         print(result.content[0].text)
>
>
> asyncio.run(main())
> ```
>
> 也在客户端进程中设置来自 [Configure your environment](#configure-your-environment) 的 `LANGSMITH_*` 变量。
>
> ### 连接客户端和服务器跟踪
>
> 默认情况下，客户端和服务器的运行位于不同的跟踪中。当您拥有双方时，请在双方上设置`distributed_tracing=True`。客户端在请求的 `_meta` 字段中发送其跟踪上下文，服务器继续该跟踪：
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> # client.py
> client = wrap_mcp_client(client, distributed_tracing=True)
>
> # server.py
> mcp = wrap_mcp_server(MCPServer("weather"), distributed_tracing=True)
> ```
>
> 通过此更改，服务器的 `get_weather` 运行显示在客户端的 `get_weather` 运行下方，位于 `weather_agent` 跟踪内。
>
> `configure_mcp` 也接受 `distributed_tracing`，适用于进程中的每个服务器和客户端。 `configure_mcp`之上的`wrap_mcp_server`或`wrap_mcp_client`调用记录每个工具调用一次，并且其`distributed_tracing`设置优先。
>
>> [!警告]
>>
>> 跟踪上下文包括客户端的项目、标签和元数据。仅在您拥有的服务器的客户端上打开 `distributed_tracing`。在服务器上，它默认处于关闭状态，因此客户端无法将服务器的运行放置在另一个跟踪或项目中。仅当您也拥有客户端时才将其打开。
>> 如果请求携带无法解析的跟踪上下文，服务器将忽略它并启动新的跟踪。工具调用仍在运行。有关 LangSmith 如何传播跟踪上下文的更多信息，请参阅 [Implement distributed tracing](/langsmith/distributed-tracing)。

> [选项卡] JavaScript
>
> ### 追踪您的客户
>
> 将 `Client` 从 `@modelcontextprotocol/sdk` 传递到 `wrapMcpClient`。每个 `callTool` 都会变成 `tool` 运行。当调用发生在 `traceable` 函数内部时，运行嵌套在该函数的运行下：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { Client } from "@modelcontextprotocol/sdk/client/index.js";
> import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";
> import { traceable } from "langsmith/traceable";
> import { wrapMcpClient } from "langsmith/wrappers/mcp";
>
> const client = wrapMcpClient(
>   new Client({ name: "weather-agent", version: "1.0.0" })
> );
> await client.connect(
>   new StdioClientTransport({
>     command: "node",
>     args: ["server.js"],
>     env: process.env as Record<string, string>,
>   })
> );
>
> const weatherAgent = traceable(
>   async (city: string) => {
>     const result = await client.callTool({
>       name: "get_weather",
>       arguments: { city },
>     });
>     return result.content;
>   },
>   { name: "weather_agent" }
> );
>
> console.log(await weatherAgent("Paris"));
> await client.close();
> ```
>
> 在客户端进程中也设置相同的 `LANGSMITH_*` 变量。
>
> ### 连接客户端和服务器跟踪
>
> 默认情况下，客户端和服务器的运行位于不同的跟踪中。当您拥有两侧时，请在两侧都设置`distributedTracing: true`。客户端在请求的 `_meta` 字段中发送其跟踪上下文，服务器继续该跟踪：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> // Client
> const client = wrapMcpClient(
>   new Client({ name: "weather-agent", version: "1.0.0" }),
>   { distributedTracing: true }
> );
>
> // Server
> const server = wrapMcpServer(
>   new McpServer({ name: "weather", version: "1.0.0" }),
>   { distributedTracing: true }
> );
> ```
>
> 通过此更改，服务器的 `get_weather` 运行显示在客户端的 `get_weather` 运行下方，位于 `weather_agent` 跟踪内。
>
> `configureMcp` 接受与 `wrapMcpServer` 和 `wrapMcpClient` 相同的选项，应用于进程中的每个服务器和客户端。 `configureMcp`之上的`wrapMcpServer`或`wrapMcpClient`调用会记录每个工具调用一次，并且其设置优先。
>
>> [!警告]
>>>> 跟踪上下文包括客户端的项目、标签和元数据。仅在您拥有的服务器的客户端上打开 `distributedTracing`。在服务器上，它默认处于关闭状态，因此客户端无法将服务器的运行放置在另一个跟踪或项目中。仅当您也拥有客户端时才将其打开。
>
> 如果请求携带无法解析的跟踪上下文，服务器将忽略它并启动新的跟踪。工具调用仍在运行。有关 LangSmith 如何传播跟踪上下文的更多信息，请参阅 [Implement distributed tracing](/langsmith/distributed-tracing)。
>
> ### 配置包装器
>
> 除了 `distributedTracing` 之外，`wrapMcpServer`、`wrapMcpClient` 和 `configureMcp` 还接受运行选项，例如 `client`、`project_name`、`tags` 和 `metadata`。例如，在短期进程退出之前传递 LangSmith `Client` 来刷新跟踪：
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { Client as McpClient } from "@modelcontextprotocol/sdk/client/index.js";
> import { Client } from "langsmith";
> import { wrapMcpClient } from "langsmith/wrappers/mcp";
>
> const langsmith = new Client();
> const client = wrapMcpClient(
>   new McpClient({ name: "weather-agent", version: "1.0.0" }),
>   { client: langsmith, tags: ["mcp"] }
> );
>
> // ... call tools ...
>
> await langsmith.awaitPendingTraceBatches();
> ```
>
> 有关冲洗的更多信息，请参阅[Trace JS functions in serverless environments](/langsmith/serverless-environments)。

## 手动调用 Instrument 工具

如果您的服务器使用 SDK 集成不支持的 MCP 库（例如 `mcp` 1.x），则跟踪工具将使用 `traceable` 进行调用。将工具的工作放入标记为 `run_type="tool"` 的函数中，并从工具处理程序中调用它。本例使用`MCPServer`进行说明。该模式在任何库中都是相同的：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from mcp.server.mcpserver import MCPServer

from langsmith import traceable

mcp = MCPServer("weather")


@traceable(run_type="tool", name="get_weather")
def lookup_weather(city: str) -> str:
    return f"It is sunny in {city}."


@mcp.tool()
def get_weather(city: str) -> str:
    """Get the weather for a city."""
    return lookup_weather(city)
```让 `traceable` 远离工具处理机本身。它将 `config` 参数添加到函数签名中，然后该参数会出现在工具的输入架构中。有关`traceable`的更多信息，请参阅[Custom instrumentation](/langsmith/annotate-code)。

## 跟踪不属于您的服务器

SDK 集成您运行的跟踪服务器和客户端。要跟踪代理对第三方 MCP 服务器的调用，请改用以下方法之一：

* **[LangSmith CLI proxy](/langsmith/langsmith-cli#trace-an-mcp-server)**：在任何本地或远程 MCP 服务器前面运行 `langsmith mcp proxy`，无需更改代码。
* **[Tool Gateway](/langsmith/tool-gateway-traces)**：通过工具网关调用 MCP 服务器的代理会获取每次调用的跟踪。这些跟踪仅记录元数据，而不记录工具参数或结果。

## 另请参阅

* [Implement distributed tracing](/langsmith/distributed-tracing)
* [Custom instrumentation](/langsmith/annotate-code)
* [Set up alerts](/langsmith/alerts) 关于工具错误率或延迟
* [Score tool results with online evaluators](/langsmith/evaluation-concepts#online-evaluations)
* [Trace Claude Code sessions](/langsmith/trace-claude-code)，包括代理进行的 MCP 工具调用
* [Trace LangChain agents](/langsmith/trace-with-langchain)，包括装载有`langchain-mcp-adapters`的工具

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/trace-with-mcp.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。