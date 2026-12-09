<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Work toward a goal over time | https://docs.langchain.com/langsmith/python/managed-agents-goal-oriented -->

# 随着时间的推移朝着一个目标努力

将多轮目标存储在用户内存中，并通过共享的每用户心跳强制执行后续操作。

有些请求无法一次性完成：签署合同、等待拉取请求审查或协调会议时间。就像 Claude Code `/goal` 或 Muse Goals 一样，面向目标的代理会随着时间的推移跟踪结果，并仅在某些情况发生变化或需要输入时向人员发送消息。

您无需在代理定义中对目标进行硬编码。相反，每当有人询问需要跟进的结果时，代理就会在 [user memory](/langsmith/python/managed-agents-memory) 中创建并更新一个 markdown 文件，并且重复的 [heartbeat](/langsmith/python/managed-agents-heartbeats) 会强制执行进度。在所有活动目标之间共享一个每用户心跳可以避免遇到 [schedule limits](/langsmith/python/managed-agents-schedules#schedule-limits) 并将目标状态保留在一个目录中。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 它是如何工作的|件|它住在哪里|目的|
| - | - | - |
| **目标文件** | `/memories/user/goals/<slug>.md` |由代理在运行时动态创建和更新；存储每个目标的状态、期望的结果、当前状态、下一步和可选的`next_check`。 |
| **目标技巧** | `skills/goals/SKILL.md` |定义目标架构、心跳检查过程、默认安静回复和批准规则。 |
| **执行循环** | [Heartbeats](/langsmith/python/managed-agents-heartbeats) |每人每小时共享一次心跳，唤醒代理来检查活动目标文件并推进它们。 |

## 添加目标技能和说明

将目标文件架构和检查循环放入 [skill](/langsmith/python/managed-agents-skills) 中，以便规则仅在处理目标或心跳期间加载：

```markdown skills/goals/SKILL.md expandable theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
---
name: goals
description: "Track multi-turn outcomes in /memories/user/goals/ and advance them during hourly heartbeats."
---

# Goals

A goal has a concrete finish line, such as getting a meeting booked, getting a
review approved, or waiting for a release. For recurring work without an end
state (such as a weekly summary), use a dedicated schedule or playbook instead.

## Records

When a person asks for an outcome that needs follow-through, create one file per
goal at `/memories/user/goals/<slug>.md` with frontmatter fields `status`
(`active`, `paused`, `completed`, `abandoned`), `created`, `updated`, and
optional `next_check` (ISO 8601 timestamp with UTC offset). Include sections for
`Desired outcome`, `Context`, `Current state`, `Next step`, and
`Last heartbeat`. Keep a short pointer to this directory in
`/memories/user/AGENTS.md` rather than duplicating the list.

## Each heartbeat

1. List `/memories/user/goals/`. If empty or missing, reply `[quiet]`.
2. Read `active` goals whose `next_check` is absent or in the past. Skip
   `paused`, `completed`, and `abandoned` goals.
3. Verify current state with your tools. Do not assume progress.
4. Advance work only within existing authorization. Ask before sending
   messages, booking, or taking irreversible actions, even if the goal file
   mentions them.
5. Update `Current state`, `Next step`, `Last heartbeat`, and `updated`. Mark
   verified outcomes `completed` and revise `next_check` when waiting.
6. Send a short DM for meaningful progress, completion, or a blocker. Do not
   repeat a question already waiting on the person. Otherwise reply `[quiet]`.
```

保持`instructions.md`简短而直接：

```markdown instructions.md theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Goal agent

Finish every request in the current turn when possible. For an outcome that
needs follow-through, follow the `goals` skill and record it in
`/memories/user/goals/<slug>.md`. In a shared channel, personal memory is
unavailable: ask the person to continue in a DM to track a goal.

A recurring heartbeat checks active goals automatically. Never create a polling
schedule per goal. Pause or complete a goal in its file instead of cancelling
the heartbeat. On a heartbeat with nothing to report, reply exactly `[quiet]`.
```

## 立即执行目标

使用 [Heartbeats](/langsmith/python/managed-agents-heartbeats) 模式（`channels/slack`、`memory` 和 `middleware/heartbeat`）按每个人的重复计划唤醒代理。将以目标为中心的提示传递到心跳中间件中，并将代理工厂与您的工具连接起来：

> [!注意]
>
> 此示例需要 `managed-deepagents` 版本 0.11 或更高版本以及匹配的 `mda` CLI。

```python agent.py expandable theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from managed_deepagents import (
    ManagedServerRuntime,
    MemoryLayer,
    SlackChannelAddress,
    define_deep_agent,
    define_memory,
)

from middleware.heartbeat import HeartbeatMiddleware

GOALS_HEARTBEAT_PROMPT = (
    "Hourly heartbeat: follow the goals skill. Check active goals in "
    "/memories/user/goals/, advance work within existing approvals, and update "
    "each file. Report meaningful progress, completion, or a blocker. "
    "Otherwise reply exactly [quiet]."
)


def is_slack_dm(runtime: ManagedServerRuntime) -> bool:
    origin = runtime.thread.origin if runtime.thread else None
    address = origin.channel.address if origin else None
    return isinstance(address, SlackChannelAddress) and address.conversation_id.startswith("D")


def agent(runtime: ManagedServerRuntime):
    extra = (
        {"memory": define_memory(user=MemoryLayer())}
        if is_slack_dm(runtime)
        else {}
    )
    return define_deep_agent(
        name="goal-agent",
        model="openai:gpt-6.1-sol",
        tools=[{"type": "web_search"}],
        middleware=[HeartbeatMiddleware(prompt=GOALS_HEARTBEAT_PROMPT)],
        **extra,
    )
```

请参阅 [Heartbeats](/langsmith/python/managed-agents-heartbeats) 了解完整的 `middleware/heartbeat`、`channels/slack` 和 `memory` 设置，以及每小时报价的使用注意事项。

## 尝试一下[Deploy the agent](/langsmith/python/managed-agents-deploy) 并在 Slack 中向其发送直接消息，例如“告诉我 LangChain 何时发布其下一个版本。”代理会立即检查，如果版本尚未发布，则在`/memories/user/goals/`下保存目标文件，并配置您每小时的心跳。在安静的时间，心跳会更新`Last heartbeat`，并且不会发布任何内容。版本发布后，它会标记目标`completed`并发送直接消息。

## 扩展模式

* 连接[MCP servers](/langsmith/python/managed-agents-mcp-connectors)，例如 GitHub、Linear 或日历，以便心跳检查实时状态并起草后续步骤。
* 调整 [heartbeat](/langsmith/python/managed-agents-heartbeats) 节奏或推迟心跳创建，直到写入第一个目标文件以限制空闲运行。
* 将目标与 [Playbooks](/langsmith/python/managed-agents-playbooks) 配对，以实现没有终点线的重复工作流程。

## 另请参阅

* [Heartbeats](/langsmith/python/managed-agents-heartbeats)：提供幂等的每用户执行循环。
* [Memory](/langsmith/python/managed-agents-memory)：配置用户内存和每次运行访问。
* [Skills](/langsmith/python/managed-agents-skills)：在`instructions.md`之外封装可重复的程序。
* [Watch mode](/langsmith/python/managed-agents-watch-mode)：在共享 Slack 线程中安排一次性签入。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-goal-oriented.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。