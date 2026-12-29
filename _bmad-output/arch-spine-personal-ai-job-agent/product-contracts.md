---
title: Personal AI Job Agent — Product Architecture Contracts
status: final
created: "2026-12-29"
updated: "2026-12-29"
sources:
  - "./arch-spine-personal-ai-job-agent.md"
  - "../prd-personal-ai-job-agent/mvp-functional-requirements.md"
---

# Product architecture contracts

Part of the [Architecture Spine](./arch-spine-personal-ai-job-agent.md). These are in-process contracts and ownership rules, not HTTP routes, implementation code, or a final SQL schema.

## Component contracts

| Owner and entry point | Validated input → outcome | Duties and exclusions |
| --- | --- | --- |
| Profile: `stage_import`, `confirm_claims`, `read_confirmed` | Local file reference and format → proposals, source spans and conflicts; user decision and expected revision → new profile revision; task scope → eligible claim projection. | Parse TXT or DOCX locally with file, decompression and resource limits; no macro or external reference execution. Manual entries retain user provenance. Date conflicts become disputed; confirm, correct, withdraw or retain explicitly. Revision commit and evidence eligibility change are atomic. |
| Discovery adapter: `search` | Non-identifying `SearchQuery`, authorized source, page and deadline → `SearchPage` with observations, continuation and explicit partial/failure status. | Adapter owns provider mapping, credential and bounded request behavior. Policy constructs the permitted request and validates destination; credentials are used only for that provider. No profile lookup, arbitrary URL fetching, or rights inferred from page visibility. |
| Discovery: `import_listing`, `ingest`, `adjudicate_identity`, `evaluate_freshness` | User text/link or adapter data → observation and opportunity; optional user identity judgment/evidence → new membership revision; observations with view clock → availability, reason and evidence. | Normalize fields without guessing; keep source attribution, raw field values and checked/observed time. Preserve applied jobs through corrections. Manual verification may record employer evidence; the property of being user-entered does not by itself make a statement authoritative. |
| Matching: `assess`, `set_shortlist_decision` | Opportunity revision, confirmed claims, typed preferences and policy revision → criterion evidence and recommendation; explicit user decision → shortlist state. | Required/preferred/unresolved criteria reference exact listing excerpts. Rules own verdict and hard filters. Adjacent evidence is not a confirmed match; lack of evidence is not a gap. User override changes the shortlist, not the analysis. |
| Local model: `suggest` | Operation name, minimum bounded projection, schema, model selection and deadline → validated suggestion or typed failure. | Ollama on verified loopback only. Never grants authority; no tool definitions in product prompts. Output passes semantic checks before use; timeout or invalid output activates a clearly labeled deterministic/manual path. |
| Packets: `prepare`, `review`, `export_local`, `prepare_handoff` | Target and dependency revisions → draft with exact documents and evidence links; expected version plus user review → reviewed revision; approved versions and verified local path → export receipt; user intent → disclosure check and destination summary. | Deterministic renderer produces exact DOCX bytes from validated content. Cover letters are optional. Reviewing neither discloses nor submits. Product returns the verified handoff URL only after policy grants it, with no personal data attached. |
| Tracking: `record_attempt`, `record_outcome`, `check_repeat` | User command, identity anchor, optional packet and user-provided evidence → dated attempt event; current membership → repeat decision or review needed. | Can work without an app packet. Reconcile unknown against evidence supplied by the user. No scheduling, submission, guessed outcome, or automatic browser recovery. |
| Policy and storage: `authorize_handoff`, `erase`, protected store operations | Exact reviewed context and explicit user decision → scoped grant or denial; record scope → deletion impact and completion; expected revision and operation ID → transaction result. | Policy is invoked by product commands, not delegated to a model. Scope request to exact product state and user intent; centralize protected path, egress and data lifecycle checks. |

## Data ownership and relationships

