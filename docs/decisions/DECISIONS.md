# Decisions

| Prefix | Meaning | Status |
|---|---|---|
| **AD** | Approved decision | Approved by the owner: AD-01 to AD-18 in the M0 brief, AD-19 to AD-22 in the M0 review |
| **RD** | Decision that began as a recommendation | RD-01 to RD-12 approved by the owner with the M0 sign-off on 2026-12-29 |
| **OQ** | Question for the owner | Open in §4, or resolved in §5 |

IDs are permanent. A changed decision is marked superseded and linked to its replacement.

## 1. Approved decisions

| ID | Decision | Rationale | Important trade-off |
|---|---|---|---|
| AD-01 | Google Calendar is the calendar provider | Familiar interface for assigning timed work | Depends on Google availability and OAuth rules |
| AD-02 | Initial runtime and deployment: local Windows PC | Direct access to local files; no hosting cost | No execution while the PC is off, asleep or offline |
| AD-03 | Simple local dashboard and saved reports | Private and easy to inspect | No notification away from the PC |
| AD-04 | Scheduled + Continuous operation | Timed tasks with ongoing monitoring | Needs reliable background operation |
| AD-05 | Python | Strong AI and automation ecosystem | Windows-specific asynchronous limitations |
| AD-06 | uv | Fast, locked, reproducible environments | Newer tool |
| AD-07 | LangGraph for AI orchestration | Explicit, resumable reasoning workflow | Side effects still need separate protection |
| AD-08 | FastAPI backend | Typed, lightweight local API | Security must be added deliberately |
| AD-09 | PostgreSQL | Transactions, locking and cloud portability | More operational work than SQLite |
| AD-10 | APScheduler for initial scheduling, subject to review | Simple in-process scheduling | Review completed: see RD-01 |
| AD-11 | Pydantic validation | Consistent checks at trust boundaries | Does not judge intent |
| AD-12 | Pytest | Standard Python testing | Model behaviour needs evaluations too |
| AD-13 | MCP for tool integration | Standard, reusable tool interface | Servers add supply-chain and injection risk |
| AD-14 | Modular monolith; microservices need documented justification | Fits one owner and one machine | Module boundaries rely on discipline and tests |
| AD-15 | AI model is configurable | Avoids permanent provider lock-in | Requires an abstraction and re-evaluation per model |
| AD-16 | Always-on cloud deployment is a future possibility | Would remove PC availability limits | Out of scope for M1–M7 |
| AD-17 | Dedicated `AI Worker Tasks` calendar | Clear separation from personal events | Owner must maintain another calendar |
| AD-18 | Routine tasks run without approval, within defined security boundaries | Autonomy is the purpose of the product | Policy and verification must be dependable |
| AD-19 | "Continuous" means ongoing Google Calendar monitoring and processing of assigned tasks; the Worker never invents tasks | Keeps the calendar as the only source of assignments | The Worker is idle when nothing is assigned |
| AD-20 | Conservative initial limits, measured in M7: one concurrent task, at most three automatic retries, a configurable task execution timeout, preserved partial progress, and no blind retry of an uncertain external action | Limits cost and harm while real behaviour is still unknown | Some recoverable tasks may stop early |
| AD-21 | Keep task history for one year and audit events for two years | Bounded storage with a longer accountability record | Older task details are lost |
| AD-22 | Run PostgreSQL natively on Windows with loopback-only access and daily backups to another drive | No container layer; survives failure of the main drive | Up to a day of records can be lost; the drive must be available |

No approved decision was found to be incorrect. APScheduler and Python on Windows need the constraints in RD-01 and RD-03.

## 2. Approved recommendations

The IDs keep their RD prefix because IDs are permanent.

| ID | Decision | Rationale | Trade-off |
|---|---|---|---|
| RD-01 | Use stable APScheduler 3.x only for in-memory wake-ups; PostgreSQL decides what is due | Version 4 is pre-release; avoids two schedules | The Worker implements its own due-task query |
| RD-02 | Application records override LangGraph checkpoints | Interrupted nodes restart, so checkpoints cannot prove what happened externally | Some state is recorded twice |
| RD-03 | Synchronous PostgreSQL access from threads; keep the default Windows event loop | Supports PostgreSQL and subprocesses together | Thread pool must be managed; needs early validation |
| RD-04 | Poll with sync tokens instead of push notifications | Push requires a public HTTPS endpoint | Changes are noticed after a short delay |
| RD-05 | Read-only calendar access; no status written to events | Limits the effect of a compromised token | Results are not visible in the calendar |
| RD-06 | Identify the calendar by ID, selected at setup | Names can change or be duplicated | One extra setup step |
| RD-07 | Durable action ledger with reconciliation | Makes uncertain external outcomes visible and recoverable | Each tool needs a declared recovery type |
| RD-08 | Terminal statuses are immutable; re-runs create a new generation | Preserves history and prevents accidental repetition | More than one record per event |
| RD-09 | "Approved script" means registered by content hash; generated scripts are disabled until OQ-04 is resolved | Generated code can be influenced by injected content | Reduces early data-analysis flexibility |
| RD-10 | PostgreSQL holds the authoritative report data; Markdown and JSON files are generated copies | Files can be regenerated without re-running tasks | Manual edits to files are not reflected in history |
| RD-11 | Store secrets in Windows Credential Manager | Uses OS protection instead of plain files | Tied to one Windows account; no protection from malware in that account |
| RD-12 | Adopt the M1–M7 content in [ROADMAP.md](../milestones/ROADMAP.md) | The brief named the milestones but not their content | Safety foundations come before visible AI features |

