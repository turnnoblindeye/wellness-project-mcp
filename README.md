<p align="center">
  <img src="https://wellnessproject.ai/images/brand/mcp-icon-512.png" alt="Wellness Project" width="220">
</p>

# Wellness Project MCP

[![MCP status](https://mcpi.app/servers/wellness-project/badge.svg)](https://mcpi.app/servers/wellness-project)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/wellnessproject-ai)
[![Wellness Project MCP server — quality and maintenance score on Glama](https://glama.ai/mcp/servers/turnnoblindeye/wellness-project-mcp/badges/score.svg)](https://glama.ai/mcp/servers/turnnoblindeye/wellness-project-mcp)

Connect your health and fitness data to [Claude](https://claude.ai/directory/wellness-project), [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6aebdbed2be081919e1abe9d0542f184), Gemini and other AI assistants. Wellness Project brings your synced records and manual logs together so you can ask questions, see trends and update your tracker in a conversation.

**Hosted server** · `https://wellnessproject.ai/api/mcp` · Streamable HTTP · OAuth 2.1 with dynamic client registration

[16 public tools](./TOOLS.md) · [JSON schemas](./catalog/tools.json) · [Setup for agents](./llms-install.md) · [Server card](https://wellnessproject.ai/api/mcp/server-card)

## What you can ask

- “How much sleep did I get the night before each of my last five runs?”
- “Show my bench press progress over the last 90 days.”
- “Log a turkey sandwich and an apple for lunch.”
- “How much protein have I averaged on training days this month?”
- “Show me yesterday’s meals. I need to correct a portion.”

## Connect your account

Create a [Wellness Project account](https://wellnessproject.ai). To import existing data, open **Settings → Devices & Integrations** and connect a source. You can also start by logging meals or workouts without a device.

| Assistant | How to connect |
|---|---|
| Claude | Open [Wellness Project in the Connector Directory](https://claude.ai/directory/wellness-project), choose **Connect** and authorize your account. |
| ChatGPT | Open [Wellness Project in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6aebdbed2be081919e1abe9d0542f184), connect and sign in. The plugin’s tool list has **14 entries**. |

The public catalog describes the general MCP endpoint. The ChatGPT plugin adds `list_daily_steps_and_activity` and omits `get_app_guide`, `manage_profile` and `manage_supplement`. Check your client’s tool list for available actions and charts.

### Custom connections

If your client supports remote MCP, enter `https://wellnessproject.ai/api/mcp` and approve the permissions in your browser. Clients that register automatically can leave the client ID and secret blank. Access to custom connections depends on the client, account and workspace settings.

- **Gemini Apps** On [Gemini web](https://gemini.google.com), open **Settings → Connected Apps → Custom apps** and add the server URL. If necessary, open **Personal Intelligence** first. See [Google's eligibility and setup instructions](https://support.google.com/gemini/answer/17209137).
- **Grok** Open [Connectors](https://grok.com/connectors) and choose **New Connector → Custom**.
- **Mistral Le Chat** Under **Intelligence → Connectors**, choose **Add Connector → Custom MCP Connector**. You may need workspace admin permissions.
- **Cursor** Merge the [server entry](./mcp.json) into your project's `.cursor/mcp.json` or your personal `~/.cursor/mcp.json`. Keep any existing servers.
- **Claude** For manual setup, choose **Customize → Connectors → Add custom connector**.
- **ChatGPT** For a custom connection, follow [OpenAI's developer mode guide](https://help.openai.com/en/articles/12584461). For ordinary use, start with the published plugin above.

### Claude Code

Install the plugin to add the hosted server and a guided setup skill. The [Claude directory plugin](https://github.com/turnnoblindeye/wellness-project-mcp/tree/claude-directory) is versioned separately from the server.

```
/plugin marketplace add turnnoblindeye/wellness-project-mcp
/plugin install wellness-project
```

Restart Claude Code, then run `/mcp`, select **wellness-project**, and authorize.
There is no client ID, client secret, or API key to enter. Run
`/wellness-project:setup` if you would rather be walked through it.

### Gemini CLI

Wellness Project is listed in the [official Gemini CLI Extensions Gallery](https://geminicli.com/extensions/?name=turnnoblindeyewellness-project-mcp). Install the extension from this public repository.

```bash
gemini extensions install https://github.com/turnnoblindeye/wellness-project-mcp
```

Restart Gemini CLI, then run `/mcp list` to check for the `wellness-project` server. If authentication is needed, run `/mcp auth wellness-project` and sign in to Wellness Project in your browser. After authorization, ask Gemini about your workouts, nutrition, sleep, recovery, or goals, or request a log update.

This connects to the hosted MCP endpoint, so no local server or personal API key is needed. Gemini CLI's OAuth flow requires a browser and access to a localhost callback. See [Gemini CLI's MCP authentication documentation](https://geminicli.com/docs/tools/mcp-server/) for details.

### Cline

Cline connects to Wellness Project as a remote MCP server. Nothing is cloned,
installed, or run locally.

1. Open the **MCP Servers** icon in the Cline sidebar and choose **Remote Servers**.
2. Enter a server name, for example `wellness-project`.
3. Paste `https://wellnessproject.ai/api/mcp` as the server URL and add it.
4. Complete the Wellness Project OAuth flow when Cline opens it in your browser.

You can also merge this entry into `cline_mcp_settings.json`.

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

Set `"type": "streamableHttp"` explicitly. Cline falls back to the legacy SSE
transport when the type is omitted. See [llms-install.md](./llms-install.md)
for setup and verification steps for agents.

## Tool catalog

The public server groups related actions under **16 tools**. For example, `get_training` with `view: "workouts"` lists sessions, while `view: "runs"` returns runs. The [tool reference](./TOOLS.md) lists each selector and its values. The [JSON catalog](./catalog/tools.json) includes the descriptions, input and output schemas, and annotations returned by `tools/list`.

If your client still shows separate tools for individual actions, refresh the connection or restart the client. For new integrations, use the names returned by `tools/list`.

### Charts and cards

The general endpoint offers 15 views through `show_chart`. Set `chart` to choose a view. Each result includes a text summary. Clients with MCP Apps support can display an interactive card using the same template for all views. The artwork is embedded in the card, so it needs no separate image request.

A client can offer a smaller selection. Check the `chart` values in its current `tools/list` response. A read-only connection can show charts without granting permission to change records.

| Ask | Arguments for `show_chart` |
|---|---|
| “Show my health overview.” | `{"chart":"health_overview"}` |
| “How has my sleep changed over 30 days?” | `{"chart":"sleep_trend","range":"30d"}` |
| “Show my latest workout.” | `{"chart":"workout_card"}` |
| “Show today's meals.” | `{"chart":"meal_diary"}` |

See [all chart names and supported ranges](./TOOLS.md#charts-and-cards) or [watch an earlier ChatGPT demo](https://github.com/turnnoblindeye/wellness-project-mcp/releases/download/v1.2.1/chatgpt-connector-demo.mp4).

## Data sources

- **Mobile health stores** include Apple Health on iOS and Health Connect on Android. Samsung Health can share data through Health Connect. Strava can share workouts through Apple Health.
- **Wearables and scales** include Fitbit, Oura, Garmin, WHOOP, Withings, Polar, Suunto, Wahoo, COROS, Ultrahuman, Amazfit, Huawei Health and Wyze.
- **Training and nutrition apps** include Hevy, Liftosaur, Lyfta, Gravl, Intervals.icu, Cronometer, MacrosFirst, Foodnoms and FatSecret.

First-time Garmin connections require Pro or a waitlist invitation. Available metrics, sync history and subscription requirements vary by provider. See [supported integrations](https://wellnessproject.ai/works-with) for details.

## Plans and privacy

Free Basic includes logging, editing and three analysis interactions per day. See [current plans and prices](https://wellnessproject.ai/pricing) for Pro features and offers.

Each connection needs your permission. Tools work within the signed-in account. You can revoke access in Wellness Project settings. Review your assistant's data policies before connecting health records. Wellness Project provides information for personal tracking and does not diagnose or treat medical conditions.

[Privacy policy](https://wellnessproject.ai/privacy) · [Terms](https://wellnessproject.ai/terms) · [Support](https://wellnessproject.ai/support)

## What's in this repository?

Wellness Project runs the hosted server. This repository contains the public catalog, setup instructions, client configuration and an [offline adapter for Glama](./GLAMA_RELEASE.md). The adapter can list tools for inspection. Only the hosted service can read or change your records.

## Related

- Works with Wellness Project: https://wellnessproject.ai/works-with
- Connect Apple Health to Claude: https://wellnessproject.ai/integrations/apple-health-to-claude
- Fitbit MCP: https://wellnessproject.ai/integrations/fitbit-mcp
- Claude integration: https://wellnessproject.ai/integrations/claude
- ChatGPT integration: https://wellnessproject.ai/integrations/chatgpt

## License

The tool catalog and schemas in this repository are published under the [MIT License](./LICENSE) so MCP clients and directories can reference them freely. "Wellness Project" and the app itself remain the property of Wellness Project LLC. See [NOTICE](./NOTICE) for the scope of the grant.
