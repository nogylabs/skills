# Example · company portal

A fictional example of how activities and documents line up. Names and keys are invented.

**Request** "We need a portal where customers sign in and see their orders."

This has several outcomes, so the assistant suggests a Feature, agrees the goal, then splits the work.

```text
Activities                                        Wiki pages
                                                  Wiki Home
                                                  └── Features
DEV-10 Feature · Company portal                       └── Company portal
├── DEV-11 Task · Prepare portal data                     ├── Portal data
│   └── DEV-14 Agent Task · Add schema and tests          │   └── Schema plan
├── DEV-12 Task · Prepare hosting                         ├── Hosting
│   └── DEV-15 Sub-task · Approve hosting budget          │   └── Budget approval plan
└── DEV-13 Story · Customers can sign in                  └── Customer sign-in
    ├── DEV-16 Agent Task · Build login API                   ├── Login API plan
    └── DEV-17 Agent Task · Build login page                  └── Login page plan
```

- **Dependencies** DEV-11 and DEV-12 block DEV-13. DEV-16 blocks DEV-17. These are links, because hierarchy does not set order.
- **People and agents** Approving a budget is a human decision, so DEV-15 is a Sub-task.

## One task from start to finish

1. DEV-16 has an approved plan at 96%. The team has not opted in to automatic coding, so the assistant asks. The user agrees.
2. The assistant moves DEV-16 to In Progress. NoGy starts recording time.
3. It follows the plan, runs the tests, records the results and moves DEV-16 to Ready for Review. The session stops.
4. Another assistant opens DEV-17. It finds the Story, plan and finished API through the links, without the first chat.
5. The user accepts DEV-13. The assistant moves DEV-16 and DEV-17 to Done and reports the recorded time.

At 94%, or with an open question about password rules, step 2 would not happen. The assistant would say what is missing instead.
