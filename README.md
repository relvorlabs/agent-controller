# Agent Controller

Shared store of AI agent skills and MCP server configuration.

## Layout

- `skills/` - skill definitions (each folder contains `SKILL.md` plus references/scripts)
- `mcp/` - MCP server configuration and local settings
- `.skill-lock.json` - installed skill lockfile

## Using on a machine without this local setup

1. Clone this repository:
   ```bash
   git clone https://github.com/relvorlabs/agent-controller.git ~/.agents
   ```
2. Ensure your agent's skills directory points to `~/.agents/skills` (or copy/symlink the folders into the agent's skills path).
3. For MCP servers, install dependencies in each server folder:
   ```bash
   cd ~/.agents/mcp/<server> && npm install
   ```
4. Register the MCP server in your agent config (Claude/Cursor/etc.) using the server entrypoint and required env vars.
5. Restart the agent so it discovers the skills and MCP tools.

## Syncing

Pull latest changes to keep skills/MCP in sync:
```bash
cd ~/.agents && git pull
```
