# Time tracking

Full details are in the [NoGy time tracking guide](https://github.com/nogylabs/nogy/blob/main/docs/time-tracking.md).

## Automatic time on Agent Tasks

You do not start a timer. When `trackingMode` is `AUTOMATIC`, the default for Agent Tasks in Development, NoGy follows the status.

| Change | Result |
| --- | --- |
| Enters In Progress | A session starts |
| Moves to review or Blocked | The session stops and the time waits for confirmation |
| You move it to Done through MCP | NoGy confirms the waiting time as a worklog for the assignee |
| A person moves it to Done in NoGy | They review and confirm the time |

Use `getActivityPendingTimeSuggestions` to see waiting time and `getActivityTimeSummary` for confirmed time. MCP cannot confirm time while a task is still in review.

**NoGy counts only working hours.** Sessions are matched to the Working Calendar and time zone set by an admin. Work at night, at weekends or on holidays can record zero. Report that plainly. Do not add a manual entry to make up for it unless the user asks.

**Never record the same work twice.** Manual entries are added on top of automatic time. Check both before logging time on an Agent Task.

## Time the user asks for

| Request | Tool |
| --- | --- |
| "Log 2 hours on DEV-42 for yesterday" | `logActivityTime` |
| "Spread my week across these activities" | `bulkLogActivityTime`. Use `previewOnly` first and confirm the list. |
| "How much time has this feature taken?" | `getActivityTimeSummary`. The total already includes children, so do not add them again. |
| "What did I log this week?" | `getMyTime` with `from` and `to` dates |
| "Change that to 90 minutes" | `listActivityWorklogs` for the entry and its version, then `updateActivityWorklog` |
| "Delete that entry" | Show the entry, confirm, then `deleteActivityWorklog` |

- Turn durations into minutes and relative dates into exact dates. One entry holds 1 to 1440 minutes.
- Repeat the activity, date and duration before writing if any of them was unclear.
- Bulk logging can partly succeed. Report each result and retry only the failures, because NoGy accepts duplicates.
- Members log their own time. Logging for someone else needs a manager, owner or admin.
- `getMyTime` covers the connected user only. Do not present it as a team report.
