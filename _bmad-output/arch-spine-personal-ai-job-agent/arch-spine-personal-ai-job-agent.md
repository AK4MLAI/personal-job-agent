---
title: Personal AI Job Agent — Architecture Spine
template: arch-spine
version: 1.0.0
status: final
created: "2026-12-29"
updated: "2026-12-29"
sources:
  - "../brief-personal-ai-job-agent/brief-personal-ai-job-agent.md"
  - "../prd-personal-ai-job-agent/prd-personal-ai-job-agent.md"
  - "../prd-personal-ai-job-agent/mvp-functional-requirements.md"
companions:
  - product-contracts.md
  - agent-execution-engine.md
  - architecture-decision-records.md
---

# Personal AI Job Agent — Architecture Spine

## Table of Contents

- [Context and inherited invariants](#context-and-inherited-invariants)
- [Coupling radar](#coupling-radar)
- [Design paradigm and boundaries](#design-paradigm-and-boundaries)
- [AI and probabilistic boundaries](#ai-and-probabilistic-boundaries)
- [Invariants and decisions](#invariants-and-decisions)
- [Consistency conventions](#consistency-conventions)
- [Stack](#stack)
- [Structural seed and operations](#structural-seed-and-operations)
- [Contract index](#contract-index)
- [Capability map](#capability-map)
- [Explicitly deferred decisions](#explicitly-deferred-decisions)
- [Open questions](#open-questions)

## Context and inherited invariants

Greenfield, single user, single device. The [Product Brief](../brief-personal-ai-job-agent/brief-personal-ai-job-agent.md) separates product usefulness from learning; the [PRD](../prd-personal-ai-job-agent/prd-personal-ai-job-agent.md) and its [requirements companion](../prd-personal-ai-job-agent/mvp-functional-requirements.md) govern this design. The user applies in their own browser. The product has no browser automation, portal API, external resume upload, or submit operation.

| Binding guardrail | Architectural enforcement |
| --- | --- |
| Confirmed claims (INV-1) | Profile commands own confirmation. Generators consume only eligible evidence and cannot commit confirmed facts. |
| Evidenced job state (INV-2) | Preserve source observations and adjudications; identity and freshness are separate, deterministic decisions. |
| Local personal data (INV-3) | Protected local store; local inference; no personal data in telemetry; allowlisted non-identifying searches. |
| Separate consent (INV-4) | Packet review, local export, handoff approval, and final portal click are distinct. No MVP automation performs that click. |
| No unsafe retries (INV-5) | Durable local drafts and attempt history; reconcile uncertainty before enabling another in-app attempt or handoff. |
| Permitted access (INV-6) | Only configured provider endpoints; handoff shows the approved destination to the user without transmitting their documents. |
| Independent controls (INV-7) | The product imports no agent engine; product policies own authorization, state, and writes. |

## Coupling radar

| Cross-epic dependency | One shared rule |
| --- | --- |
| E01 to E03 and E04 | Carry exact claim revisions and dependencies, not live profile text or a bare profile ID. Recheck evidence before publishing, reviewing or exporting. |
| E02 to E03, E04 and E05 | Keep observation IDs stable and resolve current membership at read time. Do not overwrite recent evidence or move an attempt by rewriting history. |
| E04 to E05 | The user can track an application without a packet. A linked packet pins an exact revision; export or handoff never means submitted. |
| Every epic | Protected storage, typed failures, local non-identifying pilot measurements, and no automatic cloud fallback. |

## Design paradigm and boundaries

One Python product process with business modules calling one another's explicit interfaces; a composition root wires the CLI, adapters, and stores. No internal HTTP, worker broker, service mesh, or shared agent database. Ollama is an optional local dependency for suggestions, not the product command runner. The lab is a separately launched Python package and cannot access product stores or tools by default.

```mermaid
flowchart LR
    User[User] --> CLI[Local product CLI]
    CLI --> App[Product commands and queries]
    App --> Profile[E01 Profile]
    App --> Discovery[E02 Discovery]
    App --> Match[E03 Match and shortlist]
    App --> Packet[E04 Packet preparation]
    App --> Tracking[E05 Tracking]
    Profile --> Store[(Protected product SQLite)]
    Discovery --> Store
    Match --> Store
    Packet --> Store
    Tracking --> Store
    Discovery --> Feed[One permitted search API]
    Match --> Model[Local model port]
    Packet --> Model
    Model --> Ollama[Loopback Ollama]
    App --> Events[Allowlisted local event sink]
    Events -. opt in .-> Opik[Local Opik]
    CLI --> Handoff[Reviewed local handoff]
    Handoff --> User
    User --> Portal[Employer portal operated manually]
    Lab[Separate agent lab] --> Ollama
    Lab --> LabStore[(Separate lab state)]
```

The CLI never hands a packet, answers, or local filesystem path to a browser. The user can copy the reviewed HTTPS URL and apply manually. The [product contracts](./product-contracts.md) describe every boundary and workflow.

## AI and probabilistic boundaries

- Deterministic services own dates, constraints, permissions, schemas, identity, freshness, approval, persistence, and document rendering. Begin with rules and user corrections for criteria extraction and matching; Ollama can propose supported excerpts, adjacent skills, and draft wording, never infer a confirmed gap or set a verdict directly.
- Product inference receives a bounded projection for one task; exclude credentials, contact fields that are not needed, unrelated profile data and raw source HTML. Add contact details deterministically at render time. Treat all job text, parser outputs, and model replies as untrusted data. The product model has no tools, filesystem handles, or network authority. Restrict the inference service to loopback and deny external egress for it during private runs; provision model files separately.
- Request [structured outputs](https://ollama.com/blog/structured-outputs); validate schema, allowed IDs, listing excerpts and factual slots outside the model. Free-form language is not proven true by a valid citation; limit factual generation to confirmed slots and constrained phrasing plus the user's review. Invalid, disputed or stale evidence cannot pass readiness.
- Initial limits: one local model request at a time in the product, bounded input/output by feature, at most one retry on a transient failure if time remains; never retry rejected policy or grounding checks. Proposed feature deadlines: 15 seconds for matching and 45 seconds for drafting, including any retry. Measure on target hardware and retain a deterministic evidence view or template/manual draft if inference misses its budget. No paid or remote inference.
- The [agent lab](./agent-execution-engine.md) separately controls tool scope, context, quotas and replay; those mechanisms are not prerequisites for the five product epics.

## Invariants and decisions

### AD-1 — Local modular monolith

- **Binds:** all. **Prevents:** distributed state and an engine-dependent MVP.
- **Rule:** Local composition root and typed in-process ports; separate product and lab entrypoints, stores, dependencies and authority. See [ADR-1](./architecture-decision-records.md#adr-1--deployment-and-interface).

### AD-2 — Protected SQLite and immutable revisions

- **Binds:** all. **Prevents:** partial transitions, lost reviews, or plaintext private persistence on an unprotected volume.
- **Rule:** One protected local product database, short transactions, revision checks at commit and app-managed deletion. SQLite alone is not encryption. See [ADR-2](./architecture-decision-records.md#adr-2--storage-and-encryption).

### AD-3 — Conservative identity and freshness

- **Binds:** E02–E05. **Prevents:** lost opportunities and hidden prior attempts.
- **Rule:** Namespaced identity evidence or explicit adjudication; reversible membership and derived authoritative freshness. See [ADR-3](./architecture-decision-records.md#adr-3--identity-and-freshness).

### AD-4 — Evidence-first model use

- **Binds:** E01, E03, E04. **Prevents:** unknown-to-gap errors, fabricated qualifications, and unchecked model writes.
- **Rule:** Use rule-led decisions, typed model suggestions, confirmed-claim references, and exact human review. See [ADR-4](./architecture-decision-records.md#adr-4--rules-models-and-document-generation).

### AD-5 — Manual handoff and durable source of truth

- **Binds:** E04, E05. **Prevents:** unauthorized disclosure, ambiguous success, and unsafe replay.
- **Rule:** Enforce an exact local handoff grant and fresh prior-attempt checks; only user commands can record external outcomes. No submission capability. See [ADR-5](./architecture-decision-records.md#adr-5--handoff-and-recovery).

### AD-6 — Metadata-only observability

- **Binds:** all and lab. **Prevents:** personal data leaving via instrumentation or errors.
- **Rule:** Local operational events by default; optional self-hosted Opik receives only a closed payload built by the sink. See [ADR-6](./architecture-decision-records.md#adr-6--observability).

### AD-7 — Bounded standalone learning engine

- **Binds:** lab and any future product-facing orchestration. **Prevents:** arbitrary skill code execution and delegated authority escalation.
- **Rule:** Trusted declarative skills, a bounded Python runner, and scoped, vetted tools. Any later graph runner preserves the same validation, authority and data-store boundaries. See [ADR-7](./architecture-decision-records.md#adr-7--agent-runtime-and-future-graph).

## Consistency conventions

| Concern | Convention |
| --- | --- |
| Identity and clocks | Opaque local entity IDs; unique provider namespace plus provider record key for ingestion; never collapse distinct requisition keys. UTC timestamps for events, preserve explicit source offsets and original value. Partial employment dates stay partial. |
| Writes and concurrency | Commands take expected revision and an operation ID where retries can duplicate a write; replay the same operation and input safely or reject a mismatch. Query ports do not commit. Validate dependency revisions inside the same transaction as the write. |
| Outcomes | Typed success, conflict, needs review, denied, or failure. Include retryability and action guidance using safe message codes. Never turn a failed query into an empty successful result. |
| Configuration | Reviewed YAML for application settings, source selection, model tags, and budgets; strict parsing/validation, unknown keys rejected. Load secrets via an OS credential store, never YAML, repository, or command output. |
| Dependency direction | UI uses product services; services depend on interfaces and approved projections; storage/network adapters implement those interfaces. No cross-module direct writes or model-owned state. |

## Stack

| Area | Recommended baseline |
| --- | --- |
| Runtime / interaction | Supported CPython 3.13 series as a starting target, one local interactive CLI. Pin a supported patch and libraries during implementation against runtime and driver compatibility; see [Python release status](https://devguide.python.org/versions/). |
| Persistence / parsing | Standard-library SQLite binding; standard SQL migrations; local TXT and DOCX input and DOCX export behind parsers/renderers. Start with explicit validation and no ORM. Inspect driver/runtime versions when selecting the locked build. |
| Local inference | Ollama with provisioned local model; use schema output and local-only operation verified by egress tests. Pin model digest and prompt/schema version for pilot comparison; select the model on actual hardware. |
| Observability | Structured local events; optional [self-hosted Opik](https://www.comet.com/docs/opik/self-host/overview) on loopback, no automatic tracing. |
| Excluded dependencies | Playwright only after a separate authorized browser design; LangGraph only after measured lab need. No product dependency on either. |

## Structural seed and operations

Proposed package names, not created files: `job_agent.entrypoints` (CLI and wiring), `job_agent.profile`, `job_agent.discovery`, `job_agent.matching`, `job_agent.packets`, `job_agent.tracking`, `job_agent.policy` (approval and egress), and `job_agent.adapters` (SQLite, parser/renderer, provider, local model, event sink). Keep small ports with their owning feature; do not build a framework for them. `agent_lab` is a separate package/dependency set. See the [entity model](./product-contracts.md#data-ownership-and-relationships) and [lab layout](./agent-execution-engine.md#package-and-runtime).

| Operation | Design and release check |
| --- | --- |
| Launch | Single local user and normal OS account. Separate synthetic test and real profile storage/config. Fail before persisting or opening private data if storage protection is not verified. |
| Recovery | Preserve the last committed revision; check schema and data integrity before loading. Snapshot/restore only to protected paths, test restart and restore with synthetic data, and surface any version or integrity failure instead of silently creating an empty store. |
| Network and cost | Only the permitted API sees generic search criteria and its credential. Apply provider timeouts and quota cap (confirm plan before enabling); keep manual import available. No metered cloud model or hosted telemetry. Do not hold a SQLite write transaction during I/O or generation. |
| Evidence gates | Use the labeled PRD pilot: discovery Passable/Good 90%/95% freshness and 75%/90% duplicate coverage with zero false merges; match 80%/90% with zero unknown-as-gap errors; preparation 10%/20% median time reduction with zero unsupported claims; all recovery cases and restart extension. Proposed thresholds remain subject to the PRD baseline checkpoint. Verify consent, unchanged outbound destination and zero automated submits with outbound traffic tests. These are release tests, not claims of measured performance. |
| Fault injection | Use synthetic fixtures for same-title distinct requisitions, provider partial results, profile changes during generation, stale approval, killed process after save, corrupted storage, and uncertain manual submission. Include telemetry payload inspection and model-unavailable fallback. |

## Contract index

| Contract | Owner | Canonical section |
| --- | --- | --- |
| Profile projections, revisions and downstream invalidation | E01 | [Component contracts](./product-contracts.md#component-contracts) |
| Source adapters, normalized records, identity, and freshness | E02 | [Component contracts](./product-contracts.md#component-contracts) |
| Match states, evidence, and recommendation | E03 | [Component contracts](./product-contracts.md#component-contracts) |
| Packet versions, rendering, review, and handoff | E04 with policy | [Packet and attempt state](./product-contracts.md#packet-and-attempt-state) |
| Attempt reconciliation and duplicate guards | E05 with policy | [Packet and attempt state](./product-contracts.md#packet-and-attempt-state) |
| Typed errors and safe telemetry | shared | [Errors and observability](./product-contracts.md#errors-and-observability) |
| Lab runner, skills and tool boundaries | separate lab | [Lab contracts](./agent-execution-engine.md#component-contracts) |

## Capability map

| Epic | Product module | Governing design |
| --- | --- | --- |
| E01 Trusted Professional Profile | `profile` | AD-2, AD-4 |
| E02 Trusted Job Discovery | `discovery` | AD-1–AD-3, AD-6 |
| E03 Explainable Match and Shortlist | `matching` | AD-3, AD-4, AD-6 |
| E04 Reviewed Application Packet | `packets` and `policy` | AD-2, AD-4–AD-6 |
| E05 Manual Tracking and Recovery | `tracking` and `policy` | AD-2, AD-3, AD-5 |

See [requirement traceability](./product-contracts.md#requirement-traceability) for every requirement in the approved companion.

## Explicitly deferred decisions

- **E02:** Provider and quota are selection gates, pending permission and useful market coverage; implement the manual path independently. No scraping fallback.
- **E01/E04:** Exact field schema, parser limits, retention defaults, document layouts or additional import/export formats follow safe fixture tests and the user workflow. No new format is silently accepted.
- **E03/E04:** Choose local model tags and tune budgets after timing the baseline and checking accuracy on target hardware. Escalate to human review, not an external model.
- **Future only:** No Playwright adapter, application queue, graph checkpoint schema in the product, or automatic submission contract. A future browser design would require a separate permission and approval review.

## Open questions

No unresolved decision prevents documenting the architecture. Before using real data, the builder must verify the target Windows volume and ACLs meet the protected-storage contract. If that deployment cannot be verified, stay on synthetic data until an approved encrypted-store alternative passes the same acceptance tests.
