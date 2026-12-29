---
title: Personal AI Job Agent — Agent Execution Engine Lab
status: final
created: "2026-12-29"
updated: "2026-12-29"
sources:
  - "./arch-spine-personal-ai-job-agent.md"
  - "../brief-personal-ai-job-agent/brief-personal-ai-job-agent.md"
  - "../prd-personal-ai-job-agent/prd-personal-ai-job-agent.md"
---

# Agent Execution Engine lab

## Package and runtime

The lab is a separate Python entrypoint, dependency group, config, workspace, and store. Begin with synthetic jobs, fictional profiles, and host-provided read-only tools. It shares the local Ollama service with the product, not prompt history, application state, credentials, local profile files, or authority. The product must start, test and meet its release gates with the lab absent.

Proposed package boundaries: `agent_lab.interfaces`, `agent_lab.skills`, `agent_lab.context`, `agent_lab.runner`, `agent_lab.tools`, `agent_lab.delegation`, `agent_lab.sessions`, `agent_lab.telemetry`, and a small Ollama adapter. These describe responsibilities, not packages to scaffold now.

Separate packages are an architectural boundary, not an OS sandbox. The initial lab runs only trusted code with in-memory fixtures and scoped artifact handles. Before introducing file-capable tools or operating alongside real data, use an OS-enforced restricted identity or sandbox that cannot read product files, credentials or unrelated paths and cannot reach arbitrary network destinations. If that isolation is unavailable, keep the lab on fixtures with those capabilities disabled.

```mermaid
flowchart TD
    User[Lab operator] --> Interface[Agent interface]
    Interface --> Runner[Bounded Python runner]
    Runner --> Registry[Skill registry and activation]
    Registry --> Discovery[Vetted declarative manifests]
    Runner --> Context[Context builder]
    Context --> Model[Local Ollama adapter]
    Model --> Runner
    Runner --> Policy[Host-owned capability policy]
    Policy --> Executor[Tool executor]
    Policy --> Delegate[Subagent manager]
    Delegate --> Context
    Runner --> Store[(Isolated session and artifact store)]
    Runner --> Events[Metadata-only observability]
```

## Component contracts

| Component | Input and output | Ownership |
| --- | --- | --- |
| Agent interface | `start` with goal, session and approved skill or allowed selection set → run handle; `resume` with handle, expected checkpoint and typed response; `cancel` → terminal reason. | Resolves operator intent. Unknown runs, stale resume requests and cancellations are visible outcomes, not blank successes. |
| Skill registry | Register a stable name/version with schema, declared tools, runtime limits and verified source identifier → immutable registry snapshot. | Look up exact versions. Reject duplicate/conflicting identifiers and malformed manifests. Record provenance and content digest; display changed content for reapproval. |
| Discovery and activation | Scan only configured trusted local directories → candidate manifests; scope request and registry snapshot → a pinned skill or explicit denial. | Safe declarative parsing, no imports, downloads, setup hooks, or script execution during discovery. Operator approval activates a skill; model suggestions can select only inside the approved set. Instructions cannot grant new privileges. |
| Context builder | System rules, selected skill data, bounded turn history and approved artifact references → task-scoped messages and provenance. | Load only references authorized for this run before formatting. Keep untrusted content separate from host instructions, redact/purge out-of-scope content, and cap size. Truncate or summarize old context without summarizing away policy; preserve referenced source spans when returning evidence. |
| LLM execution loop | A run intent, tool catalog projection, context and budget → validated `finish`, `request_tool`, `delegate`, or `needs_input` proposal. | Host interprets typed proposals; LLM never owns control state, tool selection authority, credentials or permissions. Recheck time and budgets before each action. Checkpoint durable state and stop with a typed terminal reason. |
| Tool executor | Tool ID, registered arguments, run grant, deadline and operation key → bounded result or typed denial/failure. | Intersect run policy, skill declaration and tool permissions for every invocation. Validate input and output, enforce target and resource scope, and return only typed results. Only host-registered trusted implementations are callable; no shell, arbitrary path/network access, product DB, browser or submission tool. |
| Subagent manager | Allowed role, narrow goal, explicit artifact subset and child budget → result with evidence references or failure. | Child scopes are strict subsets of the parent's effective permissions; no new tools or hidden context. One controlled child level; child returns a proposal, not a direct mutation. Propagate cancellation/deadlines, isolate context and debit a shared budget. Parent validates before reuse. |
| Session and artifact manager | Monotonic checkpoint revision, completed operation records and typed artifact manifest → durable lab-only checkpoint or conflict. | Persist IDs, runner/config/skill versions, action state and typed artifact references. Scope reads to run ownership. Save operator-approved artifacts only in lab storage; omit raw prompts/replies by default, and allow explicit local cleanup. |
| Execution observability | Closed span/event fields → local counters and optional sanitized local Opik events. | Measure stages, budgets, denials, latency, fallback and handoff between parent/child. No raw tool payloads, prompts, paths or private data. Trace failure never grants a retry or weakens policy. |

