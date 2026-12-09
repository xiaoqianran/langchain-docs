<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Build adoptable playbooks | https://docs.langchain.com/langsmith/python/managed-agents-playbooks -->

# 构建可采用的剧本

将共享技能转化为可采用的循环工作流程，并包含每个用户的首选项、状态和时间表。

团队通常希望一名代理为每个人执行重复性工作，例如早间简报、每周计划或发布监视列表。硬编码一个部署计划迫使每个人采用相同的节奏和过滤器。让每个人从头开始提示意味着工作流程的改进永远不会影响到团队的其他成员。

Playbook 将共享工作流程逻辑与个人配置分开。您将可重复作业定义为共享[skill](/langsmith/python/managed-agents-skills)一次。任何人都可以按需运行它，或者按照自己的时间表和时区采用它。当您更新技能并重新部署时，每个采用者都会在下一次运行中获得改进，而不会丢失他们的偏好或状态。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 它是如何工作的

每个采用的剧本都分为三项职责：|件|它住在哪里|目的|
| - | - | - |
| **剧本技巧** | `skills/<name>/SKILL.md`（共享代码）|定义作业的运行方式及其默认节奏。部署时更新。 |
| **设置文件** | `/memories/user/playbooks/<slug>.md` ([user memory](/langsmith/python/managed-agents-memory)) |存储一个人的覆盖 (`preferences`) 和运行之间携带的数据 (`state`)。 |
| **个人日程** |用户拥有[runtime schedule](/langsmith/python/managed-agents-schedules#create-schedules-at-runtime) |存储剧本为该人运行的时间，标记为 `metadata`。 |

下面的示例构建了一个 **Watchlist** 剧本：一个人要求代理监视主题、存储库或发布源，代理仅报告自上次检查以来发生的更改，在没有新内容时保持沉默。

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

## 添加日程工具添加 [custom tools](/langsmith/python/managed-agents-tools)，用于创建、列出和取消用 playbook slug 标记的用户拥有的计划。通过 `key` 使每个 playbook 采用幂等，`metadata` 让 `list_schedules` 标记每个 playbook 计划，并且隐私检查阻止来自共享通道的个人计划调用：

> [!注意]
>
> 键控时间表和 `SlackChannelAddress` 需要 `managed-deepagents` 版本 0.11 或更高版本以及匹配的 `mda` CLI。

```python tools/playbooks.py expandable theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import re

from langchain.tools import tool
from managed_deepagents import (
    ManagedDeepAgentRuntime,
    ScheduleExistsError,
    ScheduleNotFoundError,
    SlackChannelAddress,
)

USER = {"type": "user"}
_SLUG = re.compile(r"[a-z0-9][a-z0-9-]*")


def _is_private(runtime: ManagedDeepAgentRuntime) -> bool:
    """Allow direct conversations and one-on-one Slack DMs; block shared channels."""
    origin = runtime.thread.origin
    if origin is None:
        return True
    address = origin.channel.address
    return isinstance(address, SlackChannelAddress) and address.conversation_id.startswith("D")


@tool
async def schedule_playbook(
    playbook: str,
    task: str,
    cron: str,
    runtime: ManagedDeepAgentRuntime,
    tz: str = "UTC",
) -> str:
    """Schedule an adopted playbook for the current person on a 5-field cron."""
    if not _is_private(runtime):
        return "Adopt playbooks in a private conversation or direct message."
    if not _SLUG.fullmatch(playbook):
        return "Use a lowercase playbook slug such as watchlist-releases."
    try:
        item = await runtime.schedules.create(
            owner=USER,
            cron=cron,
            timezone=tz,
            new_thread=True,
            prompt=task,
            key=f"playbook:{playbook}",
            metadata={"kind": "playbook", "playbook": playbook},
        )
    except ScheduleExistsError:
        return f"Playbook {playbook} is already scheduled. Cancel it first to change timing."
    return f"Scheduled playbook {playbook} ({item['id']})."


@tool
async def list_schedules(runtime: ManagedDeepAgentRuntime) -> str:
    """List the current person's schedules."""
    if not _is_private(runtime):
        return "Personal schedules are private; ask in a private conversation or direct message."
    page = await runtime.schedules.list(owner=USER, limit=100)
    lines = []
    for item in page["items"]:
        metadata = item.get("metadata") or {}
        tag = (
            f" [playbook {metadata.get('playbook')}]"
            if metadata.get("kind") == "playbook"
            else ""
        )
        when = item.get("cron") or item.get("at")
        lines.append(f"{item['id']} {when}{tag}: {item.get('prompt', '')}")
    return "\n".join(lines) or "No schedules."


@tool
async def cancel_schedule(
    schedule_id: str, runtime: ManagedDeepAgentRuntime
) -> str:
    """Cancel one of the current person's schedules."""
    try:
        await runtime.schedules.delete(schedule_id, owner=USER)
    except ScheduleNotFoundError:
        return f"No schedule {schedule_id} of yours."
    return f"Cancelled {schedule_id}."
```

## 配置 Slack、用户内存和代理工厂

启用工作状态关闭的[Slack channel](/langsmith/python/managed-agents-channels-slack#add-a-slack-channel)（因此`[quiet]`运行保持安静）并在项目根目录声明用户内存：

```python channels/slack.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from managed_deepagents import channels

channel = channels.slack(
    name="Playbook Agent",
    status=False,
)
```

```python memory.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from managed_deepagents import MemoryLayer, define_memory

memory = define_memory(user=MemoryLayer())
```

计划运行不携带实时通道事件，因此默认内存访问会拒绝用户对其进行内存访问。使用 [agent factory](/langsmith/python/managed-agents-agent-definition#select-configuration-per-run) 在私人对话及其计划运行上安装用户内存（没有渠道来源的直接对话，或通过 [channel address](/langsmith/python/managed-agents-runtime#channel) 进行一对一的 Slack DM）：

安装模型提供程序包（工厂定义不会自动安装提供程序包）：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add langchain-openai
```

```python agent.py expandable theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from managed_deepagents import (
    ManagedServerRuntime,
    MemoryLayer,
    SlackChannelAddress,
    define_deep_agent,
    define_memory,
)

from tools.playbooks import cancel_schedule, list_schedules, schedule_playbook


def is_private(runtime: ManagedServerRuntime) -> bool:
    if runtime.thread is None:
        return False
    origin = runtime.thread.origin
    if origin is None:
        return True
    address = origin.channel.address
    return isinstance(address, SlackChannelAddress) and address.conversation_id.startswith("D")


def agent(runtime: ManagedServerRuntime):
    extra = (
        {"memory": define_memory(user=MemoryLayer())}
        if is_private(runtime)
        else {}
    )
    return define_deep_agent(
        name="playbook-agent",
        model="openai:gpt-6.1-sol",
        tools=[
            {"type": "web_search"},
            schedule_playbook,
            list_schedules,
            cancel_schedule,
        ],
        **extra,
    )
```

## 尝试一下[Deploy the agent](/langsmith/python/managed-agents-deploy) 并在 Slack 直接消息中发送消息：“在太平洋时间，每周两次观看 LangChain 发布的重大更改。”确认代理创建 `/memories/user/playbooks/watchlist-langchain-releases.md` 并安排用户拥有的标记为 `[playbook watchlist-langchain-releases]` 的 cron。编辑 `skills/watchlist/SKILL.md`，重新部署，并验证下一次运行使用更新的过程，同时保留保存的首选项和 `last_pass` 状态。

## 扩展模式

* 添加更多共享剧本（例如`skills/morning-brief/SKILL.md`或`skills/weekly-planner/SKILL.md`），其描述以`Playbook:`开头。
* 连接 [MCP servers](/langsmith/python/managed-agents-mcp-connectors)，例如日历、Gmail、GitHub 或 Linear，以便 playbook 检查内部工具。
* 将剧本与[Goals](/langsmith/python/managed-agents-goal-oriented)和[Dreaming](/langsmith/python/managed-agents-dreaming)结合在一个多用户助手中：目标共享一小时的心跳，而采用的剧本则保留自己的时间表。

## 另请参阅

* [Skills](/langsmith/python/managed-agents-skills)：作者共享程序按需加载。
* [Memory](/langsmith/python/managed-agents-memory)：配置每用户持久内存。
* [Schedules](/langsmith/python/managed-agents-schedules)：创建带密钥的用户拥有的运行时计划。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-playbooks.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。