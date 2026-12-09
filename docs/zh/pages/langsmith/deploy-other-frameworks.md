<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Deploy other frameworks | https://docs.langchain.com/langsmith/deploy-other-frameworks -->

# 部署其他框架

将使用 Claude Agent SDK、Strands、CrewAI、AutoGen 等框架构建的代理部署到LangSmith代理服务器。

本指南介绍了如何将在LangGraph（Claude Agent SDK、Strands、CrewAI、AutoGen 等）之外构建的代理部署到[LangSmith Agent Server](/langsmith/agent-server)，包括跟踪[LangSmith Observability](/langsmith/observability)。它逐步使用[Functional API](/oss/python/langgraph/functional-api)包装这些代理，以便代理服务器可以运行它们。有关功能 API 概念（入口点、任务、检查点和恢复规则），请参阅 [Functional API overview](/oss/python/langgraph/functional-api)。

LangSmith Agent Server 运行任何框架。对于不是基于 Deep Agents、LangChain 或 LangGraph 构建的代理，请使用 [⟦T39⟧](https://pypi.org/project/deployments-wrap-sdk/) 包 (Google ADK) 或 LangGraph 功能 API（Claude Agent SDK、Strands、CrewAI、AutoGen 和其他库）进行部署。

> [!提示]
>
> 对于新构建，请考虑[LangSmith Managed Agents](/langsmith/python/managed-agents-overview)：一种托管开源工具，用于规划、使用工具、委托给子代理并长期工作。或者，为了在使用相同 Deep Agents 线束时获得最大灵活性，请自行使用 [Deep Agents SDK](/oss/python/deepagents/overview#self-host-with-the-sdk) 和主机代理，或运行自定义 [Agent Server](/langsmith/agent-server)。

## 支持的框架本指南中的以下框架包含端到端示例。每个示例从 `agent.py` 导出LangGraph 兼容图，[Agent Server](/langsmith/agent-server) 可以提供服务：

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/claude.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=d3cae2da0f353a45594f57b7f2382aba)

克劳德代理SDK

[Open](#general-deployment-pattern)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/bedrock.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=d6fc326f6c429075add5a742c87d12b1)

股线代理

[Open](#general-deployment-pattern)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/crewai.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=5f262e7fa86dc071770356a652ddee8f)

船员人工智能

[Open](#general-deployment-pattern)

![](https://mintcdn.com/langchain-5e9cc07a/ZPKed1feKJ8F6LVo/images/providers/light/autogen.svg?fit=max\&auto=format\&n=ZPKed1feKJ8F6LVo\&q=85\&s=4000da450d02b72ba1115c3dcdc2fde4)

自动生成器

[Open](#general-deployment-pattern)

> [!注意]
>
> 没有看到您的框架？功能 API 接受任何可调用，因此您可以将以下示例中显示的相同模式应用于任何代理库。用 `@task` 和 `@entrypoint` 包装代理的入口点，然后部署。

## 函数式 API 的工作原理

当功能 API 包装代理的运行到达代理服务器时：

1. 平台使用运行输入和同一线程上先前回合中保存的任何状态（作为 `previous` 参数传递）来调用 `@entrypoint` 修饰的 `agent` 函数。
2. 入口点调用 `@task` 修饰的函数，该函数委托给框架代理（Claude Agent SDK、Strands、CrewAI、AutoGen 或其他库）。
3. 入口点返回`entrypoint.final(value=..., save=...)`。 `value` 是本回合的响应； `save` 是下一回合用作 `previous` 的检查点状态。
4. 代理服务器保留检查点，在支持时流式传输部分输出，并在配置跟踪时记录跟踪。此模式保留框架的执行语义，同时为您提供标准代理服务器功能：持久运行、多线程持久性、流端点和LangSmith可观察性。

## 先决条件

无论采用何种框架，您都需要：

* 用于功能 API 框架的 Python 3.10+（Strands Agents 支持 Python 3.9+）
* [LangSmith API key](/langsmith/create-account-api-key)

## 通用部署模式

对每个框架执行相同的步骤。在每个步骤内的选项卡中选择堆栈，将片段合并到一个模块中（例如 `agent.py`），然后将 `@entrypoint` 修饰的函数导出为名为 `agent` 的模块级变量。 [end-to-end example](#end-to-end-example) 部分显示您可以复制的完整文件。

**1.安装依赖项**

为您的框架安装Python包以及LangGraph和LangSmith。

> [选项卡] Claude Agent SDK
>
> 对于 [Claude Agent SDK](https://docs.claude.com/en/api/agent-sdk/overview)：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pip install "langsmith[claude-agent-sdk]" langgraph "langgraph-cli[inmem]"
> ```
>
> 在您的环境中设置`ANTHROPIC_API_KEY`。对于Anthropic API 密钥，请参阅[Claude console](https://claude.ai/login)。

> [选项卡] 股线代理
>
> 对于 [Strands Agents](https://strandsagents.com/docs/)：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pip install strands-agents strands-agents-tools langgraph "langsmith[strands-agents]" "langgraph-cli[inmem]"
> ```
>
> 如果您使用 Amazon Bedrock 作为模型提供程序，请配置 AWS 凭证。

> [选项卡] CrewAI
>
> 对于[CrewAI](https://docs.crewai.com/)：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pip install crewai langgraph langsmith opentelemetry-instrumentation-crewai opentelemetry-instrumentation-openai "langgraph-cli[inmem]"
> ```
>
> 在您的环境中设置 LLM 提供商凭据（例如，如果您使用 OpenAI 支持的模型，则为 `OPENAI_API_KEY`）。> [选项卡] AutoGen
>
> 对于[AutoGen](https://microsoft.github.io/autogen/)：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> pip install autogen-agentchat autogen-ext langgraph langsmith opentelemetry-instrumentation-openai "langgraph-cli[inmem]"
> ```
>
> 在您的环境中设置 `OPENAI_API_KEY`（或您的模型提供商凭据）。

**2.定义您的代理**

使用您选择的框架构建代理，就像在 LangSmith 之外一样。

> [选项卡] Claude Agent SDK
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from claude_agent_sdk import ClaudeAgentOptions
>
> options = ClaudeAgentOptions(
>     model="claude-sonnet-5-5",
>     system_prompt="You are a helpful assistant.",
> )
> ```

> [选项卡] 股线代理
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from strands import Agent
>
> strands_agent = Agent(
>     system_prompt="You are a helpful assistant.",
>     model="us.anthropic.claude-sonnet-4-20250514-v1:0",
> )
> ```

> [选项卡] CrewAI
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from crewai import Agent as CrewAgent, Crew, Task
>
> researcher = CrewAgent(role="Researcher", goal="Research a topic", backstory="Expert researcher.")
> crew = Crew(
>     agents=[researcher],
>     tasks=[Task(description="{topic}", agent=researcher, expected_output="A short report.")],
> )
> ```

> [选项卡] AutoGen
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from autogen_agentchat.agents import AssistantAgent
> from autogen_ext.models.openai import OpenAIChatCompletionClient
>
> assistant = AssistantAgent(
>     name="assistant",
>     model_client=OpenAIChatCompletionClient(model="gpt-6.1-sol"),
> )
> ```

**3.使用函数式 API 封装**

通过名为 `agent` 的 `@entrypoint` 修饰函数公开您的代理。在内部，使用 `@task` 作为调用框架的工作单元。使用 `entrypoint.final()` 返回响应并在同一线程上跨轮次保存对话历史记录。

> [选项卡] Claude Agent SDK
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import operator
>
> from claude_agent_sdk import ClaudeSDKClient
> from langgraph.func import entrypoint, task
>
> @task
> async def invoke_claude(prompt: str) -> str:
>     async with ClaudeSDKClient(options=options) as client:
>         await client.query(prompt)
>         chunks: list[str] = []
>         async for message in client.receive_response():
>             chunks.append(str(message))
>         return "\n".join(chunks)
>
> @entrypoint()
> async def agent(messages: list[dict], previous: list[dict] | None = None):
>     history = operator.add(previous or [], messages)
>     prompt = history[-1]["content"]
>     response = await invoke_claude(prompt)
>     new_message = {"role": "assistant", "content": response}
>     return entrypoint.final(
>         value=[new_message],
>         save=operator.add(history, [new_message]),
>     )
> ```

> [选项卡] 股线代理
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import operator
>
> from langgraph.func import entrypoint, task
> from strands.types.content import Message
>
> @task
> def invoke_strands(messages: list[Message]):
>     result = strands_agent(messages)
>     return [result.message]
>
> @entrypoint()
> def agent(messages: list[Message], previous: list[Message] | None = None):
>     messages = operator.add(previous or [], messages)
>     response = invoke_strands(messages).result()
>     return entrypoint.final(value=response, save=operator.add(messages, response))
> ```

> [选项卡] CrewAI
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import operator
>
> from langgraph.func import entrypoint, task
>
> @task
> def run_crew(topic: str) -> str:
>     return str(crew.kickoff(inputs={"topic": topic}))
>
> @entrypoint()
> def agent(messages: list[dict], previous: list[dict] | None = None):
>     history = operator.add(previous or [], messages)
>     response = run_crew(history[-1]["content"]).result()
>     new_message = {"role": "assistant", "content": response}
>     return entrypoint.final(value=[new_message], save=operator.add(history, [new_message]))
> ```

> [选项卡] AutoGen
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import operator
>
> from langgraph.func import entrypoint, task
>
> @task
> async def invoke_autogen(prompt: str) -> str:
>     result = await assistant.run(task=prompt)
>     return result.messages[-1].content
>
> @entrypoint()
> async def agent(messages: list[dict], previous: list[dict] | None = None):
>     history = operator.add(previous or [], messages)
>     response = await invoke_autogen(history[-1]["content"])
>     new_message = {"role": "assistant", "content": response}
>     return entrypoint.final(value=[new_message], save=operator.add(history, [new_message]))
> ```

**4.配置跟踪**

将框架的本机跟踪转发到LangSmith。在创建或调用代理之前，在应用程序启动时调用跟踪设置一次。

> [选项卡] Claude Agent SDK
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langsmith.integrations.claude_agent_sdk import configure_claude_agent_sdk
>
> configure_claude_agent_sdk()
> ```
>
> 有关完整设置详细信息，请参阅[Trace Claude Agent SDK applications](/langsmith/trace-claude-agent-sdk)。> [选项卡] 股线代理
>
> 设置您的 [LangSmith API key](/langsmith/create-account-api-key) 和项目名称。如果您使用 Amazon Bedrock，还需配置 AWS 凭证。
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langsmith.integrations.strands_agents import setup_langsmith_telemetry
>
> setup_langsmith_telemetry()
> ```
>
>> [!注意]
>>
>> 如果您是 [self-hosting LangSmith](/langsmith/self-hosted)，请为您的部署配置 OpenTelemetry OTLP 端点和标头。参见[Trace Strands Agents applications](/langsmith/trace-with-strands-agents)。
>
>> [!注意]
>>
>> Strands 的 OTel 跟踪包含同步代码。部署到代理服务器时，您可能需要设置`BG_JOB_ISOLATED_LOOPS=true`。参见[⟦T62⟧](/langsmith/env-var#bg_job_isolated_loops)。
>
> 有关完整设置的详细信息，请参阅[Trace Strands Agents applications](/langsmith/trace-with-strands-agents)。

> [选项卡] CrewAI
>
> 将 LangSmith span 处理器注册到 CrewAI 和 OpenAI 仪器：
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langsmith.integrations.otel import OtelSpanProcessor
> from opentelemetry import trace
> from opentelemetry.instrumentation.crewai import CrewAIInstrumentor
> from opentelemetry.instrumentation.openai import OpenAIInstrumentor
> from opentelemetry.sdk.trace import TracerProvider
>
> current_provider = trace.get_tracer_provider()
> if isinstance(current_provider, TracerProvider):
>     tracer_provider = current_provider
> else:
>     tracer_provider = TracerProvider()
>     trace.set_tracer_provider(tracer_provider)
>
> tracer_provider.add_span_processor(OtelSpanProcessor())
> CrewAIInstrumentor().instrument(tracer_provider=tracer_provider)
> OpenAIInstrumentor().instrument(tracer_provider=tracer_provider)
> ```
>
> 有关完整设置详细信息，请参阅[Trace CrewAI applications](/langsmith/trace-with-crewai)。

> [选项卡] AutoGen
>
> 将 LangSmith span 处理器注册到 OpenAI 仪器：
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from langsmith.integrations.otel import OtelSpanProcessor
> from opentelemetry import trace
> from opentelemetry.instrumentation.openai import OpenAIInstrumentor
> from opentelemetry.sdk.trace import TracerProvider
>
> tracer_provider = TracerProvider()
> tracer_provider.add_span_processor(OtelSpanProcessor())
> trace.set_tracer_provider(tracer_provider)
> OpenAIInstrumentor().instrument()
> ```
>
> 有关完整设置详细信息，请参阅[Trace AutoGen applications](/langsmith/trace-with-autogen)。

## 端到端示例

以下示例将代理定义、功能 API 包装、跟踪设置以及 `agent` 符号的导出结合到单个 `agent.py` 文件中。选择适合您的框架的选项卡。

> [选项卡] Claude Agent SDK
>
> ```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import operator
>
> from claude_agent_sdk import ClaudeAgentOptions, ClaudeSDKClient
> from langgraph.func import entrypoint, task
> from langsmith.integrations.claude_agent_sdk import configure_claude_agent_sdk
>
> configure_claude_agent_sdk()
>
> options = ClaudeAgentOptions(
>     model="claude-sonnet-5-5",
>     system_prompt="You are a helpful assistant.",
> )
>
> @task
> async def invoke_claude(prompt: str) -> str:
>     async with ClaudeSDKClient(options=options) as client:
>         await client.query(prompt)
>         chunks: list[str] = []
>         async for message in client.receive_response():
>             chunks.append(str(message))
>         return "\n".join(chunks)
>
> @entrypoint()
> async def agent(messages: list[dict], previous: list[dict] | None = None):
>     history = operator.add(previous or [], messages)
>     prompt = history[-1]["content"]
>     response = await invoke_claude(prompt)
>     new_message = {"role": "assistant", "content": response}
>     return entrypoint.final(
>         value=[new_message],
>         save=operator.add(history, [new_message]),
>     )
> ```

> [选项卡] 股线代理
>
> ```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import operator
>
> from langgraph.func import entrypoint, task
> from langsmith.integrations.strands_agents import setup_langsmith_telemetry
> from strands import Agent
> from strands.types.content import Message
>
> setup_langsmith_telemetry()
>
> strands_agent = Agent(
>     system_prompt="You are a helpful assistant.",
>     model="us.anthropic.claude-sonnet-4-20250514-v1:0",
> )
>
> @task
> def invoke_strands(messages: list[Message]):
>     result = strands_agent(messages)
>     return [result.message]
>
> @entrypoint()
> def agent(messages: list[Message], previous: list[Message] | None = None):
>     messages = operator.add(previous or [], messages)
>     response = invoke_strands(messages).result()
>     return entrypoint.final(value=response, save=operator.add(messages, response))
> ```

> [选项卡] CrewAI
>
> ```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import operator
>
> from crewai import Agent as CrewAgent, Crew, Task
> from langgraph.func import entrypoint, task
> from langsmith.integrations.otel import OtelSpanProcessor
> from opentelemetry import trace
> from opentelemetry.instrumentation.crewai import CrewAIInstrumentor
> from opentelemetry.instrumentation.openai import OpenAIInstrumentor
> from opentelemetry.sdk.trace import TracerProvider
>
> current_provider = trace.get_tracer_provider()
> if isinstance(current_provider, TracerProvider):
>     tracer_provider = current_provider
> else:
>     tracer_provider = TracerProvider()
>     trace.set_tracer_provider(tracer_provider)
>
> tracer_provider.add_span_processor(OtelSpanProcessor())
> CrewAIInstrumentor().instrument(tracer_provider=tracer_provider)
> OpenAIInstrumentor().instrument(tracer_provider=tracer_provider)
>
> researcher = CrewAgent(role="Researcher", goal="Research a topic", backstory="Expert researcher.")
> crew = Crew(
>     agents=[researcher],
>     tasks=[Task(description="{topic}", agent=researcher, expected_output="A short report.")],
> )
>
> @task
> def run_crew(topic: str) -> str:
>     return str(crew.kickoff(inputs={"topic": topic}))
>
> @entrypoint()
> def agent(messages: list[dict], previous: list[dict] | None = None):
>     history = operator.add(previous or [], messages)
>     response = run_crew(history[-1]["content"]).result()
>     new_message = {"role": "assistant", "content": response}
>     return entrypoint.final(value=[new_message], save=operator.add(history, [new_message]))
> ```

> [选项卡] AutoGen
>
> ```python agent.py theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import operator
>
> from autogen_agentchat.agents import AssistantAgent
> from autogen_ext.models.openai import OpenAIChatCompletionClient
> from langgraph.func import entrypoint, task
> from langsmith.integrations.otel import OtelSpanProcessor
> from opentelemetry import trace
> from opentelemetry.instrumentation.openai import OpenAIInstrumentor
> from opentelemetry.sdk.trace import TracerProvider
>
> tracer_provider = TracerProvider()
> tracer_provider.add_span_processor(OtelSpanProcessor())
> trace.set_tracer_provider(tracer_provider)
> OpenAIInstrumentor().instrument()
>
> assistant = AssistantAgent(
>     name="assistant",
>     model_client=OpenAIChatCompletionClient(model="gpt-6.1-sol"),
> )
>
> @task
> async def invoke_autogen(prompt: str) -> str:
>     result = await assistant.run(task=prompt)
>     return result.messages[-1].content
>
> @entrypoint()
> async def agent(messages: list[dict], previous: list[dict] | None = None):
>     history = operator.add(previous or [], messages)
>     response = await invoke_autogen(history[-1]["content"])
>     new_message = {"role": "assistant", "content": response}
>     return entrypoint.final(value=[new_message], save=operator.add(history, [new_message]))
> ```

对于每个示例，有两点至关重要：1. **在模块范围内将 `@entrypoint` 修饰的函数导出为 `agent`**。代理服务器在提供图形服务时导入此符号。
2. **返回 `entrypoint.final()` 并带有 `save` 参数**，以便对话状态在同一线程上的轮次中保持不变。

## 项目布局

可部署的项目需要这些文件：

```
my-agent/
├── agent.py              # exports the agent graph
├── langgraph.json        # Agent Server config
├── pyproject.toml        # Python dependencies
└── .env                  # Provider credentials and LangSmith variables
```

[⟦T69⟧](/langsmith/application-structure#configuration-file-concepts) 将代理服务器指向导出的符号：

> [选项卡] Claude Agent SDK
>
> ```json langgraph.json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> {
>   "$schema": "https://langgra.ph/schema.json",
>   "dependencies": ["."],
>   "graphs": {
>     "claude_agent": "./agent.py:agent"
>   },
>   "env": ".env"
> }
> ```
>
> ```toml pyproject.toml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> [project]
> name = "my-claude-agent"
> version = "0.0.1"
> requires-python = ">=3.10"
> dependencies = [
>     "langsmith[claude-agent-sdk]>=0.3.0",
>     "langgraph>=0.4.0",
> ]
> ```
>
> ```bash .env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> LANGSMITH_API_KEY=your-langsmith-api-key
> LANGSMITH_TRACING=true
> ANTHROPIC_API_KEY=your-anthropic-api-key
> ```

> [选项卡] 股线代理
>
> ```json langgraph.json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> {
>   "$schema": "https://langgra.ph/schema.json",
>   "dependencies": ["."],
>   "graphs": {
>     "strands_agent": "./agent.py:agent"
>   },
>   "env": ".env"
> }
> ```
>
> ```toml pyproject.toml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> [project]
> name = "my-strands-agent"
> version = "0.0.1"
> requires-python = ">=3.9"
> dependencies = [
>     "strands-agents>=0.1.0",
>     "strands-agents-tools>=0.1.0",
>     "langsmith[strands-agents]>=0.3.0",
>     "langgraph>=0.4.0",
> ]
> ```
>
> ```bash .env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> LANGSMITH_API_KEY=your-langsmith-api-key
> LANGSMITH_TRACING=true
> OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://api.smith.langchain.com/otel/v1/traces
> OTEL_EXPORTER_OTLP_HEADERS=x-api-key=your-langsmith-api-key,Langsmith-Project=<environment-tracer-session-name>
> AWS_REGION=your-aws-region
> AWS_PROFILE=your-aws-profile
> ```
>
> 在 `OTEL_EXPORTER_OTLP_HEADERS` 中，将 `Langsmith-Project` 标头中的 `<environment-tracer-session-name>` 替换为代理环境的 [⟦T73⟧](/langsmith/create-an-agent#use-an-environment-project)。

> [选项卡] CrewAI
>
> ```json langgraph.json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> {
>   "$schema": "https://langgra.ph/schema.json",
>   "dependencies": ["."],
>   "graphs": {
>     "crewai_agent": "./agent.py:agent"
>   },
>   "env": ".env"
> }
> ```
>
> ```toml pyproject.toml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> [project]
> name = "my-crewai-agent"
> version = "0.0.1"
> requires-python = ">=3.10"
> dependencies = [
>     "crewai>=0.100.0",
>     "langgraph>=0.4.0",
>     "langsmith>=0.3.0",
>     "opentelemetry-instrumentation-crewai>=0.1.0",
>     "opentelemetry-instrumentation-openai>=0.1.0",
> ]
> ```
>
> ```bash .env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> LANGSMITH_API_KEY=your-langsmith-api-key
> OPENAI_API_KEY=your-openai-api-key
> ```

> [选项卡] AutoGen
>
> ```json langgraph.json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> {
>   "$schema": "https://langgra.ph/schema.json",
>   "dependencies": ["."],
>   "graphs": {
>     "autogen_agent": "./agent.py:agent"
>   },
>   "env": ".env"
> }
> ```
>
> ```toml pyproject.toml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> [project]
> name = "my-autogen-agent"
> version = "0.0.1"
> requires-python = ">=3.10"
> dependencies = [
>     "autogen-agentchat>=0.4.0",
>     "autogen-ext>=0.4.0",
>     "langgraph>=0.4.0",
>     "langsmith>=0.3.0",
>     "opentelemetry-instrumentation-openai>=0.1.0",
> ]
> ```
>
> ```bash .env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> LANGSMITH_API_KEY=your-langsmith-api-key
> OPENAI_API_KEY=your-openai-api-key
> ```

## 安装依赖项

从您的项目目录：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install -e .
```

## 启用跟踪

使用 [Project layout](#project-layout) 中特定于框架的 `.env` 模板。当在`langgraph.json`中设置`"env": ".env"`时，代理服务器加载此文件。

在该文件中设置您的 LangSmith API 密钥和框架提供商凭据。对于 Claude Agent SDK 和 Strands Agent，还设置 `LANGSMITH_TRACING=true`。对于 CrewAI 和 AutoGen，在 `agent.py` 到 `OtelSpanProcessor()` 以及框架仪器中启用了跟踪，因此仅设置 `LANGSMITH_API_KEY`。LangSmith 跟踪到 [agent environment it is bound to](/langsmith/deploy-to-agent-environment) 的每个部署，因此您无需自己设置跟踪目标。 Strands Agents 通过 OTLP 导出器发送跟踪，因此将 `OTEL_EXPORTER_OTLP_HEADERS` 中的 `Langsmith-Project` 设置为该环境的 `tracer_session_name`。要查找它，请参阅[Configure integrations that require a project name](/langsmith/create-an-agent#use-an-environment-project)。

[Traces](/langsmith/observability) 在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-deploy-other-frameworks) 中显示代理调用、工具调用和 LLM 交互。有关特定于框架的跟踪选项，请参阅[Configure tracing](#configure-tracing)中的链接。

## 本地运行

`langgraph dev` 加载相同的 `.env` 文件，但本地运行并不像部署那样绑定到代理环境。在 shell 中导出 [agent addressing](/langsmith/log-traces-to-agent)，以便本地跟踪进入代理的本地环境。将 `LANGSMITH_AGENT_ID` 和 `LANGSMITH_AGENT_ENVIRONMENT` 保留在 `.env` 之外，因为 `langgraph deploy` 上传该文件以及部署代理环境的变量 [conflict with](/langsmith/log-traces-to-agent#remove-conflicting-destination-settings)：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_AGENT_ID=<your-agent-id>
export LANGSMITH_AGENT_ENVIRONMENT=local
```

如果没有代理变量，Claude Agent SDK、CrewAI 和 AutoGen 的本地跟踪将不会到达代理。 Strands Agents 通过 `.env` 中的 OTLP 标头发送跟踪，因此本地跟踪遵循该 `Langsmith-Project` 值。对于本地 Strands 测试，请将 `Langsmith-Project` 设置为本地环境的 [⟦T93⟧](/langsmith/create-an-agent#use-an-environment-project)。

使用[LangGraph CLI](/langsmith/cli)启动本地代理服务器：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langgraph dev
```

> [!注意]
>
> 如果`langgraph dev`报告缺少`langgraph-api`，请在同一环境中安装`langgraph-cli[inmem]`。这为`http://127.0.0.1:2024`的代理提供服务，并在[LangSmith Studio](/langsmith/studio)开放。使用`curl`发送请求：

> [!注意]
>
> `langgraph dev` 可能在不同的端口上提供服务。检查终端输出中的 URL，并根据需要更新下面的 `curl` 命令。

> [选项卡] Claude Agent SDK、CrewAI、AutoGen
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> # Create a thread
> THREAD=$(curl -s -X POST http://127.0.0.1:2024/threads \
>   -H "Content-Type: application/json" -d '{}' | python -c "import sys, json; print(json.load(sys.stdin)['thread_id'])")
>
> # Run the agent and wait for the final response
> curl -s -X POST "http://127.0.0.1:2024/threads/$THREAD/runs/wait" \
>   -H "Content-Type: application/json" \
>   -d '{
>     "assistant_id": "ASSISTANT_ID",
>     "input": [{"role": "user", "content": "Hello"}]
>   }'
> ```

> [选项卡] 股线代理
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> # Create a thread
> THREAD=$(curl -s -X POST http://127.0.0.1:2024/threads \
>   -H "Content-Type: application/json" -d '{}' | python -c "import sys, json; print(json.load(sys.stdin)['thread_id'])")
>
> # Run the agent and wait for the final response
> curl -s -X POST "http://127.0.0.1:2024/threads/$THREAD/runs/wait" \
>   -H "Content-Type: application/json" \
>   -d '{
>     "assistant_id": "ASSISTANT_ID",
>     "input": [
>       {
>         "role": "user",
>         "content": [
>           {"type": "text", "text": "Hello"}
>         ]
>       }
>     ]
>   }'
> ```
>
>> [!注意]
>>
>> 如果此请求失败并显示 `NoCredentialsError`，请为您的模型提供商配置 AWS 凭证（例如 `AWS_PROFILE` 或 `AWS_ACCESS_KEY_ID` 和 `AWS_SECRET_ACCESS_KEY`）并重新启动 `langgraph dev`。

将 `ASSISTANT_ID` 替换为 `langgraph.json` `graphs` 对象中的图形键。例如，如果您的配置是`"graphs": {"claude_agent": "./agent.py:agent"}`，请使用`claude_agent`；如果您的配置是`"graphs": {"strands_agent": "./agent.py:agent"}`，请使用`strands_agent`。

> [!注意]
>
> 部署前的[Verify that the LangGraph API runs locally](/langsmith/local-dev-testing)。如果`langgraph dev`失败，部署到LangSmith也会失败。

## 部署到LangSmith

代理在本地运行后，使用 `langgraph deploy` 进行部署：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langgraph deploy --name my-agent
```

有关环境配置、部署类型和修订管理，请参阅[Deploy to cloud](/langsmith/deploy-to-cloud)。对于自托管设置，请参阅[Self-hosted deployments](/langsmith/self-hosted)。对于没有控制平面的仅 Docker 托管，请参阅[Deploy standalone](/langsmith/deploy-standalone-server)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/deploy-other-frameworks.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。