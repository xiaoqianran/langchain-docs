<!-- langchain-docs: Set up a custom domain for an Agent Server | https://docs.langchain.com/langsmith/agent-server-custom-domain -->

# Set up a custom domain for an Agent Server

Connect a subdomain you own to an Agent Server on LangSmith Cloud.

A custom domain lets clients reach your [Agent Server](/langsmith/deploy-to-cloud) at a subdomain you own. The default Agent Server URL continues to work.

## Prerequisites

* Use a paid Agent Server with dedicated compute on LangSmith Cloud. The feature must be available for your organization and deployment. Custom domains are not supported on preview builds, free trials, scale-to-zero, BYOC, hybrid, or self-hosted deployments.
* You need permission to update the deployment (`deployments:update`) and access to edit the subdomain's DNS records.
* Use one exact subdomain per Agent Server, such as `agent.example.com`. Enter the hostname only, without `https://` or a path. Root domains and wildcards are not supported.

If **Custom Domain** does not appear in **Agent Server Settings**, [contact LangChain support](https://support.langchain.com) to check availability for your Agent Server.

## Add and verify a domain

To connect your subdomain:

1. From **Agent Servers**, select your Agent Server. Select the gear icon (**Agent Server Settings**).
2. Under **Custom Domain**, enter your subdomain and select **Add domain**.
3. At your DNS provider, add both records using the names and values shown in LangSmith:
   * **CNAME**: Point your subdomain directly to the displayed target. If your provider offers proxying, set the record to DNS only.
   * **TXT**: Add the displayed record directly to prove ownership. Keep the record after verification.
4. Select **Verify DNS**. If verification fails, check that both records match the displayed names and values. Wait for the DNS changes to propagate, then try again.
5. Wait for the status to change from **Issuing certificate** to **Live**. If the status shows **Failed**, check the error in **Custom Domain**. LangSmith retries certificate issuance automatically.
6. Once the status is **Live**, test an HTTPS request to the custom domain before switching clients to it.

Custom domain changes take effect separately from other Agent Server settings. You do not need to select **Save**.

![Agent Server settings showing how to add a subdomain, find its DNS records, and verify it until the status is Live.](https://mintcdn.com/langchain-5e9cc07a/JSQCfNsZ2_aLDwSu/images/agent-server-custom-domain-light.gif?s=718218ae42dfbc9c63b4db3783c05991)

Add a custom domain and verify DNS in Agent Server Settings. The recording uses example DNS values.

## Remove a domain

Switch clients back to the default Agent Server URL before removing the custom domain. Under **Custom Domain**, select **Remove domain**, then confirm. HTTPS requests to the custom domain stop working after LangSmith removes the route. To reuse the subdomain, wait for cleanup to finish and use the new TXT record LangSmith provides.

## See also

* [Manage an Agent Server](/langsmith/manage-agent-server)
* [Restrict inbound access to an Agent Server](/langsmith/deployment-ip-allowlist)

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/langsmith/agent-server-custom-domain.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).