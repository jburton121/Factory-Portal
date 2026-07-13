# Factory Portal MVP Backlog

## Status and Boundary

`COMPLETED_DRAFT — PLANNING_ONLY`

This is a proposed issue-ready backlog for a later authorized MVP. It is not an execution plan, Factory pack, implementation prompt, or authorization to build. All stories preserve `PLANNING_ONLY` until the required Factory and human gates are recorded. `[A-NORM-017] [A-NORM-019] [A-NORM-020]`

## Four-Sprint Allocation

| Sprint | Boundary | Stories | Exit theme |
|---:|---|---|---|
| 1 | Product and content foundation | `A-MVP-01`–`A-MVP-04` | Eight-area semantic/content contract accepted; no navigation implementation is assumed |
| 2 | Responsive and accessible experience | `A-MVP-05`–`A-MVP-08` | Five-audience, three-mode journeys and gate semantics integrated with Lane B |
| 3 | Safe scaffolding and launch-prompt flow | `A-MVP-09`–`A-MVP-12` | Browser/local-tool content boundary and deterministic gate inputs integrated with Lane C |
| 4 | Validation, integration, and polish | `A-MVP-13`–`A-MVP-16` | Drift, coverage, terminology, and internal review evidence complete |

The allocation contains 16 stories, within the required 12–20 range and maximum four-sprint budget. `[A-NORM-019]`

## Sizing, Capacity, and Dependency Assumptions

This entire sizing, capacity, dependency, and critical-path model is the explicit planning inference `A-INF-003`.

- Relative sizing uses `3`, `5`, or `8` points. A `3` is a bounded content/contract change, `5` spans multiple artifacts or one cross-lane contract, and `8` must be split before sprint commitment.
- Planning capacity is **20 points per sprint** for one small cross-functional delivery unit, with review and correction included. The proposed loads are Sprint 1: 18, Sprint 2: 18, Sprint 3: 16, Sprint 4: 18. This leaves 10 points of total four-sprint contingency and contains no committed `8`-point story.
- `BLOCKING_PREREQUISITE` means the story cannot meet its acceptance criteria until that dependency is accepted. `COORDINATION` means another lane/reviewer must reconcile an interface, but independent drafting may proceed.
- A sprint exit is feasible only when every story's acceptance criteria and blocking prerequisites are complete and its named verification owner has recorded the evidence. Coordination items that change semantics become blocking before exit rather than silently carrying forward.
- These are planning assumptions, not approved staffing, velocity, or implementation authorization. Material capacity change requires backlog re-planning through the authorized Factory/human process. `[A-NORM-017] [A-NORM-019] [A-NORM-020] [A-INF-003]`

## Critical Path

`A-MVP-03` provenance → `A-MVP-04` shared semantics → `A-MVP-05` mode entry → `A-MVP-07`/`A-MVP-08` gate semantics → `A-MVP-10` gate inputs → `A-MVP-11` recovery wording → `A-MVP-12` planning-only outputs → `A-MVP-13` drift → `A-MVP-14` coverage → `A-MVP-15` integration → `A-MVP-16` review package.

`A-MVP-01` establishes the semantic eight-area map without depending on PORTAL-B navigation implementation. Lane B navigation treatment is a coordination input to the Sprint 2 experience integration, removing the earlier circular sequencing.

## Sprint 1 — Product and Content Foundation

### A-MVP-01 — Establish the eight-area Portal map

**User story:** As a first-time user, I want eight clearly named areas organized around my next decision so that I can orient without learning the full Factory vocabulary.

**Acceptance criteria:**

- All eight required top-level areas exist once and use the approved names/order.
- Each area states the user question, applicable modes, audiences, and next gate/action.
- Content distinguishes Portal guidance from Factory Core and links to immutable evidence.

**Size:** 5 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: accepted Lane A information architecture. `COORDINATION`: PORTAL-B navigation treatment, required for Sprint 2 integration but not for this semantic map.

