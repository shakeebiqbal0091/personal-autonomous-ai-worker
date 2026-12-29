# Technology Stack

Technology choices below are approved unless linked to an open question (OQ). Decision status is recorded in [DECISIONS.md](../decisions/DECISIONS.md). Exact versions will be pinned in M1; nothing is installed in M0.

## 1. Selection

| Technology | Purpose here | Alternatives considered | Main trade-off |
|---|---|---|---|
| **Python** (AD-05) | Application language | TypeScript, C# | Best fit for AI libraries and scripting; weaker native Windows integration than C# |
| **uv** (AD-06) | Environments, dependencies and lockfile | pip with venv, Poetry | Fast and reproducible; younger tool than pip |
| **LangGraph** (AD-07) | Stateful reasoning workflow with checkpoints | Hand-written loop, Temporal | Explicit graph and resume support; does not make side effects safe by itself |
| **FastAPI** (AD-08) | Local dashboard and control API | Flask, Django | Typed and light; needs explicit authentication and cross-site protection even locally |
| **PostgreSQL** (AD-09) | Task records, leases, action ledger, checkpoints | SQLite | Strong locking and concurrency, and a clear cloud path; adds a service to run and back up on the PC |
| **APScheduler** (AD-10) | In-process periodic wake-ups | Windows Task Scheduler, Celery beat | No extra infrastructure; only runs while the Worker runs |
| **Pydantic** (AD-11) | Validation at every trust boundary | dataclasses, attrs | Checks shape, not intent; valid data can still be malicious |
| **Pytest** (AD-12) | Automated tests | unittest | Strong fixtures; model quality still needs separate evaluation |
| **MCP** (AD-13) | Standard interface to tools | Custom adapters | Reusable integrations; each server is third-party code and must be treated as a trust boundary |
| **Google Calendar API** (AD-01) | Task source | Local task file, Outlook | Familiar owner interface; brings OAuth and sync constraints |

## 2. APScheduler architectural review

APScheduler was approved subject to review. **Result: suitable, with a restricted role (RD-01).**

| Finding | Consequence |
|---|---|
| The 4.x series is pre-release, and its [README](https://raw.githubusercontent.com/agronholm/apscheduler/HEAD/README.rst) warns against production use. | Use the stable 3.x series (3.11 at the time of writing). |
| 4.x cannot currently import schedules from a 3.x persistent job store ([migration guide](https://apscheduler.readthedocs.io/en/master/migration.html)). | Do not store business state in APScheduler. |
| Late jobs are governed by misfire grace and coalescing ([3.x user guide](https://apscheduler.readthedocs.io/en/3.x/userguide.html)). | These settings cannot express the project's missed-task rules, so PostgreSQL records decide. |

APScheduler therefore runs a small fixed set of recurring wake-ups held in memory: calendar sync, due-task scan, recovery scan and daily summary. The due-task scan queries PostgreSQL. A lost or duplicated wake-up is harmless because the next scan reads the same durable state.

This avoids two competing schedules, one in APScheduler and one in the task table. The scheduler also becomes easy to replace.

## 3. PostgreSQL access on Windows

There is a known conflict to settle at the start of M1:

- Psycopg's asynchronous mode is [not compatible with Windows' default `ProactorEventLoop`](https://psycopg.org/psycopg3/docs/advanced/async.html).
- Python's `SelectorEventLoop` on Windows [does not support subprocesses](https://docs.python.org/3/library/asyncio-platforms.html), which local MCP servers and scripts need.

**Approved approach (RD-03), subject to M1 validation:** keep the default Proactor loop, and use synchronous database access from worker threads, including LangGraph's synchronous PostgreSQL checkpointer. Validate this with a small compatibility test before other M1 work depends on it. The alternatives are an asynchronous driver that supports the Proactor loop, or a separate process for subprocess work.

This validation is a required M1 acceptance criterion.

### Hosting

The hosting decision is approved (AD-22): a native Windows service, loopback-only access and daily backups to another drive. A container was the main alternative; it would add a virtualization layer that must also start and be maintained unattended. Backup details are open (OQ-14).

## 4. AI model configuration

The provider is not chosen (OQ-05). The Model Gateway must support:

- Provider, model and limits set in configuration, separately for planning, execution and verification.
- Structured outputs validated with Pydantic, whatever native support the provider offers.
- A declared capability profile for each model, such as tool use, structured output and context size. Unsuitable models are rejected at startup.
- Usage recording and hard spending limits.
- Recording provider and model identity on every plan and report.

Configurable does not mean interchangeable. Changing models requires re-running the evaluation set defined in M4.

## 5. Supporting components needing a later decision

| Need | Recommendation | Tracked as |
|---|---|---|
| OAuth token and API key storage | Windows Credential Manager | RD-11, approved |
| Script isolation | Windows Sandbox or a dedicated virtual machine, after a prototype | OQ-04 |
| Background startup | Decide between logon task and Windows service | OQ-03 |
| Backup drive, count and encryption | 30 daily backups on an encrypted drive | OQ-14 |
| Database migrations | Select in M1; must support reviewed, versioned migrations | M1 design |
| Dashboard rendering | Server-rendered pages rather than a separate front-end application | M6 design |

## 6. Deliberately excluded

- **Microservices and message brokers:** one user and one machine do not justify them; PostgreSQL covers durable queuing.
- **Celery or Redis:** they add a second source of queue state.
- **Vector database:** memory begins with ordinary PostgreSQL queries. Add one only if measured retrieval quality requires it.
- **Google Calendar push notifications:** they require a publicly reachable HTTPS endpoint, which conflicts with a local-only deployment. Polling is used (RD-04).
