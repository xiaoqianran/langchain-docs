<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Managed Deep Agents project structure | https://docs.langchain.com/langsmith/python/managed-deep-agents-project-structure -->

# 托管Deep Agents项目结构

了解托管Deep Agents的项目布局。

托管 Deep Agents 项目是一个普通的 Python 包，具有​​一个必需的根代理条目。其他路径要么是您导入的普通模块，要么是 MDA 发现的用于启用托管功能的文件和目录。

> [!注意]
>
> 托管 Deep Agents 位于 [LangSmith Cloud](/langsmith/cloud) 和 [Bring Your Own Cloud (BYOC)](/langsmith/byoc) 上的 [beta](/langsmith/release-stages)。使用托管 Deep Agents CLI 和 SDK v0.10 或更高版本进行 BYOC。

## 项目布局

```text Project layout theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}} theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
├── agent.py                        # Core agent definition

├── instructions.md                 # Managed context
├── skills/
│   └── <name>/
│       └── SKILL.md

├── tools/                          # Application code
│   └── mcp.py                      # MCP server declaration
├── middleware/

├── channels/                       # Managed configuration
│   └── <name>.py
├── schedules/
│   └── <name>.py
├── sandbox/
│   └── __init__.py
├── identity.py
├── memory.py

├── pyproject.toml                  # Dependencies
├── .env                            # Local and deploy secrets

└── evals/                          # Harbor workspace
    ├── harbor-job.json
    └── <task>/                     # Harbor task
        ├── Task.md
        ├── instruction.md
        ├── environment/
        └── tests/
```

唯一需要的文件是项目根目录下的 `agent.py`，其中包含名为 `agent` 的 [agent definition](/langsmith/python/managed-deep-agents-agent-definition)。它必须导出使用 `define_deep_agent` 创建的名为 `agent`。一个项目中仅使用一个代理条目。

## MDA 如何处理项目文件

* **托管上下文**：[⟦T8⟧](/langsmith/python/managed-deep-agents-instructions)定义系统提示符。 [⟦T9⟧](/langsmith/python/managed-deep-agents-skills) 下的每个目录都包含特定于任务的指令，例如 `SKILL.md` 和任何支持文件。 MDA 将 `instructions.md` 和 `skills/` 同步到 [Context Hub](/langsmith/python/managed-deep-agents-context-hub)。可选的 [durable memory](/langsmith/python/managed-deep-agents-memory) 也由 Context Hub 支持。

* **应用程序代码**：[⟦T13⟧](/langsmith/python/managed-deep-agents-tools)和[⟦T14⟧](/langsmith/python/managed-deep-agents-middleware)下的文件是普通的项目模块。从代理条目导入它们。其他本地模块的工作方式相同。* **托管配置**：某些路径在存在时启用功能。对于`channels/`和`schedules/`，只有直接子代是托管声明；嵌套模块不是。

  |路径|启用|
  | - | - |
  | `identity.py` | [Caller authentication](/langsmith/python/managed-deep-agents-identity) |
  | `memory.py` | [Durable memory](/langsmith/python/managed-deep-agents-memory) |
  | `channels/<name>.py` | [Messaging channels](/langsmith/python/managed-deep-agents-channels) |
  | `tools/mcp.py` | [MCP connectors](/langsmith/python/managed-deep-agents-mcp-connectors) |
  | `schedules/<name>.py` | [Cron schedules](/langsmith/python/managed-deep-agents-schedules) |
  | `sandbox/__init__.py` | [Sandbox filesystem and shell](/langsmith/python/managed-deep-agents-sandboxes) |

  `tools/` 包含普通模块，但有一个例外。 `tools/mcp.py` 是托管声明并导出模块级`mcp`。 `tools/` 下的所有其他模块都是您导入的应用程序代码。

* **依赖关系和秘密**：在`pyproject.toml`中声明依赖关系，这也设置了[deployment Python version](/langsmith/python/managed-deep-agents-deploy#set-the-python-version)。 MDA 在本地加载 `.env` 并将非保留值作为部署机密转发。保留的平台变量和`.env`文件不包含在构建存档中。欲了解更多信息，请参阅[Deploy a Managed Deep Agent](/langsmith/python/managed-deep-agents-deploy)。

* **评估**：托管 Deep Agents [evals](/langsmith/python/managed-deep-agents-evals) 是 Harbor 评估。运行 `mda evals init -i` 并使用编码代理和 `langchain-eval-engineering` 技能开发任务。生成的运行时文件保留在 `.mda/evals/` 下，并且不包含在已部署的代理构建中。

## 共享项目外部的代码

构建仅复制项目目录。要使用同级目录中的包，请将其声明为本地依赖项：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add ../shared
```

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from shared import helper
```将共享代码放在自己的包中。它的`pyproject.toml`需要`[project]`和`[build-system]`：

```toml ../shared/pyproject.toml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
[project]
name = "shared"
version = "0.1.0"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

MDA 将包复制到构建中。 `mda dev` 会在您编辑时重新加载，并且 `mda deploy` 会传送它。

## 后续步骤

> [卡][Quickstart](/langsmith/python/managed-deep-agents-quickstart)
>
> 使用 `mda` CLI 创建并部署您的第一个托管深度代理。

> [卡][Daily digest](/langsmith/python/managed-deep-agents-tutorial)
>
> 将持久记忆和每日日程添加到快速入门研究助手中。

> [卡][Design agent template](/langsmith/python/managed-deep-agents-design-agent)
>
> 将每个根文件映射到 MDA 功能的完整项目。

> [卡][Paid media agent template](/langsmith/python/managed-deep-agents-paid-media-agent)
>
> 将每个根文件映射到 MDA 功能的完整项目。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-deep-agents-project-structure.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。