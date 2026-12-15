<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Trace Deep Agents | https://docs.langchain.com/langsmith/trace-deep-agents -->

# 追踪Deep Agents

[⟦T8⟧](/oss/python/deepagents/overview)是一个构建在LangGraph之上的开源代理框架，专为需要规划、工具使用和子代理委托的复杂、多步骤任务而设计。 Deep Agents 支持原生 LangSmith 跟踪。

本指南向您展示如何为 Deep Agents 启用 LangSmith 跟踪、在 LangSmith UI 中查看跟踪，以及（可选）为更高级的用例自定义跟踪配置。

> [!注意]
>
> [Create an agent](/langsmith/create-an-agent) 在发送跟踪之前一次。使用[agent addressing](/langsmith/log-traces-to-agent)选择其标识符和环境。如果集成需要 `project_name`，请使用所选环境的 [⟦T10⟧](/langsmith/create-an-agent#use-an-environment-project)。

## 安装

在 Python 环境中安装 `deepagents`：

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install deepagents
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add deepagents
```

`deepagents` 要求：

* Python 3.11+。
* 支持工具调用的LLM（例如OpenAI或Anthropic模型）。
* 用于追踪，[LangSmith account and API key](/langsmith/create-account-api-key)（免费注册）。

> [!注意]
>
> 您不需要安装`langsmith` Python 包来跟踪Deep Agents。 `deepagents` 构建于 LangGraph 之上，其中包括本机 LangSmith 跟踪支持。只要设置了 LangSmith 环境变量，就会自动发送跟踪。
>
> 仅当您需要 [programmatic control over tracing](#customize-langsmith-tracing) 时才需要 `langsmith` 包（例如，使用 `tracing_context`、添加自定义元数据或从 Python 查询运行）。

＃＃ 设置将跟踪发送到代理需要`langchain-core>=1.6.11`，它会安装`langsmith>=0.14.9`。

从 **设置** 获取您的 LangSmith API 密钥，然后配置注册的代理标识符和环境：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_API_KEY=<your-langsmith-api-key>
export LANGSMITH_TRACING=true
export LANGSMITH_AGENT_ID="<your-agent-id>"
export LANGSMITH_AGENT_ENVIRONMENT="local"
export ANTHROPIC_API_KEY=<your-anthropic-api-key>
```

下面的示例使用 Anthropic 型号。 `deepagents`已经依赖于`langchain-anthropic`，所以不需要额外安装。

## 创建跟踪

一旦通过环境变量启用跟踪，Deep Agents将自动向LangSmith发出跟踪。例如：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from typing import Any

from deepagents import create_deep_agent


def compute_compound_interest(
    principal: float,
    annual_rate: float,
    years: int,
    compounds_per_year: int,
) -> dict[str, Any]:
    """Compute compound interest and return ending balance and interest earned."""
    r = annual_rate
    n = compounds_per_year
    t = years
    amount = principal * (1 + r / n) ** (n * t)
    interest = amount - principal
    return {
        "principal": principal,
        "annual_rate": annual_rate,
        "years": years,
        "compounds_per_year": n,
        "ending_balance": round(amount, 2),
        "interest_earned": round(interest, 2),
    }


def yearly_balance_schedule(
    principal: float,
    annual_rate: float,
    years: int,
    compounds_per_year: int,
) -> list[dict[str, Any]]:
    """Return a year-by-year balance schedule for the investment."""
    r = annual_rate
    n = compounds_per_year
    schedule: list[dict[str, Any]] = []

    for year in range(1, years + 1):
        amount = principal * (1 + r / n) ** (n * year)
        schedule.append(
            {
                "year": year,
                "ending_balance": round(amount, 2),
                "interest_earned": round(amount - principal, 2),
            }
        )

    return schedule


agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[compute_compound_interest, yearly_balance_schedule],
    system_prompt=(
        "You are a careful assistant. "
        "Use tools for calculations and structured outputs. "
        "Return a concise final answer."
    ),
)

