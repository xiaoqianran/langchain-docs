<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Sandbox service URLs | https://docs.langchain.com/langsmith/sandbox-service-urls -->

# 沙盒服务 URL

通过经过身份验证的 URL，从浏览器或以编程方式访问沙箱内运行的 HTTP 服务。

服务 URL 允许您访问沙箱内运行的 HTTP 服务（REST API、Streamlit 应用程序、Jupyter 笔记本、API 文档），无需隧道、端口转发或 CLI 工具。每个沙箱 + 端口组合都有自己的 URL，您可以在浏览器中打开该 URL、从代码中调用或与团队成员共享。

![Service URLs view](https://mintcdn.com/langchain-5e9cc07a/JxIMPFSEbdqv0n3F/images/langsmith/sandboxes/sb-service-feature.png?fit=max\&auto=format\&n=JxIMPFSEbdqv0n3F\&q=85\&s=17f16908ceed5efff1dcf8620e7aea4a)

> [!注意]
>
> 本页上的 LangSmith 沙箱示例需要 `langsmith>=0.18.0` (Python) 或 `langsmith>=0.16.0` (TypeScript)。要升级现有安装，请运行`pip install -U langsmith`或`npm install langsmith@latest`。如果您的代码使用`SandboxClient`，请参阅[Migrate from ⟦T13⟧](/langsmith/sandbox-sdk#migrate-from-sandboxclient)。

## 快速开始

在沙箱内启动 HTTP 服务器，然后获取 URL 来访问它：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()

with sandboxes.sandbox() as sb:
    handle = sb.run("python -m http.server 8000", timeout=0, wait=False)

    svc = sb.service(port=8000)

    # Open in a browser
    print(svc.browser_url)

    # Or make requests programmatically
    resp = svc.get("/")
    print(resp.status_code)

    handle.kill()
```

## 用例

|场景 |如何|
| - | - |
|预览 Web 应用程序（Streamlit、Jupyter 等）| `sb.service(port=<PORT>)` 然后打开`browser_url` |
|从代码或 CI 调用 API | `svc.get(...)` / `svc.post(...)` 或 `curl` 以及服务令牌 |
|与队友分享现场演示 |单击 UI 中的 **共享链接** 并发送 URL |

## 从 UI 打开服务1. 打开沙箱详情页面。
2. 找到**开放服务**小部件。
3. 输入端口号（例如 `3000`）。
4. 单击“**打开**”在新选项卡中启动，或“**共享链接**”复制可发送给团队成员的 URL。

任何知道该链接的人都可以访问该服务，即使没有 LangSmith 帐户。令牌过期后，从 UI 生成新链接。

## 保持服务在启动时运行

在LangSmith云上，设置`POST /api/v2/sandboxes/boxes`中的`startup_command`以在后台运行服务。它以用户身份运行，并在 `run_config` 的工作目录中运行。一条字符串贯穿沙箱外壳。数组直接传递可执行文件和参数。 Python 和 TypeScript 沙箱助手不公开此字段。使用 REST API 进行设置。

将服务进程保持在命令内的前台。 LangSmith退出时会通过退避重新启动它。该命令在创建时启动，并在启动时丢弃内存，包括默认空闲停止后的唤醒。恢复内存的启动会恢复未更改的命令。沙箱准备就绪并不意味着服务正在监听。在发送流量之前检查服务是否准备就绪。创建时，省略 `startup_command` 以从快照继承它。在构建快照时将其设置为 `POST /api/v2/sandboxes/snapshots` 以便为新沙箱提供默认值。使用 `POST /api/v2/sandboxes/boxes/{name}/snapshot` 捕获正在运行的沙箱将保留沙箱的 `startup_command`，除非您覆盖它。设置 `docker_image` 的捕获没有 `startup_command`，除非您设置了 `startup_command`，并且图像的 `CMD` 不算作 1。

要更改命令，请在`PATCH /api/v2/sandboxes/boxes/{name}`中设置`startup_command`。更改将在下次启动时生效，包括恢复内存的启动。要清除它，请传递一个空字符串或数组。不要将机密放在命令行上。任何可以阅读沙箱或快照的人都可以看到它的`startup_command`。

## 从 SDK 中打开服务

### 获取服务 URL

在沙箱实例上调用 `service()` 或直接在 `sandboxes` 上调用：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
svc = sb.service(port=3000)

# Or from sandboxes, by sandbox name
svc = sandboxes.service("my-sandbox", port=3000)

# Customize token lifetime (default: 10 minutes, max: 24 hours)
svc = sb.service(port=3000, expires_in_seconds=3600)
```

> [!注意]
>
> 在请求服务 URL 之前，服务必须正在运行并侦听指定端口。该 URL 仅路由流量，不会为您启动服务。

### 提出请求

返回的 `ServiceURL` 对象具有内置的 HTTP 帮助器，可以为您注入 auth 标头。

令牌的寿命很短（默认 10 分钟，最长 24 小时），并且没有服务器端刷新机制。当令牌过期时，请再次调用`sb.service(port=...)`请求新的令牌。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
svc = sb.service(port=8000)

resp = svc.get("/api/items")
resp = svc.post("/api/items", json={"name": "widget"})
resp = svc.put("/api/items/1", json={"name": "updated"})
resp = svc.patch("/api/items/1", json={"status": "active"})
resp = svc.delete("/api/items/1")
```### 使用您自己的 HTTP 客户端

如果您更喜欢不同的 HTTP 客户端，请使用原始 URL 和令牌：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import httpx

svc = sb.service(port=8000)

resp = httpx.get(
    svc.service_url + "api/items",
    headers={"X-Langsmith-Sandbox-Service-Token": svc.token},
)
```

### 在浏览器中打开

使用`browser_url`在浏览器中打开服务。它会自动设置身份验证 cookie，因此所有后续页面加载、图像和 API 调用都将在 URL 中无需令牌的情况下进行身份验证。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
svc = sb.service(port=8000)
print(svc.browser_url)
```

您可以与队友共享此 URL。无需登录LangSmith即可访问。

### 通过 REST API 生成 URL

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -X POST \
  "$LANGSMITH_ENDPOINT/api/v2/sandboxes/boxes/{sandbox_name}/service-url" \
  -H "x-api-key: $LANGSMITH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"port": 3000, "expires_in_seconds": 3600}'
```

回应：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "browser_url": "https://{sandbox-id}--3000.smithbox.dev/_svc/auth?token=ey...",
  "service_url": "https://{sandbox-id}--3000.smithbox.dev/",
  "token": "ey...",
  "expires_at": "2026-04-08T15:30:00Z"
}
```

## 示例：提供 FastAPI 应用程序

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langsmith.sandbox import Sandboxes

sandboxes = Sandboxes()

with sandboxes.sandbox() as sb:
    sb.write("/app/main.py", """
from fastapi import FastAPI

app = FastAPI()
items = []

@app.get("/items")
def list_items():
    return items

@app.post("/items")
def create_item(item: dict):
    items.append(item)
    return item
""")

    sb.run("pip install fastapi uvicorn", timeout=120)
    handle = sb.run(
        "uvicorn main:app --host 0.0.0.0 --port 8000",
        timeout=0,
        wait=False,
        env={"PYTHONPATH": "/app"},
    )

    import time
    time.sleep(3)

    svc = sb.service(port=8000)

    svc.post("/items", json={"name": "widget", "price": 9.99})
    svc.post("/items", json={"name": "gadget", "price": 24.99})

    resp = svc.get("/items")
    print(resp.json())
    # [{"name": "widget", "price": 9.99}, {"name": "gadget", "price": 24.99}]

    # Open the auto-generated API docs in a browser
    print(svc.browser_url)

    handle.kill()
```

## 服务 URL 与 TCP 隧道

| |服务网址 | TCP 隧道 |
| - | - | - |
| **协议** | HTTP |任何 TCP（数据库、Redis、SSH、HTTP）|
| **设置** |零——只是一个 URL |需要 SDK 或 CLI |
| **访问自** |浏览器、脚本、CI，随处可见 |仅限本地机器 |
| **分享** |复制网址并发送 |不可分享 |
| **多页网络应用程序** |全面支持（子域路由） |全面支持（本地端口）|
| **非 HTTP 服务** |不支持 |全力支持 |

将**服务 URL** 用于您想要从浏览器访问或与其他人共享的 HTTP 服务。对于非 HTTP 协议（​​如 `psql` 或 `redis-cli`）或需要仅本地访问时，请使用 **[TCP tunnels](/langsmith/sandbox-sdk#tcp-tunnels-python)**。要共享单个文件而不是正在运行的服务，请使用 **[download link](/langsmith/sandbox-download-links)**。

## 故障排除

|错误 |原因 |修复|
| - | - | - |
| **“服务链接已过期”** |超过令牌生命周期 |从 LangSmith 再次打开服务或致电 `sb.service()` 获取新的 URL |
| **“服务无法访问”** |没有任何东西正在监听该端口 |验证服务器是否在沙箱内运行 |
| **“需要身份验证”** |标头或 cookie 中没有令牌 |使用`browser_url`进行浏览器访问或设置`X-Langsmith-Sandbox-Service-Token`标头 |

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/sandbox-service-urls.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。