```mermaid
erDiagram
    PROFILE_REVISION }|--o{ CLAIM_REVISION : includes
    CLAIM_REVISION ||--o{ CLAIM_EVIDENCE : cites
    CLAIM_REVISION ||--o{ CONFIRMATION_EVENT : receives
    SOURCE_OBSERVATION ||--o{ MEMBERSHIP_EVENT : anchored_by
    OPPORTUNITY ||--o{ MEMBERSHIP_EVENT : groups
    OPPORTUNITY ||--o{ FRESHNESS_EVIDENCE : evaluated_from
    OPPORTUNITY ||--o{ MATCH_ASSESSMENT : evaluated_by
    PROFILE_REVISION ||--o{ MATCH_ASSESSMENT : grounds
    MATCH_ASSESSMENT ||--o{ CRITERION_EVIDENCE : explains
    OPPORTUNITY ||--o{ PACKET : has
    PACKET ||--|{ PACKET_REVISION : versions
    PACKET_REVISION }o--o{ DOCUMENT_REVISION : selects
    DOCUMENT_REVISION ||--o{ CLAIM_TRACE : grounds
    CLAIM_REVISION ||--o{ CLAIM_TRACE : supports
    PACKET_REVISION ||--o{ REVIEW_OR_GRANT : scoped_to
    OPPORTUNITY ||--o{ APPLICATION_ATTEMPT : addressed_by
    PACKET_REVISION o|--o{ APPLICATION_ATTEMPT : optionally_links
    APPLICATION_ATTEMPT ||--|{ ATTEMPT_EVENT : records
```

- **Profile:** Keep revisions of facts, provenance and confirmation decisions separately addressable. History is immutable except explicit deletion. Store evidence references rather than copying the whole profile into downstream artifacts. Store claim dependencies so a correction, dispute or deletion invalidates affected outputs, not unrelated ones.
- **Discovery:** Preserve every observation and its original fields. Store identity membership and manual merge/split decisions separately. Anchor downstream references to stable source evidence where possible; compute current membership and alias paths without rewriting past decisions, packet targets or attempts. If a split cannot safely assign an older record, surface it for reconciliation and fail closed for the handoff. Reachability status is evidence, not part of an identity key.
- **Matching:** Persist requirement priority, source excerpt, evidence classification, claim references and reasoning/version info. Pin assessment to opportunity, preference and profile revisions; changes make only affected decisions stale. Shortlist intent is independent and survives reassessment.
- **Packets and tracking:** Store selected bounded document bytes and hashes locally with their revision/claim trace. Pin reviewed contents and consent to exact versions; store referenced outcome evidence in protected state. Record attempt corrections as append-only events; distinguish user report from corroborating receipt. A receipt is evidence, not an executable file or URL to follow.
- **SQLite operations:** Turn on foreign keys; use a rollback journal with full synchronization initially and bounded lock wait. Use one unit of work for source reconciliation and revision commits; no transactions across provider/model calls. Use numbered transactional migrations and verified SQLite snapshots only to protected paths, never copying live DB files blindly. Store managed artifacts inside the DB initially to avoid file/row commit drift. Explicit deletion purges governed rows and managed caches, re-evaluates dependent claims, and removes affected app-managed snapshots; use secure deletion settings and protection for temp and journal files. Do not promise erasure of user exports, OS backups, SSD remnants or employer copies.

## Identity and evidence policies

| Decision | Product rule |
| --- | --- |
| Exact identity | Use a verified namespaced employer/ATS requisition ID or the same verified employer apply target. Canonicalize only documented tracking parameters; retain requisition-bearing path and query data. An explicit strong-key conflict blocks automatic linking even when another key matches. Source row keys identify observations, not necessarily cross-source identity. |
| Similarity | Employer/title/location/text similarity creates a candidate only. User adjudication creates reversible membership events with a reason; merge does not imply fresh, good fit or already applied. On split, preserve history and block uncertain references until adjudicated. |
| Freshness | Current credible evidence of accepting or no longer accepting applications wins over syndication; a verified expired deadline can support closure. Never promote a timeout, missing feed row, or old posting into closure. When a check is inconclusive, authoritative evidence has aged past the policy window, or sources conflict without resolution, show unverified with last known evidence separately. Use an injected clock and source-specific evidence metadata. |
| Match recommendation | Closed opportunities are not recommended for immediate application; unverified freshness and material unknown/adjacent must-haves call for review. Apply user hard constraints only when both sides are known. A confirmed gap can explain a negative decision; a preferred gap alone does not become a hard exclusion. No hiring-probability score. |
| Truthful documents | Renderer owns factual slots (employer, dates, certifications, responsibilities, outcomes, metrics and skills) from allowed evidence. Generation may reorder/select slots and propose bounded phrasing. Unsupported paraphrases and facts that fail validation stay as review items, not exportable claims. User verifies the resulting rendered text, not only the cited IDs. |

