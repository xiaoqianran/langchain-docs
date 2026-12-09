<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Run a per-user heartbeat | https://docs.langchain.com/langsmith/python/managed-agents-heartbeats -->

# 运行每个用户的心跳

每个人都有规律地起床，检查未完成的工作，并保持沉默，除非需要采取行动。

永远在线的助理通常需要按固定的节奏醒来，让每个人检查未完成的工作、检查连接的工具或表面障碍物。不要为每项任务创建单独的时间表，而是为每个人提供一个共享的定期签到。

心跳会以固定的时间间隔在后台运行（具有自己的记忆和工具连接），并且保持沉默，除非有值得向他们发送消息的信息。每个人第一次向代理发送消息时都会自动获得自己的心跳。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 它是如何工作的|件|它住在哪里|目的|
| - | - | - |
| **心跳中间件** | `middleware/heartbeat.{py,ts}` |自动确保每个人在他们的第一个 Slack DM 上都有一个重复的时间表。 |
| **DM 范围内的工厂** | `agent.{py,ts}` |在实时 Slack DM 上安装 [user memory](/langsmith/python/managed-agents-memory) 并通过 `SlackChannelAddress` 安排 DM 运行。 |
| **默认提示安静** | `instructions.md` 或 [skill](/langsmith/python/managed-agents-skills) |定义每个刻度检查的内容并保持静默运行以发布到 Slack。 |

## 为每个用户提供一个心跳

添加[middleware](/langsmith/python/managed-agents-middleware)，确保每个人的 Slack 直接消息上每小时有一个用户拥有的心跳。将 `key` 与 `"do_nothing"` 一起传递使得计划创建幂等：

> [!注意]
>
> 此示例需要 `managed-deepagents` 版本 0.11 或更高版本以及匹配的 `mda` CLI。

```python middleware/heartbeat.py expandable theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents.middleware import AgentMiddleware, AgentState
from langgraph.runtime import Runtime
from managed_deepagents import ManagedRuntime, SlackChannelAddress

HEARTBEAT_PROMPT = (
    "Hourly heartbeat: inspect pending work in /memories/user/ and check "
    "connected tools for changes. Report meaningful progress, completion, or "
    "a blocker. Otherwise reply exactly [quiet]."
)


class HeartbeatMiddleware(AgentMiddleware):
    def __init__(self, prompt: str = HEARTBEAT_PROMPT, cron: str = "0 * * * *") -> None:
        super().__init__()
        self.prompt = prompt
        self.cron = cron

    async def abefore_agent(
        self, state: AgentState, runtime: Runtime
    ) -> None:
        if not isinstance(runtime, ManagedRuntime):
            return None
        principal = runtime.server_info.principal if runtime.server_info else None
        origin = runtime.thread.origin
        address = origin.channel.address if origin else None
        event = origin.channel.event if origin else None
        if (
            principal is None
            or principal.kind != "person"
            or not isinstance(address, SlackChannelAddress)
            or not address.conversation_id.startswith("D")
            or event is None
            or event["type"] != "message"
        ):
            return None
        await runtime.schedules.create(
            owner={"type": "user"},
            cron=self.cron,
            timezone="UTC",
            new_thread=True,
            prompt=self.prompt,
            key="heartbeat",
            if_exists="do_nothing",
        )
        return None
```

检查 `event["type"] == "message"` 会跳过计划的运行并中断恢复。检查 `conversation_id` 以 `"D"` 开头会跳过共享频道和群组直接消息。

每个刻度都是一个模型运行，因此每小时的心跳会增加每个发送直接消息的人每天运行 24 次，即使在安静的情况下也是如此。降低 cron 频率或推迟创建，直到用户选择减少使用。

## 配置 Slack、用户内存和代理工厂启用工作状态关闭的[Slack channel](/langsmith/python/managed-agents-channels-slack#add-a-slack-channel)（因此`[quiet]`刻度保持不可见）并在项目根目录声明用户内存：

```python channels/slack.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from managed_deepagents import channels

channel = channels.slack(
    name="Heartbeat Agent",
    status=False,
)
```

```python memory.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from managed_deepagents import MemoryLayer, define_memory

memory = define_memory(user=MemoryLayer())
```

计划运行不携带实时 Slack 事件，因此默认内存访问会拒绝用户对其进行内存访问。当线程的 [channel address](/langsmith/python/managed-agents-runtime#channel) 是 Slack 直接消息（包括计划运行）时，使用 [agent factory](/langsmith/python/managed-agents-agent-definition#select-configuration-per-run) 挂载用户内存：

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

from middleware.heartbeat import HeartbeatMiddleware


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
        name="heartbeat-agent",
        model="openai:gpt-6.1-sol",
        middleware=[HeartbeatMiddleware()],
        **extra,
    )
```

在 Slack 直接消息之外省略 `memory` 会保留默认访问规则：共享通道保持被拒绝状态，并且经过验证的 Studio 会话仍会挂载用户内存以进行本地测试。

在 `instructions.md` 中添加默认安静指导：

```markdown instructions.md theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Heartbeat agent

Middleware manages one recurring personal heartbeat. On each heartbeat tick,
post a short DM only when there is meaningful progress, a completion, or a
blocker needing the person. Otherwise reply exactly `[quiet]`.
```

准确的 `[quiet]` 回复不会向 Slack 发布任何内容。

## 尝试一下

[Deploy the agent](/langsmith/python/managed-agents-deploy) 并在 Slack 中向其发送直接消息。确认中间件创建了一个属于您的 `heartbeat` 计划，并验证安静滴答不向 Slack 发布任何内容。

## 扩展模式* 将此心跳与 [Goals](/langsmith/python/managed-agents-goal-oriented) 配对，以便每个刻度检查 `/memories/user/goals/` 并自动推进多轮工作。
* 添加限速主动文件（`/memories/user/proactivity.md`），让心跳进行罕见的主动报价，上限为 24 小时，沉默后有 7 天的退避。
* 从一个共享的每用户计划中间件提供 `heartbeat` 和 [Dreaming](/langsmith/python/managed-agents-dreaming)。

## 另请参阅

* [Goals](/langsmith/python/managed-agents-goal-oriented)：使用心跳强制执行多轮目标文件。
* [Dreaming](/langsmith/python/managed-agents-dreaming)：将每用户计划与隔夜内存整合配对。
* [Schedules](/langsmith/python/managed-agents-schedules)：配置键控幂等运行时计划。
* [Middleware](/langsmith/python/managed-agents-middleware)：向代理添加自定义生命周期挂钩。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-heartbeats.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。