## Execution lifecycle and learning gates

1. **Initial loop:** Register a single built-in skill and a deterministic read-only fixture tool; compose context; run Ollama and admit only the next permitted typed action. Save the exact skill/model versions and report the final artifact or reason for stopping.
2. **Discovery and chaining:** List candidates without running them. Pin approved manifests. Chain skills by passing bounded, typed artifacts through the runner; re-evaluate scope, schemas and budgets at every activation. Incompatible outputs are explicit failures, not arbitrary prompt inserts.
3. **Delegation and recovery:** Run a constrained evaluator child on an explicit subset (for example, critique fictional match evidence). Parent validates returned references without revealing all prior context. Simulate timeout, denial and restart; verify completed work is not replayed. Do not invoke children until the single runner has that same behavior.

Typed state: `ready`, `running`, `waiting_for_input`, `succeeded`, `failed`, `cancelled`, `budget_exhausted`. The run uses single-step checkpoints with optimistic revision checks. Record intent before invocation and completion before moving on. After restart, reload the pinned run and revalidate grants. Only idempotent read operations may rerun when an outcome was not committed; otherwise stop and reconcile. Initial external side effects are disabled.

Suggested lab defaults: up to six model calls, four tool invocations total, two child runs at depth one, one child in flight, and a 120-second wall-clock deadline per root run; children consume the same caps, not fresh ones. Per-operation token/byte limits and idle cancellation also apply. An attempted permission escalation, invalid checkpoint, repeated invalid proposal or limit breach becomes an explicit failed/denied outcome. These defaults are for synthetic learning only, not MVP performance criteria.

## Future LangGraph integration

Add a second orchestrator only when branching, user pauses or replay policy are measurably hard to maintain in the Python runner. Keep the same agent interface, typed result envelope, capability checks, ports and artifact handles.

| Transition | What changes and what must not |
| --- | --- |
| Model the lab flow | Map context/model, validation, permitted tool use and child dispatch into nodes. Keep authority in host-owned checks and side effects in existing service ports, not graph router instructions. |
| Durable waits | Use a separate lab checkpointer and thread ID for graph state. For durable waits, store only scoped IDs and statuses, not product data; link to current authority and revalidate on resume. [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) can restart a node, so any work before a pause is read-only/idempotent or separately reconciled. |
| Compare with Python runner | Run the same synthetic fixtures on both runners: tool denial, invalid manifest, duplicate resume, cancelled child, lost acknowledgement, invalidated grant, and crash recovery. Compare correctness, latency and operator effort before replacing anything. |
| Optional product-facing coordination | Consider only on typed product use cases scoped by the product composition root and independently approved. Use synthetic inputs first; any real data stays local and task-scoped. Product DB remains the record of decisions and state. Graph replay cannot confirm a profile, broaden consent or add browser submission. |

The lab and graph adapter have no portal credentials or browser capabilities. Any future authorized browser adapter is a separate product design with its own security and authorization review, not something the engine discovers and activates.
