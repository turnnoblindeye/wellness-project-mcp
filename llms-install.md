# Installing Wellness Project MCP

Instructions for an AI agent (Cline, Claude Code, Cursor, or similar) setting up
this server on a user's behalf.

## What this is

Wellness Project is a **hosted remote MCP server**. Add the remote URL to the
client or install the matching client plugin. The hosted service handles all
data access.

- Endpoint: `https://wellnessproject.ai/api/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.1 with Dynamic Client Registration
- Official MCP Registry name: `ai.wellnessproject/wellness-project`

The local `server.mjs` adapter serves a static catalog for Glama. It cannot
authorize a user or run tools.

## Prerequisite

The user needs a [Wellness Project account](https://wellnessproject.ai). Health
sources are connected in the app under **Settings → Devices & Integrations**. The MCP server
returns that account's own data, so a brand new account with nothing synced will
return empty results rather than an error.

## Cline

Add it as a remote server. Either use the UI (**MCP Servers → Remote Servers**,
name it `wellness-project`, URL `https://wellnessproject.ai/api/mcp`), or write
`cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "wellness-project": {
      "type": "streamableHttp",
      "url": "https://wellnessproject.ai/api/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

`"type": "streamableHttp"` is required. Omitting it makes Cline fall back to the
legacy SSE transport.

Do not invent `command`, `args`, or `env` entries. Do not add an `Authorization`
header or ask the user for an API key. Authentication is browser-based OAuth.

## Other MCP clients

Use the [Cursor configuration](./mcp.json) for Cursor. For Gemini CLI, follow
the [extension setup](./README.md#gemini-cli). For clients that accept an HTTP
server in `mcpServers`, merge the following entry into the existing configuration.

```json
{
  "mcpServers": {
    "wellness-project": {
      "type": "http",
      "url": "https://wellnessproject.ai/api/mcp"
    }
  }
}
```

For Claude Code, install the bundled plugin with these commands.

```
/plugin marketplace add turnnoblindeye/wellness-project-mcp
/plugin install wellness-project
```

## Authorizing

After the server is registered, the client starts an OAuth 2.1 flow and the user
signs in to Wellness Project in a browser. Clients that support dynamic
registration obtain their own client credentials.

An agent cannot complete this step alone. Hand it to the user, wait for them to
confirm they authorized, then continue.

## Verifying the install

After authorization, check `tools/list`. The general endpoint offers
[16 grouped tools](./TOOLS.md). Read-only connections and published plugins
can have different tools and arguments. Check the connected client’s list
before trying an example.

When available, `get_app_guide` with `{"view":"guide","topic":"wearables"}`
verifies access without reading personal health records. Public
`resources/list` only shows a static chart page and cannot verify sign-in.

For a requested health overview, `show_chart` accepts `{"chart":"health_overview"}`
on connections offering that view. The result includes a text summary.
Compatible clients can [render the card](./TOOLS.md#rendering-an-interactive-chart)
using the template URI from the same connection.

## Troubleshooting

- **Transport error** Use Streamable HTTP for the hosted URL.
- **401 or repeated authorization prompts** Reconnect and approve the OAuth request in a browser.
- **Missing or outdated tools** Refresh the tool list or restart the client after connecting. A published plugin may expose a smaller selection.
- **Old or missing chart** Refresh both tools and resources. Check the current template URI and the client’s support for inline cards. The text summary is available without a renderer.
- **No records** Check the date range and the connected sources in **Settings → Devices & Integrations**.
