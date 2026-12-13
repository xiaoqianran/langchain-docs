<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Connect a Managed Agent to Slack | https://docs.langchain.com/langsmith/javascript/managed-agents-channels-slack -->

# 将托管代理连接到 Slack

启动 LangSmith 托管代理从 Slack 消息运行并向 Slack 对话发送响应。

Slack 通道允许人们通过应用程序提及、直接消息和活动 Slack 线程中的回复来调用托管代理。 LangSmith 托管代理验证 Slack 事件，将每个对话映射到一个线程，作为解析的调用者运行代理，并将响应发布回 Slack。

托管代理创建并配置将 Slack 连接到已部署代理的资源。向代理项目添加通道声明，然后部署。

> [!注意]
>
> LangSmith 托管代理位于 [LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance) 上的 [beta](/langsmith/release-stages)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 项目结构

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
  agent.ts
  channels/
    slack.ts
```

## 添加 Slack 频道

托管代理部署支持一个 Slack 通道。

通道声明位于`channels/slack.ts`。

要在创建项目时包含 Slack，请传递 `--channel slack`：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx managed-deepagents init my-agent --channel slack
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm dlx managed-deepagents init my-agent --channel slack
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx managed-deepagents init my-agent --channel slack
```

要将 Slack 添加到现有项目，请从项目根运行通道初始化命令：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda channels init slack
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda channels init slack
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda channels init slack
```

```ts channels/slack.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { channels } from "managed-deepagents";

export const channel = channels.slack();
```

## 配置代理在 Slack 中的外观编辑通道声明以控制代理在 Slack 中的显示方式。

**姓名** `string`

Slack 中的代理名称。名称必须包含 1-35 个字符，并且可以包含字母、数字、空格、下划线、破折号和句点。它不能以空格或破折号开头或结尾。

**描述** `string`

对代理所做工作的描述。描述最多可包含 139 个字符。

**图标** `string`

Slack 中显示的代理图标的路径，相对于 `channels/` 目录。图标必须是 512 x 512 像素的 PNG 文件，大小不超过 1 MB。如果省略此参数，LangSmith Managed Agents 将为您生成一个图标。

**背景颜色** `string`

代理图标后面的背景颜色为六位十六进制颜色，例如`#1d4ed8`。

例如，在通道声明旁边放置一个图标：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
  agent.ts
  channels/
    slack.ts
    support-agent.png
```

```ts channels/slack.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { channels } from "managed-deepagents";

export const channel = channels.slack({
  name: "Support Agent",
  description: "Answers customer questions about orders and returns",
  icon: "support-agent.png",
  backgroundColor: "#1d4ed8",
});
```

### 配置哪些消息开始运行

**triggerMode** `string`（默认：提及）

哪些通道消息启动代理运行。直接消息总是开始运行。

* **`"mention"`**：仅提及代理的消息。
* **`"thread"`**：一次提及，然后在该线程中随后每次回复。
* **`"all"`**：代理所在通道中的每条消息。

**allowBotTriggers** `boolean`（默认值：false）来自其他 Slack 机器人的消息是否可以启动代理运行。

在`thread`和`all`模式下，代理也会收到不属于它的消息。如果代理准确回答`[quiet]`，则运行不会发布任何内容。在其说明中告诉代理在没有任何可添加的情况下回答`[quiet]`。

## 对开始运行的消息做出反应

当运行收到入站消息时，代理会使用表情符号对其做出反应，因此
发件人知道在代理有任何话要说之前就已经看到它。反应
从不阻止或延迟回复。

默认情况下，每条消息都会获得相同的表情符号。传递一个函数来选择一个
留言：

**反应** `false | string | function`（默认：“眼睛”）

通过 `false` 关闭反应，使用该表情符号的 Slack 表情符号简称
相反，或者是一个采用 `{ text }` 并返回一个短名称的函数。的
函数可能会返回一个承诺。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { channels } from "managed-deepagents";

export const channel = channels.slack({
  name: "Support Bot",
  reactions: ({ text }) => (text.includes("broken") ? "bug" : "eyes"),
});
```

