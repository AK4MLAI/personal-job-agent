---
title: Personal AI Job Agent — MVP Backlog for Review
status: approved
sources:
  - "../brief-personal-ai-job-agent/brief-personal-ai-job-agent.md"
  - "../prd-personal-ai-job-agent/prd-personal-ai-job-agent.md"
  - "../prd-personal-ai-job-agent/mvp-functional-requirements.md"
  - "../arch-spine-personal-ai-job-agent/arch-spine-personal-ai-job-agent.md"
  - "../arch-spine-personal-ai-job-agent/product-contracts.md"
  - "../arch-spine-personal-ai-job-agent/architecture-decision-records.md"
  - "../arch-spine-personal-ai-job-agent/agent-execution-engine.md"
---

# Personal AI Job Agent — MVP Backlog for Review

**Approved for creating implementation stories (2026-12-29).** This backlog records the agreed split and acceptance contracts. It does not create active BMAD tickets or authorize starting implementation. The [approved PRD](../prd-personal-ai-job-agent/prd-personal-ai-job-agent.md) and its [functional requirements](../prd-personal-ai-job-agent/mvp-functional-requirements.md) define what ships. The [architecture spine](../arch-spine-personal-ai-job-agent/arch-spine-personal-ai-job-agent.md), [product contracts](../arch-spine-personal-ai-job-agent/product-contracts.md), and [decision records](../arch-spine-personal-ai-job-agent/architecture-decision-records.md) constrain how. The [brief](../brief-personal-ai-job-agent/brief-personal-ai-job-agent.md) supplies the pilot intent; the [agent lab](../arch-spine-personal-ai-job-agent/agent-execution-engine.md) is an exclusion, not a dependency.

## Epic validation

No epic needs to move, split, or expand. The repository has planning material and BMAD setup, not existing application code to migrate. The five PRD epics form one local-first product.

| Approved epic | Boundary and outcome to demonstrate | Pilot measure and owning stories |
| --- | --- | --- |
| E01 — Trusted Professional Profile | `profile` owns facts, provenance, confirmation, revisions, and profile data deletion. Other modules receive read-only projections. An imported conflict never becomes a fact by itself. | Supports OKR-2 and OKR-3: confirmed snapshot and pilot claim references from S1.1–S1.3. |
| E02 — Trusted Job Discovery | `discovery` owns source observations, reversible identity, and evidence-based freshness. It can find/import jobs without a profile. No portal automation or second API. | Owns OKR-1: freshness accuracy, duplicate coverage, and false merges from S2.1–S2.3. |
| E03 — Explainable Match and Shortlist | `matching` reads eligible facts and opportunities. It owns reasoned recommendations and user shortlist choices, not profile confirmation or identity. | Owns OKR-2: adjudicated fit and evidence; count unknown-as-gap and missing-data exclusion errors in S3.1. S3.2 compares optional assistance. |
| E04 — Reviewed Application Packet | `packets` owns truthful documents, exact review, export, revision history, and saved drafts. No export or review grants authority to disclose. | Owns OKR-3 timings and unsupported-claim checks; contributes packet recovery to OKR-4. S4.1–S4.3 cover the baseline. S4.4 evaluates optional assistance. |
| E05 — Manual Tracking and Recovery | `tracking` records what the user reports, guards against duplicate attempts, and supplies the repeat check to `policy` for manual handoff. No browser control or submit command. | Owns attempt-side OKR-4: persistence, reconciliation, prior-attempt visibility, and safe repeat behavior from S5.1–S5.3. |

## Requirements and architecture reconciliation

