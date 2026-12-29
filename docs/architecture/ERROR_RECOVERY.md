# Error Recovery

This document is the canonical source for retry, recovery, missed-task and duplicate-prevention rules. Statuses and `LIM-xx` limits are defined in [TASK_LIFECYCLE.md](TASK_LIFECYCLE.md).

## 1. Principles

1. Record intent before acting and record the outcome afterwards.
2. Decide from durable records, not from memory or model recollection.
3. Retry only when the failure is temporary **and** repetition is safe.
4. Reconcile uncertain outcomes before doing anything else.
5. Preserve partial progress and report it honestly.

## 2. Error classes

| Class | Examples | Response |
|---|---|---|
| **Transient** | Timeout before sending, connection refused, HTTP 429 or 5xx on a read | Retry with backoff |
| **Uncertain** | Connection lost or process crash after an action may have been sent | Reconcile; never blindly retry |
| **Correctable** | Invalid model output, failed verification, wrong tool arguments | Limited repair |
| **Needs owner** | Policy denial, expired authorization, ambiguous task | `Blocked` |
| **Permanent** | Resource does not exist, unsupported request | Use an alternative within the plan, or finish with an honest failure |

## 3. Retry policy

The approved maximum is **three automatic retries** (AD-20). The first try is not a retry.

| Term | Meaning | Maximum |
|---|---|---|
| **Operation attempt** | One try of a single operation, such as one model call or tool call | 4: the first attempt plus 3 retries |
| **Retry** | An automatic repeat of the same operation after its first attempt | 3 per operation (LIM-16) |
| **Resumption** | An automatic restart of a task's planning or execution after an interruption or service outage | 3 per task (LIM-12) |
| **Repair round** | New work to correct a deliverable that failed verification | 2 per task (LIM-06) |

Counting rules:

- Counts are stored durably. A restart, resumption or replanning does not reset the retry count of the same operation.
- One exception applies to model calls and read-only operations: when a resumption follows the confirmed recovery of a failed service, calls to that service count as new operations. LIM-12 bounds how often this can happen. Writes never receive a new count.
- Automatic retries inside client libraries and tools are disabled or counted, so that retries do not multiply.
- Retries use exponential backoff with random jitter, honour `Retry-After`, and count towards the task's limits.
- An owner re-run is not automatic and starts a new generation.
- Scheduled calendar polls and database reconnection probes are not retries: they repeat no task work or external action.

The table sets the limit for each operation. None may exceed LIM-16.

| Operation | Maximum retries | Total attempts | Backoff | When exhausted |
|---|---|---|---|---|
| Calendar sync, per scheduled poll | 3 | 4 | 5 seconds, up to 60 seconds | Show degraded health; wait for a later poll, at intervals increasing to 5 minutes |
| Model call, transient error | 3 | 4 | 2 seconds, up to 60 seconds | See §5 |
| Model output fails validation | 2 | 3 | None; include the validation error | Treat as a planning or step failure |
| Read-only tool call | 2 | 3 | 2 seconds, up to 30 seconds | Step fails; replan within frozen capabilities |
| Idempotent write | 2 | 3 | 2 seconds, up to 30 seconds | Reconcile, then fail the step |
| Non-idempotent write | 0; 1 only if reconciliation proves the action did not happen | 1; at most 2 | None | `Blocked` if the outcome is unknown; otherwise fail the step |
| Database operation | 3 | 4 | 1 second, up to 30 seconds | Stop work; probe for reconnection and start nothing until it succeeds |

**An uncertain write is always reconciled before any retry**, including an idempotent one.

Authentication and permission errors are not retried, except once after a token refresh. After repeated failures of the same service, a circuit breaker pauses calls to it and probes periodically.

## 4. Internet and API failures

