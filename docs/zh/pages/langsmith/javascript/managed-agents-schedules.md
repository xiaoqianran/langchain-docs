<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Add schedules to Managed Agents | https://docs.langchain.com/langsmith/javascript/managed-agents-schedules -->

# 将计划添加到托管代理

按计划运行 LangSmith 托管代理，以便代理在没有用户消息的情况下使用静态声明或运行时工具进行操作。

计划允许托管代理在没有新用户消息的情况下运行。在`schedules/`中声明固定时间表，或添加[built-in schedule tools](#add-built-in-schedule-tools)，以便代理可以在用户要求时安排工作。

当您部署项目时，`mda deploy` 在部署上线后将 `schedules/` 中的每个声明设置为 LangSmith cron。

常见模式：

* **内存刷新**：每日或每晚的 cron 回顾 [durable memory](/langsmith/javascript/managed-agents-memory) 并存储浓缩的学习内容。当运行应该共享历史记录时，使用[persistent thread](#choose-thread-behavior)。
* **主动摘要**：固定的时间表会提示代理显示截止日期、打开线程或实现目标的进度。参见[Add a schedule](#add-a-schedule)。
* **智能分类**：频繁的 cron 检查 Slack 或电子邮件等流，并仅在重要时发出通知。与[channels](/langsmith/javascript/managed-agents-channels)和[Slack delivery](#deliver-results-to-slack)配对。
* **跟进和提醒**：运行时工具会在用户请求时创建一次性或重复的计划。参见[Create schedules at runtime](#create-schedules-at-runtime)。
* **编排签入**：后台作业或子代理完成后，一次性计划会唤醒代理。参见[Create a one-time schedule](#create-a-one-time-schedule)。> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages) 上的 [LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 项目结构

时间表声明位于项目级`schedules/`目录中，每个文件有一个时间表：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
  agent.ts
  schedules/
    daily-digest.ts
```

## 添加时间表

文件名成为托管计划名称。

调度模块必须导出一个命名的`schedule`声明。

```ts schedules/daily-digest.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineSchedule } from "managed-deepagents";

export const schedule = defineSchedule({
  cron: "0 8 * * 1-5",
  timezone: "America/Los_Angeles",
  prompt: "Write the daily digest.",
});
```

## 配置日程输入

每个计划必须准确定义以下之一：

* `prompt`：自然语言提示。当 cron 触发时，LangSmith 托管代理将其转换为用户消息。
* `input`：结构化LangGraph 输入对象。当您需要传递自定义图形输入而不是单个提示时，请使用此选项。

```ts schedules/nightly-sweep.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineSchedule } from "managed-deepagents";

export const schedule = defineSchedule({
  cron: "30 2 * * *",
  input: {
    messages: [
      { role: "user", content: "Sweep stale tickets and summarize changes." },
    ],
  },
});
```

`cron` 必须是标准的五字段 cron 表达式：分钟、小时、月份中的某一天、月份和星期几。如果省略 `timezone`，则 LangSmith crons 使用 UTC。

## 选择线程行为

默认情况下，调度使用临时线程。 LangSmith 托管代理为每次运行创建一个新线程，并要求 LangSmith 在运行完成后删除该临时线程。当计划运行应共享一个线程历史记录时，请使用持久线程。当您省略 `id` 时，`mda deploy` 会为计划创建一个线程，并键入代理和计划名称。重命名调度文件会启动一个新线程。要使用特定线程，请将 `id` 设置为 UUID。 `mda deploy` 如果线程不存在则创建该线程，并拒绝另一个调用者拥有的线程。

> [!注意]
>
> 省略 `id` 需要 `managed-deepagents` 版本 0.10.2 或更高版本。早期版本需要现有线程的 UUID。

### 声明持久调度

> [!注意]
>
> 以下示例需要[durable memory](/langsmith/javascript/managed-agents-memory)。

```ts schedules/nightly-memory.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineSchedule } from "managed-deepagents";

export const schedule = defineSchedule({
  cron: "0 3 * * *",
  prompt: "Review the current project memory and list follow-up tasks.",
  thread: { mode: "persistent" },
});
```

## 将结果发送到 Slack

设置 `deliverTo` 通过配置的 [Slack channel](/langsmith/javascript/managed-agents-channels-slack) 发布最终响应。

使用 Slack 通道 ID，因为计划运行没有原始线程。

> [!注意]
>
> 计划交付需要`managed-deepagents` 0.4.0 或更高版本。

```ts schedules/monday-greeting.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineSchedule } from "managed-deepagents";

export const schedule = defineSchedule({
  cron: "0 9 * * 1",
  prompt: "Write a short Monday greeting.",
  deliverTo: {
    channel: "slack",
    to: {
      type: "provider_conversation",
      conversationId: "C0123456789",
    },
  },
});
```

Slack 机器人必须有权访问目的地。

## 使用静态声明

时间表声明是在编译时提取的。保持调度配置静态可序列化：

* 使用文字、数组、对象和对顶级文字常量的引用。* 不要动态读取环境变量、调用函数、传播对象或计算调度值。

* 将动态行为改为在代理、工具、中间件或运行时上下文中。

## 本地测试时间表

TypeScript 开发服务器不运行 cron 作业。 `mda dev` 在启动时列出每个计划，并警告计划在本地未激活。

要测试计划触发的代理行为，请将计划的 `prompt` 或 `input` 直接在本地 Studio 中发送到代理。要测试计划本身，请将项目部署到开发部署。

## 部署计划

使用[⟦T29⟧](/langsmith/javascript/managed-agents-cli#develop-locally)在本地测试项目，然后使用[⟦T30⟧](/langsmith/javascript/managed-agents-deploy)进行部署。在LangSmith中打开部署跟踪以检查模型调用、工具调用、错误和延迟。

当部署达到 `DEPLOYED` 时，`mda deploy` 会删除早期 `schedules/` 声明创建的 cron 作业，并为当前声明创建 cron 作业。删除本地计划文件并重新部署会删除相应的托管 cron。在运行时创建的计划不受影响。> [!警告]
>
> 如果使用 `--no-wait` 进行部署，CLI 会在部署达到 `DEPLOYED` 之前触发远程构建并退出，因此它不会在该调用期间协调计划。添加、更改或删除计划时，运行 `mda deploy`，而不运行 `--no-wait`。

## 在运行时创建计划

> [!注意]
>
> 运行时计划需要 `managed-deepagents` 0.9.0 或更高版本。

`schedules/` 中的声明在部署时已修复。 `runtime.schedules` 在代理运行时创建计划，因此代理可以设置重复性或一次性工作来响应对话。它在工具和[middleware](/langsmith/javascript/managed-agents-middleware)接收的运行时上可用，并且它充当当前运行的调用者。每个计划都属于当前用户或代理。

使用内置工具进行个人提醒和重复任务。当您需要代理拥有的计划或内置工具未公开的选项时，编写一个调用`runtime.schedules`的自定义工具。

当工具在 [channel](/langsmith/javascript/managed-agents-channels) 运行期间创建计划（例如 Slack 对话）时，计划将继承该通道。每次运行都会将其最终答案发回给它。新线程发布新的 Slack 消息，当前线程在现有 Slack 线程中回复。

`newThread` 决定时间表使用两者中的哪一个。LangSmith 托管代理在每个工具和中间件运行时设置 `runtime.schedules`。它的 TypeScript 类型是可选的，只是因为带注释的工具仍然必须匹配 LangChain 的本机运行时类型，因此示例使用 `runtime.schedules!`。

### 添加内置日程工具

内置的计划工具让客服人员可以创建和管理个人提醒和重复任务，而无需自定义代码。

> [!注意]
>
> 内置日程工具需要 `managed-deepagents` 0.11.6 或更高版本。

这些工具仅对当前运行中[verified person](/langsmith/javascript/managed-agents-identity) 拥有的计划起作用。他们无法管理代理拥有的时间表。在没有经过验证的人员的情况下运行，例如从未链接的帐户运行 Slack，无法使用这些工具。

将工具添加到代理定义中的 `tools` 列表中：

```ts agent.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineDeepAgent, scheduleTools } from "managed-deepagents";

export const agent = defineDeepAgent({
  name: "assistant",
  tools: [...scheduleTools()],
});
```

要仅公开子集，请单独导入工具：`createSchedule`、`listSchedules`、`updateSchedule` 或 `deleteSchedule`。

该模型在两种语言中看到相同的工具名称：|工具|行为 |
| - | - |
| `create_schedule` |采用 `task` 以及 `in_minutes`、`at` 或 `cron` 之一。一次性运行会继续当前线程。每次重复运行都会启动一个新线程，并在 Slack 中在原始对话中发布一条新消息。 |
| `list_schedules` |不接受任何争论。在通道运行中，仅列出传递到当前线程或其匹配通道目标的调用者的调度。 |
| `update_schedule` |获取`schedule_id`并更改任务或时间，或将`paused`设置为`true`以暂停或设置`false`以恢复。更新不会更改交付目的地。 |
| `delete_schedule` |删除具有给定 `schedule_id` 的计划。 |

使用正整数表示 `in_minutes` 或带有 UTC 偏移量的 ISO 8601 时间戳，或使用 `Z` 表示 `at`。对于 `cron`，使用五字段表达式并可选择将 `timezone` 设置为 IANA 时区。省略时，时区默认为 UTC。

### 创建定期计划`remind_me` 为代理提供了一种为其正在交谈的人设置重复提醒的方法。代理调用它时会提示运行提示以及运行频率的 cron 表达式。每次 cron 触发时，都会开始新的运行，并以该提示作为其用户消息。代理决定每个计划的运行被要求做什么。

```ts tools/schedules.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import { z } from "zod";
import type { ManagedDeepAgentRuntime } from "managed-deepagents";

export const remindMe = tool(
  async ({ prompt, cron, timezone }, runtime: ManagedDeepAgentRuntime) => {
    const item = await runtime.schedules!.create({
      owner: { type: "user" },
      cron,
      timezone,
      prompt,
    });
    return `Created schedule ${item.id}.`;
  },
  {
    name: "remind_me",
    description: "Run a prompt for the current user on a cron schedule.",
    schema: z.object({
      prompt: z.string(),
      cron: z.string(),
      timezone: z.string().default("UTC"),
    }),
  },
);
```

当要求 Slack 每个工作日发送站立提醒时，客服人员会致电 `remind_me`。它传递了自己的措辞和 cron `0 9 * * 1-5` 的提示。每个工作日运行都会将其对 Slack 对话的答案作为新消息发布，因为 `cron` 会默认安排到新线程。

### 创建一次性计划

对于运行一次的工作，传递 `at` 代替 `cron`。 `follow_up_later` 为代理提供了一种设置单个后续操作的方法，例如在部署完成后检查部署。

```ts tools/follow-up.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import { z } from "zod";
import type { ManagedDeepAgentRuntime } from "managed-deepagents";

export const followUpLater = tool(
  async ({ prompt, hours }, runtime: ManagedDeepAgentRuntime) => {
    const item = await runtime.schedules!.create({
      owner: { type: "user" },
      at: new Date(Date.now() + hours * 60 * 60_000),
      prompt,
    });
    return `Scheduled a one-time follow-up: ${item.id}.`;
  },
  {
    name: "follow_up_later",
    description: "Run a prompt once, a number of hours from now.",
    schema: z.object({
      prompt: z.string(),
      hours: z.number(),
    }),
  },
);
```

一次性计划默认为当前线程，因此它的运行会继续创建它的对话并在同一个 Slack 线程中进行回复。

### 创建选项

**所有者** `object` *必填*`{ type: "user" }` 选择当前运行的经过身份验证的人员，并且计划以该人员身份运行。可选的 `id` 必须与该人匹配。 `{ type: "agent" }` 选择代理拥有的计划，这些计划作为代理的服务身份运行。

**计划** `string`

用于循环计划的五字段 cron 表达式。请准确给出 `cron` 和 `at` 之一。

**在** `Date | string`

`Date`，或以 `Z` 或 UTC 偏移量结尾的 ISO 8601 时间戳。该计划运行一次。运行时将其四舍五入到下一整分钟。它必须是至少一分钟、最多 365 天的未来。

**时区** `string`（默认：UTC）

`cron` 的 IANA 时区，例如 `America/Los_Angeles`。不要用`at`通过。

**提示** `string`

每次运行都会收到作为用户消息的提示。请准确给出 `prompt` 和 `input` 之一。

**输入** `object | object[]`

每次运行的结构化LangGraph输入。

**新线程** `boolean`

`true` 在新线程上开始每次运行。 `false` 继续当前线程。默认为 `true` 与 `cron` 以及 `false` 与 `at`。

**暂停** `boolean`（默认值：false）

创建计划而不运行它。

**元数据** `object`

JSON 元数据供您自己使用。以`mda_`开头的键被保留。

**钥匙** `string`可选的稳定密钥，用于跨线程识别每个代理和所有者一次的调度。使用相同的键重复创建会抛出`ScheduleExistsError`，除非`ifExists`是`"do_nothing"`。需要 `managed-deepagents` 版本 0.11 或更高版本。

**ifExists** `"raise" | "do_nothing"`（默认值：“raise”）

当具有相同 `key` 的计划已存在时执行的操作。需要`key`。使用`"do_nothing"`，当两个调用都针对同一线程或都启动新线程时，返回现有调度不变，否则抛出`ScheduleExistsError`。需要 `managed-deepagents` 版本 0.11 或更高版本。

### 管理日程

`runtime.schedules` 上的`list`、`get`、`update` 和`delete` 涵盖了计划生命周期的其余部分。当代理应该管理它创建的计划时，将它们公开为工具。具有`list`和`delete`的客服人员可以回答“我有什么提醒？”并根据要求取消一项。使用 `update` 暂停日程安排，而不是在用户稍后想要恢复日程安排时将其删除。

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const owner = { type: "user" } as const;

const page = await runtime.schedules!.list({ owner, limit: 20 });
const item = await runtime.schedules!.get(page.items[0].id, { owner });
await runtime.schedules!.update(item.id, { paused: true }, { owner });
await runtime.schedules!.delete(item.id, { owner });
````update` 接受 `cron`、`at`、`timezone`、`prompt`、`input`、`paused` 和 `metadata`。通道和线程选择在创建时是固定的。 `list` 隐藏过期的一次性计划，除非您通过 `includeExpired: true`，并在您通过 `threadId` 时将服务器端过滤到一个线程（需要 `managed-deepagents` 版本 0.11 或更高版本）。对于代理所有者，`list` 和 `get` 还会返回 `schedules/` 中的计划，您可以在代码中更改这些计划。

### 时间表限制

每个所有者的每个代理最多可以有 20 个运行时计划。暂停的计划计数。过期的一次性时间表和`schedules/`中的时间表不计算在内。超过限制的创建或更新失败并显示 `Schedule limit reached`。

要更改限制，请在部署环境中设置以下变量：

|变量|限制 |
| - | - |
| `MDA_MAX_AGENT_SCHEDULES` |船期表归代理商所有|
| `MDA_MAX_USER_SCHEDULES` |每个用户拥有的时间表 |

> [!注意]
>
> 时间表限制需要`managed-deepagents>=0.9.3`。

## 日程安排疑难解答

* `must export a named schedule declaration`：从`schedules/`中的每个文件导出顶级`schedule`。

* `must define exactly one of prompt or input`：添加 `prompt` 或 `input`，但不能同时添加两者。

* `cron must be a standard 5-field expression`：使用五个 cron 字段，而不是基于秒的 cron 语法。

* `schedule is not static`：用文字或顶级文字常量替换计算值。* `failed to create cron for schedule`：打开LangSmith中的部署URL并确认部署的Agent Server是健康的。

* `schedule '<name>' persistent thread id must be a UUID`：持久调度声明的线程ID不是UUID。早期版本从代理服务器报告`Invalid thread ID: must be a UUID (HTTP 422)`。将其替换为 UUID，或省略 `id`。参见[Choose thread behavior](#choose-thread-behavior)。

* `Schedule limit reached`：所有者已达到运行时间表限制。删除计划或提高限制。参见[Schedule limits](#schedule-limits)。

* **本地开发期间不运行计划**：TypeScript 开发服务器不运行计划。参见[Test schedules locally](#test-schedules-locally)。

## 后续步骤

> [卡][Deploy an agent](/langsmith/javascript/managed-agents-deploy)
>
> 部署并协调日程变更。

> [卡][Persistent Agent template](https://github.com/langchain-samples/Persistent-Agent)
>
> 一个完整的项目，包括每小时的心跳时间表和夜间梦想。

> [卡][CLI reference](/langsmith/javascript/managed-agents-cli)
>
> 查找 `mda deploy` 标志和故障排除。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-schedules.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。