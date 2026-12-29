---
title: Personal AI Job Agent — Architecture Decision Records
status: final
created: "2026-12-29"
updated: "2026-12-29"
sources:
  - "./arch-spine-personal-ai-job-agent.md"
  - "../prd-personal-ai-job-agent/prd-personal-ai-job-agent.md"
---

# Architecture Decision Records

Decisions implement the approved product boundaries. The new technology choices are recommended design baselines, not claims of approval, installed versions, or measured performance. Reopen a choice when its trigger occurs.

## ADR-1 — Deployment and interface

- **Context:** One local user and five related capabilities share policy and persistence.
- **Decision (AD-1):** One Python modular monolith with in-process typed commands and a prompt-driven local CLI; keep the lab separate. Use the CLI for the first timed usability pilot and expose no listening application service.
- **Alternatives and trade-offs:** Separate services add cross-process failures, authentication and recovery cost without a scaling need. A local web/desktop UI can improve packet review but adds an interface stack; keep product commands UI-independent. Putting the lab in the product simplifies reuse at first but creates a release coupling the PRD forbids.
- **Evidence and revisit:** Test product install/run without the lab (INV-7) and end-to-end packet prep against the 10%/20% OKR-3 bands. If interaction overhead is the bottleneck, add a thin local UI before changing deployment topology.

## ADR-2 — Storage and encryption

- **Context:** Confirmed revisions, drafts and attempts require consistency and at-rest protection (INV-1, INV-3, INV-5).
- **Decision (AD-2):** Use SQLite with short transactions, app-owned revisions and bounded DB-managed document bytes. Windows-first, require a verified encrypted volume such as [BitLocker](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) plus private ACLs for the data, journals, snapshots, and temp path. Use the OS credential store for provider secrets.
- **Alternatives and trade-offs:** JSON files reduce setup but complicate atomic multi-record changes and referential integrity. A DB server adds an unnecessary service. SQLCipher on an unverified volume can protect database pages independently but adds bundling, key management, and separate temp/export protection; use it only after validating an equivalent full storage boundary. Plain SQLite is not equivalent. A rollback journal favors simple single-user operation; [WAL](https://www.sqlite.org/wal.html) improves some read/write concurrency but adds checkpoint and sidecar management.
- **Evidence and revisit:** Fault-test save/restore and interruption for OKR-4 Passable and Good, and inspect all app paths for REQ-25. Revisit on unavailable volume protection, measured contention, or substantially larger artifacts. No real-data fallback to a plain store.

## ADR-3 — Identity and freshness

- **Context:** The same listing can have many copies; similar jobs can be distinct. An accessible site or a fresh aggregator timestamp does not establish an open requisition.
- **Decision (AD-3):** Stable observations with reversible membership, exact strong-evidence linking, explicit conflict review, and an independent authority-aware freshness evaluator.
- **Alternatives and trade-offs:** Fuzzy auto-merge reduces review but risks lost jobs and hidden attempts. Treating each portal copy as a separate job avoids false merges but loses history and adds work. A global source-ranking score obscures individual conflicts; field-specific evidence prioritization is more explainable but leaves more jobs unverified.
- **Evidence and revisit:** Audit at least the PRD's 90%/95% freshness and 75%/90% duplicate bands with a zero-false-merge gate (OKR-1, INV-2); test prior-attempt visibility after split (INV-5). Revisit similarity heuristics when missed duplicates are quantified, not the strong-evidence rule.

## ADR-4 — Rules, models, and document generation

- **Context:** The best draft must be truthful and traceable, including when a local model fails.
- **Decision (AD-4):** Rules own match states and hard filters. Optional local Ollama schema output suggests interpretation and phrasing; approved evidence slots and a deterministic renderer own facts, with review of the exact document.
- **Alternatives and trade-offs:** Rules alone are cheap, testable and predictable but miss semantic adjacency and writing assistance; keep that fallback. Model-only ranking or free-form resume generation handles nuance at the cost of misleading confidence and unsupported claims. A hosted model might improve speed or quality but violates the local-data boundary. Markdown-only output is easier, but a local DOCX is more usable for application packets.
- **Evidence and revisit:** Compare the rule baseline and local-assisted mode on 80%/90% correctly evidenced match decisions and 10%/20% time savings (OKR-2/3), with no unknown-as-gap error or unsupported assertions. Measure elapsed time including retries and human corrections. If local assistance does not help, keep the simple flow; do not weaken INV-1 or INV-3.

## ADR-5 — Handoff and recovery

- **Context:** Reviewing a resume does not approve disclosing it. Local state cannot prove a portal received an application.
- **Decision (AD-5):** A reviewed local export and manual handoff are separate product actions. A handoff grant binds exact destination, role and version; the user independently submits or stops at the portal. Commit attempt history locally and keep uncertain outcomes until reconciled.
- **Alternatives and trade-offs:** Browser prefill reduces typing but can transmit data before final submit; no browser integration in the MVP. A queued external submit creates unresolved side-effect/retry problems and is out of scope. Overwriting a single attempt status is simpler but loses the distinction between draft, unknown, and checked changes.
- **Evidence and revisit:** Exercise stale grants, declined disclosures, restarts, ambiguous attempts, explicit reconciliation and reapplication (OKR-4 Passable and Good; INV-4–INV-6). Revisit only an authorized assisted workflow proposal; do not add automatic submission to this design.

## ADR-6 — Observability

- **Context:** Need local timings, recovery and failure diagnostics without collecting job seeker data.
- **Decision (AD-6):** Emit closed, typed metadata to a local sink, with optional self-hosted Opik mirroring that schema over loopback. No SDK auto-instrumentation of model, HTTP, or document calls.
- **Alternatives and trade-offs:** Console logs alone minimize dependencies but make duration and failure analysis harder. Full prompt traces, redacting after ingestion, or hosted SaaS diagnostics are easier to inspect but risk collecting protected data. Separate local Opik may be useful for learning but is never required to operate.
- **Evidence and revisit:** Inject synthetic sensitive strings in bodies, routes and exceptions; assert their absence in logs, traces, and outbound traffic. Preserve measurable OKR-1–OKR-4 counts, times and interruption outcomes without personal fields (INV-3). Add metadata only after checking its minimization and usefulness.

## ADR-7 — Agent runtime and future graph

- **Context:** The educational objective is to see how execution mechanics work without making them MVP prerequisites.
- **Decision (AD-7):** Implement the lab's own bounded Python loop and manifests first; separate session/checkpoint data and give agents only expressly registered, scoped tools. Use LangGraph as a later alternative runner behind the same contracts if its durable pauses and branching pay off.
- **Alternatives and trade-offs:** Starting with a framework makes graph primitives available but hides the mechanics the user wants to study. An unconstrained agent loop or executable plugins accelerate experiments but weaken repeatability and control; declarative skills still teach activation, composition and delegation. Keeping a custom loop indefinitely can raise maintenance cost once multi-pause flows are common.
- **Evidence and revisit:** Measure replay, timeouts, permission denial and artifact scope on synthetic fixtures; run the product acceptance suite without the lab (INV-7). Any later coordinator must preserve every product guardrail and must not make the PRD Passable/Good bands harder to meet.
