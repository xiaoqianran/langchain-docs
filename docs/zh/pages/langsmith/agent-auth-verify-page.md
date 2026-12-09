<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Build a verify page for connect links | https://docs.langchain.com/langsmith/agent-auth-verify-page -->

# 构建连接链接的验证页面

在通过工具网关连接 OAuth 帐户之前，请验证目标用户是否已登录到您的应用程序。

> [!注意]
>
> 工具网关位于[beta](/langsmith/release-stages)。

OAuth 连接链接允许用户登录到提供商并连接他们的帐户。验证页面会检查登录您应用程序的人员是否是目标用户，然后再将其发送给提供商。如果其他人打开转发或泄露的链接，他们将无法连接该用户的帐户。

[Agent Auth](/langsmith/tool-gateway-connect-accounts) 存储您的用户为 [Tool Gateway](/langsmith/tool-gateway) 调用而连接的提供商帐户，例如他们的 Google 或 GitHub 帐户。

## 谁需要验证页面

只有以下用户的 OAuth 连接链接可以使用验证页面：

* **您的后端识别的用户**：您的后端使用服务密钥调用并识别[⟦T6⟧](/langsmith/tool-gateway-identity#name-the-user-from-your-backend)中的用户。
* **您的身份提供商的用户**：调用携带来自 [identity provider linked to the workspace](/langsmith/tool-gateway-identity#link-your-identity-provider) 的用户访问令牌。

当这些用户之一调用他们尚未连接的 OAuth 服务器时，该调用会返回一个连接链接。参见[When the caller is a user](/langsmith/tool-gateway-call-tools#when-the-caller-is-a-user)。

提示输入 API 密钥的链接会跳过验证页面。拥有 LangSmith 登录名的用户登录到 LangSmith，而不是访问您的验证页面。## 连接链接如何工作

符合条件的 OAuth 连接链接会打开一个 LangSmith 页面，其中显示提供商和目标用户。打开页面不使用链接，因此聊天预览不会消耗它。只有第一个浏览器点击**继续**才能完成登录。

接下来发生的情况取决于工作区是否有验证页面：

* **没有验证页面**：浏览器直接访问提供商。如果其他人使用该链接并登录，LangSmith 会将其提供商帐户链接到目标用户。工具调用该用户，然后使用错误的帐户。
* **带有验证页面**：浏览器将转到您的验证页面。您的应用程序会识别登录用户，并要求 LangSmith 确认他们是目标用户。只有在确认后，浏览器才会继续访问提供商。

连接链接背后的授权会话将在 LangSmith 创建连接链接 10 分钟后过期。

## 设置验证页面

每个工作区都有一个验证页面 URL。在 UI 中查看设置需要 `workspaces:read` 和 `workspaces:credentials:read-metadata` 权限。更改或删除 URL 还需要 `workspaces:credentials:manage` 权限。URL 必须是最大 2048 字节的绝对 `https` URL。它不能包含用户信息、片段或`session_id`查询参数。 LangSmith 在重定向到您的页面时保留任何其他查询参数。

> [选项卡] 用户界面
>
> 在LangSmith中配置验证页面：
>
> 1. 转至 **设置** > **工作区**，然后选择 **集成** 下的 **代理连接**。
> 2. 打开 **连接链接** 选项卡。
> 3. 在**验证页面**行中，单击**设置**。
> 4. 在 **设置验证页面** 对话框中，输入 **验证页面 URL**，然后单击 **保存验证页面**。
>
> 然后该行显示 URL。要更改它，请单击“**编辑**”。要删除它，请单击“**编辑**”，单击“**删除**”，然后确认。

> [选项卡] API
>
> 使用具有 `workspaces:credentials:manage` 权限的 API 密钥将 URL 发送到 `PUT /v1/agent-auth/settings`：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> curl -sS -X PUT "$LANGSMITH_ENDPOINT/v1/agent-auth/settings" \
>   -H "X-Api-Key: $LANGSMITH_API_KEY" \
>   -H "X-Tenant-Id: $LANGSMITH_WORKSPACE_ID" \
>   -H "Content-Type: application/json" \
>   -d '{"connect_link_verify_url": "https://app.example.com/agent-auth/verify"}'
> ```
>
> 如果 URL 不满足这些要求，API 将返回 `400`。要删除验证页面，请将 `connect_link_verify_url` 设置为 `null` 或空字符串。
>
> 要读取设置，请发送`GET /v1/agent-auth/settings`，这需要`workspaces:credentials:read-metadata`权限。设置验证页面后，响应为：
>
> ```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> {
>   "connect_link_verify_url": "https://app.example.com/agent-auth/verify"
> }
> ```
>
> 当没有设置验证页面时，响应会省略`connect_link_verify_url`。

## 构建验证页面当用户单击 **Continue** 时，LangSmith 将 `303` 重定向到您的验证页面，并在查询字符串中包含 `session_id=<uuid>`。在您的验证页面处理程序中：

1. 读取`session_id`，如果不是UUID则拒绝。
2. 识别登录您的应用程序的用户。如果没有人登录，则提示用户登录，然后使用原始查询字符串将其返回到验证页面。
3. 从您的后端，[confirm the user](#confirm-the-signed-in-user) 和 LangSmith。
4. [Act on the response](#act-on-the-response)：将浏览器重定向至LangSmith 恢复 URL 或显示错误。

如果会话在您的页面确认之前过期，则确认请求将返回 `409`，并且用户需要新链接。

### 确认登录用户

发送不带正文和这些标头的 `POST /v1/agent-auth/oauth-authorization-sessions/<session-id>/confirmation`：

* **`X-Api-Key`**：具有`workspaces:credentials:use`或`agent-auth-credentials:use`权限的服务密钥。
* **`X-Tenant-Id`**：工作空间ID。
* **登录用户**：`X-LangSmith-Identity` 或 `X-Agent-Auth-Principal-Authorization`，如以下示例所示。

> [!警告]
>
> 从您的后端发送确认请求。它携带您的服务密钥，该密钥必须保留在您控制的服务器上。

要从后端识别用户，请发送 `X-LangSmith-Identity`，其值与后端在该用户的工具网关调用上发送的值或用户的主体 ID 相同：

```http theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
POST /v1/agent-auth/oauth-authorization-sessions/<session-id>/confirmation
X-Api-Key: <service-key>
X-Tenant-Id: <workspace-id>
X-LangSmith-Identity: <provider>:<user-id>
```对于链接身份提供商的用户，请改为在 `X-Agent-Auth-Principal-Authorization` 中发送用户的访问令牌：

```http theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
POST /v1/agent-auth/oauth-authorization-sessions/<session-id>/confirmation
X-Api-Key: <service-key>
X-Tenant-Id: <workspace-id>
X-Agent-Auth-Principal-Authorization: Bearer <user-access-token>
```

此标头名称与工具网关调用上携带相同令牌的`Authorization`标头不同。

### 根据响应采取行动

确认状态决定您的页面接下来执行的操作：

|状态 |意义|您的页面的用途 |
| - | - | - |
| `200` |登录用户与目标用户匹配。本体是`{"url": "<url>"}`。 |使用 `303` 将浏览器重定向到 `url`。 |
| `403` |其他人登录了您的应用程序，代理身份验证不知道您指定的用户，或者密钥缺少权限。 |如果`detail`是`the user is not the session's owner`，告诉用户该链接属于其他人。参见[Handle a user mismatch](#handle-a-user-mismatch)。否则，显示一般错误。 |
|任何其他状态 |请求格式错误，或者无法确认会话。 |显示一般错误。参见[Troubleshoot](#troubleshoot)。 |

返回的 `url` 是一次性使用的 LangSmith 简历 URL，而不是提供商登录 URL。它仅在单击“**继续**”的浏览器中启动提供商登录。错误响应使用问题详细信息 JSON。 `detail` 字段描述错误。

＃＃＃ 例子使用 [Starlette](https://starlette.dev/)（适用于 Python）或 [Hono](https://hono.dev/)（适用于 TypeScript）将验证路由添加到您的应用程序服务器。这两个示例都会读取这些环境变量：

* **`LANGSMITH_ENDPOINT`**：您所在区域的 LangSmith API URL，例如 `https://api.smith.langchain.com`。参见[Base URL](/langsmith/tool-gateway-api-ref#base-url)。
* **`LANGSMITH_API_KEY`**：确认请求的服务密钥。
* **`LANGSMITH_WORKSPACE_ID`**：工作空间ID。

该示例将用户标识为 `myapp:<user-id>`。将 `myapp` 替换为后端在工具网关调用上发送的前缀。对于身份提供商的用户，请发送 `X-Agent-Auth-Principal-Authorization` 以及用户的访问令牌，而不是 `X-LangSmith-Identity`。

> [!警告]
>
> 在应用程序中使用此路由之前，请将 `get_signed_in_user`（TypeScript 中的`getSignedInUser`）替换为可验证应用程序经过身份验证的会话的查找。该演示读取未经验证的 cookie。请勿使用该 cookie 作为身份证明。

```python Python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os
from urllib.parse import urlencode
from uuid import UUID

import httpx
from starlette.applications import Starlette
from starlette.requests import Request
from starlette.responses import HTMLResponse, RedirectResponse, Response
from starlette.routing import Route

LANGSMITH_ENDPOINT = os.environ["LANGSMITH_ENDPOINT"]
LANGSMITH_API_KEY = os.environ["LANGSMITH_API_KEY"]
LANGSMITH_WORKSPACE_ID = os.environ["LANGSMITH_WORKSPACE_ID"]


def get_signed_in_user(request: Request) -> str | None:
    # Stand-in for your app's session lookup. Never trust a raw cookie like this.
    return request.cookies.get("demo_user")


async def verify(request: Request) -> Response:
    try:
        session_id = UUID(request.query_params.get("session_id", ""))
    except ValueError:
        return HTMLResponse("This link is not valid.", status_code=400)

    user_id = get_signed_in_user(request)
    if user_id is None:
        next_url = f"{request.url.path}?{request.url.query}"
        return RedirectResponse(
            f"/sign-in?{urlencode({'next': next_url})}", status_code=303
        )

    async with httpx.AsyncClient() as client:
        response = await client.post(
            f"{LANGSMITH_ENDPOINT}/v1/agent-auth/oauth-authorization-sessions/"
            f"{session_id}/confirmation",
            headers={
                "X-Api-Key": LANGSMITH_API_KEY,
                "X-Tenant-Id": LANGSMITH_WORKSPACE_ID,
                "X-LangSmith-Identity": f"myapp:{user_id}",
            },
        )

    if response.status_code == 200:
        return RedirectResponse(response.json()["url"], status_code=303)
    if (
        response.status_code == 403
        and response.json().get("detail") == "the user is not the session's owner"
    ):
        return HTMLResponse(
            "This link belongs to someone else. Ask for your own link to connect "
            "your account.",
            status_code=403,
        )
    return HTMLResponse(
        "Something went wrong. Ask for a new link and try again.", status_code=502
    )


app = Starlette(routes=[Route("/agent-auth/verify", verify)])
```

```ts TypeScript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Hono, type Context } from "hono";
import { getCookie } from "hono/cookie";

const LANGSMITH_ENDPOINT = process.env.LANGSMITH_ENDPOINT!;
const LANGSMITH_API_KEY = process.env.LANGSMITH_API_KEY!;
const LANGSMITH_WORKSPACE_ID = process.env.LANGSMITH_WORKSPACE_ID!;
const UUID_PATTERN =
  /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;

function getSignedInUser(c: Context): string | undefined {
  // Stand-in for your app's session lookup. Never trust a raw cookie like this.
  return getCookie(c, "demo_user");
}

const app = new Hono();

app.get("/agent-auth/verify", async (c) => {
  const sessionId = c.req.query("session_id") ?? "";
  if (!UUID_PATTERN.test(sessionId)) {
    return c.html("This link is not valid.", 400);
  }

  const userId = getSignedInUser(c);
  if (userId === undefined) {
    const { pathname, search } = new URL(c.req.url);
    const next = new URLSearchParams({ next: pathname + search });
    return c.redirect(`/sign-in?${next}`, 303);
  }

  const response = await fetch(
    `${LANGSMITH_ENDPOINT}/v1/agent-auth/oauth-authorization-sessions/` +
      `${sessionId}/confirmation`,
    {
      method: "POST",
      headers: {
        "X-Api-Key": LANGSMITH_API_KEY,
        "X-Tenant-Id": LANGSMITH_WORKSPACE_ID,
        "X-LangSmith-Identity": `myapp:${userId}`,
      },
    },
  );

  if (response.status === 200) {
    const { url } = (await response.json()) as { url: string };
    return c.redirect(url, 303);
  }
  if (response.status === 403) {
    const { detail } = (await response.json()) as { detail?: string };
    if (detail === "the user is not the session's owner") {
      return c.html(
        "This link belongs to someone else. Ask for your own link to connect your account.",
        403,
      );
    }
  }
  return c.html("Something went wrong. Ask for a new link and try again.", 502);
});
```

## 处理用户不匹配的情况

如果登录用户与预期用户不匹配，或者代理身份验证无法识别您发送的身份，确认请求将返回 `403`。 `detail` 是`the user is not the session's owner`。 LangSmith 在提供商登录之前停止流程，并将会话标记为失败，并将 `error_code` 设置为 `user_mismatch`。告诉用户该链接属于其他人。不要重试失败的会话。为目标用户获取新的连接链接，就像您的应用获取第一个连接链接一样。

要检查后端是否不匹配，请使用验证页面中的 `session_id` 发送 `GET /v1/agent-auth/oauth-authorization-sessions/<session-id>`。读取用户拥有的会话需要`workspaces:read`或`workspaces:credentials:read-metadata`。如果您发送身份提供商令牌，它必须与会话所有者匹配。检查`error_code`是否为`user_mismatch`。

## 故障排除

确认请求返回以下错误：|状态 |原因 |该怎么办 |
| - | - | - |
| `400` |该请求不识别用户。 `detail` 是`the signed-in user is required`。 |发送`X-LangSmith-Identity`或`X-Agent-Auth-Principal-Authorization`。 |
| `400` | `X-LangSmith-Identity` 不是 `provider:user-id` 或主体 ID。 |修复标题值。 |
| `403` |该密钥既没有 `workspaces:credentials:use` 也没有 `agent-auth-credentials:use`。 `detail` 以`confirming a connect link requires` 开头。 |使用具有这些权限之一的服务密钥。 |
| `403` |登录的用户不是链接的用户，或者代理身份验证不知道身份。 `detail` 是`the user is not the session's owner`。 |参见[Handle a user mismatch](#handle-a-user-mismatch)。如果正确的用户已登录，请检查身份是否与后端在工具网关调用上发送的值匹配，然后获取新链接。 |
| `404` |此工作区中不存在该会话。 |检查 `X-Tenant-Id` 是否命名了发出链接的工作区，并且您的页面是否未更改地传递 `session_id`。 |
| `409` |会话不等待确认。例如，用户未单击**继续**，或者会话失败或过期。 `detail` 是`OAuth authorization session is not waiting for confirmation`。 |用户需要一个新链接。 |

LangSmith还在其自己的页面上显示错误：* **链接不起作用（`404`）**：检查用户是否打开了完整链接。如果仍然不起作用，请索取新链接。
* **链接已过期或已被使用(`410`)**：用户需要新链接。
* **链接已在另一个浏览器中继续 (`409`)**：在单击“继续”的浏览器中完成，或要求新链接。

## 另请参阅

* [Act as users and agents](/langsmith/tool-gateway-identity)
* [Call tools through Tool Gateway](/langsmith/tool-gateway-call-tools)
* [Connect accounts](/langsmith/tool-gateway-connect-accounts)
* [How Tool Gateway works](/langsmith/tool-gateway-how-it-works)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-auth-verify-page.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。