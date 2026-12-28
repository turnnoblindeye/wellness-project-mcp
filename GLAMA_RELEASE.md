# Glama release

The hosted MCP server runs at `https://wellnessproject.ai/api/mcp`. Glama uses
the local stdio adapter to inspect the public catalog without a user account.
The adapter returns [catalog/tools.json](./catalog/tools.json) for `tools/list`
and directs `tools/call` requests to the hosted server. It makes no network calls. UI template bindings and chart resources are available on the hosted connection only.

## Before a release

1. Compare the catalog with `result.tools` from an authorized `tools/list` response on the general endpoint. Use a regular test account. Compare names, descriptions, annotations and input and output schemas. Exclude host-specific `_meta`, request headers, credentials and user records.
2. Check the selector values in [TOOLS.md](./TOOLS.md) and the examples in [README.md](./README.md). Use the same release version in `package.json` and `server.json`. The adapter reads its version from `package.json`.
3. Run `python scripts/validate_catalog.py` with Python 3 and `jsonschema>=4.23,<5`. Confirm the main branch contains the intended release before syncing Glama.

## Build and publish

Open the [Glama build settings](https://glama.ai/mcp/servers/turnnoblindeye/wellness-project-mcp/admin/dockerfile).

| Setting | Value |
|---|---|
| Build steps | `["npm install"]` |
| Command | `["node", "./server.mjs"]` |
| Environment variables | None |

1. Select **Sync Server**. Check that Glama uses the current `main` commit.
2. Run **Deploy / Build** and wait for the build test to pass.
3. Choose **Make Release / Build & Release**. Use the version from `package.json` and summarize the changes since the previous release.
