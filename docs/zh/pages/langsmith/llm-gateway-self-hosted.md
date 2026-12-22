<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Enable the LLM Gateway | https://docs.langchain.com/langsmith/llm-gateway-self-hosted -->

# 启用LLM网关

使用 Helm 图表在自托管 LangSmith 安装上启用代理网关服务，然后进行第一个网关调用。

> [!注意]
>
> LLM 网关位于[beta](/langsmith/release-stages)。

LLM 网关（`agent-gateway` 服务）代理从代理和编码代理到上游 LLM 提供商的模型调用。网关应用策略的范围从整个组织到单个 API 密钥。您还可以通过网关路由 LangSmith 部署的模型调用。

本指南使用 Helm 图表在自托管 Kubernetes 安装上启用它。对于 SaaS 等效项，请参阅 [LLM Gateway](/langsmith/llm-gateway)。

> [!注意]
>
> 启用网关需要 Helm Chart 0.17.1 或更高版本，该版本附带 LangSmith 版本 0.17.30。

> [!注意]
>
> LLM Gateway [**Usage** tab](/langsmith/llm-gateway-monitoring#track-llm-spend) 适用于 SmithDB，但不适用于 ClickHouse。

## 启用网关

**1.添加 Helm 值**

> [!注意]
>
> `agent-gateway` 服务需要访问 Postgres 和 Redis，以及网络访问其他 LangSmith Pod，类似于 `backend` 和 `platform-backend`。您可能需要配置网络策略、Kubernetes 服务帐户和 pod 注释来启用此访问。

将这些值添加到您的 Helm 值文件中：

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
agentGateway:
  enabled: true

  # Defaults shown for reference—override only if you have a reason.
  # containerPort: 8083
  # deployment:
  #   replicas: 1
  #   resources:
  #     limits:   { cpu: 2, memory: 2Gi }
  #     requests: { cpu: 1, memory: 1Gi }
  # autoscaling:
  #   enabled: true
  #   minReplicas: 1
  #   maxReplicas: 5
  #   targetCPUUtilizationPercentage: 50
  #   targetMemoryUtilizationPercentage: 70
  # service:
  #   type: ClusterIP
  #   port: 8083
```默认情况下启用自动缩放。使用默认资源，每个副本在 N2 实例或类似测试中处理约 100 个并发流，提示从约 40 到约 7,500 个令牌。

**2.申请并验证**

应用图表版本 0.17.1 或更高版本的图表。请参阅 [Upgrade an installation](/langsmith/self-host-upgrades) 了解更多说明。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
helm search repo langchain/langsmith --versions

helm upgrade --install langsmith langchain/langsmith \
  --version <chart-version> \
  -f values.yaml --timeout=20m
```

验证部署是否正常。该部署名为 `<release-fullname>-agent-gateway`，对于名为 `langsmith` 的发行版来说，它是 `langsmith-agent-gateway`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
kubectl get deploy langsmith-agent-gateway
kubectl rollout status deploy/langsmith-agent-gateway
```

`agentGateway.enabled: true` 为安装中的每个组织打开网关。 UI 中没有单独的启用步骤。

## 启用 Presidio PII 检测（可选）

[Presidio Analyzer](https://microsoft.github.io/presidio/) 是 Microsoft 维护的 NER 服务，网关可以在提示到达上游提供商之前调用该服务来检测提示中的 PII。

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
presidioAnalyzer:
  enabled: true
```

启用后，图表会将 `PRESIDIO_ANALYZER_URL` 注入网关 Pod，以便它发现集群内的分析器。无需进一步的应用程序配置。

## 对外暴露网关网关使用与 LangSmith UI 和 API 相同的 Ingress。如果您的 Helm 值中已设置 `ingress.enabled=true`，则一旦您设置 `agentGateway.enabled=true`，网关就可以在 `https://<your-hostname>/gateway/` 处访问。不需要单独的 Ingress、LoadBalancer 或 DNS 记录。如果设置`config.basePath`，则路由将移动到`https://<your-hostname>/<basePath>/gateway/`，并且此页面上的每个网关 URL 都需要相同的前缀。

从任何可以到达您的 Ingress 的主机进行检查：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -sS -o /dev/null -w '%{http_code}\n' https://<your-hostname>/gateway/health
# Expected: 200
```

该图表没有为`langsmith-agent-gateway`创建专用的Ingress，Service默认为`ClusterIP`。图表的服务块（`agentGateway.service.type`、`loadBalancerIP`、`loadBalancerSourceRanges`）支持直接公开端口 `8083`（通过单独的 Ingress、`service.type: LoadBalancer` 或 `hostNetwork`），但这不是预期路径。使用前端 `/gateway/` 路线，除非您有特定原因不这样做。

## 回滚

禁用网关会删除部署和服务并禁用 UI 中的网关功能。路由到网关的模型调用失败。

```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
agentGateway:
  enabled: false
```

## 拨打你的第一个电话

这镜像了 [Cloud first request guide](/langsmith/llm-gateway-first-request)，并将基本 URL 调整为自托管。在继续之前完成上述步骤（部署网关、启动 Ingress）。> [!注意]
>
> 在第一次调用之前，为调用该提供程序的每个工作区[add a provider key](/langsmith/llm-gateway-provider-authentication#add-a-provider-key) 或设置 [workload identity federation](/langsmith/llm-gateway-provider-authentication#use-workload-identity-federation)，为用户授予具有 `gateway:invoke` 和 `workspaces:read` [permissions](/langsmith/llm-gateway-authentication#grant-permission-to-call-the-gateway) 和 [distribute a workspace-scoped API key](/langsmith/llm-gateway-authentication#use-a-workspace-scoped-key) 的角色。在自托管 LangSmith 上，内置工作区编辑者角色不包括 `gateway:invoke`，因此为工作区编辑者分配具有这两种权限的自定义角色。参见[Set up the LLM Gateway](/langsmith/llm-gateway-admin-setup)。

**1.设置环境变量**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Replace with your Ingress hostname.
export LANGSMITH_GATEWAY_BASE_URL="https://<your-hostname>/gateway/v1"
export LANGSMITH_API_KEY="lsv2_..."
```

对于 [LangChain chat models and Deep Agents](/langsmith/llm-gateway-direct-model-access#configure-langchain-and-deep-agents)，将 `LANGSMITH_GATEWAY` 设置为您的网关 URL，而不是 `true`。每个受支持的集成都会附加其自己的提供程序路径，例如 `ChatOpenAI` 的 `/openai/v1` 和 `ChatAnthropic` 的 `/anthropic`。 [Deep Agents Code](/oss/deepagents/code/overview) 还需要 `LANGSMITH_GATEWAY_API_KEY`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_GATEWAY="https://<your-hostname>/gateway"
export LANGSMITH_GATEWAY_API_KEY="$LANGSMITH_API_KEY"
```

**2.拨打电话**

以下示例在 `Authorization` 标头中发送 API 密钥。对于其他接受的标头，请参阅[Send the key](/langsmith/llm-gateway-authentication#send-the-key)。

```bash cURL theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl "$LANGSMITH_GATEWAY_BASE_URL/chat/completions" \
    -H "Authorization: Bearer $LANGSMITH_API_KEY" \
    -H "Content-Type: application/json" \
    -d '{"model":"openai/gpt-5.4-mini","messages":[{"role":"user","content":"ping"}]}'
```

```python Python (OpenAI SDK) theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os

from openai import OpenAI

client = OpenAI(
    base_url=os.environ["LANGSMITH_GATEWAY_BASE_URL"],
    api_key=os.environ["LANGSMITH_API_KEY"],
)
response = client.chat.completions.create(
    model="openai/gpt-5.4-mini",
    messages=[{"role": "user", "content": "ping"}],
)
print(response.choices[0].message.content)
```

```typescript TypeScript (OpenAI SDK) theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: process.env.LANGSMITH_GATEWAY_BASE_URL,
  apiKey: process.env.LANGSMITH_API_KEY,
});
const response = await client.chat.completions.create({
  model: "openai/gpt-5.4-mini",
  messages: [{ role: "user", content: "ping" }],
});
console.log(response.choices[0].message.content);
```

```python Python (LangChain) theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os

