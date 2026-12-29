# Task Lifecycle

This document is the canonical source for task statuses, legal transitions, verification rules and execution limits.

## 1. Terms

| Term | Meaning |
|---|---|
| **Occurrence** | One calendar event, or one instance of a recurring event |
| **Task** | One occurrence in one generation; the unit that has a status |
| **Generation** | A counter that increases when an occurrence is legitimately run again |
| **Revision** | An immutable snapshot of the event's material content |
| **Attempt** | One period of leased *task* execution; a task may have several after interruptions. This differs from an *operation attempt*, defined in [Recovery §3](ERROR_RECOVERY.md#3-retry-policy) |
| **Action** | One tool operation recorded in the action ledger |

## 2. Statuses

| Status | Meaning | Terminal |
|---|---|---|
| **Detected** | Event occurrence recorded; not yet checked | No |
| **Validated** | Meets the calendar contract; waiting for planning | No |
| **Planned** | Has an authorized plan and frozen success criteria; waiting until due | No |
| **Queued** | Due and waiting for an execution slot | No |
| **Running** | An executor holds the lease and is performing steps | No |
| **Verifying** | Deliverables are being checked | No |
| **Blocked** | Cannot continue without a change by the owner or an external condition | No |
| **Completed** | Every required success criterion passed verification | Yes |
| **Partially completed** | At least one, but not every, required criterion passed | Yes |
| **Failed** | Execution or planning ended with no required criterion verified | Yes |
| **Skipped** | Deliberately not executed; no attempt was started | Yes |
| **Cancelled** | Stopped because the owner cancelled the task or event | Yes |

Terminal statuses never change (RD-08). A re-run creates a new generation and preserves the earlier record.

## 3. State transitions

```mermaid
stateDiagram-v2
    state "Partially completed" as Partial
    [*] --> Detected
    Detected --> Validated
    Validated --> Planned
    Planned --> Queued
    Queued --> Running
    Running --> Verifying
    Running --> Queued: interrupted or paused
    Queued --> Verifying: resumption no longer allowed
    Verifying --> Running: repairable defect
    Verifying --> Completed
    Verifying --> Partial
    Verifying --> Failed
    Validated --> Failed
    Running --> Failed
    Blocked --> Detected: resolved before work began
    Blocked --> Queued: resolved after work began
    Blocked --> Verifying: expired after work began
    Blocked --> Skipped: expired before work began
    Completed --> [*]
    Partial --> [*]
    Failed --> [*]
    Skipped --> [*]
    Cancelled --> [*]
```

For legibility, the diagram omits the repeated transitions into `Blocked`, `Skipped` and `Cancelled`, and returns to `Detected` after an event update. The table below is complete; **any transition not listed is illegal** and must be rejected and audited.

| From | To | Condition |
|---|---|---|
| — | Detected | New occurrence, or a new generation |
| Detected | Validated | Contract checks pass |
| Detected | Blocked | Correctable contract problem, such as an invalid field |
| Detected | Skipped | Missed-task or deadline rule excludes it |
| Detected | Cancelled | Event cancelled, or owner cancels |
| Validated | Planned | Plan is valid and authorized |
| Validated | Blocked | Policy denies a necessary action, or instructions are too ambiguous to act on safely |
| Validated | Failed | Planning retries (LIM-16) or resumptions (LIM-12) exhausted |
| Validated | Skipped | Missed-task or deadline rule excludes it |
| Validated | Cancelled | Event cancelled, or owner cancels |
| Validated | Detected | Material event update |
| Planned | Queued | Start time reached |
| Planned | Blocked | Authorization no longer valid |
| Planned | Skipped | Missed-task or deadline rule excludes it |
| Planned | Cancelled | Event cancelled, or owner cancels |
| Planned | Detected | Material event update |
| Queued | Running | Lease acquired |
| Queued | Blocked | Authorization no longer valid |
| Queued | Skipped | Missed-task or deadline rule excludes it, and no attempt was started |
| Queued | Verifying | Deadline passed or LIM-12 reached after an earlier attempt |
| Queued | Cancelled | Event cancelled, or owner cancels |
| Queued | Detected | Material event update, and no attempt was started |
| Running | Verifying | Steps finished, or execution must end but deliverables may exist |
| Running | Queued | Interrupted or paused, with resumption allowed |
| Running | Blocked | Authorization, input or reconciliation is needed |
| Running | Failed | Unrecoverable error and no deliverable exists |
| Running | Cancelled | Cancellation reached a safe step |
| Verifying | Completed | All required criteria pass |
| Verifying | Partially completed | Some required criteria pass and repair is exhausted or impossible |
| Verifying | Failed | No required criterion passes and repair is exhausted or impossible |
| Verifying | Running | A defect is repairable within limits |
| Verifying | Blocked | Verification needs unavailable access or an uncertain action needs the owner |
| Verifying | Cancelled | Owner cancels, or event cancelled |
| Blocked | Detected | Event updated or cause resolved, and no attempt was started |
| Blocked | Queued | Cause resolved after an attempt was started; the pinned revision resumes |
| Blocked | Verifying | Block expires after an attempt was started |
| Blocked | Skipped | Block expires and no attempt was started |
| Blocked | Cancelled | Event cancelled, or owner cancels |

A transition, its reason and its audit event are committed in one database transaction.

## 4. Lifecycle stages

**1. Detection.** The Calendar Gateway finds a change. Task Intake creates or updates the task using its stable identity, so receiving the same change twice has no additional effect.

**2. Validation.** Deterministic checks confirm the author, required fields, field values, size and timing. No model is called. The [Calendar Contract](CALENDAR_CONTRACT.md) defines the checks.

**3. Planning.** Shortly before the start time (LIM-14), the Agent Orchestrator interprets the instructions and produces:

- The understood goal and any assumptions.
- Ordered steps with the capabilities each requires.
- Expected deliverables.
- Success criteria, each marked required or optional, with a verification method.

The plan must pass schema validation, limit checks and policy checks. Capabilities and criteria are then frozen. Minor ambiguity is recorded as an assumption; ambiguity that could cause a materially wrong result blocks the task.

Planning late avoids spending on tasks that are later edited or cancelled.

**4. Queueing.** Due tasks are ordered by priority, then start time. The [Calendar Contract](CALENDAR_CONTRACT.md#5-priority) defines priority and ageing. A running task is not pre-empted.

**5. Execution.** The Task Coordinator grants a lease. Each step proposes actions that pass through the Policy Engine and action ledger. Results are committed after each step. The model may adjust its steps, but cannot add capabilities or weaken criteria.

**6. Verification.** The Verifier checks deliverables using the rules in §6.

**7. Reporting.** The final status is committed, then the [report](REPORTING_SPEC.md) is generated.

## 5. Interruptions

There is no separate "Interrupted" status. Interruption is a property of an attempt, detected when its lease expires or the Worker restarts.

| Status when interrupted | Handling |
|---|---|
| Detected, Validated, Planned, Queued | Re-evaluate from the durable record; no external work was in progress |
| Running | Close the attempt as interrupted, reconcile uncertain actions, then move to `Queued`, `Blocked`, `Verifying` or `Failed` |
| Verifying | Remain in `Verifying` and repeat verification, which must be free of side effects |
| Blocked | Remain `Blocked` |
| Terminal | Regenerate the report if it is missing |

A resumed task continues from its last committed step. After LIM-12 is reached, the task goes to `Verifying` so that any partial results are assessed rather than discarded.

## 6. Verification rules

1. The Verifier evaluates the actual deliverable: it reopens the file, re-reads the remote resource or inspects the recorded output.
2. A model or tool saying "done" is not evidence.
3. Deterministic checks are preferred: existence, format, content hash, row counts, required sections, exit status, remote state.
4. Qualitative criteria may use a separate model review against the frozen criteria. The report labels these as **model-assessed**.
5. A criterion that cannot be checked is **unverified**, which does not count as passed.
6. Every plan needs at least one required criterion.
7. An action with an unresolved uncertain outcome prevents `Completed`.
8. Repair may fix the deliverable but not alter the criteria.

## 7. Changes during execution

| Event | Behaviour |
|---|---|
| Event cancelled | Stop at the next safe step; become `Cancelled`; report effects already performed |
| Event edited after an attempt started | Finish the pinned revision and note the later edit in the report; do not automatically run the new revision (OQ-12) |
| Event edited after a terminal status | If no attempt was ever started, create a new generation; otherwise take no action except recording the change |
| Event edited while `Blocked` | If no attempt was started, return to `Detected` with the new revision; otherwise remain `Blocked` on the pinned revision and note the edit |
| Owner requests a re-run | Allowed only for a terminal task. Create a new generation from the current event content, and give its planner the earlier action ledger so effects already performed are not repeated unknowingly |
| Owner pauses | Stop at the next safe step; return to `Queued` |

A **safe step** is a point where no action is in flight and progress has been committed.

## 8. Execution limits

These are conservative initial values approved under AD-20, to be measured in M7. Two are still open: LIM-05 (OQ-05) and LIM-07 (OQ-07). All are owner-configurable. Task content may request a lower limit but can never raise one.

| ID | Limit | Initial value |
|---|---|---|
| LIM-01 | Tasks running concurrently | 1 |
| LIM-02 | Task execution timeout: active runtime per task, across attempts | 60 minutes |
| LIM-03 | Steps per plan | 25 |
| LIM-04 | Tool actions per task | 100 |
| LIM-05 | Model spending per task and per day | No default; the owner must set both before M4 is accepted |
| LIM-06 | Verification repair rounds | 2 |
| LIM-07 | Catch-up window for missed tasks | 24 hours, proposed |
| LIM-08 | Time in `Blocked` before expiry | 7 days |
| LIM-09 | Occurrence look-ahead | 14 days |
| LIM-10 | Calendar poll interval | 60 seconds |
| LIM-11 | Lease duration and renewal interval | 120 seconds, renewed every 30 seconds |
| LIM-12 | Automatic resumptions per task after an interruption or service outage | 3, so at most 4 attempts from these causes |
| LIM-13 | Instruction length after normalization | 8,000 characters |
| LIM-14 | Planning lead time | 15 minutes |
| LIM-15 | Lateness before a task counts as missed | 10 minutes |
| LIM-16 | Automatic retries per operation, after its first attempt | 3, so at most 4 operation attempts |

Reaching LIM-02 to LIM-05 ends execution and moves the task to `Verifying` if deliverables may exist, otherwise to `Failed`. A plan that exceeds a limit before execution begins is rejected and replanned. Pauses and owner-resolved blocks do not count towards LIM-12. [Recovery §3](ERROR_RECOVERY.md#3-retry-policy) defines how LIM-06, LIM-12 and LIM-16 differ.
