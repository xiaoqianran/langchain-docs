<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: LangSmith CLI | https://docs.langchain.com/langsmith/langsmith-cli -->

# LangSmith CLI

从终端或编码代理查询和管理代理跟踪、运行、数据集、评估器、实验、见解和线程

LangSmith CLI 是一个用于查询和管理 LangSmith 数据的命令行工具。它是为开发人员和 AI 编码代理设计的，默认情况下输出人类可读的表格，并带有 `--format json` 脚本选项。当您需要对 LangSmith 数据进行脚本化访问时，例如批量导出、自动化或让编码代理直接访问您的 [traces, runs, and datasets](/langsmith/observability-concepts)，请使用它。

## 安装

```bash macOS / Linux (recommended) theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -fsSL https://cli.langsmith.com/install.sh | sh
```

```powershell Windows theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
irm https://cli.langsmith.com/install.ps1 | iex
```

```bash Homebrew theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
brew install langchain-ai/tap/langsmith-cli
```

```powershell Scoop theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
scoop install langsmith-cli
```

```bash GitHub Releases theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Download the latest binary for your platform:
# https://github.com/langchain-ai/langsmith-cli/releases
```

```bash PyPI theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# As a standalone tool
uv tool install langchain-langsmith-cli
pipx install langchain-langsmith-cli

# Into the current Python environment
pip install langchain-langsmith-cli
```

```bash Go install theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
go install github.com/langchain-ai/langsmith-cli/cmd/langsmith@latest
```

PyPI 包 `langchain-langsmith-cli` 提供与其他安装方法相同的预构建二进制文件，每个平台一个轮子。它通过任何 PyPI 代理安装，例如 JFrog Artifactory PyPI 远程存储库或 Nexus PyPI 代理，因此您可以将其安装在只能访问内部包索引的位置。

> [!警告]
>
> `pip install langsmith-cli` 安装不同的第三方软件包。请安装`langchain-langsmith-cli`。

随时升级：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith self-update
```

使用 `--dry-run` 标志即可预览更新而无需安装。`self-update` 替换了从安装脚本或 GitHub 版本安装的二进制文件。如果包管理器安装了 CLI，`self-update` 会保留二进制文件并打印要运行的命令：

|安装有 |升级命令 |
| - | - |
|自制| `brew upgrade langchain-ai/tap/langsmith-cli` |
|独家报道 | `scoop update langsmith-cli` |
| `uv tool install` | `uv tool upgrade langchain-langsmith-cli` |
| `pipx install` | `pipx upgrade langchain-langsmith-cli` |
| `pip install` | `python -m pip install --upgrade langchain-langsmith-cli`，CLI安装环境的Python |
| `uv pip install` | `uv pip install --python <python> --upgrade langchain-langsmith-cli` |
| `uv add`（uv 项目）| `uv lock --upgrade-package langchain-langsmith-cli && uv sync`，在项目中运行 |
| `go install` | `go install github.com/langchain-ai/langsmith-cli/cmd/langsmith@latest` |

无论如何，要替换二进制文件，请传递 `--force`。

> [!注意]
>
> 查询 [SmithDB](/langsmith/smithdb-sdk-migration) 支持的部署需要 LangSmith CLI `v0.2.44` 或更高版本。

## 验证

CLI 通过`--project` 或`LANGSMITH_PROJECT` 选择代理环境。 [Retrieve that environment's ⟦T75⟧](/langsmith/create-an-agent#use-an-environment-project) 并将其用于这些选项。名为 `project` 的命令（例如 `project list`）与每个代理环境后面的 [trace storage](/langsmith/observability-concepts#agents-and-environments) 一起使用，而不是与代理一起使用。

`langsmith auth login` 需要 LangSmith CLI `v0.2.30` 或更高版本。 `langsmith profile` 命令需要 LangSmith CLI `v0.2.26` 或更高版本。

推荐的本地设置是使用 OAuth 进行身份验证：> [!注意]
>
> `langsmith auth login` 也适用于来自 LangSmith CLI `v0.2.46` 及更高版本的自托管实例，前提是部署位于 LangSmith `0.16` 或更高版本上并启用了 OAuth 授权服务器（需要配置签名 JWKS）。参见[Self-hosted instances](#self-hosted-instances)。在早期部署中，或者没有签名 JWKS，请使用 API 密钥进行身份验证或创建 API 密钥配置文件。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith auth login
```

