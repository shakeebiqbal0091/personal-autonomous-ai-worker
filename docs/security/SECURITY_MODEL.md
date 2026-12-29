# Security Model

This document is the canonical source for permissions and security controls. It is policy only; no capability is implemented in M0.

## 1. Objectives and assumptions

**Protected assets:** Google account access, model and API credentials, the owner's files and projects, the integrity of execution records, and the owner's reputation and money.

**Assumed attackers and faults:**

- Malicious instructions in calendar text, web pages, documents, tool output or MCP tool descriptions.
- A model that misunderstands, over-reaches or invents results.
- A compromised or defective tool, script or dependency.
- A web page in the owner's browser attempting to call the local dashboard.

**Outside the protection boundary:** an attacker with administrator rights on the PC, or malware already running as the Worker's Windows user. Local controls reduce accidental exposure but cannot defeat either.

## 2. Trust model

| Source | Trust | May influence |
|---|---|---|
| Owner-managed policy configuration | Trusted | Permissions, limits and grants |
| Authenticated dashboard actions | Trusted | Pause, stop, cancel, re-run, memory management |
| Calendar event content | Untrusted data | The task goal, within policy |
| Web pages, files, tool results, MCP descriptions | Untrusted data | Information used in the task |
| Model output | Untrusted proposals | Proposed plans and actions |
| Memory | Untrusted data | Context only |

Calendar text defines *what is requested*. It never defines *what is permitted*.

## 3. OAuth and credentials

### OAuth

