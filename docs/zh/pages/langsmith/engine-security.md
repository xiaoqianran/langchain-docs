<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: LangSmith Engine security | https://docs.langchain.com/langsmith/engine-security -->

# LangSmith 引擎安全

LangSmith 引擎如何处理您的数据、GitHub、GitLab 和模型子处理器控件来管理其访问及其合规性状态。

[LangSmith Engine](/langsmith/engine) 审查 LangSmith 中已有的跟踪数据，显示问题并确定问题的优先级，并打开拉取请求，其中包含建议的修复、建议的即时更改和评估。

引擎是选择加入、建议性的，并且从不训练您的数据，并且它在 LangSmith 的 SOC 2 Type II 和 ISO 27001 控制下运行。本页面介绍了 Engine 如何处理您的数据、管理其 GitHub、GitLab 和模型访问的控件，以及 LangSmith 云中 Engine 的合规性状况。有关引擎如何在自托管部署中运行的信息，请参阅[Engine on self-hosted](/langsmith/engine-self-hosted)。

引擎作为 LangSmith 的一部分交付，并继承了 LangSmith 的安全性和合规性态势，并具有涵盖以下部分中描述的 AI 推理层的附加控制。默认情况下，引擎永远不会开启，只能由[Organization Admin](/langsmith/rbac#organization-admin)启用，适用于任何计划的组织。对于LangSmith的平台级控制，包括数据加密和区域处理，请参见[Regions FAQ](/langsmith/regions-faq)和[LangChain Trust Center](https://trust.langchain.com/)。

## 数据引擎使用什么在LangSmith云中，引擎对您已选择与LangChain共享的数据进行操作：您发送到LangSmith的跟踪数据，以及您通过LangChain管理的GitHub应用程序授予的GitHub存储库内容（请参阅[GitHub integration](#github-integration)），或您连接的GitLab帐户可以访问的GitLab项目（请参阅[GitLab integration](#gitlab-integration)）。启用引擎不会引入其他客户数据源。下表总结了引擎读取的内容、它所在的位置以及它支持的功能。

| **数据来源** | **引擎读取什么** | **存储和持久性** | **启用** |
| - | - | - | - |
| LangSmith 工作区内容 |跟踪您存储在 LangSmith 中的数据和其他工作区内容，例如提示和评估器。 |在您的LangSmith租户内。 [Trace retention](/langsmith/usage-and-billing#retention-periods) 是基础或扩展，根据项目选择。 |问题检测、优先级排序和评估建议。 |
| GitHub 存储库 |来自您连接的存储库的源代码和存储库上下文（请参阅[GitHub integration](#github-integration)）。 |在每次分析运行期间，在隔离的、LangChain 管理的沙箱内进行处理，然后丢弃。 |使用建议的代码修复来编写拉取请求。 ||亚搏体育appGitLab项目|连接的 GitLab 帐户可以访问的项目的源代码和项目上下文（请参阅[GitLab integration](#gitlab-integration)）。 |在每次分析运行期间，在隔离的、LangChain 管理的沙箱内进行处理，然后丢弃。访问令牌加密存储在LangSmith中。 |将请求创作与建议的代码修复合并。 |
|模型提供者（推理）|仅包含每个分析任务所需的内容。 |配置为每个引擎模型提供商的零数据保留（请参阅[Model subprocessors](#model-subprocessors)）。 |引擎推理和生成。 |

> [!注意]
>
> 引擎的读取范围可能会随着时间的推移而扩大。此页面已更新以反映重大变化。上次审核日期为 2026 年 9 月 16 日。

发送到引擎的跟踪内容可以包括用户消息、工具输出和 PII，并且该内容会在每个分析任务的零数据保留下发送到模型子处理器。要在迹线达到LangSmith之前删除敏感字段，请使用[client-side masking](/langsmith/mask-inputs-outputs)。

发动机输出是建议性的。它显示并跟踪问题，提出拉取请求，并推荐用于离线评估的数据集示例。您的工程师和您的分支机构保护和审查政策决定运送什么。

## GitHub 集成在LangSmith云中，引擎通过LangChain管理的GitHub应用程序连接到GitHub.com。自托管部署使用[operator-managed App for their GitHub environment](/langsmith/engine-self-hosted-github)。 [BYOC](/langsmith/byoc) 部署使用您注册的应用程序和[configure in the LangSmith UI](/langsmith/engine-self-hosted-github#configure-the-app-on-byoc)。对于 GitLab，请参阅 [GitLab integration](#gitlab-integration)。尚不支持 Bitbucket 和其他版本控制提供程序。

该应用程序的范围是：

* **对您在安装时选择的存储库的读取访问权限**。
* **写访问** 以打开来自它创建的新分支的拉取请求。推送到现有分支受您的分支保护规则的约束。

Access 使用 GitHub 的标准应用程序模型：每个操作都通过一个短暂的安装令牌运行，该令牌在一小时后过期，不能超出安装时授予的权限，并且无法访问您未选择的存储库。代币是在每次分析运行时铸造的，而不是作为长期凭证持有。源代码仅供引擎自动分析读取，正常运行时LangChain人员不浏览。对于每次运行，所选存储库都会克隆到隔离的、网络限制的沙箱中，仅用于该运行，并在运行完成时删除（如果运行中断，最多一小时内）。默认情况下，引擎自身的分析操作痕迹被屏蔽。

您可以随时通过从 GitHub 组织卸载应用程序来撤销 Engine 对 GitHub 的访问权限。

## GitLab 集成

在LangSmith云中，引擎使用工作区管理员保存在LangSmith中的个人访问令牌连接到GitLab.com或自我管理的GitLab实例，通常用于专用的[service account](/langsmith/engine-repositories#prepare-a-service-account)。令牌需要`api`范围。只有拥有`workspaces:manage`权限的用户才能连接或断开GitLab。在 [self-hosted LangSmith](/langsmith/self-hosted) 和 [BYOC](/langsmith/byoc) 上，连接及其令牌存储在您的部署中。

该令牌充当其 GitLab 帐户：* **到达**：引擎只能访问该帐户所属的组和项目。引擎至少需要开发人员角色来读取代码、推送修复分支和打开合并请求。 LangSmith 需要维护者角色来注册合并请求 webhook。
* **写入范围**：与 GitHub 应用程序安装令牌不同，GitLab 访问令牌无法缩小到选定项目或只读访问权限。引擎仅推送自己的修复分支，但帐户的角色和分支保护规则决定令牌可以更改的内容。仅将帐户添加到引擎需要的项目中，并保护引擎不应推送到的分支。

保存令牌时，LangSmith 负责保管该令牌。它会立即轮换令牌，因此管理员粘贴的值将停止工作，并且 LangSmith 保留唯一的工作副本（静态加密）。 LangSmith 在每个生命周期中更新令牌，一次最多一年，并在管理员断开与 GitLab 的连接时撤销它。删除工作区会删除其连接，但不会撤销令牌，令牌随后会自行过期。对于每次运行，Engine 都会将其跟踪的 GitLab 项目克隆到用于 GitHub 存储库的同一个隔离的、网络受限的沙箱中。沙箱外部的代理仅将令牌添加到这些项目的 Git 请求中，因此沙箱中的代码无法读取令牌或将其用于 GitLab API 调用。红队运行使用只读存储库凭据。由于 GitLab 访问令牌无法限制为读取访问权限，因此 Red Teaming 运行不会收到它，也不使用 GitLab 项目。

每个工作区的合并请求 Webhook 都有自己的 URL 和密钥。 LangSmith 验证每次交付的秘密，并且交付只能更新该工作区的问题。

连接和断开 GitLab 在[audit logs](/langsmith/audit-logs)中记录为`upsert_gitlab_connection`和`delete_gitlab_connection`。

您可以随时撤销引擎对 GitLab 的访问权限，方法是在 **设置** > **集成** > **GitLab** 下断开与 GitLab 的连接，或者撤销令牌或删除 GitLab 中的帐户。

## 模型子处理器在 LangSmith Cloud 中，Engine 的模型子处理器（目前为 OpenAI、Anthropic、Fireworks 和 Baseten）被配置为零数据保留，并且根据与 LangChain 的协议，禁止使用客户数据来训练或微调其模型。 [LangChain Trust Center](https://trust.langchain.com/)公布权威分处理商名单。

在自托管部署中，每个组织选择 Engine 运行其模型的方式：

* **LangSmith 智能 (LSI)：** 引擎根据本页上的承诺通过 LSI 使用 Amazon Bedrock。
* **您自己的模型提供商：** 引擎使用您的凭据调用 Anthropic、OpenAI、Amazon Bedrock、Google Vertex AI 或 Azure AI Foundry。这些提供商根据您与他们的协议处理引擎的请求，并且LangChain仅接收使用元数据。

在 [BYOC](/langsmith/byoc) 部署中，引擎仅在您自己的模型提供程序上运行。

参见[Choose how Engine runs its models](/langsmith/engine-self-hosted#choose-how-engine-runs-its-models)。

## 关键安全控制

在LangSmith Cloud中，引擎在LangSmith的基线之上添加了以下控件：* **显式选择加入**：引擎默认情况下不会开启，只能由组织管理员启用。
* **咨询输出，人工掌舵**：引擎不会自动合并、自动部署或对您的系统采取破坏性操作。每个提议的更改都是一个拉取请求，遵循您的分支保护、审查和合并策略。建议的提示更改将写入LangSmith中的单独建议记录中，并且在授权用户明确应用它们之前不会修改任何提示。在这两条路径中，由人类决定运送什么。
* **每个引擎模型提供程序配置的零数据保留**：推理供应商不会在请求之外保留提示和完成。
* **不使用客户数据来训练或微调任何模型**：每个提供商均受协议约束，不得使用客户内容进行培训。
* **逻辑租户隔离**：引擎对数据的访问仅限于您的 LangSmith 租户。应用程序级控制可防止跨租户访问，这与 LangSmith Cloud 的租户模型一致。每个分析运行都在其自己的隔离沙箱内执行。* **可审核性**：引擎将其工作显示为 GitHub 拉取请求或 GitLab 合并请求，并在 [Engine tab](/langsmith/engine-recommendations) 上的问题列表中提供支持上下文。代码更改流经您的分支保护、审查和自动构建控制，因此您的软件开发生命周期仍然是发布内容的记录系统。
* **客户端 PII 清理**：LangSmith 的 [client libraries](/langsmith/mask-inputs-outputs) 可以在将痕迹发送到 LangSmith 之前从痕迹中删除敏感内容。建议处理受监管数据的客户使用。
* **由LangChain** 管理的模型选择：LangChain 选择用于这些子处理器中每个引擎任务的特定模型，并且可能会更改该集中的选择，而无需单独通知。添加任何新的子处理者都遵循标准的子处理者更改通知流程。
* **撤销和删除**：您可以随时通过卸载App来撤销GitHub访问权限，通过断开GitLab连接来撤销GitLab访问权限，并通过[Engine settings](/langsmith/engine-setup#pause-engine-or-delete-its-recommendations)中的**删除所有问题**删除引擎的发现结果。跟踪数据遵循您的 LangSmith [retention and purging](/langsmith/data-purging-compliance) 设置。

## 合规姿态Engine 在LangSmith 的控制环境下运行，该环境每年根据 SOC 2 Type II 进行审核并通过 ISO 27001 认证。Engine 的模型子处理器列在[LangChain Trust Center](https://trust.langchain.com/) 上，这是采购和数据保护影响评估的权威来源。

## 人工智能固有的风险和缓解措施

以下风险是人工智能辅助代码生成所固有的。 LangChain 缓解了产品中的每个问题，并且您的代码审查工作流程提供了第二层防御。

* **不正确或幻觉的建议**：在任何代码落地之前，所有引擎输出都会经过正常的拉取请求审查和自动检查。
* **通过跟踪内容提示注入**：跟踪数据可以包括从外部源（例如 Web 工具输出）反映的对抗性内容。引擎从此类跟踪中产生的任何建议在代码落地之前仍然要经过人工拉取请求审查。小心处理来自不可信来源的痕迹。
* **超出范围的决策**：引擎仅对跟踪和连接的存储库进行推理。依赖于上下文引擎无法看到的问题（例如票务系统中的业务规则更改）仍然是人类的责任。

## 另请参阅* [LangSmith Engine](/langsmith/engine)
* [Set up Engine](/langsmith/engine-setup)
* [Engine on self-hosted LangSmith](/langsmith/engine-self-hosted)
* [Engine on BYOC](/langsmith/engine-byoc)
* [Engine notifications](/langsmith/engine-notifications)
* [Prevent logging of sensitive data in traces](/langsmith/mask-inputs-outputs)
* [Data purging for compliance](/langsmith/data-purging-compliance)
* [Audit logs](/langsmith/audit-logs)
* [Regions FAQ](/langsmith/regions-faq)
* [LangChain Trust Center](https://trust.langchain.com/)

## 联系方式

对于安全问题，请联系[trust@langchain.dev](mailto:trust@langchain.dev)。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/engine-security.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。