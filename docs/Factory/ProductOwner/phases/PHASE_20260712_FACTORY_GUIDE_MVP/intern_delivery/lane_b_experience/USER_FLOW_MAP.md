# PORTAL-B User Flow Map

## Status and Sources

- Status: `COMPLETE_DRAFT — LANE_BLOCKED: B-BLOCK-VISUAL`
- Execution posture: `PLANNING_ONLY`
- Portal base: `9213bef7550bf2e3d9c6e94d157969ed791860d2`
- Starter Kit: `06646d789c82cff25cb0acd45372d85274d21750`
- Trace IDs resolve through `EXPERIENCE_CONTRACT.md > Exact Trace Register`; every normative row below has an exact trace or explicit `INFERENCE-UX`, dependency, or blocker classification.

## Shared End-to-End Flow

```text
F00 Start here
  → F10 Choose audience
  → F20 Choose project mode
  → F30 Understand the applicable gate
  → F40 Provide explicit browser-safe inputs
  → F50 Evaluate declared evidence
      ├─ non-source evidence/authority failure → F60 Blocked → F61 Recovery → F50
      └─ source-integrity failure → FS0 Stale-source → source recovery → F50
  → F70 Readiness summary
  → F80 Choose local tool and OS
  → F90 Enter/review absolute target-path text
  → F100 Review source-pinned PLANNING_ONLY prompt
      ├─ stale/unknown source → FS0 Stale-source
      └─ verified source → F110 Copy prompt
  → F120 Continue explicitly in the local coding tool
```

The browser ends at copy/guidance and does not open, inspect, enumerate, validate, or upload the local path or run the prompt. (`PB-HC-7-10`, `PB-HC-14-15`)

## Page, Step, and Decision Entity Model

The Work Packet explicitly requires page, step, and decision states (`WP-8.3-2`). Proposed lifecycle mechanics are `INFERENCE-UX` pending integration.

| Entity | Identity/content | Lifecycle/status | Verification hook | Trace |
|---|---|---|---|---|
| Page | Stable page ID, title, H1, source/version, route context | `entering → active → leaving`; may host one top-level experience state | Unique title/H1; main destination programmatically focusable; route/deep-link gate re-evaluated | `WP-8.3-2`, `W22` SC 2.4.2–2.4.3, `INFERENCE-UX` |
| Step | Stable step ID, ordinal, prerequisite set, evidence set, completion result | `unavailable`, `available`, `active`, `complete`, `needs-review`; completion never equals readiness | Prerequisites mechanically checked; current step exposed in text; Back/recovery retains unaffected evidence | `WP-8.3-2`, `WP-8.3-4-5`, `INFERENCE-UX` |
| Decision | Stable decision ID, named human owner, choices, evidence, impact, unresolved status | `required`, `answered`, `unresolved`, `superseded`; AI cannot self-approve | Owner/choice/evidence recorded; unresolved prevents applicable gate; changed decision invalidates dependent results | `WP-8.3-2`, `PB-HC-4-6`, `INFERENCE-UX` |

Page/step/decision status is domain context, not a ninth top-level experience state. The eight top-level states remain loading, success, error, blocked, recovery, readiness, stale-source, and copied. (`WP-8.3-2`, `INFERENCE-UX`)

## Shared Step Definitions

