<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Query threads using the SDK | https://docs.langchain.com/langsmith/query-threads -->

# 使用SDK查询线程

以编程方式从您的 LangSmith 代理环境中获取和检查多轮对话线程。

如果您正在构建会话代理或任何多回合应用程序，LangSmith 会自动将您的 [runs](/langsmith/run-data-format) 分组为 [*threads*](/langsmith/observability-concepts#threads)。通过查询线程，您可以重播完整对话、审核代理跨会话的行为、构建对话长度和延迟分析，并为下游工作流程（例如 [fine-tuning](/langsmith/smithtune) 和评估）提供数据。

SDK 公开了两种处理线程的方法：

|方法|使用时 |
| - | - |
| `client.threads.query()`（[Python](https://reference.langchain.com/python/langsmith/resources/threads/threads/AsyncThreadsResource/query)，[TypeScript](https://reference.langchain.com/javascript/langsmith/client/Langsmith/Threads/query)）|您想在代理环境中浏览线程 |
| `client.threads.list_traces()` / `client.threads.listTraces()` ([Python](https://reference.langchain.com/python/langsmith/resources/threads/threads/AsyncThreadsResource/list_traces), [TypeScript](https://reference.langchain.com/javascript/langsmith/client/Langsmith/Threads/listTraces)) |您已经知道线程 ID 并且需要它的踪迹 |

两种方法都采用`project_id`。下面的例子[resolve the agent environment](/langsmith/resolve-an-agent)就可以得到它。在 Python 中，这两种方法都是异步的。

> [!注意]
>
> 查询代理环境、实验或评估器的线程，[resolve it](/langsmith/resolve-an-agent) 并将返回的`session_id` 作为`project_id` 传递。解决需要最新的 SDK 和LangSmith 版本，并且在 BYOC 数据平面上不可用。有关要求和 BYOC 替代方案，请参阅[Resolve an agent environment](/langsmith/resolve-an-agent)。> [!注意]
>
> 这些方法替换了已弃用的`list_threads` / `listThreads` 和 `read_thread` / `readThread`。 LangSmith Cloud 于 2027 年 2 月 15 日删除它们，自托管 LangSmith 在 v0.19 中删除它们。新方法需要 `langsmith>=0.10.15` (Python) 或 `langsmith>=0.8.9` (TypeScript)，以及自托管的 LangSmith v0.16 或更高版本。有关更改的完整列表，请参阅[migration guide](/langsmith/smithdb-sdk-migration-threads)。

## 线程如何工作

您创建的每次运行都可以在其元数据中携带`thread_id`。 LangSmith 使用它来将运行分组为线程。后端在`metadata`中查找`thread_id`（回落到`session_id`）。

> [!注意]
>
> 我们建议使用 **UUID v7** 线程 ID。 UUIDv7 嵌入了时间戳，可以保留线程的正确时间顺序。 LangSmith SDK 导出 uuid7 帮助程序（Python v0.4.43+、JS v0.3.80+）：
>
> * **Python**：`from langsmith import uuid7`
> * **JS/TS**: `import { uuid7 } from 'langsmith'`

如果您使用 [tracing integration](/langsmith/integrations)，请在运行元数据中传递 `thread_id`：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import traceable, uuid7

THREAD_ID = str(uuid7())

@traceable(metadata={"thread_id": THREAD_ID})
def my_agent(user_message: str) -> str:
    ...
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { traceable } from "langsmith/traceable";
import { uuid7 } from "langsmith";

const THREAD_ID = uuid7();

const myAgent = traceable(
  async (userMessage: string) => {
    // ...
  },
  { metadata: { thread_id: THREAD_ID } }
);
```

## 列出代理环境中的线程

`threads.query` 在代理环境中为每个可见线程返回一行。 SDK 使用游标来遍历每个页面。

当[root run conditions limit trace access](/langsmith/abac#threads-under-trace-conditions)时，每行仅包含`thread_id`。以下示例假设跟踪访问不受限制。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import asyncio

from langsmith import Client, agent_address


async def main():
    client = Client()
    # Replace with your agent ID and environment
    project = await client.sessions.resolve(**agent_address("support-agent", "production"))

    async for thread in client.threads.query(project_id=project.session_id):
        print(thread.thread_id)
        print(f"  {thread.count} traces")
        print(f"  last active: {thread.max_start_time}")


asyncio.run(main())
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AgentAddress, Client } from "langsmith";

const client = new Client();
// Replace with your agent ID and environment
const project = await client.sessions.resolve(new AgentAddress("support-agent", "production"));

for await (const thread of client.threads.query({ project_id: project.session_id })) {
  console.log(thread.thread_id);
  console.log(`  ${thread.count} traces`);
  console.log(`  last active: ${thread.max_start_time}`);
}
```

```text Output theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
conv-abc123
  3 traces
  last active: 2026-02-25T10:05:42+00:00
conv-def456
  1 traces
  last active: 2026-02-25T09:30:00+00:00
```

### 参数|参数|类型 |默认|描述 |
| - | - | - | - |
| `project_id` | `string` | — | **必填。** 项目 ID。 |
| `min_start_time` | `datetime` / ISO `string` | 1 天前 |仅包含在此时间之后启动的跟踪的线程。扩大此窗口以显示较旧的线程。 |
| `max_start_time` | `datetime` / ISO `string` |现在 |仅包含在此时间之前启动的跟踪的线程。 |
| `filter` | `string` | — |无限制线程列表的过滤表达式，使用[LangSmith trace query syntax](/langsmith/trace-query-syntax)。 [root run conditions limit trace access](/langsmith/abac#threads-under-trace-conditions) 时不支持。 |
| `trace_filter` | `string` | — |仅返回至少有一个根运行与此表达式匹配的跟踪的线程，例如`status:error`。支持条件线程列表。 |
| `page_size` | `int` | — |每页的线程数。 |
| `cursor` | `string` | — |当您手动分页时，光标指向下一页。 |

### 返回值

`Thread` 对象的异步迭代器。通过不受限制的跟踪访问，字段包括：|领域 |类型 |描述 |
| - | - | - |
| `thread_id` | `string` |线程标识符。 |
| `count` | `int` |该线程中的跟踪数。 |
| `min_start_time` | `datetime` (Python) / `string` (TypeScript) |最早跟踪的时间戳。 |
| `max_start_time` | `datetime` (Python) / `string` (TypeScript) |最近跟踪的时间戳。 |
| `first_trace_id`、`last_trace_id` | `string` |查询窗口中线程的第一个和最后一个跟踪。 |
| `first_inputs`、`last_outputs` | `string` |第一个输入和最后一个输出的预览被截断。 |
| `last_error`、`num_errored_turns` | `string`、`int` |最后的错误消息和出错的跟踪数。 |
| `total_tokens`、`total_cost` | `int`、`number` |整个线程的令牌和成本总计。 |
| `latency_p50`、`latency_p99` | `number` |线程轨迹上的延迟百分位数。 |
| `feedback_stats` | `object` |线程上的汇总反馈。 |

`Thread` 不嵌入其运行。要获取它们，请使用 `thread_id` 拨打 `threads.list_traces`。

## 读取单个线程的痕迹

当您已经知道 `thread_id` 时，请使用 `threads.list_traces` / `threads.listTraces`。它按升序 `start_time` 顺序返回线程的可见跟踪（根运行）。如果根运行条件限制访问，则响应将省略原始轮号。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import asyncio

from langsmith import Client, agent_address


async def main():
    client = Client()
    # Replace with your agent ID and environment
    project = await client.sessions.resolve(**agent_address("support-agent", "production"))

    async for trace in client.threads.list_traces(
        "conv-abc123",
        project_id=project.session_id,
        selects=["TRACE_ID", "NAME", "START_TIME"],
    ):
        print(trace.trace_id, trace.name, trace.start_time)


asyncio.run(main())
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AgentAddress, Client } from "langsmith";

const client = new Client();
// Replace with your agent ID and environment
const project = await client.sessions.resolve(new AgentAddress("support-agent", "production"));

for await (const trace of client.threads.listTraces("conv-abc123", {
  project_id: project.session_id,
  selects: ["TRACE_ID", "NAME", "START_TIME"],
})) {
  console.log(trace.trace_id, trace.name, trace.start_time);
}
```每个项目都是轻量级的`ThreadTrace`，而不是完整的运行。仅填充`selects`中列出的字段；没有 `selects`，您只能获得 `trace_id`。使用 [⟦T92⟧](/langsmith/smithdb-sdk-migration-traces) 获取跟踪的子运行（工具调用、子链）。

### 参数

|参数|类型 |默认|描述 |
| - | - | - | - |
| `thread_id` | `string` | — | **必需。** 要读取的线程（第一个位置参数）。 |
| `project_id` | `string` | — | **必填。** 项目 ID。 |
| `selects` | `string[]` | `["TRACE_ID"]` |要返回的字段。如果您需要将 `TRACE_ID` 与其他字段一起列出，也可以将其列出。例如`NAME`、`START_TIME`、`END_TIME`、`LATENCY`、`INPUTS`、`OUTPUTS`、`INPUTS_PREVIEW`、`OUTPUTS_PREVIEW`、`ERROR`、 `TOTAL_TOKENS`，`TOTAL_COST`。 |
| `filter` | `string` | — |根据每个跟踪的根运行评估过滤器表达式。 |
| `page_size` | `int` | — |每页的迹线数。 |
| `cursor` | `string` | — |当您手动分页时，光标指向下一页。 |

### 返回值

`ThreadTrace` 对象的异步迭代器，按 `start_time` 升序排序。

## 过滤线程统计信息

通过不受限制的跟踪访问，使用 [Query thread stats](/langsmith/smith-api/threads/query-thread-stats) 聚合跟踪项目的统计信息。将 `trace_filter` 设置为 `status:error` 以匹配根运行有错误的跟踪。> [!注意]
>
> **自托管 LangSmith。** 查询线程统计信息需要 LangSmith v0.17 或更高版本。如果部署查询 ClickHouse，请将 `filter` 设置为 `eq(status, "error")`，以获得相同的根运行条件。

## 示例

下面的代码片段延续了上面的示例：在 Python 中，在同一个 `async def main()` 中运行它们，并且已经设置了 `client` 和 `project`。

### 按运行属性过滤线程

> [!注意]
>
> **使用 ClickHouse 自托管 LangSmith。** 使用 [legacy function-style filter](/langsmith/trace-query-syntax#filter-query-language)。 V2 过滤器在这些部署上返回 HTTP `501`。

对于不受限制的线程列表，请传递过滤表达式以缩小结果范围。以下示例仅显示至少运行一次失败的线程。如果根运行条件限制了您可以读取的跟踪，请将 `trace_filter` 设置为 `status:error`，而不是设置 `filter`。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
async for thread in client.threads.query(
    project_id=project.session_id,
    filter='status:error',
):
    print(thread.thread_id, thread.last_error)
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
for await (const thread of client.threads.query({
  project_id: project.session_id,
  filter: 'status:error',
})) {
  console.log(thread.thread_id, thread.last_error);
}
```

###回顾过去24小时

默认情况下，`threads.query` 仅显示带有最后一天痕迹的线程。通过`min_start_time`拉宽窗口：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from datetime import datetime, timedelta, timezone

async for thread in client.threads.query(
    project_id=project.session_id,
    min_start_time=datetime.now(timezone.utc) - timedelta(days=2),
):
    print(thread.thread_id)
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
for await (const thread of client.threads.query({
  project_id: project.session_id,
  min_start_time: new Date(Date.now() - 2 * 24 * 60 * 60 * 1000).toISOString(),
})) {
  console.log(thread.thread_id);
}
```

### 重建对话

`threads.list_traces` 首先返回最旧的轨迹，因此您可以重播您可以读取的回合。选择 `INPUTS` 和 `OUTPUTS` 检索您的权限允许的有效负载：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
async for trace in client.threads.list_traces(
    "conv-abc123",
    project_id=project.session_id,
    selects=["INPUTS", "OUTPUTS"],
):
    user_msg = (trace.inputs or {}).get("messages", [{}])[-1].get("content", "")
    assistant_msg = (trace.outputs or {}).get("content", "")
    print(f"User:      {user_msg}")
    print(f"Assistant: {assistant_msg}")
    print()
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
for await (const trace of client.threads.listTraces("conv-abc123", {
  project_id: project.session_id,
  selects: ["INPUTS", "OUTPUTS"],
})) {
  const inputs = trace.inputs as { messages?: Array<Record<string, string>> } | undefined;
  const outputs = trace.outputs as Record<string, string> | undefined;
  const messages = inputs?.messages ?? [];
  const userMsg = messages.at(-1)?.content ?? "";
  const assistantMsg = outputs?.content ?? "";
  console.log(`User:      ${userMsg}`);
  console.log(`Assistant: ${assistantMsg}`);
}
```

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/query-threads.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。