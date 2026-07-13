# PORTAL-B User Flow Map — Outline Review Draft

## Document Control

- Status: `OUTLINE_REVIEW_DRAFT` — coordinator review required before deep drafting
- Execution posture: `PLANNING_ONLY`
- Lane: `PORTAL-B — UX, Responsive Behavior, and Accessibility`
- Branch: `codex/factory-portal-lane-b-experience`
- Final common base: `f3586d46ba1268a795acecf0d45405694c6ca235` (`COORDINATOR_DECISION`, recorded in issue #3)
- Factory Starter Kit: `EduardoRemedios/factory-starter-kit` at immutable commit `06646d789c82cff25cb0acd45372d85274d21750`
- Write boundary: `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_b_experience/**`
- Scope boundary: planning documentation only; no production UI, Factory run, execution prompt, or merge authorization

The checked-in Portal context historically names `3c6aea4fa6e3fc8c07e51cfef227a9d5e3664b43` as the common base. This outline uses the coordinator-confirmed post-PR-#7 base above and requests that shared records be reconciled by their owner; PORTAL-B will not edit them.

## Source Key

- `PORTAL_SOURCE`: `PHASE_BRIEF.md` and `INTERN_AI_DEVELOPMENT_WORK_PACKET.md` in this phase.
- `KIT_SOURCE`: pinned Starter Kit `AGENTS.md`, Architecture, Orchestration, and Product Owner process.
- `COORDINATOR_DECISION`: final base, outline-only launch boundary, and issue record supplied to this lane.
- `UNRESOLVED`: requires coordinator, Mark, PORTAL-A, or PORTAL-C input; no requirement is inferred.

Unless explicitly marked otherwise, planned requirements below are `PORTAL_SOURCE`; implementation details and numeric standards remain unresolved until their governing source is confirmed.

## Planned Deliverable Coverage

| Deliverable | Deep-draft purpose after outline approval |
|---|---|
| `EXPERIENCE_CONTRACT.md` | Lock experience principles, human authority, progress/readiness semantics, and browser/local-tool trust boundary. |
| `USER_FLOW_MAP.md` | Define entry, decision, blocked, recovery, completion, and handoff transitions for every mode and audience. |
| `RESPONSIVE_BEHAVIOR_MATRIX.md` | Specify inspectable behavior at 320, 768, 1024, and 1440 pixels. |
| `ACCESSIBILITY_VERIFICATION_PLAN.md` | Define keyboard, focus, semantics, labels, errors, announcements, contrast, and touch-target checks. |
| `VISUAL_DIRECTION_COMPARISON.md` | Record evidence availability and compare three directions only if the original artifacts are supplied. |
| `WIREFRAMES.md` | Provide non-production low-fidelity layouts for critical flows and states. |
| `UX_ACCEPTANCE_CRITERIA.md` | Turn flow, responsive, accessibility, copy, and fail-closed rules into inspectable criteria. |
| `HANDOFF.md` | Report lane status, sources, evidence, unresolved decisions, verification, and Lane A/C dependencies. |

## Flow Spine to Develop

`Start here → select audience → select project mode → provide/confirm required context → evaluate entry gate → blocked recovery or readiness summary → choose local coding tool/OS/absolute path → review source-pinned prompt → copy prompt → continue in local tool`

Checkpoints for the deep draft (`PORTAL_SOURCE` unless marked otherwise):

1. Keep the next decision clear while exposing process detail progressively.
2. Keep human ownership visible at consequential decisions; no UI state may imply automatic approval.
3. Keep all browser interactions inside explicit text/selections. The browser must never read, inspect, or upload local directories.
4. Stop at missing context, ownership, repository boundaries, provenance, or readiness evidence; show the reason and a recoverable next action.
5. Preserve one governed process contract while tailoring explanation and emphasis by audience.
6. Preserve `PLANNING_ONLY`; prompt execution and production implementation remain outside this lane.

## Project-Mode Checkpoints

| Mode | Entry and decision outline | Blocked/recovery checkpoint | Ready outcome |
|---|---|---|---|
| Greenfield | Capture stakeholder-aligned vision: audience, problem/opportunity, outcome, first value, urgency, constraints/non-goals, success, ownership, consulted stakeholders, assumptions, disagreements, and open questions. | Material gaps produce visible `Not ready for Factory`; identify missing vision evidence and route back to stakeholder alignment without inventing agreement. | Show an evidence summary suitable for the next planning step, not execution authorization. |
| Single-repository brownfield | Explain that the selected local coding tool—not the browser—must inspect code, configuration, tests, CI/CD, build/deployment files, history, and documentation. | Missing or unreviewed evidence-backed context spine blocks raw-brief progression; show missing artifacts and the safe local-tool recovery path. | Confirm reviewed context-spine readiness and source provenance without claiming business rationale from code. |
| Multi-repository brownfield | Collect the declared repository set, purposes, owners, test/deployment/operational boundaries, dependencies, coordinating source of product truth, local commands, and Factory-run owner. | Unknown material repository, owner, dependency, or boundary halts the flow and identifies the human clarification required. | Confirm the complete declared map and coordinating repository before the next planning step. |

## Audience Checkpoints

Each audience uses the same mode gates and safety contract; only emphasis, terminology support, and decision prompts vary (`PORTAL_SOURCE`).

| Audience | Primary flow emphasis | Human-owned checkpoint |
|---|---|---|
| Product Owner | Intent, stakeholder alignment, scope, non-goals, success measures, and next brief decision | Confirm vision and product decisions; never delegate stakeholder agreement to AI. |
| Technical lead | Repository evidence, architecture constraints, dependencies, build/deploy boundaries, and feasibility gaps | Confirm technical facts, material unknowns, and repository boundaries. |
| QA lead | Verification evidence, readiness conditions, must-fail-closed cases, and test boundaries | Confirm evidence quality and that readiness is not inferred from incomplete checks. |
| Stakeholder | Intended outcome, why now, success, constraints, disagreements, and approval visibility | Confirm or challenge alignment within recorded authority. |
| Non-technical operator | Plain-language next action, safe tool handoff, visible stop reasons, and recovery guidance | Choose explicit inputs and seek the named owner when a decision exceeds their authority. |

## State and Transition Checkpoints

The deep flow map will define entry condition, visible message, allowed actions, evidence, announcement, and exit condition for each state:

| State | Required behavior |
|---|---|
| `loading` | Preserve context, expose progress without implying success, and provide an understandable delayed/failure outcome. |
| `decision_required` | Name the decision, its owner, why it matters, and available choices. |
| `success` | Confirm the completed step and show the next decision; success must not imply execution approval. |
| `error` | Identify the failed interaction, associate guidance with the affected control, retain safe input where possible, and offer retry or escalation. |
| `blocked` | State the missing evidence or authority, prohibit unsafe continuation, and identify who or what can unblock it. |
| `recovery` | Return the user to the precise incomplete step without losing confirmed context or bypassing a gate. |
| `readiness` | Show satisfied, unsatisfied, and unresolved checks separately; never collapse unknown into pass. |
| `stale-source` | Stop normative guidance/prompt progression, display expected and observed source versions, and require an explicit refresh/review path. |
| `copied` | Confirm the prompt copy through non-visual feedback, keep prompt text reviewable, and explain that copying does not execute anything. |

Transitions to red-team include false readiness, bypass via browser Back/refresh/deep link, stale asynchronous results, duplicated copy actions, lost focus, and recovery loops that silently discard evidence.

## Responsive Checkpoints

The responsive matrix and wireframes will inspect the same information and gates at these representative widths:

| Width | Outline expectation |
|---:|---|
| 320 px | Single-column decision sequence; no horizontal workflow diagram; one Factory step per readable block; persistent context through concise step/progress labels. |
| 768 px | Single- or two-region layout only when controls and reading order remain unambiguous; step sequence remains primary. |
| 1024 px | Supporting context may sit beside the active step without changing DOM/keyboard order or hiding gate evidence. |
| 1440 px | Wider overview and detail can coexist, but line length, hierarchy, and next-action prominence remain controlled. |

Long Factory diagrams must transform into ordered, labelled step sequences on small screens. No information, state, source provenance, or recovery action may be available only by hover, wide canvas, or horizontal drag.

## Accessibility and Interaction Checkpoints

The deep artifacts will define inspectable checks for (`PORTAL_SOURCE`; standards details remain to be selected and cited):

- logical keyboard order, no keyboard trap, and visible focus through every decision and recovery path;
- a working skip-navigation link to the primary content;
- one meaningful page heading and semantic nested headings without skipped structural meaning;
- persistent programmatic labels, instructions, and required-state communication;
- programmatic association between each error and its control plus a discoverable error summary when multiple errors exist;
- screen-reader announcements for loading completion, errors, blocked/readiness changes, stale-source status, and copied confirmation without disruptive repetition;
- contrast requirements for text, controls, focus indicators, status meaning, and disabled states, with no color-only status communication;
- touch targets large enough for reliable use at 320 px and adequate separation between destructive, retry, copy, and continue actions;
- reduced-motion-safe feedback where motion is proposed; and
- equivalent content, ordering, and gate enforcement across viewport sizes and input methods.

## Safe Prompt-Copy Checkpoints

1. Show the complete generated prompt and immutable source version before copy.
2. Require explicit user action to copy; copying must not launch a tool, execute a command, access a path, or upload data.
3. Represent the target as user-entered text for transfer to the local tool; browser validation must not be described as filesystem inspection.
4. Provide visible and announced `copied` feedback, a safe retry on clipboard failure, and manual-selection fallback.
5. Preserve warnings, `PLANNING_ONLY`, absolute-target-path confirmation, inspect-before-write, dry-run, conflict-stop, and no-overwrite requirements in the prompt presentation (`PORTAL_SOURCE`; exact schema depends on PORTAL-C).
6. Treat stale/unknown source versions as blocked rather than copying silently drifted instructions.

## Visual Direction Evidence Boundary

The original visual-direction artifacts are unavailable. PORTAL-B has not seen them and will not claim to have compared them. `VISUAL_DIRECTION_COMPARISON.md` may define a comparison rubric and evidence request, but an actual comparison of the original work is blocked until the artifacts are supplied. Mark owns the final visual decision; PORTAL-B may only provide evidence and a recommendation or decision plan.

## Coordinator Decisions and Checks Requested

Before deep drafting, please confirm or resolve:

1. Approve this flow/state outline as the boundary for the remaining seven deliverables.
2. Confirm the final base `f3586d46ba1268a795acecf0d45405694c6ca235` should replace the historical base in coordinator-owned shared records; no Lane B edit is proposed.
3. Confirm the canonical state vocabulary and cross-lane owners: PORTAL-A for entry/content rules, PORTAL-B for visible interaction behavior, and PORTAL-C for prompt/report/fail-closed mechanics.
4. Decide whether missing original visual artifacts block only an evidence-based comparison/final visual selection or should block the whole lane handoff.
5. Confirm whether three new evidence-backed directions may be proposed if the originals remain unavailable; no unseen comparison will be implied.
6. Confirm the accessibility standard/version and any organizational contrast or touch-target policy that acceptance criteria must cite; until supplied, those numeric thresholds remain `UNRESOLVED` rather than invented.
7. Confirm PORTAL-C will provide the final prompt schema, stale-source detection contract, clipboard failure expectations, and deterministic readiness outputs consumed by the UX.
8. Confirm PORTAL-A will provide final gate copy, terminology, content provenance fields, and role responsibilities consumed by the UX.
9. Confirm no additional authentication, hosting, analytics, localization, tenancy, or remote-execution experience is in scope.

Deep drafting remains paused until the coordinator reviews this outline. No claim of `LANE_READY` is made.
