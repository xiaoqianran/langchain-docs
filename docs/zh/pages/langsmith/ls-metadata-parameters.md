<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Metadata parameters reference | https://docs.langchain.com/langsmith/ls-metadata-parameters -->

# 元数据参数参考

当您使用 LangSmith 跟踪 LLM 调用时，您通常需要 [track costs](/langsmith/cost-tracking)，比较模型配置并分析不同提供商的性能。 LangSmith 的本机集成（如 [LangChain](/langsmith/trace-with-langchain) 或 [OpenAI](/langsmith/trace-openai)/[Anthropic](/langsmith/trace-anthropic) 包装器）会自动处理此问题，但自定义模型包装器和自托管模型需要标准化的方式来提供此信息。 LangSmith 为此目的使用 `ls_` 元数据参数。

这些元数据参数（均以 `ls_` 为前缀）允许您通过标准 `metadata` 字段传递模型配置和标识信息。设置后，LangSmith 可以自动计算成本，在 UI 中显示模型信息，并启用 [filtering](/langsmith/filter-traces) 和跨跟踪分析。

使用 `ls_` 元数据参数可以：* **通过识别提供商和模型名称，为自定义或自托管模型启用自动成本跟踪**。
* **跟踪模型配置**，如温度、最大令牌和其他参数以进行实验比较。
* **按提供商或配置设置过滤和分析跟踪**
* **为自定义代理检测自定义轨迹视图渲染**。
* **通过准确记录每次运行使用的模型设置来改进调试**。

## 基本使用示例

最常见的用例是启用自定义模型包装器的成本跟踪。为此，您需要提供两个关键信息：提供商名称 (`ls_provider`) 和型号名称 (`ls_model_name`)。这些一起工作以匹配 LangSmith 的定价数据库。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import traceable

@traceable(
    run_type="llm",
    metadata={
        "ls_provider": "my_provider",
        "ls_model_name": "my_custom_model"
    }
)
def my_custom_llm(prompt: str):
    return call_custom_api(prompt)
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { traceable } from "langsmith/traceable";

const myCustomLlm = traceable(
  async (prompt: string) => {
    return callCustomApi(prompt);
  },
  {
    run_type: "llm",
    metadata: {
      ls_provider: "my_provider",
      ls_model_name: "my_custom_model"
    }
  }
);
```

```java Java theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import com.langchain.smith.tracing.RunType;
import com.langchain.smith.tracing.TraceConfig;
import com.langchain.smith.tracing.Tracing;
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;

Map<String, Object> metadata = new HashMap<>();
metadata.put("ls_provider", "my_provider");
metadata.put("ls_model_name", "my_custom_model");

Function<String, String> myCustomLlm =
    Tracing.traceFunction(
        prompt -> callCustomApi(prompt),
        TraceConfig.builder()
            .runType(RunType.LLM)
            .metadata(metadata)
            .build());
```

```kotlin Kotlin theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import com.langchain.smith.tracing.RunType
import com.langchain.smith.tracing.TraceConfig
import com.langchain.smith.tracing.traceable

val myCustomLlm =
    traceable(
        { prompt: String -> callCustomApi(prompt) },
        TraceConfig.builder()
            .runType(RunType.LLM)
            .metadata(
                mapOf(
                    "ls_provider" to "my_provider",
                    "ls_model_name" to "my_custom_model",
                ),
            )
            .build(),
    )
```

这个最小的设置告诉LangSmith您正在使用什么模型，如果模型存在于定价数据库中或者您有[configured custom pricing](/langsmith/cost-tracking#llm-calls-automatically-track-costs-based-on-token-counts)，则可以自动计算成本。

为了进行更全面的跟踪，您可以包含其他配置参数。这在 [running experiments](/langsmith/evaluation-quickstart) 或比较不同模型设置时特别有用：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
@traceable(
    run_type="llm",
    metadata={
        "ls_provider": "openai",
        "ls_model_name": "gpt-6.1-sol",
        "ls_temperature": 0.7,
        "ls_max_tokens": 4096,
        "ls_stop": ["END"],
        "ls_invocation_params": {
            "top_p": 0.9,
            "frequency_penalty": 0.5
        }
    }
)
def my_configured_llm(messages: list):
    return call_llm(messages)
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const myConfiguredLlm = traceable(
  async (messages: Array<any>) => {
    return callLlm(messages);
  },
  {
    run_type: "llm",
    metadata: {
      ls_provider: "openai",
      ls_model_name: "gpt-6.1-sol",
      ls_temperature: 0.7,
      ls_max_tokens: 4096,
      ls_stop: ["END"],
      ls_invocation_params: {
        top_p: 0.9,
        frequency_penalty: 0.5
      }
    }
  }
);
```

