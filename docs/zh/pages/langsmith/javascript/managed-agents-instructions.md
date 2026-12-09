<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Add instructions to Managed Agents | https://docs.langchain.com/langsmith/javascript/managed-agents-instructions -->

# 向托管代理添加指令

在 instructions.md 中定义托管代理的系统提示。

指令定义永远在线的代理行为。它们构成了座席系统提示的核心。

> [!注意]
>
> LangSmith 托管代理位于 [LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance) 上的 [beta](/langsmith/release-stages)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

将代理指令放入项目根目录下的 `instructions.md` 中：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
  instructions.md
```

完整的项目布局请参见[Project structure](/langsmith/javascript/managed-agents-project-structure)。

## 添加说明

创建或修改 `instructions.md` 来定义代理的角色、行为、约束以及使用其工具的指导：

```markdown instructions.md theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Assistant

You are a helpful assistant.
```

LangSmith 托管代理会在每次运行时将指令插入代理的系统提示符中。
代理无法在运行时修改这些指令。

## 部署

当您运行 `mda deploy` 时，LangSmith 托管代理会将 `instructions.md` 同步到代理的 [Context Hub](/langsmith/javascript/managed-agents-context-hub)。

然后，您可以在 LangSmith UI 中编辑说明并将这些更改应用到代理。

最好将 `instructions.md` 文件保留在存储库中作为持久更改的事实来源，因为稍后的部署会再次同步项目副本。

有关同步哪些内容、不同步哪些内容以及如何从部署中打开存储库，请参阅[Context Hub](/langsmith/javascript/managed-agents-context-hub)。## 何时使用说明

|概念|角色 |加载时间 |
| - | - | - |
| **说明** |永远在线的系统提示 |每次跑步 |
| **[Skills](/langsmith/javascript/managed-agents-skills)** |特定任务的程序 |当代理选择他们时|
| **[Memory](/langsmith/javascript/managed-agents-memory)** |代理可以更新的知识 |当启用持久内存时 |

欲了解更多信息，请参阅[Project structure](/langsmith/javascript/managed-agents-project-structure)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-instructions.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。