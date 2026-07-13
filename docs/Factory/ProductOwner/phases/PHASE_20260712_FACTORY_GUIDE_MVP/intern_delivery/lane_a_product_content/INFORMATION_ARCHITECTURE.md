# Factory Portal Information Architecture

## Status and Boundary

`COMPLETED_DRAFT — PLANNING_ONLY`

This information architecture organizes source-backed guidance around the next human decision. It does not reproduce Factory Core, define production routes, or prescribe visual and responsive behavior. Normative statements cite trace IDs from `SOURCE_TRACEABILITY_MATRIX.md`.

## Navigation Model

The primary navigation contains exactly eight top-level areas. The first screen asks for project mode and immediate goal; audience selection changes explanatory emphasis, not process rules. `[A-NORM-002] [A-NORM-004] [A-NORM-005] [A-NORM-006]`

| Order | Top-level area | User question answered | Primary content | Mode coverage | Trace IDs |
|---:|---|---|---|---|---|
| 1 | Start here | “What should I do next?” | Audience orientation, project-mode choice, posture, source version, and next gate | All modes | `A-NORM-002`, `A-NORM-004`, `A-NORM-005`, `A-NORM-014`, `A-NORM-017` |
| 2 | Why Factory | “Why plan before implementation?” | Intent, constraints, verification, human authority, and Portal/Core boundary | All modes | `A-NORM-001`, `A-NORM-003`, `A-NORM-017`, `A-NORM-020` |
| 3 | How Factory works | “What is the governed path?” | Plain-language overview from phase intent and reviewed brief to Factory pack and human Go | All modes | `A-NORM-002`, `A-NORM-017`, `A-NORM-020` |
| 4 | New project guide | “Is my greenfield idea ready?” | Vision checklist, `Not ready for Factory`, recovery, and raw-brief boundary | Greenfield | `A-NORM-007`, `A-NORM-008`, `A-NORM-020` |
| 5 | Existing project guide | “What evidence must be established first?” | Single-repo inspection/context spine and multi-repo map/halt rules | Single- and multi-repo brownfield | `A-NORM-009`–`A-NORM-013`, `A-NORM-016`, `A-NORM-018` |
| 6 | Roles and decisions | “Who contributes, decides, reviews, and authorizes?” | Five audience journeys, decision ownership, escalation, and prohibited authority | All modes | `A-NORM-003`, `A-NORM-004`, `A-NORM-020` |
| 7 | Templates and examples | “What evidence shape should I prepare?” | Source-pinned examples of vision fields, context spine, repository map, and reports | All modes | `A-NORM-008`, `A-NORM-010`, `A-NORM-012`, `A-NORM-014` |
| 8 | Readiness | “May this project advance, and why?” | Gate result, missing evidence, source status, reviewer action, recovery, and posture | All modes | `A-NORM-007`, `A-NORM-013`–`A-NORM-018` |

## Progressive Disclosure

Every area uses three content depths. `[A-NORM-002]`

1. **Decision summary:** the next question, current posture, and one primary action.
2. **Evidence checklist:** required inputs, owners, and blocking gaps.
3. **Factory detail:** source path/version, formal terminology, and related process contract.

The user must be able to reveal source evidence without leaving the decision context. Normative content always exposes its immutable provenance or unresolved status. `[A-NORM-014] [A-NORM-015]`

## Entry and Cross-Link Rules

- `Start here` routes greenfield users to `New project guide` and brownfield users to `Existing project guide`; it never labels a project ready by itself. `[A-NORM-005] [A-NORM-007] [A-NORM-009]`
- Any gate outcome links to `Readiness`, the missing evidence, the human owner, and a safe recovery action. `[A-NORM-003] [A-NORM-007] [A-NORM-013]`
- Role explanations link to the same underlying gate content rather than duplicating role-specific process variants. `[A-NORM-004]`
- Template examples display source version and are illustrative until the user supplies project evidence; examples cannot establish stakeholder agreement or ownership. `[A-NORM-003] [A-NORM-014]`
- Brownfield pages explain that inspection occurs in the selected local tool, not in the browser. `[A-NORM-016]`
- No area exposes an action that implies Factory execution while posture is `PLANNING_ONLY`. `[A-NORM-017]`

## Mode-Specific Content Spine

| Mode | Entry | Required sequence | Terminal planning outcomes |
|---|---|---|---|
| Greenfield | Start here → New project guide | Record vision fields → identify human decision owner → evaluate completeness → stakeholder alignment or reviewed raw-brief preparation | `NOT_READY_FOR_FACTORY`, `REVIEW_REQUIRED`, or `READY_FOR_BRIEF_REVIEW` |
| Single-repo brownfield | Start here → Existing project guide | Select local tool → confirm absolute path → inspect repository → create/adapt context spine → human review → raw-brief preparation | `BLOCKED`, `REVIEW_REQUIRED`, or `READY_FOR_BRIEF_REVIEW` |
| Multi-repo brownfield | Start here → Existing project guide | Complete single-repo evidence per repository → map ownership/boundaries/dependencies → name coordinator and Factory-run owner → human review | `BLOCKED`, `REVIEW_REQUIRED`, or `READY_FOR_BRIEF_REVIEW` |

The terminal values above use the proposed `GateResult` enum under `A-INF-002`. Source provenance uses the separate `SourceStatus` enum (`CURRENT`, `STALE_SOURCE`, `UNAVAILABLE`, `UNRESOLVED`); PORTAL-B and PORTAL-C must validate visible and report-level behavior without merging the two domains.

## Content Ownership Boundaries

| Concern | Owner | Lane A output |
|---|---|---|
| Meaning, labels, required evidence, and source traceability | PORTAL-A | Areas, journeys, gates, content entities, backlog |
| Interaction flow, responsive transformations, accessibility, and visual states | PORTAL-B | Lane A supplies state meaning only |
| Tool prompts, schemas, fixtures, and fail-closed technical verification | PORTAL-C | Lane A supplies gate inputs and safe wording only |
| Cross-lane terminology and conflicts | Integration | Lane A flags proposals; it does not resolve other lanes unilaterally |

This ownership split is mandatory for the lane assignment. `[A-NORM-021] [A-NORM-022]`

## Inferences Requiring Integration Review

- `A-INF-001`: Treat areas, journeys, gates, decisions, source references, and stories as linked content entities.
- `A-INF-002`: Use the proposed short state vocabulary consistently across lanes.
- Whether `Templates and examples` is searchable or filterable is `NON_BLOCKING`; no search feature is included in the MVP backlog without review.
