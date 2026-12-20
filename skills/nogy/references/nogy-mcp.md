# NoGy MCP tools

Your client may add a prefix to these names. Use the tools it lists, because versions differ. A missing tool is a limitation to report, not a reason to look for another route.

| Task | Read first | Then write |
| --- | --- | --- |
| Choose a workspace | `listWorkspaces`, `getWorkspaceSummary`, `getWorkspaceHierarchySchema` | |
| Find work | `searchActivities`, `searchEverything`, `getActivity`, `getActivityChildren` | |
| Create or edit work | `getActivitySearchSchema`, `getActivityCatalog`, hierarchy schema | `createActivity`, `updateActivityFields`, `updateActivityDescription`, `changeActivityParent` |
| Change status | `listActivityTransitions` | `transitionActivity` with the returned `transitionKey` |
| Record progress | `listActivityComments` | `addActivityComment` |
| Write documents | `searchEverything`, `getWikiPage` | `createWikiPage` with `parentId`, `updateWikiPage` |
| Connect work and documents | `listActivityLinks` | `linkActivityToWikiPage`, `linkActivityToActivity` |
| Set up workspaces | `listWorkspaces` | `createWorkspace` |
| Manage products and services | `listCatalogueEntities`, `getCatalogueEntity` | `createCatalogueProduct`, `createCatalogueService`, `createCatalogueComponent`, `linkCatalogueEntities`, `attachCatalogueToWorkspace` |
| Track time | `getActivityTimeSummary`, `getMyTime`, `listActivityWorklogs` | `logActivityTime`, `bulkLogActivityTime`, `updateActivityWorklog` |

## Writing safely

- **Use IDs.** Keys such as `DEV-42` help you search, but tools take the ID. An exact search result must match the full key.
- **Read every page of results** while a list returns `nextCursor`.
- **Avoid duplicates.** Search before creating. For `createActivity`, pass `externalSource` and a stable `externalRequestId` so a retry returns the same activity.
- **Avoid overwriting.** `updateWikiPage` replaces the whole page. Read it first and pass its `updatedAt` as `expectedUpdatedAt`. On a conflict, read again and merge.
- **Link direction matters.** `blocks` and `blocked_by` record order. A parent does not.
- **Verify.** Read the item back and check its parent, workspace and status.

## When a call fails

| Result | Action |
| --- | --- |
| 401 | The token is missing or expired. See [connect-nogy.md](connect-nogy.md). |
| 403 | Permission is missing. Say which action failed and continue only with what is allowed. |
| 404 | The item is missing or hidden from this user. Do not assume which. |
| 409 | It changed or already exists. Read it, then decide. |
| Timeout | The write may have worked. Read before retrying. |