## Packet and attempt state

| Record | Allowed transitions and consistency |
| --- | --- |
| Packet revision | Draft → reviewed by explicit user action after validating current dependencies. Material edits yield a new draft/review-needed version; history never changes in place. A dependent revision change makes the reviewed version ineligible for export or handoff until re-review. Commit checks prevent validating one version and authorizing another. |
| Local export | Export only current reviewed bytes to an explicitly chosen safe offline path; write to a protected temporary sibling, verify the digest, then atomically move/replace with consent. Record the export only after writing succeeds. If a file exists but recording fails, report that exception and offer local reconciliation; never mark applied. |
| Handoff | Check prior attempts, verify recipient/role and exact packet/answer/artifact hashes, record explicit disclosure intent and the scope, then return only the reviewed HTTPS URL for the user to copy. Handoff is not submission authorization. No product browser request or portal interaction is required; subsequent manual acts and redirects are outside product control. |
| Attempt | Planned/user-recorded attempt → unknown or user-confirmed submitted/not submitted as appropriate; corrections are events, and withdrawal records a user-reported action. Unknown requires an explicit checked outcome and basis; confirmed submission requires a recorded reason before deliberate reapplication. Repeat checks use current identity and prior attempts even when the packet changed. |
| Recovery | Reopen the last durable local draft/assessment or attempt after restart. Revalidate changed evidence or identity before review/handoff. A lost portal response can be recorded only as unknown until the user verifies it with the employer; no resubmission probe. |

## Workflow sequences

### Profile import and confirmation

```mermaid
sequenceDiagram
    actor U as User
    participant P as Profile
    participant X as Local parser
    participant D as Protected SQLite
    U->>P: Import selected local resume
    P->>X: Validate and extract proposed claims
    X-->>P: Values and source references
    P->>D: Save proposals and record conflicts
    P-->>U: Show competing values and provenance
    U->>P: Confirm, correct, or keep current value
    P->>D: Check revision and commit decision
    D-->>P: New revision and invalidated dependencies
    P-->>U: Show confirmed and unresolved claims
```

### Job discovery

```mermaid
sequenceDiagram
    actor U as User
    participant J as Discovery
    participant A as Permitted source adapter
    participant D as Protected SQLite
    U->>J: Search public criteria or import a listing
    alt Permitted search
        J->>A: Validated generic search with quota and deadline
        A-->>J: Page, partial results, or typed failure
    else Manual import
        J->>J: Validate supplied data without fetching URL
    end
    J->>D: Store valid observations and evaluated evidence
    J-->>U: Opportunities plus freshness and any source error
```

### Job deduplication

```mermaid
sequenceDiagram
    actor U as User
    participant I as Identity resolver
    participant D as Protected SQLite
    I->>D: Find candidates by stable evidence keys
    alt Strong match without conflict
        I->>D: Append membership event
    else Ambiguous candidate
        I-->>U: Present separate opportunities and evidence
        U->>I: Adjudicate or keep separate
        I->>D: Append adjudication without rewriting history
    end
    I-->>U: Show current identity and any unresolved prior links
```

### Job matching

