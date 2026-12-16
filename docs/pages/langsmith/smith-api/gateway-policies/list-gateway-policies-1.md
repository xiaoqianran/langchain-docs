<!-- langchain-docs: List gateway policies | https://docs.langchain.com/langsmith/smith-api/gateway-policies/list-gateway-policies-1 -->

# List gateway policies

/langsmith/langsmith-platform-openapi.json get /api/v2/platform/gateway-policies
Lists the gateway policies in the current organization, ordered by priority, then newest first.
The list includes runtime-materialized children of default_spend_cap and default_rate_limit
policies, which carry parent_policy_id. Each spend cap policy carries current_spend_usd, the
spend in its active window.
Page with page_size and cursor: pass next_cursor from the previous response as cursor, until
next_cursor is null. Policies created or deleted between requests can shift what later pages hold.