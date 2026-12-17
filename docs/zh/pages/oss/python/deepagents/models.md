<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Models | https://docs.langchain.com/oss/python/deepagents/models -->

# 型号

配置Deep Agents的模型提供者和参数

Deep Agents 可与任何支持 [tool calling](/oss/python/langchain/models#tool-calling) 的 [LangChain chat model](/oss/python/langchain/models) 配合使用。

## 支持的型号

以 `provider:model` 格式指定模型（例如，`google_genai:gemini-4-hydrogen`、`openai:gpt-5.4` 或 `anthropic:claude-sonnet-4-6`）。提供程序前缀选择 LangChain 集成，冒号后面的所有内容都会作为模型标识符传递给该提供程序。有关有效的提供程序字符串，请参阅 [⟦T12⟧](https://reference.langchain.com/python/langchain/chat_models/base/init_chat_model) 的 `model_provider` 参数。对于特定于提供商的配置，请参阅[chat model integrations](/oss/python/integrations/chat)。

模型标识符必须与提供者期望的格式匹配。一些提供商使用简单的名称，例如 `gpt-6.1-sol`；其他使用命名空间 ID 或部署路径，例如 `zai-org/GLM-5.2`，因此完整的 Deep Agents 字符串将是 `baseten:zai-org/GLM-5.2`。检查提供商的模型目录或集成文档以获取当前标识符。

### 建议型号

这些模型在测试基本代理操作的[Deep Agents eval suite](https://github.com/langchain-ai/deepagents/tree/main/libs/evals#readme)上表现良好。通过这些评估是必要的，但不足以在更长、更复杂的任务中表现出色。

|供应商|型号|
| - | - |
| [Google](/oss/python/integrations/providers/google) | `gemini-3.1-pro-preview`、`gemini-4-hydrogen` |
| [OpenAI](/oss/python/integrations/providers/openai) | `gpt-5.5`、`gpt-5.4` |
| [Anthropic](/oss/python/integrations/providers/anthropic) | `claude-opus-4-8`、`claude-opus-4-7`、`claude-opus-4-6` |
|自由重量 | `GLM-5.2`、`Kimi-K2.7 Code`、`MiniMax-M3` |开放重量模型可通过 [Baseten](/oss/python/integrations/providers/baseten)、[Fireworks](/oss/python/integrations/chat/fireworks)、[OpenRouter](/oss/python/integrations/providers/openrouter)、[Ollama](/oss/python/integrations/providers/ollama) 和 [Vercel AI Gateway](/oss/python/integrations/providers/vercel-ai-gateway) 等提供商获得。

### 模型评估

[Deep Agents eval suite](https://github.com/langchain-ai/deepagents/tree/main/libs/evals#readme)测试热门型号：

|型号|总体 |文件操作 |检索|工具使用|内存|对话 |总结|
| :- | -: | -: | -: | -: | -: | -: | -: |
| google_genai:gemini-3.6-flash | [82%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535)** | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535)** | **[90%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535)** | [54%](https://github.com/langchain-ai/deepagents/actions/runs/25290479270) | [38%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | [80%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) |
|打开：gpt-5.4 | [18%](https://github.com/langchain-ai/deepagents/actions/runs/24906955930) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/24172638583)** | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/24172638583)** | [18%](https://github.com/langchain-ai/deepagents/actions/runs/24906955930) | [51%](https://github.com/langchain-ai/deepagents/actions/runs/24172638583) | [38%](https://github.com/langchain-ai/deepagents/actions/runs/24425363630) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/24172638583)** |
|打开：gpt-5.5 | [80%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | [92%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535)** | [84%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | [64%](https://github.com/langchain-ai/deepagents/actions/runs/25345307822) | **[52%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535)** | [80%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) |
|人类：claude-opus-4-6 | [26%](https://github.com/langchain-ai/deepagents/actions/runs/24906955930) | [92%](https://github.com/langchain-ai/deepagents/actions/runs/24172638583) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/24172638583)** | [26%](https://github.com/langchain-ai/deepagents/actions/runs/24906955930) | **[69%](https://github.com/langchain-ai/deepagents/actions/runs/24172638583)** | [22%](https://github.com/langchain-ai/deepagents/actions/runs/24363491527) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/24172638583)** |
|人类：claude-opus-4-7 | [80%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535)** | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535)** | [82%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | — | [48%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535)** |
|基础：moonshotai/Kimi-K2.6 | [79%](https://github.com/langchain-ai/deepagents/actions/runs/25475600906) | [92%](https://github.com/langchain-ai/deepagents/actions/runs/25475600906) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25475600906)** | [84%](https://github.com/langchain-ai/deepagents/actions/runs/25475600906) | — | [43%](https://github.com/langchain-ai/deepagents/actions/runs/25475600906) | [60%](https://github.com/langchain-ai/deepagents/actions/runs/25475600906) |
|基础：zai-org/GLM-5 | [77%](https://github.com/langchain-ai/deepagents/actions/runs/25403850424) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25403850424)** | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25403850424)** | [89%](https://github.com/langchain-ai/deepagents/actions/runs/25403850424) | [44%](https://github.com/langchain-ai/deepagents/actions/runs/23872647281) | [24%](https://github.com/langchain-ai/deepagents/actions/runs/25403850424) | [60%](https://github.com/langchain-ai/deepagents/actions/runs/25403850424) |
|烟花：帐户/烟花/模型/glm-5p1 | [81%](https://github.com/langchain-ai/deepagents/actions/runs/25461031650) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25461031650)** | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25461031650)** | [87%](https://github.com/langchain-ai/deepagents/actions/runs/25461031650) | — | [33%](https://github.com/langchain-ai/deepagents/actions/runs/25461031650) | [80%](https://github.com/langchain-ai/deepagents/actions/runs/25461031650) |
|烟花：帐户/烟花/模型/minimax-m2p7 | [79%](https://github.com/langchain-ai/deepagents/actions/runs/25403894412) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25403894412)** | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25403894412)** | [85%](https://github.com/langchain-ai/deepagents/actions/runs/25403894412) | — | [43%](https://github.com/langchain-ai/deepagents/actions/runs/25403894412) | [60%](https://github.com/langchain-ai/deepagents/actions/runs/25403894412) || ollama:minimax-m2.7:云 | [73%](https://github.com/langchain-ai/deepagents/actions/runs/24106499785) | [92%](https://github.com/langchain-ai/deepagents/actions/runs/24106499785) | [90%](https://github.com/langchain-ai/deepagents/actions/runs/24106499785) | [82%](https://github.com/langchain-ai/deepagents/actions/runs/24106499785) | [38%](https://github.com/langchain-ai/deepagents/actions/runs/23872647281) | [29%](https://github.com/langchain-ai/deepagents/actions/runs/24106499785) | [60%](https://github.com/langchain-ai/deepagents/actions/runs/24106499785) |
| openrouter：deepseek/deepseek-v4-flash | [81%](https://github.com/langchain-ai/deepagents/actions/runs/25677815395) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25677815395)** | [80%](https://github.com/langchain-ai/deepagents/actions/runs/25677815395) | **[90%](https://github.com/langchain-ai/deepagents/actions/runs/25677815395)** | — | [33%](https://github.com/langchain-ai/deepagents/actions/runs/25677815395) | [80%](https://github.com/langchain-ai/deepagents/actions/runs/25677815395) |
| openrouter：minimax/minimax-m2.7 | [80%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | [92%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535)** | [89%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | — | [43%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) | [60%](https://github.com/langchain-ai/deepagents/actions/runs/25455998535) |
|开放路由器：z-ai/glm-5.1 | **[89%](https://github.com/langchain-ai/deepagents/actions/runs/25387853856)** | [92%](https://github.com/langchain-ai/deepagents/actions/runs/25234719085) | **[100%](https://github.com/langchain-ai/deepagents/actions/runs/25234686782)** | [89%](https://github.com/langchain-ai/deepagents/actions/runs/25387853856) | — | [33%](https://github.com/langchain-ai/deepagents/actions/runs/25225620506) | [80%](https://github.com/langchain-ai/deepagents/actions/runs/25235579950) |

欲了解更多信息，请参阅[Eval runs](https://github.com/langchain-ai/deepagents/actions/workflows/evals.yml)。

要了解 Deep Agents 与相同型号的其他安全带的比较，请参阅 [Benchmarks](/oss/python/deepagents/benchmarks)。

## 配置模型参数

以 `provider:model` 格式将模型字符串传递给 [⟦T26⟧](https://reference.langchain.com/python/deepagents/graph/create_deep_agent)，或传递已配置的模型实例以实现完全控制。在底层，模型字符串通过 [⟦T28⟧](https://reference.langchain.com/python/langchain/chat_models/base/init_chat_model) 解析。

要配置特定于模型的参数，请使用[⟦T29⟧](https://reference.langchain.com/python/langchain/chat_models/base/init_chat_model)或直接实例化提供者模型类：

```python init_chat_model theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.chat_models import init_chat_model
from deepagents import create_deep_agent

model = init_chat_model(
    model="google_genai:gemini-4-hydrogen",
    thinking_level="medium",  # [!code highlight]
)
agent = create_deep_agent(model=model)
```

```python Provider package theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_google_genai import ChatGoogleGenerativeAI
from deepagents import create_deep_agent

model = ChatGoogleGenerativeAI(
    model="gemini-3.1-pro-preview",
    thinking_level="medium",  # [!code highlight]
)
agent = create_deep_agent(model=model)
```

> [!注意]
>
> 可用参数因提供商而异。请参阅 [chat model integrations](/oss/python/integrations/chat) 页面了解特定于提供商的配置选项。

### 提供商简介

[⟦T30⟧](/oss/python/deepagents/profiles#provider-profiles) 封装了在创建深度代理时提供 `provider:model` 字符串时应用的初始化参数。当您传递带有 [⟦T32⟧](https://reference.langchain.com/python/langchain/chat_models/base/init_chat_model) 的预配置模型时，它不适用。

您可以在两个级别上注册，并且两者可以共存：* **提供商级别**：像 `"openai"` 这样的裸提供商密钥适用于 `openai` 提供商的每个模型。
* **模型级别**：像 `"openai:gpt-5.4"` 这样的 `provider:model` 键仅适用于该特定模型，并合并在任何匹配的提供商级别配置文件之上。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from deepagents import ProviderProfile, register_provider_profile

# Provider-wide default: every openai model gets temperature=0.
register_provider_profile(
    "openai",
    ProviderProfile(init_kwargs={"temperature": 0}),
)

# Model-level override: gpt-6.1-sol additionally gets a specific reasoning effort.
# Inherits temperature=0 from the provider-level profile above.
register_provider_profile(
    "openai:gpt-6.1-sol",
    ProviderProfile(init_kwargs={"reasoning_effort": "medium"}),
)
```

有关完整字段列表、合并语义和插件打包，请参阅[Profiles](/oss/python/deepagents/profiles)。

> [!提示]
>
> 为了塑造模型构建后*代理*的行为方式，请使用[harness profile](/oss/python/deepagents/profiles#harness-profiles)。

### OpenAI 和响应 API

当您传递 `openai:...` 字符串作为模型时，Deep Agents 应用内置 OpenAI [provider profile](/oss/python/deepagents/profiles#provider-profiles)，这会设置 `use_responses_api=True`。然后，代理默认调用 [Responses API](/oss/python/integrations/chat/openai#responses-api) 而不是聊天完成。该路径支持OpenAI会话状态及相关功能；有关当前 API 选项，请参阅 [OpenAI provider](/oss/python/integrations/providers/openai) 和 [chat model](/oss/python/integrations/chat/openai) 文档。

> [!注意]
>
> 内置 OpenAI 提供商配置文件仅适用于模型字符串。要设置诸如`use_responses_api`、`store`或`include`之类的kwargs，请使用[⟦T42⟧](https://reference.langchain.com/python/langchain/chat_models/base/init_chat_model)构建模型实例并将其传递给[⟦T43⟧](https://reference.langchain.com/python/deepagents/graph/create_deep_agent)，或者通过[provider profile](/oss/python/deepagents/profiles#provider-profiles)`init_kwargs`对它们进行分层。

要使用 [Chat Completions](https://platform.openai.com/docs/guides/responses-vs-chat-completions) 而不是 Responses API，请使用 `use_responses_api=False` 传递预初始化模型：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.chat_models import init_chat_model
from deepagents import create_deep_agent

model = init_chat_model("openai:gpt-6.1-sol", use_responses_api=False)
agent = create_deep_agent(model=model)
```要保留 Responses API 但禁用数据保留 (`store=False`)，同时仍接收加密推理输出，请设置 `include`，以便推理作为加密内容返回：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.chat_models import init_chat_model
from deepagents import create_deep_agent

model = init_chat_model(
    "openai:gpt-6.1-sol",
    use_responses_api=True,
    store=False,
    include=["reasoning.encrypted_content"],
)
agent = create_deep_agent(model=model)
```

### OpenAI 兼容端点

Deep Agents 中间件按照结构化`content_blocks` (`[{"type": "text", "text": "..."}]`) 的方式将指令附加到系统提示符中。 OpenAI 的 [Chat Completions API](https://platform.openai.com/docs/api-reference/chat/create#chat_create-messages) 接受 `system` 消息的文本内容部分数组，并且 [⟦T51⟧](https://reference.langchain.com/python/langchain-openai/chat_models/base/ChatOpenAI) 按原样转发它们。

某些 OpenAI 兼容代理和推理服务器仅接受 `system` 消息 `content` 的纯字符串。针对这些端点，数组格式的系统消息无法验证或静默删除系统提示。

要在每次请求之前将 `system` 和 `developer` 消息内容扁平化为单个字符串，请子类 `ChatOpenAI` 并使用 `use_responses_api=False` 覆盖 `_get_request_payload`：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from typing import Any

from deepagents import create_deep_agent
from langchain_core.language_models import LanguageModelInput
from langchain_openai import ChatOpenAI


class FlatSystemChatOpenAI(ChatOpenAI):
    def _get_request_payload(
        self,
        input_: LanguageModelInput,
        *,
        stop: list[str] | None = None,
        **kwargs: Any,
    ) -> dict[str, Any]:
        payload = super()._get_request_payload(input_, stop=stop, **kwargs)
        for message in payload.get("messages", []):
            if message.get("role") in ("system", "developer") and isinstance(
                message.get("content"), list
            ):
                message["content"] = "".join(
                    block["text"]
                    for block in message["content"]
                    if isinstance(block, dict) and block.get("type") == "text"
                )
        return payload


model = FlatSystemChatOpenAI(
    base_url="https://your-proxy.example.com/v1",
    api_key="your-api-key",
    model="my-model",
    use_responses_api=False,
)
agent = create_deep_agent(model=model)
```

`_get_request_payload` 中的扁平化涵盖了 [⟦T60⟧](https://reference.langchain.com/python/deepagents/middleware/skills/SkillsMiddleware) 和 [⟦T61⟧](https://reference.langchain.com/python/deepagents/middleware/memory/MemoryMiddleware) 附加的部分。这些中间件层在 [Deep Agents stack](/oss/python/deepagents/customization#deep-agents-stack) 中用户提供的 `middleware` 之后运行。有关一般代理设置，请参阅[OpenAI-compatible endpoints](/oss/python/concepts/providers-and-models#openai-compatible-endpoints)。

## 在运行时选择模型

如果您的应用程序允许用户选择模型（例如使用 UI 中的下拉菜单），请使用 [middleware](/oss/python/langchain/middleware) 在运行时交换模型，而无需重建代理。通过 [runtime context](/oss/python/langchain/models#dynamic-model-selection) 传递用户的模型选择，然后使用 `wrap_model_call` 中间件使用 [⟦T64⟧](https://reference.langchain.com/python/langchain/agents/middleware/types/wrap_model_call) 装饰器在每次调用时覆盖模型：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from dataclasses import dataclass
from typing import Callable

from langchain.agents.middleware import ModelRequest, ModelResponse, wrap_model_call
from langchain.chat_models import init_chat_model
from deepagents import create_deep_agent


@dataclass
class Context:
    model: str


@wrap_model_call
def configurable_model(
    request: ModelRequest,
    handler: Callable[[ModelRequest], ModelResponse],
) -> ModelResponse:
    model_name = request.runtime.context.model
    model = init_chat_model(model_name)
    return handler(request.override(model=model))


agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    middleware=[configurable_model],
    context_schema=Context,
)

# Invoke with the user's model selection
result = agent.invoke(
    {"messages": [{"role": "user", "content": "Hello!"}]},
    context=Context(model="openai:gpt-6.1-sol"),
)
```

> [卡][View example trace](https://smith.langchain.com/public/0fb135cc-2bf4-4065-833b-a99a2cfa3bb2/r)
>
> 为此示例打开公共 LangSmith 运行。

> [!提示]
>
> 有关更多动态模型模式（例如基于对话复杂性或成本优化的路由），请参阅LangChain 代理指南中的[Dynamic model](/oss/python/langchain/models#dynamic-model-selection)。

## 了解更多

* [Models in LangChain](/oss/python/langchain/models)：聊天模型功能包括工具调用、结构化输出和多模态

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/deepagents/models.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。