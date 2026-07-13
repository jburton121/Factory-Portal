# Factory Portal Role Journeys

## Status and Shared Contract

`COMPLETED_DRAFT — PLANNING_ONLY`

Role-aware wording may change emphasis, examples, and the next explanation. It must not change gates, source authority, or execution rules. `[A-NORM-003] [A-NORM-004] [A-NORM-017]`

## Decision Responsibility Matrix

| Audience | Contributes | Reviews or decides | Must not be portrayed as |
|---|---|---|---|
| Product Owner | Vision, outcome, constraints, non-goals, success measures, assumptions, open questions | Owns brief preparation inside approved phase intent; identifies decision owners and consulted stakeholders | Sponsor, execution authorizer, or inventor of stakeholder agreement |
| Technical lead | Repository evidence, technical constraints, dependencies, build/deploy/test boundaries | Reviews technical accuracy and repository/context-spine evidence | Owner of business rationale solely because code implies it |
| QA lead | Verification evidence, failure cases, test boundaries, readiness gaps | Reviews whether outcomes and gates are testable and evidence-backed | Substitute for sponsor Go or product ownership |
| Stakeholder | Problem, value, priorities, constraints, agreement/disagreement | Aligns on vision and owns decisions explicitly assigned to them | Passive approval inferred by AI or silence |
| Non-technical operator | Explicit choices, target project context, questions, and observed outcomes | Reviews plain-language summaries and confirms actions they actually control | Technical owner or execution authorizer by default |

These boundaries derive from `A-NORM-003`, `A-NORM-004`, `A-NORM-011`, and `A-NORM-020`.

## Shared Journey Skeleton

Every audience follows the same governed sequence: `[A-NORM-002] [A-NORM-003] [A-NORM-005]`

1. Identify audience and project mode.
2. See current `PLANNING_ONLY` posture and immutable source version.
3. Understand the next decision and evidence owner.
4. Complete or inspect the relevant entry evidence.
5. Receive a clear gate result with missing evidence and recovery.
6. Send reviewed material to the next authorized human/process checkpoint.

## Product Owner Journey

| Step | Greenfield | Single-repo brownfield | Multi-repo brownfield |
|---|---|---|---|
| Orient | Select new project and identify stakeholder decision owners. | Select existing project and identify technical/QA reviewers. | Identify product-wide coordinator and repository owners. |
| Prepare | Structure all vision fields; do not manufacture agreement. | Provide known business context while the local tool gathers repository evidence. | Provide cross-repo product intent without guessing technical ownership. |
| Gate | Review `Not ready for Factory` gaps or prepare for brief review. | Review the context spine and separate facts/inferences/unknowns. | Review repository map and halt on material ownership or boundary gaps. |
| Handoff | Submit a bounded brief to the required upstream review; do not start Factory. | Same, only after reviewed brownfield evidence. | Same, only after reviewed map and coordinating source of truth. |

Normative evidence: `A-NORM-007`–`A-NORM-013`, `A-NORM-020`.

## Technical Lead Journey

| Step | Greenfield | Single-repo brownfield | Multi-repo brownfield |
|---|---|---|---|
| Orient | Review technical constraints without turning solution guesses into stakeholder intent. | Confirm the selected local tool and absolute repository path. | Confirm repositories, purpose, owners, commands, and boundaries. |
| Prepare | Identify feasibility questions and explicit technical assumptions. | Review inspection coverage: code, configuration, tests, CI/CD, build, deploy, history, docs. | Review cross-repo dependencies and test/deploy/operational boundaries. |
| Gate | Route every possibly material technical gap to the recorded authorized human/integration materiality decision owner, preserve the decision evidence, then apply the resulting gate without AI adjudication. | Reject unsupported context-spine claims and silent overwrite; route any possibly material gap through the same recorded human/integration materiality decision. | Halt while any gap determined material by the recorded authorized human/integration owner remains unresolved. |
| Handoff | Provide constraints and verification hooks to the Product Owner. | Signpost evidence gaps for human review. | Confirm the evidence map, not business ownership inferred from code. |