| ID | User question | Required UI/evidence | Failure behavior | Trace |
|---|---|---|---|---|
| F00 | Portal purpose? | Plain language; posture; trust boundary; source identity | Source unavailable/stale → `stale-source` | `PB-HC-1`, `PB-HC-3`, `PB-HC-7-10` |
| F10 | Which role? | Five audiences; later change | No selection → associated `error`; retain input | `WP-8.3-1`, `W22` SC 3.3.1–3.3.2 |
| F20 | Which project mode? | Three clear modes/examples/consequences | Unknown → `blocked`; never infer | `WP-8.3-1`, `PB-HC-11-13` |
| F30 | What must be true? | Mode gate, owner, evidence, recovery preview | Gate content unavailable → `blocked` | `PB-HC-11-13` |
| F40 | What evidence is explicitly known? | Confirmed/missing/unknown/review-required states | Unknown/missing distinct; neither passes | `PB-HC-3-6`, `PB-HC-7-10` |
| F50 | Are material checks satisfied? | Deterministic applicable checks/evidence | Material non-pass → F60; source problem → FS0 | `WP-8.5`, `PB-HC-3-6` |
| F60 | Why blocked? | Reason/check/evidence/owner/exact recovery | No bypass | `WP-8.3-2`, `PB-HC-3-6` |
| F61 | What recovery? | Target action; preserve unaffected input; re-evaluate | Failure → `error` or `blocked`; source issue → FS0 | `WP-8.3-2`, `INFERENCE-UX` |
| F70 | What is ready/unready/unresolved? | Separate sections; source/posture reminder | Never collapse unresolved into pass | `WP-8.3-2`, `WP-8.5` |
| F80 | Which tool/OS? | Codex/Claude Code/Cursor; Windows/macOS | Unsupported → `blocked`; no fallback invention | `PB-HC-7-10`, `INTEGRATION_DEPENDENCY` on Lane C |
| F90 | What target-path text? | OS-aware text example; browser limitation | Invalid form → `error`; existence remains local | `PB-HC-7-10` |
| F100 | Does prompt match selections/source? | Full wrapping prompt, immutable source, safety summary | Source issue → FS0; missing non-source safety field → `blocked` | `PB-HC-3`, `PB-HC-14-15`, `WP-8.3-7` |
| F110 | Copy exact prompt? | Explicit copy; full text; failure fallback | Failure → `error`; no false copied state | `WP-8.3-2`, `WP-8.3-7` |
| F120 | What next? | Visible/announced copied result; explicit local-tool continuation | State no execution/upload/inspection occurred | `PB-HC-7-10`, `W22` SC 4.1.3 |

## Mode Flows

### Greenfield

```text
G10 Explain stakeholder-aligned vision gate
 → G20 Capture explicit vision evidence
 → G30 Review evidence by category
 → G40 Gate evaluation
    ├─ material gap → G50 "Not ready for Factory"
    │                  → G51 owner/alignment action → G20/G30
    └─ material categories confirmed → G60 readiness summary → F80
```

G20/G30 cover audience, problem/opportunity, intended outcome, first useful value, why now, constraints, non-goals, success measures, decision ownership, consulted stakeholders, assumptions, disagreements, and open questions (`PB-HC-11`). AI may structure entries; only an authorized human can confirm stakeholder agreement (`PB-HC-4-6`).

### Single-Repository Brownfield

```text
B10 Explain browser/local-tool boundary
 → B20 Collect declared repository and target-path text
 → B30 Prepare inspection prompt
 → B40 User copies and explicitly runs local tool
 → B50 User returns/imports deterministic report fields, not project files
 → B60 Evaluate context-spine evidence
    ├─ missing/unreviewed/inferred rationale → B70 blocked + repair/review
    └─ reviewed evidence complete → B80 readiness summary → F80/F100
```

The local tool—not the browser—must inspect code, configuration, tests, CI/CD, build/deployment files, repository history, and documentation, then create/adapt an evidence-backed repo-local spine: `AGENTS.md`, Product Context, Project State, Architecture, Repository Map when relevant, Roadmap, Verification, and Changelog (`PB-HC-12`, `SK-A-3`, `SK-AR-2/5`). Report ingestion mechanics are an `INTEGRATION_DEPENDENCY` on PORTAL-C; the browser must never request a directory upload (`PB-HC-7-10`).

### Multi-Repository Brownfield

