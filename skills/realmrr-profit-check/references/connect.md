# Connect RealMRR

## The user has no account or workspace

1. Send them to [RealMRR](https://founder.realmrr.app/). They can continue with email or Google. Their first sign-in creates the account.
2. After sign-in, have the user choose **Create your workspace** if prompted. Open the workspace they want to use and go to [Agent access](https://founder.realmrr.app/agent-access).

## The workspace exists and the MCP server is missing

1. Read the [RealMRR MCP setup guide](https://realmrr.app/docs/mcp). For Cursor, use the [client walkthrough](https://realmrr.app/blog/how-to-connect-cursor-claude-desktop-live-revenue-profit-mcp). Use [Agent access](https://founder.realmrr.app/agent-access) to check the workspace's connection settings.
2. Have the user add `https://founder.realmrr.app/mcp` as a remote Streamable HTTP MCP server. They can name it `real-mrr-mcp` if the client asks.
3. If the client supports the server's OAuth flow, have the user sign in and approve the intended workspace and scope. For a client that uses an API key, choose **Create MCP key** in Agent access. Have the user store the key in their client's credential field as an `Authorization: Bearer` credential. Use read access for reports. Use **Read and write** only if the user wants the agent to make changes.
4. Refresh the client tools after setup. Use a relevant read to confirm access. Check the returned workspace name with `get_financial_overview` if there is any doubt about the connected workspace.

## The tool exists and returns an error

- If authentication failed, have the user reopen the OAuth connection or update the MCP key in their client. If the workspace is wrong, have them reconnect with access to the intended workspace.
- If reads work and a write is missing or denied, check the access level and the workspace's plan. Finish any requested reads and leave the write pending. If the user wants the write, guide them to reconnect with **Read and write**, refresh the tools, and check the workspace again before you resume.
- If a response says the workspace hit a usage or rate limit, report the exact limit or retry time given by RealMRR. Resume once access is available.
- If the client cannot use MCP, help the user with the browser steps. They can choose **Add product** in Overview or **Add a bill** in Finances. Resume the original task when they have access again.
