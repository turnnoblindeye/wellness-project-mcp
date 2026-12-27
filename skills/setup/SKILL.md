---
name: setup
description: Help users connect Wellness Project, authorize the remote MCP connector, and troubleshoot missing or unavailable health and fitness data.
---

# Connecting Wellness Project

Use this skill when the user asks for help connecting Wellness Project or troubleshooting missing data. Connecting an account does not give permission to read or change personal records during setup.

## Account and health sources

Ask the user to sign in to Wellness Project or create an account. In Settings, open Devices and choose a supported source such as Apple Health, Google Health Connect, Fitbit, Garmin, Oura or WHOOP. Availability varies by account and device. Users who log meals or workouts manually can skip this step.

## Authorize the connection

In Claude, open connector settings and choose Wellness Project. In Claude Code, select wellness-project in the MCP connection menu. Have the user review the OAuth consent screen and approve access if they want to connect. Never ask them to share sign-in details in chat.

## Check the connection

Check connection status without reading health records whenever possible. If the user requests or explicitly agrees to a data check, use a read-only tool for the smallest useful date range. Only access the data needed for the request. An empty result can mean there are no records for that period.

- If tools are missing, check that the plugin is enabled and the connector is authorized.
- If authorization fails, have the user reconnect through OAuth.
- If records are missing, check the date range and whether the relevant source is syncing.
- To revoke access, open the connected account settings in Wellness Project.

Do not create, modify or delete records during setup or troubleshooting. If a request is unclear, explain the proposed check and ask for confirmation before continuing.

The plugin listing provides the setup guide, privacy policy and support contact. Wellness Project is for information only and does not provide medical advice.
