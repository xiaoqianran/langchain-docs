<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create a gateway policy | https://docs.langchain.com/langsmith/smith-api/gateway-policies/create-a-gateway-policy -->

# 创建网关策略

/langsmith/langsmith-platform-openapi.json 发布 /api/v1/platform/gateway-policies
为调用组织创建网关策略。

**policy_type** 是 `spend_cap`、`default_spend_cap` 之一，
`guard`、`route_config`、`model_fallback`、`rate_limit` 或 `default_rate_limit`。
`config`的形状取决于policy_type：
- `spend_cap` / `default_spend_cap`，一个限制：
`{"window": "hourly"|"daily"|"weekly"|"monthly", "limit_usd": <number>}`
- `spend_cap` / `default_spend_cap`，每个窗口的限制：
`{"version": 2, "limits": [{"window": "hourly"|"daily"|"weekly"|"monthly", "limit_usd": <number>}]}`
- `spend_cap` / `default_spend_cap`，固定期间的预算：
`{"version": 2, "limits": [{"window": "custom", "limit_usd": <number>, "start_time": "<RFC 3339>", "end_time": "<RFC 3339>"}]}`
`start_time` 和 `end_time` 均在整点 (UTC)，最多相差 3 年。自定义限制可以使用
不同时期，例如每学期一次；每个上限在其自己的时期内花费。请求被阻止
除非该保单的至少一个自定义期间是开放的。
- `guard`：
`{"version": 1, "detect": {"pii": <bool>, "secrets": <bool>, "custom": [{"pattern": "<regex>"}]}, "timeout_seconds": <number>, "timeout_action": "allow"|"block"}`
`timeout_seconds`（可选，0.1–30）限制保护管道执行时间；默认为 2 秒。 `timeout_action` 默认为 `allow`。
`detect.custom`（可选）最多保存一个 Go 正则表达式（RE2 语法），最多 512 字节；匹配的文本已被编辑。避免捕获组：如果存在，则仅编辑第一组，无论该文本出现在何处。
- `route_config`：
`{"strategy": "priority_fallback", "triggers": {"status_codes": [<int>]}, "fallbacks": [{"model_configs": [{"model_config_id": "<playground-settings-uuid>"}]}]}``triggers` 是必需的，无默认值：`status_codes` 必须是非空列表（包括上游传输失败的 502 和 504）。 `fallbacks` 包含一个条目，其 `model_configs` 按优先级顺序 (1–5) 进行尝试。 `subject_matchers` 必须是单个 `workspace_id` 条目。
- `model_fallback`：
`{"strategy": "priority_fallback", "triggers": {"status_codes": [429, 502, 503, 504]}, "chain": {"selector": {"type": "provider_model", "provider": "openai", "model": "gpt-4o"}, "candidates": [{"type": "provider_model", "provider": "openai", "model": "gpt-4o-mini"}, {"type": "model_config", "model_config_id": "<playground-settings-uuid>"}]}}`
可选的`ejection: {"failure_threshold": <1-1000>, "cooldown_seconds": <1-300>}`在`cooldown_seconds`内使链的触发器`failure_threshold`次失败后跳过`cooldown_seconds`的候选者。根据策略和候选者对失败进行计数，仅对提供者失败进行计数，成功不会重置计数。最后一个候选者永远不会被跳过。
`chain.candidates` 是 1-5 个直接提供者模型或保存的工作区模型配置的有序列表。需要一个非空 `workspace_id` 匹配器。不支持用户组范围的模型后备。提供程序/模型选择器在工作区中是唯一的，而别名可能会故意隐藏模型名称。
对于`"strategy": "weighted"`，每个请求都会以随机顺序尝试不同的`chain.candidates`，优先考虑更高的`weight`（必需，1-1000），并且触发失败按照该顺序排列。 `chain.candidates` 必须包含选择器的模型：与保存模型配置的 `provider_model` 或 `providers/<name>` 选择器相同。 `alias` 选择器没有这样的要求。 `priority_fallback`拒绝`weight`。加权链上的可选 `"affinity": {"session": true}` 为每个会话在每个请求上提供相同的顺序，从请求的众所周知的会话 ID 中播种。新的会话可以绘制不同的顺序，因此可以编辑链的候选者或权重。 `priority_fallback` 拒绝`affinity`。
- `rate_limit` / `default_rate_limit`：
`{"version": 1, "limits": [{"metric": "requests"|"tokens", "window": "minute"|"hour", "value": <integer>}]}`
`limits` 必须非空；每个 `metric`/`window` 对最多只能出现一次。 `value` 是 1..1000000000000000。

**subject_matchers** 是 `{key, value}` 对的列表。内置
键是 `organization_id`、`user_group_id`、`workspace_id`、`agent_uuid`、
`agent_environment`、`obo_user_id`、`user_id`、`api_key_id` 和 `run_rule_id`。
同一键下的值进行 OR 运算；不同的键进行 AND 运算。
`user_group_id` 必须是组织级用户组 UUID，而不是工作区子用户组 UUID。
工作区子用户组中的成员身份与其组织父用户组 ID 匹配。不检查用户组 ID 是否存在。
`agent_uuid` 和 `agent_environment` 来自 Agent 的目标请求
部署：`agent_uuid`单独针对这些代理，`agent_environment`
（`LOCAL`、`DEVELOPMENT`、`STAGING` 或 `PRODUCTION`）单独目标
这些环境中的每个代理，并且都共同针对这些环境
这些环境中的代理。 `agent_uuid` 不能与
`workspace_id`； `agent_environment`单独可加1个`workspace_id`。
代理默认为每个用户提供一个代理，代表他们自己的限制（OBO）：一个`agent_uuid`，`obo_user_id` 为空值，可选一个 `agent_environment` 和一个自定义
元数据键以及请求必须发送的值。 `obo_user_id` 是代理用户
代表 (OBO) 行事。每个孩子为其用户命名；编辑子项使其成为用户的
覆盖。 `obo_user_id` 仅在代理支出上限和费率限制中有效。默认策略使用空的内置匹配器值，因此
运行时为其看到的每个主题具体化一个子对象。一个
`default_spend_cap` 和 `default_rate_limit` 可以添加一个空自定义
元数据键将每个主题按相应的
`X-Gateway-*`请求头；物化的孩子存储这两个值。
使用自定义标头，内置值可以命名一个主题（例如，一个
`api_key_id`) 仅存储该主题的请求。它取代了
组织范围内的同类默认值由相同标头分割。

**动作**目前始终是`block`。支出上限拒绝
达到限制时使用 402 请求；速率限制拒绝
429（带有`Retry-After`提示）超出限制时；守卫
策略在转发到上游之前就地编辑匹配的内容。**由匹配器更新插入：** 对于 `spend_cap`、`default_spend_cap`，
`rate_limit`、`default_rate_limit` 和 `guard`，如果保单包含
该组织中已经存在相同的`subject_matchers`，
现有政策已就地更新，而不是重复
正在被创建。 `id` 被保留。 `route_config` 和 `model_fallback` 不更新插入
by matchers — 每个组织的名称必须是唯一的（409
冲突）。无论哪种方式都返回 201。