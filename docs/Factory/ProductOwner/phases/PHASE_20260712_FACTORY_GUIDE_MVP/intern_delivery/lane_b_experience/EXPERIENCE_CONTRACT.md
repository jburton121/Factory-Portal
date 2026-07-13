# PORTAL-B Experience Contract

## Status and Authority

- Status: `COMPLETE_DRAFT — LANE_BLOCKED: B-BLOCK-VISUAL`
- Execution posture: `PLANNING_ONLY`
- Portal base reviewed: `9213bef7550bf2e3d9c6e94d157969ed791860d2`
- Factory Starter Kit pin: `06646d789c82cff25cb0acd45372d85274d21750`
- Authority: this is a non-production UX planning contract. It does not authorize implementation, a Factory run, or merge.

## Authoritative Lane Blocker

`HANDOFF.md > Blocking Issues` is the authoritative blocker list. `B-BLOCK-VISUAL` is the sole Lane B completion blocker: Mark has not yet provided the original three visual artifacts or explicitly authorized three new replacement directions, so no evidence-based three-direction comparison or final Mark decision can be recorded. The independent correction recheck and coordinator completion review passed. PORTAL-A/PORTAL-C reconciliation is a cross-lane integration dependency, and implementation/accessibility evidence is required before later conformance claims; neither is an additional Lane B completion blocker.

## Exact Trace Register

Every normative rule carries one or more IDs from this register. `INFERENCE-UX` identifies a proposed UX rule rather than sourced authority. `B-BLOCK-VISUAL`, `INTEGRATION_DEPENDENCY`, `CONFORMANCE_DEPENDENCY`, `BLOCKING`, and `NON_BLOCKING` are explicit status/dependency classifications; they do not invent approval.

| ID | Exact source and section |
|---|---|
| `PB-HC-1` | Phase Brief, `## Hard Constraints`, item 1 — `PLANNING_ONLY` |
| `PB-HC-3` | Phase Brief, `## Hard Constraints`, item 3 — immutable source/version provenance |
| `PB-HC-3-6` | Phase Brief, `## Hard Constraints`, items 3–6 — provenance, human authority, no invented decisions, fail closed |
| `PB-HC-4-6` | Phase Brief, `## Hard Constraints`, items 4–6 — human authority, no invented decisions, fail closed |
| `PB-HC-7-10` | Phase Brief, `## Hard Constraints`, items 7–10 — browser/local-tool boundary, path confirmation, conflicts |
| `PB-HC-11` | Phase Brief, `## Hard Constraints`, item 11 and `## Entry Readiness Requirements > Greenfield readiness` |
| `PB-HC-12` | Phase Brief, `## Hard Constraints`, item 12 and `## Entry Readiness Requirements > Brownfield readiness` |
| `PB-HC-13` | Phase Brief, `## Hard Constraints`, item 13 and `## Entry Readiness Requirements > Multi-repository readiness` |
| `PB-HC-14-15` | Phase Brief, `## Hard Constraints`, items 14–15 — prompt posture and no opaque installer |
| `WP-8.3-1` | Work Packet, `§8.3 Tasks`, item 1 — three modes and five audiences |
| `WP-8.3-2` | Work Packet, `§8.3 Tasks`, item 2 — page, step, decision, error, blocked, loading, copied, stale-source, readiness states |
| `WP-8.3-4-5` | Work Packet, `§8.3 Tasks`, items 4–5 — 320/768/1024/1440 and mobile step sequences |
| `WP-8.3-6` | Work Packet, `§8.3 Tasks`, item 6 — keyboard, focus, skip, semantics, labels, errors, announcements, contrast, touch |
| `WP-8.3-7` | Work Packet, `§8.3 Tasks`, item 7 — safe prompt-copy interactions |
| `WP-8.3-6-7` | Work Packet, `§8.3 Tasks`, items 6–7 — keyboard, focus, skip, semantics, labels, errors, announcements, contrast, touch, prompt copy |
| `WP-8.3-8-9` | Work Packet, `§8.3 Tasks`, items 8–9 — visual evidence and Mark decision |
| `WP-8.5` | Work Packet, `§8.5 Quality bar` — state, responsive, accessibility, false-readiness, browser boundary, handoff dependencies |
| `SK-A-3` | Pinned Starter Kit `AGENTS.md`, `§3 Hard Guardrails` |
| `SK-AR-2/5` | Pinned Starter Kit `docs/Factory/ARCHITECTURE.md`, `§2 Harness Adapters` and `§5 Project Adapters` |
| `SK-O-0.3` | Pinned Starter Kit `docs/Factory/ORCHESTRATION.md`, `§0.3 Execution Enablement Contract` |
| `W22` | Normative [WCAG 2.2 Recommendation, 12 December 2024](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) |
| `INFERENCE-UX` | Proposed UX interpretation; requires coordinator/integration acceptance |
| `BLOCKING` / `NON_BLOCKING` | Explicit unresolved status; no approval is inferred |
| `B-BLOCK-VISUAL` | Sole Lane B completion blocker: no authorized three-direction evidence set and no final Mark visual decision; see `HANDOFF.md > Blocking Issues` and `VISUAL_DIRECTION_COMPARISON.md`. |
| `INTEGRATION_DEPENDENCY` | Required cross-lane reconciliation that does not block Lane B planning completion. |
| `CONFORMANCE_DEPENDENCY` | Future implementation/organizational evidence required before a conformance claim; does not block Lane B planning completion. |

