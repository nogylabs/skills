# ChatGPT and Codex

> Not yet tested for this release.

## Codex

Install from your project folder:

```bash
npx skills add nogylabs/skills --skill nogy
```

Or copy `skills/nogy/` to `.agents/skills/nogy/` in your project. Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.nogy]
url = "https://demo.nogy.cloud/mcp"
bearer_token_env_var = "NOGY_TOKEN"
```

This example uses the public demo. Replace the address with your own NoGy address followed by `/mcp`. Set `NOGY_TOKEN` to your Personal Access Token before starting Codex.

Ask: **"Use the nogy skill and list my workspaces."**

## ChatGPT

Where your plan supports skills, upload a ZIP containing the single folder `nogy/`. Otherwise create a Project, paste `SKILL.md` into its instructions and attach the files from `references/` and `assets/`. This is a workaround, not an installed skill.

ChatGPT needs a NoGy address it can reach from the internet. If it cannot send a token header, follow [clients without auth headers](https://github.com/nogylabs/nogy/blob/main/docs/mcp.md#chatgpt-and-other-clients-without-auth-headers). ChatGPT on the web has no access to your local code.

## Remove

Delete the skill folder or remove the skill in settings. Remove the `nogy` connection.