| Finding | Backlog treatment |
| --- | --- |
| **Ordering gap:** The PRD's E04 map lists profile and matching as dependencies, but disclosure control (REQ-23) explicitly needs the prior-attempt safeguard (REQ-21) in E05. The architecture puts the handoff at the `packets`/`tracking`/`policy` boundary. | Keep local packet review and export in E04. Pin the integrated handoff in S5.3 to the reviewed-export and repeat-check stories. Do not make E04 and E05 wait on each other as whole epics. |
| **Two approvals are not two app buttons.** The PRD requires consent before disclosure and a separate final-submit decision. The architecture leaves the latter entirely to the human on the portal and exposes no submit operation. | Test the exact app disclosure grant and the absence of any outbound application request. A portal click or outcome is never inferred from approval, export, or copying a link. |
| **An auditable history is not an immutable backup forever.** The profile and attempt requirements retain versions, while deletion must remove app-managed copies and invalidate dependent evidence. | Split deletion by record ownership, with one guarded persistence contract. Test affected caches and snapshots as well as visible rows, and account for externally managed copies explicitly. |
| **Manual evidence is not automatic verification.** A user may record evidence from an employer; a pasted listing or asserted URL alone does not establish an authoritative recipient, open status, or strong identity. | S2.1/S2.2 preserve source and check time; S5.3 stops on an unverified or changed destination. This does not add an employer lookup or ATS integration. |

No blocking scope contradiction found. The unresolved provider, retention defaults, and pilot thresholds are already deferred in the PRD; their gates are recorded below. The following guardrails apply to every story:

- **AD-1 — Local modular monolith; AD-7 — Separate learning engine:** No product import or dependency on the Agent Execution Engine, LangGraph, or Playwright. No microservices. Keep product capabilities available with Ollama off; S3.2 and S4.4 are conditional enhancements.
- **AD-2 — Protected local persistence:** Use synthetic fixtures until encryption and private filesystem permissions are verified for the real-data store, temporary files, and managed backups. Never fall back to unprotected private persistence.
- **AD-4 — Evidence-first model use; AD-5 — Manual handoff:** Models, imports, and skills cannot confirm a claim, mutate permissions, authorize disclosures, or submit. The user operates the portal.
- **AD-6 — Metadata-only observability:** Only allowlisted operational fields; no personal content, paths, URLs, secrets, prompts, or output in telemetry. Local verification does not require Opik.

## Dependency order

The dependency column names prerequisites, not all earlier stories. S1.1 owns the initial CLI and protected SQLite substrate in a working user journey. A shared substrate dependency does **not** make E02 depend on completion of E01 or on a real profile. Serialize changes to shared migrations, command wiring, and policy entry points if parallel work touches them; otherwise proceed by lane with synthetic fixtures.

| Order | Story | Owns | Needs |
| --- | --- | --- | --- |
| 1 | S1.1 — Save a confirmed local profile | E01 `profile`, shared storage | None |
| 2 | S2.1 — Import and verify a listing manually | E02 `discovery` | S1.1 |
| 3 | S2.2 — Resolve duplicate identity without losing evidence | E02 `discovery` | S2.1 |
| 4 | S3.1 — Explain fit and shortlist a role | E03 `matching` | S1.1, S2.2 |
| 5 | S4.1 — Review and export a truthful resume | E04 `packets` | S3.1 |
| 6 | S5.1 — Record and correct a manual attempt | E05 `tracking` | S2.2 |
| 7 | S1.2 — Import a resume and resolve conflicting claims | E01 `profile` | S1.1 |
| 8 | S1.3 — Correct or delete previously used profile evidence | E01 `profile` + `policy` | S1.2 |
| 9 | S4.2 — Recover, revise, or delete a saved packet | E04 `packets` + `policy` | S1.3, S4.1 |
| 10 | S4.3 — Add or skip a grounded cover letter | E04 `packets` | S4.2 |
| 11 | S5.2 — Reconcile uncertainty before attempting again | E05 `tracking` | S5.1 |
| 12 | S5.3 — Approve an exact manual handoff | E05 `tracking` + `packets`/`policy` | S4.2, S5.2 |
| 13 | S2.3 — Search one permitted API | E02 `discovery` + source adapter | S2.2; provider gate |
| Conditional | S3.2 — Compare optional local match suggestions | E03 `matching` + local model adapter | S3.1; local inference gate |
| Conditional | S4.4 — Compare optional local drafting against the baseline | E04 `packets` + local model adapter | S4.3; shared local model adapter/isolation contract; local inference approval gate |

