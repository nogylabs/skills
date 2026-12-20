# Connect NoGy

Use this when NoGy tools are missing or access is refused. The official guide is [Connect AI tools to NoGy](https://github.com/nogylabs/nogy/blob/main/docs/mcp.md). If it differs from this file, follow the guide.

## 1. Find out what is wrong

| What you see | Meaning | Next step |
| --- | --- | --- |
| No NoGy tools, even after searching | Not connected | Continue to step 2 |
| `listWorkspaces` returns 401 | Token missing, wrong, expired or revoked | Go to step 3 |
| A tool returns 403 | Connected, but the user lacks that permission | Explain it. Do not change the connection |
| Connection refused or timeout | NoGy is stopped or the address is wrong | Recheck step 2 |
| `listWorkspaces` returns a list, even an empty one | Connected | Return to `SKILL.md` |

Looking at the client's MCP configuration can show whether NoGy is configured but not loaded. Read server names and addresses only, and never print headers or tokens. If NoGy is configured but missing, suggest restarting the client.

## 2. Ask for the address

Ask one question: **"What address do you open NoGy at in your browser?"** The MCP server belongs to their NoGy instance, so the address is normally the same host followed by `/mcp`. Ignore anything else after the host.

| NoGy address | MCP address to check |
| --- | --- |
| `https://demo.nogy.cloud` | `https://demo.nogy.cloud/mcp` |
| `https://nogy.example.com` | `https://nogy.example.com/mcp` |
| An address already ending in `/mcp` | Use it as given |

If you can make web requests, check the address before any token is used. Add `/health` to the MCP address, for example `https://demo.nogy.cloud/mcp/health`. It needs no token and returns `{"ok":true}`. `/ready` also confirms that NoGy itself is reachable. If you cannot make requests, ask the user to open the health address in a browser.

A web page or a 404 means this is not the MCP address. Some installations use a separate host, such as `https://acme.mcp.example.com/mcp`. Ask the NoGy administrator for it. Do not guess other hosts.

Always use `https`. If the user runs NoGy on their own computer, follow the [official guide](https://github.com/nogylabs/nogy/blob/main/docs/mcp.md) for the address.

**No NoGy yet?** Point to the [quick start](https://github.com/nogylabs/nogy/blob/main/docs/quick-start.md) to install one, or the public demo at `https://demo.nogy.cloud`. The demo is shared and wiped daily, so it is not for real work.

## 3. Create a token

Ask the user to do this themselves:

1. Open NoGy and go to **Manage Account → Personal Access Tokens**.
2. Create a token and copy it. It starts with `ng_pat_` and is shown once.
3. Store it in the `NOGY_TOKEN` environment variable, or directly in their private client settings.

The token gives the assistant the same access as the user. If a token appears in chat, advise the user to revoke it and create a new one.

## 4. Configure the client

Offer to add the configuration and wait for a yes. Keep existing servers and write only the variable name, never the token. **Replace `demo.nogy.cloud` with the user's own address, the one you checked.** It is only an example. Use the demo only if the user asks for it.

**Cursor** · `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "nogy": {
      "transport": "streamable_http",
      "url": "https://demo.nogy.cloud/mcp",
      "headers": { "Authorization": "Bearer ${env:NOGY_TOKEN}" }
    }
  }
}
```

**Claude Code** · `.mcp.json` in the project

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

**Codex** · `~/.codex/config.toml`

```toml
[mcp_servers.nogy]
url = "https://demo.nogy.cloud/mcp"
bearer_token_env_var = "NOGY_TOKEN"
```

An app opened from the desktop may not see variables set in a terminal profile. If access fails with 401, the user can start the app from that terminal or put the token in their private user settings.

**ChatGPT and clients without headers.** NoGy accepts the token in the address, as `https://demo.nogy.cloud/mcp?pat=<token>`. Addresses can end up in logs and history, so use this only when headers are not supported. The user enters it in the client's connector settings, never in chat. A web-based assistant can only reach an instance that is available on the internet.

## 5. Confirm

After a restart or reload, call `listWorkspaces`. Tell the user which NoGy is connected, how many workspaces they can see and their role. Then return to `SKILL.md`, step 2.
