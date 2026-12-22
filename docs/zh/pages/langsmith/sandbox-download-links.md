<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Sandbox download links | https://docs.langchain.com/langsmith/sandbox-download-links -->

# 沙盒下载链接

将沙箱中的单个文件共享为不需要 LangSmith 凭据的链接。

下载链接将一个沙箱文件传递给无法携带 LangSmith 凭证的东西：浏览器选项卡、电子邮件中的 `<a href>`、Webhook 使用者或获取您提供的 URL 的第三方服务。

该链接带有自己的令牌。使用 SDK 的 `read()` 读取文件在每次请求时都需要工作区 API 密钥；下载链接除了 URL 本身之外不需要任何其他内容。

> [!注意]
>
> 本页上的 LangSmith 沙箱示例需要 `langsmith>=0.18.0` (Python) 或 `langsmith>=0.16.0` (TypeScript)。要升级现有安装，请运行`pip install -U langsmith`或`npm install langsmith@latest`。如果您的代码使用`SandboxClient`，请参阅[Migrate from ⟦T17⟧](/langsmith/sandbox-sdk#migrate-from-sandboxclient)。

## 快速开始

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()

sb = sandboxes.create_sandbox()
sb.write("/tmp/report.csv", "a,b\n1,2\n")

link = sb.generate_download_url("/tmp/report.csv", expires_in_seconds=3600)
print(link.download_url)
```

知道该 URL 的任何人都可以在没有 LangSmith 凭据的情况下获取该文件：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -LO "<download_url>"
```

保留沙箱直到收件人完成下载。然后调用`sb.delete()`进行清理。当块退出时，`sandboxes.sandbox()`上下文管理器会删除沙箱，之后对LangSmith的新请求将无法获取文件。

## 链接固定到什么位置

在 LangSmith Cloud 上，生成新链接会将文件复制到存储中。在生成链接之前完成文件写入。文件不得大于 512 MiB。即使您覆盖或删除源文件，该链接也会提供不可变的副本。要共享更新的内容，请完成更新的编写并为同一路径生成新链接。生成新链接不会使旧链接失效。

链接使用沙箱服务域，而不是LangSmith API 主机。下载的内容与您的 LangSmith 会话是分开的。

### 旧签名链接和自托管部署

当提取到达LangSmith时，现有的签名链接会读取原始路径处的实时文件并唤醒停止的沙箱。生成签名链接不会唤醒它。当收件人仍需要链接时，请避免更改或删除文件。要通过签名链接共享更新，请写入新路径并为该路径生成链接。

配置下载链接时，不带下载副本存储的自托管部署使用签名链接。

## 创建链接

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# No time-based expiry
link = sb.generate_download_url("/app/report.csv")

# Expires in an hour
link = sb.generate_download_url("/app/report.csv", expires_in_seconds=3600)

# Rendered in the browser instead of downloaded
link = sb.generate_download_url(
    "/app/page.html",
    content_type="text/html",
    content_disposition="inline",
)

print(link.download_url)
print(link.expires_at)  # None when no expiry is set
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
// No time-based expiry
let link = await sandbox.generateDownloadURL("/app/report.csv");

// Expires in an hour
link = await sandbox.generateDownloadURL("/app/report.csv", {
  expiresInSeconds: 3600,
});

// Rendered in the browser instead of downloaded
link = await sandbox.generateDownloadURL("/app/page.html", {
  contentType: "text/html",
  contentDisposition: "inline",
});

console.log(link.download_url);
console.log(link.expires_at); // null when no expiry is set
```

在 `sandboxes` 而不是沙箱实例上调用它，以通过沙箱名称创建链接：

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
link = sandboxes.generate_download_url("my-sandbox", "/app/report.csv")
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const link = await sandboxes.generateDownloadURL("my-sandbox", "/app/report.csv");
```

### 选项|选项|默认|效果|
| - | - | - |
| `expires_in_seconds` |无时间期限 |从 LangSmith 存储副本（或生成旧签名链接）起的秒数 |
| `content_type` | `application/octet-stream` | `Content-Type` 链接响应 |
| `content_disposition` | `attachment` | `attachment`提示下载； `inline` 让浏览器显示支持的内容类型 |
| `csp_sandbox_flags`（仅限休息）|省略，为最严格的政策 |放宽响应内容安全策略沙箱中的特定限制。例如，`["allow-same-origin"]`让文档使用其下载源。 |

## 从 CLI 创建链接

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith sandbox generate-download-url my-sandbox --path /app/report.csv
```

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith sandbox generate-download-url my-sandbox \
  --path /app/page.html \
  --expires-in-seconds 3600 \
  --content-type text/html \
  --content-disposition inline
```

## 通过 REST API 创建链接

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST \
  "$LANGSMITH_ENDPOINT/api/v2/sandboxes/boxes/{sandbox_name}/download-url" \
  -H "x-api-key: $LANGSMITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "/app/report.csv", "expires_in_seconds": 3600}'
```

示例 `200` 存储副本的响应。将 `token` 视为不透明：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "download_url": "https://a-k3j5h2g7f6d4s.smithbox.dev/Xy3_Kp9QzL2mN8aB",
  "token": "Xy3_Kp9QzL2mN8aB",
  "expires_at": "2026-04-08T15:30:00Z"
}
```

当省略 `expires_in_seconds` 时，`expires_at` 为 `null`。

创建链接需要 `sandboxes:exec` 权限，与经过认证的下载所需的访问权限相同。参见[Sandbox permissions](/langsmith/sandbox-permissions)。

## 获取链接

使用 `GET` 下载文件或使用 `HEAD` 检查响应标头。该链接支持部分下载的`Range`、`If-Range`和`If-None-Match`。您不需要 API 密钥、查询字符串或请求正文。

生成存储副本的链接会唤醒停止的沙箱以读取源文件。获取副本不会唤醒沙箱。

## 安全考虑> [!警告]
>
> 下载链接是嵌入在 URL 中的不记名凭证。任何获得该文件的人都可以在链接有效时阅读该文件。将链接视为密码：通过您信任的渠道发送它，并在创建敏感文件时设置一个短的 `expires_in_seconds`。

* **无每个链接撤销。** 删除 API 密钥或删除其 `sandboxes:exec` 权限不会使其已生成的链接失效。删除源文件不会使存储副本的链接失效。
* **沙盒删除会使链接无效。** 沙盒删除完成后，对 LangSmith 的新请求将无法获取其下载。浏览器和共享缓存仍然可以提供缓存的响应。过期或删除都不会召回已下载的副本。链接到期控制访问，而不是删除存储的字节。
* **响应隔离。** LangSmith 不转发 cookie 或其他任意访客标头。下载回复使用`X-Content-Type-Options: nosniff`。默认情况下，下载响应包含带有 `sandbox` 指令的内容安全策略，无论配置如何。来自同一沙箱的存储副本共享下载源。如果您在 `csp_sandbox_flags` 中设置 `allow-same-origin`，请对不得共享浏览器存储的文件使用单独的沙箱。## 下载链接与其他文件访问

| |下载链接| `read()` | [Service URLs](/langsmith/sandbox-service-urls) |
| - | - | - | - |
| **需要凭证** |无 |工作区 API 密钥 |服务令牌或浏览器 cookie |
| **范围** |一份存储的文件副本（签名链接的一份实时路径）|任何文件 |沙箱中的任何 HTTP 服务 |
| **唤醒停止的沙箱** |存储的副本：在创建时，而不是在获取时。签名链接：从 LangSmith 获取，而不是创建 |是的，正在阅读 |是的，正在获取 |
| **可分享** |是的 |没有 |是的 |

使用下载链接将一个文件交给外部消费者。使用 `read()` 将文件字节拉入您自己的代码中。使用服务 URL 访问沙箱内运行的 HTTP 服务器。

## 故障排除|错误 |原因 |修复|
| - | - | - |
| **`400` 生成存储副本的链接时** |路径丢失、是目录或指向大于 512 MiB 的文件 |在大小限制内使用现有文件的绝对路径 |
| **`501` 生成链接时** |未为此部署配置下载链接 |自托管部署需要沙箱服务域。参见[Enable service URLs](/langsmith/enable-self-hosted-sandboxes#optional-enable-service-urls)|
| **`403` 获取** | URL 无效或过期，或沙盒删除删除了存储的副本 |逐字复制 URL。如果链接不再有效，请从现有沙箱生成一个新链接 |
| **`404` 使用签名链接获取** |文件或沙箱不再存在 |为现有文件和沙箱生成链接 |
| **浏览器下载而不是渲染** |默认配置为 `attachment` |生成带有 `content_disposition="inline"` 和显式 `content_type` 的链接 |
| **链接显示旧的或不完整的内容** | LangSmith 在更新之前或写入完成之前复制了文件 |等待写入完成，然后生成并共享新链接。对于旧签名链接，请使用新文件路径 |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/sandbox-download-links.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。