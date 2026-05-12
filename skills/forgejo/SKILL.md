---
name: forgejo
description: Use when the user wants to work with repositories, issues, or file contents on a self-hosted Forgejo instance through the Forgejo MCP server.
---

# Forgejo

Use the Forgejo MCP server for repository and issue workflows on a configured Forgejo instance.

## Setup

1. Clone and build the MCP server from `https://github.com/nsvk13/forgejo-mcp-server`:

```bash
git clone https://github.com/nsvk13/forgejo-mcp-server
cd forgejo-mcp-server
bun install
bun run build
```

2. Update `plugins/forgejo/.mcp.json`:

- Set `args[0]` to the absolute path of `dist/index.js`.
- Set `FORGEJO_BASE_URL` to the Forgejo instance URL.
- Set `FORGEJO_TOKEN` to a Forgejo API token.

## Available MCP Tools

- `list_repositories`: list the current user's repositories, or a user's repositories when `username` is provided.
- `get_repository`: get repository metadata for `owner` and `repo`.
- `list_issues`: list issues for `owner` and `repo`, optionally filtered by `open`, `closed`, or `all`.
- `create_issue`: create an issue with `owner`, `repo`, `title`, and optional `body`.
- `get_file_content`: read a file from `owner`, `repo`, `path`, and optional `ref`.

## Prompt Patterns

- "List my Forgejo repositories."
- "Show open issues in `owner/repo`."
- "Create an issue in `owner/repo` titled `...` with body `...`."
- "Read `README.md` from `owner/repo` on `main`."
