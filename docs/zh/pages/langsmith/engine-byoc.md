<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: LangSmith Engine on BYOC | https://docs.langchain.com/langsmith/engine-byoc -->

# LangSmith BYOC 引擎

在 BYOC 数据平面上设置 LangSmith 引擎，包括提供程序、存储库和通知配置。

在 [BYOC](/langsmith/byoc) 数据平面上，[LangSmith Engine](/langsmith/engine) 分析跟踪以查找重复出现的问题并建议修复。 LangChain 安装引擎。您不编辑 Helm 值。

> [!注意]
>
> [Red Teaming](/langsmith/engine-red-teaming)、[automatic fix validation](/langsmith/engine-fix-validation) 和 [goals](/langsmith/engine-goals) 仅在 LangSmith 云上可用。

要在数据平面上设置引擎：

1.联系您的LangChain客户团队为数据平面启用引擎。
2. 作为组织管理员，转到 **设置** > **引擎**，选择数据平面，然后打开引擎。您需要访问该数据平面上的工作区。此设置适用于所选平面上的所有工作区。
3. 在**引擎模型提供程序**中，[configure and test your providers](/langsmith/engine-self-hosted-model-providers#choose-model-providers)，然后打开至少一个通过**测试连接**的提供程序。要编辑提供商，您需要组织中的 `organization:manage-model-secrets` 和所选工作区中的 `issues:read`。 BYOC 不使用LangSmith 智能进行推理。如果您的数据平面具有为 Amazon Bedrock 配置的云身份，您可以使用它而不是保存的凭证。检查[Bedrock region and model access requirements](/langsmith/engine-self-hosted-model-providers#choose-model-providers)。
4. 作为工作区管理员、工作区编辑者或具有自定义 [role](/langsmith/rbac) 的用户，该自定义 [role](/langsmith/rbac) 在工作区和环境项目 [turn on Engine for an agent environment](/langsmith/engine-setup#turn-on-engine-on-self-hosted-langsmith-or-byoc) 上授予 `issues:read` 和 `issues:create`。
5. （可选）如果您希望引擎在第一次分析中使用源代码，请在单击**开始分析**之前连接源代码。对于 GitHub，组织管理员 [configures the GitHub App](/langsmith/engine-self-hosted-github#configure-the-app-on-byoc) 和工作区用户连接存储库。对于 GitLab，工作区管理员[connects GitLab](/langsmith/engine-repositories#connect-gitlab) 和工作区用户添加项目。
6. （可选）作为组织管理员，在数据平面的 **设置** > **组织集成** > **Slack** 下[configure the Slack app](/langsmith/self-host-slack#create-your-slack-app-on-byoc)。然后是[connect a Slack workspace](/langsmith/self-host-slack#connect-a-slack-workspace)，然后添加[notification destinations](/langsmith/engine-notifications#notify-a-slack-channel)。

要将引擎问题从 LangSmith 云或自托管 LangSmith 移至数据平面，请参阅 [Migrate to BYOC](/langsmith/byoc-migration#complete-the-engine-manual-steps)。

## 另请参阅

* [LangSmith Engine on self-hosted](/langsmith/engine-self-hosted)
* [Configure model providers for Engine on self-hosted and BYOC](/langsmith/engine-self-hosted-model-providers)
* [Configure GitHub for Engine on self-hosted and BYOC](/langsmith/engine-self-hosted-github)

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/engine-byoc.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。