**Verification owner:** Lane A Product Owner/content reviewer, with coordinator confirmation of the eight required names.

**Non-goals:** Search, personalization engine, CMS selection, visual styling, or a copy of Factory Core.

**Trace IDs:** `A-NORM-001`, `A-NORM-002`, `A-NORM-006`, `A-NORM-014`.

### A-MVP-02 — Publish plain-language “Why Factory” and “How Factory works” content

**User story:** As a stakeholder or non-technical operator, I want a plain-language explanation of intent, constraints, verification, and human gates so that I understand why implementation does not begin immediately.

**Acceptance criteria:**

- Content explains planning-first order and the difference between brief review, Factory pack review, human Go, and execution.
- Human authority and `PLANNING_ONLY` are visible at every consequential transition.
- No wording promises automatic delivery, replaces testing, or grants AI approval authority.

**Size:** 3 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-01` and the accepted source traceability model. `COORDINATION`: none.

**Verification owner:** Lane A content reviewer and human Product Owner authority reviewer.

**Non-goals:** Full stage-by-stage training course, execution controls, or production run initialization.

**Trace IDs:** `A-NORM-001`–`A-NORM-003`, `A-NORM-017`, `A-NORM-020`.

### A-MVP-03 — Attach immutable provenance to normative guidance

**User story:** As a reviewer, I want every normative instruction to expose its exact source and immutable version so that I can audit accuracy and detect drift.

**Acceptance criteria:**

- Every normative content record has a trace ID and source path/section/full commit, or an explicit unresolved classification.
- Human decisions link to reviewable decision evidence rather than being presented as process-source text.
- `UNAVAILABLE`, `STALE_SOURCE`, and `UNRESOLVED` are visibly distinct from `CURRENT`.

**Size:** 5 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: accepted Lane A content model and accessible pinned Starter Kit evidence. `COORDINATION`: coordinator source-pin confirmation.

**Verification owner:** Independent traceability reviewer.

**Non-goals:** Automatically updating to a moving branch, remote content ingestion, or claiming Eduardo's unavailable revision was reviewed.

**Trace IDs:** `A-NORM-014`, `A-NORM-015`, `A-DEC-002`, `A-BLOCK-001`, `A-BLOCK-002`.

### A-MVP-04 — Define shared content and decision entities

**User story:** As a Portal maintainer, I want consistent definitions for areas, claims, journeys, gates, decisions, and source references so that the three lanes can integrate without semantic drift.

**Acceptance criteria:**

- Each entity has required fields, ownership, classification, and trace relationships.
- Decision records cannot become decided without human evidence.
- The model remains technology-neutral and records `A-INF-001`/`A-INF-002` as integration decisions.

**Size:** 5 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-03`. `COORDINATION`: PORTAL-B and PORTAL-C review of cross-lane fields; semantic conflicts block Sprint 1 exit.

**Verification owner:** Integration reviewer, with Lane A accountable for the semantic contract.

**Non-goals:** Database schema, API design, CMS product selection, analytics, or tenancy.

**Trace IDs:** `A-NORM-003`, `A-NORM-014`, `A-NORM-022`, `A-INF-001`, `A-INF-002`.

## Sprint 2 — Responsive and Accessible Experience

### A-MVP-05 — Provide mode selection and decision-first entry

**User story:** As any intended audience, I want to select greenfield, single-repository, or multi-repository context and see the next required decision so that I enter the correct governed path.

**Acceptance criteria:**

- All three modes are explicit and mutually understandable.
- Mode choice routes to the correct gate without declaring readiness.
- Current posture and source version remain visible after selection.