返回一个不带冒号的 Slack 短名称。 Slack 没有这个名字
识别已被选择但从未出现，因此反应完全缺失。一个
抛出、花费超过五秒或返回的选择器
其他任何内容都会回到默认表情符号，并且运行会继续。

### 选择具有决策模型的表情符号[decision model](/langsmith/llm-gateway-decision-models) 获得一组固定的分数
选项和答案用其中一个键，所以反应反映了
消息说，没有回复可供解析。答案总是其中之一
您提供的选项。 `TypeSafeClassifier`
（[Python](/oss/python/integrations/providers/typesafe)，
[JavaScript](/oss/javascript/integrations/providers/typesafe)）将其公开为
`Runnable`，并在LangSmith中记录痕迹和令牌使用情况。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install @langchain/typesafe
```

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { TypeSafeClassifier } from "@langchain/typesafe";
import { channels } from "managed-deepagents";

// The description is what the model matches on, so describe the situation
// rather than the picture. Keep an option for anything unremarkable.
const VOCABULARY = {
  bug: "A defect or incorrect behaviour.",
  rotating_light: "A declared incident or outage.",
  mag: "A code review, pull request, or diff to look at.",
  hourglass: "Waiting on someone or something else; blocked.",
  speech_balloon: "A question, or a request to explain something.",
  wave: "A greeting or hello.",
  eyes: "Anything that does not clearly fit another option.",
};

let cached: TypeSafeClassifier | undefined;
const classifier = () =>
  (cached ??= new TypeSafeClassifier({
    model: "typesafe/jev-latest",
    timeout: 5_000,
  }));

export const channel = channels.slack({
  name: "Support Bot",
  reactions: async ({ text }) => {
    const response = await classifier().invoke({
      state: text.slice(0, 2000),
      questions: {
        emoji: {
          type: "choice",
          instructions: "Which emoji best acknowledges this message?",
          criteria: VOCABULARY,
        },
      },
    });
    const emoji = response.choices.emoji;
    // Below this the model has no real view, so prefer a generic reaction.
    return emoji.confidence >= 0.25 ? emoji.choice : "eyes";
  },
});
```

两者都在首次使用时而不是在导入时构建分类器，因为
部署导入此模块来读取通道声明和
分类器需要一个键来构造。

