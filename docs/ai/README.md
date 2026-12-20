# Using the nogy skill

## First run

1. Install the skill for [Cursor](cursor.md), [Claude](claude.md), or [ChatGPT and Codex](openai.md).
2. Ask: **"Use the nogy skill to connect to my NoGy."**
3. Give the address you open NoGy at. The assistant works out the MCP address and checks it.
4. Create a token in NoGy under **Manage Account → Personal Access Tokens** and store it in your client. Do not paste it into the chat.

Installing the skill and connecting NoGy are separate. The skill explains how to work. [NoGy MCP](https://github.com/nogylabs/nogy/blob/main/docs/mcp.md) gives access to your data.

## Admins

Ask: **"Help me set up NoGy for my company."**

The assistant asks about your departments, products and services, shows a proposed structure and creates it after you approve. Service Desk and Documentation workspaces, invitations and roles are set up in NoGy itself.

## Everyone else

Open with the workspace or activity you are working on.

| Ask | What happens |
| --- | --- |
| "Plan a customer portal in the Development workspace." | Agrees the goal, then creates the work and its documents. See [Development](development.md). |
| "Continue DEV-42." | Reads the activity, its documents and its current status. |
| "Log 2 hours on DEV-42 for yesterday." | Adds a time entry. |
| "What did I log this week?" | Shows your time. |

## Time tracking

Agent Tasks record time from their status. Time starts at In Progress, stops at review and is confirmed when the assistant moves the task to Done. Only hours in your NoGy Working Calendar count.

## Updates and removal

Reinstall to update. Keep a copy of any file you changed. To remove the skill, delete its `nogy` folder. Your NoGy data and connection are not affected. To end access, revoke the token in NoGy.