```text
M10 Explain coordinating-source and ownership gate
 → M20 Collect user-declared repository list
 → M30 Capture declared purpose/owner/boundaries/dependencies
 → M40 Prepare multi-repo local inspection prompt
 → M50 User explicitly runs local tool
 → M60 Review deterministic repository-map report fields
 → M70 Evaluate material completeness
    ├─ material unknown → M80 blocked + named clarification
    └─ complete/reviewed → M90 readiness summary → F80/F100
```

Every repository needs purpose and owner; the product needs test, deployment, and operational boundaries, dependencies, one coordinating repository for product truth, repo-local commands/constraints, and the repository owning the Factory run (`PB-HC-13`, `SK-O-0.3`). A material unknown halts progression. The Portal does not infer ownership from Git metadata or code (`PB-HC-4-6`, `INFERENCE-UX`).

## Mode × Audience Coverage Matrix

All audiences traverse the same mode flow and gates. The overlay changes entry emphasis, help order, and summary emphasis only; it never weakens the gate (`WP-8.3-1`, `PB-HC-4-6`, `INFERENCE-UX`). Each of the 15 combinations is a required fixture.

| ID | Mode | Audience | Entry emphasis | Gate owner | Blocked recovery | Help content | Expected evidence | Trace |
|---|---|---|---|---|---|---|---|---|
| MA-01 | Greenfield | Product Owner | Outcome, first useful value, alignment | Named Product Owner / decision owner | Resolve missing owner or stakeholder disagreement | Vision categories and decision log | Explicit vision evidence plus human confirmations | `WP-8.3-1`, `PB-HC-4-6`, `PB-HC-11` |
| MA-02 | Greenfield | Technical lead | Constraints and feasibility evidence | Product Owner; technical lead supplies evidence | Return technical unknown to named decision owner | Constraint versus decision distinction | Constraints, assumptions, dependencies, unresolved evidence | `WP-8.3-1`, `PB-HC-4-6`, `PB-HC-11` |
| MA-03 | Greenfield | QA lead | Success measures and verification | Product Owner; QA lead owns verification proposal | Define observable measure, obtain confirmation | Testable outcomes and not-run meaning | Measures, risks, verification approach, unresolved checks | `WP-8.3-1`, `PB-HC-4-6`, `PB-HC-11` |
| MA-04 | Greenfield | Stakeholder | Why now, intended value, disagreements | Decision owner / accountable stakeholder | Record disagreement and route to owner | Plain-language scope and decision impact | Confirmation, disagreement, constraint, or open question | `WP-8.3-1`, `PB-HC-4-6`, `PB-HC-11` |
| MA-05 | Greenfield | Non-technical operator | Safe next action and who must answer | Product Owner / decision owner | Ask named owner; do not guess | Plain-language examples and escalation | User-entered facts, owner, confirmation status | `WP-8.3-1`, `PB-HC-4-6`, `PB-HC-11` |
| MA-06 | Single-repository brownfield | Product Owner | Product truth and review ownership | Product Owner plus repository reviewer | Obtain reviewed spine and resolve product unknowns | What code can/cannot establish | Product decisions, spine status, owners | `WP-8.3-1`, `PB-HC-12`, `SK-A-3` |
| MA-07 | Single-repository brownfield | Technical lead | Inspection scope and repository evidence | Technical reviewer | Run local inspection; repair/review missing artifact | Inspection-before-writing and evidence classes | Report, paths, commands, observed facts | `WP-8.3-1`, `PB-HC-7-10`, `PB-HC-12`, `SK-AR-2/5` |
| MA-08 | Single-repository brownfield | QA lead | Tests, CI/CD, failed/not-run checks | QA/technical reviewer | Run or document missing verification | Verification status vocabulary | Tests/configuration evidence, failures, not-run reasons | `WP-8.3-1`, `PB-HC-12`, `WP-8.5` |
| MA-09 | Single-repository brownfield | Stakeholder | Product rationale not inferable from code | Product Owner / stakeholder | Confirm or dispute business context | Observed code versus human rationale | Confirmation, disagreement, unresolved product facts | `WP-8.3-1`, `PB-HC-4-6`, `PB-HC-12` |
| MA-10 | Single-repository brownfield | Non-technical operator | Browser boundary and safe handoff | Repository reviewer | Copy safe prompt to operator or ask owner | No upload/no scan explanation | Path text, named reviewer, report fields only | `WP-8.3-1`, `PB-HC-7-10`, `PB-HC-12` |
| MA-11 | Multi-repository brownfield | Product Owner | Coordinating product truth and ownership | Product Owner / Factory-run owner | Name coordinating source and owners | Product versus repository ownership | Coordinating repository, owner map, decisions | `WP-8.3-1`, `PB-HC-13`, `SK-O-0.3` |
| MA-12 | Multi-repository brownfield | Technical lead | Boundaries and dependencies | Technical owners per repository | Inspect all repositories; clarify boundary | Dependency and operational-boundary examples | Purpose, owners, commands, dependencies, boundaries | `WP-8.3-1`, `PB-HC-7-10`, `PB-HC-13` |
| MA-13 | Multi-repository brownfield | QA lead | Cross-repository verification ownership | QA/technical owner per boundary | Assign owner and re-run affected checks | End-to-end versus repo-local verification | Test/deploy boundaries and check evidence | `WP-8.3-1`, `PB-HC-13`, `WP-8.5` |
| MA-14 | Multi-repository brownfield | Stakeholder | Purpose, owner, product impact | Product Owner / accountable stakeholder | Resolve unknown purpose/ownership | Plain-language dependency impact | Purpose, owner confirmation, open issue | `WP-8.3-1`, `PB-HC-4-6`, `PB-HC-13` |
| MA-15 | Multi-repository brownfield | Non-technical operator | Safe sequence across repositories | Factory-run owner / repository owners | Stop and ask named owner; never infer | Repository checklist and escalation | Repo list, owner/purpose, safe report handoff | `WP-8.3-1`, `PB-HC-7-10`, `PB-HC-13` |

