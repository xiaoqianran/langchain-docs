<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Model access policies | https://docs.langchain.com/langsmith/llm-gateway-model-access-policies -->

# 模型访问策略

控制哪些模型提供者和模型可通过 LLM 网关访问。

> [!注意]
>
> LLM 网关位于[beta](/langsmith/release-stages)。

模型访问策略定义通过[LLM Gateway](/langsmith/llm-gateway)允许哪些提供者和模型。 The gateway blocks requests for providers or models the policy does not include, returning a `403` response with a body that names the blocking policy:

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{"type":"error","error":{"message":"request blocked by gateway policies: <POLICY_NAME>"}}
```

When the client and the model use different API formats, such as a Chat Completions request for an Anthropic model, the gateway returns the error in the client's format. OpenAI 格式的客户端接收`error` 对象，其中`type` 设置为`permission_error`。

如果没有适用的策略，则所有提供商和模型均可用。

## 政策维度

模型访问策略的范围仅限于一个主题层：

|范围 |适用于 |
| - | - |
| **组织** |组织中的所有用户和工作区 |
| **用户组** |用户组成员|
| **工作区** |工作区中的所有用户|
| **用户** |单个用户|
| **API 密钥** |单个 API 密钥 |

### 策略覆盖策略覆盖允许您向更具体的主题授予与更广泛的默认权限不同的访问权限。一种常见的情况是向组织其他部门无法使用的高级模型提供一个 API 密钥访问权限。

当请求与多个层的策略匹配时，仅适用最具体的层，按照 API 密钥、用户、工作区、用户组、组织的顺序。更具体的政策完全取代了更广泛的政策。例如，如果组织策略允许 OpenAI 和 Anthropic，并且 API 密钥策略仅允许 OpenAI 和 Gemini，则使用该密钥的请求只能访问 OpenAI 和 Gemini。

如果多个策略在同一层匹配，则模型必须获得所有策略的允许才能访问。对于多个用户组中的调用者，除非匹配的工作区、用户或 API 密钥策略替换组层，否则匹配的组允许列表会交叉。该错误仅指定拒绝模型的策略。

## 允许的提供商和型号

模型访问策略列出一个或多个提供者，每个提供者都有一种访问模式：* **所有型号**：允许提供商提供的每种型号。
* **选定的型号**：仅允许您指定的型号。至少需要一种型号。

在**选定型号**下，网关还会阻止无法读取型号的请求，例如没有 `model` 字段的请求、`model` 不是字符串或`model` 字段发送两次。

### 允许保存模型配置

除非策略列出 **模型配置** 提供程序，否则将阻止调用已保存的 [model configuration](/langsmith/llm-gateway-model-configurations) 作为 `custom/<name>` 的请求或回退到 1 的路由。该提供程序使用相同的两种访问模式，但 **Selected** 采用完全匹配的配置名称，而不是模型 ID。名称在调用 API 密钥的工作区中解析，因此组织级策略上的一个条目适用于每个工作区自己的配置。

### 检查路由模型

当请求与 [model route](/langsmith/llm-gateway-fallbacks) 匹配时，网关会根据模型访问策略检查其调用的每个模型：* **请求的模型**：网关在调用任何模型之前会检查请求中的模型 ID。如果策略阻止它，请求将失败并显示 `403` 并且不会运行回退。
* **模型别名**：网关本身不检查`alias/<name>` ID。模型访问策略没有别名条目。
* **路由模型**：网关调用每个回退或加权模型时都会对其进行检查。提供程序模型需要其在策略中的提供程序，并且保存的模型配置需要 **模型配置** 提供程序。阻塞模型将 `403` 返回到路线，仅当 `403` 是路线的 [fallback triggers](/langsmith/llm-gateway-fallbacks#chain-components) 之一时，该路线才会转到下一个模型。否则，客户端会收到`403`。

## 创建模型访问策略

> [!警告]
>
> 创建和管理策略需要 `organization:gateway:manage` 权限。组织管理员和组织操作员默认拥有它。有关每个组织角色可以执行的操作，请参阅[Organization roles](/langsmith/rbac#organization-roles)。选择用户组也需要`organization:user-groups:read`；有关可用性和设置，请参阅[User Groups](/langsmith/user-groups)。1. 转至 **LLM Gateway** 并选择 **模型访问** 选项卡。
2. 单击 **+ 模型访问**。
3. 在**适用于**下，选择政策适用的范围和主题。
4. 在**允许的提供商和模式**下，打开每个提供商以允许并选择其访问模式。默认情况下，提供商处于关闭状态，因此您离开的任何提供商都会被阻止。
5. 单击**创建模型访问**。

政策立即生效。

## 另请参阅

* [Run a request in the Simulator](/langsmith/llm-gateway-first-request#run-a-request-in-the-simulator)：通过请求策略阻止的模型来测试策略。
* [Spend policies](/langsmith/llm-gateway-spend-policies)：设置 LLM 使用的成本上限。
* [Rate limit policies](/langsmith/llm-gateway-rate-limit-policies)：限制请求或令牌吞吐量。
* [Header-based policies](/langsmith/llm-gateway-header-policies)：将策略范围缩小到携带特定自定义请求标头值的请求。
* [Data policies](/langsmith/llm-gateway-data-policy)：添加数据保护策略。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-model-access-policies.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。