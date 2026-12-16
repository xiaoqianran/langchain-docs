<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Benchmarks | https://docs.langchain.com/oss/javascript/deepagents/benchmarks -->

# 基准测试

使用 Anthropic 和 OpenAI 的前沿模型以及开放权重 Kimi K3.1 Pro，将 Deep Agents 与 Claude Code、Codex 和 Pi 在编码和专业工作基准方面进行比较。

本页在评估代理的流行基准上将 Deep Agents 与其他代理安全带进行了比较。这里的基准组合评估基于终端的技术工作（[Terminal-Bench 4.0](https://hub.harborframework.com/orgs/terminal-bench/datasets/terminal-bench)、[Terminal-Bench Science 0.1](https://hub.harborframework.com/orgs/terminal-bench-science/datasets/terminal-bench-science)）和专业服务工作（[APEX-Agents 1.1](https://hub.harborframework.com/orgs/mercor/datasets/apex-agents-1-1)、[Harvey LAB](https://hub.harborframework.com/orgs/harveyai/datasets/lab)）。每个前沿模型 Claude Opus 5.5 (med) 和 GPT-6.1 Sol (med) 都在其提供者的本机工具（Deep Agents）和[Pi](https://github.com/badlogic/pi-mono)（另一个与提供者无关的工具）中运行。开放式 Kimi K3.1 Pro（med）可在所有四种线束中运行：Claude Code、Codex、Deep Agents 和 Pi。

Deep Agents 与前沿模型上的提供商原生线束相比具有竞争力，通常以较低的成本获得可比较的分数。它是推理提供者且与模型无关，无需额外配置即可在开放权重模型上提供强大的性能。 Deep Agents 也是通用的，在编码和非编码任务上表现良好，无需自定义系统提示或特定于基准的调整。

＃＃ 结果颜色显示模型，形状显示线束。 Deep Agents 是实心圆圈，并勾勒出竞争线束的轮廓。比较同一种颜色的线束：不同型号的分数和成本不具有可比性。将鼠标悬停在某个点上即可获取精确值。

> [!注意]
>
> 一些线束在不同基准测试中的相对性能表现出巨大差异。这通常反映出他们验证工作的彻底性存在差异。当成功标准明确时，采用更经济方法的安全带可能会表现良好，但在奖励更详尽的自我验证的基准上表现不佳。

## 方法论* **Harness 配置**：Deep Agents 使用植根于任务工作目录的本地 shell [backend](/oss/javascript/deepagents/backends) 和 Web 搜索工具运行 `create_deep_agent`。它不设置自定义系统提示。除了默认值之外，运行还添加了 [model retries](/oss/javascript/deepagents/fault-tolerance#retries) 和提示缓存保持活动 ping。请参阅 [Going to production](/oss/javascript/deepagents/going-to-production) 了解在生产环境中有用的其他中间件。
* **基准**：Terminal-Bench 4.0（仅 CPU 数据集）和用于编码的 Terminal-Bench Science 0.1 的 41 项任务子集，以及用于专业工作的 APEX-Agents 1.1 的 48 项任务（投资银行、法律和管理咨询各 16 项）和[Harvey LAB](https://github.com/harveyai/harvey-labs) 的 40 项法律任务（16 项分析、14 项起草和 10 项审查任务，分布在实践中）地区）。全部从[Deep Agents eval workflow](https://github.com/langchain-ai/deepagents/actions/workflows/harbor.yml)经过[Harbor](https://github.com/harbor-framework/harbor)。每次运行都需要中等推理努力，每个任务需要进行三次试验。在 APEX-Agents 上，每个工具都获得用于文档、文件、日历、聊天和代码执行的基准 MCP 工具； Harvey LAB 提供本地文件形式的文档。* **Harness 版本**：每次运行开始时都会安装最新版本的 Claude Code、Codex 和 Pi，因此版本会随运行日期（2026 年 10 月 29 日至 12 月 4 日）而变化：Claude Code 2.1.312 至 2.1.336、Codex 0.165 至 0.173 以及 Pi 1.4.0 至 1.8.0。 Deep Agents 是从 `main` 上的源代码安装的，涵盖版本 0.7.32 到 0.7.44。在 APEX-Agents 上，Pi 运行版本 0.85.1，这是 Harbor 固定的 MCP 适配器版本支持的最新版本。
* **任务子集**：Harvey LAB 和 Terminal-Bench Science 在任务子集上运行，以使每次运行更快、更便宜。 40 个 Harvey LAB 任务是从具有固定随机种子的基准测试的 1,251 个任务中抽取的。该样本保留具有单一可交付成果的任务、最多 10 个源文档和最多 45 个标题标准（起草任务 55 个），然后填写 16 项分析、14 项起草和 10 项审阅任务的配额，任何实践领域的任务不超过两项。包含 41 个任务的终端基准科学子集排除了无法在评估环境中运行的任务，以及在全基准测试运行中每个 Opus 5.5 和 Sol 线束都通过或失败的任务，因为这些任务不分离线束。由于绑定任务被删除，不同该子集的参考值可能会夸大线束差距。
* **分数**：任务试验中通过的分数，跨任务的平均值。在验证器运行之前出错的试验将被丢弃。在 APEX-Agents 上，GLM 5.3 法官根据任务的标准对每个答案进行评分，只有满足所有标准，试验才会通过。在 Harvey LAB 上，Harvey 的默认 Claude Sonnet 4.6 法官根据 23 至 55 个标准对每个可交付成果进行评分，分数是满足标准的分数，因为几乎没有试验满足所有这些标准。即使评分器运行，中途出错的试验也会被丢弃。
* **成本**：根据提供商的标价（Kimi K3.1 Pro 的 Fireworks）每个模型调用的代币使用量估算。每个任务的成本是其试验的平均值，绘图显示任务的中位数。* **任务集**：仅当该模型的每个线束都有评分试验时才会保留任务。在 Terminal-Bench 4.0 上，为 Opus 5.5 留下了 57 个任务，为 Sol 留下了 58 个任务，为 Kimi K3.1 Pro 留下了 56 个任务。在 Terminal-Bench Science 的 41 个任务子集上，Opus 5.5 有 39 个任务，Sol 有 40 个任务，Kimi K3.1 Pro 有 38 个任务。在 APEX-Agents 上，Opus 5.5 有 38 个任务，Sol 和 Kimi K3.1 Pro 各有 39 个任务。在 Harvey LAB 上，Opus 5.5 和 Sol 有 36 个任务，Kimi K3.1 Pro 有 33 个任务。由于评估环境中的沙箱快照失败，有四个任务不受支持。
* **误差线**：一个标准错误，任务集保持固定。大约五分以下的分数差异属于运行噪声范围。

## 另请参阅

* [Models](/oss/javascript/deepagents/models)：支持的模型和Deep Agents评估套件
* [Harness profiles](/oss/javascript/deepagents/profiles)：每个提供商和每个模型的调整
* [Comparison with Claude Agent SDK](/oss/javascript/deepagents/comparison)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/deepagents/benchmarks.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。