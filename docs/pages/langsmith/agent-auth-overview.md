<!-- langchain-docs: Agent Auth and identity | https://docs.langchain.com/langsmith/agent-auth-overview -->

# Agent Auth and identity

Find the right identity and credential setup for agents running in LangSmith.

Agent identity tells LangSmith which [agent environment](/langsmith/agent-environments) is making a request. Agent Auth issues tokens that identify agents and stores credentials agents and tools use to connect to other services.

## Choose an authentication setup

| What you want to do | Where to start |
| - | - |
| Let a deployed agent call your cloud as itself, without storing cloud keys | [Configure outbound workload identity for an agent](/langsmith/agent-workload-identity) |
| Verify an agent access token issued by LangSmith | [Verify agent access tokens](/langsmith/agent-access-tokens) |
| Use a workspace identity rather than an agent identity, such as for an export destination | [Configure workspace outbound identities](/langsmith/outbound-identities) |
| Connect an external account for an agent to use through Tool Gateway | [Connect accounts to Tool Gateway](/langsmith/tool-gateway-connect-accounts#connect-an-account-for-an-agent) |

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-auth-overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).