```java Java theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import com.langchain.smith.tracing.RunType;
import com.langchain.smith.tracing.TraceConfig;
import com.langchain.smith.tracing.Tracing;
import java.util.Collections;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.function.Function;

Map<String, Object> metadata = new HashMap<>();
metadata.put("ls_provider", "openai");
metadata.put("ls_model_name", "gpt-6.1-sol");
metadata.put("ls_temperature", 0.7);
metadata.put("ls_max_tokens", 4096);
metadata.put("ls_stop", Collections.singletonList("END"));

Map<String, Object> invocationParams = new HashMap<>();
invocationParams.put("top_p", 0.9);
invocationParams.put("frequency_penalty", 0.5);
metadata.put("ls_invocation_params", invocationParams);

Function<List<Map<String, String>>, String> myConfiguredLlm =
    Tracing.traceFunction(
        messages -> callLlm(messages),
        TraceConfig.builder()
            .runType(RunType.LLM)
            .metadata(metadata)
            .build());
```

```kotlin Kotlin theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
val myConfiguredLlm =
    traceable(
        { messages: List<Map<String, String>> -> callLlm(messages) },
        TraceConfig.builder()
            .runType(RunType.LLM)
            .metadata(
                mapOf(
                    "ls_provider" to "openai",
                    "ls_model_name" to "gpt-6.1-sol",
                    "ls_temperature" to 0.7,
                    "ls_max_tokens" to 4096,
                    "ls_stop" to listOf("END"),
                    "ls_invocation_params" to
                        mapOf(
                            "top_p" to 0.9,
                            "frequency_penalty" to 0.5,
                        ),
                ),
            )
            .build(),
    )
```通过此设置，您可以稍后按温度过滤迹线，比较不同最大令牌设置的运行，或分析哪些配置参数产生最佳结果。除了成本跟踪所需的 `ls_provider` 和 `ls_model_name` 对之外，所有这些参数都是可选的。

## 所有参数

### 用户可配置的参数

