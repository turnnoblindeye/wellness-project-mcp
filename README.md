# Wellness Project

![Wellness Project logo](./.claude-plugin/icon.png)

Log meals and workouts in plain English. Ask how your training, nutrition and sleep fit together, then explore your own records with interactive charts in Claude.

## What you can do

- Track calories, protein and other macros against your daily targets.
- Compare runs, weekly training volume and progress on individual lifts.
- Chart sleep, resting heart rate and recovery alongside your training schedule.
- Review steps, weight and body composition over time.

Use manual entries or connect sources like Apple Health, Google Health Connect, Garmin, Fitbit, Oura, WHOOP, Strava, Withings and Hevy through Wellness Project. Availability depends on your device and account.

## Getting started

1. Create or sign in to your account at [Wellness Project](https://wellnessproject.ai).
2. In Wellness Project, connect your preferred data sources under Settings > Devices, or log data manually.
3. Install this plugin in Claude and authorize the Wellness Project connector when prompted.
4. Ask a question or request a log entry. In Claude Code, use the MCP connection menu to authenticate if needed.

No local server, software installation, API key or client secret is required. The plugin uses the hosted HTTPS MCP server at https://wellnessproject.ai/api/mcp with OAuth authorization.

## Example prompts

- Log my lunch of two eggs, a slice of sourdough and half an avocado. How much protein do I have left today?
- Chart my weekly running distance for the last eight weeks.
- Compare my sleep after strength workouts with my sleep after rest days this month. How many nights are in each group?
- Show my bench press progress since September.

## Privacy and permissions

This plugin transmits authorized requests to the Wellness Project hosted MCP server and returns account data to Claude to fulfill your requests. Depending on what you ask, this can include health, fitness, nutrition, sleep, recovery and other personal records. The remote server authenticates requests using OAuth and scopes access to the signed-in user's account. Write tools can create, update or delete supported records when requested. Review the authorization and applicable AI processing disclosures before connecting. You can revoke connector access in your Wellness Project account settings.

The plugin itself contains configuration, an optional setup skill and documentation. It runs no local scripts or background jobs. Wellness Project is for information only and does not provide medical advice.

## Pricing and support

Wellness Project offers a free Basic plan and optional paid Pro features. Availability, usage limits and prices depend on your account and platform. See the app for current terms.

- [Claude integration and documentation](https://wellnessproject.ai/integrations/claude)
- [Support](https://wellnessproject.ai/support) or support@wellnessproject.ai
- [Privacy policy](https://wellnessproject.ai/privacy)
- [Terms of service](https://wellnessproject.ai/terms)
- [Plugin source](https://github.com/turnnoblindeye/wellness-project-mcp/tree/claude-directory)

Published by Wellness Project LLC. See LICENSE and NOTICE for licensing details.
