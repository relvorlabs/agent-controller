# MCP Servers

This folder holds MCP server configuration. Server implementations are not vendored (to keep the repo lean); install them separately.

## Setup

1. Clone/install each server into `mcp/<server-name>/`.
2. Run `npm install` (or the server's install command).
3. Copy `servers.example.json` to your agent's MCP config (e.g. `.mcp.json`, Claude Desktop config) and adjust paths/env.
4. Set required environment variables.
5. Restart the agent.

## Adding a new server

- Add its config to `servers.example.json`.
- Document install steps here.
- Keep secrets out of git.