## Stale-Source Top-Level State

`stale-source` is independent, never a subtype or fixture of `blocked` (`WP-8.3-2`, `INFERENCE-UX`). It owns source-integrity failures; `blocked` owns non-source gate/evidence/authority failures.

| Provisional reason | Entry condition | Continuation | Recovery | Trace |
|---|---|---|---|---|
| `SOURCE_DRIFT` | Observed immutable version differs from expected pin | Normative guidance and copy unavailable | Show expected/observed values; refresh; re-evaluate dependent gates | `PB-HC-3`, `PB-HC-14-15`, `INTEGRATION_DEPENDENCY` on Lane C code name |
| `SOURCE_URL_UNAVAILABLE` | Required source cannot be verified | No cached/current claim; copy unavailable | Retry or return safely; never silently use latest | `PB-HC-3`, `PB-HC-14-15`, `INTEGRATION_DEPENDENCY` on Lane C code name |
| `SOURCE_FALLBACK_MISMATCH` | Embedded fallback differs from pin | Fallback is not authoritative | Restore matching pinned source/fallback; re-evaluate | `PB-HC-3`, `PB-HC-14-15`, `INTEGRATION_DEPENDENCY` on Lane C code name |

On entry, focus moves exactly once to the programmatically focusable stale-source heading, which is visibly focused and announced with the reason and unavailable action. Recovery or Back restores focus to the recovery trigger or next valid logical control after prerequisites are re-evaluated (`W22` SC 2.4.3, 2.4.7, 2.4.11; `INFERENCE-UX`).

## State Transition Rules

