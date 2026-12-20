# Choose the workspace and workflow

## Find the workspace

1. Use the activity, link or workspace the user gave. Otherwise call `listWorkspaces`. If more than one could match, ask.
2. Call `getWorkspaceSummary` and `getWorkspaceHierarchySchema` with the same workspace ID. The `type` from the first must match the `workspaceType` from the second.
3. Choose the workflow from that type. Never infer it from a name, key, department or earlier chat.

| Type | What to do |
| --- | --- |
| `DEVELOPMENT` | Use [development-planning.md](development-planning.md) and [development-execution-and-review.md](development-execution-and-review.md). |
| Any other known type | Say its workflow is not supported yet. Offer a draft in chat. Time entries and admin setup the user asks for are still fine. |
| Missing, unknown or conflicting | Make no changes. Explain what you found and ask. |

The type selects the workflow. The live schema decides which activity types, parents and statuses are allowed. Two `DEVELOPMENT` workspaces can have different rules.

## Check again when

- the user switches workspace
- you resume work from another session or assistant
- you retry a write
- a request covers several workspaces, in which case check each one separately

Never reuse IDs, statuses, permissions or approval from another workspace.

## Find where documents go

Use the location the user names, or a project default they approved before. Otherwise use a page called `Features` under the workspace's main wiki page.

1. Search for a page titled exactly `Wiki Home` in this workspace. Open it with `getWikiPage` and confirm it has no parent. Search also returns partial matches.
2. Find a page titled exactly `Features` whose parent is Wiki Home.
3. If `Features` is missing, create it under Wiki Home. See [development-planning.md](development-planning.md).

**Always pass `parentId` to `createWikiPage`.** Without it, NoGy creates a separate top-level page.

NoGy creates Wiki Home when someone first opens the wiki. If it is missing, ask the user to open the wiki once or choose another page. Keep the draft in chat until then. If several pages match, ask which one to use.