```mermaid
sequenceDiagram
    actor U as User
    participant M as Matching
    participant S as Profile and discovery projections
    participant L as Local model port
    U->>M: Evaluate opportunity
    M->>S: Read eligible evidence and pinned revisions
    opt Local interpretation needed and available
        M->>L: Request bounded criteria or adjacency suggestions
        L-->>M: Typed suggestions or failure
    end
    M->>M: Check excerpts and apply deterministic rules
    M-->>U: Evidence, recommendation and uncertainty
    U->>M: Optionally save a shortlist override
```

### Resume generation

```mermaid
sequenceDiagram
    actor U as User
    participant P as Packets
    participant M as Local model port
    participant D as Protected SQLite
    U->>P: Prepare draft for one opportunity
    P->>D: Read eligible facts and snapshot dependencies
    opt Local drafting requested
        P->>M: Request constrained selection or phrasing
        M-->>P: Proposal or typed failure
    end
    P->>P: Validate facts, render and attach provenance
    P->>D: Persist only against consistent revisions
    U->>P: Inspect actual documents and confirm review
    P-->>U: Reviewed version available for local export
```

### Application tracking and recovery

```mermaid
sequenceDiagram
    actor U as User
    participant T as Tracking and policy
    participant D as Protected SQLite
    participant W as Employer portal
    U->>T: Review prior attempts and request handoff
    T->>D: Read reviewed version, verified destination and attempt history
    T-->>U: Show exact data and recipient when eligible
    alt User approves disclosure and state is unchanged
        U->>T: Approve the exact handoff
        T->>D: Recheck state and record scoped grant
        T-->>U: Return reviewed URL only
        U->>W: Apply and decide final submission manually
        U->>T: Record outcome or submission unknown
        T->>D: Commit local attempt event
    else Cancelled, stale, or unresolved prior attempt
        T-->>U: Explain why the handoff is blocked
    end
    U->>T: Reopen interrupted work
    T->>D: Load last saved version and attempt state
    T-->>U: Preserve unknown and block repeat if unresolved
    U->>W: Check receipt or application history manually
    U->>T: Record checked outcome and evidence
    T->>D: Append reconciliation event
```

## Security and privacy controls

| Trust boundary or threat | Control and verifying check |
| --- | --- |
| Local disk, temp, backup, and exports | Use an app-private local directory on an OS-verified encrypted volume with an owner-scoped ACL. Apply equivalent protection to SQLite sidecars, local inference temp artifacts, and managed backups. Reject unsupported shares, redirected/synced paths, and unsafe links; fail closed before real-data read/write if verification fails. Warn that exported files are now user-managed. At-rest controls do not protect an already compromised user session. |
| Secrets and external egress | Retrieve API credentials from OS credential storage only in the source adapter. Restrict origin/method and redirect behavior; use TLS and avoid credential propagation to a new origin. Disable Ollama cloud features, deny non-loopback inference egress, and verify the target model is provisioned locally before private use. Prove with a network capture using synthetic data that no user information or prompt data leaves the device. |
| Untrusted documents and listings | Bound size and extraction, treat attached content as data not commands, render text safely, never execute embedded content or load external references, and don't follow arbitrary imports. A test listing cannot change source policy, call tools or authorize a handoff. |
| Consent and evidence | Bind grant to the exact reviewed snapshot and verified recipient. Recheck current identity, resolved attempts and policy immediately before returning the manual handoff. Test cancelled, stale, misdirected and unknown cases. No credentials, browser session, or portal actions in the MVP. |
| Deletion | Show impact before deletion, revoke or mark affected approvals and provenance unusable, then verify app-owned copies are gone or display what remains. Reconcile restores so deleted material is not silently resurrected. |

## Errors and observability

| Failure type | Outcome and recovery |
| --- | --- |
| Validation, security or policy failure | Typed `InvalidInput`, `UntrustedInput` or `PolicyDenied`, with a safe action hint; no retry or write. |
| State or evidence conflict | `VersionConflict` or `NeedsReview`; preserve existing work, reload current dependency revisions, ask for user adjudication rather than bypass approval. |
| Provider/quota failure | `SourceUnavailable`, `RateLimited`, or explicit partial page; retain previous evidence and indicate its timestamp. Retry only safe reads, under deadline and provider policy. |
| Local model unavailable or bad output | `ModelUnavailable` or `InvalidSuggestion`; surface the deterministic/manual fallback, not a blank success or remote request. |
| Storage or export failure | `StorageUnavailable` or `ExportIncomplete`; preserve the last durable state and report whether a local file might exist. A failed recovery never creates an empty replacement DB. |
| Submission uncertainty | Business state, not transport retry. Record evidence locally through user commands; do not infer a portal result. |

