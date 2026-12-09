<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Build adoptable playbooks | https://docs.langchain.com/langsmith/javascript/managed-agents-playbooks -->

# 构建可采用的剧本

将共享技能转化为可采用的循环工作流程，并包含每个用户的首选项、状态和时间表。

团队通常希望一名代理为每个人执行重复性工作，例如早间简报、每周计划或发布监视列表。硬编码一个部署计划迫使每个人采用相同的节奏和过滤器。让每个人从头开始提示意味着工作流程的改进永远不会影响到团队的其他成员。

Playbook 将共享工作流程逻辑与个人配置分开。您将可重复作业定义为共享[skill](/langsmith/javascript/managed-agents-skills)一次。任何人都可以按需运行它，或者按照自己的时间表和时区采用它。当您更新技能并重新部署时，每个采用者都会在下一次运行中获得改进，而不会丢失他们的偏好或状态。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 它是如何工作的

每个采用的剧本都分为三项职责：|件|它住在哪里|目的|
| - | - | - |
| **剧本技巧** | `skills/<name>/SKILL.md`（共享代码）|定义作业的运行方式及其默认节奏。部署时更新。 |
| **设置文件** | `/memories/user/playbooks/<slug>.md` ([user memory](/langsmith/javascript/managed-agents-memory)) |存储一个人的覆盖 (`preferences`) 和运行之间携带的数据 (`state`)。 |
| **个人日程** |用户拥有[runtime schedule](/langsmith/javascript/managed-agents-schedules#create-schedules-at-runtime) |存储剧本为该人运行的时间，标记为 `metadata`。 |

The example below builds a **Watchlist** playbook: a person asks the agent to watch a topic, repo, or release feed, and the agent reports only what changed since its last check, staying silent when nothing is new.

## 编写剧本和生命周期技能

首先定义具体的剧本。任何描述以 `Playbook:` 开头的技能都可以根据请求立即运行或按计划采用：

```markdown skills/watchlist/SKILL.md theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
---
name: watchlist
description: "Playbook: watch a topic, repo, or release feed and report only what changed or needs the person."
---

# Watchlist

Follow the `playbooks` skill to adopt, change, or stop this on a schedule.
Each watch uses its own slug (`watchlist-<slug>`) and settings file.

- **Default schedule**: `0 9,15 * * 1-5` (twice per weekday).
- **Preferences**: `question` (what to watch), `sources` (URLs or searches),
  and `needs_them` (what is worth reporting).
- **State**: `last_pass` (ISO timestamp of the last completed check).

## Each run

1. Check `sources` for updates since `last_pass`.
2. Report only items matching `needs_them`, each with a source link.
3. Update `last_pass` after checking all sources. Do not advance past an
   unreadable source without noting the gap.
4. Send a short DM with what changed, or reply exactly `[quiet]` if nothing is new.
```

添加第二个技能，定义代理如何采用、编辑、停止和运行任何剧本：

```markdown skills/playbooks/SKILL.md expandable theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
---
name: playbooks
description: "How playbooks (skills whose description starts with \"Playbook:\") are adopted on a schedule, changed, stopped, and run with personal settings."
---

# Playbooks

Only adopt, change, or stop playbooks in a DM where `/memories/user/` is
mounted. Running a playbook once on request needs no settings file or schedule.

## Settings file

Store one file per adoption at `/memories/user/playbooks/<slug>.md` with YAML
frontmatter holding `playbook`, `preferences`, and `state`. Keep only personal
overrides and working state here; never copy the skill's steps or defaults.
The schedule is the single record of timing: inspect it with `list_schedules`
rather than copying schedule IDs or crons into memory.

## Lifecycle

- **Adopt** (after explicit confirmation): Write `/memories/user/playbooks/<slug>.md`,
  call `schedule_playbook` with the skill's default cron (or the person's
  choice), their IANA timezone, and the task `"Run the <playbook> playbook with
  /memories/user/playbooks/<slug>.md."` Record adoption under `## Playbooks` in
  `/memories/user/AGENTS.md`.
- **Change**: Edit `preferences` in the settings file. To change timing, cancel
  the schedule and create a new one.
- **Stop**: Cancel the schedule and mark it stopped in `AGENTS.md`. Keep the
  settings file so the person can resume later.
- **Run**: Read the playbook's skill and the settings file, apply `preferences`,
  perform the work, and update `state`.
```

将代理指向`instructions.md`中的两项技能：

```markdown instructions.md theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Playbook agent

Skills whose description starts with `Playbook:` are repeatable workflows.
Run one immediately when asked. When someone wants a playbook on a schedule,
or wants to change or stop one, follow the `playbooks` skill in their DM.
On a scheduled run with nothing new to report, reply exactly `[quiet]`.
```

## 添加日程工具添加 [custom tools](/langsmith/javascript/managed-agents-tools)，用于创建、列出和取消用 playbook slug 标记的用户拥有的计划。通过 `key` 使每个 playbook 采用幂等，`metadata` 让 `list_schedules` 标记每个 playbook 计划，并且隐私检查阻止来自共享通道的个人计划调用：

> [!注意]
>
> 键控时间表和 `SlackChannelAddress` 需要 `managed-deepagents` 版本 0.11 或更高版本以及匹配的 `mda` CLI。

安装工具和模型包：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install langchain zod @langchain/openai
```

```ts tools/playbooks.ts expandable theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "langchain";
import {
  ScheduleExistsError,
  ScheduleNotFoundError,
  type ManagedDeepAgentRuntime,
} from "managed-deepagents";
import { z } from "zod";

const USER = { type: "user" } as const;
const SLUG = /^[a-z0-9][a-z0-9-]*$/;

type ScheduleRuntime = Pick<ManagedDeepAgentRuntime, "thread" | "schedules">;

function isPrivate(runtime: ScheduleRuntime): boolean {
  const origin = runtime.thread?.origin;
  if (!origin) return true;
  const address = origin.channel.address;
  return (
    address?.provider === "slack" && address.conversationId.startsWith("D")
  );
}

export const schedulePlaybook = tool(
  async ({ playbook, task, cron, tz }, runtime) => {
    const managed = runtime as typeof runtime & ScheduleRuntime;
    if (!isPrivate(managed)) {
      return "Adopt playbooks in a private conversation or direct message.";
    }
    if (!SLUG.test(playbook)) {
      return "Use a lowercase playbook slug such as watchlist-releases.";
    }
    try {
      const item = await managed.schedules!.create({
        owner: USER,
        cron,
        timezone: tz,
        newThread: true,
        prompt: task,
        key: `playbook:${playbook}`,
        metadata: { kind: "playbook", playbook },
      });
      return `Scheduled playbook ${playbook} (${item.id}).`;
    } catch (error) {
      if (error instanceof ScheduleExistsError) {
        return `Playbook ${playbook} is already scheduled. Cancel it first to change timing.`;
      }
      throw error;
    }
  },
  {
    name: "schedule_playbook",
    description:
      "Schedule an adopted playbook for the current person on a 5-field cron.",
    schema: z.object({
      playbook: z.string(),
      task: z.string(),
      cron: z.string(),
      tz: z.string().default("UTC"),
    }),
  },
);

export const listSchedules = tool(
  async (_input, runtime) => {
    const managed = runtime as typeof runtime & ScheduleRuntime;
    if (!isPrivate(managed)) {
      return "Personal schedules are private; ask in a private conversation or direct message.";
    }
    const page = await managed.schedules!.list({ owner: USER, limit: 100 });
    const lines = page.items.map((item) => {
      const metadata = item.metadata ?? {};
      const tag =
        metadata.kind === "playbook" ? ` [playbook ${metadata.playbook}]` : "";
      const when = item.cron ?? item.at;
      return `${item.id} ${when}${tag}: ${item.prompt ?? ""}`;
    });
    return lines.join("\n") || "No schedules.";
  },
  {
    name: "list_schedules",
    description: "List the current person's schedules.",
    schema: z.object({}),
  },
);

export const cancelSchedule = tool(
  async ({ scheduleId }, runtime) => {
    const managed = runtime as typeof runtime & ScheduleRuntime;
    try {
      await managed.schedules!.delete(scheduleId, { owner: USER });
    } catch (error) {
      if (error instanceof ScheduleNotFoundError) {
        return `No schedule ${scheduleId} of yours.`;
      }
      throw error;
    }
    return `Cancelled ${scheduleId}.`;
  },
  {
    name: "cancel_schedule",
    description: "Cancel one of the current person's schedules.",
    schema: z.object({ scheduleId: z.string() }),
  },
);
```

## 配置 Slack、用户内存和代理工厂

启用工作状态关闭的[Slack channel](/langsmith/javascript/managed-agents-channels-slack#add-a-slack-channel)（因此`[quiet]`运行保持安静）并在项目根目录声明用户内存：

```ts channels/slack.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { channels } from "managed-deepagents";

export const channel = channels.slack({
  name: "Playbook Agent",
  status: false,
});
```

```ts memory.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { defineMemory, memoryLayer } from "managed-deepagents";

export const memory = defineMemory({ user: memoryLayer() });
```

计划运行不携带实时通道事件，因此默认内存访问会拒绝用户对其进行内存访问。使用 [agent factory](/langsmith/javascript/managed-agents-agent-definition#select-configuration-per-run) 在私人对话及其计划运行上安装用户内存（没有渠道来源的直接对话，或通过 [channel address](/langsmith/javascript/managed-agents-runtime#channel) 进行一对一的 Slack DM）：

```ts agent.ts expandable theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import {
  defineDeepAgent,
  defineMemory,
  memoryLayer,
  type DefineDeepAgentConfig,
  type ManagedServerRuntime,
} from "managed-deepagents";

import {
  cancelSchedule,
  listSchedules,
  schedulePlaybook,
} from "./tools/playbooks";

function isPrivate(runtime: ManagedServerRuntime): boolean {
  if (!runtime.thread) return false;
  const origin = runtime.thread.origin;
  if (!origin) return true;
  const address = origin.channel.address;
  return (
    address?.provider === "slack" && address.conversationId.startsWith("D")
  );
}

export function agent(runtime: ManagedServerRuntime) {
  return defineDeepAgent({
    name: "playbook-agent",
    model: "openai:gpt-6.1-sol",
    tools: [
      { type: "web_search_preview" },
      schedulePlaybook,
      listSchedules,
      cancelSchedule,
    ] as DefineDeepAgentConfig["tools"],
    memory: isPrivate(runtime)
      ? defineMemory({ user: memoryLayer() })
      : undefined,
  });
}
```

## 尝试一下[Deploy the agent](/langsmith/javascript/managed-agents-deploy) 并在 Slack 直接消息中发送消息：“在太平洋时间，每周两次观看 LangChain 发布的重大更改。”确认代理创建 `/memories/user/playbooks/watchlist-langchain-releases.md` 并安排用户拥有的标记为 `[playbook watchlist-langchain-releases]` 的 cron。编辑 `skills/watchlist/SKILL.md`，重新部署，并验证下一次运行使用更新的过程，同时保留保存的首选项和 `last_pass` 状态。

## 扩展模式

* 添加更多共享剧本（例如`skills/morning-brief/SKILL.md`或`skills/weekly-planner/SKILL.md`），其描述以`Playbook:`开头。
* 连接 [MCP servers](/langsmith/javascript/managed-agents-mcp-connectors)，例如日历、Gmail、GitHub 或 Linear，以便 playbook 检查内部工具。
* 将剧本与[Goals](/langsmith/javascript/managed-agents-goal-oriented)和[Dreaming](/langsmith/javascript/managed-agents-dreaming)结合在一个多用户助手中：目标共享一小时的心跳，而采用的剧本则保留自己的时间表。

## 另请参阅

* [Skills](/langsmith/javascript/managed-agents-skills)：作者共享程序按需加载。
* [Memory](/langsmith/javascript/managed-agents-memory)：配置每用户持久内存。
* [Schedules](/langsmith/javascript/managed-agents-schedules)：创建带密钥的用户拥有的运行时计划。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-playbooks.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。