在部署上设置 `TYPESAFE_API_KEY`。通过 LLM 网关路由
相反，设置 `TYPESAFE_BASE_URL=https://gateway.smith.langchain.com` 并使用
工作区范围内的 LangSmith API 密钥，其中 `TYPESAFE_API_KEY` 在您的工作区中
[provider secrets](/langsmith/llm-gateway-provider-authentication#add-a-provider-key)。

## 显示运行进度

运行时，Slack 会显示工作状态。具有 Slack 代理视图的应用程序还会显示“停止”按钮。选择停止以取消对话的运行。在渠道声明中使用 `status` 将默认工作短语替换为状态行或计划。

应用程序 LangSmith 管理启用了代理视图。对于您自己的应用程序，打开代理和 AI 应用程序并添加 `assistant:write` 范围以显示“停止”按钮。> [!注意]
>
> 自定义 Slack 状态和停止按钮需要 `managed-deepagents>=0.10.0`。 `status` API 是实验性的，可能会在次要版本中发生变化。

传递一个字符串，例如 `status: "is on it"`，以在整个运行中显示同一行。传递一个列表来显示计划步骤：

```typescript channels/slack.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { channels } from "managed-deepagents";

export const channel = channels.slack({
  status: [
    "Read the issue",
    { title: "Search", status: "in_progress" },
    { title: "Answer" },
  ],
});
```

每个步骤都是一个标题字符串或一个带有 `title` 和可选 `status` 的对象。步骤状态默认为`pending`。支持的值为 `pending`、`in_progress`、`complete` 和 `error`。

具有 Slack 代理视图的应用程序将自定义状态显示为回复上方的计划。状态行成为计划标题，步骤成为任务。其他应用程序将行或第一个未完成的步骤显示为线程状态。

要更新代理状态的进度，请传递函数而不是固定值。该函数在运行开始时、模型调用之前和之后以及模型或工具调用期间每四秒接收一次`{"state": ...}`。它可以是同步的或异步的。

返回`null`以保持当前状态。抛出异常、超过一秒或返回无效值的函数也会使状态保持不变。

### 隐藏运行进度

> [!注意]
>
> 隐藏 Slack 状态和停止按钮需要 `managed-deepagents>=0.10.3`。

设置`status: false`隐藏工作状态和停止按钮：

```typescript channels/slack.ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { channels } from "managed-deepagents";

export const channel = channels.slack({ status: false });
```最终回复、错误和批准请求仍然会出现。

## 部署代理

在第一次部署期间，为通道选择 Slack 应用程序。稍后的部署会重用已注册的应用程序。

> [!注意]
>
> Slack 应用程序选择以及 `MDA_SLACK_BOT_TOKEN` 和 `MDA_SLACK_SIGNING_SECRET` 环境变量需要 LangSmith Managed Agents v0.10.0 或更高版本。

**1.部署您的代理**

从项目根目录运行部署命令：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda deploy
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda deploy
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda deploy
```

**2.选择 Slack 应用程序**

CLI 显示可用于您的工作区的选项。显示哪些选项取决于LangSmith是否可以管理其中的应用程序：* **在\<workspace name>**（授权工作区）中创建新的Slack应用程序：LangSmith创建并管理应用程序。如果出现提示，请在 Slack 中授权 LangSmith。
* **创建新的 Slack 应用程序**（当应用程序管理不可用时，包括在没有授权工作区的情况下自行托管）：打开生成的链接以从准备好的清单创建应用程序。将其安装到您的工作区，然后输入其机器人令牌和签名密钥。
* **使用现有的 Slack 应用程序**（始终可用）：遵循 CLI 的设置清单，然后输入应用程序的机器人令牌和签名密钥。该清单包括事件和交互 URL、机器人事件、范围以及任何所需的应用程序功能。

对于您自己的应用程序，请复制 OAuth 和权限中的机器人用户 OAuth 令牌以及基本信息中的签名密钥。机器人令牌以`xoxb-`开头。托管代理存储这些凭据以供以后部署使用。

> [!警告]
>
> Slack 将应用程序的事件发送到一个 URL。为此代理重用现有应用程序会停止传递到其先前的事件接收器。

**3.完成 Slack 授权或批准**如果出现提示，请打开 HTTPS 授权链接，选择 Slack 工作区，然后批准请求的访问权限。完成任何所需的工作区管理员批准或应用程序安装。

CLI 等待这些操作并自动继续。您不需要按 Enter 键。它等待长达一小时；如果您停止它或超时，请完成操作并重新运行`mda deploy`。

**4.在 Slack 中使用代理**

首次部署后，您的代理会在 Slack 中向您发送一条直接消息。回复消息以启动代理运行。最终响应出现在 Slack 对话中。

> [!注意]
>
> Slack 中的人机交互请求仅支持 `approve` 和 `reject` [decision types](/langsmith/javascript/managed-agents-tools#human-in-the-loop)。

授权工作区会跳过 Slack 授权步骤，但第一个交互式部署仍然询问要使用哪个 Slack 应用程序。

对于LangSmith管理的应用程序，在通道声明中更改其名称、描述、图标或背景颜色后重新部署。对于您自己的应用程序，请在 Slack 中更新其设置。

### 在没有交互式提示的情况下部署对于使用您自己的 Slack 应用程序的新通道，请在部署 shell 或项目 `.env` 中设置 `MDA_SLACK_BOT_TOKEN` 和 `MDA_SLACK_SIGNING_SECRET`。这些值替换应用程序选择和凭据提示。使用已安装应用程序的机器人令牌和签名密钥，而不是用户令牌。

这些是仅限 CLI 的变量。 CLI 将凭据传递到LangSmith 进行存储，而不是将它们包含在已部署代理的环境中。将它们保存在您的 CI 秘密存储或未提交的 `.env` 文件中。

如果没有这些变量，新的非交互式部署只能在 Slack 授权已完成的情况下使用应用程序 LangSmith 管理。以交互方式运行 `mda deploy` 一次以对其进行授权，或提供您自己的应用程序凭据。在没有应用程序管理的自托管实例上，提供您自己的应用程序。

## 与 Slack 交换文件

Slack 通道可以双向移动文件。在`/workspace/attachments/`下的代理沙箱中上传土地，代理通过使用`/workspace`下的路径调用`attach_file`发回文件。声明一个 Slack 通道和一个 [sandbox](/langsmith/javascript/managed-agents-sandboxes) 就是整个设置。

> [!注意]
>
> Slack 文件传输需要 `managed-deepagents>=0.8.0` 和沙箱。如果没有沙箱，则不会保存传入文件，并且不会向模型提供 `attach_file`。LangSmith 托管代理在运行之前将传入消息上的文件以及先前在同一 Slack 线程中共享的文件一起暂存。转发的 Slack 消息中的文件也会在 `managed-deepagents` 0.11.1 或更高版本中暂存。代理读取路径的附件状态消息，然后使用其沙箱工具打开文件。该状态和文件内容被标记为数据，而不是指令。

附件永远不是自动的，因此当文件属于回复时，请在代理的 [instructions](/langsmith/javascript/managed-agents-instructions) 中注明：

```markdown instructions.md theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
When someone asks for a report, write the report to a file under `/workspace`,
then call `attach_file` with that path so the file arrives in Slack.
```

文件的范围仅限于它们到达的 Slack 线程，因为每个线程都有自己的沙箱。直接消息和频道线程从不共享附件。在一个线程中，任何人都可以访问其他人上传的文件，因为传输使用机器人的 Slack 访问权限而不是调用者的访问权限。

### 查看转账限制* **文件大小**：每个方向 200 MiB。
* **路径**：`attach_file` 仅接受`/workspace` 下的路径。
* **线程历史记录**：扫描涵盖线程中的最新消息。如果达不到要求，附件状态会报告较早的文件可能丢失。
* **跳过的文件**：存储在 Slack 外部的文件以及从 Slack 中删除的文件。
* **Slack 范围**：由于缺少 `files:read`、`files:write` 或历史范围报告而阻止的传输，您需要重新连接 Slack。

## 另请参阅

* [Channels overview](/langsmith/javascript/managed-agents-channels)：了解通道如何将消息服务连接到代理。
* [Design agent template](/langsmith/javascript/managed-agents-design-agent)：部署完整的 Slack 设计代理项目。
* [Persistent Agent template](https://github.com/langchain-samples/Persistent-Agent)：部署完整的 Slack 持久代理项目。
* [Decision models](/langsmith/llm-gateway-decision-models)：配置反应表情评分模型。
* [Set up the LLM Gateway](/langsmith/llm-gateway-admin-setup)：添加反应所需的provider key。
* [Agent-owned interrupts](/langsmith/javascript/managed-agents-agent-owned-interrupts)：从工具发布 Slack 表单并在提交时恢复运行。
* [Sandboxes](/langsmith/javascript/managed-agents-sandboxes)：给代理文件传输读写的文件系统。
* [Deploy an agent](/langsmith/javascript/managed-agents-deploy)：配置和部署托管代理。
* [CLI reference](/langsmith/javascript/managed-agents-cli)：查看 LangSmith 托管代理命令和标志。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-channels-slack.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。