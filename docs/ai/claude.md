# Claude

> Not yet tested for this release.

## Claude Code

Install from your project folder:

```bash
npx skills add nogylabs/skills --skill nogy
```

Or copy `skills/nogy/` to `.claude/skills/nogy/` in your project. Use `~/.claude/skills/nogy/` to have it in every project.

Add this to `.mcp.json` in the project, keeping any servers already there:

**Replace `demo.nogy.cloud` with your own NoGy address.** Keep `/mcp` at the end. The demo is shared and wiped daily. If you don't know your address, ask your NoGy administrator.

```json
{
  "mcpServers": {
    "nogy": {
      "type": "http",
      "url": "https://demo.nogy.cloud/mcp",
      "headers": { "Authorization": "Bearer ${NOGY_TOKEN}" }
    }
  }
}
```

Set `NOGY_TOKEN` to your Personal Access Token before starting Claude Code. The file holds only the variable name, so it is safe to share.

Check with `/mcp`, then ask: **"Use the nogy skill and list my workspaces."**

## Claude chat

Where your plan supports custom skills, upload a ZIP containing the single folder `nogy/` in the skills settings.

NoGy must be reachable from the internet. If your connector settings cannot send a token header, see [clients without auth headers](https://github.com/nogylabs/nogy/blob/main/docs/mcp.md#chatgpt-and-other-clients-without-auth-headers). Chat has no access to your local code.

## Remove

Delete the skill folder, or remove the skill in settings. Remove the `nogy` connection.
