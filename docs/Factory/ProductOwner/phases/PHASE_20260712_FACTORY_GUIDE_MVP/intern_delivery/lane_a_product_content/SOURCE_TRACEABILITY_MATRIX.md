# PORTAL-A Source Traceability Matrix

## Control Record

| Field | Value |
|---|---|
| Status | `COMPLETE_DRAFT — LANE_READY` |
| Lane posture | `PLANNING_ONLY` |
| Branch | `codex/factory-portal-lane-a-content` |
| Reviewed common base | `9213bef7550bf2e3d9c6e94d157969ed791860d2` |
| Canonical process repository | `https://github.com/EduardoRemedios/factory-starter-kit` |
| Immutable process pin | `06646d789c82cff25cb0acd45372d85274d21750` (`v0.1.0-59-g06646d7`) |
| Phase | `PHASE_20260712_FACTORY_GUIDE_MVP` |

This matrix is the authority index for Lane A. Downstream artifacts cite the trace IDs below; each trace ID resolves to its provenance type and exact evidence here. Portal requirements are not presented as canonical Starter Kit process merely because they are compatible with it.

## Classification Rules

| Classification | Meaning |
|---|---|
| `SOURCED` | The claim is present in an identified source. Its separate `Provenance` value says whether that source is a Portal project requirement or canonical Starter Kit process. |
| `HUMAN_DECISION` | The claim records an authorized human decision already preserved in repository evidence. |
| `INFERENCE` | A proposed planning choice consistent with sources but not required by them. |
| `NON_BLOCKING` | An unresolved item that can be deferred without weakening this planning contract. |
| `BLOCKING` | Missing evidence or a decision that prevents the affected claim or transition. |

No `INFERENCE` becomes normative until coordinator/integration review accepts it. A waiver of a missing source does not reveal or approve that source's contents.

## Provenance Types

| Provenance | Meaning |
|---|---|
| `PORTAL_REQUIREMENT` | A requirement for this Portal assignment, sourced from the approved Phase Brief, work packet, Portal context, architecture, or lane launch record. It is not claimed to be a canonical Starter Kit rule. |
| `STARTER_PROCESS` | A process rule stated directly in the pinned Factory Starter Kit. |
| `HUMAN_DECISION` | A recorded project-specific human decision with durable evidence. |
| `PLANNING_PROPOSAL` | A Lane A inference or unresolved planning choice; it is not authoritative until reviewed. |

## Source Registry

| Source ID | Repository and immutable version | Exact path and relevant section |
|---|---|---|
| `PB` | Factory Portal at base `9213bef7550bf2e3d9c6e94d157969ed791860d2` | `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/PHASE_BRIEF.md`: Phase Goal; Approximate Scope; Hard Constraints; Sprint Budget; PO Authority Notes; Entry Readiness Requirements; Review and Approval Status |
| `WP` | Factory Portal at base `9213bef7550bf2e3d9c6e94d157969ed791860d2` | `INTERN_AI_DEVELOPMENT_WORK_PACKET.md`: §§2–3; §4.2; §§7.1–7.4; §10; §§14–17 |
| `PC` | Factory Portal at base `9213bef7550bf2e3d9c6e94d157969ed791860d2` | `docs/PRODUCT_CONTEXT.md`: Product Purpose; Intended Audiences; Project Modes; Core Product Contract; Source Classification |
| `PA` | Factory Portal at base `9213bef7550bf2e3d9c6e94d157969ed791860d2` | `docs/ARCHITECTURE.md`: System Boundary; Trust Boundary; Architectural Constraints |
| `CTX` | Factory Portal at base `9213bef7550bf2e3d9c6e94d157969ed791860d2` | `intern_delivery/00_CONTEXT_CONFIRMATION.md`: Missing or Deferred Sources; Phase Brief Status; Launch Decision Record |
| `LAUNCH` | Factory Portal at base `9213bef7550bf2e3d9c6e94d157969ed791860d2` | `intern_delivery/01_LANE_LAUNCH_PROPOSAL.md`: Common Allowed and Forbidden Scope; PORTAL-A Launch Prompt |
| `SK-A` | Starter Kit `06646d789c82cff25cb0acd45372d85274d21750` | `AGENTS.md`: §3 Hard Guardrails; §4 Factory Run Preconditions; §6 When Uncertain |
| `SK-ARCH` | Starter Kit `06646d789c82cff25cb0acd45372d85274d21750` | `docs/Factory/ARCHITECTURE.md`: Layer Model; Source-Of-Truth Rule; Non-Goals |
| `SK-ORCH` | Starter Kit `06646d789c82cff25cb0acd45372d85274d21750` | `docs/Factory/ORCHESTRATION.md`: §§0.1, 0.3, 0.5, 0.9; §§4–7 |
| `SK-PO` | Starter Kit `06646d789c82cff25cb0acd45372d85274d21750` | `docs/Factory/ProductOwner/PO_PROCESS.md`: §§0.1–0.2; §§1–3 |
| `SK-PIT` | Starter Kit `06646d789c82cff25cb0acd45372d85274d21750` | `docs/Factory/SCRATCHPAD.md`: `## Active Pitfalls (Mandatory)`, `FP-001` |

