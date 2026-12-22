<!-- langchain-docs: Trace with the Claude Agent SDK | https://docs.langchain.com/langsmith/trace-claude-agent-sdk -->

# Trace with the Claude Agent SDK

The [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview) is an SDK for building agents with Claude. LangSmith provides native integration with the Claude Agent SDK to automatically trace your agent executions, tool calls, and interactions with Claude models.

> [!NOTE]
>
> [Create an agent](/langsmith/create-an-agent) once before sending traces. Use [agent addressing](/langsmith/log-traces-to-agent) to select its identifier and environment. If an integration requires `project_name`, use the selected environment's [`tracer_session_name`](/langsmith/create-an-agent#use-an-environment-project).

## Installation

Install the LangSmith integration for Claude Agent SDK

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

## Setup

Sending traces to an agent requires `langsmith>=0.14.9` in Python or `langsmith@>=0.11.0` in TypeScript.

Set your [API keys](/langsmith/create-account-api-key), agent identifier, and environment:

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

Get your LangSmith API key from **Settings** in the [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-trace-claude-agent-sdk). Use the agent identifier and environment selected during setup.

For an Anthropic API key, refer to the [Claude console](https://console.anthropic.com/settings/keys).

## Quickstart

To enable LangSmith tracing for your Claude Agent SDK code, call `configure_claude_agent_sdk()` before running your agent:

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

Once configured, all Claude Agent SDK operations will be automatically traced to LangSmith, including:

* Agent queries and responses
* Tool invocations and results
* Claude model interactions
* MCP server operations

## Trace individual conversations

The quickstart setup traces every agent in the process with one shared configuration. Configure tracing per conversation to give each conversation its own trace name, metadata, and [thread](/langsmith/threads). For example, a support application that opens a new Claude session for each follow-up on a ticket can group all of those sessions under the ticket ID.

> [!NOTE]
>
> Per-conversation tracing requires `langsmith>=0.18.2` in Python or `langsmith@>=0.16.2` in TypeScript.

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

When you set a thread ID, LangSmith stores it in both the `thread_id` and `session_id` metadata keys and records the Claude session ID as `claude_session_id`. When you do not set one, traces are grouped by the Claude session ID. The thread ID changes how traces are grouped, not the conversation history that Claude sees.

### Python

In Python, pass a `ClaudeSDKClient` to `trace_claude_agent_sdk_client()` before the client connects. Otherwise, it raises a `ValueError`. The function returns the same client and accepts these options:

* **`name`**: The root run name for this client's traces. When omitted, LangSmith uses the name passed to `configure_claude_agent_sdk()`, or `claude.conversation`.
* **`metadata`**: Metadata to add to this client's traces. It is merged with the metadata passed to `configure_claude_agent_sdk()`, and its values win on matching keys.
* **`thread_id`**: The thread that groups this client's traces.

Clients that you do not pass to `trace_claude_agent_sdk_client()` stay untraced, unless you also call `configure_claude_agent_sdk()`. You can use both functions together:

* Every client created after `configure_claude_agent_sdk()` is traced.
* A client passed to `trace_claude_agent_sdk_client()` uses the name, metadata, and thread set for it.
* The project, tags, and hook output capture can only be set with `configure_claude_agent_sdk()`. These settings apply to every traced client.
* To propagate trace context into in-process MCP tool handlers, call `configure_claude_agent_sdk()` before you create the tools.

### TypeScript

In TypeScript, `wrapClaudeAgentSDK()` applies its configuration to every query made through the functions it returns. To configure one conversation, wrap the original SDK module for that conversation, and set the thread ID with the `thread_id` or `session_id` metadata key. When omitted, `name` defaults to `claude.conversation`.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/trace-claude-agent-sdk.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).