**Size:** 3 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-01`, `A-MVP-03`, and `A-MVP-04`. `COORDINATION`: PORTAL-B flow specification.

**Verification owner:** PORTAL-B flow reviewer and Lane A gate-semantics reviewer.

**Non-goals:** Automatic project detection, browser filesystem inspection, or execution.

**Trace IDs:** `A-NORM-002`, `A-NORM-005`, `A-NORM-014`, `A-NORM-016`, `A-NORM-017`.

### A-MVP-06 — Deliver five role-aware journeys

**User story:** As a Product Owner, technical lead, QA lead, stakeholder, or non-technical operator, I want guidance emphasizing my contribution and decisions so that I can act without being assigned false authority.

**Acceptance criteria:**

- Each of the five audiences has a journey for all applicable project modes.
- Journeys identify contributed evidence, review/decision responsibilities, and prohibited authority.
- Role-specific wording references one shared process and cannot bypass gates.

**Size:** 5 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-05` and accepted Lane A role journeys. `COORDINATION`: PORTAL-B accessible flow treatment.

**Verification owner:** Lane A role/authority reviewer plus PORTAL-B accessibility reviewer.

**Non-goals:** Role-based access control, accounts, authentication, or separate role-specific Factory processes.

**Trace IDs:** `A-NORM-003`–`A-NORM-005`, `A-NORM-020`.

### A-MVP-07 — Show the greenfield `Not ready for Factory` gate

**User story:** As a Product Owner, I want incomplete vision evidence to produce a precise `Not ready for Factory` result so that I return to stakeholder alignment instead of creating a weak raw brief.

**Acceptance criteria:**

- The gate evaluates all 13 required vision evidence categories.
- Human-determined material gaps produce `NOT_READY_FOR_FACTORY` with the exact visible label **Not ready for Factory**, named gaps, materiality decision evidence/owner, and recovery.
- AI can structure/challenge evidence but cannot infer stakeholder agreement or adjudicate materiality.

**Size:** 5 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-05`, `A-MVP-06`, and accepted greenfield gate semantics. `COORDINATION`: PORTAL-B blocked/recovery presentation.

**Verification owner:** Human Product Owner/stakeholder authority reviewer and PORTAL-B state reviewer.

**Non-goals:** Automated stakeholder approval, AI-authored business rationale, or raw-brief submission without review.

**Trace IDs:** `A-NORM-003`, `A-NORM-007`, `A-NORM-008`, `A-NORM-020`.

### A-MVP-08 — Show brownfield and multi-repository readiness gates

**User story:** As a technical or QA lead, I want explicit inspection, context-spine, repository-map, and halt requirements so that readiness is evidence-backed.

**Acceptance criteria:**

- Single-repo readiness lists inspection coverage, minimum context spine, classification, conflict, and human review requirements.
- Multi-repo readiness lists every required repository/owner/boundary/dependency/coordinator fact.
- Any material unknown produces a blocked result and safe recovery; no false readiness is shown.

**Size:** 5 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-05`, `A-MVP-06`, and accepted brownfield/multi-repository gate semantics. `COORDINATION`: PORTAL-B state behavior and PORTAL-C report semantics; unresolved semantic mismatch blocks Sprint 2 exit.

**Verification owner:** Technical lead and QA lead reviewers, with PORTAL-C validating report semantics.

**Non-goals:** Browser repository scanning, inferred ownership from code/history, or silent conflict resolution.

**Trace IDs:** `A-NORM-009`–`A-NORM-013`, `A-NORM-016`, `A-NORM-018`.

## Sprint 3 — Safe Scaffolding and Launch-Prompt Flow

### A-MVP-09 — Explain the browser/local-tool boundary

**User story:** As a user, I want to understand exactly what the browser and local coding tool may do so that my project files remain local and actions stay explicit.

**Acceptance criteria:**

- Portal content states that the browser never reads, inspects, or uploads local directories.
- Local inspection begins only after explicit tool selection and instruction.
- The content never describes opaque remote execution as the primary path.
- Lane A verifies semantic/content requirements only; PORTAL-C owns technical enforcement and verification of the browser/local-tool boundary.

