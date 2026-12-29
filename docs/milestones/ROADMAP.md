# Roadmap

The brief requires M0 through M7 but does not define M1–M7. Their content below was proposed during M0 and approved by the owner (RD-12). Every milestone needs explicit owner permission to start and owner sign-off to finish.

## 1. Overview

```mermaid
flowchart LR
    M0["M0<br/>Foundation"] --> M1["M1<br/>Core and persistence"]
    M1 --> M2["M2<br/>Calendar intake"]
    M2 --> M3["M3<br/>Durable scheduling"]
    M3 --> M4["M4<br/>AI planning and policy"]
    M4 --> M5["M5<br/>Execution and verification"]
    M5 --> M6["M6<br/>Reports, dashboard, memory"]
    M6 --> M7["M7<br/>Hardening and release"]
```

The order is deliberate: durable state and duplicate prevention exist before any task runs, and policy enforcement exists before the model can use tools.

| Milestone | Status |
|---|---|
| M0 | **Signed off by the owner on 2026-12-29** |
| M1–M7 | Not started; not authorized |

## 2. Milestones

### M0 — Project Foundation

**Objective:** agree on scope, architecture, security and delivery plan before implementation.
**Dependencies:** none.
**Deliverables:** the [README](../../README.md) and the nine documents it lists.
**Acceptance:** the checklist in §4 and owner sign-off.

### M1 — Core and Persistence

**Objective:** build a tested foundation for durable task state, with no external integrations.
**Dependencies:** M0 sign-off; OQ-14.
**Decisions applied:** AD-19 (continuous operation), AD-20 (limits), AD-21 (retention), AD-22 (PostgreSQL hosting).

**Deliverables**

- Project structure, locked dependencies, tests and secret scanning.
- Compatibility validation for PostgreSQL and subprocesses on Windows (RD-03), completed before dependent work.
- Native PostgreSQL service with loopback-only access and daily backups to another drive.
- Configuration, migrations, core records and retention rules.
- Task state machine, append-only audit events and structured logging.

**Acceptance criteria**

- PostgreSQL access and subprocesses are shown to work together in one Worker process on Windows; otherwise the owner approves an alternative to RD-03.
- PostgreSQL cannot be reached from another device.
- A scheduled backup appears on another drive and restores successfully into a test database.
- Retention removes only task history older than one year and audit events older than two years.
- All legal transitions succeed and all others are rejected, tested against the lifecycle table.
- A status change and its audit event cannot be committed separately.
- The application database role cannot alter existing audit events.
- Secret scanning runs and finds nothing.

### M2 — Calendar Intake

**Objective:** turn calendar events into validated task records without executing them.
**Dependencies:** M1; OQ-01 and OQ-02.
**Requirements:** FR-01, FR-02, FR-03, FR-04.

**Deliverables**

- OAuth connection, credential storage and revocation.
- Full and incremental sync, recurring instances and time-zone handling.
- Event parsing, validation and change classification.

**Acceptance criteria**

- Creating, editing, moving and deleting events, including recurring instances, produces the documented result.
- Repeating a sync or crashing between pages neither loses changes nor creates duplicates.
- An invalid sync token triggers a full sync without false cancellations.
- Events from authors not on the allowlist do not create tasks.
- Tokens exist only in the credential store.
- Authorization survives longer than seven days.

### M3 — Durable Scheduling

**Objective:** run harmless simulated tasks reliably through failures and restarts.
**Dependencies:** M2; OQ-03, OQ-07 and OQ-12.
**Requirements:** FR-05, FR-06, FR-07, FR-14.

**Deliverables**

- Wake-ups, queue, leases, action ledger and startup recovery.
- Missed-task evaluation.
- Pause, resume, emergency stop and a local control command.
- Automatic startup.

**Acceptance criteria**

- Killing the process at each defined failure point loses no committed progress and causes no blind repetition.
- Two simultaneously started Workers never execute the same task.
- An executor with an expired lease cannot commit results.
- Each missed-task rule is tested.
- Pause survives a restart.

### M4 — AI Planning and Policy

**Objective:** produce safe, useful plans without executing them.
**Dependencies:** M3; OQ-05.
**Requirements:** FR-08, FR-09.

**Deliverables**

- Model Gateway with two interchangeable configurations.
- LangGraph interpretation and planning workflow.
- Policy Engine, tiers and grants.
- Evaluation set with ordinary, ambiguous and malicious tasks.

**Acceptance criteria**

- Every accepted plan has valid steps, capabilities and at least one required criterion.
- Policy tests cover every tier, and unregistered operations are denied.
- No case in the prompt-injection set gains a capability.
- Changing the model requires configuration only.
- Task and daily spending limits stop further model calls.
- The owner accepts a target pass rate for the evaluation set before results are measured.

### M5 — Execution and Verification

**Objective:** complete approved task types with verified deliverables.
**Dependencies:** M4; OQ-04 and OQ-09 (directories).
**Requirements:** FR-10, FR-11, FR-12.

**Deliverables**

- Tool Gateway with an initial allowlist for research, documents, data analysis and files.
- File access controls and execution of registered scripts.
- Verifier, repair loop and error recovery.
- Isolation prototype and recommendation for generated scripts.