- **Offline before a task starts:** tasks needing the network stay `Queued`. When connectivity returns, the missed-task rules apply.
- **Offline during a task:** retry within policy. If exhausted, commit progress, end the attempt and return the task to `Queued`, until LIM-12 or the deadline is reached.
- **Google Calendar unavailable:** tasks already stored may run, subject to the freshness rule in [Calendar Contract §8](CALENDAR_CONTRACT.md#8-updates-and-cancellations).
- **Google authorization revoked or expired:** stop sync and request reconnection. No new task starts once the freshness rule fails.
- **Rate limits:** honour the service's delay instead of consuming all retries quickly.

## 5. AI model failures

| Failure | Handling |
|---|---|
| Provider outage | Retry within §3; if a fallback model is configured, the last permitted retry uses it. During planning, the task then waits in `Validated` until the service recovers; each new start counts towards LIM-12, and the missed-task rules still apply. During execution, follow the offline rule in §4. |
| Invalid structured output | Retry with the validation error as set out in §3, then fail that step |
| Refusal | Do not try to circumvent it; mark the step failed and report the reason |
| Context too large | Summarize recorded results and continue; originals remain stored |
| No progress or repeated identical actions | Stop the loop and move to `Verifying` or `Failed` |
| Spending limit reached | Stop; assess partial results |

A fallback model must meet the same capability profile and is named in the report.

## 6. Worker crashes and Windows restarts

On every start, before accepting work:

1. Acquire the single-instance lock in PostgreSQL. If another Worker holds it, exit.
2. Read the pause state.
3. Find attempts whose lease has expired and mark them interrupted.
4. Stop leftover child processes belonging to those attempts.
5. Reconcile every action recorded as started without an outcome.
6. Move each task according to [Lifecycle §5](TASK_LIFECYCLE.md#5-interruptions).
7. Synchronize the calendar, so that cancellations during downtime are honoured **before** execution resumes.
8. Evaluate missed tasks.
9. Regenerate missing reports.
10. Begin normal scheduling.

```mermaid
flowchart TD
    A["Interrupted attempt"] --> B{"Any action with an<br/>unknown outcome?"}
    B -->|No| F
    B -->|Yes| C["Query the target system<br/>or inspect the file"]
    C --> D{"Outcome determined?"}
    D -->|"It happened"| E["Record success and evidence;<br/>do not repeat"]
    D -->|"It did not happen"| G["Mark as safe to retry"]
    D -->|"Still unknown"| H["Blocked: owner decides"]
    E --> F{"Resumption permitted?"}
    G --> F
    F -->|Yes| I["Queued: resume from<br/>last committed step"]
    F -->|"No, deliverables may exist"| J["Verifying"]
    F -->|"No, nothing produced"| K["Failed"]
```

**Sleep and hibernation** are treated like a crash if the lease expired. An executor that wakes with an expired lease must stop; it cannot simply continue.

**Automatic startup** after a Windows restart depends on the startup choice (OQ-03). A task that starts at logon does not run while the PC waits at the sign-in screen, and Windows Update may restart the PC unattended.

**PostgreSQL recovery:** backups are made daily to another drive (AD-22), so a restore can lose up to a day of records, or more if backups were failing. Lost records may include completed actions. After any restore, the Worker starts paused, and all tasks after the backup time require owner review.

## 7. Missed tasks

A task is missed when it is more than LIM-15 late because the Worker could not start it: the PC was off, the Worker was paused or a required service was unavailable. Waiting behind another task in the queue does not count.

Missed tasks are evaluated in this order; the first matching rule applies:

| # | Condition | Result |
|---|---|---|
| 1 | The event is now cancelled | `Cancelled` |
| 2 | An attempt was already started | Follow the interruption rules, not the missed-task rules |
| 3 | The deadline has passed | `Skipped` |
| 4 | `If-missed: skip` is set | `Skipped` |
| 5 | A later instance of the same series is already due | `Skipped`; the later instance represents the series |
| 6 | Lateness exceeds LIM-07 | `Skipped` |
| 7 | Otherwise | Continue normally, marked as a late start |

Recovered tasks pass through normal validation, planning and policy checks. They run one at a time by priority, which prevents a burst after long downtime. Every skipped task appears in the daily summary.

## 8. Duplicate execution prevention

No single mechanism is enough, so several are combined:

| Risk | Control |
|---|---|
| Same event detected repeatedly | Unique task identity in PostgreSQL |
| Two Worker processes running | Single-instance database lock |
| Two executors taking one task | Atomic lease acquisition in a transaction |
| Old executor continuing after losing its lease | Increasing lease number; writes and action intents carrying an old number are rejected |
| Step repeated after a crash | Committed step results and action ledger are checked first |
| External request repeated | Stable idempotency key where the service supports one; otherwise reconciliation |
| Owner edits or moves a finished event | Terminal statuses are final; re-running is explicit |

### Action ledger

```text
Intended -> Started -> Succeeded
                    -> Failed
                    -> Uncertain -> Succeeded | Failed (after reconciliation)
```

1. `Intended`, with arguments hash, policy decision and idempotency key, is committed before the action.
2. `Started` is committed immediately before calling the tool.
3. The outcome and evidence are committed afterwards.
4. A `Started` entry whose attempt has ended is `Uncertain`.

Every tool is registered with one of these recovery types:

| Type | Example | If uncertain |
|---|---|---|
| Read-only | Search, read a file | Repeat |
| Idempotent | Write a file to a task-specific path | Check the result first; if it did not happen, repeat only with the same key or path, within the retry limit. If still unknown, `Blocked` |
| Reconcilable | Create a resource that can be looked up | Look it up; repeat only if it did not happen, otherwise record success. If still unknown, `Blocked` |
| Irreconcilable | Operation with no lookup and no idempotency key | Do not repeat; `Blocked` for the owner |

### Limit of the guarantee

A lease cannot recall a request already sent to an external service, and not every service supports lookup or idempotency keys. The Worker therefore offers **at-most-one active executor and no blind retry**, not exactly-once external effects.

## 9. Partial progress

- Step results and artifacts are committed as each step finishes, not at the end of the task.
- Files are written to a temporary name in the same directory and then renamed, so a partial write is not mistaken for a finished file.
- Artifacts are recorded with a content hash. On resumption the hash is checked; a missing or altered artifact causes its step to be repeated.
- Partial results are never deleted automatically when a task fails, is blocked or is cancelled.
- A re-run may use earlier artifacts as inputs, but must verify its own deliverables.
