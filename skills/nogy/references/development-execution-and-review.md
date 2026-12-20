# Implement, review and accept

Work from an Agent Task with an implementation plan. Never implement directly from a Feature, Story or Task.

## Before coding

**Ask first.** Show the plan, its confidence and what will change, then wait for a yes. A team can opt in to automatic implementation for a named repository and scope. With that opt-in, you may start an eligible Agent Task at **95% confidence or higher** without asking again. The opt-in covers only that repository, scope and session.

All of these must be true, at any score and with any opt-in:

- the architecture and plan are approved
- dependencies are finished and no decision is open
- you have access to the right repository
- nobody else is working on the task
- the team's own rules allow it

### Confidence

Score only what you can show evidence for, and explain each deduction.

| Evidence | Points |
| --- | --- |
| Scope and acceptance criteria understood | 20 |
| Relevant code and architecture inspected | 15 |
| Approach and failure handling defined | 20 |
| Dependencies resolved | 15 |
| Tests and verification identified | 15 |
| Security, data and compatibility risks addressed | 10 |
| Business decisions resolved | 5 |

Below 95%, say what is missing and improve the plan. Score again after a material change. Confidence measures readiness. It is not permission, and it does not replace an independent review.

### Always ask separately

Production changes, deleting data, sending messages outside the team, spending money and changing credentials each need their own approval.

## While coding

1. Move the Agent Task to In Progress as you begin. NoGy starts recording time.
2. Follow the plan in order. If the code does not match the plan, stop, explain the difference and update the plan before continuing.
3. Comment at real milestones. If you are blocked, move the task to Blocked and state the smallest decision you need.

## Review

Run the plan's tests. Record the changed files, commands, results and anything untested on the Agent Task, then move it to the review status. Say so if a test failed or could not run.

## Accept

Acceptance belongs to the user. When they accept the Story or Task, check that required work is complete, report any blockers, then follow [agent-task-lifecycle.md](agent-task-lifecycle.md) to close reviewed Agent Tasks and confirm the parent's final status. Finish with the time NoGy recorded.
