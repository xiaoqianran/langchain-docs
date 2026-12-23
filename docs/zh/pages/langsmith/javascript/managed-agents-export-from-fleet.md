<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Export a Studio agent | https://docs.langchain.com/langsmith/javascript/managed-agents-export-from-fleet -->

# 导出 Studio 代理

将无代码 Studio 或 Fleet 代理导出到 Python 或 TypeScript LangSmith 托管代理项目。

将代理 [built in LangSmith Studio](/langsmith/build-an-agent) 导出到 Python 或 TypeScript [LangSmith Managed Agents](/langsmith/javascript/managed-agents-overview) 项目。原代理保持不变。

当您需要添加自定义工具或中间件、跟踪 Git 中的更改或在部署之前进行本地测试时进行导出。

此工作流程还支持[Fleet agents](/langsmith/fleet/index)。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 先决条件

* 已保存的代理并可以访问其LangSmith工作区。
* [LangSmith Managed Agents CLI](/langsmith/javascript/managed-agents-cli#install)。
* 模型提供商和工具凭据。

> [!注意]
>
> 导出需要 Managed Agents CLI v0.10.7 或更高版本。

## 导出代理

> [选项卡] 从 LangSmith 开始
>
> 从 Studio 导出：
>
> 1. 在LangSmith Studio中打开保存的代理。
> 2. 选择 **编辑** 旁边的 **继续代码**。仅当您对代理拥有**编辑**权限时，**继续代码**才会出现。
> 3. 选择**为您**。复制 **创建项目** 下的命令并在终端中运行它。
>
> ![For you tab in the Continue in code popover, showing the Create Project and Deploy commands.](https://mintcdn.com/langchain-5e9cc07a/thS4HkS_3Rt77iD3/images/managed-agents-studio-export-pane.png?fit=max\&auto=format\&n=thS4HkS_3Rt77iD3\&q=85\&s=d3a64e35e37a6d3762dc921724448e5a)> [选项卡] 从 CLI 导出
>
> 运行适合您项目语言的命令：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npx managed-deepagents init my-agent \
>   --from '<AGENT_ID>' --workspace-id '<WORKSPACE_ID>'
> ```
>
> 使用 Studio 命令中的值，或查找：
>
> * **代理 ID**：代理的 [code snippets](/langsmith/fleet/code#1-get-the-agent-id-and-url)。
>
> * **工作区 ID**：**设置** > **常规**。
>
>> [!注意]
>>
>> 如果您的工作区不在 GCP US 中，请在运行命令之前将 `LANGSMITH_ENDPOINT` 设置为您所在区域的 API URL。参见[Select a SaaS region](/langsmith/javascript/managed-agents-deploy#select-a-saas-region)。
>
> 出现提示时登录，或设置 `LANGSMITH_API_KEY`。

## 查看生成的项目

在运行项目之前阅读`FLEET_EXPORT.md`。它列出了遗漏、警告、所需的连接和部署后步骤。|机队配置|导出结果 |
| - | - |
|说明及代理定义| `instructions.md` 和 `agent.py` 或 `agent.ts`。 |
|技能和子代理|本地文件和定义。链接的工作空间技能成为静态副本；内置的运行时技能被省略。 |
|工具和连接|映射声明。按照报告配置连接。舰队内置工具被省略。 |
|中间件和护栏 |未出口。跑步前更换护栏。 |
|频道 |一个新的自定义 Slack 应用程序。共享舰队 Slack、Gmail、Outlook 和 Teams 渠道被省略。 |
|沙盒|支持的声明，没有实时文件。查看访问配置文件和运行时警告。 |
|时间表|未出口。该报告列出了您的帐户可见的内容。 |
|内存| `fleet_export_files/memories/` 下的声明和所有保存的文件。按照报告的指示部署后上传文件。 |

Fleet 的内置技能为演示和图表等任务提供指导，而不是核心代理功能。导出的代理仍然可以使用合适的工具执行这些任务，而无需 Fleet 的工作流程和格式指导。新部署从空内存开始。 `mda deploy`不上传内存内容； `fleet_export_files/` 被排除在 Git 之外，因为它可以包含私有数据。

导出是快照，而不是实时同步。在部署之前测试模型替换、工具和其他报告的差异。

## 配置项目环境

导出不会将源工作区和端点保存在新项目的`.env`中。要继续使用它们，请添加：

```bash .env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
LANGSMITH_ENDPOINT="<LANGSMITH_ENDPOINT>"
LANGSMITH_WORKSPACE_ID="<WORKSPACE_ID>"
```

将任何直接提供商凭据添加到`.env`。网关型号使用[workspace provider secrets](/langsmith/llm-gateway-provider-authentication#add-a-provider-key)。有关浏览器登录、API 密钥和凭据优先级，请参阅 [CLI authentication](/langsmith/javascript/managed-agents-cli#authentication)。

使用托管代理 CLI v0.11.3 或更高版本，使用浏览器登录或用户拥有的 API 密钥来设置 LangSmith 托管的 Slack 应用程序。您可以使用服务密钥重新部署现有的 Slack 通道。参见[Deploy the agent to Slack](/langsmith/javascript/managed-agents-channels-slack#deploy-the-agent)。

> [!警告]
>
> 不要提交`.env`。

## 运行并部署

按照[Develop locally](/langsmith/javascript/managed-agents-cli#develop-locally)安装依赖并测试项目，然后[deploy it](/langsmith/javascript/managed-agents-deploy)。在指定阶段完成`FLEET_EXPORT.md`中的连接和内存上传步骤。部署导出的项目使您可以独立于原始代理来管理其自己的[Agent Server](/langsmith/agent-server)。首次部署时使用未使用的代理名称：部署现有名称会更新该代理服务器。对话、跟踪、共享权限和保存的工具登录信息不会转移。

> [!警告]
>
> 原始代理及其自动化保持活动状态。检查时间表和频道以避免重复操作。导出的自定义 Slack 应用程序与 Fleet 的应用程序是分开的，暂停的源 Slack 通道会导出为活动通道。当准备好阻止舰队应答时，删除原始频道。

## 另请参阅

* [Use Fleet agents in code](/langsmith/fleet/code)：远程调用现有代理或使用基于ZIP的Python导出。
* [LangSmith Managed Agents CLI reference](/langsmith/javascript/managed-agents-cli)：初始化、开发和部署项目。
* [Connections](/langsmith/javascript/managed-agents-connections)：配置工具凭证。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-export-from-fleet.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。