# Agent Task lifecycle

Agent Tasks are for work done by an AI assistant. Sub-tasks are for people. Never convert one into the other.

First check that the workspace hierarchy allows `AGENT_TASK` under the parent. If not, explain that and continue without one.

## While you work

| Moment | Status | Also |
| --- | --- | --- |
| Planned, not started | To Do | Assign it. Link its plan. |
| Work really starts | In Progress | Confirm nobody else is working on it. Add a short comment. |
| Waiting on a decision or dependency | Blocked | Say what is needed, and from whom. |
| Work finished, evidence recorded | Ready for Review, or this workspace's review status | List changes, test results and limits. |
| Accepted by the user | Done | Report the recorded time. |

Use `listActivityTransitions` each time and choose the transition that leads to the status you need. Names and paths differ between workspaces.

**Time depends on these moves.** Start when work starts, and leave In Progress as soon as you stop. Do not move a task through In Progress just to record time. See [time-tracking.md](time-tracking.md).

## Parent Stories can close themselves

NoGy can update a parent Story from its Agent Tasks. When every Agent Task is Done, the Story becomes Done too. When all are ready for review, it moves to In Review.

Keep finished tasks in the review status until the user accepts the Story. Moving the last one to Done would close the Story without their acceptance, even if human Sub-tasks are still open. Check for open work before closing the last task.

## When the parent is accepted

1. Confirm the user accepted it, or read that it was already completed successfully. A cancelled parent does not count.
2. Read all direct children again.
3. Move each direct Agent Task in the review status to Done.
4. Leave human, blocked, unfinished and already completed children unchanged.
5. Read the children and the parent back. Report anything refused and retry only that.

You can do this only while the user is working with you. The skill does not run in the background.