## Normative Claims

| Trace ID | Classification | Provenance | Normative claim | Exact evidence |
|---|---|---|---|---|
| `A-NORM-001` | `SOURCED` | `PORTAL_REQUIREMENT` | Present the Portal as a human-facing guide and prompt-preparation experience, not as Factory Core or a replacement for it. | `PB` Phase Goal and Hard Constraint 2; `WP` §§3 and 7.4 |
| `A-NORM-002` | `SOURCED` | `PORTAL_REQUIREMENT` | Lead with the user's next decision, use plain language, and reveal deeper process detail progressively. | `WP` §§3.1–3.2 and 7.1; `PC` Core Product Contract |
| `A-NORM-003` | `SOURCED` | `PORTAL_REQUIREMENT` | Keep human authority visible at consequential decisions and never invent agreement, rationale, ownership, approval, or execution authority. | `PB` Hard Constraints 4–5 and PO Authority Notes; `WP` §§2 and 3.2 |
| `A-NORM-004` | `SOURCED` | `PORTAL_REQUIREMENT` | Support five audiences: Product Owner, technical lead, QA lead, stakeholder, and non-technical operator, without changing the underlying process by role. | `PB` Approximate Scope and Success Looks Like 2; `WP` §§1 and 7.3–7.4; `PC` Intended Audiences |
| `A-NORM-005` | `SOURCED` | `PORTAL_REQUIREMENT` | Support greenfield, single-repository brownfield, and multi-repository brownfield entry paths. | `PB` Phase Goal and Entry Readiness Requirements; `WP` §§1 and 7.3; `PC` Project Modes |
| `A-NORM-006` | `SOURCED` | `PORTAL_REQUIREMENT` | Organize the product into exactly eight top-level areas: Start here; Why Factory; How Factory works; New project guide; Existing project guide; Roles and decisions; Templates and examples; Readiness. | `WP` §7.3 task 4 |
| `A-NORM-007` | `SOURCED` | `PORTAL_REQUIREMENT` | A greenfield product vision with a human-determined material gap must return the visible result `Not ready for Factory` and route the user back to stakeholder alignment. | `PB` Greenfield readiness and Hard Constraint 11; `WP` §3.3 and §7.3 task 7 |
| `A-NORM-008` | `SOURCED` | `PORTAL_REQUIREMENT` | Greenfield vision evidence must cover audience, problem/opportunity, outcome, first useful value, why now, constraints, non-goals, success measures, decision ownership, consulted stakeholders, assumptions, disagreements, and open questions. | `PB` Greenfield readiness; `WP` §3.3 |
| `A-NORM-009` | `SOURCED` | `PORTAL_REQUIREMENT` | Before a brownfield raw brief, the selected local coding tool must inspect code, configuration, tests, CI/CD, build/deployment files, history, and documentation before writing. | `PB` Brownfield readiness and Hard Constraints 8–9, 12; `WP` §§3.4 and 3.6 |
| `A-NORM-010` | `SOURCED` | `PORTAL_REQUIREMENT` | Brownfield readiness requires a reviewed, evidence-backed repo-local context spine: `AGENTS.md`, product context, project state, architecture, repository map when relevant, roadmap, verification, and changelog. | `PB` Brownfield readiness; `WP` §3.4 |
| `A-NORM-011` | `SOURCED` | `PORTAL_REQUIREMENT` | Brownfield evidence must separate observed facts, inference, and unknowns; business rationale and ownership must not be inferred from code alone. | `PB` Brownfield readiness; `WP` §3.4; `PA` Architectural Constraints |
| `A-NORM-012` | `SOURCED` | `PORTAL_REQUIREMENT` | Multi-repository readiness must identify repository scope, purpose, owner, test/deployment/operational boundaries, dependencies, coordinating product-truth repository, local commands, and Factory-run owner. | `PB` Multi-repository readiness; `WP` §3.5 |
| `A-NORM-013` | `SOURCED` | `PORTAL_REQUIREMENT` | Halt multi-repository progress while any repository, ownership, dependency, boundary, coordination, or Factory-run ownership fact determined material by an authorized human/integration owner is unknown. | `PB` Hard Constraints 6 and 13; `WP` §§3.5 and 15 |
| `A-NORM-014` | `SOURCED` | `PORTAL_REQUIREMENT` | Every normative Portal instruction must expose an identifiable source path and immutable source version or carry an explicit unresolved classification. | `PB` Hard Constraint 3 and Success Looks Like 6; `WP` §§3.2 and 7.3–7.4 |
| `A-NORM-015` | `SOURCED` | `PORTAL_REQUIREMENT` | Source metadata must support stale/drift detection; weak or contradictory evidence must be escalated rather than silently normalized. | `WP` §§3.2 and 7.3 task 9 |
| `A-NORM-016` | `SOURCED` | `PORTAL_REQUIREMENT` | The browser must never inspect, read, or upload a user's local project directory; local inspection belongs to an explicitly selected local coding tool. | `PB` Hard Constraints 7–8; `WP` §§3.2 and 3.6; `PA` Trust Boundary |
| `A-NORM-017` | `SOURCED` | `PORTAL_REQUIREMENT` | Preserve `PLANNING_ONLY` until an explicit execution contract, required review gates, and human Go are recorded. | `PB` Hard Constraints 1 and 14; `WP` §2 |
| `A-NORM-018` | `SOURCED` | `PORTAL_REQUIREMENT` | Existing-file conflicts stop the flow before overwrite and must be reported; no silent fallback is allowed. | `PB` Hard Constraint 10; `WP` §3.6; `PA` Architectural Constraints |
| `A-NORM-019` | `SOURCED` | `PORTAL_REQUIREMENT` | Produce 12–20 issue-ready MVP stories with acceptance criteria, dependencies, explicit non-goals, and traceability, bounded to no more than four sprints. | `PB` Sprint Budget; `WP` §7.3 task 10 and §7.4 |
| `A-NORM-020` | `SOURCED` | `STARTER_PROCESS` | A PO-authored raw brief may enter Factory only after its required upstream intent/brief review; the PO cannot authorize execution or orchestrate Factory stages. | `SK-PO` §§0.1–0.2 and §§1–2.4; `SK-ORCH` §0.5 |
| `A-NORM-021` | `SOURCED` | `PORTAL_REQUIREMENT` | Integration begins only after all lane handoffs exist and each lane is evidence-backed `LANE_READY` or `LANE_BLOCKED`. | `WP` §§4.2 and 10 |
| `A-NORM-022` | `SOURCED` | `PORTAL_REQUIREMENT` | Lane A must remain within product/content/IA planning and hand UX mechanics and tool-specific safety contracts to Lanes B and C. | `LAUNCH` Common Allowed and Forbidden Scope and PORTAL-A Launch Prompt; `WP` §§4.2, 7, and 10 |