**Size:** 3 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-02` and `A-MVP-05`. `COORDINATION`: PORTAL-C bootstrap/enforcement contract and PORTAL-B interaction copy; technical enforcement is not a Lane A exit claim.

**Verification owner:** Lane A content reviewer for wording; PORTAL-C security/contract reviewer for technical enforcement.

**Non-goals:** Tool implementation, remote executor, browser file picker, or project upload.

**Trace IDs:** `A-NORM-016`, `A-NORM-017`, `A-NORM-022`.

### A-MVP-10 — Collect minimum source-backed gate inputs

**User story:** As a user preparing a local-tool instruction, I want the Portal to request only the mode, tool context, absolute path, and gate evidence needed for safe planning so that the prompt is unambiguous.

**Acceptance criteria:**

- Content requirements distinguish user-entered facts, human decisions, inferred suggestions, and unresolved gaps.
- Brownfield instructions require an absolute target path and inspection before writing.
- Multi-repo instructions require repository scope/ownership/boundaries before readiness.

**Size:** 5 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-04`, `A-MVP-07`, and `A-MVP-08`. `COORDINATION`: PORTAL-C input/output schema.

**Verification owner:** PORTAL-C schema reviewer and Lane A provenance reviewer.

**Non-goals:** Tool-specific syntax, target-path validation implementation, or collection of secrets.

**Trace IDs:** `A-NORM-003`, `A-NORM-009`, `A-NORM-012`–`A-NORM-014`, `A-NORM-022`.

### A-MVP-11 — Provide safe conflict and missing-evidence wording

**User story:** As a brownfield user, I want conflicts and missing evidence explained with an exact next action so that nothing is overwritten or silently assumed.

**Acceptance criteria:**

- Content distinguishes missing path, incomplete inspection, existing-file conflict, unknown owner, and `STALE_SOURCE`.
- Every non-ready result names the reason, affected evidence, owner when known, and safe recovery.
- No recovery copy recommends overwrite, silent fallback, or business inference from code.

**Size:** 5 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-08` and `A-MVP-10`. `COORDINATION`: PORTAL-C fail-closed scenarios and PORTAL-B error/recovery behavior.

**Verification owner:** QA lead with PORTAL-B and PORTAL-C contract reviewers.

**Non-goals:** Automated merge/conflict resolution, file mutation, or technical error-code design owned by PORTAL-C.

**Trace IDs:** `A-NORM-011`, `A-NORM-013`, `A-NORM-015`, `A-NORM-018`, `A-NORM-022`.

### A-MVP-12 — Preserve planning-only next actions

**User story:** As a reviewer, I want every launch and readiness message to preserve `PLANNING_ONLY` so that copied guidance cannot be mistaken for implementation authorization.

**Acceptance criteria:**

- Every gate/report content contract includes current posture and the next authorized planning action.
- `READY_FOR_BRIEF_REVIEW` is explicitly distinct from Factory-run, pack, Go, and execution approval.
- No content generates or recommends an execution prompt under the current posture.

**Size:** 3 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-02` and `A-MVP-07`–`A-MVP-11`. `COORDINATION`: PORTAL-C prompt/report schema; contradictory posture semantics block Sprint 3 exit.

**Verification owner:** Coordinator/human authority reviewer and PORTAL-C report reviewer.

**Non-goals:** Execution-mode switch, Factory-run initialization, production code, or human Go.

**Trace IDs:** `A-NORM-003`, `A-NORM-017`, `A-NORM-020`.

## Sprint 4 — Validation, Integration, and Polish

### A-MVP-13 — Detect and display source drift

**User story:** As a reviewer, I want stale or unavailable source evidence surfaced before readiness so that outdated normative guidance cannot silently pass.

**Acceptance criteria:**

- `SourceStatus` uses exactly `CURRENT`, `STALE_SOURCE`, `UNAVAILABLE`, and `UNRESOLVED`, separately from `GateResult`.
- Affected claims and dependent areas/gates are identifiable.
- Revalidation requires exact repository/path/commit/section evidence and never treats a waiver as reviewed content.