from langchain.agents import create_agent
from langchain.chat_models import init_chat_model

model = init_chat_model(
    model="openai/gpt-5.4-mini",
    model_provider="openai",
    base_url=os.environ["LANGSMITH_GATEWAY_BASE_URL"],
    api_key=os.environ["LANGSMITH_API_KEY"],
)
agent = create_agent(model=model, system_prompt="You are a helpful assistant.")
result = agent.invoke({"messages": [{"role": "user", "content": "ping"}]})
print(result["messages"][-1].content)
```

`200` 确认网关、API 密钥和提供商机密均已正确连接。

**3.查看踪迹**

在 LangSmith UI 中，转到与 API 密钥绑定的工作区中名为 `gateway` 的跟踪项目。通过网关路由的每个呼叫都会显示延迟、令牌使用情况和模型信息。仅当 [data policy](/langsmith/llm-gateway-data-policy#store-trace-content) 打开时才会出现输入和输出 **存储跟踪内容**。

**4.设置支出政策（可选）**转到 **LLM Gateway**，选择 **Policies** 选项卡，然后单击 **+ Policy** 以创建支出限制，以限制所选范围内的支出。在早于 0.18.0 的自托管 Helm 图表版本上，请选择 **成本控制** 选项卡。创建策略需要 `organization:gateway:manage` 或 `organization:manage`（对于 0.18.9 之前的应用程序版本）。一旦请求超出上限，网关就会返回一个`402`，其中包含一条消息，其中指定了阻止该请求的策略：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{"type": "error", "error": {"message": "request blocked by gateway policies: R&D Spend Cap"}}
```

