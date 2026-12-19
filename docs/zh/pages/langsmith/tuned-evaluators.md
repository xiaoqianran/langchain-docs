<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Set up LangChain Tuned Evaluators | https://docs.langchain.com/langsmith/tuned-evaluators -->

# 设置 LangChain 调整评估器

使用专门的 LangChain 管理的评委将质量反馈附加到痕迹上。

> [!注意]
>
> LangChain Tuned Evaluator 仅在 LangSmith Cloud 的美国区域可用。它们在 BYOC 或自托管部署中不可用。

LangChain 调整的评估器将反馈附加到您的痕迹中。每个评估员都会使用一位针对特定评估任务接受过培训的专业法官。 LangChain 编写、测试、版本和维护提示和判断模型，以便您可以专注于使用反馈来查找和修复代理中的问题。

感知错误（已调整）检测对话，并有证据表明客服人员犯了错误、误解了请求或将交互引向了错误的方向。当用户似乎察觉到错误时，它返回`true`，否则返回`false`。证据可以包括用户更正、重复请求、被拒绝的操作、矛盾的响应、承认的错误、持续的误解或未解决的结果。

使用感知错误反馈来：* 查找未产生系统错误或明确用户评级的故障。
* 过滤需要调查的对话，并通过原始交互审查评估者的解释。
* 比较标记的线程以识别重复出现的故障模式。
* 将有用的线程添加到评估数据集或发送不明确的案例以供人工审核。
* 根据从跟踪的故障中提取的示例来测试代理的更改。

## 了解 LangChain Tuned Evaluator 的工作原理

**1.添加评估员**

将 LangChain Tuned Evaluator 添加到兼容的代理环境中。

**2.识别符合条件的线程**

LangSmith 标识满足评估器要求、过滤器和采样配置的线程。

**3.评估线程**

专门的LangChain管理的法官评估合格的线程。

**4.附上反馈**

LangSmith 将结果及其解释附加到线程作为反馈。

## 开始之前

在添加感知错误（已调整）之前：* [organization admin](/langsmith/rbac#organization-admin) 必须为组织启用 LangChain Tuned Evaluator。
* 来源必须是使用[threads](/langsmith/threads)的代理环境。感知错误（已调整）评估器无法在单独的运行中运行。
* 线程跟踪必须包含受支持的[message lists](/langsmith/online-evaluations-multi-turn#prerequisites)。至少一条非空用户消息必须后跟一条非空助理消息。
* 在评估器运行之前，每个线程必须至少包含两个跟踪。

## 启用 LangChain 调整评估器

启用 LangChain Tuned Evaluators 使它们可用于组织中的每个工作区，其中工作区管理员和工作区编辑器可以将它们附加到代理环境。评估数据使用LangChain管理的API密钥进行处理。

要以组织管理员身份启用 LangChain Tuned Evaluators：

1. 在[LangSmith UI](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-tuned-evaluators)中，打开**设置**。
2. 选择**调整评估器**。
3. 打开 **启用 LangChain Tuned evaluators** 并接受条款。

组织管理员在首次从评估器库中保存评估器时还可以接受并启用 LangChain 调整的评估器。

## 将 LangChain Tuned Evaluator 添加到代理环境

要将感知错误（已调整）添加到代理环境：1. 在 **跟踪** 页面上打开代理环境的 **在线评估程序** 选项卡。
2. 选择**+ 评估器**。
3. 在 **LangChain 已调整**下，选择 **感知错误（已调整）**。
4. （可选）配置过滤器和采样率。如果面板显示搜索栏，则其第一行被锁定到 **Thread** 范围并以 `turn_count:>=2` 开头，您无法删除它。您可以向该行添加条件，或者单击搜索栏右侧的“**添加过滤器范围**”图标，在“**根运行**”或“**任何运行**”范围中添加行。语法请参考[Filter traces](/langsmith/filter-traces)。
5. 单击“**创建**”。

在创建评估器之前，LangSmith 检查代理环境中最近的线程以获取支持的消息列表，并进行完整的用户与助手交换。

当环境没有线程或最近的线程都不具有兼容的消息结构时，LangSmith 会阻止创建。

## 禁用 LangChain 调整评估器

要为组织禁用 LangChain Tuned Evaluators：

1. 打开 **设置** 并选择 **调整评估器**。
2. 关闭 **启用 LangChain 调谐评估器**。禁用该功能会暂停附加的 LangChain 调谐评估器。 LangSmith 保留其配置，并在组织管理员再次启用该功能时恢复。

## 查看使用费用

可用性和定价因 LangChain Tuned Evaluator 而异。 LangSmith 仅针对附有反馈的评估运行向 LSU 收费。未附加反馈的跳过和失败的评估尝试不会被计费。

与其他在线评估器一样，LangChain Tuned Evaluators 将评估的跟踪升级为延长保留时间。这可能会增加跟踪存储费用。 [organization or workspace retention restriction](/langsmith/data-purging-compliance#disable-extended-trace-retention) 会阻止新的升级而不停止评估。有关当前汇率，请参阅[LangSmith pricing](/langsmith/pricing-plans)。有关保留升级和跟踪费用的详细信息，请参阅[data retention auto-upgrades](/langsmith/usage-and-billing#data-retention-auto-upgrades)。

## 对 LangChain 调整评估器进行故障排除

###代理环境没有线程

将线程添加到代理环境，然后尝试再次保存评估器。该线程必须包含受支持的消息列表和至少一次完整的用户与助理交换。

### 线程不包含有效的消息列表检查环境中最新线程的输入和输出。它们的顶级`messages`字段必须包含[supported format](/langsmith/online-evaluations-multi-turn#prerequisites)中的消息列表，并且至少一条用户消息必须后跟一条助理消息。

### 评估者不提供反馈

检查以下条件：

* 该组织仍然启用 LangChain Tuned Evaluators。
* 线程至少包含两条踪迹。
* 代理环境的[thread idle time](/langsmith/online-evaluations-multi-turn#check-the-idle-time)已过。
* 线程与评估器的过滤器和采样配置相匹配。
* 该线程包含受支持的消息格式的完整用户与助手交换。

要检查评估器活动，请在 **跟踪** 页面上打开代理环境的 **在线评估器** 选项卡，然后单击评估器行中的 **日志**。

### 启用该功能不会立即生效

组织设置可能需要几秒钟的时间才能传播。如果 LangSmith 报告托管评估器设置仍在生效，请等待几秒钟，然后重试。

## 另请参阅

* [Manage evaluators](/langsmith/evaluators)
* [Set up multi-turn online evaluators](/langsmith/online-evaluations-multi-turn)
* [Trace with threads](/langsmith/threads)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/tuned-evaluators.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。