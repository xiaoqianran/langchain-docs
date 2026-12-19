<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Migrate to BYOC | https://docs.langchain.com/langsmith/byoc-migration -->

# 迁移到 BYOC

将用户、数据集、提示、实验、队列资源和其他数据从现有 LangSmith 实例复制到 BYOC 数据平面。

[LangSmith data migration tool](https://github.com/langchain-ai/langsmith-data-migration-tool) 将数据从现有 LangSmith 云组织或 [self-hosted](/langsmith/self-hosted) 实例复制到 BYOC 数据平面。该工具复制数据（而不是移动数据），因此源实例在移动过程中保持不变并保持可用。

在数据平面处于活动状态且可访问后运行迁移。要创建一个，请按照 [Get started](/langsmith/byoc#get-started) 中的云入门指南进行操作。跟踪迁移仅在 AWS 上可用。联系LangChain团队安排，并在工具旁边规划[manual steps](#move-data-the-tool-does-not-migrate)。

## 支持的资源

该工具在源实例和目标数据平面之间迁移以下资源：|资源 |详情 |
| - | - |
|用户和角色 |自定义角色、组织成员和工作区成员资格。 |
|数据集 |数据集及其示例和文件附件。 |
|实验|实验、实验运行和反馈随数据集一起迁移。 |
|注释队列 |队列配置和设置。迁移的队列开始为空。 |
|自动化规则 |映射到目标项目的项目自动化规则。 |
|提示|提示完整的提交历史记录。 |
|图表|监控图表和仪表板。 |
|定制型号定价|工作区-自定义模型价格条目。 |
|发动机问题 |每个代理环境的引擎配置和检测到的问题。问题作为元数据迁移，包括建议的修复，没有链接的跟踪或拉取请求。 |
|舰队|代理、共享技能、MCP 服务器、集成、身份验证提供程序、计划、触发器、Webhooks、使用限制、沙箱策略和工作区机密。 |
|上下文中心 | Context Hub 代理和技能，包括文件、存储库元数据、提交历史记录和提交标签。 |

每种资源类型都有自己的命令、标志和警告。命令参考参见[tool README](https://github.com/langchain-ai/langsmith-data-migration-tool/blob/main/README.md)。## 使用工具迁移

**1.安装工具**

使用 `uv`、`uvx` 或 `pip` 安装最新版本。有关当前安装命令，请参阅[Installation](https://github.com/langchain-ai/langsmith-data-migration-tool#installation)。

验证安装：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith-migrator --help
```

**2.创建目标工作区**

实例之间的工作空间 ID 不同，因此首先在数据平面中创建目标工作空间。创建每个工作区时选择数据平面。工作空间创建后无法移动到另一个数据平面。参见[Organizations, data planes, and workspaces](/langsmith/byoc-usage#organizations-data-planes-and-workspaces)。

迁移命令针对每个工作区对运行。对每一对重复这些操作。

**3.创建目标代理环境**

在迁移自动化规则、图表或引擎问题之前，在目标工作区中创建所需的 [agent environments](/langsmith/agent-environments)。 LangSmith 分配每个环境的跟踪器会话名称，因此该工具无法按名称将源项目与环境进行匹配。在后续步骤中明确映射它们。

**4.配置连接详细信息**

设置源和目标凭据以及端点：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_OLD_API_KEY="<source_instance_key>"
export LANGSMITH_NEW_API_KEY="<data_plane_key>"
export LANGSMITH_OLD_BASE_URL="<source_instance_api_url>"
export LANGSMITH_NEW_BASE_URL="https://<data_plane_host>"
export LANGSMITH_VERIFY_SSL=true
```> [!注意]
>
> `OLD` 指您当前的 LangSmith 部署，`NEW` 指目标 BYOC 数据平面：
>
> * **`LANGSMITH_OLD_API_KEY`**：当前部署中的 API 密钥，有权读取要迁移的所有资源。对于位于 [smith.langchain.com](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=langsmith-byoc-migration) 的 LangSmith 云，请在 **设置 > API 密钥** 下创建它。对于另一个云区域或自托管实例，请使用该部署的 UI。
> * **`LANGSMITH_NEW_API_KEY`**：在托管您的 BYOC 组织的 LangSmith UI 中的 **设置 > API 密钥** 下创建的 API 密钥。请参阅[Regions and cloud providers](/langsmith/byoc#regions-and-cloud-providers)了解每个云上的 URL。将其范围限定为目标 BYOC 数据平面中的工作区。参见[Create an API key](/langsmith/create-account-api-key#api-keys)。
> * **`LANGSMITH_OLD_BASE_URL`**：您当前部署的 API URL。对于 GCP US 中的 LangSmith 云，请使用 `https://api.smith.langchain.com`。对于另一个云区域，使用其 [regional API URL](/langsmith/create-account-api-key#configure-the-sdk)。对于自托管 LangSmith，请使用您实例的 API URL。
> * **`LANGSMITH_NEW_BASE_URL`**：您的目标 BYOC 数据平面的 API URL，包括 `https://`。在 **设置 > 数据平面** 下找到它。参见[Find your data plane endpoint](/langsmith/byoc-usage#find-your-data-plane-endpoint)。> [!警告]
>
> 目标键的范围必须位于目标数据平面中的工作区。组织范围的密钥不起作用。
>
> 要迁移具有所有者的舰队代理，请使用个人访问令牌 (`lsv2_pt_*`) 作为目标密钥。 Workspace API 密钥不携带用户身份，因此使用它们创建的代理没有所有者。

**5.测试两个连接**

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith-migrator test
```

**6。将源项目映射到代理环境**

自动化规则、图表和引擎问题按 ID 引用项目，并且 ID 因实例而异。如果没有映射，该工具将按名称匹配项目，并为其无法匹配的任何源项目创建新的目标项目，而不是使用代理环境。

将项目映射到环境：

1. 列出源项目 ID：

   ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   langsmith-migrator list-projects --source
   ```

2. 对于每个目标代理环境，[resolve the agent environment](/langsmith/resolve-an-agent#resolve-an-agent-and-query-its-runs) 并复制返回的`session_id`。这个值就是环境的`tracer_session_id`。

3. 将映射保存在 JSON 文件中，其中每个源项目 ID 作为键，目标环境的 `tracer_session_id` 作为其值：

   ```json theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
   {
     "<source-project-id>": "<environment-tracer-session-id>"
   }
   ```

运行迁移时使用 `--project-mapping` 传递文件。 `migrate-all`、`rules`、`charts` 和 `issues` 命令接受它。要以交互方式映射项目，请使用 `--map-projects`。**7.运行迁移**

使用交互式向导浏览每种资源类型：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
langsmith-migrator migrate-all --project-mapping mapping.json
```

要一次迁移一种资源类型，请改为运行其命令，例如 `datasets`、`prompts` 或 `fleet`。添加 `--dry-run` 以预览步骤而无需编写，并添加 `-v` 以进行详细输出。使用 `langsmith-migrator resume` 重试上一个会话中待处理或失败的项目。

有关每个命令标志、工作区映射和项目映射，请参阅 [tool README](https://github.com/langchain-ai/langsmith-data-migration-tool/blob/main/README.md)。

## 完成舰队手动步骤

[Fleet](/langsmith/fleet/index)资源使用`fleet`命令迁移，但某些值不能跨实例。迁移后在目标工作区中完成以下操作：* **重新输入秘密值**：Fleet API 不返回秘密值。该工具将工作区机密和身份验证提供程序客户端机密创建为空占位符。
* **重新验证 OAuth 连接**：每用户代理连接（例如 Gmail、Slack 和 GitHub）与各个用户令牌绑定。每个用户都必须重新连接。
* **重新共享代理**：每用户访问列表仅保留目标上存在的用户 ID。该工具报告它删除了哪些用户。
* **检查代理模型**：当目标目录不提供源模型时，该工具会替换模型。它记录每次替换。
* **配置基础设施级别设置**：OAuth 提供程序、GitHub 应用程序和 Slack 应用程序可以在 `Settings > Oauth Providers` 和 `Fleet > Integrations` UI 中重新创建。

队列迁移器绝不会覆盖目的地上已存在的资源，因此重新运行 `fleet` 是安全的。

## 完成引擎手动步骤使用 `issues` 命令迁移[Engine](/langsmith/engine) 问题。当您传递 `--project-mapping` 时，该命令将使用您的项目映射。否则，它会为每个源项目创建一个目标项目，其中包含无法按名称匹配的引擎数据。问题仅作为元数据迁移，并且该命令会跳过目标上已存在的问题和项目配置。

要在数据平面中运行引擎，请按顺序完成以下步骤：

1. **为数据平面启用引擎**：LangChain 运算符为您的数据平面启用引擎。请联系您的 LangChain 客户团队索取。
2. **打开引擎**：组织管理员转到 **设置** > **引擎**，选择数据平面，然后打开引擎。
3. **设置模型提供程序**：在目标数据平面中，组织管理员添加提供程序凭据或使用配置的云身份。凭证不会迁移。运行**测试连接**，然后打开至少一个通过的提供程序。参见[Engine on BYOC](/langsmith/engine-byoc)。
4. **重新连接 GitHub**：在目标中配置 GitHub 应用程序，然后在使用 Engine 的每个代理环境中重新连接存储库。存储库设置会迁移，但它们仅在目标具有 GitHub 连接后才起作用。参见[Configure GitHub for Engine on BYOC](/langsmith/engine-self-hosted-github#configure-the-app-on-byoc)。5. **重新创建通知目标**：连接您的 Slack 应用程序并再次添加 Slack、Jira 或 Webhook 目标。参见[Engine notifications](/langsmith/engine-notifications)。
6. **让引擎重新检测跟踪**：迁移的问题没有链接的跟踪、拉取请求或建议的操作。引擎在分析数据平面中的跟踪时将新跟踪链接到问题。

## 移动工具不迁移的数据

### 痕迹

跟踪迁移仅在 AWS 上可用。在 AWS 上，联系 LangChain 团队安排跟踪迁移到您的 BYOC 数据平面。数据迁移工具不迁移痕迹。

要保留历史跟踪的单独副本，请将 [bulk export](/langsmith/data-export) 保存到与 S3 兼容的存储桶中。

要移动跟踪的代理，请创建范围仅限于数据平面中工作区的 API 密钥，然后重新指向每个代理：

* **切换**：将 `LANGSMITH_ENDPOINT` 设置为数据平面端点，将 `LANGSMITH_API_KEY` 设置为新密钥。参见[Trace to a data plane](/langsmith/byoc-usage#trace-to-a-data-plane)。
* **双跟踪**：在转换期间写入旧实例和数据平面。参见[Trace to multiple endpoints](/langsmith/byoc-usage#trace-to-multiple-endpoints)。

### 已部署代理

将在现有实例上运行的代理重新部署到数据平面中的工作区中。使用 LangSmith UI 或 API。您可能还需要在数据平面集群中重新创建服务帐户、映像拉取机密和其他资源。对于代理数据库和缓存，选择以下选项之一：

* 在数据平面中创建新实例并将重新部署的代理指向它们。从空开始，或从旧实例的备份恢复。
* 将重新部署的代理指向您的现有数据库实例，并通过专用连接（例如网络对等互连或云的专用端点服务（AWS PrivateLink、GCP Private Service Connect 或 Azure Private Link））从数据平面集群访问它们。

有关更多信息，请参阅[Deploy agents](/langsmith/deploy-overview)。

### 见解报告

[Insights](/langsmith/insights) 报告不会跨实例迁移。要保留报告，请在 LangSmith UI 中打开其详细信息，然后选择 **下载**。

## 另请参阅

* [BYOC overview](/langsmith/byoc)
* [BYOC usage](/langsmith/byoc-usage)
* [Bulk export trace data](/langsmith/data-export)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/byoc-migration.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。