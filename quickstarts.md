# Sceney MCP quickstarts

Sceney is the vision language model (VLM) from Edge Video AI. It watches live video, reads what's on screen and what's said, and turns it into signals ads and shopping can act on in the moment.

Endpoint: `https://sceney.ai/mcp` (MCP Streamable HTTP, POST).

Two ways to connect:

- **Sign-in (OAuth 2.1).** The client registers itself and opens the Sceney sign-in in a browser. The person signs in, picks a workspace and allows the client. Nothing to paste.
- **Workspace access token.** A person creates a token for the workspace on the Agents page of the Sceney builder (`https://sceney.ai/#/workspace/agents`). The client sends it as `Authorization: Bearer <workspace token>`. Keep the token in an environment variable, never in a file you commit or share.

You need a Sceney workspace. Sign in at `https://sceney.ai/signin` (self-serve onboarding is rolling out; invite codes and the waiting list also start there).

## Claude Code

Sign-in:

```bash
claude mcp add --transport http sceney https://sceney.ai/mcp
claude mcp login sceney
```

Workspace token:

```bash
export SCENEY_MCP_TOKEN="<workspace token>"
claude mcp add --transport http sceney https://sceney.ai/mcp \
  --header "Authorization: Bearer ${SCENEY_MCP_TOKEN}"
```

Check it: type `/mcp` in Claude Code. `sceney` should show as connected.

## Cursor

Add to `.cursor/mcp.json` in the project, or to `~/.cursor/mcp.json` for every project.

Sign-in:

```json
{
  "mcpServers": {
    "sceney": {
      "url": "https://sceney.ai/mcp"
    }
  }
}
```

Workspace token:

```json
{
  "mcpServers": {
    "sceney": {
      "url": "https://sceney.ai/mcp",
      "headers": {
        "Authorization": "Bearer ${env:SCENEY_MCP_TOKEN}"
      }
    }
  }
}
```

## Codex

Sign-in. Add to `~/.codex/config.toml`, then sign in:

```toml
[mcp_servers.sceney]
url = "https://sceney.ai/mcp"
```

```bash
codex mcp login sceney
```

Workspace token:

```toml
[mcp_servers.sceney]
url = "https://sceney.ai/mcp"
bearer_token_env_var = "SCENEY_MCP_TOKEN"
```

## Other MCP clients

Any client that speaks Streamable HTTP works. Point it at `https://sceney.ai/mcp`. If it supports MCP sign-in, let it sign in. If not, give it the header `Authorization: Bearer <workspace token>`.

Without a token or sign-in, the endpoint answers `401` with a `WWW-Authenticate` header that points to `https://sceney.ai/.well-known/oauth-protected-resource`, so a compliant client finds the sign-in by itself.

## First calls

### 1. See what the workspace holds

```json
{ "name": "get_workspace", "arguments": {} }
```

### 2. Watch a live stream

Look at the frame on air now:

```json
{ "name": "look_at_stream", "arguments": { "stream": "https://example.com/live/playlist.m3u8", "question": "Which brands are on screen?" } }
```

Have the model watch and listen to the last 20 seconds:

```json
{ "name": "watch_stream", "arguments": { "stream": "https://example.com/live/playlist.m3u8", "question": "What is happening, and what is being said?", "seconds": 20 } }
```

### 3. Decide about the stream

Typed questions, answered with a probability for each answer in about 1 second, with no text. Good for loops that wait for something to happen.

```json
{
  "name": "decide",
  "arguments": {
    "stream": "https://example.com/live/playlist.m3u8",
    "questions": [
      { "id": "ad_break", "ask": "Is an ad break on screen?" },
      { "id": "sport", "ask": "Which sport is on screen?", "options": ["tennis", "football", "poker", "other"] },
      { "id": "energy", "ask": "How lively is the scene?", "levels": ["calm", "steady", "intense"] }
    ]
  }
}
```

Judge a span with its speech instead of one frame by adding `"seconds": 10`.

### 4. Stay on watch

```json
{
  "name": "create_watch",
  "arguments": {
    "stream": "https://example.com/live/playlist.m3u8",
    "instruction": "List the brands visible on screen and what is being said about them.",
    "trigger": "ad_break_start",
    "name": "brands-at-breaks"
  }
}
```

Read what it produced:

```json
{ "name": "get_watch_results", "arguments": { "watch": "brands-at-breaks" } }
```

### 5. Build a Vision App

Vision Apps are the interactive apps in sceney.ai. An agent builds one as an artifact: an HTML overlay or panel that runs on the video.

Let Sceney's coding model write it from a description:

```json
{
  "name": "build_artifact",
  "arguments": {
    "stream": "https://example.com/live/playlist.m3u8",
    "brief": "A scoreboard overlay in the top right that shows the score read from the stream, and hides during ad breaks.",
    "placement": "overlay"
  }
}
```

Then get a link a person can open to see it on the stream:

```json
{ "name": "get_preview_link", "arguments": { "artifact": "<artifact name or id>", "stream": "https://example.com/live/playlist.m3u8" } }
```

To write the artifact yourself, read `get_sdk_reference` first, then call `save_artifact`.

## Limits worth knowing

- `watch_stream` takes at most 120 seconds per call (default 20).
- `decide` allows 30 calls per minute per stream.
- A watch fires at most 12 times per hour and ends by itself after its `hours` (default 24, at most 168).
- Model calls count against the workspace's budget.
- The endpoint accepts 600 requests per minute per caller.
- Nothing is deleted through MCP. Saves keep the previous version, `disable_app` turns an app off, and `stop_watch` keeps the results.
