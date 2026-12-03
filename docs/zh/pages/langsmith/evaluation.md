<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: LangSmith Evaluation | https://docs.langchain.com/langsmith/evaluation -->

#LangSmith评价

使用数据集、评估器、提示和 Studio 大规模评估和测试代理质量。

LangSmith 的测试工具可帮助您测量代理质量、迭代提示以及在交互式环境中进行实时调试。评估是测试的核心：它根据数据集和标准对代理的输出进行评分，以便您可以对版本进行基准测试、捕获回归并跟踪一段时间内的质量。

将真实的跟踪添加到数据集中，以便您曾经看到的故障成为您每次运行的测试。

LangSmith 根据运行时间和地点支持两种类型的评估：

> 【卡牌】线下评测
>
> **发货前测试**
>
> 在开发过程中对精选数据集进行评估，以比较版本、基准性能并捕获回归。

> 【卡牌】在线评测
>
> **生产中的监控**
>
> 实时评估真实的用户交互，以检测问题并衡量实时流量的质量。

> [!提示]
>
> [⟦T0⟧](https://github.com/langchain-ai/langchain-skills/tree/main/skills/langchain-agent-experiments) 技能可帮助您的编码代理构建数据集、编写评估器并运行实验。要安装它，请参阅[LangSmith skills](/langsmith/skills)。

## 设置您的帐户

**1.创建一个帐户**在[smith.langchain.com](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=snippets-langsmith-account-api-key-quickstart)注册（无需信用卡）。
您可以使用 **Google**、**GitHub** 或 **电子邮件** 登录。

**2.创建 API 密钥**

转到您的 [Settings page](https://smith.langchain.com/settings) > **API 密钥** > **创建 API 密钥**。
复制密钥并安全保存。

一旦您的帐户和 API 密钥准备就绪，[run your first evaluation](/langsmith/evaluation-quickstart)。

## 评估工作流程

> [tab] 离线评估流程
>
> **1。创建数据集**
>
> 从手动策划的测试用例、历史生产跟踪或合成数据生成中创建 [dataset](/langsmith/manage-datasets) 和 [examples](/langsmith/evaluation-concepts#examples)（具有输入和参考输出的单独测试用例）。
>
> **2。定义评估者**
>
> 创建[evaluators](/langsmith/evaluation-concepts#evaluators)（对应用程序执行情况进行评分的函数）来对性能进行评分：
>
> * [Human](/langsmith/evaluation-concepts#human) 回顾
> * [Code](/langsmith/evaluation-concepts#code) 规则
> * [LLM-as-judge](/langsmith/llm-as-judge)
> * [Pairwise](/langsmith/evaluate-pairwise) 比较
>
> **3。进行实验**
>
> 在数据集上执行您的应用程序以创建 [experiment](/langsmith/evaluation-concepts#experiment)（在数据集上评估特定应用程序版本的结果）。配置[repetitions, concurrency, and caching](/langsmith/experiment-configuration)以优化运行。
>
> **4。分析结果**
>
> 比较 [benchmarking](/langsmith/evaluation-types#benchmarking)、[unit tests](/langsmith/evaluation-types#unit-tests)、[regression tests](/langsmith/evaluation-types#regression-tests) 或 [backtesting](/langsmith/evaluation-types#backtesting) 的实验。> [tab] 在线评测流程
>
> **1。部署您的应用程序**
>
> 每次交互都会创建一个没有参考输出的[run](/langsmith/evaluation-concepts#runs)（包括输入、输出和中间步骤的单个执行跟踪）。
>
> **2。配置在线评估器**
>
> 设置 [evaluators](/langsmith/online-evaluations-llm-as-judge) 在生产跟踪上自动运行：安全检查、格式验证、质量启发法和无参考的法学硕士作为法官。应用[filters and sampling rates](/langsmith/online-evaluations-llm-as-judge#configure-a-sampling-rate)来控制成本。
>
> **3。实时监控**
>
> 评估器在[runs](/langsmith/evaluation-concepts#runs)或[threads](/langsmith/online-evaluations-multi-turn)（形成多轮对话的相关运行的集合）上自动运行，提供实时监控、异常检测和警报。
>
> **4。建立反馈循环**
>
> 将失败的生产跟踪添加到您的[dataset](/langsmith/manage-datasets)，创建有针对性的评估器，通过离线实验验证修复，然后重新部署。

> [!提示]
>
> 更多关于线下和线上评估的区别，请参考[Evaluation concepts](/langsmith/evaluation-concepts#quick-reference-offline-vs-online-evaluation)页面。

## 开始吧

> [卡][Evaluation quickstart](/langsmith/evaluation-quickstart)
>
> 开始离线评估。

> [卡][Manage datasets](/langsmith/manage-datasets)
>
> 通过 UI 或 SDK 创建和管理用于评估的数据集。

> [卡][Run offline evaluations](/langsmith/evaluate-llm-application)
>
> 探索综合测试的评估类型、技术和框架。> [卡][Analyze results](/langsmith/analyze-an-experiment)
>
> 查看和分析评估结果、比较实验、过滤数据并导出结果。

> [卡][Run online evaluations](/langsmith/online-evaluations-llm-as-judge)
>
> 从“可观察性”选项卡实时监控生产质量。

> [卡片][Follow tutorials](/langsmith/evaluate-chatbot-tutorial)
>
> 按照分步教程进行学习，从简单的聊天机器人到复杂的代理评估。

> [卡][Studio](/langsmith/studio)
>
> 使用交互式环境来开发和调试代理。

> [!注意]
>
> 要设置 LangSmith 实例，请访问 [Platform setup section](/langsmith/platform-setup) 在云、混合或自托管之间进行选择。所有选项都包括可观察性、评估、即时工程和部署。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/evaluation.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。