这将打开基于浏览器的授权流程，并将 OAuth 令牌存储在所选 [profile](/langsmith/profile-configuration) 下的 `~/.langsmith/config.json` 中。选择带有 `--profile` 或 `LANGSMITH_PROFILE` 的配置文件：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith auth login --profile dev
langsmith --profile dev project list
```

在无头环境中，传递 `--no-browser` 并手动打开打印的 URL：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith auth login --no-browser --workspace-id <workspace-id>
```

要管理保存的配置文件：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith profile list
langsmith profile create dev --workspace-id <workspace-id> --set-current
langsmith profile use dev
langsmith profile set-workspace <workspace-id>
```

有关完整配置文件配置参考，请参阅[Profile configuration](/langsmith/profile-configuration)。

您还可以直接使用 API 密钥进行身份验证。

将 [API key](/langsmith/create-account-api-key) 设置为环境变量：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_API_KEY="lsv2_..."
```

（可选）将代理环境设置为默认使用其`tracer_session_name`进行查询：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_PROJECT="<environment-tracer-session-name>"
```

如果您使用 LangSmith [self-hosted](/langsmith/self-hosted)，还需设置端点：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_ENDPOINT="https://your-langsmith-instance.com"
```

或者，将它们作为每个命令的标志传递：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith --api-key lsv2_... trace list --project "<environment-tracer-session-name>"
```

### 自托管实例

使用 `--api-url` 或 `LANGSMITH_ENDPOINT` 将 CLI 指向您的实例。支持基于浏览器的登录和 API 密钥。> [选项卡] OAuth
>
> 需要 LangSmith CLI `v0.2.46` 或更高版本，并在 LangSmith `0.16` 或更高版本上部署，并启用 OAuth 授权服务器。该图表在`/api`下公开了OAuth授权服务器，但这些端点在您[configure a signing JWKS](/langsmith/kubernetes#configure-a-signing-jwks)之前保持惰性。
>
> 当在 Helm 图表中设置 `config.hostname` **并且**配置签名 JWKS 时，OAuth 授权服务器会自动启用（通过 `config.signingJwks` 或 `config.existingSecretName` 中的密钥 `langsmith_signing_jwks`）。如果没有签名 JWKS，OAuth 端点将处于非活动状态，并且 CLI 将收到 `404` — 请改用 API 密钥选项卡。
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langsmith auth login --api-url https://langsmith.example.com --profile self-hosted
> ```
>
> 传递实例的基本 URL。 CLI 读取部署的授权服务器元数据以查找 OAuth 端点，因此 `https://langsmith.example.com` 和 `https://langsmith.example.com/api` 都可以工作。
>
> 令牌存储在命名配置文件下，因此后面的命令只需要`--profile`：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> langsmith --profile self-hosted project list
> ```

> [选项卡] API 密钥
>
> 适用于每个 LangSmith 版本。
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> export LANGSMITH_ENDPOINT="https://langsmith.example.com"
> export LANGSMITH_API_KEY="lsv2_..."
>
> langsmith project list
> ```
>
> 要将端点和密钥另存为可重复使用的配置文件：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> LANGSMITH_API_KEY="lsv2_..." langsmith profile create self-hosted \
>   --api-url https://langsmith.example.com --set-current
> ```> [!警告]
>
> `LANGSMITH_ENDPOINT` 优先于配置文件的 `api_url`。如果在您的 shell 中进行了设置，则您选择的每个配置文件都会解析到该端点 - 这是在自托管配置文件处于活动状态时命令意外到达LangSmith 云的常见原因。使用配置文件时取消设置它，或显式传递 `--api-url`。

## 设置编码代理

`langsmith setup` 为 Claude Code、Cursor 和 Codex 提供 LangSmith [skills](/langsmith/skills) 和托管 [LangSmith MCP server](/langsmith/langsmith-remote-mcp)。它会检测您计算机上安装的代理，显示它将更改的内容，并在写入之前进行询问。再次运行它不会改变已经设置的内容。

> [!注意]
>
> `langsmith setup` 需要 LangSmith CLI `v0.5.0` 或更高版本。从 `v0.6.0` 开始，它安装 [⟦T110⟧](https://github.com/langchain-ai/langchain-skills) 插件，并替换之前从已弃用的 `langsmith-skills` 软件包中安装的技能。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith setup                        # detect agents, preview, confirm
langsmith setup --dry-run              # show the plan only
langsmith setup --agent cursor --yes   # one agent, no prompt
langsmith setup --no-skills            # MCP server only (or --no-mcp for skills only)
```

|代理|技能 | MCP服务器|
| - | - | - |
|克劳德·代码 | `langchain-skills` 插件 | `langsmith`，用户范围 |
|光标| `~/.cursor/skills/<skill>` | `langsmith` 于 `~/.cursor/mcp.json` |
|法典| `~/.codex/skills/<skill>` | `[mcp_servers.langsmith]` 于 `~/.codex/config.toml` |