Range shorthands `PB-HC-3-10`, `PB-HC-4-10`, `PB-HC-7-12`, `PB-HC-11-13`, `PB-HC-12-13`, `WP-8.3-1-6`, `WP-8.3-4-6`, and `WP-8.3-4-7` mean the inclusive exact items named above; they are not blanket document citations.

## Experience Promise

The Portal helps a first-time user identify the next human-owned decision, understand why it matters, provide only explicit browser-safe inputs, and either reach a truthful `PLANNING_ONLY` readiness result or a specific recoverable stop. It explains Factory; it does not reimplement Factory Core, inspect a local project, or execute a generated prompt. (`PB-HC-1`, `PB-HC-4-10`, `INFERENCE-UX`)

## Non-Negotiable Principles

| Rule | Behavior | Trace |
|---|---|---|
| EC-01 | The active decision, owner, evidence needed, and safe next action precede optional process detail. | `INFERENCE-UX`, constrained by `PB-HC-4-6` |
| EC-02 | Audience selection changes emphasis/language, not gates, authority, or readiness rules. | `WP-8.3-1`, `PB-HC-4-6` |
| EC-03 | Missing, stale, contradictory, or unreviewed material evidence never maps to pass. | `PB-HC-3-6`, `WP-8.5` |
| EC-04 | Approval, agreement, ownership, execution authorization, and Go/No-go remain human-owned and are never inferred from completion. | `PB-HC-4-6`, `SK-O-0.3` |
| EC-05 | Step completion, successful validation, prompt creation, and copy are distinct from readiness/execution approval. | `PB-HC-1`, `PB-HC-14-15`, `WP-8.5` |
| EC-06 | Optional explanations may collapse; requirements, source, stop reason, and recovery may not be hidden. | `PB-HC-3-6`, `INFERENCE-UX` |
| EC-07 | Information, order, gates, and recovery remain equivalent across supported widths/input methods. | `WP-8.3-4-7`, `W22` SC 1.4.10, 2.1.1, 2.4.3 |
| EC-08 | A Portal action cannot silently upload, read files, launch/execute a tool, run remote script, overwrite, or switch source. | `PB-HC-7-10`, `PB-HC-14-15` |

## Audiences and Authority

| Audience | Experience emphasis | Authority shown in the flow | Trace |
|---|---|---|---|
| Product Owner | Intent, outcome, constraints, non-goals, success, and stakeholder alignment | Confirms product intent and records unresolved product decisions; cannot invent agreement. | `WP-8.3-1`, `PB-HC-4-6` |
| Technical lead | Repository evidence, architecture, dependencies, commands, and operational boundaries | Confirms technical facts and identifies material unknowns; does not grant product or execution approval. | `WP-8.3-1`, `PB-HC-12-13` |
| QA lead | Acceptance evidence, must-fail-closed cases, verification boundaries, and readiness proof | Confirms verification sufficiency; does not turn an incomplete check into pass. | `WP-8.3-1`, `WP-8.5` |
| Stakeholder | Why now, intended value, constraints, success, disagreements, and consulted parties | Confirms or challenges decisions within recorded authority. | `WP-8.3-1`, `PB-HC-11` |
| Non-technical operator | Plain-language next action, safe handoff, visible stop reasons, and escalation owner | Supplies explicit selections and routes decisions to the named owner when outside their authority. | `WP-8.3-1`, `PB-HC-4-6`, `INFERENCE-UX` |

Audience can be changed without clearing confirmed project inputs. The Portal must warn before any change that would invalidate prior answers. (`WP-8.3-1`, `INFERENCE-UX`)

## Project-Mode Contract

