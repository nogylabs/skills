# Plan work in a Development workspace

Use this only after confirming the type is `DEVELOPMENT`. Planning never starts code changes.

## How work and documents fit together

| Activity | Document | Template | Wiki parent |
| --- | --- | --- | --- |
| Feature | High-level architecture | [feature-architecture.md](../assets/feature-architecture.md) | `Features`, or the page the user chose |
| Story or Task | Technical architecture | [story-or-task-architecture.md](../assets/story-or-task-architecture.md) | The Feature's page. Without a Feature, `Features` or the page the user chose |
| Sub-task or Agent Task | Implementation plan | [implementation-plan.md](../assets/implementation-plan.md) | The Story or Task's page |

Link each document to its activity with the `documents` relation. See the [company portal example](../assets/company-portal-example.md). The names here are the defaults. Use the types and parents in the workspace's hierarchy schema.

## 1. Agree the outcome

Search for existing work first. A small, isolated change can be one Story or Task without a Feature. For something larger, suggest a Feature and discuss:

- the goal and who benefits
- what is included and excluded
- constraints and dependencies
- how success will be measured

Write the high-level architecture and stop for agreement.

## 2. Split the work

Propose Stories for user outcomes and Tasks for enabling work. Write a technical architecture for each, and settle the design choices there. Record real prerequisites with `blocks` links. Stop here until the user asks for implementation plans.

## 3. Write implementation plans

Give human work a Sub-task and AI work an Agent Task. Each gets its own plan.

**Write for a less capable model.** Someone with only the plan and its linked pages must be able to finish the work without making a design decision. Include:

- file trees before and after, with every file marked added, modified or deleted
- ordered steps for each file, with exact names and signatures
- commands to run, tests and expected results
- what to do when a step fails

Inspect the real repository before writing paths or names. An open design decision blocks execution, so list it clearly.

## The Features page

Create it only when it is missing. Never overwrite an existing one. Use the title `Features`, set `parentId` to Wiki Home, and use this content:

```markdown
Every feature in this workspace, with its architecture and plans.

{{child-pages view="cards" depth="1" sort="title"}}
```

## Creating pages safely

1. Check the activity's links and the parent's children for an existing page. Reuse it.
2. If the expected parent page is missing, resolve that first. Do not place the page elsewhere.
3. Create the page with `parentId`, then check its parent and workspace.
4. Link it to the activity. If linking fails, keep the page ID and repair the link later.

## Handing over

Another assistant should be able to continue from NoGy alone. Make sure the activity links to its documents and records the agreed scope, dependencies, confidence, open decisions and next action.
