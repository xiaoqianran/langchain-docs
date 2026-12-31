<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Code mode | https://docs.langchain.com/oss/openwiki/code-mode -->

# 代码模式

使用 OpenWiki 生成和维护编码代理的存储库文档

代码模式在 `openwiki/` 中构建了一个存储库 wiki，其中包含架构、集成和工作流程等持久细节。编码代理使用该 wiki 作为上下文，以便它们可以更有效地在包中工作，减少重新发现和更少的标记。人类可以阅读相同的 Markdown，但代理是主要受众。代理通过 OpenWiki 在 `AGENTS.md` 中维护的指针发现 wiki，并通过 `CLAUDE.md` 中的 `@AGENTS.md` 导入（当该文件已存在时）发现 wiki。

`openwiki`、`openwiki --init` 和 `openwiki --update` 在代码模式下运行。您还可以显式传递模式：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
openwiki code --init
openwiki code --update
openwiki code --update --print
```

再次运行 `openwiki --init` 会用新一代替换现有生成的存储库 wiki 和声明，同时保留用户编写的 `openwiki/INSTRUCTIONS.md` 简介。在持久签出时，OpenWiki 在 `openwiki/.run.json` 中记录正在进行的生成，因此在中断后重新运行相同的命令可以恢复持久页面队列。除非保留其工作空间，否则短暂的 CI 运行程序会在失败后重新开始。在新的运行状态持久之前设置失败会恢复之前的 wiki。要生成其他语言的 wiki 页面，请传递 BCP-47 语言环境，例如 `ko`、`zh-CN` 或 `pt-BR`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
openwiki --init --language ko
```

您还可以在 Codex、Claude Code、OpenCode、Cursor、IBM Bob、Kiro、Oh My Pi 或 Antigravity 中运行 OpenWiki。参见[Coding-agent integrations](/oss/openwiki/integrations)。

## 并行页面工作者

本机 CLI 初始化和更新运行可以同时记录多个页面。设置并发：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
OPENWIKI_PAGE_CONCURRENCY=4 openwiki --update
```

并发度默认为 `1` 并接受从 `1` 到 `8` 的值。从 `2` 到 `4` 开始，并注意提供商的速率限制。编码代理集成保持主机的顺序页面生命周期；此设置仅控制本机 CLI 工作程序。

每个工作人员只拥有一页，完成的页面仍然是持久的简历单元。快速启动页面是最后编写的，因此它可以链接到它路由到的页面。在提供程序速率限制上失败的工作线程会将剩余运行中的运行并发度降低 1；它正在写入的页面将在下次更新时恢复并获取。

当 `OPENWIKI_PAGE_CONCURRENCY` 高于 `1` 时，提供程序重试默认为 `3` 或 `5`。用 `OPENWIKI_PROVIDER_RETRY_ATTEMPTS`（正整数）覆盖。

## 代码模式产生什么

成功初始化或更新后，存储库通常包括：* **`openwiki/`**：生成的 Markdown wiki（快速入门、架构、操作和相关主题）
* **`openwiki/INSTRUCTIONS.md`**：用户撰写的范围和优先级简介。 OpenWiki 在初始化和更新时读取它。自己编辑，或者在聊天中要求 OpenWiki 更改；正常的 `--init` 和 `--update` 运行不会重写它
* **`openwiki/.claims/`**：结构化声明 sidecar，将事实页面置于版本化存储库证据中
* **`openwiki/.page-manifest.json`**：可恢复生成的每页进度和源检查点
* **`openwiki/.last-update.json`**：上次成功文档检查的元数据（包括无操作更新）
* **`AGENTS.md`**：缺失时创建，然后在 `<!-- OPENWIKI:START -->` … `<!-- OPENWIKI:END -->` 块内刷新，告诉编码代理何时查阅 wiki
* **`CLAUDE.md`**：仅当文件已存在时刷新。托管块导入 `@AGENTS.md`，因此 Claude Code 仍然加载相同的指令。当 `CLAUDE.md` 不存在时，OpenWiki 不会创建它

在活动运行期间，`openwiki/.run.json` 检查有序页面队列。成功完成后 OpenWiki 会删除该文件。

## 有根据的主张OpenWiki 通过跟踪事实页面背后的实质性命题，使代码 wiki 能够自我纠正，而不仅仅是上次生成 Markdown 文件时。声明涵盖了未来代理所依赖的事实：行为、职责、架构、数据流、不变量、故障语义、配置和安全边界。每个声明都指向确切的存储库证据，例如`repo://src/server.ts#L40-L82`，以及声明成立时 OpenWiki 观察到的证据版本。

Markdown 保持干净。结构化索赔状态位于`openwiki/.claims/`下。页面完成会保留已核对的索赔，将验证项目纳入 OKF 前端内容，并在标记页面作业完成之前证明完整的结果。接地声明适用于存储库代码维基和存储库证据。连接器派生的事实，包括仅LangSmith 的观察结果，不包含在声明中。更新很少协调索赔。页面工作人员提交需要注意的声明的决定（确认、修改、添加或撤回）。未受影响的索赔保留其稳定的标识符，并且不会通过模型往返其陈述和证据。主机驱动的运行通过可选的 `openwiki_inspect_page_claims` MCP 工具公开当前页面的完整声明集。

## 降价输出