## Canonical Starter Kit Compatibility Mappings

These mappings show where a Portal requirement must remain compatible with canonical Factory process. They support the Portal design but do not convert the Portal-specific requirement into a Starter Kit claim.

| Portal trace | Canonical Starter mapping | Relationship |
|---|---|---|
| `A-NORM-001` | `SK-ARCH` Layer Model; Source-Of-Truth Rule; Non-Goals | Portal must stay outside Factory Core and must not duplicate its canonical process. |
| `A-NORM-003` | `SK-PO` §0.2 | Portal authority wording must not grant the PO execution or orchestration authority excluded by canonical process. |
| `A-NORM-014` | `SK-A` §6; `SK-ARCH` Source-Of-Truth Rule | Portal traceability supports canonical-source deference when evidence is uncertain. |
| `A-NORM-015` | `SK-A` §§3 and 6; `SK-ORCH` §0.2 | Portal drift behavior is compatible with the canonical requirement to stop/escalate rather than normalize contradictions. |
| `A-NORM-017` | `SK-A` §4; `SK-ORCH` §§0.3 and 5–6 | Portal `PLANNING_ONLY` posture must not bypass Factory run preconditions, required reviews, or human Go. |
| `A-NORM-019` | `SK-PO` §§2.1–2.2 | The Portal backlog is a Portal deliverable; only later brief preparation must conform to the canonical PO process. |

## Human Decisions