| From | Event | To | Guard | Trace |
|---|---|---|---|---|
| stable step | Portal-side validation requested | `loading` | Label operation; retain input; never imply local work | `WP-8.3-2`, `PB-HC-7-10` |
| `loading` | Valid result | `success` or `readiness` | Evidence complete and current | `WP-8.3-2`, `WP-8.5` |
| `loading` | Interaction failure | `error` | Error text and retry path exist | `WP-8.3-2`, `W22` SC 3.3.1–3.3.2 |
| gated step | Material non-source evidence missing/unknown | `blocked` | No continue/copy; reason and owner explicit | `WP-8.3-2`, `PB-HC-3-6` |
| `blocked` | User chooses remediation | `recovery` | Missing condition and destination known | `WP-8.3-2`, `INFERENCE-UX` |
| `recovery` | Evidence changes | `readiness` | Re-run checks; no cached pass | `WP-8.3-2`, `WP-8.5` |
| source-backed step | Source mismatch/unverifiable | `stale-source` | Stop normative guidance/copy; never classify as `blocked` | `WP-8.3-2`, `PB-HC-3`, `PB-HC-14-15` |
| `stale-source` | Source verified against expected pin | previous valid step or `readiness` | Re-evaluate all source-dependent gates | `PB-HC-3`, `PB-HC-14-15`, `INFERENCE-UX` |
| prompt review | Clipboard succeeds | `copied` | Actual clipboard success after explicit action | `WP-8.3-2`, `WP-8.3-7` |
| prompt review | Clipboard fails | `error` | Retry/manual selection; retain prompt | `WP-8.3-2`, `WP-8.3-7` |

Status changes that do not move focus follow [WCAG 2.2 Recommendation dated 2024-12-12, SC 4.1.3](https://www.w3.org/TR/2024/REC-WCAG22-20241212/#status-messages); errors follow [SC 3.3.1](https://www.w3.org/TR/2024/REC-WCAG22-20241212/#error-identification). (`W22`)

## Responsive Flow Transformation

These are `WP-8.3-4-5`, `W22` SC 1.4.10, and `INFERENCE-UX` rules:

- At 320 px, use one active step per vertical block with ordered text steps; never require a horizontal process canvas.
- At 768 px, a compact step list may accompany the active step only if reading/focus order remains linear.
- At 1024/1440 px, overview and evidence may coexist, while DOM/focus order stays skip → header/navigation → progress → main decision → status/evidence → actions → help.
- Prompt text, paths, URLs, and hashes wrap at safe break opportunities without changing the programmatic/copied value.
- Horizontal scrolling is reserved for genuinely two-dimensional content and must have a readable equivalent; a prompt or identifier is not automatically two-dimensional.
- Back, recovery, and copy remain reachable without sticky content hiding focus.

## Deep-Link, Refresh, and Stale-State Behavior

These are `PB-HC-3-6`, `WP-8.3-2`, and `INFERENCE-UX` rules:

- Direct access to F70/F100/F110 re-evaluates prerequisites; non-source failures route to F60, source-integrity failures to FS0.
- Refresh restores only safely persisted explicit inputs and revalidates source/version and readiness.
- Browser Back never converts a previous non-pass into pass.
- A source/version change between readiness and copy enters `stale-source`; the previous prompt cannot be copied as current.
- Audience changes leave gates unchanged; mode changes require confirmation before mode-dependent evidence is reset.
- Every deliberate context change uses a programmatically focusable destination and one visible focus move exactly once; recovery/Back restores the initiating control or next valid logical control.

## Cross-Lane Contracts Pending

- PORTAL-A: final entry-gate terminology, evidence categories, role responsibilities, help content, and provenance fields (`INTEGRATION_DEPENDENCY`; does not block Lane B planning completion).
- PORTAL-C: input/output schema, supported-tool/OS behavior, source reason codes, report shapes, clipboard fixtures, and deterministic readiness fields (`INTEGRATION_DEPENDENCY`; does not block Lane B planning completion).
- Integration must map every UX state to one product rule and one verification hook before the integrated package can be accepted (`WP-8.5`); `B-BLOCK-VISUAL` remains the sole Lane B blocker.
