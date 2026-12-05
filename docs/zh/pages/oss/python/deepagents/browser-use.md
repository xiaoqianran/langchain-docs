<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Browser use | https://docs.langchain.com/oss/python/deepagents/browser-use -->

# 浏览器使用

为深度代理提供一个浏览器，以便它可以在网站上执行操作并端到端测试 Web 应用程序。

浏览器的使用为深度代理提供了一个可以通过工具控制的浏览器。代理打开页面、读取呈现的内容、单击、键入并截取屏幕截图。将其用于网络上发生的工作：

* **没有公共 API 的操作**：预订餐厅、完成结账或通过跨网站的链接研究主题。
* **端到端测试**：通过 UI 对 Web 应用程序进行质量检查。 [Open SWE](https://github.com/langchain-ai/open-swe)，LangChain 的开源编码代理，在每个线程中获取一个浏览器，以便它可以打开更改的应用程序并检查 UI 中的更改。

要将浏览器添加到托管代理，请参阅[Browser use in Managed Deep Agents](/langsmith/python/managed-deep-agents-browser-use)。

## 了解基础知识

代理需要两个组件才能使用网络：|组件|选项|
| - | - |
| A browser | <ul><li>**本地**：您的计算机上或 [sandbox](/oss/python/deepagents/sandboxes) 中的 Chrome 或 Chromium。自行访问应用程序 `localhost`，无需提供商帐户。您自行安装和更新 Chrome。</li><li>**远程**：来自 [Browserbase](https://www.browserbase.com) 等提供商的云浏览器。与您的机器隔离，需要 API 密钥，并且无法在您的机器或沙箱中访问 `localhost`。</li></ul> |
| Browser tools | [Stagehand v4](https://docs.stagehand.dev/v4/integrations/agent-frameworks/deep-agents)（推荐）、[Playwright MCP](https://github.com/microsoft/playwright-mcp) 或 [agent-browser](https://github.com/vercel-labs/agent-browser) CLI。 |

### Use Stagehand with local or remote browsers

[Stagehand](https://docs.stagehand.dev/v4/first-steps/introduction) 提供可与本地 Chrome 和远程 Browserbase 会话配合使用的浏览器工具。选择浏览器的运行位置，而无需更改代理使用的工具。 Stagehand 在一个持久浏览器上公开了三种工具：

|工具|描述 |
| - | - |
| `snapshot` |读取活动页面的辅助功能树并使用 ID 标记交互元素。 |
| `run` |使用一批快照操作（`click`、`hover`、`fill`、`type`、`press`、`select`）或使用 Playwright 风格的 JavaScript `page`、`context` 和 `browser` objects. |
| `screenshot` | Captures the rendered page as a PNG or JPEG. |An element ID is valid only for the latest snapshot of the active page, so the agent takes a new snapshot after it navigates.

使用 [langchain-stagehand](https://github.com/langchain-ai/langchain-browserbase) 中的 `StagehandMiddleware` 添加这些工具。 Pass a configured Stagehand client to the middleware, then include it in `middleware`.不需要 MCP 服务器、自定义工具定义或浏览器系统提示。

For the full configuration reference, see the [Stagehand integration](/oss/python/integrations/tools/stagehand).

### 其他浏览器工具

* **[Playwright MCP](https://github.com/microsoft/playwright-mcp)**: An MCP server from Microsoft that exposes Playwright browser actions. Connect it through an MCP adapter, with `npx @playwright/mcp@latest` as the command.参见[Model Context Protocol](/oss/python/langchain/mcp)。
  要重用正在运行的 Chromium 浏览器，请将 MCP 服务器环境中的 `PLAYWRIGHT_MCP_CDP_ENDPOINT` 设置为通道名称（例如 `chrome`）、HTTP CDP URL（例如`http://localhost:9222`）或提供商 CDP 端点。
  Keep the endpoint out of prompts, tool inputs, and source control.
  有关连接选项，请参阅[Connecting to Browsers](https://playwright.dev/mcp/configuration/browser-extension)。
* **[agent-browser](https://github.com/vercel-labs/agent-browser)**：来自 Vercel Labs 的浏览器 CLI。 Install it in a [sandbox](/oss/python/deepagents/sandboxes), and the agent runs commands such as `agent-browser open` and `agent-browser snapshot` through the `execute` tool.

## 将 Stagehand 与 Browserbase 结合使用

This example gives a deep agent Stagehand tools that drive a Browserbase browser.该代理在您的计算机上运行。浏览器在 Browserbase 上运行。> [!注意]
>
> `langchain-stagehand` 需要 Python 3.11 或更高版本、LangChain 1.4.7 或更高版本以及 Stagehand 4.3.0 或更高版本。

安装中间件Deep Agents和模型集成：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install langchain-stagehand deepagents langchain-openai
```

设置您的 API 密钥：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export OPENAI_API_KEY="your-openai-api-key"
export BROWSERBASE_API_KEY="your-browserbase-api-key"
```

创建浏览器并将其 Stagehand 客户端传递给中间件：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import asyncio
import os

from deepagents import create_deep_agent
from langchain_stagehand import StagehandMiddleware
from stagehand import Stagehand, browserbase


async def main():
    browser = await browserbase.launch(api_key=os.environ["BROWSERBASE_API_KEY"])
    try:
        stagehand = await Stagehand.create(browser=browser)
        agent = create_deep_agent(
            model="openai:gpt-6.1-sol",
            middleware=[StagehandMiddleware(stagehand=stagehand)],
        )
        result = await agent.ainvoke({
            "messages": [{
                "role": "user",
                "content": (
                    "On opentable.com, find a table for two in San Francisco this Friday "
                    "at 7 PM. Stop before confirming, and report the restaurant, time, and booking link."
                ),
            }]
        })
        print(result["messages"][-1].content_blocks)
    finally:
        await browser.close()


asyncio.run(main())
```

使用`ainvoke`或`astream`：浏览器工具是异步的。您的应用程序拥有浏览器并在完成后将其关闭。在运行中保持其打开状态以重复使用选项卡和登录名。中间件使您的系统提示保持不变，并在工具描述中包含浏览器指南。

对于本地 Chrome、屏幕截图以及与 LangChain 的 `create_agent` 的使用，请参阅 [Stagehand integration](/oss/python/integrations/tools/stagehand)。

> [!提示]
>
> 快照可能很长。为了使它们脱离主代理的上下文，请将浏览器工具交给[subagent](/oss/python/deepagents/subagents)，并让主代理将浏览器任务委托给它。

## 选择浏览器范围

重复使用浏览器会保留 cookie 和网站登录信息，因此客服人员无需每次都登录。选择哪些对话共享该状态：* **线程范围**：每个对话保留一个浏览器。例如，使用测试帐户测试 Web 应用程序更改。当您在同一对话中迭代时，重复使用选项卡并登录。另一个对话将获得一个单独的浏览器，而无需这些 cookie 或登录信息。共享线程中的参与者可以使用其登录帐户。
* **用户范围**：在同一经过身份验证的用户对话中重复使用浏览器登录状态。例如，某人登录预订网站一次，然后在新线程中请求另一次预订。

不要在不相关的用户之间重复使用个人浏览器会话。其代理可以访问该浏览器的任何人都可以充当其登录帐户。使用应用程序身份验证层中经过验证的身份，而不是提示中提供的用户 ID。

`StagehandMiddleware` 不选择范围或管理会话存储。您的应用程序选择要提供的 Stagehand 客户端。重用该客户端以在预期范围内进行顺序运行。为并发代理提供单独的客户端和浏览器，以避免导航冲突。

浏览器状态不是 LangGraph 检查点的一部分。关闭或更换浏览器可能会丢失登录信息，并且网站可能会单独使登录信息过期。[Managed Deep Agents](/langsmith/python/managed-deep-agents-browser-use#choose-a-scope) 为您管理线程和用户范围，包括具有用户范围共享登录状态的单独的每线程窗口。

## 在 LangSmith 沙箱中使用 Chrome 测试应用程序

此示例涵盖端到端测试：编码代理更改应用程序后，代理在浏览器中打开应用程序并检查更改。 Open SWE 从 [Managed Deep Agents](/langsmith/python/managed-deep-agents-browser-use) 获取其浏览器。以下步骤使用 LangSmith 沙箱构建相同的检查。

[LangSmith sandbox](/langsmith/sandboxes) 一起运行您的应用程序和 Chrome，因此浏览器可以在 `localhost` 打开应用程序。该代理在您的计算机上运行，​​并使用 `LangSmithSandbox` 后端进行文件系统访问和 `execute` 工具。

此示例通过 `execute` 使用代理浏览器，而不是 MCP。每个 CLI 调用都会重用沙箱内命名的 `qa` 浏览器会话。您的计算机上不需要 Browserbase 帐户或 Docker 守护程序。

### 准备沙箱快照

[snapshot](/langsmith/sandbox-snapshots) 包含新沙箱的文件系统和依赖项。创建一个包含您的应用程序、其依赖项、Node.js 和curl 的应用程序。在快照设置过程中，安装代理浏览器和 Chrome 进行测试：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install -g agent-browser@latest
agent-browser install --with-deps
```以运行浏览器的同一用户身份运行安装。 Linux 依赖项安装程序需要安装系统软件包的权限。将准备好的文件系统捕获为快照并保留其 ID。有关快照创建和捕获，请参阅[Create a snapshot from a running sandbox](/langsmith/sandbox-snapshots#capture-a-snapshot-from-a-running-sandbox)。

在运行代理的计算机上设置这些变量：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_API_KEY="your-langsmith-api-key"
export OPENAI_API_KEY="your-openai-api-key"
export QA_SNAPSHOT_ID="your-prepared-snapshot-id"
export QA_START_COMMAND="cd /app && npm run dev -- --host 0.0.0.0 --port 3000"
```

将 `QA_START_COMMAND` 替换为应用程序的启动命令。这些示例期望它为沙箱内的端口 `3000` 提供服务。

### 创建 QA 代理

该代码启动应用程序，等待其响应，然后打开浏览器。然后代理通过`execute`与UI交互。清理前下载屏幕截图：删除沙箱会删除其文件。

安装主机端软件包：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install deepagents langsmith langchain-openai
```

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import os
from pathlib import Path

from deepagents import create_deep_agent
from deepagents.backends.langsmith import LangSmithSandbox
from langsmith.sandbox import SandboxClient

client = SandboxClient()
sandbox = client.create_sandbox(snapshot_id=os.environ["QA_SNAPSHOT_ID"])
backend = LangSmithSandbox(sandbox=sandbox)

try:
    app = sandbox.run(os.environ["QA_START_COMMAND"], wait=False, timeout=0, idle_timeout=-1)
    for command in [
        "curl --fail --retry 20 --retry-connrefused --retry-delay 1 "
        "--retry-max-time 30 http://127.0.0.1:3000",
        'agent-browser --session qa --args "--no-sandbox" '
        "open http://127.0.0.1:3000",
    ]:
        response = backend.execute(command)
        if response.exit_code != 0:
            raise RuntimeError(response.output)

    agent = create_deep_agent(
        model="openai:gpt-6.1-sol",
        backend=backend,
        system_prompt=(
            "Test the app through its UI using execute and agent-browser. "
            "Use agent-browser --session qa for every browser command. "
            "Use snapshot -i to inspect controls, then click or fill them. "
            "Take a new snapshot after page changes. Do not edit the app "
            "or alter its state by executing JavaScript. Save a screenshot "
            "to /tmp/qa.png before reporting observed results and failures."
        ),
    )
    result = agent.invoke({
        "messages": [{
            "role": "user",
            "content": "Sign up as qa@example.com and confirm that the dashboard loads.",
        }]
    })
    print(result["messages"][-1].content_blocks)
    image = backend.download_files(["/tmp/qa.png"])[0]
    if image.error:
        raise RuntimeError(image.error)
    Path("qa.png").write_bytes(image.content)
finally:
    client.delete_sandbox(sandbox.name)
    client.close()
```

这些示例使用 `--no-sandbox` 禁用 Chrome 的内部沙箱，以用于 root 运行的沙箱映像。一次性LangSmith沙箱提供外部隔离边界。对于支持 Chrome 内部沙箱的图像，请忽略该标志。

屏幕截图是下载到您的计算机上的工件，而不是自动显示给模型的图像。对于模型可见图像，请参阅[Multimodal inputs](/oss/python/deepagents/multimodal)。使用独立断言来获得确定性测试结果：代理的报告及其指令不是安全边界。## 保护浏览器会话

在浏览器中运行的代码可以使用会话登录的任何帐户以及浏览器可以访问的任何站点。在为代理提供浏览器之前：

* 对于Stagehand，使用Browserbase 作为不受信任任务的隔离边界。 `run` 在浏览器内执行模型编写的 JavaScript。请参阅 Stagehand 的 [security boundary](https://docs.stagehand.dev/v4/integrations/agent-frameworks/overview#security-boundary)。
* 对于[sandbox QA path](#test-an-app-with-chrome-in-a-langsmith-sandbox)，LangSmith沙箱是隔离边界。一次性沙箱将 Chrome 和应用程序与您的计算机隔离。
* 使用测试帐户并测试付款方式进行结账和表单流程，并在进行任何购买操作之前使用[require approval](/oss/python/deepagents/human-in-the-loop)。
* 将页面内容视为不受信任的输入。页面可以包含用于重定向代理的文本。
* 将凭据保存在您的应用程序环境中，而不是提示或浏览器工具输入中。使用 MCP 时，仅向服务器传递其所需的凭据。

## 另请参阅

* [Stagehand integration](/oss/python/integrations/tools/stagehand)

* [Browserbase integrations](/oss/python/integrations/providers/browserbase)

* [Browser use in Managed Deep Agents](/langsmith/python/managed-deep-agents-browser-use)

* [Sandboxes](/oss/python/deepagents/sandboxes)

* [Human-in-the-loop](/oss/python/deepagents/human-in-the-loop)

* [Model Context Protocol (MCP)](/oss/python/langchain/mcp)

* [Stagehand Deep Agents documentation](https://docs.stagehand.dev/v4/integrations/agent-frameworks/deep-agents)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/deepagents/browser-use.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。