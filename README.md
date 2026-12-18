# Sceney MCP

Sceney is the vision language model (VLM) from Edge Video AI. It watches live video, reads what's on screen and what's said, and turns it into signals ads and shopping can act on in the moment.

This repository holds the agent-ready documentation for Sceney's remote MCP server at `https://sceney.ai/mcp` (Streamable HTTP, 28 tools).

- **Endpoint:** `https://sceney.ai/mcp`
- **Auth:** OAuth 2.1 (PKCE S256, dynamic client registration) or workspace access token (`Authorization: Bearer <workspace token>`)
- **Account:** Sign in at [sceney.ai/signin](https://sceney.ai/signin) (self-serve onboarding is rolling out; invite codes and the waiting list also start there)
- **Streams:** Any live or on-demand HLS stream (`.m3u8`) reachable from the internet

## Quick connect

### Claude Code

```bash
claude mcp add --transport http sceney https://sceney.ai/mcp
claude mcp login sceney
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "sceney": {
      "url": "https://sceney.ai/mcp"
    }
  }
}
```

### Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.sceney]
url = "https://sceney.ai/mcp"
```

```bash
codex mcp login sceney
```

### Generic MCP client

```json
{
  "mcpServers": {
    "sceney": {
      "type": "streamable-http",
      "url": "https://sceney.ai/mcp"
    }
  }
}
```

## Documentation

- [llms.txt](llms.txt) — concise agent index (llmstxt.org format)
- [llms-full.txt](llms-full.txt) — full machine-readable reference: connection, OAuth 2.1, all 28 tools with inputs/outputs, limits, and quickstarts
- [quickstarts.md](quickstarts.md) — copy-paste setup for Claude Code, Cursor, Codex, and other MCP clients, plus examples for watching streams, `decide`, standing watches, and Vision Apps

## Links

- [Sceney](https://sceney.ai/)
- [Sign in](https://sceney.ai/signin)
- [Terms](https://sceney.ai/terms)
- [Privacy](https://sceney.ai/privacy)

---

Edge Video AI · Vision language model for live video
