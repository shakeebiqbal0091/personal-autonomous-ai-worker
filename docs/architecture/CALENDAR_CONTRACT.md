# Calendar Contract

This document defines how Google Calendar events become Worker tasks. It was approved with the M0 sign-off, except for the missed-task and all-day defaults, which remain open (OQ-07).

## 1. Calendar

- Tasks come only from the dedicated calendar named `AI Worker Tasks`.
- During setup the owner selects the calendar, and the Worker stores its **calendar ID** (RD-06). Names are not unique and can change, so the name is not used as identity.
- If the pinned calendar becomes unavailable, sync stops and the dashboard shows a problem. The Worker never falls back to another calendar.
- The Worker does not write to the calendar (RD-05). Results appear in the dashboard and saved reports.

## 2. Google event fields used

| Google field | Use | Required |
|---|---|---|
| `id` | Event identity | Yes |
| `status` | Detects cancellation | Yes |
| `summary` | Task title | Yes |
| `description` | Instructions and optional fields | Yes |
| `start` | Earliest execution time | Yes |
| `end` | Recorded as information only; not a deadline | Supplied by Google |
| `creator.email` | Author check | Yes |
| `recurringEventId`, `originalStartTime` | Identity of recurring instances | For recurring events |
| `updated`, `etag` | Change diagnostics | Supplied by Google |

Attendees, location, conference links, colours and reminders are ignored. Attachments are listed in the report but not opened. Links in the description are untrusted references that research may use, subject to policy.

## 3. Task identification

An event occurrence is a Worker task when **all** of the following are true:

1. It belongs to the pinned calendar.
2. Its status is not cancelled.
3. Its creator is on the owner-configured allowlist.
4. Its title does not begin with `[Draft]`.

Events failing rule 3 are ignored and audited; they do not create tasks. Events failing rule 4 are ignored until the prefix is removed. No special keyword is required, because the calendar itself is dedicated to tasks.

A shared calendar lets others edit an allowlisted author's event, which the creator check cannot detect. Therefore **only the owner should have write access**. Setup instructions in M2 must state this.

### Task identity

```text
calendar ID + event ID + original start time (recurring instances only) + generation
```

A unique database constraint on this identity makes repeated detection harmless. For a recurring instance, the event ID is that of the parent series.

## 4. Description format

Optional fields come first, one per line, followed by a blank line and the instructions. An event with no fields consists of instructions only.

```text
Priority: high
Output: Markdown document
Deadline: 2027-01-15 17:00
If-missed: run

Compare three local-first note-taking applications.
Cover pricing, offline support and export formats.
Finish with a recommendation and list all sources.
```

| Field | Values | Default |
|---|---|---|
| `Priority` | `high`, `normal`, `low` | `normal` |
| `Output` | Free text describing the expected deliverable | Inferred during planning and stated in the report |
| `Deadline` | Local date and time, or an ISO 8601 timestamp with offset | None |
| `If-missed` | `run`, `skip` | `run`, within LIM-07 |
| `Max-runtime` | Whole minutes; may only lower LIM-02 | LIM-02 |
| `Success` | A required success criterion; may be repeated | Inferred during planning |

Parsing rules:

- Google may return HTML in descriptions. It is converted to plain text, preserving line breaks and link targets, before parsing.
- Field names are not case-sensitive.
- An invalid value for a known field moves the task to `Blocked` with a specific explanation. The Worker does not guess.
- An unknown `Name: value` line, and everything after it, is treated as instructions.
- A duplicated field other than `Success` is invalid.
- Empty instructions, or instructions exceeding LIM-13, move the task to `Blocked`.
- No field can grant permission, select a tool tier or raise a limit.

The `LIM-xx` values are defined in [Task Lifecycle §8](TASK_LIFECYCLE.md#8-execution-limits).

## 5. Priority

- Queue order is `high`, `normal`, `low`, then earliest start time, then earliest detection.
- Priority does not make a task run before its start time or interrupt a running task.
- To prevent starvation, a queued task rises one level for every 4 hours it waits.

## 6. Expected output

`Output` and `Success` give the owner control over what "done" means. Explicit `Success` criteria are always required criteria. The plan may add criteria but cannot remove or weaken the owner's.

When neither field is present, the report clearly marks its criteria as inferred by the Worker.

## 7. Change detection

The Worker polls Google Calendar (RD-04) using [incremental synchronization](https://developers.google.com/workspace/calendar/api/guides/sync).

1. An initial full sync retrieves events and a sync token.
2. Each later request uses the token and returns only changes, including deletions.
3. All result pages are read before the sync is considered successful.
4. Task changes and the new sync token are committed in the **same transaction**. A crash therefore repeats a sync rather than losing changes.
5. If Google responds `410` because the token is invalid, the Worker performs a new full sync and reconciles it with stored tasks. Absence from a full sync is not treated as cancellation until a direct lookup confirms it.

Google does not allow a sync token to be combined with filters such as `timeMin`, `timeMax`, `q` or `orderBy` ([events.list reference](https://developers.google.com/workspace/calendar/api/v3/reference/events/list)). Time filtering is therefore applied by the Worker during incremental sync.

A change is **material** if it affects the title, description, start time or status. Only material changes create a new revision; for example, a colour change does not cause replanning.

On first connection, events that started before the connection time are not executed.

## 8. Updates and cancellations

| Change | Task has not started an attempt | Task has started an attempt |
|---|---|---|
| Title or description edited | New revision; return to `Detected` | Follow [Lifecycle §7](TASK_LIFECYCLE.md#7-changes-during-execution) |
| Start time moved | New revision; return to `Detected` with the same task identity | Follow Lifecycle §7 |
| Event deleted or cancelled | `Cancelled` | Stop at a safe step, then `Cancelled` |
| Event moved to another calendar | Treated as cancelled | As above |
| Event restored after cancellation | New generation | No automatic re-run |

If the task is already terminal, deleting its event does not delete its history or reports.

Before a task moves from `Queued` to `Running`, the Worker re-reads the event to catch a last-minute change. If the calendar is unreachable, the task may proceed only if the last successful sync was within 15 minutes; otherwise it waits.

## 9. Recurring events

- Each instance is an independent task with its own plan, status and report.
- Incremental sync tracks the series and its exceptions. Instances are obtained from the Calendar API's `events.instances` operation within the look-ahead window (LIM-09), instead of reimplementing recurrence rules locally. The window is extended daily.
- A moved instance keeps its identity because `originalStartTime` does not change.
- Cancelling one instance affects only that task. Cancelling the series cancels all instances that have not reached a terminal status.
- Editing "this and following events" can create a new series with a new ID. Its instances are new tasks, while instances removed from the old series are cancelled.
- If the previous instance is still active when the next becomes due, the next waits in the queue. They do not run concurrently.
- After downtime, only the most recent missed instance is considered for execution; see [Recovery §7](ERROR_RECOVERY.md#7-missed-tasks).

## 10. Time zones

- Instants are stored in UTC, along with the event's original IANA time zone.
- An event's own time zone takes precedence, then the calendar's time zone. The PC's time zone is not used for scheduling.
- A `Deadline` without an offset uses the event's time zone.
- Google calculates recurring instances, including daylight-saving changes. The Worker uses the resulting instants.
- A local `Deadline` that does not exist or occurs twice because of a daylight-saving change is invalid unless it has an offset.
- All-day events have no start time. They become due at 09:00 in the calendar's time zone (proposed default, OQ-07).
