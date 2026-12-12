<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: How to add custom server middleware | https://docs.langchain.com/langsmith/custom-middleware -->

# 如何添加自定义服务器中间件

使用 Starlette 或 FastAPI 将自定义 HTTP 服务器中间件添加到您的 LangSmith 代理服务器部署。

> [!注意]
>
> 本页介绍 **HTTP 服务器中间件**（Starlette/FastAPI ASGI 中间件），用于拦截 LangSmith 部署中的 HTTP 请求和响应。要自定义模型调用、工具执行或代理循环内的其他行为，请参阅[LangChain agent middleware](/oss/python/langchain/middleware/overview)。

将代理部署到 LangSmith 时，您可以向服务器添加自定义 HTTP 中间件，以处理诸如记录请求指标、注入或检查标头以及执行安全策略等问题，而无需修改核心服务器逻辑。这与 [adding custom routes](/langsmith/custom-routes) 的工作方式相同。提供您自己的[⟦T5⟧](https://starlette.dev/applications/)应用程序（包括[⟦T6⟧](https://fastapi.tiangolo.com/)、[⟦T7⟧](https://fastht.ml/)和其他兼容应用程序）。

通过添加服务器中间件，您可以在整个部署中全局拦截和修改请求和响应，无论它们是访问您的自定义端点还是内置的 LangSmith API。

下面是使用 FastAPI 的示例。

> [!注意]
>
> 自定义服务器中间件仅在 Python 部署中可用，并且需要 `langgraph-api>=0.0.26`。

## 创建应用程序从 **现有** LangSmith 应用程序开始，将以下中间件代码添加到您的 `webapp.py` 文件中。如果您是从头开始，则可以使用 CLI 从模板创建新应用程序。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langgraph new --template=new-langgraph-project-python my_new_project
```

一旦您有了 LangGraph 项目，请添加以下应用程序代码：

```python {highlight={5}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# ./src/agent/webapp.py
from fastapi import FastAPI, Request
from starlette.middleware.base import BaseHTTPMiddleware

app = FastAPI()

class CustomHeaderMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        response = await call_next(request)
        response.headers['X-Custom-Header'] = 'Hello from middleware!'
        return response

# Add the middleware to the app
app.add_middleware(CustomHeaderMiddleware)
```

## 配置`langgraph.json`

将以下内容添加到您的 `langgraph.json` 配置文件中。确保路径指向您上面创建的 `webapp.py` 文件。

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./src/agent/graph.py:graph"
  },
  "env": ".env",
  "http": {
    "app": "./src/agent/webapp.py:app"
  }
  // Other configuration options like auth, store, etc.
}
```

### 自定义中间件排序

默认情况下，自定义中间件在身份验证逻辑之前运行。要*在*身份验证后运行自定义中间件，请在 `http` 配置中将 `middleware_order` 设置为 `auth_first`。此设置需要代理服务器 v0.4.35 或更高版本。

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./src/agent/graph.py:graph"
  },
  "env": ".env",
  "http": {
    "app": "./src/agent/webapp.py:app",
    "middleware_order": "auth_first"
  },
  "auth": {
    "path": "./auth.py:my_auth"
  }
}
```

## 启动服务器

在本地测试服务器：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langgraph dev --no-browser
```

现在，来自服务器的每个响应都包含自定义标头 `X-Custom-Header`。

## 部署

您可以将此应用程序按原样部署到云或您的自托管平台。

## 后续步骤

现在您已将自定义服务器中间件添加到部署中，您可以使用类似的技术添加 [custom routes](/langsmith/custom-routes) 或定义 [custom lifespan events](/langsmith/custom-lifespan) 来进一步自定义服务器的行为。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/custom-middleware.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。