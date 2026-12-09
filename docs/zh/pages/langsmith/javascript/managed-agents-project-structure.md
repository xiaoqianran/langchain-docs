<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Managed Agents project structure | https://docs.langchain.com/langsmith/javascript/managed-agents-project-structure -->

# 托管代理项目结构

了解 LangSmith 托管代理的项目布局。

托管代理项目是一个普通的 TypeScript 包，具有​​一个必需的根代理条目。其他路径要么是您导入的普通模块，要么是托管代理发现的用于启用托管功能的文件和目录。

> [!注意]
>
> LangSmith 托管代理位于 [LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance) 上的 [beta](/langsmith/release-stages)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 项目布局

```text Project layout theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
├── agent.ts | agent.tsx            # Core agent definition

├── instructions.md                 # Managed context
├── skills/
│   └── <name>/
│       └── SKILL.md

├── tools/                          # Application code
│   └── mcp.ts                      # MCP server declaration
├── middleware/

├── channels/                       # Managed configuration
│   └── <name>.ts
├── schedules/
│   └── <name>.ts
├── sandbox/
│   └── index.ts
├── identity.ts
├── memory.ts

├── package.json                    # Dependencies
├── .env                            # Local and deploy secrets

└── evals/                          # Harbor workspace
    ├── harbor-job.json
    └── <task>/                     # Harbor task
        ├── Task.md
        ├── instruction.md
        ├── environment/
        └── tests/
```

唯一需要的文件是项目根目录下的`agent.ts` 或`agent.tsx`，其中包含名为`agent` 的[agent definition](/langsmith/javascript/managed-agents-agent-definition)。它必须导出使用 `defineDeepAgent` 创建的名为 `agent`。一个项目中仅使用一个代理条目。

上面的布局显示了常见的 `.ts` 名称。 TypeScript 托管声明还接受受支持的 `.tsx`、`.mts` 或 `.cts` 变体。

## LangSmith Managed Agents 如何处理项目文件

* **托管上下文**：[⟦T14⟧](/langsmith/javascript/managed-agents-instructions)定义系统提示符。 [⟦T15⟧](/langsmith/javascript/managed-agents-skills) 下的每个目录都包含特定于任务的指令，例如 `SKILL.md` 和任何支持文件。托管代理将 `instructions.md` 和 `skills/` 同步到 [Context Hub](/langsmith/javascript/managed-agents-context-hub)。可选的 [durable memory](/langsmith/javascript/managed-agents-memory) 也由 Context Hub 支持。* **应用程序代码**：[⟦T19⟧](/langsmith/javascript/managed-agents-tools)和[⟦T20⟧](/langsmith/javascript/managed-agents-middleware)下的文件是普通的项目模块。从代理条目导入它们。

* **托管配置**：某些路径在存在时启用功能。对于`channels/`和`schedules/`，只有直接子代是托管声明；嵌套模块不是。

  |路径|启用|
  | - | - |
  | `identity.ts` | [Caller authentication](/langsmith/javascript/managed-agents-identity) |
  | `memory.ts` | [Durable memory](/langsmith/javascript/managed-agents-memory) |
  | `channels/<name>.ts` | [Messaging channels](/langsmith/javascript/managed-agents-channels) |
  | `tools/mcp.ts` | [MCP connectors](/langsmith/javascript/managed-agents-mcp-connectors) |
  | `schedules/<name>.ts` | [Cron schedules](/langsmith/javascript/managed-agents-schedules) |
  | `sandbox/index.ts` | [Sandbox filesystem and shell](/langsmith/javascript/managed-agents-sandboxes) |

  `tools/` 包含普通模块，但有一个例外。 `tools/mcp.ts` 是一个托管声明，并导出名为 `mcp`。 `tools/` 下的所有其他模块都是您导入的应用程序代码。

* **依赖关系和秘密**：在`package.json`中声明依赖关系。托管代理在本地加载 `.env` 并将非保留值作为部署机密转发。保留的平台变量和`.env`文件不包含在构建存档中。有关更多信息，请参阅[Deploy a Managed Agent](/langsmith/javascript/managed-agents-deploy)。

* **评估**：托管代理 [evals](/langsmith/javascript/managed-agents-evals) 是 Harbor 评估。运行 `mda evals init -i` 并使用编码代理和 `langchain-eval-engineering` 技能开发任务。生成的运行时文件保留在 `.mda/evals/` 下，并且不包含在已部署的代理版本中。

## 共享项目外部的代码构建仅复制项目目录。 To use a package from a sibling directory, declare it as a local dependency:

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install ../shared
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm add ../shared
```

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { helper } from "@acme/shared";
```

将共享代码放在自己的包中。 Its `package.json` needs a `name` and a `main` or `exports` entry, which can point to `.ts` files:

```json ../shared/package.json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "@acme/shared",
  "main": "./index.ts"
}
```

LangSmith Managed Agents copies the package into the build. `mda dev` reloads when you edit it, and `mda deploy` ships it.

## 后续步骤

> [卡][Quickstart](/langsmith/javascript/managed-agents-quickstart)
>
> Create and deploy your first Managed Agent with the `mda` CLI.

> [卡][Patterns](/langsmith/javascript/managed-agents-patterns)
>
> 将内存、计划、Slack 通道和异步子代理合并到工作代理中。

> [卡][Design agent template](/langsmith/javascript/managed-agents-design-agent)
>
> A complete project that maps each root file to an LangSmith Managed Agents capability.

> [卡][Persistent Agent template](https://github.com/langchain-samples/Persistent-Agent)
>
> A complete project that maps each root file to a Managed Agents capability.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-project-structure.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。