| Trace ID | Classification | Decision | Evidence |
|---|---|---|---|
| `A-DEC-001` | `HUMAN_DECISION` | Phase Brief approved for PORTAL-A/B/C planning; lanes remain `PLANNING_ONLY`. | `PB` Review and Approval Status; `CTX` Phase Brief Status and Launch Decision Record |
| `A-DEC-002` | `HUMAN_DECISION` | Eduardo's unavailable revised brief is waived as a planning-lane blocker, without being treated as reviewed. | `PB` Source-waiver record; `CTX` Missing or Deferred Sources |
| `A-DEC-003` | `HUMAN_DECISION` | PORTAL-A/B/C planning launch is approved. | `CTX` Launch Decision Record; `LAUNCH` Status and Launch Gate |
| `A-DEC-004` | `HUMAN_DECISION` | `9213bef7550bf2e3d9c6e94d157969ed791860d2` is the Lane A common base for this deep-draft cycle. | Durable repository record: `https://github.com/jburton121/Factory-Portal/issues/2`, Status (`Common base`); locally reproduce the reviewed parent with `git rev-parse 730235755fc429be692e30512fac48d8ab63158e^`, which returns the recorded base. |

## Inferences and Unresolved Items

`Classification` uses only the vocabulary defined above. `Status` is a separate lifecycle field with values `PROPOSED`, `OPEN`, or `RESOLVED`; lifecycle never changes the item's classification.

| Trace ID | Classification | Status | Item | Effect |
|---|---|---|---|---|
| `A-INF-001` | `INFERENCE` | `PROPOSED` | Use a common content entity model (`Area`, `Journey`, `Gate`, `Decision`, `SourceRef`, `Story`) to connect the seven artifacts. | Proposed for integration review; it does not select an implementation framework or storage design. |
| `A-INF-002` | `INFERENCE` | `PROPOSED` | Use the exact `GateResult` enum `NOT_READY_FOR_FACTORY`, `BLOCKED`, `REVIEW_REQUIRED`, `READY_FOR_BRIEF_REVIEW` and the separate `SourceStatus` enum `CURRENT`, `STALE_SOURCE`, `UNAVAILABLE`, `UNRESOLVED`. | PORTAL-B and PORTAL-C must validate visible behavior and machine-report semantics without merging the two enum domains. |
| `A-INF-003` | `INFERENCE` | `PROPOSED` | Use 3/5/8 relative sizing, assume 20 points of capacity per sprint, type dependencies, and use the proposed critical path/sprint exits for backlog feasibility review. | Planning-only capacity model requiring later authorized Factory/human re-planning if staffing, velocity, or scope differs. |
| `A-NB-001` | `NON_BLOCKING` | `OPEN` | Hosting, authentication, analytics, localization, and tenancy remain undecided and outside Lane A. | Excluded from stories and acceptance criteria. |
| `A-BLOCK-001` | `BLOCKING` | `OPEN` | Any claim said to originate in Eduardo's unavailable revision lacks reviewable evidence. | `BLOCKS_CLAIM`: do not include that claim unless another authoritative source supports it; the waiver applies only to lane progress. |
| `A-BLOCK-002` | `BLOCKING` | `OPEN` | `THEO_FEATURE_REVIEW.md` is absent. | `BLOCKS_PRODUCTION`: do not infer Theo approval; production and later Factory gates remain unchanged. |
| `A-BLOCK-003` | `BLOCKING` | `RESOLVED` | Independent Red Team correction recheck passed and coordinator completion review accepted the Lane A planning package. | The former `BLOCKS_LANE` condition is discharged; Lane A may be `LANE_READY` for cross-lane planning integration without granting merge, implementation, production, or Factory-execution authority. |

## Coverage Audit

| Required coverage | Trace evidence | Artifact evidence |
|---|---|---|
| Eight top-level areas | `A-NORM-006` | `INFORMATION_ARCHITECTURE.md` |
| Five audiences | `A-NORM-004` | `ROLE_JOURNEYS.md` |
| Three project modes | `A-NORM-005` | `ENTRY_GATES.md`; `ROLE_JOURNEYS.md` |
| Greenfield `Not ready for Factory` | `A-NORM-007`–`A-NORM-008` | `ENTRY_GATES.md` |
| Brownfield context-spine gate | `A-NORM-009`–`A-NORM-011` | `ENTRY_GATES.md` |
| Multi-repository halt | `A-NORM-012`–`A-NORM-013` | `ENTRY_GATES.md` |
| Immutable source/version metadata | `A-NORM-014`–`A-NORM-015` | `CONTENT_MODEL.md` |
| 12–20 issue-ready stories | `A-NORM-019` | `MVP_BACKLOG.md` (16 stories) |
| Maximum four sprints | `A-NORM-019` | `MVP_BACKLOG.md` |
| Classification separation | Matrix rules and unresolved register | All seven artifacts |
