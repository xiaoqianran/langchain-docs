<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: View usage | https://docs.langchain.com/langsmith/view-usage -->

# 查看使用情况

LangSmith 中提供了哪些使用数据、每个指标的含义以及自托管的不同之处。

LangSmith 提供了有关 [organization's](/langsmith/administration-overview) 使用情况的多种视图，具体取决于您的 [plan](/langsmith/pricing-plans) 和 [hosting type](/langsmith/platform-setup)。本页介绍了哪些数据可用、每个指标的含义以及适用于 [Self-hosted](/langsmith/self-hosted) 的限制。

## 使用视图

|查看 |在哪里可以找到它 |谁能看到|计划可用性 |
| - | - | - | - |
| [Usage graph](#usage-graph) |设置 > 组织 > 使用情况仪表板 > 每月使用情况 |所有组织成员 |所有计划|
| [Granular usage](#granular-usage) |设置 > 组织 > 使用情况仪表板 > 精细使用情况 |所有组织成员 |所有计划|
| [Contract usage](#contract-usage) |设置 > 组织 > 合同使用（企业）或信用使用（自助）|具有 `organization:billing:read` 的成员（默认为组织管理员和操作员）|具有预付费网关积分的企业和自助云 |
| [Invoices](#invoices) |设置 > 组织 > 发票 |所有组织成员 |仅自助云 |
| [Evaluator spend](/langsmith/evaluator-spend) |评估者页面，评估者详细信息 |所有工作区成员 |每周跟踪一次，于周一上午 12 点（世界标准时间）重置，与下面的每月计费周期分开 |
| [LLM Gateway spend](/langsmith/llm-gateway-monitoring) | LLM 网关 > 使用 |具有 `runs:read-stats` 和 `projects:read` 的工作区成员 | Plus 和 Enterprise |

## 使用图使用情况图表显示 [organization](/langsmith/administration-overview#organizations) 的聚合跟踪消耗，按 [workspace](/langsmith/administration-overview#workspaces) 细分。它涵盖当前计费周期，并且不显示支出 - 有关支出，请参阅发票。

导航到 **设置** > **组织** > **使用情况仪表板**，然后选择 **每月使用情况** 选项卡。

### 可计费指标

|公制|这算什么 |
| - | - |
| **LangSmith 痕迹（基本电荷）** |在计费期间发送到LangSmith的每个跟踪，无论数据保留层如何。 |
| **LangSmith 跟踪（扩展数据保留升级）** |痕迹升级至[extended retention](/langsmith/usage-and-billing#retention-periods)。这些费用是在基本费用之外收取的。 |
| **LangSmith 部署运行** |已部署的LangGraph代理的端到端调用。有关定价详情，请参阅[LangSmith Agent Server billing](/langsmith/billing#langsmith-deployment-billing)。 |
| **LangSmith 舰队运行** | [Fleet](/langsmith/fleet) 代理的端到端调用。单独跟踪云托管和自托管部署。 |
| **LangSmith 执行的部署节点** |跨部署代理的单独LangGraph节点执行。已部署代理图中的每个步骤都算作一个节点执行。单独跟踪云托管和自托管部署。 |

有关跟踪保留层的更多详细信息，请参阅[Data retention](/langsmith/usage-and-billing#data-retention)。> [!注意]
>
> 使用情况图表使用术语 `tenant_id` 与工作区 ID 互换。

## 合约使用

合同使用情况显示您的组织消耗了多少预付费承诺。企业组织将其视为**合同使用**。购买预付费[Gateway Credits](/langsmith/llm-gateway-credits)的自助云组织看到与**信用使用**相同的视图。

导航到 **设置** > **组织** > **合同使用** (企业)，或 **设置** > **组织** > **信用使用** (自助服务计划)。

该视图显示：

* **使用情况摘要**：总使用量、总积分和任何超额。当使用量超过您的预付费承诺总额时，就会出现超额。
* **承诺进度条**：每个承诺的视觉指示器显示消耗的百分比以及已用与剩余的美元金额。合同可以有多个承诺，适用于不同的时间段（例如，多年期合同的第一年和第二年）或不同的产品。
* **每月使用量图表**：显示合同期内每个月的使用量的条形图。
* **产品价格**：您的授权产品及其定价表。> [!注意]
>
> 合约使用需要[⟦T4⟧ permission](/langsmith/organization-workspace-operations)。它仅适用于拥有企业合同或预付网关积分的组织。

> [!注意]
>
> 如果您的合同跨越同一计费实体下的多个组织，则合同使用情况视图将显示所有这些组织中累计的**组合**使用情况，而不仅仅是您当前查看的组织。 [Granular usage](#granular-usage) 始终仅限于单个组织，因此要查看特定组织的精细使用情况，请切换到该组织并单独查看其精细使用情况。

> [!注意]
>
> 自托管实例从`beacon.langchain.com`获取此视图的数据。请求及返回字段请参见出口页面[Contract usage](/langsmith/self-host-egress#contract-usage)。

## 发票

**仅自助云计划**提供发票。企业云组织有一个单独的使用视图来跟踪支出。

导航至 **设置** > **组织** > **发票** 以查看您的使用情况如何转化为支出。显示的第一张发票是您当月发票的草稿，反映了您迄今为止的运行支出。

## 细化使用粒度使用提供了在您选择的时间范围内按您选择的维度（工作空间、项目、用户或 API 密钥）细分的跟踪计数。这对于追查跟踪使用情况、识别高使用率用户或审核跟踪活动等任务非常有用。

> [!注意]
>
> 精细的使用属性跟踪计数，它决定您的 LangSmith 跟踪费用。它不归因于模型支出。要收取通过 LLM 网关路由的请求的模型支出，请参阅 [Attribute spend for chargebacks](/langsmith/llm-gateway-monitoring#attribute-spend-for-chargebacks)。有关其他轨迹上记录的模型成本，请参阅[Cost tracking](/langsmith/cost-tracking)。

导航到 **设置** > **组织** > **使用情况仪表板**，然后选择 **精细使用情况** 选项卡，或使用 [granular usage API](/langsmith/granular-usage)。

### 这里的“痕迹”是什么意思

精细使用视图对**跟踪**进行计数：根级别运行及其所有子跨度均算作一个单元。这与 [billing](/langsmith/billing) 使用的单位相同。它不会单独计算各个范围、令牌或模型调用。

### 记录使用情况时粒度使用按**插入时间**（当LangSmith接收并存储跟踪时）记录跟踪，而不是按其在应用程序中运行的时间记录。实际上，这种差异通常可以忽略不计，但以显着延迟发送的跟踪（例如，缓冲的 SDK 上传）可能会出现在比预期更晚的时间段中。

有关分组选项、时间段大小和 API 参考，请参阅[Granular billable usage](/langsmith/granular-usage)。

## 自托管限制

由于计费基础设施的差异，自托管 LangSmith 与 [Cloud](/langsmith/cloud) 相比具有一组不同的可用使用视图。

| **功能** | **自托管可用性** |
| - | - |
|细化使用（追踪归因）|可用的。版本要求请参见[Granular billable usage](/langsmith/granular-usage)。 |
|使用图（聚合痕迹）|具有在线许可证即可使用。参见[Aggregate usage on Self-hosted](#aggregate-usage-on-self-hosted)。 |
|合约使用 |除非在离线（气隙）模式下运行，否则可用。参见[Billing telemetry](/langsmith/self-host-egress#billing-telemetry)。 |
|发票和付款管理 |不可用（计费在LangSmith外部处理）|

### 自托管的聚合使用情况使用情况图表可在具有在线许可证的自托管运行 Helm Chart 0.9.5 或更高版本上使用。 LangSmith 自动生成并同步组织使用情况图表，可在**设置** > **组织** > **使用情况仪表板** > **每月使用情况**下找到：

* **工作空间的使用情况**：每个工作空间的跟踪计数（根运行）
* **组织使用情况**：整个组织的总跟踪计数

图表每 5 分钟刷新一次以包含新工作区，并且不可编辑。

使用离线（气隙）许可证的安装不会显示使用情况图表，因为它从 `beacon.langchain.com` 读取数据。详情请参见[Billing telemetry](/langsmith/self-host-egress#billing-telemetry)。请使用 [Granular usage](#granular-usage) 查看安装中记录的使用情况。

有关以编程方式访问跟踪计数的信息，请参阅[View trace counts across your organization](/langsmith/self-host-organization-charts)。

## 相关资源

* [Granular billable usage API reference](/langsmith/granular-usage)
* [Manage billing](/langsmith/billing)
* [Data retention and usage limits](/langsmith/usage-and-billing#data-retention)
* [Track and limit evaluator spend](/langsmith/evaluator-spend)
* [Monitor LLM Gateway activity](/langsmith/llm-gateway-monitoring)
* [Organization and workspace operations](/langsmith/organization-workspace-operations)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/view-usage.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。