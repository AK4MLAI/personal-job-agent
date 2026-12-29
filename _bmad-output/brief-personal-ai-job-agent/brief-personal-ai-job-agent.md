---
title: Personal AI Job Discovery and Application Automation Agent
template: brief
version: 1.3.0
status: final
created: "2026-12-29"
updated: "2026-12-29"
sources:
  - "Personal AI Job Agent brainstorming conversation: discovery, profile, matching, portal workflows, privacy, and MVP trade-offs"
  - "User-confirmed Product Brief request: product direction, MVP scope, and separate agent-engineering objectives"
---

# Personal AI Job Discovery and Application Automation Agent

## Executive summary

Build a local-first personal job assistant that helps one job seeker find credible opportunities, decide which are worth pursuing, and prepare truthful application materials. The first release earns its place by getting the user from a listing to a reviewed packet with less effort and better evidence. The user applies directly and tracks the outcome manually.

Use the product as a real test bed for an extensible Agent Execution Engine. Learning to orchestrate models, tools, skills, and delegated work is a separate objective, not a condition for shipping the product MVP.

## Problem

Listings from different sources may be duplicates, out of date, or inconsistent about location, compensation, and availability. The user has to reconcile them, check requirements against their own experience, tailor documents, and remember what they already applied for. A tool that maximizes listing or submission volume can amplify those errors. A generic résumé generator can turn missing evidence into claims the user cannot support.

## Solution

| Capability | What the user gets |
| --- | --- |
| Confirmed professional profile | A local record of roles, dates, skills, education, credentials, and preferences. Imported résumé facts are proposals with sources; conflicting claims need user confirmation before use. |
| Discovery and normalization | One permitted search API and manual listing imports feed a common record. Merge only with strong identity evidence, such as a namespaced employer requisition ID or the same verified apply URL. Flag near matches for review and preserve source links and timestamps. |
| Freshness and shortlist | Each entry is **open**, **closed**, or **unverified**, with its reason and last check. The employer or its ATS takes precedence on application availability. Age, a failed check, or absence from a feed is not by itself proof of closure. |
| Evidence-backed matching | Apply explicit deal-breakers only when the necessary facts are known. A model can suggest how a listing maps to confirmed profile evidence; explanations distinguish required from preferred criteria and supported matches, adjacent experience, unknowns, and confirmed gaps. |
| Application preparation and tracking | Produce a tailored résumé and a reviewable packet with the target role, selected materials, and unresolved items. Reopen local drafts and record applications, receipts, and outcomes manually. |

### Primary user journeys

1. **Build a trusted profile.** Add or import experience, reconcile conflicting dates or titles, and confirm which facts drafts may use.
2. **Find and evaluate a role.** Search a permitted source or import a listing, inspect duplicates and freshness, then shortlist or dismiss it based on the evidence.
3. **Prepare and apply.** Review the tailored résumé and packet, open the employer's destination, and choose what to disclose and submit. Record the outcome manually. If interrupted, reopen the saved packet and check whether the employer received the application before trying again.

## What makes it different

The alternatives are a job-board alert, a spreadsheet, and a general drafting tool. The proposed advantage is keeping the listing sources, match reasoning, confirmed claims, and application history together. That advantage is a hypothesis: if the user spends more time verifying the assistant's work than they save, the simpler tools win.

## Who it serves

The first user is the builder as a single job seeker managing opportunities across multiple sources. Their objectives are to find fewer but more credible leads, understand fit without guessing, prepare truthful materials faster, and keep an accurate record of applications. Recruiters, team workflows, and high-volume outreach are not the target.

## Success criteria

| Measure | How to check it |
| --- | --- |
| Preparation time | Compare median time from listing to reviewed packet against the user's current workflow. |
| Discovery quality | Audit false merges, duplicates missed, and stale or falsely closed listings against checked employer records. |
| Match usefulness | Compare shortlist decisions with user review. Record how often explanations cite usable evidence and correctly distinguish unknowns from gaps. |
| Truthfulness and control | Zero fabricated claims in reviewed output; zero unapproved disclosures or submissions. Verify that conflicts are flagged rather than silently resolved. |
| Tracking and recovery | Reopen interrupted drafts without losing reviewed work. Verify that confirmed or uncertain prior attempts are visible before another application. |

**Pilot assumption:** Compare against the manual baseline on roughly 20 representative listings, including duplicates and expired roles. Establish a meaningful time-saving threshold from the baseline before judging the pilot. Do not use application volume as the success target.

## Scope

**Product MVP:** Professional profile management; one permitted discovery API plus manual import; normalization, deduplication, and freshness; explainable matching and a shortlist; tailored résumé and packet preparation; manual application tracking. The user operates the portal.

**Boundaries:** Keep personal data local by default and out of external model calls and telemetry. Require explicit approval before disclosing any personal data and again before final submission. Never fabricate a claim, automate a portal without permission, or bypass access controls. An uncertain submission remains unresolved until checked; never retry it automatically.

**Future product capabilities:** Add sources selectively, then consider supervised prefill, résumé-parser correction, and resumable multi-page workflows on permitted portals. Agent-executed submission is a future capability to evaluate only for a specific, reviewed, explicitly approved application. Unattended or bulk submission is outside the product boundary.

### Risks and assumptions

| Risk or assumption | How to address it |
| --- | --- |
| A permitted API covers the user's target market. | Validate terms and useful coverage before selecting the feed; retain manual import as a first-class path. |
| An ambiguous duplicate, stale syndication, or misleading redirect hides a legitimate role or sends the user to the wrong place. | Preserve competing records for review, recheck the employer destination when permitted, and stop on an unexpected recipient. |
| An imported document or model makes an unsupported claim; a portal changes a form or loses a receipt. | Require claim provenance and user confirmation; keep portal automation out of the MVP; when introduced, recheck state and reconcile unknown outcomes before any retry. |
| Advanced orchestration takes time away from a useful app. | Evaluate product value and engineering learning separately; adopt orchestration only when it solves an observed workflow problem. |

## Vision

Become a trusted workspace for the whole personal application process: from a credible lead to a reviewed, recoverable application, without giving up control over what is claimed or shared.

### Technical learning objectives

Keep product operations usable without an agent runtime. Separate source access, profile writes, approval, and application state from model-driven suggestions so orchestration can change without weakening those controls.

Explore an **independent learning track**: build a small Agent Execution Engine to study bounded tool execution, scoped context, and explicit success and failure reporting; introduce reusable skills, then trusted dynamic discovery and constrained subagent delegation when there is real reuse; evaluate LangGraph when branching, checkpoints, and human pauses make a graph worthwhile. Judge the learning track by observable tool calls, reproducible recovery, and permission boundaries that hold under delegation, not by whether these capabilities ship in the MVP.