Use a closed event schema: component/operation enum, outcome/error code, duration, counters, and random per-run correlation tokens unrelated to entity IDs. Keep local pilot measures separate from personal text and domain review records. Never emit raw exception messages, request/response bodies, URLs, filenames, credentials, prompt text, output text, or profile identifiers. Local user-visible errors may refer to the user's selected object without entering telemetry. Opik is opt-in and loopback-only; the adapter emits pre-sanitized metadata explicitly and never installs automatic tracing. Failures of optional telemetry cannot block product work; show telemetry health locally and never fall back to a cloud sink.

## Requirement traceability

ID references the [approved requirements](../prd-personal-ai-job-agent/mvp-functional-requirements.md). Verification is planned, not executed product behavior.

| Requirement ID | Accountable component | Evidence to verify |
| --- | --- | --- |
| REQ-01 | Profile | Round-trip local profile, missing values and hard/soft preferences. |
| REQ-02 | Profile and policy | Proposed versus confirmed records, provenance and explicit gap. |
| REQ-03 | Profile and parser | Conflicting dates, correction and non-destructive import failure. |
| REQ-04 | Profile and store | Revision commit and stale dependent outputs; unrelated records unaffected. |
| REQ-05 | Source adapter and egress policy | Authorized versus disabled provider, partial/quota failures, mock adapter. |
| REQ-06 | Manual discovery | Text/URL import has provenance and makes no unauthorized request. |
| REQ-07 | Normalizer | Diverse inputs give shared types and retain unknown/source values. |
| REQ-08 | Identity resolver | Real duplicate and near-collision tests; reversible merge and preserved history. |
| REQ-09 | Freshness evaluator | Employer precedence, conflicting evidence, timeout and unverified states. |
| REQ-10 | Criteria extraction | Exact cited text, required/preferred/unknown and extraction failure. |
| REQ-11 | Evidence mapper | All four evidence states and disputed-claim handling. |
| REQ-12 | Match and shortlist | Known deal-breaker, missing salary, manual override and stale view. |
| REQ-13 | Packet generator and evidence validator | Unsupported certification blocked; exact supported fields and trace. |
| REQ-14 | Optional letter renderer | Grounded letter; skipped or failed letter does not block valid resume. |
| REQ-15 | Packet review and policy | Exact versions, unresolved facts and destination warning. |
| REQ-16 | Revisions and exporter | Changed hash invalidates review/consent; partial export surfaced. |
| REQ-17 | Packet store | Restart recovers exact last committed packet and open review items. |
| REQ-18 | Tracking | Create user-recorded attempt without requiring a packet; export is not an attempt. |
| REQ-19 | Tracking and identity resolver | History through source alias, correction without erasure. |
| REQ-20 | Attempt reconciliation | Unknown survives restart and resolves only with user-checked evidence. |
| REQ-21 | Repeat guard and identity resolver | Block unresolved repeat; separate distinct requisitions, require explicit reason for reapplication. |
| REQ-22 | Egress policy, model and source adapter | Offline prep/tracking and traffic inspection proving no personal-data egress. |
| REQ-23 | Handoff policy and packet store | Cancel or change recipient/artifact; no application data sent. |
| REQ-24 | Product command surface and tracking | No submit operation, even with malicious input or portal challenge. |
| REQ-25 | Storage protection, credentials and event sink | ACL/encryption and log/trace inspection; fail closed when protection is absent. |
| REQ-26 | Deletion service and dependent stores | Purge scoped copies, invalidate affected evidence, report leftovers explicitly. |