result = agent.invoke(
    {
        "messages": [
            {
                "role": "user",
                "content": (
                    "I have $2,500 invested at 6% annual interest compounded monthly for 5 years.\n"
                    "1) Compute the ending balance and total interest earned.\n"
                    "2) Generate a year-by-year ending balance schedule.\n"
                    "Then summarize the key takeaways in 3 bullets.\n\n"
                    "Use compounds_per_year=12."
                ),
            }
        ]
    }
)

print(result)
```

## 查看痕迹

在[LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-trace-deep-agents)中，选择您的代理，转到**跟踪**，然后选择环境。单击表中的运行以打开侧面板。有关更多信息，请参阅[View traces](/langsmith/view-traces)。

### 详情查看

在侧面板顶部，切换到**详细信息**（或按`D`）以检查运行树。该树具有以下结构：* 代理运行（顶层）代表完整的 Deep Agents 调用。
* LLM 调用，代理分析用户请求并决定使用哪些工具。
* 工具运行：`compute_compound_interest`：
  * 显示工具输入（例如，本金、annual_rate、years 和compounds_per_year）。
  * 显示结构化输出，包括期末余额和赚取的总利息。
* LLM 调用解释计算结果并确定下一步。
* 工具运行：`yearly_balance_schedule`：
  * 显示用于生成计划的输入。
  * 返回期末余额和利息收入的逐年细目。
* 最终 LLM 回复，总结了用户的结果。

嵌套跨度使您可以遵循运行树中的规划、计算步骤和解释。

### 轨迹视图

切换到 **Trajectory**（或按 `T`）以按顺序查看用户消息、模型响应和工具调用的对话。

### 按子代理过滤

在子代理生成的每次运行中，Deep Agents 自动将子代理的 `name` 写入到 `lc_agent_name` 元数据键。使用它可以将所有运行与LangSmith中的特定子代理隔离，这对于调试、监视或比较子代理行为非常有用。

**在LangSmith UI 中过滤：**1. 在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-trace-deep-agents)中，选择您的代理，转到**跟踪**，然后选择环境。
2. 将视图切换到 **Runs** 以查看各个跨度。
3. 单击“**添加过滤器**”并选择“**元数据**”。
4. 将 **Key** 设置为 `lc_agent_name`，将 **Value** 设置为子代理名称，例如 `coordinator`。

![LangSmith Runs view with a metadata filter on lc_agent_name set to coordinator](https://mintcdn.com/langchain-5e9cc07a/t_yuR4Fo_XGdcWGH/langsmith/images/deepagents-lc-agent-name-filter.png?fit=max\&auto=format\&n=t_yuR4Fo_XGdcWGH\&q=85\&s=ffc65c0b9b5292fce5f0589b8f2478ce)

将过滤器保存为命名视图以便快速重用。有关过滤器选项的完整参考，请参阅[Filter traces](/langsmith/filter-traces)。

**使用 SDK 以编程方式过滤：**

[Resolve the agent environment](/langsmith/resolve-an-agent)获取其项目ID，并将其传递给`client.runs.query()`。除非您通过 `min_start_time`，否则查询会回溯 1 天。

> [!注意]
>
> 解析代理环境需要最新的 SDK 和LangSmith 版本，并且在 BYOC 数据平面上不可用。有关要求和 BYOC 替代方案，请参阅[Resolve an agent environment](/langsmith/resolve-an-agent)。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import asyncio
from datetime import datetime, timedelta, timezone

from langsmith import Client, agent_address


async def main():
    client = Client()
    # Replace with your agent ID and environment
    project = await client.sessions.resolve(**agent_address("support-agent", "production"))

    # Fetch all runs produced by a specific subagent
    async for run in client.runs.query(
        project_ids=[project.session_id],
        min_start_time=datetime.now(timezone.utc) - timedelta(days=7),
        filter='and(eq(metadata_key, "lc_agent_name"), eq(metadata_value, "research-agent"))',
        selects=["NAME", "START_TIME", "STATUS"],
    ):
        print(run.name, run.start_time, run.status)


asyncio.run(main())
```

有关完整的过滤器查询语言参考，请参阅[Trace query syntax](/langsmith/trace-query-syntax)。

## 自定义LangSmith追踪