| Mode | Portal responsibility | Required stop | Truthful completion | Trace |
|---|---|---|---|---|
| Greenfield | Structure stakeholder-aligned vision evidence and explain the raw-brief gate. | Materially incomplete vision returns `Not ready for Factory` and routes to stakeholder alignment. | Evidence is complete enough for human review; agreement is not invented. | `PB-HC-11` |
| Single-repository brownfield | Explain the evidence-backed context-spine requirement and prepare a safe local-tool handoff. | Missing inspection/spine/review or inferred business rationale blocks progression. | Reviewed repo-local spine separates facts, inference, unknowns. | `PB-HC-12` |
| Multi-repository brownfield | Collect declared repository map and prepare local-tool inspection instructions. | Unknown material repository/owner/dependency/boundary/coordinator/run owner blocks progression. | Complete declared map and reviewed evidence without invented ownership. | `PB-HC-13` |

## Trust Boundary

| Actor | May | Must not | Trace |
|---|---|---|---|
| Browser / Portal | Display source-backed guidance; collect explicit text/selections; render and explicitly copy prompt text. | Read/enumerate/inspect/upload local files; execute commands; launch a tool; claim inspection. | `PB-HC-7-10` |
| User | Select inputs, review prompt, copy it, and explicitly start the local tool. | Be told copy equals execution or completion equals approval. | `PB-HC-4-6`, `PB-HC-7-10` |
| Local coding tool | Confirm absolute path; inspect before writing; show dry run; detect conflicts; stop before overwrite; report evidence. | Be represented as acting before launch; bypass posture; silently change files/source. | `PB-HC-7-10`, `PB-HC-14-15` |
| Human owner/reviewer | Decide alignment, ownership, visual direction, approval, and execution gates. | Have decisions fabricated from UI/AI recommendation. | `PB-HC-4-6`, `WP-8.3-8-9` |

## Canonical State Contract

| State | Entry rule | Visible and programmatic behavior | Allowed exits | Trace |
|---|---|---|---|---|
| `loading` | A user-requested calculation, validation, or content load is pending. | Preserve input; identify operation; announce start/completion; never show readiness. | `success`, `error`, `blocked`, `stale-source`, or prior stable state. | `WP-8.3-2`, `W22` SC 4.1.3 |
| `success` | One bounded action completed with evidence. | State exactly what completed/did not; present next decision. | Next step, review, or back. | `WP-8.3-2`, `PB-HC-4-6` |
| `error` | Interaction failed or input is invalid. | Identify affected item in text, retain safe input, associate correction, announce error. | Retry, correct, or escalate. | `WP-8.3-2`, `W22` SC 3.3.1–3.3.3 |
| `blocked` | Required non-source evidence, authority, ownership, or boundary is missing/invalid. | Name unmet condition; prohibit continuation; identify recovery owner/action; preserve evidence. | `recovery` only after condition changes. | `WP-8.3-2`, `PB-HC-3-6`, `PB-HC-11-13` |
| `recovery` | User follows a blocked/error remediation path. | Return to precise incomplete step; retain unaffected data; do not bypass gates. | Re-evaluate to `blocked`, `error`, `stale-source`, or `readiness`. | `WP-8.3-2`, `INFERENCE-UX` |
| `readiness` | All applicable checks have explicit results. | Separate satisfied/unsatisfied/unresolved with evidence/source; unknown never passes. | Details, recovery, or prompt review only when material checks pass. | `WP-8.3-2`, `WP-8.5`, `PB-HC-3-6` |
| `stale-source` | Expected source identity/version differs or cannot be verified. | Top-level state: stop normative guidance/copy/continuation; show expected/observed values and refresh/review recovery. It is not represented as `blocked`. | Return only after verified source resolution and full gate re-evaluation. | `WP-8.3-2`, `PB-HC-3-6` |
| `copied` | Clipboard write succeeds after explicit user action. | Keep prompt visible; announce success; state nothing executed/uploaded. | Copy again, review, or explicitly continue in local tool. | `WP-8.3-2`, `WP-8.3-7`, `PB-HC-7-10` |

No state may use color alone. A ready-looking icon, progress percentage, green surface, or completed checklist cannot override an unresolved or failed material check. (`W22` SC 1.4.1, `WP-8.5`)

## Navigation and Page Contract

| Rule | Behavior | Trace |
|---|---|---|
| EC-N01 | Each page has unique title, descriptive H1, semantic regions, and visible-on-focus skip link. | `WP-8.3-6`, `W22` SC 2.4.1–2.4.2, 2.4.6 |
| EC-N02 | Keyboard order follows meaningful reading/action order across responsive layouts. | `WP-8.3-6`, `W22` SC 2.4.3 |
| EC-N03 | Active step exposes name/position, decision owner, evidence, source/version, state, actions, and help. | `WP-8.3-2`, `INFERENCE-UX` |
| EC-N04 | Back returns to prior logical step without clearing unaffected input; deep links re-evaluate gates. | `WP-8.5`, `INFERENCE-UX` |
| EC-N05 | Process diagrams have equivalent ordered text; at 320 px the sequence is primary. | `WP-8.3-4-5`, `W22` SC 1.4.10 |
| EC-N06 | Critical state/recovery is not hover-only, color-only, icon-only, or hidden in unlabeled disclosure. | `WP-8.3-6`, `W22` SC 1.4.1, 1.4.13, 4.1.2 |
| EC-N07 | A deliberate context change moves focus exactly once to a programmatically focusable, visibly focused, unobscured destination; recovery/Back restores the trigger or next logical control. | `W22` SC 2.4.3, 2.4.7, 2.4.11, `INFERENCE-UX` |

