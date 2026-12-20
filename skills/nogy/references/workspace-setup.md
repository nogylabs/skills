# Set up workspaces, products and services

For admins configuring NoGy. A workspace is where one department or team collaborates on one or more products. Good setup gives each team its own process while keeping the whole structure connected.

## Who can do this

Offer this when `userRole` is `SYSTEM_ADMIN` or `ADMIN`, or when the instance has no workspaces and the user says they are an admin. NoGy checks every write. If it refuses, stop and explain which permission is missing.

Other users may have narrower rights. NoGy can let members create a `DEVELOPMENT` workspace, and portfolio owners or managers add workspaces under their portfolio. Help with that only if they ask.

## 1. Look first

Call `listWorkspaces` and `listCatalogueEntities`. Reuse what exists. Never create a second workspace or product for the same purpose.

## 2. Ask

Keep it short and ask in this order. Skip anything already answered.

1. Which departments or teams will use NoGy?
2. Does someone need a view across all of them, such as a PMO?
3. Which products do you build or run?
4. Which services do you offer or operate, and which components do they share?
5. Which teams work on each product or service?

## 3. Propose

| Department | Workspace type | Create with MCP |
| --- | --- | --- |
| PMO, portfolio or leadership | `PORTFOLIO` | Yes |
| Software development | `DEVELOPMENT` | Yes |
| IT and operations | `OPS` | Yes |
| Business development, sales, partners | `BIZ_DEV` | Yes |
| Marketing and community | `MARKETING` | Yes |
| Anything else | `CUSTOM` | Yes |
| Service desk and customer support | `SERVICE_DESK` | No, use the NoGy UI |
| Documentation | `DOCUMENTATION` | No, use the NoGy UI |

Check the types your `createWorkspace` tool accepts, because newer versions may support more.

Show one tree with the name, key and type of each workspace, followed by the products and who works on them.

```text
Acme PMO · PMO · PORTFOLIO
├── Development · DEV · DEVELOPMENT
├── Business Development · BIZ · BIZ_DEV
├── Marketing · MKT · MARKETING
└── Service Desk · HELP · SERVICE_DESK   you create this one in NoGy

Product   Customer Portal       → Development, Marketing, Service Desk
Service   Customer Support      → Service Desk
Component Login                 → used by Customer Portal
```

Guidelines:

- **Split by department, not by product.** One workspace can work on many products, and one product can belong to many workspaces.
- **Start small.** A team of a few people can begin with one `DEVELOPMENT` workspace. Add others when a department has its own work and process.
- **Use a portfolio for oversight.** `PORTFOLIO` sits at the top and cannot have a parent. Department workspaces can sit under it.
- **Choose keys carefully.** They prefix every activity, as in `DEV-42`. Use 1 to 12 capital letters or numbers. Each key must be unique.
- **Choose the portfolio template with the user.** `SAFE_FULL`, `SAFE_BASIC` or `WATERFALL`. NoGy uses `SAFE_FULL` when none is given.
- **Confirm visibility.** `OPEN` or `PRIVATE`.

Wait for approval of the whole proposal. Apply changes the user asks for and show it again.

## 4. Create

Work from the top down and keep each returned ID.

1. `createWorkspace` for the portfolio.
2. `createWorkspace` for each child, with `parentId` set to the portfolio's ID. **Set the parent now.** MCP cannot move an existing workspace later.
3. `createCatalogueProduct`, `createCatalogueService` and `createCatalogueComponent`.
4. `linkCatalogueEntities` to connect products to services, products to components, and services to components.
5. `attachCatalogueToWorkspace` for each workspace that works on the item. This needs permission to configure that workspace.

If a call fails, keep what succeeded, report the failure and do not work around it. Before retrying, list again so nothing is created twice.

## 5. Hand over to the UI

Give the user a short checklist for what MCP cannot do:

- Create Service Desk and Documentation workspaces, and place them under the portfolio.
- Move existing workspaces under a new parent.
- Invite people and set their roles.
- Set the instance time zone and the Working Calendar. Automatic time depends on both.

## 6. Verify

Call `listWorkspaces` and `getCatalogueEntity` for each new item. Report what was created, reused, failed and left for the UI. Then offer to start work in one of the workspaces.
