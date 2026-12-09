<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Evaluate Managed Agents | https://docs.langchain.com/langsmith/javascript/managed-agents-evals -->

# 评估托管代理

使用编码代理和 langchain 评估工程技能为 LangSmith 托管代理开发 Harbor 评估。

LangSmith 托管代理评估是 [Harbor](https://www.harborframework.com/docs/tasks) 任务。使用具有[⟦T9⟧ skill](https://github.com/langchain-ai/langchain-skills/blob/main/skills/langchain-eval-engineering/SKILL.md)的编码代理来检查项目，起草任务规范供您审阅，并在`evals/`下编写完整的任务。

Managed Agents 初始化 Harbor 工作区。 Harbor 在隔离环境中针对每个任务运行托管代理并记录结果。

> [!注意]
>
> LangSmith 托管代理位于 [beta](/langsmith/release-stages)、[LangSmith Cloud](/langsmith/cloud)、[Bring Your Own Cloud (BYOC)](/langsmith/byoc) 和 [self-hosted LangSmith v0.18 or later](/langsmith/javascript/managed-agents-deploy#select-a-self-hosted-instance)。对于 BYOC，使用托管代理 CLI 和 SDK v0.10 或更高版本；对于自托管，使用 v0.11 或更高版本。

## 先决条件

在评估之前，请确保您拥有：

* 使用 `mda init` 创建的 LangSmith 托管代理项目，或具有代理条目的现有项目。
* [⟦T12⟧](https://docs.astral.sh/uv/)，运行固定的Harbor版本和插件。
* [Docker](https://docs.docker.com/get-docker/)，Harbor 用于任务环境。
* 编码剂。支持特工技能的特工可以直接安装`langchain-eval-engineering`。对于其他代理，请在会话中提供技能说明。

## 添加`langchain-eval-engineering`技能[⟦T15⟧ skill](https://github.com/langchain-ai/langchain-skills/blob/main/skills/langchain-eval-engineering/SKILL.md) 引导编码代理发现代理、提出任务规范并构建经过审查的 Harbor 任务。要将其添加到当前项目，请运行：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx skills add langchain-ai/langchain-skills --skill langchain-eval-engineering --yes
```

您可以使用任何编码剂。

> [!提示]
>
> 要使用 [Deep Agents Code](/oss/deepagents/code/overview) (`dcode`)，请安装：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> curl -LsSf https://langch.in/dcode | bash
> ```
>
> 请参阅 [Deep Agents Code quickstart](/oss/deepagents/code/quickstart) 了解提供程序设置和交互使用。

## 使用编码代理开发评估

**1.初始化评估工作区**

从项目根目录运行：

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx mda evals init -i
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm exec mda evals init -i
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bunx mda evals init -i
```

交互式切换列出了检测到的编码代理，包括 Deep Agents Code、Claude Code、Codex 和 Cursor。选择代理会在项目目录中启动该代理并运行 eval-engineering 提示符。您还可以复制其他代理的提示，或退出并稍后返回。

初始化创建：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
my-agent/
├── evals/
│   └── harbor-job.json
└── .mda/
    └── evals/
        ├── runtime.json
        └── harbor-adapter/
```

`evals/harbor-job.json` 是用户拥有的。 LangSmith 托管代理仅在丢失时写入它，因此会保留以后的编辑。生成`.mda/evals/`下的文件。

**2.启动编码代理会话**

切换要求选定的编码代理安装`eval-engineering`技能，将其指向`langchain-eval-engineering`，并将其用于项目。如果您已添加该技能，请继续该会话。要求编码代理遵循技能的审核流程并使用托管代理任务布局：

使用 langchain-eval-engineering 技能开发 Harbor 评估

使用 langchain-eval-engineering 技能为此托管开发 Harbor 评估
代理。首先检查项目和现有评估。起草任务
规范并等待我的审核，然后再直接实施批准的任务
在 evals/\<task>/ 下。

与编码代理一起审查任务规范、任务说明、环境、验证者和可重用的项目知识。在您批准设计后，编码代理将编写可运行的任务。

**3.查看 Harbor 任务**

包含指令和测试的`evals/`的每个直接子级都是Harbor任务：

```text theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
evals/
├── harbor-job.json
└── <task>/
    ├── Task.md
    ├── instruction.md
    ├── task.toml
    ├── environment/
    │   └── Dockerfile
    └── tests/
        ├── test.sh
        └── <verifier>
```

`Task.md` 是经过人工审核的规范。 `instruction.md` 告诉代理要做什么。 Harbor构建任务环境，运行托管代理，然后运行`tests/test.sh`。验证者将数字奖励写入`/logs/verifier/reward.txt`或将数字指标写入`/logs/verifier/reward.json`。

完整的任务格式请参见[Harbor task documentation](https://www.harborframework.com/docs/tasks)。

**4.运行评估**

编码代理切换包括为项目和当前 shell 配置的命令。从项目根目录运行该命令。

在 macOS 或 Linux 上，它具有以下形式：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
HARBOR_LANGSMITH_DATASET=mda-my-agent-evals \
PYTHONPATH=.mda/evals/harbor-adapter \
uv run --env-file .env --python 3.12 --with 'harbor[langsmith]==0.21.0' harbor run \
  --config evals/harbor-job.json --yes \
  --plugin mda_harbor.job_plugin:MDAJobPlugin \
  --plugin mda_harbor.langsmith_plugin:LangSmithPlugin
```将 `my-agent` 替换为项目目录名称。生成的命令将填写名称并在 Windows 上使用 PowerShell 语法。

编辑代理后重新运行命令会拾取项目更改。

**5.检查结果**

打开Harbor结果：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv run --python 3.12 --with 'harbor[langsmith]==0.21.0' \
  harbor view .mda/evals/jobs
```

与您的编码代理一起审查失败的试验。当评估未测量预期行为时更新任务或验证程序。当评估暴露产品故障时更新托管代理，然后再次运行相同的 Harbor 命令。

## 编辑 Harbor 作业

编辑 `evals/harbor-job.json` 以更改数据集、尝试、并发、环境设置或代理环境变量。当您再次运行 `mda evals init` 时，LangSmith 托管代理会保留该文件。

## 记录LangSmith的运行情况

当`LANGSMITH_API_KEY`可用时，LangSmith插件将Harbor运行记录在由`HARBOR_LANGSMITH_DATASET`命名的数据集中。

## 另请参阅

* [CLI reference](/langsmith/javascript/managed-agents-cli)：查看`mda evals init` 和相关标志。
* [Deploy an agent](/langsmith/javascript/managed-agents-deploy)：在评估通过后部署代理。
* [Deep Agents Code quickstart](/oss/deepagents/code/quickstart)：安装并运行`dcode`。
* [Harbor integrations](/langsmith/harbor-integrations)：在LangSmith记录Harbor作业。
* [Harbor task documentation](https://www.harborframework.com/docs/tasks)：配置任务、环境和验证者。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/managed-agents-evals.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。