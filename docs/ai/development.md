# Development workspaces

The assistant takes software work from an idea to accepted code.

1. **Agree the goal.** Larger requests become a Feature with a high-level architecture page.
2. **Split the work.** Stories and Tasks each get a technical architecture page.
3. **Plan the detail.** Sub-tasks for people and Agent Tasks for assistants each get an implementation plan with file trees, steps and tests.
4. **Build.** The assistant asks before coding.
5. **Review and accept.** Results are recorded in NoGy. You decide when the work is done.

Documents go under `Wiki Home → Features` unless you choose another page:

```text
Wiki Home
└── Features
    └── Feature architecture
        └── Story or Task architecture
            └── Implementation plan
```

## Automatic coding

The assistant asks before every implementation by default. You can opt in for one repository and scope:

> For this session, implement approved Agent Tasks in `acme/portal` for the sign-in story without asking each time.

It then starts only plans at 95% confidence or higher, with nothing blocking them. Production changes and other high-impact actions still need your approval.

## Moving between assistants

Plan in one assistant and build in another. Share the activity link. The next assistant reads the scope, plan and status from NoGy, so it does not need the first chat.