OpenWiki 的持久输出是 Markdown (OKF)，而不是静态 HTML 站点。要在浏览器中浏览 wiki，请运行 [⟦T47⟧](/oss/openwiki/visualize)。该命令仅在本地计算机 (`127.0.0.1`) 上为查看器提供服务，或者您也可以使用 [export a static visualizer](/oss/openwiki/visualize#export-a-static-site) 进行托管。

## 开放知识格式

OpenWiki 在代码和个人模式下发布 [Google Open Knowledge Format (OKF)](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) v0.3 包：

> [!注意]
>
> OKF v0.3 需要 OpenWiki v0.10.0 或更高版本。 OpenWiki v0.4.0 到 v0.9.0 生成 v0.2 捆绑包。* **概念** 是一个普通的 wiki Markdown 页面（一个主题文件）。每个概念都有 YAML 前面的内容和非空 `type`；其他标准字段是可选的
* 新的和新初始化的页面接收`generated: {by, at}`。在更新期间，任何正文变化（包括空白）都会使标记前进；未改变的正文会保留其先前的事件，而仅前部内容的更改不会推进它。生产者被标记为`openwiki/<version>`（或编码代理主机）
* 存储库页面项目将索赔证据纳入`sources`。 OpenWiki 协调其确定性识别的条目，同时保留独立创作的来源
* 仅在成功提交页面协调非空完整声明集、通过最终证据复查并保留声明 sidecar 后，存储库页面才会收到`verified: {by: openwiki/<version>, at: ...}`
* `index.md`和`log.md`是**保留**脚手架文件，而不是概念。根索引声明 `okf_version: "0.3"` 并在重新生成索引时保留现有的根前置键，例如 `title`、`description`、`license` 和扩展键* 可选的 v0.3 来源、信任和生命周期系列（`sources`、`verified`、`status`、`stale_after`）在存在时进行验证。生产者定义的扩展字段在更新和迁移中保留
* Front-matter 修复接受仅日期 (`YYYY-MM-DD`) 时间戳、带有小写 `t` 或 `z` 或闰秒的 RFC 3339 日期时间，以及 `draft`、`stable` 和 `deprecated` 之外的任何 `status` 值。搜索将 `draft` 和 `stable` 之外的 `status` 值视为非当前值，并将其像 `deprecated` 一样排除
* 概念文档之间的标准 Markdown 链接表达了关系

## LangSmith 连接器

**LangSmith** 连接器丰富了代码 wiki：它为您选择的项目提取最近的 LangSmith 跟踪（工具调用、结果和延迟），因此存储库文档反映了代码在运行时的行为方式，而不仅仅是源代码的内容。

在`openwiki --init`期间以代码模式进行配置。从源菜单中，添加 LangSmith，选择您的工作区区域（美国、欧盟或亚太地区），然后列出要记录的项目。 OpenWiki 编写了一个提交的 `openwiki/.langsmith.json` 来命名工作空间和项目（而不是密钥本身）。 API 密钥是从环境中读取的：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
OPENWIKI_LANGSMITH_API_KEY="<your-langsmith-key>"
```在本地，设置向导可以将其保存到`~/.openwiki/.env`。在 CI 中，将其设置为存储库机密并将其导出以供运行。

LangSmith 键是工作区和区域绑定的。要跨多个工作区记录项目，请为每个工作区添加一个条目，每个条目都有自己的密钥，名为 `OPENWIKI_LANGSMITH_API_KEY_2`、`OPENWIKI_LANGSMITH_API_KEY_3` 等。连接器与美国 (`api.smith.langchain.com`)、欧盟 (`eu.api.smith.langchain.com`) 和亚太地区 (`apac.api.smith.langchain.com`) 官方主机进行通信。

## 忽略路径

在存储库根目录中创建一个 `.openwikiignore` 文件，以防止生成的文档读取或描述私有、生成或不相关的路径。该语法支持注释、空行、`*`和`**`通配符、目录规则和`!`否定：

```txt theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
secrets/
*.log
!logs/keep.log
```

当 `.openwikiignore` 具有活动规则时，OpenWiki 会过滤文件系统发现并限制 shell 执行，以便忽略的路径不会运行。存储库代理使用受限文件系统工具，而不是任意主机 shell 命令或不受限制的存储库检查。> [!注意]
>
> 这是一个读取边界：忽略的路径永远不会在生成的文档中读取、扫描或复制。它并不保证某个主题永远不会被提及，因为代理仍然可以从其他允许的证据（例如测试、自述文件、提交消息或现有的 wiki）推断出被忽略的区域。

## 图表

OpenWiki 嵌入了美人鱼图，它们比散文更好地阐明了概念。每次运行后，它都会验证美人鱼围栏。验证失败的图表将就地转换为带有简短注释的普通 `text` 栅栏，然后在可能的情况下在稍后的 `--update` 运行中进行修复。

为了更紧密地匹配 GitHub 渲染的验证，请在运行 OpenWiki 的任何位置安装 Mermaid 解析器：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install mermaid jsdom
```

当解析器存在时，OpenWiki 使用它。当它不存在时，OpenWiki 会退回到轻量级检查。无论哪种方式，图表生成都是有效的。

## 自定义 wiki 简介

编辑 `openwiki/INSTRUCTIONS.md` 来引导存储库文档的范围、优先级和首选写作约定（例如语气、术语以及要强调或跳过的内容）。 OpenWiki 在初始化和更新运行时读取此文件。您还可以在聊天中要求 OpenWiki 修改简介：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
openwiki "Update openwiki/INSTRUCTIONS.md to prioritize the public API and skip internal tooling"
```正常的 `--init` 和 `--update` 运行不会重写此文件。

## 另请参阅

* [Coding-agent integrations](/oss/openwiki/integrations)
* [Search and link wikis](/oss/openwiki/search-and-link)
* [Visualize your wiki](/oss/openwiki/visualize)
* [Automate updates](/oss/openwiki/automate-updates)
* [Customize OpenWiki](/oss/openwiki/customize)
* [Personal mode](/oss/openwiki/personal-mode)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/openwiki/code-mode.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。