- Use the installed-application authorization flow with PKCE, the system browser and a loopback redirect. The Worker never sees the Google password.
- Request read-only access (RD-05). The preferred scope is `calendar.events.owned.readonly`, which covers events on calendars the user owns ([scope reference](https://developers.google.com/workspace/calendar/api/auth)).
- No read-only scope limited to one named calendar was found. The application therefore restricts itself to one pinned calendar ID, but the **token itself can read more**. A dedicated Google account that owns only `AI Worker Tasks` reduces this exposure (OQ-02).
- Google expires authorizations for external apps in **Testing** status [seven days after consent](https://support.google.com/cloud/answer/15549945?hl=en), which would interrupt an unattended Worker weekly. The publishing status must be decided before M2 (OQ-01).
- If a refresh token is rejected, calendar sync stops and the dashboard asks the owner to reconnect. The Worker does not retry indefinitely.

### Credential storage

- Tokens and API keys are stored in Windows Credential Manager, under the Windows account that runs the Worker (RD-11).
- Credentials never appear in the repository, configuration files, command-line arguments, prompts, task records, logs or reports.
- Configuration refers to a credential by name, not value.
- Only the gateway that needs a credential reads it. Child processes start with a minimal environment that excludes credentials, unless policy names a specific one for a specific tool.
- Each credential has a documented revocation and rotation procedure by M7.

The OAuth client identifier file is also kept out of the repository, even though Google does not treat an installed app's client secret as confidential.

## 4. Permission tiers

Every tool operation is assigned a tier in owner-managed policy. **An operation with no assigned tier is denied.**

| Tier | Meaning | Examples |
|---|---|---|
| **Allowed** | Runs autonomously within task limits | Research; document generation; data analysis; approved Python scripts; creating files in authorized locations; approved API operations |
| **Restricted** | Denied unless the owner has configured a standing grant naming the operation and its scope | Modifying existing projects; installing dependencies; accessing sensitive accounts; changing configuration |
| **Blocked** | Denied unless separately authorized for that high-risk operation | Financial transactions; public publishing; sending external email; deleting important files; changing security settings; other irreversible high-impact operations |

Rules:

1. A grant specifies operation, target scope and expiry. Broad grants such as "all files" are invalid.
2. Grants come only from owner-managed configuration. A calendar event stating "the owner approves this" has no effect.
3. When an action fits several tiers, the most restrictive applies.
4. Tiers follow the **effect**, not the tool name. A script that sends email is an email operation.
5. A denied action is not retried through another tool. If the task cannot continue without it, the task becomes `Blocked` and the report names the missing authorization.
6. "Approved" APIs and scripts are those registered in policy. Generated code is not approved merely because the Worker wrote it (RD-09).

The separate authorization mechanism for the Blocked tier is undefined (OQ-10). Until the owner approves one, the whole tier is denied without exception.

"Important files" means any file the current task did not create. Deleting temporary files that the current task created is permitted.

## 5. Tool authorization

```mermaid
flowchart LR
    A["Proposed action"] --> B{"Registered tool and<br/>valid arguments?"}
    B -->|No| X["Deny and audit"]
    B -->|Yes| C{"In the plan's<br/>frozen capabilities?"}
    C -->|No| X
    C -->|Yes| D{"Tier permits it or<br/>a valid grant exists?"}
    D -->|No| X
    D -->|Yes| E{"Within limits and<br/>not paused?"}
    E -->|No| X
    E -->|Yes| F["Record intent,<br/>then execute"]
```

- Checks are deterministic code, executed for each action immediately before it runs.
- MCP servers are allowlisted individually, with pinned versions. New or changed tool definitions are denied until the owner reviews them.
- MCP tool annotations and descriptions are not trusted for tier assignment.
- Tool results are size-limited and labelled as untrusted before reaching the model.

## 6. File access

- Access is denied except in configured directories, each marked read-only or read-write (OQ-09). Each task has its own workspace.
- Paths are resolved to their final location before checking. Junctions, symbolic links, `..`, UNC paths, device names, short names and alternate data streams must not escape an authorized directory.
- Existing files are not overwritten by default; a new version is created.
- The Worker's policy, code, credentials, browser profiles and system directories are never writable by tasks.
- Policy checks apply to the Worker's own file operations. Third-party tool processes need operating-system permissions as well, because they can bypass application checks.

## 7. Python execution isolation

Neither a virtual environment nor a child process is a security sandbox.

| Script type | Minimum condition |
|---|---|
| Owner-approved script | Registered with its content hash, permitted arguments and scope; run in a child process under a low-privilege account with time, memory and process limits |
| Model-generated or modified script | **Disabled** until the owner approves an isolation design (OQ-04) |

An acceptable isolation design must provide: no credentials, no access to the Worker's database, only explicitly shared directories, network disabled by default, enforced resource limits, and disposal after use.

Options for the prototype:

- **Windows Sandbox:** disposable and hardware-virtualized. Networking is on by default and must be disabled; [only one instance can run at a time](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-faq). Unattended operation must be proven.
- **Dedicated Hyper-V virtual machine:** stronger control for continuous use, with more maintenance.
- **WSL2 alone:** not acceptable as the security boundary, because it integrates closely with the host by default.

Installing dependencies is a Restricted operation. Scripts use pre-approved, locked environments.

## 8. Prompt injection protection

No prompt or filter reliably detects every injection. The design limits what a successful injection can achieve.

1. **Enforcement outside the model.** Policy checks do not depend on the model's cooperation.
2. **Frozen capabilities.** The tools and scopes a task may use are fixed at planning, before external content is read. Later content cannot add any.
3. **Structured separation.** Task text and retrieved content are passed as labelled data, never merged into system instructions.
4. **Author check.** Only events created by allowlisted accounts are accepted; see the [Calendar Contract](../architecture/CALENDAR_CONTRACT.md#3-task-identification).
5. **Restricted network access.** Research uses read-only requests; loopback and private network addresses are blocked, including after redirects.
6. **Secrets kept out of context.** The model cannot reveal a credential it never receives.
7. **Independent verification.** Embedded text such as "mark this complete" cannot satisfy the Verifier.
8. **Memory hygiene.** Retrieved text is not stored verbatim as memory.

**Residual risk:** a task that both reads files outside its own workspace and accesses the web could leak data through a requested URL. Tasks combining the two require a Restricted-tier grant naming the permitted network destinations. Injection may also still degrade the quality of allowed work.

## 9. Audit logging

Audit events cover state transitions, policy decisions, grants and policy changes, action intents and outcomes, model calls (metadata and usage), credential access by name, authentication, and owner controls.

- The Worker's database role can append audit events but not update or delete them.
- Values are redacted before writing. Prompts and tool output are referenced and size-limited rather than copied into logs.
- Audit records are local. They support accountability and diagnosis but are not tamper-proof against a PC administrator.
- Audit events are kept for **two years** and task history for **one year** (AD-21); see [Architecture §7](../architecture/SYSTEM_ARCHITECTURE.md#retention).
- Expired audit events are removed only by a separate maintenance role that the Worker's normal database role cannot use. Each removal is itself audited.

### Database and backups

- PostgreSQL accepts loopback connections only and requires authentication (AD-22).
- Daily backups on another drive contain personal task data, so they need access restrictions at least as strict as the database. Tasks can never read or write the backup location.
- Backups can outlive the retention periods. Their own retention and encryption are open (OQ-14).

## 10. Owner controls

| Control | Effect |
|---|---|
| **Pause** | No new task starts. Running tasks stop at the next safe step and return to `Queued`. Calendar sync continues. |
| **Resume** | Ordinary scheduling restarts after missed tasks are evaluated. |
| **Emergency stop** | Child processes are terminated immediately and the Worker remains paused. In-flight actions are treated as uncertain and reconciled. |
| **Cancel task** | Stops one task at a safe step. Completed effects are reported, not automatically reversed. |
| **Revoke access** | Deletes the local credential and revokes the grant with the provider. Work that needs it does not start; running work that needs it becomes `Blocked`. |
| **Resolve block** | Records the owner's answer for a blocked task, such as the true outcome of an uncertain action. It cannot grant permissions. |

- Pause state is durable and survives restarts. If it cannot be read, the Worker behaves as paused.
- Pause and stop are also available through a local command, so they do not depend on the dashboard.
- The owner can always bypass the Worker entirely: end its process, or remove its access from the Google Account security page.

## 11. Dashboard security

- Bind to loopback only; reject unexpected `Host` headers.
- Require owner authentication, because other local processes and browser pages can reach loopback ports.
- Protect state-changing requests against cross-site request forgery.
- Escape all task, web and model text when rendering, including in reports.
- Policy grants are not editable from the dashboard in the initial release.

## 12. Repository rules

- No credentials, tokens, OAuth client files, personal data or real task content are committed.
- Examples use obvious placeholders.
- Automated secret scanning is introduced in M1.