|参数|类型 |必填 |描述 |
| - | - | - | - |
| [⟦T31⟧](#ls_provider) | `string` |是\* |用于成本跟踪的 LLM 提供商名称 |
| [⟦T33⟧](#ls_model_name) | `string` |是\* |用于成本跟踪的型号标识符 |
| [⟦T35⟧](#ls_temperature) | `number` |没有 |使用的温度参数|
| [⟦T37⟧](#ls_max_tokens) | `number` |没有 |使用的最大令牌参数 |
| [⟦T39⟧](#ls_stop) | `string[]` |没有 |使用的停止序列 |
| [⟦T41⟧](#ls_invocation_params) | `object` |没有 |附加调用参数 |
| [⟦T43⟧](#ls_agent_type) | `string` |没有 |控制代理运行在轨迹视图中的显示方式：`"root"`、`"subagent"` 或 `"middleware"` |
| [⟦T48⟧](#ls_message_view_exclude) | `boolean` |没有 |从轨迹视图中隐藏运行 |
| [⟦T50⟧](#ls_is_error_interrupt) | `boolean` |没有 |已弃用。当设置为 `true` 时，将错误运行标记为中断。改为发送运行 [⟦T53⟧](#run-status-cancelled-and-interrupted) |

\* `ls_provider` 和 `ls_model_name` 必须一起提供以进行成本跟踪

### 系统生成的参数|参数|类型 |描述 |
| - | - | - |
| [⟦T56⟧](#ls_run_depth) | `integer` |跟踪树中的深度（0=根，1=子等）- 自动计算 |
| [⟦T58⟧](#ls_method) | `string` |使用的跟踪方法（例如“可跟踪”）- 由 SDK 设置 |

### 实验参数

|参数|类型 |描述 |
| - | - | - |
| [⟦T60⟧](#ls_example_) | `any` |前缀为 `ls_example_` 的示例元数据 - 在实验期间添加 |
| [⟦T63⟧](#ls_experiment_id) | `string`（UUID）|唯一的实验标识符 - 在实验期间添加 |

## 参数详细信息

### `ls_provider`

* **类型：** `string`
* **必填：** 是（使用 [⟦T67⟧](#ls_model_name)）

**它的作用：**
标识 LLM 提供者。与`ls_model_name`结合，可通过与[LangSmith's model pricing database](https://smith.langchain.com/settings/workspaces/models)匹配来自动计算成本。

**共同价值观：**

* `"openai"`
* `"anthropic"`
* `"azure"`
* `"bedrock"`
* `"google_vertexai"`
* `"google_genai"`
* `"fireworks"`
* `"mistral"`
* `"groq"`
* 或者，任何自定义字符串

**何时使用：**
当您需要 [automatic cost tracking](/langsmith/cost-tracking) 用于自定义模型包装器或自托管模型时。

**示例：**

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
@traceable(
    run_type="llm",
    metadata={
        "ls_provider": "openai",
        "ls_model_name": "gpt-6.1-sol"
    }
)
def my_llm_call(prompt: str):
    return call_api(prompt)
```

**关系：**

* **需要** [⟦T78⟧](#ls_model_name) 才能进行成本跟踪。
* 使用代币使用数据来计算成本。

### `ls_model_name`

* **类型：** `string`
* **必填：** 是（使用`ls_provider`）**它的作用：**
标识具体型号。结合`ls_provider`，匹配定价数据库，自动计算成本。

**共同价值观：**

* OpenAI: `"gpt-6.1-sol"`, `"gpt-5.4-mini"`
* Anthropic: `"claude-sonnet-5-5"`, `"claude-opus-4-8"`
* 自定义：任何型号标识符

**何时使用：**
当您需要自动识别[cost tracking](/langsmith/cost-tracking)并在[UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-ls-metadata-parameters)中识别型号时。

**示例：**

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
@traceable(
    run_type="llm",
    metadata={
        "ls_provider": "anthropic",
        "ls_model_name": "claude-sonnet-5-5"
    }
)
def my_claude_call(messages: list):
    return call_claude(messages)
```

**关系：**

* **需要** [⟦T87⟧](#ls_provider) 才能进行成本跟踪。
* 使用代币使用数据来计算成本。

### `ls_temperature`

* **类型：** `number`（可为空）
* **必填：** 否

**它的作用：**
记录使用的温度设置。这仅用于跟踪，不影响 LangSmith 行为。

**何时使用：**
当您想要跟踪模型配置以进行实验或调试时。

**示例：**

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
metadata={
    "ls_provider": "openai",
    "ls_model_name": "gpt-6.1-sol",
    "ls_temperature": 0.7
}
```

**关系：**

* 独立；只是为了跟踪。
* 与其他配置参数一起用于实验比较。

### `ls_max_tokens`

* **类型：** `number`（可为空）
* **必填：** 否

**它的作用：**
记录使用的最大令牌设置。这仅用于跟踪，不影响 LangSmith 行为。

**何时使用：**
当您想要跟踪模型配置以进行实验或调试时。

**示例：**

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
metadata={
    "ls_provider": "openai",
    "ls_model_name": "gpt-6.1-sol",
    "ls_max_tokens": 4096
}
```

**关系：*** 独立的;只是为了跟踪。
* 结合实际代币使用情况，可用于成本分析。

### `ls_stop`

* **类型：** `string[]`（可为空）
* **必填：** 否

**它的作用：**
记录使用的停止序列。这仅用于跟踪，不影响 LangSmith 行为。

**何时使用：**
当您想要跟踪模型配置以进行实验或调试时。

**示例：**

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
metadata={
    "ls_provider": "openai",
    "ls_model_name": "gpt-6.1-sol",
    "ls_stop": ["END", "STOP", "\n\n"]
}
```

**关系：**

* 独立；只是为了跟踪。

### `ls_invocation_params`

* **类型：** `object`（任何键值对）
* **必填：** 否

**它的作用：**
存储不适合特定 `ls_` 参数的其他模型参数。可以包括特定于提供商的设置。

**常用参数：**
`top_p`、`frequency_penalty`、`presence_penalty`、`top_k`、`seed` 或任何自定义参数

**何时使用：**
当您需要跟踪标准参数之外的其他配置时。

**示例：**

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
metadata={
    "ls_provider": "openai",
    "ls_model_name": "gpt-6.1-sol",
    "ls_invocation_params": {
        "top_p": 0.9,
        "frequency_penalty": 0.5,
        "presence_penalty": 0.3,
        "seed": 12345
    }
}
```

**关系：**

* 独立；存储任意配置。

### `ls_agent_type`

* **类型：** `"root" | "subagent" | "middleware"`
* **必填：** 否

**它的作用：**
控制来自自定义代理运行的消息如何显示在 [Trajectory view](/langsmith/view-traces#trajectory-view) 中。从最新版本的 LangSmith SDK 跟踪包装器集成会在需要时自动设置此元数据。对于自定义检测，请在代表代理或中间件步骤的运行上设置此键。

**数值：**

* `"root"`：来自此运行的消息出现在主轨迹视图中。
* `"subagent"`：来自此运行的消息出现在与主对话分开的副线程中。
* `"middleware"`：来自此运行的消息在轨迹视图中隐藏。

**何时使用：**
当您构建自定义代理检测并希望轨迹视图区分根代理、子代理和中间件时。

欲了解更多详情，请参阅[Customize the Trajectory view](/langsmith/view-traces#customize-the-trajectory-view)。

**关系：**

* 独立于模型识别和成本跟踪元数据。
* 通过识别运行在代理跟踪中扮演的角色来补充跟踪父子结构。

### `ls_message_view_exclude`

* **类型：** `boolean`（基于存在）
* **必填：** 否

**它的作用：**
隐藏 [Trajectory view](/langsmith/view-traces#trajectory-view) 的运行。排除的运行仍显示在常规跟踪视图、运行资源管理器和指标中。

过滤器检查**是否存在密钥**，而不是真实性。 `{LS_MESSAGE_VIEW_EXCLUDE: False}` 仍然排除运行。完全省略该键以包含运行。**导入常数：**
该密钥从 `langsmith`（Python 和 JS）导出为 `LS_MESSAGE_VIEW_EXCLUDE` 常量，其值为字符串 `"ls_message_view_exclude"`。更喜欢常量以避免拼写错误；文字字符串仍然有效。

**何时使用：**
对于非对话回合的 LLM 子跨度，例如分类调用、嵌入查找、安全过滤器或路由/护栏决策，您仍然希望在 LangSmith 的其他位置可见，但不希望对话记录变得混乱。

**示例：**

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import LS_MESSAGE_VIEW_EXCLUDE, traceable

@traceable(run_type="llm", metadata={LS_MESSAGE_VIEW_EXCLUDE: True})
def classify_intent(query: str) -> str:
    return llm.predict(f"Classify: {query}")
```

有关 Python 和 JS 上下文（`@traceable`、`trace`、`wrap_openai`、`RunnableConfig`、`wrapAISDK`、`RunTree.createChild`）的其他代码示例，请参阅[Exclude runs from the Trajectory view](/langsmith/trajectory-view-integrations#exclude-runs-from-the-trajectory-view)。

**关系：**

* 独立于模型识别和成本跟踪元数据。
* 补充[⟦T119⟧](#ls_agent_type)，它按角色路由消息而不是完全隐藏运行。

### `ls_is_error_interrupt`

> [!警告]
>
> **已弃用。** 保留 `ls_is_error_interrupt` 是为了向后兼容，LangSmith 计划删除它。改为发送 `cancelled` 或 `interrupted` 的显式运行 `status`。参见[Run status: cancelled and interrupted](#run-status-cancelled-and-interrupted)。

* **类型：** `boolean`
* **必填：** 否

**它的作用：**
当在以错误结束的运行中设置为 `true` 时，LangSmith 将运行状态存储为 `interrupted` 而不是 `error`。它对没有错误的运行没有影响。**何时使用：**
只是为了保持现有仪器的工作。该标志无法区分暂停和停止，因此对于新仪器：

* 如果运行是故意停止的，例如用户停止，请发送 `cancelled`。
* 如果运行暂停等待输入，例如人机循环暂停，请发送 `interrupted`。

**示例：**

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
metadata={
    "ls_is_error_interrupt": True
}
```

**关系：**

* 仅影响包含错误的运行。
* 显式的 `cancelled` 或 `interrupted` 状态优先于该标志。
* 独立于模型识别和成本跟踪元数据。

### `ls_run_depth`

* **类型：** `integer`
* **设置者：** LangSmith 后端（自动）
* **不能被覆盖**

**它的作用：**
指示跟踪树中的深度：

* `0` = 根运行（顶层）
* `1` = 直系子代
* `2` = 孙子
* 等

**使用时：**
在跟踪摄取期间自动计算。用于过滤（例如，“仅显示根运行”）和 UI 可视化。

**查询示例：**

```
metadata_key = 'ls_run_depth' AND metadata_value = 0
```

**关系：**

* 由trace父子结构决定。
* 无法手动设置。

### `ls_method`

* **类型：** `string`
* **设置者：** SDK（自动）

**它的作用：**
指示哪个 SDK 方法创建了跟踪（对于 `@traceable` 装饰器，通常为 `"traceable"`）。**使用时：**
由跟踪SDK自动设置。用于调试和分析。

**关系：**

* 由 SDK 根据跟踪的创建方式进行设置。
* 无法手动设置。

### `ls_example_*`

* **类型：** 任何（取决于示例元数据）
* **图案：** `ls_example_{original_key}`
* **设定者：** LangSmith 实验系统（自动）

**它的作用：**
运行 [experiments on datasets](/langsmith/evaluation-quickstart) 时，示例中的元数据会自动添加 `ls_example_` 前缀并添加到跟踪中。

**特殊参数：**

* `ls_example_dataset_split`：数据集分割（例如“训练”、“测试”、“验证”）

**使用时：**
在数据集实验期间。允许按示例特征进行过滤/分组。

**示例：**
如果示例具有元数据`{"category": "technical", "difficulty": "hard"}`，则跟踪得到：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "metadata": {
    "ls_example_category": "technical",
    "ls_example_difficulty": "hard",
    "ls_example_dataset_split": "test"
  }
}
```

**关系：**

* 从示例元数据自动派生。
* 无法在轨迹上手动设置。

### `ls_experiment_id`

* **类型：** `string` (UUID)
* **设定者：** LangSmith 实验系统（自动）

**它的作用：**
实验运行的唯一标识符。

**使用时：**
运行[experiments/evaluations on datasets](/langsmith/evaluation-quickstart)时自动添加。用于对同一实验的所有运行进行分组。

**关系：**

* 运行特定实验的链接。
* 无法手动设置。

## 参数关系### 成本跟踪依赖项

为了让LangSmith自动计算成本，多个参数必须协同工作。这是需要的：

**主要要求：** [⟦T149⟧](#ls_provider) + [⟦T150⟧](#ls_model_name)

* 两者都应存在以进行自动成本计算。
* 如果[⟦T151⟧](#ls_model_name)缺失，系统将回退到检查[⟦T152⟧](#ls_invocation_params)的型号名称。
* [⟦T153⟧](#ls_provider) 必须与 [pricing database](https://smith.langchain.com/settings/workspaces/models) 中的提供商匹配（或使用自定义定价）。

**附加要求：**

* 运行必须有`run_type="llm"`（或者必须启用[arbitrary cost tracking](/langsmith/cost-tracking#other-runs-send-costs)）。
* [Token usage data](/langsmith/log-llm-trace#provide-token-and-cost-information) 必须出现在跟踪中（prompt_tokens、completion_tokens）。
* 型号必须存在于定价数据库中或具有[custom pricing configured](/langsmith/cost-tracking#llm-calls-automatically-track-costs-based-on-token-counts)。

**回退行为：**
如果 [⟦T155⟧](#ls_model_name) 不在元数据中，系统会在放弃成本跟踪之前检查 [⟦T156⟧](#ls_invocation_params) 中是否有像 `"model"` 这样的模型标识符。

### 配置跟踪组

这些参数可帮助您跟踪模型设置，但不会影响LangSmith的核心功能：

**可选，独立工作：** [⟦T158⟧](#ls_temperature)、[⟦T159⟧](#ls_max_tokens)、[⟦T160⟧](#ls_stop)

* 这些用于跟踪/显示。
* 不影响LangSmith行为或成本计算。
* 用于实验比较和调试。

### 运行状态：取消和中断默认情况下，运行以 `success` 或 `error` 结束。生产者还可以在已结束的运行中发送显式顶级`status`，因此LangSmith可以区分两个不是失败的结果：

|状态 |意义|示例|
| - | - | - |
| `cancelled` |跑步是故意结束的并且不会恢复。 |用户停止运行，更新的消息取代它，或者回滚丢弃它。 |
| `interrupted` |运行暂停等待输入，预计会恢复。 |人机交互暂停，或 LangGraph `interrupt()`。 |

未标记为预期的超时、关闭和取消将保留 `error`。 LangSmith 接受 `success`、`error`、`cancelled` 和 `interrupted`（不区分大小写）并忽略任何其他值。客户端发送的状态仅在运行结束后适用；仍在运行的运行保持为`pending`。 `cancelled` 或 `interrupted` 运行不会被计为错误，因此它不会提高错误率 [alerts](/langsmith/alerts) 并且与 [trace filters](/langsmith/filter-traces) 中的 `status:error` 不匹配。> [!注意]
>
> 发送显式 `status` 需要以下版本或更高版本：
>
> * `langsmith` 对于 Python：0.16.3。
> * `langsmith` 对于 JavaScript：0.14.1。
> * `langchain-core`：1.9.1，以及 `langsmith` 0.16.3 或更高版本。
> * `@langchain/core`：1.5.4。
> * `@langchain/langgraph`：1.8.1，将LangGraph中断报告为`interrupted`。
> * 自托管LangSmith：v0.19 或更高版本，用于存储状态。早期版本会忽略它并从错误中获取状态。
>
> 较旧的 LangChain 跟踪器忽略状态并继续报告 `error`。较旧的 `langsmith` SDK 不接受 `RunTree.end` 上的 `status` 参数。在删除已弃用的标志和错误文本匹配之前，LangSmith 仍将运行标记为有错误，并将 `ls_is_error_interrupt: true` 标记为 `interrupted`，并在客户端未发送状态时回退到匹配错误文本中的 `GraphInterrupt`。

发送状态：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith import RunTree

run = RunTree(name="my_run", run_type="chain", inputs={"question": "..."})
run.post()
# The user stopped the run.
run.end(error="Stopped by user", status="cancelled")
# Or: the run is waiting for human input.
# run.end(error="Waiting for approval", status="interrupted")
run.patch()
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { RunTree } from "langsmith";

const run = new RunTree({ name: "my_run", run_type: "chain", inputs: { question: "..." } });
await run.postRun();
// The user stopped the run.
await run.end(undefined, "Stopped by user", undefined, undefined, "cancelled");
// Or: the run is waiting for human input.
// await run.end(undefined, "Waiting for approval", undefined, undefined, "interrupted");
await run.patchRun();
```

当您使用 LangChain 或 LangGraph 时，跟踪器会为您发送状态：

* 由 LangGraph.js `interrupt()` 引发的 `GraphInterrupt` 作为 `interrupted` 发送。
* 要将停靠点标记为 `cancelled`，请使用 `ExpectedCancellation` 标记取消。在 Python 中，将其作为取消消息传递：`task.cancel(msg=ExpectedCancellation("user interrupt"))`。在 JavaScript 中，将其作为中止原因传递：`controller.abort(new ExpectedCancellation("user interrupt"))`。从 `langchain_core.exceptions` (Python) 或 `@langchain/core/errors` (JavaScript) 导入。

对于 [OpenTelemetry](/langsmith/trace-with-opentelemetry)，将 `langsmith.metadata.ls_run_status` span 属性设置为 `cancelled` 或 `interrupted`。### 调用参数特殊情况

`ls_invocation_params`参数具有跟踪字段和后备机制的双重作用：

**[⟦T204⟧](#ls_invocation_params)**;部分独立并具有后备角色：

* 主要存储用于跟踪的任意配置。
* **如果缺少 [⟦T205⟧](#ls_model_name)，可以作为成本跟踪的后备**。
* 当[⟦T206⟧](#ls_model_name)存在时，不会直接影响成本计算。

###系统参数

这些参数由LangSmith自动生成，无法手动设置：

**不能由用户设置：** [⟦T207⟧](#ls_run_depth)、[⟦T208⟧](#ls_method)、[⟦T209⟧](#ls_example_)、[⟦T210⟧](#ls_experiment_id)

* 由系统自动设置。
* 用于过滤、分析和系统跟踪。

## 通过元数据参数过滤跟踪

将 `ls_` 元数据参数添加到跟踪后，您可以使用它们通过 [API](/langsmith/smith-api/run/query-runs) 以编程方式或在 [LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-ls-metadata-parameters) 中以交互方式过滤和搜索跟踪。这使您可以按模型、提供程序、配置设置或跟踪深度缩小跟踪范围。

### 使用 API使用 [⟦T212⟧](https://reference.langchain.com/python/langsmith/client/Client) 类和 `client.runs.query()` 方法根据元数据值查询跟踪。 [Resolve the agent environment](/langsmith/resolve-an-agent)，并将返回的`session_id`传入`project_ids`。除非您通过 `min_start_time`，否则查询会回溯 1 天。 [filter syntax](/langsmith/trace-query-syntax) 支持相等检查、比较和逻辑运算符。有关更多示例，请参阅[Query traces using the SDK](/langsmith/export-traces)。

> [!注意]
>
> 解析代理环境需要最新的 SDK 和LangSmith 版本，并且在 BYOC 数据平面上不可用。有关要求和 BYOC 替代方案，请参阅[Resolve an agent environment](/langsmith/resolve-an-agent)。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import asyncio
from datetime import datetime, timedelta, timezone

from langsmith import Client, agent_address


async def main():
    client = Client()
    # Replace with your agent ID and environment
    project = await client.sessions.resolve(**agent_address("support-agent", "production"))
    since = datetime.now(timezone.utc) - timedelta(days=7)

    async def query(filter: str):
        return [
            run
            async for run in client.runs.query(
                project_ids=[project.session_id], min_start_time=since, filter=filter
            )
        ]

    # Filter runs by provider
    runs = await query('and(eq(metadata_key, "ls_provider"), eq(metadata_value, "openai"))')

    # Filter by specific model
    runs = await query('and(eq(metadata_key, "ls_model_name"), eq(metadata_value, "gpt-6.1-sol"))')

    # Filter root runs only (top-level traces)
    runs = await query('and(eq(metadata_key, "ls_run_depth"), eq(metadata_value, 0))')

    # Filter by temperature threshold
    runs = await query('and(eq(metadata_key, "ls_temperature"), gt(metadata_value, 0.5))')


asyncio.run(main())
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AgentAddress, Client } from "langsmith";

const client = new Client();
// Replace with your agent ID and environment
const project = await client.sessions.resolve(new AgentAddress("support-agent", "production"));
const since = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000).toISOString();

async function query(filter: string) {
  const runs = [];
  for await (const run of client.runs.query({
    project_ids: [project.session_id],
    min_start_time: since,
    filter,
  })) {
    runs.push(run);
  }
  return runs;
}

// Filter runs by provider
const runsByProvider = await query('and(eq(metadata_key, "ls_provider"), eq(metadata_value, "openai"))');

// Filter by specific model
const runsByModel = await query('and(eq(metadata_key, "ls_model_name"), eq(metadata_value, "gpt-6.1-sol"))');

// Filter root runs only (top-level traces)
const rootRuns = await query('and(eq(metadata_key, "ls_run_depth"), eq(metadata_value, 0))');

// Filter by temperature threshold
const highTempRuns = await query('and(eq(metadata_key, "ls_temperature"), gt(metadata_value, 0.5))');
```

这些示例显示了常见的过滤模式：

* **按提供商或型号过滤**以分析特定型号的使用模式或成本
* **按运行深度过滤**，仅获取根跟踪（深度 0）或特定嵌套级别的子运行
* **按配置过滤**以比较不同温度、最大令牌或其他设置的实验

### 使用用户界面

在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-ls-metadata-parameters)中，将过滤器/搜索栏与[filter syntax](/langsmith/trace-query-syntax)一起使用：

```
metadata_key = 'ls_provider' AND metadata_value = 'openai'
metadata_key = 'ls_model_name' AND metadata_value = 'gpt-6.1-sol'
metadata_key = 'ls_run_depth' AND metadata_value = 0
```

## 相关* [Cost tracking guide](/langsmith/cost-tracking)：了解如何在LangSmith中跟踪和分析LLM成本。
* [Log LLM traces](/langsmith/log-llm-trace)：使用适当的令牌跟踪记录 LLM 调用的格式要求。
* [Trace query syntax](/langsmith/trace-query-syntax)：过滤和搜索痕迹的完整参考。
* [Evaluation quickstart](/langsmith/evaluation-quickstart)：在数据集上运行实验以比较模型配置。
* [Add metadata and tags](/langsmith/add-metadata-tags)：向跟踪添加元数据的一般指南。
* [Filter traces (ClickHouse)](/langsmith/filter-traces-in-application)：以编程方式过滤代码中的跟踪。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/ls-metadata-parameters.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。