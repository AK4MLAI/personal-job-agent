---
title: Personal AI Job Discovery and Application Automation Agent — PRD
template: prd
version: 1.4.0
status: final
created: "2026-12-29"
updated: "2026-12-29"
sources:
  - "../brief-personal-ai-job-agent/brief-personal-ai-job-agent.md"
companions:
  - mvp-functional-requirements.md
---

# Personal AI Job Discovery and Application Automation Agent — PRD

## Table of Contents

- [Problem and users](#problem-and-users)
- [OKRs](#okrs)
- [Scope and non-goals](#scope-and-non-goals)
- [Invariants](#invariants)
- [Shared nouns and seams](#shared-nouns-and-seams)
- [Journeys](#journeys)
- [Epic map](#epic-map)
- [Deferred decisions and risks](#deferred-decisions-and-risks)

## Problem and users

This PRD turns the [approved Product Brief](../brief-personal-ai-job-agent/brief-personal-ai-job-agent.md) into delivery outcomes and boundaries. The [MVP functional requirements](./mvp-functional-requirements.md) are part of this PRD and hold the testable behavior for each capability.

The first user is one job seeker who must reconcile listings, decide whether a role fits, prepare a truthful application, and remember what happened after applying. Alerts plus a spreadsheet and a drafting tool can already do much of this. The MVP must reduce the work of reconciling those tools without introducing misleading matches, invented credentials, or accidental disclosures. Recruiters, team workflows, and high-volume outreach are not the audience.

## OKRs

**Pilot protocol:** The product owner labels approximately 20 source observations before grading, including actual duplicates, a similar but distinct requisition, open and closed jobs, unavailable or conflicting freshness evidence, and roles with both unknowns and confirmed gaps. Label identity and freshness against employer/ATS evidence when available and adjudicate profile relevance with the user. Retain the expected labels and denominators. For speed, compare the same set of at least five viable roles using equivalent confirmed profile information in the current manual workflow and MVP; alternate which workflow goes first. Time active work from listing to a user-reviewed packet, including correction time. Use local timings and outcome counts, not personal contents or external telemetry.

The three bands below are **proposed pilot targets**, not measured results or previously approved thresholds. The owner records the manual baseline and confirms or revises the bands **before** collecting graded MVP results. Each comparison uses the same denominator in all bands. An unexercised denominator is inconclusive, not a pass.

| Key result | Baseline | Passable | Good | Excellent | Evidence and owner |
| --- | --- | --- | --- | --- | --- |
| **OKR-1 — Trustworthy discovery:** Correct freshness classification across the labeled opportunities; visible handling of duplicate pairs. | Measure during the manual pass. | At least 90% exact freshness labels and 75% of true duplicate pairs grouped or flagged for review. | At least 95% freshness and 90% duplicate coverage. | 100% on both. | Product owner audits one result per labeled opportunity and each labeled duplicate pair after discovery (E02). Count false merges separately; any false merge holds the pilot. |
| **OKR-2 — Useful match decisions:** Shortlist/dismiss/review verdict agrees with user adjudication and material reasons have usable evidence. | Measure against the user's current triage. | At least 80% of distinct evaluated opportunities satisfy both. | At least 90%. | At least 95%. | Product owner checks verdict and reasons against listing excerpts and confirmed profile claims (E01–E03). Count unknowns incorrectly shown as confirmed gaps and cases excluded merely because data is missing; either error holds the pilot. |
| **OKR-3 — Faster truthful preparation:** Percentage reduction in median active minutes to a reviewed packet, using the same roles for both workflows. | Median active minutes from the timed manual pass. | At least 10% lower. | At least 20% lower. | At least 30% lower. | Product owner subtracts the MVP median from the manual median and divides by the manual median; include correction effort in both (E01, E03, E04). Audit every factual claim in the reviewed pilot packets; any fabricated or unsupported claim holds the pilot. |
| **OKR-4 — Reliable recovery:** Recovered scenarios in which the last saved version and correct tracking state are visible, with no false confirmation, duplicate send, or loss of reviewed work. | Record outcomes of the equivalent manual interruption exercises where applicable. | All required scenarios pass. | Passable plus all cases pass after an app restart. | Good plus all cases pass after a second interruption and resume. | Product owner runs interruption after packet save, changed profile after packet review, unknown submission, and repeat-intent scenarios (E04, E05). No live submission is required for the pilot. |

**Release decision:** Ship the personal MVP only when each result meets its Passable band and the guardrails hold. Verify zero unapproved disclosures or submissions and zero unauthorized portal automation in normal, failure, and denied-consent scenarios. Application volume is not a success measure.

## Scope and non-goals

- **MVP:** Confirmed profile and history; one permitted discovery API and manual listing import; normalized listings with identity and freshness evidence; explainable matching and a shortlist; tailored résumé, optional cover letter, reviewable/versioned application packet; manual application tracking and local draft recovery. The user operates the portal.
- **Later, with evidence and permission:** Additional feeds if coverage is insufficient; supervised prefill, parsing correction, and multi-page form recovery only on allowed portals; consider agent-executed final actions only with destination-specific approval for an exact, reviewed application.
- **Separate learning track:** A custom Agent Execution Engine, dynamic skill discovery, subagent delegation, and LangGraph are not MVP backlog items or release gates. The independent track can explore bounded tool calls and scoped context first, then compare skill reuse, delegation, and graph-based recovery as real workflows warrant.
- **Never in scope:** Unattended or bulk applications, fabricated claims, bypass of access controls, or automation without authorization. This PRD does not choose a runtime, database, integration protocol, or systems architecture.

## Invariants

- **INV-1 — Confirmed claims only:** Outputs must distinguish confirmed, disputed, unknown, and explicitly missing facts. No generated résumé or letter may present an unconfirmed, superseded, or fabricated fact as true.
- **INV-2 — Evidenced job state:** Preserve source observations. Merge only with strong identity evidence or explicit user adjudication of identity. Employer/ATS evidence takes precedence for availability. Use only open, closed, or unverified; no closure inferred merely from age or a failed lookup.
- **INV-3 — Local personal data:** Store personal data locally by default; no personal data, documents, or secrets in external model calls or telemetry. Use the permitted discovery source only for non-identifying searches.
- **INV-4 — Separate consent gates:** Require an explicit decision before a personal-data disclosure and a separate one before final submission. Consent applies to the actual recipient, target role, answers, and artifact version; material changes invalidate it. The MVP does not transmit application data or submit on the user's behalf.
- **INV-5 — No unsafe retry:** Do not infer submission from a draft, export, or portal handoff. An uncertain submission remains unresolved until checked; never retry it or send a duplicate automatically.
- **INV-6 — Permitted access only:** The product must not automate a portal without authorization, bypass a control, or send user data to an unexpected recipient.
- **INV-7 — Orchestration-independent controls:** Product capabilities must work without the experimental runtime. Model-driven suggestions, replaceable adapters, and future delegated tasks cannot bypass confirmation, permission, disclosure, or state-transition rules.

## Shared nouns and seams

| Noun | Meaning and important states | Authoritative record |
| --- | --- | --- |
| Profile claim | A versioned career fact or explicit gap, with evidence and a confirmation decision; proposed, confirmed, disputed, or superseded. | Local master profile and confirmation history. |
| Source observation | One source's report of a job, with provenance and observation time; retained even if linked to another observation. | Source supplies the fact; discovery retains its local copy. |
| Opportunity | One adjudicated job identity with one or more observations; open, closed, or unverified. | Local identity record; employer/ATS evidence governs availability. |
| Match assessment | A dated evaluation against a particular opportunity and profile revision; current or stale. | Local matching history and linked evidence. |
| Application packet | One role, reviewed materials, known destination, and open items; draft, reviewed, or review needed. | Local versioned preparation record. |
| Application attempt | A user-recorded external attempt; planned, submission unknown, confirmed submitted, confirmed not submitted, or withdrawn. | Local tracking records what the user knows; a portal or receipt may substantiate it. |

```mermaid
flowchart LR
    S[Source observations] --> O[Opportunity]
    O --> M[Match assessment]
    P[Confirmed profile claims] --> M
    M --> A[Application packet]
    A --> T[Application attempt]
```

| Seam | What crosses and who controls it |
| --- | --- |
| Discovery provider → discovery product | Provider returns public listing data for a permitted non-identifying search; product owns normalized identity, evaluation, and shortlist decisions. |
| User ↔ local product | User imports records, confirms facts, reviews versions, and records outcomes. Product preserves state and distinguishes suggestions from authorized actions. |
| User ↔ employer/ATS | Product can present a validated destination and local documents. User operates the portal, controls disclosure and submission, and brings back any receipt or confirmed outcome. |
| Optional model or future orchestrator ↔ product capabilities | A bounded request and an advisory result or explicit failure. Stable input/result contracts and durable work status let the coordinator change without duplicating persistence or policy. No orchestrator receives automatic authority over profile mutations, outbound data, or portal actions. |

## Journeys

| Journey | Start to finish |
| --- | --- |
| **UJ-1 — Confirm a usable profile** | The user enters facts or imports a résumé (E01), checks what supports each claim, resolves material conflicts, and ends with a known confirmed revision that can be used downstream. |
| **UJ-2 — Decide which jobs to pursue** | The user discovers or imports jobs (E02), inspects identity, source conflicts and freshness, then uses evidence-backed assessments to shortlist, defer, or dismiss opportunities (E03). |
| **UJ-3 — Prepare, apply and recover** | The user reviews a versioned packet for one role (E04), operates the employer portal personally, and records the outcome (E05). When interrupted, they resume from the last saved packet and reconcile any uncertain submission before another attempt. |

## Epic map

**Start with E01**: discovery can run independently, but match explanations and document truthfulness cannot be validated until there is a known profile revision. The map identifies product capabilities, not a delivery schedule.

### E01 — Trusted professional profile

The user manages career claims and preferences, confirms or disputes sourced facts, and can see historical changes. Success: an imported date conflict cannot silently become a confirmed fact. Supports OKR-2 and OKR-3; no upstream epic. [Profile requirements](./mvp-functional-requirements.md#professional-profile).

### E02 — Trusted job discovery

The user gets normalized, attributable opportunities from one permitted API or manual import, with conservative deduplication and freshness. Success: a stale syndicated job does not override explicit employer closure. Supports OKR-1; no upstream epic. [Discovery requirements](./mvp-functional-requirements.md#job-discovery).

### E03 — Explainable match and shortlist

The user sees whether a role is worth pursuing and why, can defer unknowns, and can manually shortlist. Success: missing evidence stays unknown rather than becoming a rejection or a claimed skill. Supports OKR-2 and OKR-3; needs E01 and E02. [Matching requirements](./mvp-functional-requirements.md#job-matching).

### E04 — Reviewed application packet

The user prepares and returns to role-specific materials based on the confirmed profile. Success: a change to a material fact or attachment invalidates the affected prior review without erasing the saved version. Supports OKR-3 and OKR-4; needs E01 and E03. [Preparation requirements](./mvp-functional-requirements.md#application-preparation).

### E05 — Manual tracking and recovery

The user records what happened outside the app and can see prior attempts before acting again. Success: an interrupted submit stays unknown until the user checks and resolves it. Supports OKR-4; needs E02 and can link E04 packets. [Tracking requirements](./mvp-functional-requirements.md#application-tracking).

[Privacy and security requirements](./mvp-functional-requirements.md#privacy-and-security) apply across all five epics.

## Deferred decisions and risks

| Decision | Owner and revisit condition |
| --- | --- |
| **OQ-1 — Initial feed:** Which permitted API covers the target market adequately? | Product owner with E02, before choosing a provider. Review allowed use, coverage, and freshness; do not expand MVP scope to compensate without evidence. |
| **OQ-2 — Pilot bands:** Are the proposed bands meaningful against the actual baseline? | Product owner, after the manual baseline and before the graded run. Do not tune thresholds on graded results. |
| **OQ-3 — Retention defaults:** How long should the app keep unneeded imports and drafts? | Product owner with E01/E04, before selecting defaults. Explicit local deletion and protection are already in scope. |

Main risks are thin source coverage, incorrect merges, an apparently confident but unsupported match, and preparation work shifting into manual correction. Use manual import, conservative identity, traceable claims, and the pilot counter-metrics to expose them. Treat draft recovery and privacy as delivery conditions; evaluate advanced orchestration independently so it cannot delay a useful product.