**Size:** 5 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-03`, `A-MVP-04`, and `A-MVP-12`. `COORDINATION`: PORTAL-C source-version verification and PORTAL-B `STALE_SOURCE` presentation.

**Verification owner:** Independent source-trace reviewer plus PORTAL-C verifier.

**Non-goals:** Automatic moving-branch updates, invisible content replacement, or Eduardo-revision reconstruction.

**Trace IDs:** `A-NORM-014`, `A-NORM-015`, `A-DEC-002`, `A-BLOCK-001`.

### A-MVP-14 — Verify requirement and audience coverage

**User story:** As a QA lead, I want a reviewable coverage report so that every area, audience, mode, gate, claim, and story can be checked before handoff.

**Acceptance criteria:**

- Coverage includes eight areas, five audiences, three modes, greenfield/brownfield/multi-repo gates, and all normative trace IDs.
- Missing mappings fail the review and identify the affected artifact.
- The report distinguishes self-check, independent Red Team, coordinator review, and human approval.

**Size:** 5 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-01`–`A-MVP-13`. `COORDINATION`: integration requirement-to-verification matrix.

**Verification owner:** Independent Red Team reviewer.

**Non-goals:** Claiming application tests or Factory validators passed when they did not run.

**Trace IDs:** `A-NORM-004`–`A-NORM-006`, `A-NORM-014`, `A-NORM-019`, `A-NORM-021`.

### A-MVP-15 — Reconcile cross-lane terminology and ownership

**User story:** As the integration reviewer, I want Lane A meanings reconciled with Lane B states and Lane C report contracts so that users receive one consistent, testable message.

**Acceptance criteria:**

- Each gate result has a PORTAL-B visible behavior and PORTAL-C evidence/report mapping.
- Duplicated or contradictory terms are recorded and resolved by integration, not silently normalized.
- Lane ownership remains explicit; no lane approves its own scope expansion.

**Size:** 5 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: completed PORTAL-A/B/C handoffs and `A-MVP-14`. `COORDINATION`: integration resolution owners for every terminology conflict.

**Verification owner:** Integration reviewer/coordinator; no originating lane self-approves a conflict resolution.

**Non-goals:** Editing other lanes from Lane A, selecting hosting/authentication, or authorizing implementation.

**Trace IDs:** `A-NORM-021`, `A-NORM-022`, `A-INF-001`, `A-INF-002`.

### A-MVP-16 — Prepare the internal MVP review package

**User story:** As Mark and the human sponsor, we want a concise evidence package showing scope, decisions, verification, gaps, and four-sprint outcomes so that we can decide the next Factory step safely.

**Acceptance criteria:**

- Package links all lane handoffs, traceability, unresolved issues, and verification evidence.
- Eduardo's missing revision waiver and Theo's absent review are recorded accurately without invented approval.
- The package stops before implementation and states the exact human/process decision required next.

**Size:** 3 points.

**Dependencies:** `BLOCKING_PREREQUISITE`: `A-MVP-13`–`A-MVP-15`, all lane handoffs, and independent review. `COORDINATION`: Mark/human sponsor review scheduling.

**Verification owner:** Coordinator prepares evidence; Mark and the human sponsor retain the stated review/decision authority.

**Non-goals:** Merge authorization, human Go, execution enablement, production code, or a completed Factory pack unless separately authorized.

**Trace IDs:** `A-NORM-003`, `A-NORM-017`, `A-NORM-020`, `A-NORM-021`, `A-DEC-002`, `A-BLOCK-002`.

## Budget and Scope Check

- Story count: **16** (`PASS` against 12–20).
- Sprint count: **4 maximum** (`PASS` against phase budget).
- Estimated load: **70 points** against **80 points** assumed four-sprint capacity; each sprint remains at or below 20 points.
- Hosting, authentication, analytics, localization, tenancy, remote execution, and production implementation are excluded. `A-NB-001`
- Sprint allocation is a planning proposal; final execution sequencing requires the Factory planning process and human authorization. `[A-NORM-017] [A-NORM-020]`
