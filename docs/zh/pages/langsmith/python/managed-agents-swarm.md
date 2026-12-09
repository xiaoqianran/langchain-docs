<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Coordinate work with a swarm | https://docs.langchain.com/langsmith/python/managed-agents-swarm -->

# 与集群协调工作

使用内置的通用异步子代理、专用工作人员和对话分支分散并行工作。

在一个线程中运行多部分调查、研究请求或复杂任务的速度很慢，并且会用原始细节和死胡同填充单个上下文窗口。集群将独立的工作流委托给并行的[async subagents](/langsmith/python/managed-agents-subagents#async-subagents)，因此每个工作人员都在自己的上下文窗口中运行，而主导代理则不断与用户交谈。

每个部署的代理都包含一个内置的`general-purpose`异步子代理，它继承了领导者的模型、工具和技能。您可以使用零子代理设置来展开动态并行工作，然后在需要专用角色、新的审阅者或对话的分叉副本时添加自定义异步子代理。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 从内置的通用子代理开始

`mda dev` 或部署提供服务的每个代理都会自动包含一个异步 [⟦T6⟧](/oss/python/deepagents/subagents#the-general-purpose-subagent) 子代理。您不需要声明 `subagents` 来运行并行集群：> [!注意]
>
> 此 Python 示例需要 `managed-deepagents>=0.10.4` 和匹配的 `mda` CLI。

```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from managed_deepagents import define_deep_agent

agent = define_deep_agent(
    name="swarm-agent",
    model="openai:gpt-6.1-sol",
)
```

`general-purpose` 继承了领导者的模型、工具、MCP 服务器和技能。它适合任何数量或形状取决于请求的独立任务：每个受影响的服务、每个假设、每个存储库或每个开放问题需要一名工作人员。

指示 `instructions.md` 中的领导在请求闯入独立工作流时主动委托给 `general-purpose`：

```markdown instructions.md theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Parallel delegation

Whenever a request splits into independent workstreams (such as multiple
questions, repositories, services, or research angles), launch parallel
`general-purpose` tasks in the same turn with `start_async_task` so you can
keep talking while they run. Use `task` instead when you need every result
before replying.

Each `general-purpose` task starts in a clean context window and does not see
this conversation. Include the scope, relevant facts, constraints, and expected
output in every description. When tasks report back, synthesize their findings
into one clear answer.
```

每个任务都在自己的线程中运行，共享潜在客户的沙箱，并在完成时自动通知潜在客户。

## 添加专门的和分叉的异步子代理

当您需要可重用的提示、新鲜的检查或完整的对话历史记录时，可以在 `general-purpose` 旁边添加自定义异步子代理。一个常见的划分是首席计划员、并行工作人员和独立法官（参见 Cursor 的[Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents)）：|角色 |子代理 |模式|责任|
| - | - | - | - |
| **规划师（领导）** |首席代理|主线|拥有范围，将工作分解为不重叠的任务，并综合结果 |
| **工人** |内置`general-purpose`或`worker` |隔离|并行执行有界任务，无需与其他工作人员协调 |
| **法官** | `judge` |隔离|以新的眼光评估已完成的产出，并决定是否需要另一个周期 |
| **叉子** | `clone` | `mode: "fork"` |运行依赖于迄今为止完整对话历史记录的后台工作 |

```python agent.py expandable theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from managed_deepagents import define_deep_agent

agent = define_deep_agent(
    name="swarm-agent",
    model="openai:gpt-6.1-sol",
    subagents=[
        {
            "name": "worker",
            "description": "Executes one bounded, self-contained task in depth.",
            "system_prompt": "Complete the assigned task thoroughly. Verify claims against primary sources and cite evidence.",
            "async": True,
        },
        {
            "name": "judge",
            "description": "Evaluates a draft, root-cause report, or completed cycle with fresh eyes.",
            "system_prompt": "Check whether the work meets its goal. List gaps, unsupported claims, or whether another cycle is needed.",
            "async": True,
        },
        {
            "name": "clone",
            "description": "A copy of the lead that starts with this conversation.",
            "system_prompt": "Continue the requested work using the conversation context.",
            "async": True,
            "mode": "fork",
        },
    ],
)
```

更新`instructions.md`，以便领导计划不重叠的任务，并在完成之前运行新的判断周期：

```markdown instructions.md theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Planner and workers

Break large or multi-part requests into non-overlapping tasks and launch
parallel `worker` or `general-purpose` tasks in the same turn with
`start_async_task`. Include all required context, scope, and expected output
in each description.

Use `clone` when background work depends heavily on what has already been said
in this conversation. After workers finish, pass the combined output to `judge`
with fresh eyes to verify completion or identify what needs another cycle.
```

## 尝试一下

使用 `mda dev` 或 [deploy it](/langsmith/python/managed-agents-deploy) 运行代理。向其提供多部分请求，例如调查跨服务的事件或比较多个存储库。确认领导者轮流展开并行异步任务，在运行时保持响应，并在报告回来后综合他们的发现。

## 扩展模式* 添加只读 [tools](/langsmith/python/managed-agents-tools) 或 [MCP servers](/langsmith/python/managed-agents-mcp-connectors)，以便工作人员提取实时日志、提交和问题；每个子代理的范围 `mcp` 用于限制凭证。
* 添加[Slack channel](/langsmith/python/managed-agents-channels-slack)，以便队友可以在线程中开始调查并在后台任务运行时继续聊天。
* 将更快或更便宜的 `model` 分配给大批量 `worker` 任务，同时保持更强大的模型领先和 `judge`。

## 另请参阅

* [Subagents](/langsmith/python/managed-agents-subagents)：配置委派、`mode: "fork"` 和每个子代理 MCP 服务器。
* [Async subagents](/oss/python/deepagents/async-subagents)：管理后台任务生命周期。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-swarm.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。