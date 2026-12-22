<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Audit logs | https://docs.langchain.com/langsmith/audit-logs -->

# 审核日志

跟踪和审查整个 LangSmith 组织的管理操作，以确保安全性、合规性和运营可见性。

> [!注意]
>
> 审核日志可在 [**Enterprise** plans](/langsmith/pricing-plans) 上找到。如果您有兴趣升级到企业版，[contact our sales team](https://www.langchain.com/contact-sales)。

LangSmith 审核日志提供组织内所采取的管理和配置操作的防篡改记录。他们帮助您回答以下问题：

* **谁**删除了 API 密钥、数据集或部署？
* **什么时候**邀请新成员、修改角色或更新示例？
* **什么**计费、SSO 或数据保留配置发生了更改？
* **哪些**数据集、代理、代理环境或提示 Webhook 被修改？

审核日志对于安全审查、合规性要求和一般操作可见性非常有用。

## 先决条件

* 您的组织必须使用 [**Enterprise** plan](/langsmith/pricing-plans)。
* 您必须拥有`organization:audit-logs:read`权限才能查看审核日志。 [Organization Admin](/langsmith/rbac#organization-admin) 和组织操作员角色包括它。

## 记录什么审核日志记录对组织设置、成员资格、凭据、工作区和其他资源的更改。每个事件包括时间戳、参与者、操作名称、受影响的资源以及是否成功。有关操作名称的完整列表，请参阅[Tracked operations reference](#tracked-operations-reference)。

### SSO 配置事件

在 LangSmith 云和自托管 Helm 图表版本 0.19.0-rc.37 或更高版本上，筛选 `provision_sso_user` 以查看 [just-in-time provisioning](/langsmith/jit-invite-sso#jit-provisioning) 在 SSO 登录期间何时创建组织或工作区成员身份。 LangSmith 为新成员记录一个组织范围的事件，并将配置的用户标识为参与者。不创建成员资格的登录不会产生此事件。

在 API 响应中，`unmapped.original_audit_log.enrichments.sso_provisioning` 标识登录方法（`saml`、`oidc` 或 `self_hosted_oidc`），并包含所创建成员资格的角色 ID 和工作区 ID（如果适用）。在没有工作区过滤器的情况下在组织范围内进行查询。即使配置将用户添加到工作区，该事件也没有 `workspace_id`。

## 在UI中查看审核日志

具有 `organization:audit-logs:read` 的用户可以从 **组织设置 > 审核日志** 浏览审核日志。该表显示每个事件的时间、参与者、工作区、操作、状态和受影响的资源。单击一行可查看 JSON 格式的完整原始事件。使用表格上方的过滤器来缩小结果范围。

审核日志也可通过 [API](#query-audit-logs-via-api) 获取。

## 保留

审核日志最多保留 **400 天**。超过 400 天的事件可能会被自动删除。

## 为自托管部署启用审核日志

审核日志适用于运行 Helm Chart **0.12.33** 或更高版本的 [self-hosted](/langsmith/self-hosted) LangSmith 实例。随着时间的推移，个别业务的覆盖范围不断扩大。介绍各个操作的图表版本请参见[Self-hosted version availability](#self-hosted-version-availability)。

升级后，请使用以下选项之一启用审核日志：

* **为特定组织启用：** 针对您的 LangSmith PostgreSQL 数据库运行以下命令，将 `<organization_id>` 替换为从 UI 中的组织设置页面复制的 ID：

  ```sql theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
  UPDATE organizations SET config = config || '{"can_use_audit_logs": true}' WHERE id = '<organization_id>' AND NOT is_personal;
  ```

* **为所有组织启用：** 将以下环境变量添加到 `values.yaml` 中的 `commonEnv`：

  ```yaml theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
  DEFAULT_ORG_FEATURE_CAN_USE_AUDIT_LOGS: "true"
  ```

  > [!注意]
  >
  > 此环境变量对个人组织没有影响。

有关自托管版本的更多详细信息，请参阅 [self-hosted changelog](/langsmith/self-hosted-changelog)。

## 通过API查询审计日志使用 `GET /api/v1/audit-logs` 端点 ([API reference](/langsmith/smith-api/audit-logs/get-audit-logs)) 检索审核日志事件。结果遵循 [OCSF API Activity](https://schema.ocsf.io/1.7.0/classes/api_activity)​​ 模式。

### 请求示例

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
curl -G \
  'https://api.smith.langchain.com/api/v1/audit-logs' \
  -H 'accept: application/json' \
  -H 'X-API-Key: lsv2_sk_...' \
  -H 'X-Organization-Id: abc123...' \
  -d 'limit=2' \
  --data-urlencode 'start_time=2026-01-01T18:35:16.232Z' \
  --data-urlencode 'end_time=2026-01-13T18:35:16.232Z' \
  --data-urlencode 'operations=create_api_key' \
  --data-urlencode 'operations=delete_api_key'
```

## 响应格式

审核日志事件以 [OCSF v1.7.0 API Activity (Class UID 6003)](https://schema.ocsf.io/1.7.0/classes/api_activity) 格式返回。关键领域：

|领域 |描述 |
| - | - |
| `actor.user.uid` |执行操作的用户的 UUID。 |
| `actor.user.credential_uid` |用于验证请求的 API 密钥、PAT 或服务密钥的 UUID。 `null` 如果用户通过会话（例如 UI）进行身份验证。 |
| `api.operation` | LangSmith 操作名称（例如，`create_api_key`、`delete_workspace`）。有关所有值，请参阅[Tracked operations reference](#tracked-operations-reference)。 |
| `status` | `Success`、`Failure` 或 `Unknown`。 |
| `resources` |受操作影响的资源的 UUID 列表（例如，更新的角色、创建的工作区）。 |
| `metadata.uid` |此审核日志事件的唯一标识符。 |
| `unmapped.original_audit_log` |完整的LangSmith原生审计日志记录，包括`organization_id`和`workspace_id`。 |
| `unmapped.original_audit_log.enrichments.resource_owner_ls_user_id` |拥有操作所操作资源的成员的 UUID，用于记录该资源的操作，例如停用或删除个人访问令牌。与`actor.user.uid`不同的值表示管理员对另一个成员的资源进行了操作。 |

## 转发到外部系统要将审核日志事件转发到外部 SIEM 或日志记录平台，请运行一个计划函数来提取每个新的事件窗口。在当前时间前 2 分钟结束每个窗口，因为事件可能会在请求后大约一分钟出现。有关完整方法和 Splunk 的有效示例，请参阅 [Forward audit logs to a SIEM](/langsmith/audit-logs-siem)。

## 跟踪操作参考

有关当前支持的 `api.operation` 值列表，请参阅 [Get audit logs API reference](/langsmith/smith-api/audit-logs/get-audit-logs) 中的 `operations` 参数。

## 自托管版本可用性

以下列表提供了介绍每个操作的 [self-hosted](/langsmith/self-hosted) Helm 图表版本。所有后续版本都可以进行操作。本节仅适用于[self-hosted](/langsmith/self-hosted)部署；在 LangSmith [cloud](/langsmith/cloud) 上，所有列出的操作都可用。有关 `provision_sso_user` 的预发布报道，请参阅 [SSO provisioning events](#sso-provisioning-events)。

> [!注意]
>
> `0.15.0-rc.*` 候选版本中引入的操作可在 `0.15.0` 稳定版本及更高版本中使用。频道详情请参阅[Release policy](/langsmith/release-versions)。

> [手风琴] 0.12.33
>
> `add_member_to_workspace`、`add_members_to_workspace_batch`、`cancel_bulk_export`、`create_api_key`、`create_bulk_export`、`create_bulk_export_destination`、`create_personal_access_token`、`create_service_key`、`create_tag_key`、`create_tag_value`、 `create_tagging`、`create_workspace`、`delete_api_key`、`delete_personal_access_token`、`delete_service_key`、`delete_tag_key`、`delete_tag_value`、`delete_tagging`、`delete_usage_limit`、`delete_workspace`、 `delete_workspace_member`、`delete_workspace_pending_member`、`set_tenant_handle`、`unshare_entities`、`update_organization_info`、`update_tag_key`、`update_tag_value`、`update_ttl_settings`、`update_usage_limit`、`update_workspace`、 `update_workspace_member`、`update_workspace_secrets`> [手风琴] 0.12.34
>
> `add_basic_auth_users_to_org`、`clone_chart_section`、`confirm_payment_checkout_session`、`create_chart`、`create_chart_section`、`create_deployment`、`create_model_price_map`、`create_org_chart`、`create_org_chart_section`、`create_payment_account_link`、 `create_payment_checkout_session`、`create_payment_setup_intent`、`create_role`、`create_sso_settings`、`delete_chart`、`delete_chart_section`、`delete_deployment`、`delete_model_price_map`、`delete_org_chart`、`delete_org_chart_section`、 `delete_org_member`、`delete_org_pending_member`、`delete_role`、`delete_sso_settings`、`invite_user_to_org`、`invite_users_to_org_batch`、`update_basic_auth_user`、`update_business_info`、`update_chart`、`update_chart_section`、 `update_default_sso_provision_organization`、`update_deployment`、`update_login_methods`、`update_model_price_map`、`update_org_chart`、`update_org_chart_section`、`update_org_member`、`update_payment_method`、`update_payment_plan`、 `update_role`、`update_sso_settings`

> [手风琴] 0.13.3
>
> `update_bulk_export_destination`

> [手风琴] 0.13.32
>
> `clone_dataset`、`create_comparative_experiment`、`create_csv_dataset`、`create_dataset`、`create_example`、`create_examples`、`create_experiment_via_upload`、`create_playground_experiment`、`create_prompt_webhook`、 `delete_comparative_experiment`、`delete_dataset`、`delete_datasets`、`delete_example`、`delete_examples`、`delete_prompt_webhook`、`delete_tracer_session`、`delete_tracer_sessions`、`read_bulk_export_destination`、 `share_dataset`、`test_prompt_webhook`、`unshare_dataset`、`update_dataset`、`update_dataset_splits`、`update_dataset_version`、`update_example`、`update_examples`、`update_prompt_webhook`、 `update_tracer_session`

> [手风琴] 0.13.37
>
> `attach_access_policies`、`create_access_policy`、`create_scim_group`、`create_scim_token`、`create_scim_user`、`delete_access_policy`、`delete_scim_group`、`delete_scim_token`、`delete_scim_user`、 `list_access_policies`、`read_access_policy`、`read_role_access_policies`、`update_scim_group`、`update_scim_token`、`update_scim_user`> [手风琴] 0.15.0-rc.1
>
> `add_annotation_queue_reviewer`、`add_runs_to_annotation_queue`、`batch_query_trace_messages`、`bulk_delete_evaluators`、`claim_pending_organization_invite`、`claim_pending_workspace_invite`、`confirm_sso_user_email`、`count_examples`、`create_alert_rule`、 `create_annotation_queue`、`create_annotation_queue_run_status`、`create_commit`、`create_directory_commit`、`create_evaluator`、`create_experiment_view_override`、`create_feedback_config`、`create_feedback_formula`、`create_filter_view`、 `create_fleet_usage_limit`、`create_fleet_webhook`、`create_forge_configuration`、`create_gateway_policy`、`create_hub_environment`、`create_insights_job`、`create_insights_job_config`、`create_mcp_server`、`create_mcp_vendor_settings`、 `create_onboarding_state`、`create_organization`、`create_playground_settings`、`create_prompt_canvas_quick_action`、`create_sandbox_proxy_profile`、`create_service_account`、`create_tenant`、`create_tool`、`delete_alert_rule`、 `delete_annotation_queue`、`delete_annotation_queue_run`、`delete_annotation_queue_runs`、`delete_annotation_queues`、`delete_directory`、`delete_evaluator`、`delete_experiment_view_override`、`delete_feature_default_model`、`delete_feature_disabled_model`、 `delete_feedback_config`、`delete_feedback_formula`、`delete_filter_view`、`delete_fleet_usage_limit`、`delete_fleet_webhook`、`delete_forge_configuration`、`delete_gateway_policy`、`delete_hub_environment`、`delete_insights_job`、 `delete_insights_job_config`、`delete_mcp_server`、`delete_mcp_vendor_settings`、`delete_pending_organization_invite`、`delete_pending_workspace_invite`、`delete_playground_settings`、`delete_prompt_canvas_quick_action`、`delete_runs`、`delete_sandbox_proxy_profile`、 `delete_service_account`、`delete_tool`、`diff_dataset_versions`、`download_dataset`、`evaluate_experiment`、`execute_custom_code`、`export_annotation_queue`、`export_granular_usage_csv`、`export_usage_backfill_csv`、 `generate_dataset`、`generate_insights_job_config`、`generate_runs_query`、`generate_shared_dataset_query`、`get_annotation_queue`、`get_annotation_queue_archived_size`、`get_annotation_queue_run`、`get_annotation_queue_runs`、`get_annotation_queue_size`、 `get_annotation_queue_total_size`、`get_annotation_queues_for_run`、`get_audit_logs`、`get_bulk_export`、`get_bulk_export_run`、`get_bulk_export_runs`、`get_bulk_export_runs_filtered`、`get_company_info`、`get_dataset_comparison_view`、 `get_dataset_version`、`get_dataset_versions`、`get_example`、`get_experiment_view_override`、`get_experiment_view_overrides`、`get_feedback_formula`、`get_filter_view`、`get_granular_usage`、`get_insights_job`、 `get_insights_job_runs`、`get_login_methods`、`get_mcp_tools`、`get_onboarding_state`、`get_org_dashboard`、`get_org_usage`、`get_org_usage_limits`、`get_organization_billing_info`、`get_organization_info`、 `get_pairwise_queue`、`get_run_cluster`、`get_shared_examples_count`、`get_shared_tokens`、`get_sso_settings`、`get_sso_settings_current`、`get_tag_key`、`get_tag_value`、`get_usage_limits`、 `get_workspace_stats`、`get_workspace_usage_limits_info`、`invalidate_mcp_tools_cache`、`list_annotation_queues`、`list_bulk_export_destinations`、`list_bulk_exports`、`list_chart_sections`、`list_examples`、`list_feedback_configs`、 `list_feedback_formulas`、`list_filter_views`、`list_insights_job_configs`、`list_insights_jobs`、`list_org_members`、`list_org_personal_access_tokens`、`list_org_service_keys`、`list_organization_roles`、`list_organizations`、 `list_pairwise_entries`、`list_pairwise_queues`、`list_pending_organization_invites`、`list_pending_workspace_invites`、`list_permissions`、`list_service_accounts`、`list_tag_keys`、`list_tag_values`、`list_taggings`、 `list_tags`、`list_tags_for_resource`、`list_workspace_members`、`list_workspaces`、`login`、`mcp_proxy`、`mcp_proxy_get`、`populate_annotation_queue`、`query_run`、`query_runs`、`query_thread_traces`、 `query_threads`、`query_trace`、`query_trace_messages`、`read_chart`、`read_chart_preview`、`read_chart_section`、`read_charts`、`read_dataset_delta`、`read_dataset_share_state`、 `read_example`、`read_examples`、`read_feedback`、`read_feedbacks`、`read_model_price_map`、`read_run`、`read_runs`、`read_shared_delta`、`read_shared_delta_stream`、 `read_tracing_dashboard`、`register_mcp_server_oauth`、`remove_annotation_queue_reviewer`、`rename_filter_view`、`resolve_annotation_queue_run`、`send_sso_email_confirmation`、`stream_dataset_comparison_view`、`stream_feedback_delta`、`submit_nps_response`、 `sync_examples`、`test_alert_rule`、`test_fleet_webhook`、`trigger_forge_configuration`、`update_alert_rule`、`update_annotation_queue`、`update_annotation_queue_run`、`update_evaluator`、`update_experiment_view_override`、 `update_feedback_config`、`update_feedback_formula`、`update_filter_view`、`update_fleet_usage_limit`、`update_fleet_webhook`、`update_forge_configuration`、`update_gateway_policy`、`update_hub_environment`、`update_insights_job`、 `update_insights_job_config`、`update_mcp_server`、`update_mcp_vendor_settings`、`update_onboarding_state`、`update_playground_settings`、`update_prompt_canvas_quick_action`、`update_sandbox_proxy_profile`、`update_self_hosted_customer`、`update_self_hosted_license`、 `update_tool`、`upsert_feature_default_model`、`upsert_feature_disabled_model`、`validate_example`、`validate_examples`

> [手风琴] 0.15.0
>
> `create_provisioned_saas_org`、`create_self_hosted_customer`、`invite_provisioned_org_member`、`mint_self_hosted_license`

> [手风琴] 0.16.0
>
> `export_granular_usage_deployments_csv`、`export_granular_usage_traces_csv`、`get_granular_usage_deployments`、`get_granular_usage_traces`、`update_service_key`

> [手风琴] 0.17.0
>
> `create_agent`、`create_agent_runtime_binding`、`delete_agent`、`list_all_org_personal_access_tokens`、`revoke_personal_access_token`、`update_agent`

> [手风琴] 0.18.0
>
> `create_agent_environment`, `mint_agent_access_token`

在 0.16.0 中，跟踪和部署操作替换了 `get_granular_usage` 和 `export_granular_usage_csv`，它们在 0.16.0 及更高版本中未登录。

## 常见问题解答

> [手风琴] 谁可以查看审核日志？
>
> 具有 `organization:audit-logs:read` 的用户可以访问审核日志。 [**Organization Admin**](/langsmith/rbac#organization-admin) 和 [**Organization Operator**](/langsmith/rbac#organization-operator) 角色包含此权限。工作区级别角色不提供审核日志访问权限。> [accordion] Plus 或 Developer 计划中是否提供审核日志？
>
> 不需要。审核日志是一项企业功能。计划详情请参阅[pricing](https://www.langchain.com/pricing)。

> [accordion] 是否有用于查看审核日志的 UI？
>
> 是的。参见[View audit logs in the UI](#view-audit-logs-in-the-ui)。审核日志也可通过 [API](#query-audit-logs-via-api) 获得。

> [accordion] 读取操作是否被记录？
>
> 审核日志目前主要集中于写入操作。将来可能会添加对更多读取操作的支持。

> [手风琴] 未来会跟踪更多操作吗？
>
> 是的。跟踪的操作集随着时间的推移而扩展。 [Tracked operations reference](#tracked-operations-reference) 始终反映当前支持的操作集。

> [accordion] 我可以获取 OCSF 以外格式的审核日志吗？
>
> API 仅以 OCSF 格式返回事件。如果您需要不同形状的数据，每个事件中的 `unmapped.original_audit_log` 字段包含原始 LangSmith 审核日志记录。

> [手风琴] 什么是 OCSF？
>
> [Open Cybersecurity Schema Framework (OCSF)](https://schema.ocsf.io/) 是安全事件数据的开放标准。 LangSmith 将审核日志事件返回为 OCSF v1.7.0 API 活动（类 6003）对象。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/audit-logs.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。