不写入 API 密钥：每个代理使用 OAuth 登录 MCP 服务器。 `setup` 永远不会替换名为 `langsmith` 的 MCP 条目或它未写入的技能目录，除非您通过 `--force`。

## 快速入门

以下命令涵盖了核心资源类型：```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# List tracing projects
langsmith project list

# List recent traces in a project
langsmith trace list --project "<environment-tracer-session-name>" --limit 5

# Get a specific trace with full detail
langsmith trace get <trace-id> --project "<environment-tracer-session-name>" --full

# List LLM runs with token counts
langsmith run list --project "<environment-tracer-session-name>" --run-type llm --include-metadata

# Datasets and experiments
langsmith dataset list
langsmith experiment list --dataset my-eval-set

# Conversation threads
langsmith thread list --project "<environment-tracer-session-name>"

# Find what broke, then check that a fix worked
langsmith investigate --project "<environment-tracer-session-name>"
langsmith verify --project "<environment-tracer-session-name>" --since 2026-11-30T14:00:00Z

# Turn a failing run into an example, run an experiment, and compare it with a baseline
langsmith example create --dataset regressions --from-run <run-id>
langsmith experiment run --dataset regressions --name candidate -- python app.py
langsmith experiment compare baseline candidate

# Sandboxes
langsmith sandbox list
langsmith sandbox tunnel my-vm --remote-port 5432
```

## 使用人工智能搜索