Normative evidence: `A-NORM-003`, `A-NORM-009`–`A-NORM-013`, `A-NORM-018`.

## QA Lead Journey

| Step | Greenfield | Single-repo brownfield | Multi-repo brownfield |
|---|---|---|---|
| Orient | Identify measurable outcomes and ambiguous success measures. | Identify current tests, CI evidence, and missing verification coverage. | Identify test ownership and cross-repo verification boundaries. |
| Prepare | Challenge whether vision fields are observable and reviewable. | Check that facts, inference, and unknowns are separated. | Check that dependency and boundary failures have visible halt outcomes. |
| Gate | Treat incomplete success measures as a readiness gap. | Require evidence paths for context-spine claims. | Require evidence for every material boundary before readiness. |
| Handoff | Provide acceptance and failure evidence to brief review. | Provide verification gaps without authorizing implementation. | Provide cross-repo verification gaps to the coordinating review. |

Normative evidence: `A-NORM-003`, `A-NORM-008`, `A-NORM-011`–`A-NORM-014`, `A-NORM-017`.

## Stakeholder Journey

| Step | Greenfield | Single-repo brownfield | Multi-repo brownfield |
|---|---|---|---|
| Orient | See the problem, intended outcome, first useful value, and why now in plain language. | See how the proposed change relates to known product context. | See the product-wide outcome and material repository impacts. |
| Prepare | Confirm, disagree with, or leave explicit questions on vision evidence. | Confirm business rationale and decision ownership not discoverable from code. | Confirm product ownership and consulted parties across boundaries. |
| Gate | If material alignment is missing, receive `Not ready for Factory`. | Review human-owned context gaps before brief preparation. | Halt when material ownership is unresolved. |
| Handoff | Record explicit alignment or unresolved disagreement; silence is not approval. | Record decisions and consulted stakeholders. | Record cross-repo decisions in the coordinating source of truth. |

Normative evidence: `A-NORM-003`, `A-NORM-007`–`A-NORM-008`, `A-NORM-011`–`A-NORM-013`.

## Non-Technical Operator Journey

| Step | Greenfield | Single-repo brownfield | Multi-repo brownfield |
|---|---|---|---|
| Orient | Choose “new project” and answer one plain-language question at a time. | Choose “existing project”; the Portal explains that a local tool performs inspection. | Choose “multiple repositories”; the Portal explains why ownership mapping is required. |
| Prepare | Enter known vision information and mark “I don't know” rather than guessing. | Select a local tool and provide the absolute target path outside browser file access. | Identify known repositories and route technical unknowns to named owners. |
| Gate | See exact missing items and the stakeholder-alignment next action. | See inspection/review gaps and no false readiness. | See which material boundary blocks progress and who must resolve it. |
| Handoff | Share the evidence summary with the Product Owner/stakeholders. | Copy only a user-reviewed, source-backed planning instruction whose safety contract is validated by PORTAL-C; do not imply automatic execution. | Share the map and blockers with the coordinating owner. |

Normative evidence: `A-NORM-002`, `A-NORM-007`, `A-NORM-009`, `A-NORM-012`–`A-NORM-018`.

## Role Drift Checks

- No journey grants execution authority to a role. `[A-NORM-003] [A-NORM-017]`
- No journey lets AI infer stakeholder agreement or repository ownership. `[A-NORM-003] [A-NORM-011]`
- No audience bypasses greenfield, brownfield, or multi-repo gates. `[A-NORM-005] [A-NORM-007] [A-NORM-013]`
- Technical lead and QA lead review evidence; they do not replace Product Owner, sponsor, or stakeholder decisions. `[A-NORM-003] [A-NORM-020]`
- Detailed interaction and accessibility behavior remains PORTAL-B scope; tool prompt mechanics remain PORTAL-C scope. `[A-NORM-022]`
