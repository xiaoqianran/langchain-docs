<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Model access policies | https://docs.langchain.com/langsmith/llm-gateway-model-access-policies -->

# 模型访问策略

控制哪些模型提供者和模型可通过 LLM 网关访问。

> [!注意]
>
> LLM 网关位于[beta](/langsmith/release-stages)。

模型访问策略定义通过[LLM Gateway](/langsmith/llm-gateway)允许哪些提供者和模型。网关会阻止对策略不包含的提供者或模型的请求，并返回 `403` 响应，其中包含指定阻止策略的正文：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{"type":"error","error":{"message":"request blocked by gateway policies: <POLICY_NAME>"}}
```

当客户端和模型使用不同的 API 格式时，例如针对 Anthropic 模型的聊天完成请求，网关会以客户端的格式返回错误。 OpenAI 格式的客户端接收`error` 对象，其中`type` 设置为`permission_error`。

如果没有适用的策略，则所有提供商和模型均可用。

## 政策维度

模型访问策略的范围仅限于一个主题层：

|范围 |适用于 |
| - | - |
| **组织** |组织中的所有用户和工作区 |
| **用户组** |用户组成员 |
| **工作区** |工作区中的所有用户|
| **代理**（仅限 API）|选定的代理、环境或两者 |
| **用户** |单个用户|
| **API 密钥** |单个 API 密钥 |要创建具有 **Agent** 范围的模型访问策略，请将 `POST /v1/platform/gateway-policies` 发送到 [LangSmith REST API](/langsmith/smith-api-ref)。在请求正文中设置这些字段：

* **`name`**：策略的名称。
* **`policy_type`**：`model_access`。
* **`action`**：`block`。
* **`subject_matchers`**：`key` 和 `value` 对的列表。对于`agent_uuid`，请使用`GET /api/v1/agents/{agent_id}`返回的小写`agent_uuid`，而不是公共代理ID。对于 `agent_environment`，请使用 `LOCAL`、`DEVELOPMENT`、`STAGING` 或 `PRODUCTION`。指定其中一个键或两者。要将仅环境策略缩小到一个工作区，请添加一个 `workspace_id` 匹配器。
* **`config.providers`**：至少包含一个提供商条目的列表。将每个条目的 `provider` 设置为其提供商 ID，或将 `custom` 设置为已保存的模型配置。将 `access` 设置为 `all` 或 `selected`。对于 `selected`，请包含 `allowed_models` 以及至少一个型号 ID（或 `custom` 的确切配置名称）。对于`all`，省略`allowed_models`。

## 策略覆盖

策略覆盖允许您向更具体的主题授予与更广泛的默认权限不同的访问权限。一种常见的情况是向组织其他部门无法使用的高级模型提供一个 API 密钥访问权限。

当请求与多个层的策略匹配时，仅适用最具体的层。从最具体到最不具体的顺序是：1.API密钥
2. 用户
3. 选定环境中的代理
4.跨所有环境的代理
5. 选定环境中的工作区
6. 单独工作空间或单独环境（同一层）
7. 用户组
八、组织机构

获胜级别取代了更广泛的级别。例如，如果组织策略允许 OpenAI 和 Anthropic，并且 API 密钥策略仅允许 OpenAI 和 Gemini，则使用该密钥的请求只能访问 OpenAI 和 Gemini。

如果多个策略在同一层匹配，则模型必须获得所有策略的允许才能访问。对于多个用户组中的呼叫者，匹配组白名单会交叉，除非更具体层的匹配策略替换组层。该错误仅指定拒绝模型的策略。

## 允许的提供商和型号

模型访问策略列出一个或多个提供者，每个提供者都有一种访问模式：

* **所有型号**：允许提供商提供的每种型号。
* **选定的型号**：仅允许您指定的型号。至少需要一种型号。在**选定型号**下，网关还会阻止其无法读取型号的请求，例如没有 `model` 字段的请求、`model` 不是字符串或`model` 字段发送两次。

### 允许保存模型配置

除非策略列出 **模型配置** 提供程序，否则将阻止将已保存的 [model configuration](/langsmith/llm-gateway-model-configurations) 调用为 `custom/<name>` 的请求或回退到 1 的路由。该提供程序使用相同的两种访问模式，但 **Selected** 采用完全匹配的配置名称，而不是模型 ID。名称在调用 API 密钥的工作区中解析，因此组织级策略上的一个条目适用于每个工作区自己的配置。

### 检查路由模型

当请求与 [model route](/langsmith/llm-gateway-fallbacks) 匹配时，网关会根据模型访问策略检查其调用的每个模型：* **请求的模型**：网关在调用任何模型之前会检查请求中的模型 ID。如果策略阻止它，则请求将失败并显示`403`，并且不会运行回退。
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