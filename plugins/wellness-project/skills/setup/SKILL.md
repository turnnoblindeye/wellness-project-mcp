---
name: setup
description: Connect the Wellness Project MCP server. Use when the plugin has just been installed, when the user asks how to connect Wellness Project, Apple Health, Fitbit, Oura, or Health Connect to Claude, or when a wellness-project tool call fails with an authentication or "no data" error.
---

# Connecting Wellness Project

The plugin bundles one remote MCP server, `wellness-project`, pointed at
`https://wellnessproject.ai/api/mcp`. It needs a Wellness Project account and an
OAuth authorization before any tool returns data. Walk the user through the two
steps below in order.

## 1. Account and health sources

Tools read only what the user's account already holds, so an empty account
returns empty results rather than an error.

Tell the user to:

1. Create a free account at https://wellnessproject.ai.
2. Open **Settings → Devices & Integrations** and connect the sources they want: Apple Health,
   Google Health Connect, Fitbit, or Oura.

Manual logging works without any device connected, so a user who only wants to
log workouts and meals by chat can skip step 2.

## 2. Authorize the connection

Run `/mcp`, select **wellness-project**, and choose to authenticate. Claude Code
registers itself dynamically and opens a browser for the Wellness Project OAuth
consent screen. No client ID, client secret, API key, or environment variable is
required.

After the user approves, `/mcp` shows the server as connected and its tools
become available.

## Verifying

Check the tool list for `get_training`, `get_health_metrics` and `show_chart`.
To verify the connection without reading health records, call `get_app_guide`
with `{"view":"guide","topic":"wearables"}`. If the user asks for recent workouts,
call `get_training` with `{"view":"workouts"}`. An empty result can mean there
are no entries in that date range.

## Troubleshooting

- **Tools missing after install**: MCP servers register when the plugin loads.
  Restart Claude Code, then re-run `/mcp`.
- **401 or "Unauthorized"**: the OAuth grant expired or was revoked. Re-run
  `/mcp` and re-authenticate.
- **Connected but no records appear**: check the date range, sync status and
  connected sources in step 1.
- **Revoking access**: the user can revoke the connection from Wellness Project
  account settings at any time.

## Scope

Every tool is scoped to the signed-in user's own account and enforced by
row-level security. The catalog of tools is in
[TOOLS.md](https://github.com/turnnoblindeye/wellness-project-mcp/blob/main/TOOLS.md) and the machine-readable schemas are in
[catalog/tools.json](https://github.com/turnnoblindeye/wellness-project-mcp/blob/main/catalog/tools.json).

Wellness Project is informational software, not a medical product.
