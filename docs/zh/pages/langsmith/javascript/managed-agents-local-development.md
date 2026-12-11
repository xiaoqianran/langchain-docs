<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Develop locally with LangSmith Studio | https://docs.langchain.com/langsmith/javascript/managed-agents-local-development -->

# 使用LangSmith Studio进行本地开发

使用 mda dev 和 LangSmith Studio 在本地运行并测试 LangSmith 托管代理。

`mda dev` 编译LangSmith 托管代理项目并在本地代理服务器上运行它。它会打开 [LangSmith Studio](/langsmith/studio)，以便您可以在部署之前与代理交互并检查其行为。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 启动本地工作室

安装项目依赖项并将模型提供程序凭据添加到 `.env`。

从项目根目录运行：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda dev
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda dev
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda dev
```

CLI 打印本地服务器和 Studio URL 并在浏览器中打开 Studio。在 Studio 中发送消息以检查模型响应、工具调用、状态和中断。

`mda dev` 观看项目源码。默认情况下，当您编辑代理的源代码时，`mda dev` 会重建并重新加载代理。通过 --no-reload 禁用自动重建和重新加载。

## `mda dev` 的作用

`mda dev`：1. 验证项目并编译成`.mda/dev`。
2. 将项目 `.env` 复制到本地构建中，并在需要时添加仅限本地的身份配置。
3. 创建本地 [Context Hub](/langsmith/javascript/managed-agents-context-hub) 模型以获取指令、技能和记忆。
4. 启动特定语言的LangGraph开发服务器。
5. 在 Studio 中打开代理。

本地开发不会创建或更新托管部署。

## 跟踪本地运行

`mda dev` 将跟踪发送到代理的**本地**环境。项目名称为`{name}-local`，取自您传递给`define_deep_agent`或`defineDeepAgent`的`name`。

LangSmith 拒绝这些跟踪，直到代理记录存在。 [⟦T16⟧](/langsmith/javascript/managed-agents-deploy) 创建该记录。 `mda dev` 本身则不然。

在依赖本地跟踪之前，请在 UI 或 API 中使用相同的标识符运行 [create the agent](/langsmith/create-an-agent) 一次，或者运行 `mda deploy` 一次。当跟踪被拒绝时，工作室聊天仍然有效。

## 配置本地服务器

|旗帜|使用|
| - | - |
| `--port PORT` |设置本地服务器端口。 |
| `--hostname HOSTNAME` |设置服务器侦听的主机名。 |
| `--no-browser` |启动服务器而不自动打开 Studio。 |
| `--no-reload` |禁用LangGraph开发服务器的热重载。 |
| `--no-schedules` |不要在本地服务器上创建项目的计划。 |

有关所有命令的详细信息，请参阅[⟦T24⟧ CLI reference](/langsmith/javascript/managed-agents-cli#develop-locally)。## 了解当地行为

`mda dev` 使用本地默认值使测试更容易：

* 如果代理使用身份，Studio 会自动提供本地测试用户。
* 如果配置的沙箱不可用，代理将使用临时本地文件夹。 CLI 打印文件夹路径。
* [Schedules](/langsmith/javascript/managed-agents-schedules) 在 Python 项目中本地运行。 `mda dev` 在本地服务器上为 `schedules/` 中的每个计划创建一个 cron 作业，因此计划运行就像在部署中一样。在迭代时传递 `--no-schedules` 来停止它们。 TypeScript 开发服务器不运行计划：`mda dev` 在启动时列出每个计划并警告它们在本地未处于活动状态。参见[Test schedules locally](/langsmith/javascript/managed-agents-schedules#test-schedules-locally)。

这些默认值与部署的代理不同。在生产中使用代理之前，请在开发部署中测试身份和沙箱行为。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-local-development.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。