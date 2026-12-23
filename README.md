[![Nogy](https://raw.githubusercontent.com/nogylabs/nogy/main/docs/assets/nogy-banner.gif)](https://github.com/nogylabs/nogy)

# Nogy Skills

[![Install with Docker Compose](https://img.shields.io/badge/install-Docker_Compose-1672C4?logo=docker&logoColor=white)](https://github.com/nogylabs/nogy#quick-start)
[![Skill status: draft](https://img.shields.io/badge/skill-draft-946200)](#status)
[![MIT license](https://img.shields.io/badge/license-MIT-7058A3)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/nogylabs/skills)](https://github.com/nogylabs/skills/commits/main/)

The `nogy` skill teaches an AI assistant how to connect to Nogy, help set up a workspace and track time. The skill consists of Markdown instructions and needs no build step.

**[Install Nogy Community Edition with Docker Compose →](https://github.com/nogylabs/nogy#quick-start)**

If you already have a Nogy instance, go straight to [installing the skill](#install). The prebuilt stack includes the MCP server. Install the skill separately in your assistant.

## What it does

- **Connects NoGy.** Checks whether NoGy MCP is available. If not, asks for your NoGy address and guides the setup.
- **Helps admins set up.** Proposes workspaces for your departments, then creates and links products, services and components after you approve.
- **Guides daily work.** Reads the workspace type and follows the matching workflow.
- **Tracks time.** Records time on Agent Tasks as they move through their status, and logs or reports time when you ask.

## Install

```bash
npx skills add nogylabs/skills --skill nogy
```

Or copy the whole `skills/nogy/` folder into your assistant's skills folder. See the guides for [Cursor](docs/ai/cursor.md), [Claude](docs/ai/claude.md) and [ChatGPT and Codex](docs/ai/openai.md).

Then ask:

> Use the nogy skill to connect to my NoGy.

## Workspace support

| Workspace type | Workflow |
| --- | --- |
| `DEVELOPMENT` | Supported. Plan features, write architecture, hand off to coding agents and review. |
| `PORTFOLIO`, `OPS`, `BIZ_DEV`, `MARKETING`, `SERVICE_DESK`, `DOCUMENTATION`, `CUSTOM` | Planned. The assistant can draft in chat. |

Connection help, admin setup and time tracking do not depend on the workspace type.

## Status

Version 0.1.0 is a draft. The files have been checked, but installation and use in each client still need testing. See the [acceptance scenarios](tests/acceptance.md).

## Safety

The skill contains instructions only. It has no scripts and no credentials. Your assistant acts with your NoGy permissions and asks before it creates workspaces or writes code. Keep your Personal Access Token out of chats, issues and git.

## Learn more

- [Using the skill](docs/ai/README.md)
- [Connect AI tools to NoGy](https://github.com/nogylabs/nogy/blob/main/docs/mcp.md)
- [NoGy time tracking](https://github.com/nogylabs/nogy/blob/main/docs/time-tracking.md)

## Licence

[MIT](LICENSE) © 2026 NogyLabs Ltd. The licence does not grant rights to the NoGy name or logo.