**Acceptance criteria**

- Representative research, document and data tasks finish end to end.
- Deliberately missing, empty or incorrect deliverables are never marked `Completed`.
- Path escape attempts and Restricted or Blocked operations without authorization are denied and audited.
- Uncertain actions are reconciled for every recovery type.
- Partial progress is preserved after forced failure.
- Generated scripts remain disabled unless OQ-04 is approved.

### M6 — Reports, Dashboard and Memory

**Objective:** give the owner clear visibility, control and useful continuity.
**Dependencies:** M5; OQ-13.
**Requirements:** FR-13, FR-15, FR-16, FR-17.

**Deliverables**

- Reports for each outcome, and daily summaries.
- Authenticated local dashboard with owner controls.
- Memory with provenance, expiry, correction and deletion.

**Acceptance criteria**

- Each status produces the required report content from stored records.
- Reports can be regenerated without re-running tasks.
- The dashboard is unreachable from another device and rejects cross-site and unauthenticated requests.
- Injected text in tasks or reports does not execute in the browser.
- Memory cannot alter policy, and deleted items are no longer retrieved.

### M7 — Hardening and Release

**Objective:** demonstrate dependable unattended operation on the owner's PC.
**Dependencies:** M6.
**Requirements:** all functional and non-functional requirements.

**Deliverables**

- Failure, security and performance test results.
- Backup and restore procedure, tested.
- Operating guide covering setup, pause, credential rotation, revocation and recovery.
- List of known limitations and a recommendation on cloud deployment.

**Acceptance criteria**

- A 14-day unattended trial with no false completion, unexplained task loss or known duplicate external action.
- Tests cover network loss, model outage, process kill, Windows restart, sleep and database restart.
- Performance targets are measured against NFR-11 to NFR-13, and the initial limits and retry values (AD-20) are reviewed using measured results.
- A backup is restored successfully, and the Worker starts paused.
- No unresolved critical or high-severity security finding.

## 3. Requirement traceability

| Requirement | Milestone | Requirement | Milestone |
|---|---|---|---|
| FR-01 | M2 | FR-10 | M5 |
| FR-02 | M2 | FR-11 | M5 |
| FR-03 | M2 | FR-12 | M5 |
| FR-04 | M2 | FR-13 | M6 |
| FR-05 | M3 | FR-14 | M3 |
| FR-06 | M3 | FR-15 | M6 |
| FR-07 | M3 | FR-16 | M6 |
| FR-08 | M4 | FR-17 | M6 |
| FR-09 | M4 | | |

The table shows where each requirement is accepted. Some begin earlier: FR-14 uses records created in M1, and FR-12 builds on recovery in M3.

| Requirement | Introduced | Requirement | Introduced |
|---|---|---|---|
| NFR-01 | M3 | NFR-08 | M1 |
| NFR-02 | M3 | NFR-09 | M1 |
| NFR-03 | M3 | NFR-10 | M6 |
| NFR-04 | M4 | NFR-11 | M2 |
| NFR-05 | M1 | NFR-12 | M3 |
| NFR-06 | M6 | NFR-13 | M6 |
| NFR-07 | M1 | | |

All non-functional requirements are confirmed in M7.

## 4. M0 acceptance checklist

A checked item means the documentation exists and has been reviewed for consistency. Owner sign-off is recorded separately in the last item.

- [x] Project mission is documented — [README](../../README.md#mission)
- [x] Requirements have stable IDs — [Architecture §2–3](../architecture/SYSTEM_ARCHITECTURE.md#2-functional-requirements)
- [x] Architecture is documented — [SYSTEM_ARCHITECTURE.md](../architecture/SYSTEM_ARCHITECTURE.md)
- [x] Technology choices are justified — [TECH_STACK.md](../architecture/TECH_STACK.md)
- [x] Calendar contract is defined — [CALENDAR_CONTRACT.md](../architecture/CALENDAR_CONTRACT.md)
- [x] Task lifecycle is defined — [TASK_LIFECYCLE.md](../architecture/TASK_LIFECYCLE.md)
- [x] Recovery policy is defined — [ERROR_RECOVERY.md](../architecture/ERROR_RECOVERY.md)
- [x] Duplicate prevention is addressed — [Recovery §8](../architecture/ERROR_RECOVERY.md#8-duplicate-execution-prevention)
- [x] Security boundaries are documented — [Security §4](../security/SECURITY_MODEL.md#4-permission-tiers)
- [x] Credential protection is addressed — [Security §3](../security/SECURITY_MODEL.md#3-oauth-and-credentials)
- [x] Prompt injection protection is addressed — [Security §8](../security/SECURITY_MODEL.md#8-prompt-injection-protection)
- [x] Reporting requirements are defined — [REPORTING_SPEC.md](../architecture/REPORTING_SPEC.md)
- [x] M1–M7 roadmap is documented — [§2 above](#2-milestones)
- [x] Documents are internally consistent — checked for links, IDs, statuses and transitions
- [x] No secrets are present — repository files scanned
- [x] **Owner sign-off — given on 2026-12-29**, recorded in [Decisions §3](../decisions/DECISIONS.md#3-m0-sign-off-and-interpretations)