## Safe Prompt Review and Copy Contract

| Rule | Behavior | Trace |
|---|---|---|
| EC-C01 | Review shows tool/OS/mode/path text/source/posture/inspection/dry-run/conflict/no-overwrite/report/next-action requirements. | `PB-HC-7-10`, `PB-HC-14-15` |
| EC-C02 | Entire prompt is reviewable; wrapping and safe break opportunities prevent truncation from concealing safety clauses. | `WP-8.3-7`, `W22` SC 1.4.10, `INFERENCE-UX` |
| EC-C03 | Copy is explicit and cannot launch, execute, submit, upload, read filesystem, or call opaque installer. | `PB-HC-7-10`, `PB-HC-14-15` |
| EC-C04 | Clipboard failure yields associated error and full manual-selection fallback; `copied` requires actual success. | `WP-8.3-2`, `WP-8.3-7`, `INFERENCE-UX` |
| EC-C05 | Copied feedback is visible/programmatic; focus remains unless deliberate error-summary focus occurs. | `W22` SC 2.4.3, 2.4.7, 4.1.3; `INFERENCE-UX` |
| EC-C06 | `stale-source` prevents copy as its own top-level state; verified fallback preserves provenance/safety. | `WP-8.3-2`, `PB-HC-3-6`, `PB-HC-14-15` |
| EC-C07 | PORTAL-C owns exact schema/report fields; UX cannot weaken them. | `SK-AR-2/5`, `INTEGRATION_DEPENDENCY` |

## Accessibility Baseline

Lane B proposes WCAG 2.2 Level AA from the normative [W3C Recommendation dated 12 December 2024](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) as the pinned verification baseline. The [latest WCAG 2.2 URL](https://www.w3.org/TR/WCAG22/) is convenience only and cannot silently change this contract. Organizational adoption is a `CONFORMANCE_DEPENDENCY` and does not block Lane B planning completion. WAI Understanding/Technique pages are informative only. (`W22`, `NON_BLOCKING`)

## False-Readiness Prevention

| Rule | Behavior | Trace |
|---|---|---|
| EC-FR01 | Readiness uses explicit applicable checks/evidence, not a user toggle. | `PB-HC-3-6`, `WP-8.5` |
| EC-FR02 | Material failed/missing/unknown/stale/conflicting/review-required result prevents ready outcome. | `PB-HC-3-6`, `WP-8.5` |
| EC-FR03 | Prompt generation/copy changes only that bounded action state. | `PB-HC-1`, `PB-HC-14-15` |
| EC-FR04 | Browser path-text validation is not evidence that a local path exists/matches. | `PB-HC-7-10` |
| EC-FR05 | Code presence cannot establish business ownership/rationale. | `PB-HC-12-13` |
| EC-FR06 | Multi-repo completeness requires human-declared scope plus local-tool inspection evidence. | `PB-HC-13` |
| EC-FR07 | Readiness never enables execution while `PLANNING_ONLY`. | `PB-HC-1`, `SK-O-0.3` |

## Out of Scope

Production UI/code, framework selection, authentication, hosting, analytics, localization, tenancy, remote execution, automatic dependency installation, browser filesystem access, Factory run initialization, and any claim of execution approval are excluded. (`PB-HC-1`, `PB-HC-7-10`, `PB-HC-14-15`, `INFERENCE-UX`)

## Open Decisions

1. `B-BLOCK-VISUAL — BLOCKS_LANE`: the reviewable three-direction evidence set and Mark's final visual decision are unavailable.
2. `INTEGRATION_DEPENDENCY — DOES_NOT_BLOCK_LANE`: reconcile PORTAL-A final gate language, role terms, and provenance fields.
3. `INTEGRATION_DEPENDENCY — DOES_NOT_BLOCK_LANE`: reconcile PORTAL-C prompt schema, status codes, report fields, and stale-source mechanics.
4. `CONFORMANCE_DEPENDENCY — DOES_NOT_BLOCK_LANE`: confirm WCAG 2.2 AA and any stricter policy before a conformance claim.