## 3. M0 sign-off and interpretations

**The owner signed off M0 on 2026-12-29.** The sign-off covers the ten M0 documents, RD-01 to RD-12 and the interpretations below. It does **not** authorize M1 or resolve any question in §4.

- The brief states both "M0 approved by project owner" and "Do not declare M0 approved". This was read as approval to begin, with sign-off to follow separately.
- AD-20 sets a maximum of three automatic retries "with precise definitions". The definitions are in [Error Recovery §3](../architecture/ERROR_RECOVERY.md#3-retry-policy): the maximum applies separately to each operation (LIM-16) and to automatic resumptions of a task (LIM-12). It is not one combined total per task.
- After a failed service recovers, model calls and read-only operations receive a new retry count, at most three times per task (LIM-12). Writes never do.
- Scheduled calendar polls and database reconnection probes are not retries.
- AD-20 also accepts the initial performance targets, NFR-11 to NFR-13, for measurement in M7.

## 4. Open questions

| ID | Question | Recommendation | Needed by |
|---|---|---|---|
| OQ-01 | Which Google account type and OAuth publishing status will be used? External apps in Testing lose authorization after seven days. | Move the app out of Testing after confirming Google's current rules for personal, unverified apps; obtain a new token afterwards | M2 |
| OQ-02 | Is a token that can read all calendars owned by the account acceptable? | Use a dedicated Google account that owns only the task calendar and shares it with the owner; confirm that the allowlist then includes the owner's account | M2 |
| OQ-03 | Should the Worker start at logon or as a Windows service, under which Windows account, and may it keep the PC awake? | Start at logon initially, under a dedicated standard account if practical; accept missed-task handling before sign-in | M3 |
| OQ-04 | May the Worker run scripts it generates, and in what isolation? | Only after a successful isolation prototype; evaluate Windows Sandbox first, then Hyper-V | M5 |
| OQ-05 | Which model provider, what data may be sent to it, and what are the task and daily spending limits? | Choose from an evaluation in M4; exclude sensitive files by default | M4 |
| OQ-07 | Are the missed-task and all-day defaults suitable: run within 24 hours, 09:00 for all-day events? | Accept, then adjust from experience | M3 |
| OQ-09 | Which directories may the Worker read and write? (The retention part is resolved by AD-21.) | One dedicated root directory | M5 |
| OQ-10 | Should Blocked-tier operations ever be possible, and how would they be authorized? | Keep them unavailable through M7; design separately if required | After M7 |
| OQ-12 | If an event is edited while its task runs, should the Worker finish the old version or stop and restart? | Finish the old version and report the edit; the owner may re-run | M3 |
| OQ-13 | Is it acceptable that blocked tasks are visible only in the dashboard and reports? | Yes initially; consider a local Windows notification later | M6 |
| OQ-14 | Which drive receives the daily PostgreSQL backups, how long are backups kept, and must they be encrypted? Backups can hold records older than the AD-21 periods. | Keep 30 daily backups on an encrypted drive that is normally connected | M1 |

Only **OQ-14** affects M1. It was raised while recording AD-21 and AD-22.

## 5. Resolved questions

| ID | Question | Resolved by |
|---|---|---|
| OQ-06 | Meaning of "Continuous" | AD-19 |
| OQ-08 | Initial limits, retry values and performance targets | AD-20 |
| OQ-09, in part | Retention periods; authorized directories remain **open** in §4 | AD-21 |
| OQ-11 | PostgreSQL hosting and backup | AD-22 |

## 6. Decisions reserved for the owner

- Permission to start each milestone from M1, and its sign-off.
- Replacing any approved decision.
- Introducing microservices or cloud deployment.
- Granting any Restricted operation or enabling any Blocked operation.
- Requesting calendar write access or another Google scope.
- Adding a model provider or MCP server that receives owner data.
- Increasing spending limits.
