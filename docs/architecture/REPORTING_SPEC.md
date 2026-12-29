# Reporting Specification

Reports let the owner judge an outcome without trusting the Worker's opinion of itself. Statuses are defined in [TASK_LIFECYCLE.md](TASK_LIFECYCLE.md).

## 1. Principles

1. Status, timings, actions and verification results are rendered directly from stored records. A model cannot write or change them.
2. Model-written narrative is allowed only in the summary and is labelled as such.
3. What was **not** done or **not** verified is as prominent as what was.
4. Reports contain no secrets. Sensitive content is referenced, not copied.
5. PostgreSQL is authoritative. Report files can be regenerated from it (RD-10).

## 2. When reports are produced

| Status | Report |
|---|---|
| Completed, Partially completed, Failed | Full report |
| Blocked | Full report on entry; its final outcome produces a separate report |
| Cancelled | Full report if an attempt was started; otherwise a short notice |
| Skipped | Short notice with the rule that caused it |

Reports are saved as Markdown for reading, with a JSON version for processing. File names include the date, task ID, generation and status. A previous report is never overwritten; a regenerated one is saved as a new version.

Reports and daily summaries are part of task history and are kept for **one year**; audit events are kept for **two years** (AD-21). The exact rules are in [Architecture §7](SYSTEM_ARCHITECTURE.md#retention). Deliverables are not deleted when their report expires.

## 3. Common content

Every full report contains:

| Section | Content |
|---|---|
| Header | Title, status, task ID, generation, report time |
| Assignment | Event reference, instruction revision, scheduled time, priority |
| Timing | Actual start, end, active duration, number of execution attempts; late start if applicable |
| Understanding | Interpreted goal and assumptions |
| Criteria | Each success criterion, whether owner-specified or inferred, its result and verification method |
| Deliverables | Path or link, size and content hash |
| Actions | Side-effecting actions and outcomes, with uncertain ones highlighted |
| Problems | Errors, fallbacks, denied actions, and retries counted separately from total operation attempts |
| Usage | Models used, tokens and estimated cost |
| Evidence | References described in §5 |

## 4. Status-specific content

### 4.1 Completed

- Every required criterion, shown as passed with its evidence.
- Optional criteria that did not pass, if any.
- A clear note if any required criterion was model-assessed.

### 4.2 Partially completed

- A two-part list: **verified results** and **missing or unverified results**.
- The reason each missing item was not finished.
- Whether existing deliverables are usable alone.
- What a re-run would need to do.

### 4.3 Failed

- The failure point: stage, step and time.
- Error class and sanitized error details.
- Recovery attempts and their results.
- External effects that occurred despite the failure.
- Preserved artifacts, marked unverified.
- The likely cause, labelled **confirmed** or **suspected**.
- A suggested next action.

### 4.4 Blocked

- The exact blocking condition and the rule or service responsible.
- One specific request to the owner, such as an authorization to configure, a field to correct or a question to answer.
- Progress already preserved.
- What will happen if the owner does nothing, and when the block expires.

### Example extract

```markdown
# Partially completed: Compare note-taking applications

| Criterion | Source | Result | Method |
|---|---|---|---|
| Compares three applications | Owner | Passed | Section check |
| Lists all sources | Owner | Passed | Link check, 9 of 9 reachable |
| Covers export formats | Owner | Not passed | Missing for application 3 |

**Not finished:** Export formats for application 3. Its documentation returned
HTTP 503 on all 3 attempts (first attempt plus 2 retries). Evidence: action 14.
```

## 5. Evidence requirements

| Claim | Minimum evidence |
|---|---|
| File created | Path, size, content hash and successful reopening |
| Script ran | Script hash, arguments, exit status and captured output |
| Data analysed | Input hash, row counts or totals, and output reference |
| Research finding | Source URL, access time and supporting excerpt or reference |
| Remote change made | Resource identifier and a fresh read of the remote state |
| Error occurred | Time, operation, attempt number and sanitized error |

- Evidence must come from the system that holds the result, not from the model's description.
- If evidence is unavailable, the report says so. It is never reconstructed from memory or guessed.
- Large output is stored as a local file and referenced.
- Research excerpts are kept short and attributed.

## 6. Redaction

Known credential values and common secret patterns are removed before a report is saved. Redaction is a second layer; the first is keeping secrets out of task data entirely. Report text is escaped when displayed, because it may contain untrusted web or calendar content.

## 7. Daily summary

One summary is generated each day at an owner-configured local time. If the Worker was unavailable, missed summaries are generated after startup.

It contains:

1. Items needing the owner: blocked tasks, uncertain actions, authorization problems.
2. Count and list of tasks by outcome, linked to their reports.
3. Missed and skipped tasks with reasons.
4. Tasks due in the next 24 hours.
5. Known downtime, calendar sync problems, failed or overdue database backups, and pauses.
6. Usage and estimated cost against the limits.

Days without tasks still produce a short summary, which confirms that the Worker was operating.

## 8. Dashboard

The first version stays simple:

| View | Purpose |
|---|---|
| Overview | Health, pause state, last calendar sync, items needing attention |
| Tasks | List filtered by status and date |
| Task detail | Timeline, plan, criteria, actions, artifacts and report |
| Daily summaries | Current and past summaries |
| Memory | View, correct and delete items |

Controls are pause, resume, emergency stop, cancel, resolve block and re-run. Their effects and dashboard security are defined in the [Security Model](../security/SECURITY_MODEL.md#10-owner-controls).

The dashboard and saved files are the only approved reporting channels. The owner must therefore open the dashboard to notice a blocked task; see OQ-13 in [DECISIONS.md](../decisions/DECISIONS.md#4-open-questions).
