# Inference.net

Cursor plugin that connects agents to [Inference.net](https://inference.net) through Inference.net's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server (`net.inference/inference-mcp`).

Connect to Inference.net to compare open-weight models and token prices, plan and manage dedicated GPU deployments, review team credit balance and billing history, and inspect inference requests.

## Install

1. Open **Cursor Settings -> Plugins**.
2. Search for **Inference.net**.
3. Click **Install**, then complete the browser OAuth sign-in prompt.

Or run `/add-plugin inference` in chat.

## MCP

```json
{
  "mcpServers": {
    "inference": {
      "type": "http",
      "url": "https://mcp.inference.net/mcp"
    }
  }
}
```

Auth is OAuth 2.1 with PKCE and Dynamic Client Registration at `https://mcp.inference.net/mcp`. There is no static API key or client ID to configure. During browser consent, choose either one project or all team projects, and either **read-only** (default) or **read+write** access. Revoke access at any time from **Settings > Connected agents** in the Inference.net dashboard.

## What agents can do

| Category | Capabilities |
| --- | --- |
| Identity and projects | Confirm active team, project scope, and permissions (`whoami`), and list accessible projects (`list_projects`) |
| Models | Browse and compare callable open-weight models, capabilities, and token pricing (`list_models`) |
| Dedicated GPU deployments | List and inspect deployments, get pricing quotes, and (with read+write scope) create, start, or stop deployments |
| Credits and billing | Check remaining team credit balance (`team_get_credit_balance`) and review billing history |
| Inference requests | List and inspect recent inference requests (`list_inferences`, `get_inference`) |

The hosted server is the source of truth for tool names and schemas. Granting **read+write** scope allows the assistant to create and start billable dedicated GPU deployments; keep **read-only** selected unless you want the agent to mutate resources.

## Docs

- Website: https://inference.net
- MCP overview: https://mcp.inference.net/
- MCP documentation: https://docs.inference.net/integrations/mcp-server
- Server URL: https://mcp.inference.net/mcp
- Official MCP Registry: `net.inference/inference-mcp`

Logo is the official Inference.net mark rendered from `https://mcp.inference.net/icon-dark.svg`.

## License

MIT
