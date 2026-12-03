# Real AI Use Cases MCP Server

<!-- mcp-name: io.github.whitefoxx/real-ai-use-cases -->

A free, read-only remote [MCP](https://modelcontextprotocol.io) server for **[Real AI Use Cases](https://realaiusecases.dev)** — a curated library of YouTube videos where real people show how they used AI to get a specific job done (bookkeeping, home automation, video editing, hardware projects, real estate, teaching and more). Every case is broken down into steps, results and takeaways, and links back to the original video.

Ask your assistant things like:

- "Find real examples of people using AI for bookkeeping."
- "How have people used Claude Code with Home Assistant? Show me the steps."
- "What are realtors actually doing with AI? Give me videos to watch."

**Endpoint:** `https://realaiusecases.dev/mcp` (Streamable HTTP, no API key)

## Tools

| Tool | What it does |
|---|---|
| `search_cases` | Search by what you want to do (`query`), a `category`, or an AI `tool` such as `n8n` or `Claude Code`. Returns up to 12 cases per page. |
| `get_case` | Full breakdown of one case: what was built, who did each step (AI or human), the result, takeaways, limitations and related cases. |
| `list_categories` | Category groups, categories with case counts, and curated task collections. |

All tools are read-only.

## Setup

**Claude Code**

```bash
claude mcp add --transport http real-ai-use-cases https://realaiusecases.dev/mcp
```

**Claude.ai / Claude Desktop** — Settings → Connectors → Add custom connector → `https://realaiusecases.dev/mcp`

**Cursor** — `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "real-ai-use-cases": { "url": "https://realaiusecases.dev/mcp" }
  }
}
```

**VS Code**

```bash
code --add-mcp '{"name":"real-ai-use-cases","type":"http","url":"https://realaiusecases.dev/mcp"}'
```

**Codex CLI** — `~/.codex/config.toml`

```toml
[mcp_servers.real-ai-use-cases]
url = "https://realaiusecases.dev/mcp"
```

**stdio-only clients**

```bash
npx mcp-remote https://realaiusecases.dev/mcp
```

## Try it with curl

```bash
curl -s https://realaiusecases.dev/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_cases","arguments":{"query":"bookkeeping"}}}'
```

## About the data

Cases are picked from YouTube videos where someone shows *how* they did it, not just the result — no compilations, model benchmarks or official channel promos. New cases are added daily. Browse them all at [realaiusecases.dev](https://realaiusecases.dev).

Rate limit: 60 requests per minute per IP.

## Feedback

Found a wrong summary or want to suggest a video? [Open an issue](https://github.com/whitefoxx/real-ai-use-cases-mcp/issues).

## License

MIT
