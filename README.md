# Forgejo Codex Plugin

Codex plugin scaffold for connecting to a self-hosted Forgejo instance through the MCP server at:

https://github.com/nsvk13/forgejo-mcp-server

## What It Provides

- Repository listing
- Repository metadata lookup
- Issue listing
- Issue creation
- Repository file-content reads

## Setup

Build the MCP server:

```bash
git clone https://github.com/nsvk13/forgejo-mcp-server
cd forgejo-mcp-server
bun install
bun run build
```

Then edit `.mcp.json`:

- Replace `/absolute/path/to/forgejo-mcp-server/dist/index.js` with the absolute path to the built server.
- Set `FORGEJO_BASE_URL` to your Forgejo instance URL.
- Set `FORGEJO_TOKEN` to a Forgejo API token.

## Files

- `.codex-plugin/plugin.json`: Codex plugin manifest
- `.mcp.json`: MCP server registration
- `skills/forgejo/SKILL.md`: Usage notes and prompt patterns