默认情况下，当通过环境变量启用 LangSmith 跟踪时，会自动发出 Deep Agents 跟踪。您可以直接使用 [LangSmith SDK](https://reference.langchain.com/python/langsmith/observability/sdk/) 自定义跟踪，例如将跟踪范围限定到部分代码、附加标签或元数据，或者选择代理和环境。

如果您想执行以下操作，请安装并使用`langsmith`：* 仅跟​​踪特定代理调用。
* 添加自定义标签或元数据以在用户界面中进行过滤。
* 在运行时选择代理环境。

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install langsmith
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add langsmith
```

此示例调用同一深度代理两次：

* 第一次调用是未被跟踪的，因为它在 `tracing_context` 之外运行。
* 第二次调用被跟踪，因为它在`tracing_context(enabled=True, ...)`内部运行。

您可以有选择地仅跟踪工作流程的一部分，而无需使用 `LANGSMITH_TRACING=true` 对整个流程启用全局跟踪：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from typing import Dict, Any, List

import langsmith as ls
from deepagents import create_deep_agent


def compute_compound_interest(
    principal: float,
    annual_rate: float,
    years: int,
    compounds_per_year: int,
) -> Dict[str, Any]:
    """Compute compound interest and return ending balance and interest earned."""
    r = annual_rate
    n = compounds_per_year
    t = years
    amount = principal * (1 + r / n) ** (n * t)
    interest = amount - principal
    return {
        "principal": principal,
        "annual_rate": annual_rate,
        "years": years,
        "compounds_per_year": n,
        "ending_balance": round(amount, 2),
        "interest_earned": round(interest, 2),
    }


def yearly_balance_schedule(
    principal: float,
    annual_rate: float,
    years: int,
    compounds_per_year: int,
) -> List[Dict[str, Any]]:
    """Return a year-by-year balance schedule for the investment."""
    r = annual_rate
    n = compounds_per_year
    schedule: List[Dict[str, Any]] = []

    for year in range(1, years + 1):
        amount = principal * (1 + r / n) ** (n * year)
        schedule.append(
            {
                "year": year,
                "ending_balance": round(amount, 2),
                "interest_earned": round(amount - principal, 2),
            }
        )

    return schedule


agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[compute_compound_interest, yearly_balance_schedule],
    system_prompt=(
        "You are a careful assistant. "
        "Use tools for calculations and structured outputs. "
        "Return a concise final answer."
    ),
)

# ----------------------------
# Untraced invocation
# ----------------------------
agent.invoke(
    {
        "messages": [
            {
                "role": "user",
                "content": (
                    "I have $2,500 invested at 6% annual interest compounded monthly for 5 years. "
                    "Compute the ending balance and total interest earned. "
                    "Use compounds_per_year=12."
                ),
            }
        ]
    }
)

# ----------------------------
# Traced invocation
# ----------------------------
with ls.tracing_context(
    enabled=True,
    tags=["deepagents", "scoped-tracing"],
    metadata={"example": "partial-workflow"},
):
    agent.invoke(
        {
            "messages": [
                {
                    "role": "user",
                    "content": (
                        "I have $2,500 invested at 6% annual interest compounded monthly for 5 years.\n"
                        "1) Compute the ending balance and total interest earned.\n"
                        "2) Generate a year-by-year ending balance schedule.\n"
                        "Then summarize the key takeaways in 3 bullets.\n\n"
                        "Use compounds_per_year=12."
                    ),
                }
            ]
        }
    )
```

`tracing_context` 块启用跟踪，并配置如何在 LangSmith 中记录和组织跟踪：

* `enabled=True` 明确启用块持续时间内的跟踪，即使 `LANGSMITH_TRACING` 未设置或设置为 `false`。
* 如果没有目标覆盖，该块将使用在设置期间配置的代理标识符和环境。
* `tags=[...]` 将标签附加到跟踪的运行。 [Tags](/langsmith/add-metadata-tags)出现在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-trace-deep-agents)中，您可以使用它来过滤和分组轨迹。
* `metadata={...}` 附加任意结构化元数据（例如，环境、实验名称或功能标志）。在这个例子中，代理被调用了两次，但只记录了`tracing_context`内的调用。这演示了如何有选择地跟踪 Deep Agents 工作流的特定部分，而无需启用整个流程的全局跟踪。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/trace-deep-agents.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。