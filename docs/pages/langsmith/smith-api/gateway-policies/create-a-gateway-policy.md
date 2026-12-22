<!-- langchain-docs: Create a gateway policy | https://docs.langchain.com/langsmith/smith-api/gateway-policies/create-a-gateway-policy -->

# Create a gateway policy

/langsmith/langsmith-platform-openapi.json post /api/v1/platform/gateway-policies
Creates a gateway policy for the calling organization.

**policy_type** is one of `spend_cap`, `default_spend_cap`,
`guard`, `route_config`, `model_fallback`, `rate_limit`, or `default_rate_limit`.
The shape of `config` depends on policy_type:
- `spend_cap` / `default_spend_cap`, one limit:
`{"window": "hourly"|"daily"|"weekly"|"monthly", "limit_usd": <number>}`
- `spend_cap` / `default_spend_cap`, a limit per window:
`{"version": 2, "limits": [{"window": "hourly"|"daily"|"weekly"|"monthly", "limit_usd": <number>}]}`
- `spend_cap` / `default_spend_cap`, a budget for a fixed period:
`{"version": 2, "limits": [{"window": "custom", "limit_usd": <number>, "start_time": "<RFC 3339>", "end_time": "<RFC 3339>"}]}`
`start_time` and `end_time` fall on the hour (UTC) and are at most 3 years apart. Custom limits may use
different periods, e.g. one per semester; each caps spend within its own period. Requests are blocked
unless at least one of the policy's custom periods is open.
- `guard`:
`{"version": 1, "detect": {"pii": <bool>, "secrets": <bool>, "custom": [{"pattern": "<regex>"}]}, "timeout_seconds": <number>, "timeout_action": "allow"|"block"}`
`timeout_seconds` (optional, 0.1–30) caps guard pipeline execution time; defaults to 2s. `timeout_action` defaults to `allow`.
`detect.custom` (optional) holds at most one Go regexp (RE2 syntax) of up to 512 bytes; matching text is redacted. Avoid capture groups: if present, only the first group is redacted, wherever that text appears.
- `route_config`:
`{"strategy": "priority_fallback", "triggers": {"status_codes": [<int>]}, "fallbacks": [{"model_configs": [{"model_config_id": "<playground-settings-uuid>"}]}]}`
`triggers` is required, with no default: `status_codes` must be a non-empty list (include 502 and 504 for upstream transport failures). `fallbacks` contains an entry whose `model_configs` are tried in priority order (1–5). `subject_matchers` must be a single `workspace_id` entry.
- `model_fallback`:
`{"strategy": "priority_fallback", "triggers": {"status_codes": [429, 502, 503, 504]}, "chain": {"selector": {"type": "provider_model", "provider": "openai", "model": "gpt-4o"}, "candidates": [{"type": "provider_model", "provider": "openai", "model": "gpt-4o-mini"}, {"type": "model_config", "model_config_id": "<playground-settings-uuid>"}]}}`
Optional `ejection: {"failure_threshold": <1-1000>, "cooldown_seconds": <1-300>}` skips a candidate for `cooldown_seconds` after it fails the chain's triggers `failure_threshold` times within `cooldown_seconds`. Failures are counted per policy and candidate, only provider failures count, and success does not reset the count. The last candidate is never skipped.
`chain.candidates` is an ordered list of 1–5 direct provider models or saved workspace model configurations. A non-empty `workspace_id` matcher is required. User Group-scoped model fallbacks are not supported. Provider/model selectors are unique within a workspace, while alias names may intentionally shadow a model name.
With `"strategy": "weighted"`, each request tries the distinct `chain.candidates` in a random order favoring higher `weight` (required, 1–1000), and trigger failures fall through that order. `chain.candidates` must include the selector's model: the same `provider_model`, or for a `providers/<name>` selector, that saved model configuration. An `alias` selector has no such requirement. `priority_fallback` rejects `weight`.
Optional `"affinity": {"session": true}` on a weighted chain gives each session the same order on every request, seeded from the request's well-known session ID. A new session can draw a different order, and so can editing the chain's candidates or weights. `priority_fallback` rejects `affinity`.
- `rate_limit` / `default_rate_limit`:
`{"version": 1, "limits": [{"metric": "requests"|"tokens", "window": "minute"|"hour", "value": <integer>}]}`
`limits` must be non-empty; each `metric`/`window` pair may appear at most once. `value` is 1..1000000000000000.

**subject_matchers** is a list of `{key, value}` pairs. Built-in
keys are `organization_id`, `user_group_id`, `workspace_id`, `agent_uuid`,
`agent_environment`, `obo_user_id`, `user_id`, `api_key_id`, and `run_rule_id`.
Values under the same key are ORed; distinct keys are ANDed.
`user_group_id` must be an organization-level User Group UUID, not a workspace child User Group UUID.
Membership in a workspace child User Group matches its organization parent User Group ID. User Group IDs are not checked for existence.
`agent_uuid` and `agent_environment` target requests from Agent
deployments: `agent_uuid` alone targets those Agents, `agent_environment`
(`LOCAL`, `DEVELOPMENT`, `STAGING`, or `PRODUCTION`) alone targets
every Agent in those environments, and both together target those
Agents in those environments. `agent_uuid` can't be combined with
`workspace_id`; `agent_environment` alone may add one `workspace_id`.
An Agent default gives each user an Agent acts on behalf of (OBO) their own limit: one `agent_uuid`,
`obo_user_id` with an empty value, and optionally one `agent_environment` and one custom
metadata key with the value requests must send. `obo_user_id` is the user the Agent
acts on behalf of (OBO). Each child names its user; editing a child makes it that user's
override. `obo_user_id` is valid only in Agent spend caps and rate limits. A default policy uses an empty built-in matcher value so
the runtime materializes a child for each subject it sees. A
`default_spend_cap` and `default_rate_limit` may add one empty custom
metadata key to bucket each subject by the corresponding
`X-Gateway-*` request header; the materialized child stores both values.
With a custom header, the built-in value may name one subject (e.g. one
`api_key_id`) to bucket only that subject's requests. It replaces the
organization-wide default of the same kind split by the same header.

**action** is currently always `block`. Spend caps reject the
request with 402 when the limit is hit; rate limits reject with
429 (with a `Retry-After` hint) when a limit is exceeded; guard
policies redact matched content in-place before forwarding upstream.

**Upsert by matchers:** for `spend_cap`, `default_spend_cap`,
`rate_limit`, `default_rate_limit`, and `guard`, if a policy with
the same `subject_matchers` already exists in this organization,
the existing policy is updated in place instead of a duplicate
being created. `id` is preserved. `route_config` and `model_fallback` do not upsert
by matchers — name must be unique per organization (409 on
conflict). Returns 201 either way.