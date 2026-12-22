<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Trace with the Claude Agent SDK | https://docs.langchain.com/langsmith/trace-claude-agent-sdk -->

# 使用 Claude Agent SDK 进行跟踪

[Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview) 是一个用于与 Claude 一起构建代理的 SDK。 LangSmith 提供与 Claude Agent SDK 的本机集成，以自动跟踪代理执行、工具调用以及与 Claude 模型的交互。

> [!注意]
>
> [Create an agent](/langsmith/create-an-agent) 在发送跟踪之前一次。使用[agent addressing](/langsmith/log-traces-to-agent)选择其标识符和环境。如果集成需要 `project_name`，请使用所选环境的 [⟦T11⟧](/langsmith/create-an-agent#use-an-environment-project)。

## 安装

安装 Claude Agent SDK 的 LangSmith 集成

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add "langsmith[claude-agent-sdk]"
```

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install langsmith[claude-agent-sdk]
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm add @anthropic-ai/claude-agent-sdk langsmith zod
```

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install @anthropic-ai/claude-agent-sdk langsmith zod
```

## 设置

将跟踪发送到代理需要 Python 中的 `langsmith>=0.14.9` 或 TypeScript 中的 `langsmith@>=0.11.0`。

设置您的 [API keys](/langsmith/create-account-api-key)、代理标识符和环境：

```bash shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_TRACING=true
export LANGSMITH_ENDPOINT=https://api.smith.langchain.com
export LANGSMITH_API_KEY=<your_langsmith_api_key>
export LANGSMITH_AGENT_ID="<your-agent-id>"
export LANGSMITH_AGENT_ENVIRONMENT="local"

export ANTHROPIC_API_KEY=<your_anthropic_api_key>
```

```dotenv .env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=<your_langsmith_api_key>
LANGSMITH_AGENT_ID="<your-agent-id>"
LANGSMITH_AGENT_ENVIRONMENT="local"

ANTHROPIC_API_KEY=<your_anthropic_api_key>
```

从 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-trace-claude-agent-sdk) 中的 **设置** 获取您的 LangSmith API 密钥。使用设置期间选择的代理标识符和环境。

对于Anthropic API 密钥，请参阅[Claude console](https://console.anthropic.com/settings/keys)。

## 快速入门

要为您的 Claude Agent SDK 代码启用 LangSmith 跟踪，请在运行代理之前调用 `configure_claude_agent_sdk()`：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import asyncio
from typing import Any

from claude_agent_sdk import (
    ClaudeAgentOptions,
    ClaudeSDKClient,
    create_sdk_mcp_server,
    tool,
)
from langsmith.integrations.claude_agent_sdk import configure_claude_agent_sdk

configure_claude_agent_sdk()


@tool(
    "get_weather",
    "Gets the current weather for a given city",
    {"city": str},
)
async def get_weather(args: dict[str, Any]) -> dict[str, Any]:
    city = args["city"]
    weather_data = {
        "San Francisco": "Foggy, 62°F",
        "New York": "Sunny, 75°F",
        "London": "Rainy, 55°F",
        "Tokyo": "Clear, 68°F",
    }
    weather = weather_data.get(city, "Weather data not available")
    return {"content": [{"type": "text", "text": f"Weather in {city}: {weather}"}]}


async def main() -> None:
    weather_server = create_sdk_mcp_server(
        name="weather",
        version="1.0.0",
        tools=[get_weather],
    )

    options = ClaudeAgentOptions(
        model="claude-sonnet-5-5",
        system_prompt="You are a friendly travel assistant who helps with weather information.",
        mcp_servers={"weather": weather_server},
        allowed_tools=["mcp__weather__get_weather"],
    )

    async with ClaudeSDKClient(options=options) as client:
        await client.query("What's the weather like in San Francisco and Tokyo?")

        async for message in client.receive_response():
            print(message)


if __name__ == "__main__":
    asyncio.run(main())
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import * as originalSdk from '@anthropic-ai/claude-agent-sdk';

import { wrapClaudeAgentSDK } from 'langsmith/experimental/anthropic';
import { z } from 'zod/v4';

const sdk = wrapClaudeAgentSDK(originalSdk);

const getWeather = sdk.tool(
  'get_weather',
  'Gets the current weather for a given city',
  {
    city: z.string(),
  },
  async ({ city }) => {
    const weatherData: Record<string, string> = {
      'San Francisco': 'Foggy, 62°F',
      'New York': 'Sunny, 75°F',
      London: 'Rainy, 55°F',
      Tokyo: 'Clear, 68°F',
    };
    const weather = weatherData[city] ?? 'Weather data not available';
    return {
      content: [{ type: 'text' as const, text: weather }],
    };
  }
);

const weatherServer = sdk.createSdkMcpServer({
  name: 'weather',
  version: '1.0.0',
  tools: [getWeather],
});

const query = sdk.query({
  prompt: "What's the weather like in San Francisco and Tokyo?",
  options: {
    model: 'claude-sonnet-5-5',
    systemPrompt:
      'You are a friendly travel assistant who helps with weather information.',
    mcpServers: { weather: weatherServer },
    allowedTools: ['mcp__weather__get_weather'],
  },
});

for await (const chunk of query) {
  console.log(chunk);
}
```

配置完成后，所有Claude Agent SDK操作都会自动追踪到LangSmith，包括：

* 代理查询和回复
* 工具调用和结果
* 克劳德模型交互
* MCP服务器操作

## 跟踪个人对话快速入门设置使用一个共享配置跟踪流程中的每个代理。配置每个对话的跟踪，为每个对话提供自己的跟踪名称、元数据和 [thread](/langsmith/threads)。例如，为票证上的每个后续跟进打开一个新的 Claude 会话的支持应用程序可以将所有这些会话分组到票证 ID 下。

> [!注意]
>
> 每次对话跟踪需要 Python 中的 `langsmith>=0.18.2` 或 TypeScript 中的 `langsmith@>=0.16.2`。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from claude_agent_sdk import ClaudeSDKClient
from langsmith.integrations.claude_agent_sdk import trace_claude_agent_sdk_client


async def handle_ticket(ticket_id: str, topic: str, prompt: str) -> None:
    client = trace_claude_agent_sdk_client(
        ClaudeSDKClient(),
        name=f"Support: {topic}",
        metadata={"ticket_id": ticket_id},
        thread_id=ticket_id,
    )
    async with client:
        await client.query(prompt)
        async for message in client.receive_response():
            print(message)
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import * as claudeSdk from '@anthropic-ai/claude-agent-sdk';

import { wrapClaudeAgentSDK } from 'langsmith/experimental/anthropic';

async function handleTicket(ticketId: string, topic: string, prompt: string) {
  const { query } = wrapClaudeAgentSDK(claudeSdk, {
    name: `Support: ${topic}`,
    metadata: { ticket_id: ticketId, thread_id: ticketId },
  });

  for await (const message of query({ prompt })) {
    console.log(message);
  }
}
```

当您设置线程 ID 时，LangSmith 将其存储在 `thread_id` 和 `session_id` 元数据键中，并将 Claude 会话 ID 记录为 `claude_session_id`。如果您未设置，跟踪将按 Claude 会话 ID 进行分组。线程 ID 更改跟踪的分组方式，而不是 Claude 看到的对话历史记录。

###Python

在 Python 中，在客户端连接之前将 `ClaudeSDKClient` 传递给 `trace_claude_agent_sdk_client()`。否则，它会引发 `ValueError`。该函数返回相同的客户端并接受以下选项：* **`name`**：此客户端跟踪的根运行名称。省略时，LangSmith 使用传递给 `configure_claude_agent_sdk()` 或 `claude.conversation` 的名称。
* **`metadata`**：要添加到此客户端跟踪的元数据。它与传递给`configure_claude_agent_sdk()`的元数据合并，并且它的值在匹配键上获胜。
* **`thread_id`**：对该客户端的跟踪进行分组的线程。

您未传递给 `trace_claude_agent_sdk_client()` 的客户将不会被追踪，除非您也调用 `configure_claude_agent_sdk()`。您可以同时使用这两个函数：

* 跟踪`configure_claude_agent_sdk()`之后创建的每个客户端。
* 传递给`trace_claude_agent_sdk_client()`的客户端使用其名称、元数据和线程集。
* 项目、标签、hook 输出捕获只能通过`configure_claude_agent_sdk()` 设置。这些设置适用于每个跟踪的客户端。
* 要将跟踪上下文传播到进程内 MCP 工具处理程序中，请在创建工具之前调用 `configure_claude_agent_sdk()`。

### 打字稿

在 TypeScript 中，`wrapClaudeAgentSDK()` 将其配置应用于通过其返回的函数进行的每个查询。要配置一个对话，请包装该对话的原始 SDK 模块，并使用 `thread_id` 或 `session_id` 元数据键设置线程 ID。省略时，`name` 默认为 `claude.conversation`。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/trace-claude-agent-sdk.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。