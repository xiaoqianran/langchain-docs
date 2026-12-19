<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: LangSmith Engine notifications | https://docs.langchain.com/langsmith/engine-notifications -->

# LangSmith 引擎通知

将 LangSmith 引擎通知发送到 Slack、Jira Automation 和 webhook 端点。

[LangSmith Engine](/langsmith/engine) 可以在创建新建议、将新跟踪链接到现有建议或无法完成运行时通知您。通知将 Engine 的发现结果带到您的团队已经关注的工具中，以便您的团队可以在新推荐出现时对它们进行分类，而不是等到有人打开 **Engine** 页面。将这些通知传送到 **Slack 通道**、**Jira Automation 传入 Webhook** 或 **HTTP Webhook 端点**。每个目的地都有自己的事件类型和最低优先级，因此您可以将紧急建议路由到寻呼 Webhook，同时将每个建议发送到 Slack 通道。

## 添加目的地

通知目标是根据代理环境配置的。在代理的 **引擎** 页面上，从页面顶部的环境切换器中选择环境，然后单击 **配置引擎**。在“**通知**”下，单击“**添加**”。如果不存在目标，编辑器会自动打开。对于每个目的地，选择：* **目标类型**：选择 **Slack**、**Jira** 或 **Webhook** 选项卡。请参阅 [Notify a Slack channel](#notify-a-slack-channel)、[Create Jira work items](#create-jira-work-items) 和 [Send to a webhook](#send-to-a-webhook)。
* **通知时间**：触发通知的[event types](#event-types)。
* **最低问题严重性**：确定发送哪些通知的[severity filter](#severity-filtering)。

要在新跟踪链接到您[saved for later](/langsmith/engine-recommendations#save-a-recommendation-for-later)的建议时收到 Slack 消息，请单击建议上的 **针对此问题的新跟踪向 Slack 发出警报**，然后选择一个渠道。

## 事件类型

| **通知时间**选项 |发送时间 | Webhook 事件类型 |
| - | - | - |
| **已创建问题** |引擎创建新推荐。 | [⟦T8⟧](#issue-created) |
| **与问题相关的新痕迹** |引擎将新跟踪链接到现有推荐。 | [⟦T9⟧](#issue-trace-added) |
| **引擎未能完成运行** |引擎运行无法完成。 | [⟦T10⟧](#issue-agent_run-failed) |

对于新目的地，**通知时间**选择器提供**创建的问题**和**链接到问题的新跟踪**。在**引擎无法完成运行**从选取器中删除之前创建的目的地仍然可以接收它。在没有显式事件类型列表的情况下创建的目标仅接收**创建的问题**。

Webhook 负载通过事件类型来识别每个事件，如最后一列所示。参见[Webhook payload reference](#webhook-payload-reference)。## 严重性过滤

**最低问题严重性**设置存储为从 `0` 到 `3` 的 `severity_threshold`。对于推荐事件，仅当推荐的`severity`小于或等于阈值时才会发送通知。数字越低，情况越紧急。

|严重性 |意义|
| - | - |
| `0` |紧急|
| `1` |高|
| `2` |中等|
| `3` |低|

选择器提供 **仅高严重性** (`1`)、**中和高严重性** (`2`) 和 **所有严重性** (`3`)。例如，具有 `severity_threshold: 1` 的目的地仅接收针对 `URGENT` (0) 和 `HIGH` (1) 建议的事件。

严重性阈值不适用于[⟦T25⟧](#issue-agent_run-failed)，因为运行失败事件的范围仅限于引擎会话而不是特定建议。

## 通知 Slack 通道

如果您的自托管实例上未配置 Slack，则 **Slack** 选项卡会显示 **联系您的操作员以启用 Slack 通知**。运营商[creates a Slack app and configures its credentials](/langsmith/self-host-slack)。在 [BYOC](/langsmith/byoc) 数据平面上，所选数据平面的组织管理员 [configures the Slack app](/langsmith/self-host-slack#create-your-slack-app-on-byoc)。然后您[authorize a Slack workspace](/langsmith/self-host-slack#connect-a-slack-workspace) 搭乘那架飞机。

添加 Slack 目标：

**1.连接 Slack 工作区**连接 Slack 工作区是您执行一次的组织级操作，而不是针对每个代理环境。连接工作空间需要`organization:read`；断开连接需要`organization:integrations:manage`。在 BYOC 上，转到 **设置** > **组织集成** > **Slack**，然后选择您的数据平面。否则，请打开您组织的**常规**设置。在 **Slack** 下，单击 **连接 Slack**。在 Slack 中授权配置的应用程序。您可以将多个 Slack 工作区连接到一个组织。

**2.添加 Slack 目的地**

在代理的 **引擎** 页面上，从页面顶部的环境切换器中选择环境，然后单击 **配置引擎**。在“通知”下，如果编辑器尚未打开，请单击“添加”。选择 **Slack** 选项卡，然后使用通道选择器选择工作区和通道。如果未连接工作区，请在通道选择器中单击“连接 Slack”并完成授权。

**3.选择事件和严重性**

在**通知时间**下，选择哪个[event types](#event-types)向频道发布消息。在**最低问题严重性**下，选择触发通知的严重性。单击“**添加**”进行保存。如果需要，LangSmith 在首次传递消息时加入选定的公共频道。要发布到私人频道，请先邀请已配置的 Slack 应用程序加入 Slack 中的该频道，然后刷新频道选择器。

每条 Slack 消息都包含建议的标题、描述和严重性、返回到 LangSmith 的 **查看问题** 链接，以及（对于推荐事件）随时间推移推荐模式重复出现频率的图表。如果工作区的连接变得无效（例如，应用程序从 Slack 中删除），其目标将停止传送，直到您从组织的 **常规** 设置重新连接它。

Slack 目标使用配置的 Slack 应用程序来发布消息。他们不发送 [webhook payload](#webhook-payload-reference)，因此 Webhook 签名机密和自定义标头不适用。

### 提及编码代理

Slack 目标可以在引擎通知的线程中提及编码代理的 Slack 机器人，例如 [Open SWE](https://github.com/langchain-ai/open-swe)。该提及为代理引擎提供了建议的修复提示，因此代理可以从 Slack 进行修复。

提一下编码代理：1. 在 Slack 中，将代理的机器人添加到目标通道。
2. 在 Slack 目标的设置中，选择 **在新问题上提及代理** 下的机器人。要使用未列出的机器人，请输入其 Slack 用户 ID。要停止提及代理，请选择**无**。
3. （可选）在**给代理的消息**下，输入最多 1,000 个字符的说明。当为空时，提及使用 `Investigate this issue and open a fix if needed.`
4. 保存目的地。

每个 **Issue Created** 消息的线程中都会提到该代理。如果目的地通知“修复 PR 已准备就绪”，则该提及会出现在“修复 PR 已准备就绪”消息下方，每次建议一次。

该提及包括推荐标记`<!-- langsmith-issue {"id":"<issue-id>"} -->`。如果代理在 GitHub 存储库[connected to Engine](/langsmith/engine-repositories) 中打开的拉取请求正文中包含标记，引擎会将拉取请求链接到推荐。引擎仅在打开拉取请求时检查标记，因此稍后添加它没有任何效果。引擎不会以这种方式链接 GitLab 合并请求。

## 创建 Jira 工作项**Jira** 目标将引擎事件发送到 Jira Automation 传入 Webhook。配置 Jira 规则以将新的引擎建议转化为 Jira 工作项。 LangSmith 发送带有 `X-Automation-Webhook-Token` 标头的 [webhook payload](#webhook-payload-reference)。 Jira 目标使用此令牌进行身份验证，并且没有 HMAC 签名密钥。

使用最终的传入 webhook URL。 Jira 交付不遵循重定向，包括同一主机上的重定向。 `3xx` 响应是永久性传送错误，不会重试。这会将令牌和有效负载保留在配置的端点上。

您需要管理 Jira 自动化规则和规则可在其中创建工作项的项目的权限。 Jira Cloud 在 Atlassian 的基础设施上托管传入的 Webhook。对于 Jira Data Center，请验证您安装的版本的端点是否接受所需的令牌标头。 LangSmith 的部署类型并不能决定您使用 Jira Cloud 还是 Data Center。

要为每个新引擎建议创建工作项：

**1.在 Jira 中配置传入的 Webhook**

使用 **传入 webhook** 触发器创建 Jira Automation 规则。如果 Jira 需要保存的规则来生成 URL，请保存它而不先启用它。选择 **No work items from the webhook**，在旧界面中称为 **No issues from the webhook**。引擎发送自己的事件负载，而不是 Jira 问题密钥。

生成触发器的秘密/令牌。保存前复制 Webhook URL 和令牌。将令牌保留在 URL 之外； LangSmith 在身份验证标头中发送它。

**2.添加 Jira 创建操作**

将规则限制为预期项目。添加“创建工作项”操作，在旧界面中称为“创建问题”。选择现有项目和问题类型，然后配置 Jira 所需的任何字段。

对于 Jira Cloud，将 **摘要** 设置为 `{{webhookData.object.name}}`。将**描述**设置为：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{{webhookData.object.description}}

Severity: {{webhookData.object.severity}}
LangSmith recommendation: {{webhookData.object.url}}
```

Jira Cloud 将信封的 `data` 成员公开为 `webhookData`。使用`webhookData.object.*`作为推荐字段。 `webhookData.data.object.name` 中额外的 `.data` 解析为空摘要。在使用这些映射之前，请验证已安装的 Jira Data Center 版本中的有效负载处理。

**3.在 LangSmith** 中添加 Jira 目的地在代理的 **引擎** 页面上，从页面顶部的环境切换器中选择环境，然后单击 **配置引擎**。在“**通知**”下，单击“**添加**”并选择“**Jira**”。输入触发器中的 **Jira Webhook URL** 和 **Jira Webhook 令牌**。

在**通知时间**下，仅为此创建规则选择**创建的问题**。选择 **最低问题严重性**，然后单击 **添加**。在 Jira 中启用规则。

**4.验证 Jira 创建了工作项**

在引擎创建与您的严重性过滤器匹配的建议后，检查 Jira 的自动化审核日志。确认规则成功并创建一个具有预期摘要、描述、严重性和 LangSmith 建议链接的工作项。

HTTP 成功意味着 Jira 接受了 Webhook，而不是它创建了工作项。规则条件、必填字段、参与者权限和自动化使用限制可能会阻止创建。

LangSmith 存储 Jira 令牌而不再次显示。要替换它，请输入新令牌。更改 Webhook URL 还需要输入替换 URL 的令牌。如果您丢失了令牌，请在 Jira 中轮换它并更新 LangSmith 目的地。

### 到达私有 Jira 端点私有 Jira 端点需要从您的 LangSmith 部署进行网络访问。在自托管和混合部署中，Webhook 交付在客户数据平面中运行。添加目标之前配置以下内容：

* **网络访问**：允许从 LangSmith API 和 Webhook 交付流程进行 DNS 解析和到 Jira 的出站连接。允许他们的源地址通过 Jira 的防火墙。
* **私有地址**：如果端点解析为私有IP，请为两个进程设置`SSRF_ALLOW_PRIVATE_IPS_WEBHOOKS=true`。 Kubernetes 内部主机名也需要 `SSRF_ALLOW_K8S_INTERNAL=true`。其他 Webhook URL 保护保持活动状态。配置请参见[Set self-hosted environment variables](/langsmith/self-host-environment-variables)。
* **TLS 信任**：如果 Jira 使用私有证书颁发机构，请将其 CA 添加到 Webhook 交付进程的可信根。使用系统根目录或`SSL_CERT_FILE`，保留其他所需的根目录，并保持启用 TLS 验证。

## 发送到网络钩子

将引擎事件转发到您自己的事件管理、寻呼或聊天工具。添加目标并选择 **Webhook** 选项卡。输入 URL 和（可选）[custom headers](#custom-headers)。每份交货都是[signed](#signing-secret)，因此您可以验证其真实性。

＃＃＃ 送货LangSmith 将带有 JSON 正文的 `POST` 请求发送到您的 Webhook URL。该请求使用 `Content-Type: application/json` 并包含您附加到目标的任何自定义标头。

|物业 |价值|
| - | - |
|方法| `POST` |
|身体| JSON，下面[common envelope](#event-envelope) |
|方案|接受`http://`和`https://`。 `https://`强烈推荐|
|签名| `X-LangSmith-Signature` 标头，使用目的地的签名密钥进行签名 |
|超时 |每次尝试 20 秒 |
|尝试|对于传输错误、HTTP `408`、`425`、`429` 和任何 HTTP `5xx`，最多进行 4 次尝试（1 次初始加 3 次指数退避重试）。其他 `4xx` 响应被视为永久响应，不会重试 |
|回应 |成功仅根据状态代码确定。响应主体被忽略。 |

> [!注意]
>
> 重试会传递字节相同的有效负载，包括相同的 `id`。在 `id` 上进行重复数据删除，因此重试传送不会产生重复的下游效果。

### 自定义标头

您可以将任意标头附加到每个目标（例如，`Authorization: Bearer …`）以对端点上的调用者进行身份验证。 `Content-Type` 始终由 LangSmith 设置且不能被覆盖。

### 签名秘密每个 **Webhook** 目的地都有一个签名密钥。 LangSmith 使用此密钥对原始 Webhook 请求正文进行签名，并将结果发送到 `X-LangSmith-Signature` 标头中。 Jira 目标使用其令牌标头。

标头值的格式如下：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
sha256=<hex-encoded HMAC-SHA256 digest>
```

在解析或作用于有效负载之前验证签名。 HMAC 输入是确切的原始请求正文字节，HMAC 密钥是目标的签名秘密。在验证之前不要解析和重新序列化 JSON 主体。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import hashlib
import hmac
from typing import Optional


def verify_langsmith_signature(
    *,
    body: bytes,
    signing_secret: str,
    signature_header: Optional[str],
) -> bool:
    if not signature_header or not signature_header.startswith("sha256="):
        return False

    expected = "sha256=" + hmac.new(
        signing_secret.encode("utf-8"),
        body,
        hashlib.sha256,
    ).hexdigest()

    return hmac.compare_digest(expected, signature_header)
```

```typescript TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyLangSmithSignature({
  body,
  signingSecret,
  signatureHeader,
}: {
  body: Buffer;
  signingSecret: string;
  signatureHeader: string | undefined;
}) {
  if (!signatureHeader?.startsWith("sha256=")) {
    return false;
  }

  const expected = `sha256=${createHmac("sha256", signingSecret)
    .update(body)
    .digest("hex")}`;

  const expectedBytes = Buffer.from(expected);
  const actualBytes = Buffer.from(signatureHeader);

  return (
    expectedBytes.length === actualBytes.length &&
    timingSafeEqual(expectedBytes, actualBytes)
  );
}
```

### 滚动签名秘密

当签名密钥可能已暴露时，或者当您的组织的凭据轮换策略需要新密钥时，滚动签名密钥。

要滚动密钥，请在 **引擎设置** 面板中打开目标行，单击 **滚动签名密钥**，然后确认。 LangSmith 生成新的签名密钥并立即将其用于未来的 Webhook 交付。一旦滚动完成，先前的秘密就会停止签署交付。

滚动秘密后，用新值更新每个验证 `X-LangSmith-Signature` 的消费者。

### 测试你的端点

在将真实目的地指向端点之前，请发送示例有效负载以验证其在 20 秒超时内接受并确认：```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST https://your-endpoint.example.com/webhook \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $WEBHOOK_SECRET" \
  -d @sample-issue-created.json
```

使用 [⟦T59⟧](#issue-created) 中的示例正文作为 `sample-issue-created.json`。验证：

* 自定义 `Authorization` 标头到达并与您在目标上配置的机密相匹配。
* 处理程序保留由其 `id` 键入的事件，以便重试被重复数据删除。
* 处理程序在开始缓慢的下游工作之前返回`2xx`。

### 安全

* Webhook URL 在创建目标时进行验证，并在交付时再次进行验证。私有和元数据 IP 范围在 SaaS 中被阻止。 `http://`和`https://`均可接受；使用`https://`，因此有效负载和任何自定义标头不会以明文形式发送。
* LangSmith 使用目的地的签名密钥对 webhook 主体进行签名。在处理有效负载之前验证`X-LangSmith-Signature`。
* 您还可以在目标上设置自定义标头，例如`Authorization: Bearer …`，以便在端点进行路由或附加身份验证。
* 对事件 `id` 进行重复数据删除，以便重试传送不会导致重复通知。

### 最佳实践* **快速确认。** 一旦您坚持了该事件，请立即使用 `2xx` 进行响应。将缓慢的工作（扇出、分页、下游 API 调用）移至队列中，以便您的处理程序保持在 20 秒超时范围内。
* **容忍未知事件类型。** 忽略处理程序无法识别的 `type` 值。可能会添加新的事件类型，恕不另行通知。
* **容忍新字段。** 使用宽松的模式解析有效负载。新字段可能会添加到现有事件类型中，恕不另行通知。

## Webhook 负载参考

Webhook 和 Jira 目标接收以下 JSON 有效负载。 Slack 目的地则不然。

### 活动信封

传递到端点的每个事件都使用相同的外部 JSON 形状。

|领域|类型 |描述 |
| - | - | - |
| `id` | UUID |本次交付的唯一标识符。重试后保持稳定。用它来删除重复数据。 |
| `type` |字符串|事件类型。 [⟦T74⟧](#issue-created)、[⟦T75⟧](#issue-trace-added) 或 [⟦T76⟧](#issue-agent_run-failed) 之一。 |
| `created` |整数 |事件排队时的 Unix 秒 (UTC)。 |
| `request_id` | UUID |由同一上游操作触发的每个事件共享。参见[Batch coalescing](#batch-coalescing)。 |
| `data` |对象|事件有效负载。始终包含`data.object`。仅在 [⟦T82⟧](#issue-trace-added) 事件中包含 [⟦T81⟧](#data-trace)。 |

###推荐`data.object`对于 [⟦T84⟧](#issue-created) 和 [⟦T85⟧](#issue-trace-added)，`data.object` 是推荐的快照。将其视为事件生成时推荐的权威状态。

|领域|类型 |描述 |
| - | - | - |
| `id` | UUID |推荐 ID。 |
| `name` |字符串|推荐的简短标题。 |
| `description` |字符串|人类可读的描述。 |
| `severity` |整数 | `0`（紧急）至 `3`（低）。参见[Severity filtering](#severity-filtering)。 |
| `tenant_id` | UUID |推荐所属的工作区。 |
| `tenant_name` |字符串|工作区显示名称。 |
| `session_id` | UUID |推荐所属代理环境的`tracer_session_id`。 |
| `session_name` |字符串|代理环境的`tracer_session_name`。 |
| `url` |字符串| LangSmith UI 中推荐的深层链接。 |

### 运行失败`data.object`

对于 [⟦T101⟧](#issue-agent_run-failed)，`data.object` 描述失败的引擎运行。|领域|类型 |描述 |
| - | - | - |
| `tenant_id` | UUID |运行所属的工作空间。 |
| `tenant_name` |字符串|工作区显示名称。 |
| `session_id` | UUID |运行所属代理环境的`tracer_session_id`。 |
| `session_name` |字符串|代理环境的`tracer_session_name`。 |
| `url` |字符串| UI 中代理环境的深层链接。 |
| `thread_id` |字符串|引擎线程ID。 |
| `run_id` |字符串|发动机运行 ID。不可用时省略。 |
| `status` |字符串|最终运行状态。 |
| `error_message` |字符串|运行失败的错误文本。不可用时省略。 |
| `occurred_at` |字符串|发生故障时的 RFC 3339 时间戳。 |

### `data.trace`

`data.trace` 仅包含在 [⟦T117⟧](#issue-trace-added) 活动中。

|领域|类型 |描述 |
| - | - | - |
| `run_id` | UUID |链接到建议的运行的 ID。 |
| `trace_id` | UUID |包含运行的跟踪的 ID。 |
| `start_time` |字符串|运行开始时的 RFC 3339 时间戳。 |
| `comment` |字符串\|空 |链接跟踪时记录的可选注释。空时省略。 |

### 批量合并单个上游操作可以生成多个 Webhook 事件。当引擎创建新推荐并向其附加五个跟踪时，您会收到一个 [⟦T122⟧](#issue-created) 事件和五个 [⟦T123⟧](#issue-trace-added) 事件，所有事件共享相同的 `request_id`。使用 `request_id` 将它们分组为单个下游通知。

### `issue.created`

当LangSmith引擎创建新推荐时发送。 `data.trace` 被省略。

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "id": "b91c1f0e-7c4a-4f53-9d3e-9f1c8e7a2b10",
  "type": "issue.created",
  "created": 1747238400,
  "request_id": "0d2f4f6a-2a3a-4b6e-9b87-5d5b6e8c9a01",
  "data": {
    "object": {
      "id": "9a8b7c6d-5e4f-3a2b-1c0d-9e8f7a6b5c4d",
      "name": "Tool selection inconsistency",
      "description": "Agent repeatedly calls the search tool with identical arguments before terminating.",
      "severity": 1,
      "tenant_id": "11111111-2222-3333-4444-555555555555",
      "tenant_name": "Acme Workspace",
      "session_id": "66666666-7777-8888-9999-aaaaaaaaaaaa",
      "session_name": "prod-api",
      "url": "https://smith.langchain.com/o/11111111-2222-3333-4444-555555555555/projects/p/66666666-7777-8888-9999-aaaaaaaaaaaa?tab=5&issue=9a8b7c6d-5e4f-3a2b-1c0d-9e8f7a6b5c4d"
    }
  }
}
```

### `issue.trace.added`

当新跟踪链接到现有建议时发送。 `data.trace` 描述链接的跟踪。

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "id": "c02e3a4b-5c6d-7e8f-9a0b-1c2d3e4f5a6b",
  "type": "issue.trace.added",
  "created": 1747238410,
  "request_id": "0d2f4f6a-2a3a-4b6e-9b87-5d5b6e8c9a01",
  "data": {
    "object": {
      "id": "9a8b7c6d-5e4f-3a2b-1c0d-9e8f7a6b5c4d",
      "name": "Tool selection inconsistency",
      "description": "Agent repeatedly calls the search tool with identical arguments before terminating.",
      "severity": 1,
      "tenant_id": "11111111-2222-3333-4444-555555555555",
      "tenant_name": "Acme Workspace",
      "session_id": "66666666-7777-8888-9999-aaaaaaaaaaaa",
      "session_name": "prod-api",
      "url": "https://smith.langchain.com/o/11111111-2222-3333-4444-555555555555/projects/p/66666666-7777-8888-9999-aaaaaaaaaaaa?tab=5&issue=9a8b7c6d-5e4f-3a2b-1c0d-9e8f7a6b5c4d"
    },
    "trace": {
      "run_id": "f1e2d3c4-b5a6-9788-6655-44332211ffee",
      "trace_id": "abcdefab-1234-5678-9abc-def012345678",
      "start_time": "2026-05-14T12:30:00Z",
      "comment": "Reproduces the same tool-loop pattern."
    }
  }
}
```

### `issue.agent_run.failed`

当LangSmith引擎无法完成运行时发送。此事件是会话范围的，因此它不包括 `data.trace` 并且不使用严重性过滤。

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "id": "4d0e8db2-81e6-4491-b8e5-b13a8f5afc0d",
  "type": "issue.agent_run.failed",
  "created": 1747238500,
  "request_id": "f6bbd48a-0386-403d-9344-31051264b45f",
  "data": {
    "object": {
      "tenant_id": "11111111-2222-3333-4444-555555555555",
      "tenant_name": "Acme Workspace",
      "session_id": "66666666-7777-8888-9999-aaaaaaaaaaaa",
      "session_name": "prod-api",
      "url": "https://smith.langchain.com/o/11111111-2222-3333-4444-555555555555/projects/p/66666666-7777-8888-9999-aaaaaaaaaaaa",
      "thread_id": "thread-123",
      "run_id": "run-456",
      "status": "error",
      "error_message": "RuntimeError: missing API key",
      "occurred_at": "2026-05-14T12:45:00Z"
    }
  }
}
```

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/engine-notifications.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。