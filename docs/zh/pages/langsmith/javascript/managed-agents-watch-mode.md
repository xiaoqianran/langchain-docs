<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Build a Slack watch agent | https://docs.langchain.com/langsmith/javascript/managed-agents-watch-mode -->

# 构建 Slack 手表代理

构建一个跟踪线程或通道的 Slack 代理，默认情况下保持安静，并管理线程范围的签入。

在团队 Slack 频道中，要求每次回复都需要`@mention`，这迫使人们不断地将座席拉回到正在进行的讨论中，同时回复每条消息也会产生噪音。监视模式让 [Slack-connected agent](/langsmith/javascript/managed-agents-channels-slack) 监听线程或频道中的每条消息，并仅在需要添加有用内容时才进行回复，否则保持沉默。

将监视模式与线程范围的签入配对，以便代理可以稍后跟进（例如，在推出后 15 分钟检查部署）并允许线程列表中的任何人或取消待处理的检查。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

![Mock Slack channel #ops-deploys showing Watch Agent staying silent on casual chatter, silently scheduling a 15-minute check-in after a deploy message, and posting a latency check reply in the thread.](https://mintcdn.com/langchain-5e9cc07a/GZ2-k0Jyy-4RHwQC/langsmith/images/managed-agents-watch-mode-light.png?fit=max\&auto=format\&n=GZ2-k0Jyy-4RHwQC\&q=85\&s=19cc6f0d63c930db806ee13d5a2bc8cc)

## 配置 Slack 通道

从具有 [Slack channel](/langsmith/javascript/managed-agents-channels-slack#add-a-slack-channel) 的项目开始并更新其声明：

```ts channels/slack.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { channels } from "managed-deepagents";

export const channel = channels.slack({
  name: "Watch Agent",
  triggerMode: "thread",
  reactions: false,
  status: false,
});
```在 `"thread"` 模式下，一次提及会加入一个通道线程，并且该线程中的每个后续回复都会启动运行。当代理应该读取通道中每条未提及的顶级消息时，请使用`"all"`，请记住每条消息都会启动运行并产生使用。关闭反应和工作状态可以使座席在选择不回复时保持隐形。

## 编写说明

添加到`instructions.md`：

```markdown instructions.md theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Slack watch agent

In a channel, join a thread when mentioned and read every later reply. Answer
direct questions and mentions. For other replies, respond only when you can add
something useful. Otherwise, respond with exactly [quiet].
```

精确的 `[quiet]` 回复什么也没发布。

[Deploy the agent](/langsmith/javascript/managed-agents-deploy) 并邀请它加入频道。在话题中提及客服人员，发送不需要回复的后续信息，并确认其保持沉默，直到有人询问或能够提供帮助。

## 管理线程签入

> [!注意]
>
> 线程过滤的时间表列表需要 `managed-deepagents` 0.11 或更高版本以及匹配的 `mda` CLI。

添加[custom tools](/langsmith/javascript/managed-agents-tools)在当前线程中一次性调度、列出、取消[check-ins](/langsmith/javascript/managed-agents-schedules#create-schedules-at-runtime)。共享通道签入由代理 (`{ type: "agent" }`) 所有，因此该线程中的任何参与者都可以检查或取消它们。将`threadId`传递给`list`来过滤服务器端到当前线程，并在取消之前验证线程ID：

安装工具的依赖项：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install langchain zod
```

```ts tools/watch.ts expandable theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import {
  ScheduleNotFoundError,
  type ManagedDeepAgentRuntime,
} from "managed-deepagents";
import { z } from "zod";

const AGENT = { type: "agent" } as const;

type WatchRuntime = Pick<ManagedDeepAgentRuntime, "thread" | "schedules">;

export const scheduleCheckIn = tool(
  async ({ prompt, minutes }, runtime) => {
    const managed = runtime as typeof runtime & WatchRuntime;
    const origin = managed.thread?.origin;
    if (!origin || origin.channel.provider !== "slack") {
      return "A Slack conversation is required to schedule a check-in.";
    }
    if (minutes < 2 || minutes > 1440) {
      return "Choose a delay between 2 and 1440 minutes.";
    }
    const item = await managed.schedules!.create({
      owner: AGENT,
      at: new Date(Date.now() + minutes * 60_000),
      newThread: false,
      prompt,
    });
    return `Scheduled check-in ${item.id}.`;
  },
  {
    name: "schedule_check_in",
    description:
      "Schedule one check-in in the current conversation, 2 to 1440 minutes from now.",
    schema: z.object({
      prompt: z.string(),
      minutes: z.number().int(),
    }),
  },
);

export const listCheckIns = tool(
  async (_input, runtime) => {
    const managed = runtime as typeof runtime & WatchRuntime;
    const page = await managed.schedules!.list({
      owner: AGENT,
      threadId: managed.thread?.id,
      limit: 100,
    });
    const lines = page.items.map(
      (item) => `${item.id} at ${item.at}: ${item.prompt ?? ""}`,
    );
    return lines.join("\n") || "No pending check-ins in this thread.";
  },
  {
    name: "list_check_ins",
    description: "List pending check-ins for the current thread.",
    schema: z.object({}),
  },
);

export const cancelCheckIn = tool(
  async ({ scheduleId }, runtime) => {
    const managed = runtime as typeof runtime & WatchRuntime;
    let found;
    try {
      found = await managed.schedules!.get(scheduleId, { owner: AGENT });
    } catch (error) {
      if (error instanceof ScheduleNotFoundError) {
        return `No check-in ${scheduleId} in this thread.`;
      }
      throw error;
    }
    if (
      found.thread.mode !== "persistent" ||
      found.thread.id !== managed.thread?.id
    ) {
      return `No check-in ${scheduleId} in this thread.`;
    }
    await managed.schedules!.delete(scheduleId, { owner: AGENT });
    return `Cancelled check-in ${scheduleId}.`;
  },
  {
    name: "cancel_check_in",
    description: "Cancel a pending check-in in the current thread.",
    schema: z.object({ scheduleId: z.string() }),
  },
);
```

注册工具：

```ts agent.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineDeepAgent } from "managed-deepagents";

import {
  cancelCheckIn,
  listCheckIns,
  scheduleCheckIn,
} from "./tools/watch";

export const agent = defineDeepAgent({
  name: "watch-agent",
  model: "openai:gpt-6.1-sol",
  tools: [scheduleCheckIn, listCheckIns, cancelCheckIn],
});
```

添加到`instructions.md`：

```markdown instructions.md theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
When work is ongoing and a later check could help, call schedule_check_in.
Use list_check_ins and cancel_check_in when someone asks what is pending or
when the issue resolves early. When a check-in runs, reply only if there is
something new; otherwise respond with exactly [quiet].
```例如，如果有人说修复即将推出，代理可以安排 15 分钟后签入。签入作为代理运行并查看已传递到该线程的消息。

## 扩展模式

* 在 `channels.slack(...)` 上向 `reactions` 传递回调以选择上下文表情符号，而不会增加延迟。参见[React to the message that starts a run](/langsmith/javascript/managed-agents-channels-slack#react-to-the-message-that-starts-a-run)。

* 通过从 `onEvent` `"message"` 处理程序返回 `null`，在 `"all"` 模式下开始运行之前过滤消息。

* 在一对一的直接消息中传递`owner: { type: "user" }`（从[channel runtime](/langsmith/javascript/managed-agents-runtime#channel)检查`SlackChannelAddress`），以便个人跟进保持私密。

## 另请参阅

* [Slack](/langsmith/javascript/managed-agents-channels-slack)：配置 Slack 触发模式、反应和外观。
* [Schedules](/langsmith/javascript/managed-agents-schedules)：创建和过滤运行时间计划。
* [Instructions](/langsmith/javascript/managed-agents-instructions)：配置代理的行为。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-watch-mode.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。