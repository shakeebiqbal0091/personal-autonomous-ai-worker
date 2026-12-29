# Personal Autonomous AI Worker

> **Status:** M0 (Project Foundation) was signed off by the owner on 2026-12-29. There is no application code yet. M1 has not started and needs separate owner permission.

## Mission

Build a personal AI worker that takes tasks from a dedicated Google Calendar, completes eligible work independently, checks the actual results and reports honestly on what happened.

The owner should not need to approve routine tasks. The Worker must stay within predefined security boundaries and must never falsely claim that a task is complete.

## Overview

The owner creates an event in a calendar named `AI Worker Tasks`:

```text
Title:  Compare note-taking applications
Start:  Friday 09:00

Priority: high
Output: Markdown document

Compare three local-first note-taking applications.
Cover pricing, offline support and export formats.
```

The Worker is designed to detect the event, plan the work, run it at the scheduled time, verify the document and save a report with evidence.

## Core capabilities

These are planned capabilities, not existing features.

- **Calendar-driven work:** new, changed, recurring and cancelled events.
- **Autonomous execution:** planning and approved actions within fixed limits.
- **Independent verification:** completion depends on checked deliverables.
- **Recovery:** safe handling of outages, crashes, restarts and missed tasks.
- **Clear reporting:** task reports, daily summaries and a simple local dashboard.
- **Owner control:** pause, stop, cancel and revoke access at any time.

## Architecture summary

The Worker is a Python modular monolith running on the owner's Windows PC.

```mermaid
flowchart LR
    A["Google Calendar"] --> B["Intake and validation"]
    B --> C["Planning"]
    C --> D["Policy-controlled execution"]
    D --> E["Verification"]
    E --> F["Reports and dashboard"]
    G[("PostgreSQL")] --- B
    G --- D
    G --- E
```

It uses LangGraph for AI orchestration, FastAPI for the local interface, PostgreSQL for durable state, APScheduler for wake-ups and MCP for tools. The AI model is configurable.

Three rules shape the design:

1. The model proposes actions; separate deterministic code decides whether they are permitted.
2. Every external action is recorded before it happens, so uncertain outcomes can be investigated instead of repeated.
3. Only verification of the real deliverable can mark a task `Completed`.

## Documentation

| Document | Purpose |
|---|---|
| [System Architecture](docs/architecture/SYSTEM_ARCHITECTURE.md) | Requirements, principles, components and data flow |
| [Technology Stack](docs/architecture/TECH_STACK.md) | Technology choices, alternatives and constraints |
| [Task Lifecycle](docs/architecture/TASK_LIFECYCLE.md) | Statuses, transitions, verification and limits |
| [Calendar Contract](docs/architecture/CALENDAR_CONTRACT.md) | How calendar events become tasks |
| [Error Recovery](docs/architecture/ERROR_RECOVERY.md) | Retries, restarts, missed tasks and duplicate prevention |
| [Reporting Specification](docs/architecture/REPORTING_SPEC.md) | Reports, evidence, summaries and dashboard |
| [Security Model](docs/security/SECURITY_MODEL.md) | Permissions, credentials, isolation and owner controls |
| [Decisions](docs/decisions/DECISIONS.md) | Approved decisions and open questions |
| [Roadmap](docs/milestones/ROADMAP.md) | Milestones, traceability and M0 checklist |

For decision status and open questions, see [Decisions](docs/decisions/DECISIONS.md).

## Development roadmap

| Milestone | Focus | Status |
|---|---|---|
| M0 | Project foundation | Signed off 2026-12-29 |
| M1 | Core and persistence | Not started |
| M2 | Calendar intake | Not started |
| M3 | Durable scheduling | Not started |
| M4 | AI planning and policy | Not started |
| M5 | Execution and verification | Not started |
| M6 | Reports, dashboard and memory | Not started |
| M7 | Hardening and release | Not started |

The M1–M7 content is approved (RD-12). Each milestone still needs owner permission to start.
