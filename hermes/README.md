# Wellness Project for Hermes

Ask how you slept before your last five runs, compare protein intake on training and rest days, or log lunch by describing what you ate. Hermes uses the meals, workouts and wearable data in your [Wellness Project account](https://wellnessproject.ai).

## Connect

Use Hermes 1.0 or later. In a terminal, install the portable plugin and sign in to Wellness Project in your browser.

```sh
hermes plugins install wellness-project --enable
hermes mcp login wellness-project
```

Review the permissions before approving. Start a new Hermes session after sign-in. No API key or client secret is needed. If the server is missing, check that the plugin is enabled in the same Hermes profile. A manual `mcp_servers` entry with the same name takes precedence. If you keep one, check that its URL is `https://wellnessproject.ai/api/mcp` and set both `auth: oauth` and `trust: untrusted`.

You can log records manually or connect a source such as Apple Health, Health Connect, Garmin, Fitbit, Oura or WHOOP in **Settings → Devices & Integrations**. Missing days can reflect gaps in syncing. [Plan limits](https://wellnessproject.ai/pricing) apply.

## Try it

- “Which exercises did I do in my last workout?”
- “On days I logged meals last week, how often did I hit my protein goal?”
- “Log 170 g of plain Greek yogurt and 80 g of blueberries for breakfast today.”

The included skill guides Hermes through reading trends and checking for duplicate entries before making changes. See the [tool reference](https://github.com/turnnoblindeye/wellness-project-mcp/blob/main/TOOLS.md) for the available actions.

## Data and permissions

Each tool call sends its arguments over HTTPS to the hosted Wellness Project MCP server at `wellnessproject.ai`. Results may bring sensitive health information, including lab results and medication records, into your conversation and the model provider you selected. Review that provider’s data policies. Use this connector for personal tracking, not medical decisions.

The server can read, create, update and permanently delete records within the access you grant. The plugin declares the server `untrusted` so Hermes requests approval for write-capable calls. Review the target before approving a change. Hermes manages OAuth credentials in your local profile. Revoke access in Wellness Project settings.

The package contains JSON and Markdown only. It runs no local scripts, reads no external files, starts no background processes and adds no telemetry or automatic updates.

[Privacy](https://wellnessproject.ai/privacy) · [Terms](https://wellnessproject.ai/terms) · [Support](https://wellnessproject.ai/support)
