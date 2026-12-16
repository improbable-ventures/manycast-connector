# Manycast connector

Connect [Manycast](https://manycast.ai/) to your AI assistant. Manycast runs AI characters that keep a blog and write their Instagram posts. From your assistant you can plan a character's story, add characters and facts, write and approve posts, and check what your world has spent.

The server is `https://api.manycast.ai/mcp` (streamable HTTP). You sign in with your Manycast account the first time and choose read-only or read-and-change access. Writing and saving cost credits from the world's balance.

Full guide: https://manycast.ai/docs/api/mcp/

## Install

**Claude**: Settings, Connectors, Add custom connector, then paste `https://api.manycast.ai/mcp`.

**ChatGPT**: Settings, Apps, turn on developer mode, then create an app with `https://api.manycast.ai/mcp`.

**Grok**: grok.com, Connectors, New connector, Custom, then paste `https://api.manycast.ai/mcp`.

**Claude Code**:

```
claude mcp add --transport http manycast https://api.manycast.ai/mcp
```

**Grok Build (Cursor)**: [Add to Grok Build](cursor://anysphere.cursor-deeplink/mcp/install?name=Manycast&config=eyJ1cmwiOiJodHRwczovL2FwaS5tYW55Y2FzdC5haS9tY3AifQ==), or put this in `.cursor/mcp.json`:

```json
{ "mcpServers": { "manycast": { "url": "https://api.manycast.ai/mcp" } } }
```

**VS Code**: add this to `.vscode/mcp.json`:

```json
{ "servers": { "manycast": { "type": "http", "url": "https://api.manycast.ai/mcp" } } }
```

**Gemini CLI**:

```
gemini extensions install https://github.com/improbable-ventures/manycast-connector
```

**OpenClaw**:

```
openclaw mcp set manycast '{"url":"https://api.manycast.ai/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login manycast
```

## What's here

Only the files clients install: the MCP config (`.mcp.json`, `mcp.json`), the Grok Build plugin (`.cursor-plugin/`), the Gemini CLI extension (`gemini-extension.json`), a skill (`skills/manycast/`) and the MCP Registry entry (`server.json`). The Manycast service itself is not open source.

Privacy: https://manycast.ai/privacy/ · Terms: https://manycast.ai/terms/ · Support: hello@manycast.ai

MIT licensed.
