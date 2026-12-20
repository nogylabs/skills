# Cursor

> Not yet tested for this release.

## Install

From your project folder:

```bash
npx skills add nogylabs/skills --skill nogy
```

Or copy `skills/nogy/` to `.cursor/skills/nogy/` in your project. Use `~/.cursor/skills/nogy/` to have it in every project. Restart Cursor.

## Connect NoGy

Add this to `~/.cursor/mcp.json`, keeping any servers already there:

```json
{
  "mcpServers": {
    "nogy": {
      "transport": "streamable_http",
      "url": "http://localhost:3100/mcp",
      "headers": { "Authorization": "Bearer ${env:NOGY_TOKEN}" }
    }
  }
}
```

Use your own MCP address if NoGy is hosted. Set `NOGY_TOKEN` to your Personal Access Token before starting Cursor, then restart it. If access fails with 401, replace `${env:NOGY_TOKEN}` with the token in this private file. Never do that in a project file.

## Check

Ask: **"Use the nogy skill and list my workspaces."**

## Remove

Delete the `nogy` skill folder and the `nogy` entry in `mcp.json`.