[AI search](/langsmith/filter-traces#search-with-ai) 从简单语言描述中查找运行、跟踪和线程，LangSmith 将其转换为对话的过滤器、时间范围和条件。在流式查询命令上使用`--ai-search`从终端进行搜索。

> [!注意]
>
> 这些命令需要 LangSmith CLI v0.3.9 或更高版本以及组织管理员[enable AI search](/langsmith/filter-traces#enable-ai-search)。与 UI 中相同的数据处理和 PHI 限制适用。有关发布阶段和可用性，请参阅[Search with AI](/langsmith/filter-traces#search-with-ai)。这些命令需要 `--project-id` 并且不解析 `--project` 名称。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith threads streaming query --project-id <project-id> --ai-search "threads with more than 5 turns where the user got confused"
langsmith traces streaming query --project-id <project-id> --ai-search "traces where the agent didn't complete the task"
langsmith runs streaming query-v2 --project-id <project-id> --ai-search "llm calls that errored in the last 2 days" --max-items 20
```

每个服务器发送的事件都打印为 JSON 补丁，并且 `--max-items` 对事件、不匹配的运行、跟踪或线程进行计数。

传递最多 2,000 个 UTF-8 字节的非空描述，并将结构化条件放入描述本身。将 `--ai-search` 与 `--filter`、`--trace-filter`、`--tree-filter` 或 `--thread-filter` 组合将返回 HTTP `400`。描述中的时间段取代了`--min-start-time`和`--max-start-time`。

非流式 `traces query` 和 `threads query` 命令也接受 `--ai-search`，但服务器会拒绝这些使用 HTTP `406` 的请求，因为 AI 搜索需要流式传输。普通列表命令不支持AI搜索。

## 输出格式

**默认**

人类可读的表格：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith trace list --project "<environment-tracer-session-name>"
```

**JSON**`--format json` 通过管道、脚本或将输出提供给代理。从 `v0.6.0` 开始，`--json` 是 `--format json` 的简写：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith --format json trace list --project "<environment-tracer-session-name>"
langsmith trace list --project "<environment-tracer-session-name>" --json
```

要在不安装 `jq` 的情况下过滤 JSON 输出，请传递带有 `--jq` 的 jq 表达式，这意味着 `--format json`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith trace list --project "<environment-tracer-session-name>" --jq '.[].trace_id'
```

**写入文件**

`-o <path>`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith trace list --project "<environment-tracer-session-name>" -o traces.json
```

标准输出仅携带结果。从 `v0.6.0` 开始，有关它的注释转到 stderr：当您有多个配置文件时正在使用的配置文件和工作区，当更多项目匹配时停止在 `--limit` 的列表，以及仅搜索默认 7 天窗口的运行或跟踪列表。对于 `--format json` 或 `--jq`，每个注释都是一个带有 `notice` 字段的 JSON 对象。

> [!注意]
>
> 如今，通过管道传输或重定向的输出仍然是人类可读的，并且 CLI 会在 stderr 上发出警告。从 `v1.0.0` 开始，管道或重定向输出默认为 JSON。在脚本中显式传递 `--format` 以在整个更改中保持相同的输出。

## 使用脚本和代理中的 CLI

CLI 永远不会等待脚本或代理无法回答的提示，并且它的错误会说明如何修复它们。* **破坏性命令需要`--yes`。**删除或覆盖数据的命令要求在终端中确认。没有终端，通过`--yes`。从 `v0.6.0` 到 `v1.0.0`，仅当命令之前从未提示或标准输入提供 `y` 时，不使用终端且不使用 `--yes` 的运行才会继续并发出弃用警告；否则它会拒绝。从`v1.0.0`开始，它总是拒绝。代理应与用户确认，然后使用 `--yes` 重新运行。
* **重试安全创建。** 从 `v0.6.0`、`dataset create`、`prompt create` 和 `agents create` 接受 `--if-not-exists`，它返回现有资源，而不是在资源已存在时失败。
* **错误命名修复。** 从 `v0.6.0` 开始，未知子命令失败并显示建议，未找到、工作区和权限错误命名接下来要运行的命令，例如 `langsmith workspaces list`。
* **退出代码。** 每次失败都会退出 `1` 直到 `v1.0.0`。从`v0.6.0`开始，设置`LANGSMITH_EXIT_CODES=detailed`现在使用详细代码：

|代码|意义|
| - | - |
| `1` |输入错误|
| `2` |认证|
| `3` |没有找到|
| `4` |冲突或计划限制 |
| `5` | `--wait` 超时 |
| `6` |服务器错误或无法访问 |
| `7` |限价|`langsmith docs agents` 打印从已安装的 CLI 版本生成的编码代理的面向任务的命令参考。

## 命令

每个命令组都针对特定的 LangSmith 资源。大多数命令支持 `--limit`、`--offset` 和一组共享的 [filter flags](#filter-flags)。

### 列出跟踪存储目的地

旧版 `project list` 命令列出了后备跟踪存储目标，包括与代理环境关联的目标。默认情况下最多返回 20 个，按最近的活动排序。使用[⟦T185⟧](#view-experiments)列出评估实验。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith project list
langsmith project list --limit 50 --name-contains chatbot
langsmith --format json project list
```

### 查询痕迹

默认为最近 7 天，最新的在前。使用`--since`或`--last-n-minutes`更改时间窗口。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith trace list --project "<environment-tracer-session-name>" --limit 50 --last-n-minutes 60
langsmith trace list --project "<environment-tracer-session-name>" --error                     # errors only
langsmith trace list --project "<environment-tracer-session-name>" --min-latency 5             # slow traces (>5s)
langsmith trace list --project "<environment-tracer-session-name>" --tags production           # filter by tag
langsmith trace list --project "<environment-tracer-session-name>" --full                      # all fields
langsmith trace list --project "<environment-tracer-session-name>" --show-hierarchy --limit 3  # include full run tree
langsmith trace get <trace-id> --project "<environment-tracer-session-name>" --full
langsmith trace export ./traces --project "<environment-tracer-session-name>" --limit 20 --full
```

### 查询运行

默认为 50 个结果（大多数其他命令默认为 20 个）。同样适用 7 天的时间窗口。使用 `--since` 或 `--last-n-minutes` 覆盖。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith run list --project "<environment-tracer-session-name>" --run-type llm
langsmith run list --project "<environment-tracer-session-name>" --run-type tool --name search
langsmith run list --project "<environment-tracer-session-name>" --min-tokens 1000 --include-metadata
langsmith run get <run-id> --full
langsmith run export llm_calls.jsonl --project "<environment-tracer-session-name>" --run-type llm --full
```

### 查询线程

所有线程命令都需要`--project`。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith thread list --project "<environment-tracer-session-name>" --last-n-minutes 120
langsmith thread get <thread-id> --project "<environment-tracer-session-name>" --full
```

### 调查、重放并验证修复

> [!注意]
>
> 需要 LangSmith CLI `v0.5.0` 或更高版本。

`investigate` 和 `verify` 各自运行一组固定的读取并返回一个紧凑的报告，因此代理进行一次调用，而不是链接列表和统计命令。对于`--format json`，建议的后续命令位于`.next`。`investigate` 将窗口（默认值：过去 24 小时）与其之前的基线（`--baseline`，默认值 `7d`）进行比较：跟踪计数、错误率、p50 和 p99 延迟以及成本。它按步骤和错误对最新失败的运​​行进行分组，将每个组标记为新的或正在进行的，并列出证据跟踪 ID 和相关的未决问题。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith investigate --project "<environment-tracer-session-name>"
langsmith investigate --project "<environment-tracer-session-name>" --last-n-minutes 60 --baseline 24h --format json
```

`replay` 在发布之前检查修复。它需要 LangSmith CLI `v0.7.0` 或更高版本。它获取窗口发现的证据痕迹，编号为同一窗口的`investigate`（`--finding`选择一个），或者来自您通过`--trace-ids`传递的项目的痕迹。它在 shell 外部为每个跟踪运行一次 `--` 后的命令，跟踪的根输入在标准输入上为 JSON，在其环境中为 `LANGSMITH_REPLAY=1` 和 `LANGSMITH_REPLAY_TRACE_ID`。

* 当跟踪的根运行在生产中失败时，退出 `0` 算作 `fixed`，或者当只有子运行失败且应用程序恢复时，退出 `passes` 算作 `fixed`。
* 当输出的最后一行指定生产故障的异常类型或可能原因时，非零退出计为 `still_failing`，否则计为 `fails_differently`。

总体结论是`fixed`、`partially_fixed`、`not_fixed`或`not_run`。对于 CI，当判决很糟糕或更糟时，`--fail-on partially_fixed`（或`not_fixed`）退出`1`。重播会真实运行您的应用程序，因此请首先使用 `--dry-run` 检查案例。重播的运行仅追踪到`--trace-project`；否则，命令的跟踪将被关闭，因此它们永远不会到达导出的`LANGSMITH_PROJECT`。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith replay --project "<environment-tracer-session-name>" --finding 1 --dry-run
langsmith replay --project "<environment-tracer-session-name>" --finding 1 -- python replay.py
langsmith replay --project "<environment-tracer-session-name>" --trace-ids <trace-id>,<trace-id> --fail-on not_fixed -- python replay.py
```

`verify` 检查修复后故障是否停止。将 `--since` 与修复生效的时间一起传递，并使用 `--match` 缩小目标故障范围。每个目标都报告为 `fixed`、`still_failing`、`inconclusive`（运行次数太少无法分辨）或 `no_traffic`，仅在修复后出现的错误列为 `new_failures`。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith verify --project "<environment-tracer-session-name>" --since 2026-11-30T14:00:00Z --match RateLimitError
```

### 管理数据集

`dataset export` 导出数据集中的示例（行），而不是数据集元数据本身。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith dataset list
langsmith dataset list --name-contains eval
langsmith dataset get my-dataset
langsmith dataset create --name my-eval-set --description "QA pairs for v2"
langsmith dataset create --name my-eval-set --if-not-exists   # v0.6.0+: returns the dataset if it exists
langsmith dataset delete my-old-dataset --yes
langsmith dataset export my-dataset ./data.json --limit 500
langsmith dataset upload data.json --name new-dataset
```

### 管理示例

创建或列出时，使用 `--split` 将示例分配给命名拆分（例如 `test` 或 `train`）。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith example list --dataset my-dataset --limit 50
langsmith example list --dataset my-dataset --split test
langsmith example create --dataset my-dataset \
  --inputs '{"question": "What is LangSmith?"}' \
  --outputs '{"answer": "A platform for LLM observability"}' \
  --split test
langsmith example delete <example-id> --yes
```

从 `v0.6.0`，`--from-run` 将运行变成示例。每个示例都会复制运行的输入、输出和附件，并将运行保留为其源。 `--from-run` 是可重复的，`--from-run -` 从标准输入读取运行 ID，`--skip-duplicates` 跳过其输入已与数据集中的示例匹配的运行。对于聊天和 LLM 数据集，服务器将每次运行转换为数据集的格式。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith example create --dataset regressions --from-run <run-id> --skip-duplicates
langsmith run list --project "<environment-tracer-session-name>" --error --jq '.[].run_id' \
  | langsmith example create --dataset regressions --from-run - --skip-duplicates
```

### 管理评估者评估器可以离线（在实验期间针对数据集运行）或在线（针对代理环境运行）。使用 `--sampling-rate` 仅评估生产运行的一小部分，并使用 `--replace` 按名称覆盖现有评估器。

从 `v0.6.0` 开始，`evaluator upload` 发送整个文件不变，因此保留导入和帮助程序。该文件必须定义 `perform_eval` (Python) 或 `performEval`（JavaScript 或 TypeScript）。早期版本需要`--function`。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith evaluator list
langsmith evaluator upload evals.py --name accuracy --dataset my-eval-set
langsmith evaluator upload evals.py --name latency-check \
  --project "<environment-tracer-session-name>" --sampling-rate 0.5
langsmith evaluator upload evals.py --name accuracy --dataset my-eval-set --replace --yes
langsmith evaluator delete <evaluator-id> --delete-rules --yes
```

> [!警告]
>
> 从`v0.6.0`开始，`--function`上传单个函数重命名为`perform_eval`，已被弃用，并将在`v1.0.0`中删除。请在文件中定义 `perform_eval` 或 `performEval`。

### 运行并比较实验

`experiment list`展示评估实验。使用 [⟦T253⟧](#list-projects) 作为与代理环境关联的跟踪存储目标。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith experiment list
langsmith experiment list --dataset my-eval-set
langsmith experiment get my-experiment-2024-01-15
```

> [!注意]
>
> `experiment run` 和 `experiment compare` 需要 LangSmith CLI `v0.6.0` 或更高版本。`experiment run` 在数据集中的每个示例上运行您的应用程序，并将结果记录为实验。 `--` 之后的命令每个示例在 shell 外部运行一次。它将示例的输入作为标准输入上的 JSON 对象读取，在其环境中获取 `LANGSMITH_EXAMPLE_ID` 和 `LANGSMITH_RUN_ID`，并且必须将其输出作为标准输出上的一个 JSON 值打印。非零退出、超时（`--timeout`，默认 5 分钟）或输出不是 JSON 记录，该示例出现错误，而其他示例仍然运行。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith experiment run --dataset my-eval-set --name baseline -- python app.py
langsmith experiment run --dataset my-eval-set --name candidate --metadata model=gpt-5 --concurrency 8 -- python app.py
langsmith experiment run --dataset my-eval-set --split test --evaluator correctness -- node app.js
```

数据集的评估者对运行进行异步评分，这与他们对使用 SDK 运行的实验进行评分的方式相同，因此稍后可以使用 `experiment get` 检查分数。 `--evaluator` 将评分限制为指定的评估器规则。仅当无法创建、记录或关闭实验时，该命令才会以非零值退出。命令失败的示例计入`error_count`。`experiment compare` 将候选实验与同一数据集上的基线进行比较。它报告实验和更改的每个反馈分数、总成本、p50 和 p99 延迟、总令牌以及错误率，并列出变得更糟的示例：`pass_to_fail`、`score_drop` 或 `new_error`。分数越高越好。 `--limit` 限制列出的示例（默认 20）； `regression_count` 始终是完整计数。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith experiment compare baseline candidate
langsmith experiment compare baseline candidate --jq '.feedback.correctness.delta'
```

### 管理见解

`insights` 命令创建、运行和读取 [Insights](/langsmith/insights) 配置及其作业，这些配置及其作业将代理环境的跟踪分为显示使用模式和代理失败位置的类别。使用 `--project` 或 `LANGSMITH_PROJECT` 选择环境，设置为其 [⟦T274⟧](/langsmith/create-an-agent#use-an-environment-project)，或者使用 `--project-id`，设置为其 [⟦T276⟧](/langsmith/resolve-an-agent)。

在 LangSmith 云上以及在 [run continuous Insights](/langsmith/self-host-insights-chat#check-whether-insights-runs-continuously) 的自托管安装上，配置是一种洞察力，可在新跟踪到达时对其进行分类。每个工作都会构建或刷新其类别。在其他自托管安装中，每个作业都会生成一个[batch report](/langsmith/insights-batch-reports)。

> [!注意]
>
> `insights create`、`insights run` 和 `insights config` 需要 LangSmith CLI v0.2.60 或更高版本。

要创建见解或批处理报告，请在 JSON 文件中定义它：

```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  "name": "Weekly reliability review",
  "summary_prompt": "Identify the request and outcome: {{run.inputs}} {{run.outputs}}",
  "last_n_hours": 168,
  "filter": "eq(is_root, true)",
  "model": "openai",
  "schedule_cron": "0 9 * * 1"
}
```* **`name`** 和 **`summary_prompt`**：必填。 [summary prompt](/langsmith/insights-batch-reports#summary-prompt) 是 Mustache 模板，必须至少引用 `{{run.inputs}}`、`{{run.outputs}}`、`{{run.error}}`、`{{run.feedback}}` 或 `{{all_thread_messages}}` 之一。 CLI 不支持自动模式，因此请说明 Insights 应在此提示中查找的内容。
* **`last_n_hours`**，或 **`start_time`** 和 **`end_time`**：采样迹线的时间范围。使用一种形式，而不是同时使用两种形式。
* **`model`**：`openai`（默认）或`anthropic`。要选择特定型号，请将 **`cluster_model`** 和 **`summary_model`** 设置在一起，分别设置为 `openai`、`anthropic` 或 [model configuration](/langsmith/model-configurations) UUID。不接受显示名称。
* **`schedule_cron`**：循环批处理报告的 cron 表达式。第一个作业立即开始，后面的作业按照时间表进行。对于一次性报告，请忽略它。通过连续的 Insights，计划的作业不会运行。

该文件还接受 `filter`、`sample`、`hierarchy`、`partitions`、`attribute_schemas` 和 `description`。未知字段会导致错误。`insights create` 将文件保存为作业配置并开始第一个作业。作业异步运行并产生模型成本。通过持续的洞察，洞察还会为其分类的每个对话带来模型成本。工作区需要所选模型的机密。通过 `--wait` 进行轮询，直到作业成功或失败，最长持续 30 分钟。通过 `--config -` 从标准输入读取文件。

通过不断的洞察，洞察者选择自己的[sampling rate](/langsmith/insights#choose-runs)。 CLI 无法设置速率或 Slack 更新。请改用 UI。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith insights create --project "<environment-tracer-session-name>" --config insights.json
langsmith insights create --project "<environment-tracer-session-name>" --config insights.json --wait
```

`insights run` 从保存的配置开始新作业，而不更改配置。通过持续的洞察，该工作会刷新洞察的类别：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith insights config list --project "<environment-tracer-session-name>"
langsmith insights config list --project "<environment-tracer-session-name>" --include-prebuilt
langsmith insights run <config-id> --project "<environment-tracer-session-name>" --wait
```

`insights list` 返回职位及其状态和类别计数。 `insights get` 添加执行摘要、突出显示的跟踪和每个类别的统计信息：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith insights list --project "<environment-tracer-session-name>" --limit 5
langsmith insights get <insight-id> --project "<environment-tracer-session-name>"
````insights config update` 以相同格式替换 JSON 文件中的配置名称和分析设置。它不会开始工作。通过持续的洞察，洞察力会将新设置应用于它随后分析的对话。省略 `description` 或 `schedule_cron` 以保留当前值，或将 `schedule_cron` 设置为 `null` 以停止计划。 `insights config delete` 删除配置及其生成的每个作业。通过持续的洞察，它也停止对新的痕迹进行分类。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith insights config update <config-id> --project "<environment-tracer-session-name>" --config insights.json
langsmith insights config delete <config-id> --project "<environment-tracer-session-name>" --yes
```

### 管理沙箱

沙箱命令允许您构建快照、创建沙箱、执行命令、打开交互式控制台以及将 TCP 端口隧道传输到沙箱内运行的服务。

有关完整的沙箱命令参考，请参阅 [Sandbox CLI](/langsmith/sandbox-cli)。

### 跟踪 MCP 服务器

> [!注意]
>
> 需要 LangSmith CLI `v0.6.0` 或更高版本。

`langsmith mcp proxy` 跟踪 MCP 服务器处理的每个工具调用，而不对服务器进行任何更改。向您的代理注册代理来代替服务器。代理通过stdio与代理对话，代理启动服务器，或者使用`--url`转发到远程服务器，并通过不变地传递MCP消息。每个 `tools/call` 都成为一个工具，使用其参数运行并产生 `--project`（默认值：`LANGSMITH_PROJECT`，然后是 `default`）。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
claude mcp add everything -- langsmith mcp proxy --project my-mcp -- npx -y @modelcontextprotocol/server-everything
langsmith mcp proxy --project my-mcp --url https://mcp.example.com/mcp --header "Authorization: Bearer $TOKEN"
````--header` 值仅转到 `--url`，从不转到 LangSmith，并且 LangSmith 凭证永远不会转到 `--url`。 `--url` 必须使用 HTTPS，除非主机是 `localhost`，并且重定向到其他主机将被拒绝。跟踪永远不会阻塞服务器：如果没有 LangSmith 凭据，代理会在 stderr 上发出警告并以不跟踪的方式运行服务器。

> [!警告]
>
> `--header` 值是命令行参数，因此共享计算机上的其他用户可以在代理运行时在进程列表中看到它们。避免在共享主机上以这种方式传递长期凭据。

### 管理自定义应用程序

`langsmith apps` 命令脚手架，在本地运行，并发布 [custom apps](/langsmith/custom-apps)，在 LangSmith 内运行的 UI 并调用 LangSmith API。

完整的命令列表请参见[CLI reference](/langsmith/custom-apps#cli-reference)。

### 哈希恢复密码

> [!注意]
>
> 需要 LangSmith CLI `v0.5.1` 或更高版本。

为自托管的[recovery admin login](/langsmith/self-host-sso-recovery)生成密码哈希，完全离线：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith auth hash-password
```

这会提示输入密码和确认，而不向终端回显，并以 `pbkdf2_sha256$<iterations>$<salt>$<hash>` 的形式打印 PBKDF2-SHA256 哈希值。无需登录或 API 密钥。

对于脚本化使用，请在 stdin 上通过管道传输密码：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
echo -n "$RECOVERY_PASSWORD" | langsmith auth hash-password --password-stdin
```

### 直接调用LangSmith API`api` 命令是一个经过身份验证的、可编写脚本的包装器，围绕原始 LangSmith REST API - 对于上面键入的命令未涵盖的端点很有用，或者用于将 JSON 通过管道传入和传出 shell 脚本。它模仿 `gh api` 和 `curl`：将路径作为唯一的位置参数传递，并使用 `-X` 设置 HTTP 方法（默认为 `GET`）。身份验证标头（`x-api-key`、`x-tenant-id`）会自动注入。

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# GET (default method) — query string supported in the path
langsmith api sessions?limit=5

# Discover endpoints from the OpenAPI spec
langsmith api ls --tag datasets
langsmith api info GET sessions

# Typed JSON fields with -F (numbers, booleans, null, objects, arrays parsed as JSON)
# Method auto-promotes to POST when -F/-f/--input/--body is supplied
langsmith api runs/query -F session_id=abc -F limit=10

# String-typed fields with -f (always sent as a JSON string, even if numeric)
langsmith api datasets -f name=my-dataset -f description="QA pairs"

# Other HTTP methods via -X
langsmith api sessions/abc-123 -X DELETE

# Send a request body from a file or stdin
langsmith api datasets --input create-dataset.json
echo '{"name":"test"}' | langsmith api sessions --input -

# Force GET with fields — fields go to the query string instead of a body
langsmith api runs -X GET -F limit=5 -F session=abc

# Inspect response status + headers
langsmith api sessions --include

# Add custom headers
langsmith api sessions -H "Accept: text/csv"
```

关键标志：

|旗帜|短|默认 |描述 |
| - | - | - | - |
| `--method` | `-X` | `GET` | HTTP 方法 |
| `--field` | `-F` | — |输入 JSON 字段为 `key=value`。可重复。使用 `@<path>` 或 `@-` 作为文件/标准输入值。 |
| `--raw-field` | `-f` | — |字符串 JSON 字段为 `key=value`。可重复。 |
| `--input` | — | — |用作请求正文的文件（`-` 对于标准输入）|
| `--body` | — | — |原始请求正文（JSON 字符串、`@file` 或 `@-` 对于标准输入）|
| `--header` | `-H` | — |附加标头为 `Key:Value`。可重复。 |
| `--include` | `-i` | `false` |在正文之前打印响应状态行和标题 |

`--input` 和 `--body` 是互斥的。子命令 `langsmith api ls` 和 `langsmith api info` 浏览并描述缓存的 OpenAPI 规范中的端点 — 传递 `--refresh` 以重新获取。

## 过滤标志大多数 `trace` 和 `run` 命令共享这些过滤器：

|旗帜|描述 |示例|
| - | - | - |
| `--project` |代理环境的`tracer_session_name` | `--project "<environment-tracer-session-name>"` |
| `--limit, -n` |最大结果 | `-n 10` |
| `--offset` |分页偏移 | `--offset 20` |
| `--last-n-minutes` |覆盖 7 天默认值 | `--last-n-minutes 60` |
| `--since` | ISO 时间戳之后 | `--since 2024-01-15T00:00:00Z` |
| `--error` / `--no-error` |按错误状态过滤 | `--error` |
| `--name` |名称搜索（不区分大小写）| `--name ChatOpenAI` |
| `--run-type` |运行类型（`llm` 或 `tool`）| `--run-type llm` |
| `--min-latency` / `--max-latency` |延迟范围（以秒为单位）| `--min-latency 2.5` |
| `--min-tokens` |最低总代币 | `--min-tokens 1000` |
| `--tags` |标签，逗号分隔（OR 逻辑）| `--tags prod,v2` |
| `--filter` |原始 LangSmith 过滤器 DSL | `--filter 'eq(status, "error")'` |
| `--trace-ids` |特定跟踪 ID | `--trace-ids abc123,def456` |

**详细标志** — 控制响应中包含哪些字段：

|旗帜|添加 |
| - | - |
| `--include-metadata` |状态、持续时间、代币、成本 |
| `--include-io`​​ |输入、输出、错误 |
| `--include-feedback` |反馈统计 |
| `--full` |以上全部|
| `--show-hierarchy` |完整运行树（仅跟踪）|

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/langsmith-cli.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。