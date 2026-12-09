<!-- langchain-docs: Managed Agents project structure | https://docs.langchain.com/langsmith/python/managed-agents-project-structure -->

# Managed Agents project structure

Understand the project layout for LangSmith Managed Agents.

A LangSmith Managed Agents project is a normal Python package with one required root agent entry. Other paths are either ordinary modules you import, or files and directories that Managed Agents discovers to enable managed capabilities.

> [!NOTE]
>
> LangSmith Managed Agents is in [beta](/langsmith/release-stages) on [LangSmith Cloud](/langsmith/cloud), [Bring Your Own Cloud (BYOC)](/langsmith/byoc), and [self-hosted LangSmith v0.18 or later](/langsmith/python/managed-agents-deploy#select-a-self-hosted-instance). Use Managed Agents CLI and SDK v0.10 or later for BYOC and v0.11 or later for self-hosted.

## Project layout

```text Project layout theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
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

The only required file is `agent.py` at the project root containing the [agent definition](/langsmith/python/managed-agents-agent-definition) as a named `agent`. It must export a named `agent` created with `define_deep_agent`. Use only one agent entry in a project.

## How LangSmith Managed Agents handles project files

* **Managed context**: [`instructions.md`](/langsmith/python/managed-agents-instructions) defines the system prompt. Each directory under [`skills/`](/langsmith/python/managed-agents-skills) contains task-specific instructions, such as a `SKILL.md` and any supporting files. Managed Agents syncs both `instructions.md` and `skills/` to [Context Hub](/langsmith/python/managed-agents-context-hub). Optional [durable memory](/langsmith/python/managed-agents-memory) is also backed by Context Hub.

* **Application code**: Files under [`tools/`](/langsmith/python/managed-agents-tools) and [`middleware/`](/langsmith/python/managed-agents-middleware) are ordinary project modules. Import them from the agent entry. Other local modules work the same way.

* **Managed configuration**: Certain paths enable capabilities when present. For `channels/` and `schedules/`, only direct children are managed declarations; nested modules are not.

  | Path | Enables |
  | - | - |
  | `identity.py` | [Caller authentication](/langsmith/python/managed-agents-identity) |
  | `memory.py` | [Durable memory](/langsmith/python/managed-agents-memory) |
  | `channels/<name>.py` | [Messaging channels](/langsmith/python/managed-agents-channels) |
  | `tools/mcp.py` | [MCP connectors](/langsmith/python/managed-agents-mcp-connectors) |
  | `schedules/<name>.py` | [Cron schedules](/langsmith/python/managed-agents-schedules) |
  | `sandbox/__init__.py` | [Sandbox filesystem and shell](/langsmith/python/managed-agents-sandboxes) |

  `tools/` holds ordinary modules with one exception. `tools/mcp.py` is a managed declaration and exports a module-level `mcp`. Every other module under `tools/` is application code you import.

* **Dependencies and secrets**: Declare dependencies in `pyproject.toml`, which also sets the [deployment Python version](/langsmith/python/managed-agents-deploy#set-the-python-version). Managed Agents loads `.env` locally and forwards non-reserved values as deployment secrets. Reserved platform variables and `.env` files are not included in the build archive. For more information, see [Deploy a Managed Agent](/langsmith/python/managed-agents-deploy).

* **Evals**: Managed Agents [evals](/langsmith/python/managed-agents-evals) are Harbor evals. Run `mda evals init -i` and develop tasks with a coding agent and the `langchain-eval-engineering` skill. Generated runtime files stay under `.mda/evals/` and are not included in the deployed agent build.

## Share code from outside the project

The build copies only the project directory. To use a package from a sibling directory, declare it as a local dependency:

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add ../shared
```

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from shared import helper
```

Put the shared code in its own package. Its `pyproject.toml` needs `[project]` and `[build-system]`:

```toml ../shared/pyproject.toml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
[project]
name = "shared"
version = "0.1.0"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

LangSmith Managed Agents copies the package into the build. `mda dev` reloads when you edit it, and `mda deploy` ships it.

## Next steps

> [card] [Quickstart](/langsmith/python/managed-agents-quickstart)
>
> Create and deploy your first Managed Agent with the `mda` CLI.

> [card] [Patterns](/langsmith/python/managed-agents-patterns)
>
> Combine memory, schedules, Slack channels, and async subagents into working agents.

> [card] [Design agent template](/langsmith/python/managed-agents-design-agent)
>
> A complete project that maps each root file to an LangSmith Managed Agents capability.

> [card] [Persistent Agent template](https://github.com/langchain-samples/Persistent-Agent)
>
> A complete project that maps each root file to a Managed Agents capability.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-project-structure.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).