# PORTAL-A Source Traceability Matrix — Outline Review Draft

## Control Record

| Field | Value |
|---|---|
| Status | `OUTLINE_REVIEW_DRAFT` — coordinator approval required before deep drafting |
| Posture | `PLANNING_ONLY` |
| Lane | `PORTAL-A` — product, content, and information architecture |
| Branch | `codex/factory-portal-lane-a-content` |
| Common base | `f3586d46ba1268a795acecf0d45405694c6ca235` (coordinator-provided final base; GitHub issue #2) |
| Canonical process source | `EduardoRemedios/factory-starter-kit` |
| Immutable source pin | `06646d789c82cff25cb0acd45372d85274d21750` (`v0.1.0-59-g06646d7`) |
| Phase | `PHASE_20260712_FACTORY_GUIDE_MVP` |

This file is the single pre-deep-draft outline requested for Lane A. It is not the completed traceability matrix and does not mark the lane `LANE_READY`.

## Authority and Classification Contract

Planned normative content will carry a source ID tied to the immutable source pin, or one explicit classification: `BLOCKING`, `NON_BLOCKING`, or `INFERENCE`. Human decisions will cite their recorded decision evidence. The lane will not present an unavailable or unreviewed source as reviewed.

Current source posture:

- Eduardo's revised source brief remains unavailable. Its absence is waived as a planning-lane blocker, but the revision was not reviewed.
- `THEO_FEATURE_REVIEW.md` is absent and Theo approval is not inferred.
- The Phase Brief is approved only for the three planning lanes.
- No Factory run, production implementation, execution prompt, or merge is authorized.

## Planned Source Registry

| Source ID | Source | Planned use |
|---|---|---|
| `PORTAL-PB` | Portal `PHASE_BRIEF.md`, approved planning version at the common base | Phase goal, scope, audiences, modes, gates, constraints, sprint budget, success outcomes |
| `PORTAL-WP` | Portal `INTERN_AI_DEVELOPMENT_WORK_PACKET.md`, especially §§2–3, 7, 10, and 14–17 | Lane outputs, quality bar, product contract, integration expectations, handoff rules |
| `PORTAL-CTX` | Portal context spine and `intern_delivery/00_CONTEXT_CONFIRMATION.md` | Current decisions, posture, missing sources, repository boundary |
| `SK-AGENTS` | Starter Kit `AGENTS.md` at `06646d7` | Guardrails, uncertainty handling, Factory preconditions |
| `SK-ARCH` | Starter Kit `docs/Factory/ARCHITECTURE.md` at `06646d7` | Factory Core versus Portal/project-adapter boundary and source-of-truth rule |
| `SK-ORCH` | Starter Kit `docs/Factory/ORCHESTRATION.md` at `06646d7` | Planning-first order, `PLANNING_ONLY`, execution authorization, human gate |
| `SK-PO` | Starter Kit `docs/Factory/ProductOwner/PO_PROCESS.md` at `06646d7` | Phase/sprint authority, budget, brief review, escalation boundaries |
| `DECISION-MARK` | Recorded Mark decisions relayed by Jack and reflected in the common base / issue #2 | Planning-lane approval and missing-revision waiver only |

Deep drafting will add section-level references and claim IDs; it will not cite branch tips where an immutable commit is available.

## Seven-Deliverable Outline and Source Map

| Deliverable | Planned outline | Primary sources | Required proof before completion |
|---|---|---|---|
| `SOURCE_TRACEABILITY_MATRIX.md` | Source registry; claim IDs; normative claim-to-source table; decision evidence; unresolved register; source/version metadata | All registry sources | Every normative instruction is sourced or explicitly unresolved |
| `INFORMATION_ARCHITECTURE.md` | Eight top-level areas; navigation relationships; progressive disclosure; mode and role entry points | `PORTAL-PB`, `PORTAL-WP`, `SK-ARCH` | All eight areas are present without implying that Portal replaces Factory Core |
| `ROLE_JOURNEYS.md` | Product Owner, technical lead, QA lead, stakeholder, and non-technical operator journeys; human-owned decisions; shared process checkpoints | `PORTAL-PB`, `PORTAL-WP`, `SK-PO`, `SK-ORCH` | Five audiences have distinct language without changing the underlying process |
| `ENTRY_GATES.md` | Greenfield, single-repository brownfield, and multi-repository paths; blocked and recovery outcomes | `PORTAL-PB`, `PORTAL-WP`, `SK-ORCH` | Explicit `Not ready for Factory`, brownfield context-spine review, and unknown multi-repo boundary halt |
| `CONTENT_MODEL.md` | Page/step/decision/gate/source metadata; version and drift fields; status vocabulary; ownership rules | `PORTAL-PB`, `PORTAL-WP`, `SK-ARCH` | Source path, immutable version, classification, review state, and stale-source handling are representable |
| `MVP_BACKLOG.md` | 12–20 issue-ready stories with acceptance criteria, dependencies, trace IDs, non-goals, and sprint allocation | `PORTAL-PB`, `PORTAL-WP`, all preceding Lane A artifacts | Stories fit a realistic maximum four-sprint boundary and do not authorize production work |
| `HANDOFF.md` | Required lane status, outputs, sources, decisions, assumptions, issues, verification, dependencies, and reviewer requests | `PORTAL-WP` §14 plus all Lane A artifacts | `LANE_READY` only when every Lane A quality gate is evidenced; otherwise `LANE_BLOCKED` |

## Coverage Checkpoints

Deep drafting must demonstrate all checkpoints below:

- **Eight top-level areas:** Start here; Why Factory; How Factory works; New project guide; Existing project guide; Roles and decisions; Templates and examples; Readiness.
- **Five audiences:** Product Owner; technical lead; QA lead; stakeholder; non-technical operator.
- **Three project modes:** greenfield; single-repository brownfield; multi-repository brownfield.
- **Greenfield gate:** materially incomplete stakeholder-aligned vision produces the visible result `Not ready for Factory` and a stakeholder-alignment recovery route.
- **Brownfield gate:** the local coding tool inspects before writing and creates or adapts the evidence-backed context spine for human review before a raw brief.
- **Multi-repository gate:** unknown material repository, owner, dependency, test, deployment, operational, coordination, or Factory-run ownership boundaries halt progress.
- **Source/version metadata:** normative content exposes source repository, source path, immutable commit/version, claim classification, and review/drift status.
- **MVP backlog:** 12–20 issue-ready stories include acceptance criteria, dependencies, non-goals, and trace IDs.
- **Four-sprint boundary:** product/content foundation; responsive and accessible experience; safe scaffolding and prompt flow; validation, integration, and polish.
- **Evidence separation:** sourced requirements, human decisions, `INFERENCE`, `NON_BLOCKING`, and `BLOCKING` items remain distinguishable in every artifact.

## Initial Normative Claim Scaffold

| Claim ID | Planned Portal instruction | Source/classification |
|---|---|---|
| `A-NORM-001` | Keep human authority visible at consequential checkpoints. | `PORTAL-PB` Hard Constraints; `SK-ORCH` §§0.3 and 5 |
| `A-NORM-002` | Do not proceed from incomplete greenfield vision; show `Not ready for Factory`. | `PORTAL-PB` Greenfield readiness; `PORTAL-WP` §3.3 |
| `A-NORM-003` | Require inspected, evidence-backed brownfield context before a raw brief. | `PORTAL-PB` Brownfield readiness; `PORTAL-WP` §3.4 |
| `A-NORM-004` | Halt multi-repository adoption on material unknown boundaries. | `PORTAL-PB` Multi-repository readiness; `PORTAL-WP` §3.5 |
| `A-NORM-005` | Do not present the Portal as Factory Core or silently fork Factory Core. | `SK-ARCH` Source-Of-Truth Rule; `PORTAL-PB` Hard Constraint 2 |
| `A-NORM-006` | Show immutable provenance for normative Portal guidance. | `PORTAL-PB` Hard Constraint 3; `PORTAL-WP` §3.2 |
| `A-NORM-007` | Preserve `PLANNING_ONLY` until explicit execution authorization and human Go. | `SK-ORCH` §§0.3 and 5; `PORTAL-PB` Hard Constraints 1 and 14 |
| `A-NORM-008` | The browser must not read or upload a user's local project directory. | `PORTAL-PB` Hard Constraints 7–8; `PORTAL-WP` §3.2 |
| `A-NORM-009` | Scope issue-ready MVP work to no more than four sprints. | `PORTAL-PB` Sprint Budget; `SK-PO` §2.1 |
| `A-UNRESOLVED-001` | Any requirement claimed to originate in Eduardo's unavailable revision. | `BLOCKING` for that claim; revision waiver does not make its contents known |
| `A-UNRESOLVED-002` | Any requirement claimed to have Theo's approval. | `BLOCKING`; Theo artifact is absent |

## Cross-Lane Dependencies to Preserve

- PORTAL-B needs Lane A's stable area names, journey decisions, gate outcomes, and content-state vocabulary.
- PORTAL-C needs Lane A's gate inputs, provenance fields, project-mode definitions, and safe next-action wording.
- Lane A will not define UX mechanics owned by PORTAL-B or tool-specific safety behavior owned by PORTAL-C; conflicts will be handed to integration.

## Coordinator Decisions and Checks Requested

Before deep drafting, please:

1. Confirm this outline uses the correct final common base and decision evidence despite historical pre-merge SHAs in repository files.
2. Approve the source-ID and claim-classification scheme for use across all seven artifacts.
3. Confirm the eight area names and the four provisional sprint buckets remain the integration vocabulary.
4. Confirm that the missing Eduardo revision and absent Theo review remain recorded limitations, not invented sources or approvals.
5. Check that Lane B and Lane C can consume the proposed journey, gate, metadata, and state outputs without Lane A entering their owned scope.
6. Authorize deep drafting only after this outline passes coordinator review.
