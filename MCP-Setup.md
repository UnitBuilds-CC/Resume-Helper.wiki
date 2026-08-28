# MCP Setup

Resume Helper exposes 9 MCP (Model Context Protocol) tools that let any AI client interact with your data. This page covers how to connect your specific AI client.

## What is MCP?

MCP is an open protocol that lets AI clients (like Claude Desktop, Qoder, Cursor) connect to external tools and data sources. Resume Helper uses MCP to let your AI read your scratch pads, compile CVs, and run evaluations.

## Supported Clients

- **Claude Desktop** — Anthropic's desktop app
- **Qoder** — Desktop AI assistant
- **Cursor** — AI code editor
- **Any MCP-compatible client**

## Configuration

All clients use the same config format. You just need to point to the MCP server:

```json
{
  "mcpServers": {
    "resume-helper": {
      "command": "npx",
      "args": ["tsx", "src/server/mcp/index.ts"],
      "cwd": "C:\\Users\\YOUR_NAME\\Documents\\Resume Helper"
    }
  }
}
```

Replace the `cwd` path with your actual Resume Helper installation directory.

### Claude Desktop

**Config file location:**
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **Mac:** `~/Library/Application Support/Claude/claude_desktop_config.json`

Add the `mcpServers` block above to the config file, then restart Claude Desktop.

### Qoder

**Config file location:** `.qoder/settings.json` in your project root

Add the `mcpServers` block above. Qoder will pick it up automatically.

### Cursor

**Config file location:** `.cursor/mcp.json` in your project root

Add the `mcpServers` block above.

## Verifying the Connection

After configuring your client, restart it and try:

> "List my systems from Resume Helper"

If it returns your data, you're connected.

## Running the MCP Server Manually

If you prefer to run the MCP server separately (e.g., for debugging):

```bash
cd /path/to/resume-helper
npm run mcp
```

This starts the MCP server on stdio. Your AI client connects to it as a subprocess.

## Available Tools

| Tool | What It Does |
|------|-------------|
| `list_systems` | Returns all systems from scratch pad 1 |
| `list_blocks` | Returns blocks from scratch pad 2, optionally filtered by skill or search term |
| `get_template_cv` | Returns your template CV with education and employment history |
| `list_job_postings` | Returns all job postings, optionally filtered by status |
| `get_job_posting` | Returns a specific job posting by ID |
| `prepare_compilation` | Bundles job posting + template CV + all systems + all blocks into one call |
| `save_compiled_cv` | Saves an AI-compiled CV (auto-versions per job posting) |
| `prepare_red_team` | Bundles compiled CV + all context for evaluation into one call |
| `save_red_team_result` | Saves evaluation scores, analysis, and gap-analysis questions |

## Troubleshooting

**"MCP server not found"**
- Make sure the `cwd` path in your config points to the correct directory
- Make sure `npx` and `tsx` are available (install Node.js if not)
- Restart your AI client after changing the config

**"Tools not showing up"**
- Your AI client may need a full restart (not just a new conversation)
- Check the AI client's logs for MCP connection errors

**"AI can't find my data"**
- The MCP server uses the `data/` directory in the project folder
- The desktop app stores data in AppData — these are separate databases
- Make sure you've added data through the web UI first
