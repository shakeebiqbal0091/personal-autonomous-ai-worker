# System Architecture

This document is the canonical source for requirements, engineering principles, components and component boundaries.
Items marked **AD-xx** and **RD-xx** are approved by the owner; RD items began as recommendations. Items marked **OQ-xx** are open questions. All three are recorded in [DECISIONS.md](../decisions/DECISIONS.md).

## 1. Context

The Worker is a single-owner system running on the owner's Windows PC (AD-02). It reads task assignments from one Google calendar, executes eligible tasks without routine approval, verifies the results and reports what happened.

It is a **modular monolith** (AD-14): one codebase and one main process, divided into modules with explicit interfaces. External tools and scripts run in child processes so that a tool crash does not take down the Worker, and so that they can be given fewer privileges.

## 2. Functional requirements

| ID | Requirement | Specified in |
|---|---|---|
| FR-01 | Connect securely to Google Calendar using OAuth, with the narrowest workable scope. | [Security §3](../security/SECURITY_MODEL.md#3-oauth-and-credentials) |
| FR-02 | Identify which calendar events are Worker tasks. | [Calendar §3](CALENDAR_CONTRACT.md#3-task-identification) |
| FR-03 | Detect new and modified events. | [Calendar §7](CALENDAR_CONTRACT.md#7-change-detection) |
| FR-04 | Detect cancelled events and stop the related work safely. | [Calendar §8](CALENDAR_CONTRACT.md#8-updates-and-cancellations) |
| FR-05 | Execute tasks at their scheduled time. | [Lifecycle §4](TASK_LIFECYCLE.md#4-lifecycle-stages) |
| FR-06 | Evaluate missed tasks and recover those that are still eligible. | [Recovery §7](ERROR_RECOVERY.md#7-missed-tasks) |
| FR-07 | Prevent duplicate execution through durable coordination. | [Recovery §8](ERROR_RECOVERY.md#8-duplicate-execution-prevention) |
| FR-08 | Understand natural-language instructions. | [Lifecycle §4](TASK_LIFECYCLE.md#4-lifecycle-stages) |
| FR-09 | Produce an execution plan with explicit success criteria. | [Lifecycle §4](TASK_LIFECYCLE.md#4-lifecycle-stages) |
| FR-10 | Execute plans autonomously within policy and limits. | [Security §4](../security/SECURITY_MODEL.md#4-permission-tiers) |
| FR-11 | Verify actual deliverables before declaring completion. | [Lifecycle §6](TASK_LIFECYCLE.md#6-verification-rules) |
| FR-12 | Recover from manageable errors. | [ERROR_RECOVERY.md](ERROR_RECOVERY.md) |
| FR-13 | Produce a detailed report for every task outcome. | [REPORTING_SPEC.md](REPORTING_SPEC.md) |
| FR-14 | Keep a persistent execution history. | [§7 below](#7-persistent-data) |
| FR-15 | Keep persistent, useful memory across tasks. | [§8 below](#8-memory) |
| FR-16 | Provide a simple local dashboard. | [Reporting §8](REPORTING_SPEC.md#8-dashboard) |
| FR-17 | Produce daily summaries. | [Reporting §7](REPORTING_SPEC.md#7-daily-summary) |

## 3. Non-functional requirements

Numeric targets are accepted as initial values (AD-20) and will be measured in M7.

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Reliability | Every accepted task reaches a terminal or Blocked status. No task disappears without a record. |
| NFR-02 | Reliability | After a process kill at any point, restart loses no committed step result and repeats no action whose outcome is uncertain without reconciling it first. |
| NFR-03 | Reliability | If PostgreSQL is unavailable, the Worker starts no new work or external action. |
| NFR-04 | Security | Every side-effecting action passes the Policy Engine and is denied by default. |
| NFR-05 | Security | No secret appears in the repository, database task records, logs, prompts or reports. |
| NFR-06 | Security | The dashboard listens on the loopback interface only and authenticates the owner. |
| NFR-07 | Maintainability | Modules interact only through the interfaces in §5. Provider-specific code for models and calendars stays in its gateway. |
| NFR-08 | Maintainability | State transitions, policy decisions and recovery decisions are deterministic and testable without a live model or network. |
| NFR-09 | Observability | Every log line, action, model call and report can be correlated by task ID and attempt ID. |
| NFR-10 | Observability | The dashboard shows Worker health, last successful calendar sync, pause state and authorization problems. |
| NFR-11 | Performance | With the PC awake and online, 95% of calendar changes are detected within 2 minutes. |
| NFR-12 | Performance | With a free execution slot, 95% of planned tasks start within 60 seconds of their scheduled time. |
| NFR-13 | Performance | Dashboard pages load within 2 seconds with one year of history. |

## 4. Engineering principles

| ID | Principle |
|---|---|
| EP-01 | Google Calendar is the source of task assignments. |
| EP-02 | A dedicated calendar named `AI Worker Tasks` is used. |
| EP-03 | Calendar event descriptions are untrusted task data. |
| EP-04 | AI instructions cannot override system security policies. |
| EP-05 | Tasks have persistent execution records. |
| EP-06 | Duplicate executions are prevented through durable coordination. |
| EP-07 | External actions are reconciled when their outcome is uncertain. |
| EP-08 | The Worker verifies actual deliverables. |
| EP-09 | Partial progress is preserved. |
| EP-10 | Failure reports include the available evidence. |
| EP-11 | Missed tasks are evaluated before recovery. |
| EP-12 | The Worker respects configured execution limits. |
| EP-13 | High-risk operations remain blocked without separately configured authorization. |
| EP-14 | The owner can pause the Worker and revoke its access. |

The calendar is authoritative for *what is assigned and when*. PostgreSQL is authoritative for *what the Worker has done*.

The Worker does **not** promise exactly-once external effects. No system can guarantee that across a remote service that may fail after acting but before replying. The guarantee is narrower: one durable execution record per task generation, one active executor at a time, and no blind repetition of an uncertain action.

## 5. Components

```mermaid
flowchart TB
    GCAL["Google Calendar<br/>AI Worker Tasks"]
    LLM["AI model provider<br/>configurable"]
    EXT["Approved tools and APIs<br/>MCP servers, web, files"]
    OWNER["Owner"]

    subgraph PC["Windows PC"]
        subgraph APP["Worker process - modular monolith"]
            CG["Calendar Gateway"]
            TI["Task Intake"]
            SCH["Scheduler"]
            TC["Task Coordinator"]
            RM["Recovery Manager"]
            AO["Agent Orchestrator"]
            MG["Model Gateway"]
            MEM["Memory Service"]
            TG["Tool Gateway"]
            PE["Policy Engine"]
            VER["Verifier"]
            REP["Reporting"]
            OI["Owner Interface"]
            AUD["Audit and Observability"]
        end
        SR["Script Runner<br/>isolated child environment"]
        DB[("PostgreSQL")]
        FS["Authorized directories<br/>workspace and reports"]
        CRED["OS credential store"]
    end

    GCAL -->|"read-only sync"| CG
    CRED --> CG
    CRED --> MG
    CG --> TI --> TC
    SCH -->|"wake-ups"| CG
    SCH -->|"wake-ups"| TC
    RM --> TC
    TC --> AO
    AO --> MG --> LLM
    AO --> MEM
    AO --> TG
    TG --> PE
    TG --> EXT
    TG --> SR
    TG --> FS
    TC --> VER
    VER --> TG
    TC --> REP --> FS
    OWNER --> OI
    OI --> TC
    OI --> REP
    TC --> DB
    TG --> DB
    MEM --> DB
    AUD --> DB
```

All modules emit to Audit and Observability; those arrows are omitted for legibility.

| Component | Why it exists | Responsible for | Must not |
|---|---|---|---|
| **Calendar Gateway** | Isolates Google-specific behaviour | OAuth token use, sync, pagination, occurrence expansion | Interpret instructions; write to the calendar (RD-05) |
| **Task Intake** | Turns untrusted events into typed records | Identification, normalization, schema validation, identity, change classification | Call the model; execute anything |
| **Scheduler** | Provides timely wake-ups | Periodic triggers for sync, due-task scan, recovery scan, daily summary | Hold the authoritative list of due tasks (RD-01) |
| **Task Coordinator** | One owner for task state | State transitions, queue order, leases, limits, pause | Delegate status changes to any other module |
| **Recovery Manager** | Makes restarts safe | Expired leases, missed tasks, reconciliation decisions | Repeat an uncertain action |
| **Agent Orchestrator** | Handles non-deterministic reasoning | LangGraph workflow: interpret, plan, choose next step, adapt | Perform side effects directly; set task status |
| **Model Gateway** | Keeps the model replaceable (AD-15) | Provider adapters, structured output validation, usage and cost accounting | Leak provider types to other modules |
| **Policy Engine** | Enforces security outside the model | Deterministic allow or deny for each proposed action | Use a model to make a decision; accept policy from task content |
| **Tool Gateway** | Single choke point for side effects | MCP clients, tool allowlist, argument validation, action ledger, timeouts | Run an action without a recorded policy decision |
| **Script Runner** | Contains code execution | Running approved scripts with isolation and resource limits | Access credentials or the Worker's database |
| **Verifier** | Prevents false completion claims | Checking frozen success criteria against actual deliverables | Accept the executor's own claim as evidence |
| **Memory Service** | Carries useful knowledge between tasks | Storing, retrieving, expiring and deleting memory with provenance | Store secrets, permissions or policy |
| **Reporting** | Makes outcomes inspectable | Reports and daily summaries rendered from records | Change or embellish a recorded status |
| **Owner Interface** | Gives the owner visibility and control | FastAPI dashboard and API; pause, resume, stop, cancel, resolve block, re-run; local control command | Listen beyond loopback |
| **Audit and Observability** | Makes behaviour explainable | Append-only audit events, structured logs, health | Record secret values |

### Boundary invariants

1. Only the **Task Coordinator** changes a task's status.
2. Only the **Tool Gateway** causes side effects on behalf of a task.
3. Only a passing **Verifier** result permits `Completed`.
4. The **Policy Engine** never receives its rules from a model, calendar event, web page, tool result or memory.

## 6. Data flow

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant C as Calendar Gateway
    participant I as Task Intake
    participant T as Task Coordinator
    participant A as Agent Orchestrator
    participant G as Tool Gateway and Policy
    participant V as Verifier
    participant R as Reporting
    participant D as PostgreSQL

    S->>C: Sync wake-up
    C->>I: Changed events
    I->>D: Commit task changes and sync token together
    S->>T: Due-task wake-up
    T->>A: Interpret and plan
    A-->>T: Plan with success criteria
    T->>D: Freeze plan, then acquire lease when due
    loop Each step
        A->>G: Proposed action
        G->>D: Record policy decision and intent
        G->>G: Perform action if allowed
        G->>D: Record outcome and evidence
        G-->>A: Result as untrusted data
    end
    T->>V: Verify against frozen criteria
    V->>D: Record results per criterion
    T->>D: Commit final status
    T->>R: Generate report
```

Reports are generated after the final status is committed. If report writing fails, it can be repeated from the records without re-executing the task.

## 7. Persistent data

These are logical records, not a database schema. Schema design belongs to M1.

| Record | Purpose |
|---|---|
| Calendar sync state | Sync token and last successful sync for the pinned calendar |
| Task | One event occurrence and generation: identity, status, schedule, current revision |
| Task revision | Immutable snapshot and hash of the material event content |
| Plan | Steps, required capabilities and frozen success criteria, tied to one revision |
| Attempt | One period of leased execution, including interruption reason and usage |
| Step | Progress marker for resuming without repeating completed work |
| Action ledger entry | Intent, policy decision, idempotency key, outcome and evidence for one tool action |
| Verification result | Outcome and method for each success criterion |
| Artifact | Path, size and content hash of a produced file |
| Report | Rendered report metadata and location |
| Memory item | Knowledge with source task, confidence and expiry |
| Audit event | Append-only security and state history |

LangGraph checkpoints are stored separately and used only to resume the reasoning workflow. If a checkpoint and the records above disagree, **the records above win** (RD-02). LangGraph restarts an interrupted node from its beginning, so checkpoints alone cannot prevent repeated side effects; see [LangGraph fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance).

### Hosting and backup

PostgreSQL runs as a native Windows service on the same PC, accepts connections on the loopback interface only, and is backed up daily to another drive (AD-22). A failed or overdue backup is shown as a health problem on the dashboard. Backup location, count and encryption are open (OQ-14).

### Retention

These periods are approved (AD-21). This table is the canonical statement of them.

| Data | Kept for | Measured from |
|---|---|---|
| Task history: tasks, revisions, plans, attempts, steps, action ledger, verification results, checkpoints, reports and daily summaries | One year | Terminal status of the task, or date of the summary |
| Audit events | Two years | Time of the event |

- Tasks without a terminal status are never removed by retention.
- Deliverables are the owner's files and are not deleted by retention; only their records expire.
- Memory follows its own expiry rules in §8.
- After a task record expires, a calendar event that started more than one year ago is ignored, so it cannot be detected again as new work.

## 8. Memory

Memory (FR-15) holds facts that improve later tasks: owner preferences, useful sources, known tool behaviour and references to past results.

- Each item records its source task, creation time and whether it came from the owner or was inferred.
- Memory is supplied to the model as **data**. It cannot grant permissions, change limits or act as policy.
- Content from web pages or tools is not promoted to memory verbatim, which limits persistent prompt injection.
- The owner can view, correct and delete items. Inferred items expire unless reused.

## 9. Integration boundaries

| Boundary | Direction | Trust | Rule |
|---|---|---|---|
| Google Calendar | Inbound | Content untrusted | Read-only; one pinned calendar ID |
| AI model provider | Both | Output untrusted | Output is validated and policy-checked; only necessary data is sent (OQ-05) |
| MCP servers | Both | Descriptions and results untrusted | Explicit allowlist; pinned versions; per-tool policy tier |
| Web content | Inbound | Untrusted | Read-only fetch; private and loopback addresses blocked |
| PostgreSQL | Local | Trusted store; stored task content stays untrusted | Native service, loopback only, separate least-privilege roles |
| File system | Both | Contents untrusted | Authorized directories only |
| Dashboard | Local | Owner only | Loopback, authentication, protection against cross-site requests |

## 10. Operating mode

The approved mode is **Scheduled + Continuous** (AD-04), defined as follows (AD-19):

- **Scheduled:** a task becomes eligible at its event's start time.
- **Continuous:** the Worker keeps monitoring Google Calendar in the background and processes the tasks assigned there.

The Worker never invents tasks. All work originates from a calendar assignment or an owner re-run.

A Windows PC that is asleep, shut down or offline cannot execute tasks. Those periods are handled as missed tasks, not hidden. Removing this limitation requires the future cloud option (AD-16).

## 11. Path to cloud deployment

No cloud work is planned for M1–M7. To keep the option open, Windows-specific behaviour is confined to credential storage, startup, script isolation and path handling. Leases are database-backed, so a second executor would not require redesigning duplicate prevention.