**First demonstrable MVP slice (stories 1–6):** On synthetic fixtures, confirm a profile, manually import and reconcile listing observations for a role, shortlist it with deterministic evidence, review and export a DOCX, and record a manually reported attempt. Run the CLI with Ollama stopped and outbound requests denied. The demo uses neither a real portal nor a provider credential. The **first runnable story** is the saved-profile slice; the **first complete user demo** is this manual-input loop. Neither substitutes for testing recovery, approval, deletion, and the required permitted API before release.

**Then:** Build profile correction/deletion, packet recovery/letter, and tracking reconciliation/handoff. A selected source adapter can proceed once discovery identity is in place and permission is documented; its table position is not a dependency on the handoff. Optional local interpretation and drafting come after their deterministic counterpart and are not release blockers. Use the [PRD pilot](../prd-personal-ai-job-agent/prd-personal-ai-job-agent.md#okrs) with roughly 20 source observations, a manual timing baseline on at least five viable roles, representative duplicates and conflicts, and the required recovery cases. Confirm scoring bands before grading; zero false merges, fabricated claims, unknown-as-gap errors, missing-data-only exclusions, and unauthorized disclosures or submits remain gates.

## E01 — Trusted Professional Profile

### S1.1 — Save a confirmed local profile

**Owns:** `profile` and initial `entrypoints`/protected SQLite wiring. **Value:** One confirmed local source of career facts and preferences. **Needs:** None. **Refs:** REQ-01, REQ-02, REQ-04 (initial revisions), REQ-22, REQ-25 (storage baseline); AD-1, AD-2, AD-4, AD-6.

- **Given** a synthetic profile with a role/date, skill, credential, hard/soft preferences, and one explicitly confirmed gap, **when** the user saves it and explicitly confirms selected claims, **then** reopening shows the same values, provenance, confirmation times, and revision; the confirmed gap differs from an unset detail and unconfirmed facts are not eligible.
- **Given** invalid dates, a stale revision, or a simulated write failure, **when** saving, **then** the previous complete revision remains current and the user sees the reason, not a success message.
- **Given** real-data mode and an unverified data, temp, or backup path, **when** opening or saving private records, **then** reject it before access and do not create a plaintext fallback.
- **Given** synthetic records on the intended protected Windows deployment, **when** creating the DB, journal, temporary work and a managed snapshot, **then** verify the resolved paths are on an encrypted volume and their ACLs exclude other unprivileged users before clearing the real-data gate.

**Security/testing:** CLI round trip and restart, transaction-failure injection, protected-path pass/deny cases, and inspection of allowlisted local events. Exercise synthetic SQLite only until the storage gate passes. **Risk:** High; inspect app-managed temp and journal path handling separately from the CLI demonstration.

### S1.2 — Import a resume and resolve conflicting claims

**Owns:** `profile` and local parser adapter. **Value:** Reuse experience without copying inaccurate imports into the confirmed record. **Needs:** S1.1. **Refs:** REQ-02, REQ-03, REQ-04; AD-2, AD-4, AD-6.

- **Given** a TXT or DOCX fixture with a conflicting end date and new skill, **when** imported, **then** the date is disputed, the skill is proposed, and both show source evidence; neither is usable downstream until explicitly resolved.
- **Given** a conflict, **when** the user keeps, accepts, or corrects the fact against the current revision, **then** that decision and prior values are recorded, and unrelated confirmed claims stay eligible.
- **Given** an unreadable, malformed, or oversized document, **when** importing, **then** show a typed error, retain the earlier profile, make no external fetch, and allow manual entry.

**Security/testing:** Fixtures for all three resolutions and a hostile-document fixture with external references; confirm zero execution or requests and no document text in traces. **Risk:** High; check failure and concurrent-revision paths together.

### S1.3 — Correct or delete previously used profile evidence

**Owns:** `profile`, the shared deletion contract in `policy`, and profile evidence links consumed by `matching`/`packets`. **Value:** A corrected or withdrawn fact cannot quietly remain current in an application. **Needs:** S1.2. **Refs:** REQ-04, REQ-26 (profile/imports), REQ-25; AD-2, AD-4–AD-6.

- **Given** synthetic downstream references to a confirmed date and a separate unrelated fact, **when** the date is superseded or disputed, **then** history retains both revisions, the profile dependency check marks only the date references stale, and the unrelated reference remains eligible.
- **Given** an import is the only evidence supporting a fact, **when** the user confirms deletion after seeing its impact, **then** the source is gone from app-managed records/caches/snapshots and the claim cannot silently remain confirmed on that basis.
- **Given** a failed purge or restore attempt from an outdated snapshot, **when** affected data would remain or reappear, **then** report what remains and prevent silent restoration; note that external copies are not deleted.

**Security/testing:** Contract fixtures stand in for downstream consumers so E01 doesn't wait on other epics. Deletion and restore checks cover storage, provenance and stale dependencies, not just a missing CLI row. S4.2 proves integration with real assessments and packets. **Risk:** High; test a failed purge without including record contents in the error event.

## E02 — Trusted Job Discovery

### S2.1 — Import and verify a listing manually

**Owns:** `discovery` normalization, observation and freshness. **Value:** A credible local listing with uncertainty instead of made-up defaults. **Needs:** S1.1 for the CLI/store only. **Refs:** REQ-06, REQ-07, REQ-09, REQ-22; AD-1–AD-3, AD-6.

- **Given** copied listing text or a URL with missing salary/offset, **when** imported, **then** preserve source text and unknown fields, show unverified availability, and make no request to the URL.
- **Given** employer evidence the user checked, **when** they record its source and time, **then** an explicit acceptance or closure yields open or closed with a reason; an inconclusive recheck retains last known evidence without claiming closure.
- **Given** a timeout, missing feed row, or old posting with no current authoritative closure, **when** evaluating freshness, **then** never report closed on that basis; show unverified when the evidence is inconclusive, with the last check recorded.
- **Given** invalid or incomplete input, **when** importing, **then** identify what to correct or keep an explicit unverified draft; no false open result.

**Security/testing:** Run without a profile, network, or Ollama; use an injected clock and table tests for employer evidence and unknown fields. Capture local pilot freshness counts without logging raw listing content. **Risk:** Medium.

### S2.2 — Resolve duplicate identity without losing evidence

**Owns:** `discovery` identity resolver and membership projection. **Value:** One view of the same requisition without hiding distinct jobs or history. **Needs:** S2.1. **Refs:** REQ-07–REQ-09; AD-2, AD-3, AD-5, AD-6.

- **Given** two observations with the same verified namespaced requisition, **when** resolving identity, **then** one opportunity retains both sources and the reason; an explicit employer closure outranks an aggregator's active copy.
- **Given** current employer acceptance versus stale aggregator closure, or two unresolved conflicting authoritative observations, **when** evaluating freshness, **then** show open in the first case and unverified in the second; preserve the competing evidence in both.
- **Given** similar titles with distinct strong keys, or conflicting or unverifiable keys, **when** resolving identity, **then** do not auto-merge; show a candidate only when the evidence supports review.
- **Given** a mistaken merge, **when** the user splits it, **then** membership remains explainable, historical anchors survive, and uncertain linked records are flagged instead of reassigned silently.

**Security/testing:** Labeled positive/near-collision pairs, URL canonicalization that retains identity-bearing query data, membership undo and ambiguous-link projection; measure false merges and duplicate coverage. Actual attempts through aliases are tested in S5.1/S5.2. **Risk:** High; add a conflicting-strong-keys test where a second identifier happens to match.

### S2.3 — Search one permitted API

**Owns:** `discovery`, one source adapter, and egress policy. **Value:** Live permitted discovery without changing downstream job logic. **Needs:** S2.2 and provider gate. **Refs:** REQ-05, REQ-07, REQ-09, REQ-22, REQ-25 (provider secret); AD-1–AD-3, AD-6.

- **Given** an approved provider or contract fixture, **when** searching with generic criteria, **then** normalized observations show provider, source ID/URL, and observation time; a fixture adapter runs through the same downstream path.
- **Given** a disabled integration, missing credential, forbidden destination/redirect, rate limit, or partial page, **when** searching, **then** deny where needed or report the real partial/error status, retain prior evidence and never show a successful empty list for failure.
- **Given** a synthetic profile and test credential in the OS-protected store, **when** the adapter retrieves it and sends an approved request, **then** only generic search fields and provider authentication reach the exact approved origin; the credential is absent from YAML, generated project files and logs, and profile content is absent from telemetry.

**Security/testing:** Stub provider contract tests first, including pagination and timeouts; only a configured, approved endpoint may be used for live verification. Manual import remains available on an outage. **Risk:** High; inspect redirect handling for credential leakage across origins.

## E03 — Explainable Match and Shortlist

### S3.1 — Explain fit and shortlist a role

**Owns:** `matching`. **Value:** Make a reviewable shortlist decision even without a model. **Needs:** S1.1, S2.2. **Refs:** REQ-10, REQ-11, REQ-12, REQ-22; AD-3, AD-4, AD-6, AD-7.

- **Given** a job with required, preferred, and ambiguous criteria and confirmed, adjacent, missing, and explicitly absent profile facts, **when** assessed, **then** deterministic/manual classification cites listing excerpts and profile claims, preserving confirmed match, adjacent, unknown and confirmed gap distinctly.
- **Given** an explicit salary floor, **when** salary is missing versus known below it, **then** the first is an uncertainty, the second an explained deal-breaker. A preferred gap alone is not a hard exclusion, and a user override persists through reassessment without changing its evidence.
- **Given** otherwise equivalent suitable roles labeled open, closed, or unverified, **when** recommending next steps, **then** show each freshness state with its evidence, do not recommend immediate application to the closed role, and mark the unverified role for review.
- **Given** a fixture projection with a disputed or withdrawn claim, stale assessment, or unusable listing text, **when** opening the recommendation, **then** show review needed and do not credit the fact or turn missing evidence into a gap. The fixture tests the read contract without requiring S1.2 or S1.3.

**Security/testing:** Table tests for all evidence states and offline CLI demonstration; use labeled verdict/evidence counts for OKR-2. Assert no network call, no engine import, and no change to profile confirmation. **Risk:** High; test that an unavailable profile fact cannot produce a definitive dismissal by itself.

### S3.2 — Compare optional local match suggestions

**Owns:** `matching` and local model adapter. **Value:** Help interpret ambiguous job language without changing authority. **Needs:** S3.1 and local inference gate. **Refs:** REQ-10–REQ-12, REQ-22, REQ-25; AD-4, AD-6, AD-7. **Conditional;** product works without this story.

- **Given** a permitted loopback model with a bounded synthetic projection, **when** it proposes criteria or adjacent experience, **then** the validator accepts only supported excerpts and known IDs; deterministic rules still own the verdict.
- **Given** Ollama is off, over its deadline, or returns an injected instruction or unknown claim ID, **when** assessing, **then** show an explicit fallback to S3.1 and do not alter confirmed data, permissions, or shortlist intent.

**Security/testing:** Fake model and synthetic egress capture; compare verdict accuracy, error counts and time against the deterministic baseline before enabling assistance. No external model request or prompt capture. **Risk:** High; check that a malformed output cannot induce tool calls.

## E04 — Reviewed Application Packet

### S4.1 — Review and export a truthful resume

**Owns:** `packets` with the local DOCX renderer. **Value:** Get a ready-to-inspect document for one job without inventing a qualification. **Needs:** S3.1. **Refs:** REQ-13, REQ-15, REQ-16, REQ-22, REQ-25 (document path); AD-2, AD-4–AD-6.

- **Given** a role asking for an unsupported certification, **when** preparing a deterministic draft, **then** factual claims come from eligible revisions, the certification is not claimed, and the user can inspect each source and the exact document version before reviewing.
- **Given** a packet with an unverified apply URL and optional answers entered locally by the user, **when** reviewing it, **then** show the employer/role, destination and verification state, listing freshness, included answers, exact attachments, and unresolved items. Allow the user to record corroborating employer evidence and check time to confirm the destination; a pasted link alone stays unverified.
- **Given** unresolved factual content or a profile revision changed after the draft, **when** requesting review/export, **then** withhold ready status or export and show the reason. A missing recipient blocks handoff, not local preparation.
- **Given** the exact current reviewed version and an approved local path, **when** exporting, **then** the DOCX matches the reviewed bytes; neither consent to disclose nor submitted status is recorded.

**Security/testing:** Read emitted DOCX and compare its hash and factual slots to reviewed evidence; test denied paths and known stale revision. Measure time from listing to reviewed packet, including correction time. **Risk:** High; inspect outbound traffic during prepare/review/export to prove no application payload left.

### S4.2 — Recover, revise, or delete a saved packet

**Owns:** `packets` and protected persistence/deletion. **Value:** Resume work without losing reviewed versions or acting on outdated information. **Needs:** S1.3, S4.1. **Refs:** REQ-04 (packet invalidation), REQ-15–REQ-17, REQ-25, REQ-26 (drafts/documents); AD-2, AD-4–AD-6.

- **Given** a successfully saved packet and an interrupted later edit, **when** reopening after a restart, **then** restore the exact last committed document selections and open review items; do not claim unsaved work was recovered.
- **Given** a reviewed packet and assessment that use a now-stale claim, or a material edit to a packet answer, attachment, or recipient, **when** reopening or saving the packet, **then** preserve the old version as history and require re-review and fresh disclosure consent. A stale assessment is not shown as current. A failed export reports whether a local file may already exist without silently substituting a version.
- **Given** a draft the user decides to delete, **when** deleting it, **then** remove app-managed versions, caches, and affected snapshots or report remaining copies; no promise covers user-managed exports.

**Security/testing:** Restart/fault injection before and after commit, partial export, stale approval, and deletion/restore checks. Record OKR-4 outcomes without document contents. **Risk:** High; test a committed snapshot followed by an aborted save and a second restart.

### S4.3 — Add or skip a grounded cover letter

**Owns:** `packets`. **Value:** Add job-specific material only when the user wants it. **Needs:** S4.2. **Refs:** REQ-14–REQ-16, REQ-22; AD-2, AD-4, AD-5.

- **Given** a request for a letter and eligible evidence, **when** drafting without Ollama, **then** use the verified employer/role and confirmed factual slots; user supplies any motivation not supported by the profile.
- **Given** a skipped letter, a render failure, or unsupported text, **when** reviewing the packet, **then** a valid resume-only packet remains usable without the letter; including or replacing a valid letter requires review of the new version.

**Security/testing:** Test both paths and exact attachment contents in the local packet, plus a regression test ensuring the resume export does not require a letter or a model. **Risk:** Medium.

### S4.4 — Compare optional local drafting against the baseline

**Owns:** `packets` and the local model port. **Value:** Try phrasing assistance without outsourcing truth or review. **Needs:** S4.3, the [shared local model adapter contract](../arch-spine-personal-ai-job-agent/product-contracts.md#component-contracts) and its [isolation controls](../arch-spine-personal-ai-job-agent/product-contracts.md#security-and-privacy-controls), and the local inference approval gate. Match suggestions are not a prerequisite. **Refs:** REQ-13–REQ-16, REQ-22, REQ-25; AD-4–AD-7. **Conditional;** product works without this story.

- **Given** approved evidence slots and a bounded local model, **when** it proposes selection, ordering, or wording, **then** accept only validated content; the renderer still owns factual values and the user reviews exact bytes.
- **Given** unsupported claims, changed evidence, malformed output, deadline expiry, or no model, **when** drafting, **then** flag or reject the proposal, keep the last saved version, and offer the deterministic/manual route without a remote call.

**Security/testing:** Run drafting against a fixture adapter with match suggestions absent or disabled. Compare manual and local-assisted review time and unsupported-claim counts; inspect model input for excluded contact fields, unrelated facts and secrets. **Risk:** High; check that a valid-looking citation cannot smuggle an unsupported factual value into an export.

## E05 — Manual Tracking and Recovery

### S5.1 — Record and correct a manual attempt

**Owns:** `tracking`, using discovery's identity projection. **Value:** Remember a real attempt even if there was no assistant-generated packet. **Needs:** S2.2. **Refs:** REQ-18, REQ-19, REQ-24, REQ-25, REQ-26 (attempts/receipts); AD-2, AD-3, AD-5, AD-6.

- **Given** a synthetic job applied to outside the app and no packet, **when** recording a reported outcome and optional local receipt, **then** a dated attempt survives restart and both duplicate source observations show the same history.
- **Given** an incorrect outcome, ambiguous job identity, or failed update, **when** correcting or linking, **then** append a correction only after a valid commit, preserve history on failure, and never guess the role or infer submission from export.
- **Given** the user explicitly deletes an attempt or receipt, **when** it has local managed copies, **then** show the history impact, purge those copies or report leftovers, and do not claim deletion from the employer.

**Security/testing:** CLI integration with aliases and absent packet; receipt fixtures remain local and are not opened or followed as commands. Verify status persistence, controlled deletion, and no payloads in logs. **Risk:** High; test that a later identity split does not silently hide or relabel the attempt.

### S5.2 — Reconcile uncertainty before attempting again

**Owns:** `tracking` attempt state and repeat guard. **Value:** Avoid a duplicate when the portal may already have received the application. **Needs:** S5.1. **Refs:** REQ-19–REQ-21, REQ-24; AD-2, AD-3, AD-5, AD-6.

- **Given** the user reports a lost confirmation, **when** they record submission unknown and restart, **then** the state persists, a duplicate alias cannot start another in-app attempt, and no retry or portal request occurs.
- **Given** an unknown state, **when** the user supplies checked evidence, **then** record the checked outcome and basis; absent or contradictory evidence leaves it unknown. A confirmed prior submission requires an explicit reapplication reason; a distinct verified requisition is not a duplicate.
- **Given** prior attempt history or identity cannot be read confidently, **when** a repeat check runs, **then** fail closed with a review reason, not permission to proceed.

**Security/testing:** Fault injection and unknown-to-checked transitions, alias/different-requisition fixtures, and restart/repeat OKR-4 cases. **Risk:** High; test that an empty result due to a storage failure is distinguished from an empty history.

### S5.3 — Approve an exact manual handoff

**Owns:** `tracking` integration with `packets` and `policy`. **Value:** Inspect the recipient and exact data, then decide personally what to share and submit. **Needs:** S4.2, S5.2. **Refs:** REQ-15, REQ-16, REQ-18 (optional packet link), REQ-21–REQ-25; AD-2, AD-3, AD-5–AD-7.

- **Given** a current reviewed packet, user-recorded employer evidence for the recipient and apply destination, and an eligible repeat check, **when** the user explicitly inspects the exact HTTPS URL and host and confirms them with the recipient, role, answers and attachment versions, **then** record the scoped approval and expose only that reviewed URL for manual use. A pasted link alone is not verification. Record an attempt only through a later user command; any linked packet points to its exact revision.
- **Given** denied consent, an unverified destination, a changed exact URL, host, recipient or packet version, or an unresolved attempt, **when** requesting handoff, **then** deny it without disclosing anything or recording a submission. A change to the URL or recipient invalidates prior handoff approval and requires fresh review and explicit approval.
- **Given** an approved handoff, **when** the user leaves the app and proceeds manually, **then** the product does not contact or interact with the portal, follow arbitrary redirects, open or fill forms, upload data, capture credentials or submit. The product cannot guarantee where the browser goes after handoff; the user checks the destination before sharing and owns the final submission.

**Security/testing:** Use user-recorded employer evidence fixtures; check that a bare URL is denied and that changing only the URL (even on the same host) or only the recipient invalidates the grant. Verify zero portal requests or redirect lookups for approval, denial and stale review; check state changes between review and grant and no bypass through CLI entry points. **Risk:** High; inspect a changed recipient and attachment in the same transaction race case.

## Requirement-to-story traceability

IDs refer to the [approved functional requirements](../prd-personal-ai-job-agent/mvp-functional-requirements.md). Conditional stories add variations to already-covered requirements; none is the sole owner of a release requirement.

| Requirement and handle | Stories proving it |
| --- | --- |
| REQ-01 — Master profile | S1.1 |
| REQ-02 — Claims and provenance | S1.1, S1.2 |
| REQ-03 — Import and resolve conflicts | S1.2 |
| REQ-04 — Revision history | S1.1 (first revision), S1.2 (resolution), S1.3 (downstream invalidation), S4.2 (packet behavior) |
| REQ-05 — Permitted source adapter | S2.3 |
| REQ-06 — Manual listing import | S2.1 |
| REQ-07 — Common job record | S2.1 (manual), S2.2 (identity fields), S2.3 (API) |
| REQ-08 — Evidence-based identity | S2.2 |
| REQ-09 — Freshness and source reliability | S2.1 (evidence), S2.2 (source disagreement), S2.3 (provider failure) |
| REQ-10 — Job criteria | S3.1 |
| REQ-11 — Evidence states | S3.1 |
| REQ-12 — Explainable disposition | S3.1 |
| REQ-13 — Truthful tailored resume | S4.1 |
| REQ-14 — Optional cover letter | S4.3 |
| REQ-15 — Exact packet review | S4.1, S4.2, S4.3, S5.3 (target check) |
| REQ-16 — Versioned local export | S4.1 (allow), S4.2 (re-review/recovery), S4.3 (letter), S5.3 (approval binding) |
| REQ-17 — Recover interrupted drafts | S4.2 |
| REQ-18 — Manual attempt tracking | S5.1 (no link required), S5.3 (optional exact link) |
| REQ-19 — Application history | S5.1, S5.2 |
| REQ-20 — Submission uncertainty | S5.2 |
| REQ-21 — Prior attempt safeguard | S5.2, S5.3 |
| REQ-22 — Local-first data flow | S1.1, S2.1, S2.3, S3.1, S4.1, S4.3, S5.3 |
| REQ-23 — Explicit disclosure control | S5.3 |
| REQ-24 — User-only final submission | S5.1–S5.3 |
| REQ-25 — Sensitive data protection | S1.1 (store), S2.3 (credentials), S4.1/S4.2 (documents), S5.1/S5.3 (receipts/consent) |
| REQ-26 — Local deletion controls | S1.3 (profile/imports), S4.2 (packets), S5.1 (attempts/receipts) |

## Decisions and gates to settle

| Decision or check | Owner, timing and what it blocks |
| --- | --- |
| Split and first demo approved | Product owner approved creation of implementation stories on 2026-12-29. Starting implementation and clearing each story's gates are separate; no whole-epic readiness is implied. |
| Confirm protected Windows deployment | Builder, before reading/saving real data. Verify encryption and user-scoped permissions for storage, temp, journals and backups; if unavailable, retain the synthetic restriction. Does not block S1.1 synthetic implementation. |
| Select and authorize one provider (PRD OQ-1) | Product owner and E02 builder, before choosing a concrete adapter or sending requests in S2.3. Confirm terms, market coverage, allowed queries, origin, quota and credentials. Fixtures/manual work can proceed. |
| Set retention defaults (PRD OQ-3) | Product owner with E01/E04 before any automatic retention policy is implemented. Explicit safe deletion is in scope without inventing an expiry value. |
| Confirm pilot bands (PRD OQ-2) | Product owner after manual baseline and before graded pilot. This is a release evaluation gate, not a first-story blocker. |
| Verify local inference isolation and judge added value | Builder/product owner before optional S3.2/S4.4 are enabled with real data. Check loopback, no cloud egress, budgets and improvement on synthetic comparisons first. If the adapter or model is unavailable, keep the existing deterministic paths. |
