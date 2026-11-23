# learn-docs-poc

A sample [Agent Plugins 1.0](https://agent-plugins.org) plugin that answers questions about Microsoft products and
APIs from the official Microsoft Learn documentation and code samples.

## Contents

| Path | Purpose |
|---|---|
| `plugin.json` | Plugin manifest |
| `mcp.json` | The Microsoft Learn MCP server (`https://learn.microsoft.com/api/mcp`, no authentication) |
| `skills/learn-docs-search/` | Searches Microsoft Learn and answers with citations |
| `skills/learn-code-samples/` | Finds official code samples and adapts them to the user's language |

Each skill folder name matches the `name` in its `SKILL.md`.