有关完整指南，请参阅[Spend policies](/langsmith/llm-gateway-spend-policies)。

## 故障排除

* **升级后立即网关 Pod `CrashLoopBackOff`**：检查`kubectl logs deploy/langsmith-agent-gateway`。
* **模型调用因连接被拒绝或超时而失败 `agent-gateway`**：验证网关 Pod 为 `Running`，并且集群中没有 NetworkPolicy 阻止 LangSmith 命名空间中 Pod 之间的端口 `8083`。
* **请求返回`401`、`403`或`424`**：网关可达，问题出在API密钥或存储的提供商密钥上。参见[Fix authentication errors](/langsmith/llm-gateway-authentication#fix-authentication-errors)和[Fix provider credential errors](/langsmith/llm-gateway-provider-authentication#fix-provider-credential-errors)。

## 安全说明* 网关对提供商 LLM 端点进行出站 HTTP 调用。根据出口策略验证您配置的任何自定义提供商 URL。该服务使用 LangSmith 的 SSRF 保护库来自定义和配置提供商 URL。内置提供程序解析为固定的、提供程序拥有的主机名，因此它们不采用用户控制的 URL。
* 外部客户端应通过前端的 `/gateway/` 路径到达网关，以便请求继承与 LangSmith API 的其余部分相同的 TLS 终止、身份验证和速率限制。直接在端口 `8083` 创建第二个 Ingress 或 LoadBalancer 会绕过这些控制。
* `AGENT_GATEWAY_URL` 源自 Helm 版本全名以及图表的 `agentGateway.name`、`agentGateway.service.port`、`namespace` 和 `clusterDomain` 值。覆盖现有安装中的任何一个都需要滚动重新启动读取该值的每个 Pod。

## 后续步骤

* [Set up the LLM Gateway](/langsmith/llm-gateway-admin-setup)：连接提供商、授予用户网关访问权限并为您的组织配置策略。
* [How the LLM Gateway works](/langsmith/llm-gateway-how-it-works)：通过网关跟踪请求，包括自托管基本 URL。
* [Authenticate to the LLM Gateway](/langsmith/llm-gateway-authentication)：选择并发送调用者使用的API密钥。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/llm-gateway-self-hosted.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。