# Factory Portal Entry Gates

## Status and Gate Principle

`COMPLETED_DRAFT — PLANNING_ONLY`

Readiness is an evidence decision, not a progress animation or AI confidence score. Missing material evidence fails closed, names the missing item and human owner, and provides a recovery action. `[A-NORM-003] [A-NORM-007] [A-NORM-013] [A-NORM-017]`

## Shared Pre-Gate

Before a mode-specific gate, the Portal records:

- project mode: greenfield, single-repository brownfield, or multi-repository brownfield; `[A-NORM-005]`
- current posture: `PLANNING_ONLY`; `[A-NORM-017]`
- canonical source repository, path, and immutable version; `[A-NORM-014]`
- the human decision owner and consulted roles; `[A-NORM-003]`
- exact `SourceStatus`: `CURRENT`, `STALE_SOURCE`, `UNAVAILABLE`, or `UNRESOLVED`. `[A-NORM-015] [A-INF-002]`

If provenance is missing or `SourceStatus` is `STALE_SOURCE`, `UNAVAILABLE`, or `UNRESOLVED`, affected normative guidance cannot support readiness until revalidated. The mode gate then returns the applicable fail-closed `GateResult`; `SourceStatus` itself is not a gate result. `[A-NORM-014] [A-NORM-015] [A-INF-002]`

### Materiality decision contract

The Portal may expose a gap and explain its possible consequence, but it does not decide materiality. When materiality changes a result, record the authorized human/integration decision owner and durable decision evidence. If that owner or evidence is unknown, fail closed with `REVIEW_REQUIRED` for greenfield adjudication or `BLOCKED` where a brownfield prerequisite is unsafe. `[A-NORM-003] [A-NORM-007] [A-NORM-013]`

## Gate G — Greenfield Vision Readiness

### Required evidence

All fields below must be reviewed for material clarity and stakeholder alignment before raw-brief preparation: `[A-NORM-008]`

1. intended audience;
2. problem or opportunity;
3. intended outcome;
4. first useful value;
5. reason the work matters now;
6. constraints;
7. non-goals;
8. success measures;
9. decision ownership;
10. consulted stakeholders;
11. assumptions;
12. disagreements;
13. open questions.

### Decision table

| Condition | Result | User-facing explanation | Recovery |
|---|---|---|---|
| One or more fields are missing or contradictory and an authorized human determines the gap is material, or required stakeholder alignment is absent | `NOT_READY_FOR_FACTORY` | **Not ready for Factory.** The product vision is not yet clear enough to create a raw brief. | List exact gaps, named owner where known, materiality decision owner/evidence, and route to stakeholder alignment. |
| Fields are populated but human alignment is not recorded | `REVIEW_REQUIRED` | Evidence is structured, but AI cannot confirm stakeholder agreement. | Ask the authorized stakeholders to review, disagree, or confirm explicitly. |
| All material fields are present and explicit human alignment is recorded | `READY_FOR_BRIEF_REVIEW` | Vision evidence can move to the required brief review; this is not Factory execution approval. | Prepare the bounded brief and enter the upstream review process. |

Normative evidence: `A-NORM-003`, `A-NORM-007`, `A-NORM-008`, `A-NORM-020`.

AI may organize, summarize, and challenge vision evidence, but it must not fill missing agreement, rationale, ownership, decisions, or adjudicate whether a gap is material. When materiality changes a gate result, the authorized human/integration owner and decision evidence are required; unknown ownership fails closed. `[A-NORM-003] [A-NORM-007]`

## Gate B1 — Single-Repository Brownfield Context Readiness

### Local inspection boundary

The browser displays instructions and collects explicit text choices only. The user-selected local coding tool confirms the absolute target path and inspects before any proposed write. `[A-NORM-009] [A-NORM-016]`

Required inspection coverage: `[A-NORM-009]`

- source code and configuration;
- tests and CI/CD;
- build and deployment files;
- repository history;
- existing documentation.

Required context spine: `[A-NORM-010]`

- `AGENTS.md`;
- `docs/PRODUCT_CONTEXT.md`;
- `docs/PROJECT_STATE.md`;
- `docs/ARCHITECTURE.md`;
- `docs/REPOSITORY_MAP.md` when relevant;
- `docs/ROADMAP.md`;
- `docs/VERIFICATION.md`;
- `docs/CHANGELOG.md`.

### Decision table

| Condition | Result | Recovery |
|---|---|---|
| Target path is absent/relative, inspection is incomplete, or existing-file conflicts are unresolved | `BLOCKED` | Confirm an absolute path, complete inspection, or resolve the conflict without overwrite. |
| Context spine is missing required files or lacks evidence paths | `BLOCKED` | Create/adapt only the missing approved context through the local tool, then report changes. |
| Facts, inference, and unknowns are mixed, or business rationale/ownership is inferred from code | `REVIEW_REQUIRED` | Reclassify claims and ask authorized humans for rationale/ownership. |
| Inspection and context spine are complete but human review is pending | `REVIEW_REQUIRED` | Technical lead, QA lead, Product Owner, and applicable owners review evidence. |
| Evidence is complete, classified, conflict-free, and reviewed | `READY_FOR_BRIEF_REVIEW` | Prepare a bounded raw brief for its required upstream review; remain `PLANNING_ONLY`. |

Normative evidence: `A-NORM-009`–`A-NORM-011`, `A-NORM-016`–`A-NORM-018`, `A-NORM-020`.

## Gate B2 — Multi-Repository Brownfield Coordination Readiness

Gate B1 applies to every repository in scope. The product-level map must additionally identify: `[A-NORM-012]`

1. every repository in scope;
2. each repository's purpose and owner;
3. test boundaries;
4. deployment boundaries;
5. operational boundaries;
6. cross-repository dependencies;
7. the coordinating repository for product truth;
8. repository-local commands and constraints;
9. the repository that owns the Factory run.

### Fail-closed rule

If any material repository, owner, dependency, test/deployment/operational boundary, coordinating source, local constraint, or Factory-run owner is unknown, the Portal must return `BLOCKED` and stop advancement. `[A-NORM-013]`

| Condition | Result | Recovery |
|---|---|---|
| A repository is suspected but scope is unconfirmed | `BLOCKED` | Ask the product/technical owner to confirm scope. |
| A repository owner or material dependency is unknown | `BLOCKED` | Name the missing fact and route it to an authorized owner; do not infer from commit history. |
| Per-repo context exists but the coordinating product-truth repository or Factory-run-owning repository is missing | `BLOCKED` | Record the human decision naming the coordinating repository and the Factory-run-owning repository; they may be the same repository. |
| Map is complete but cross-repo human review is pending | `REVIEW_REQUIRED` | Obtain review from product coordinator and repository owners. |
| All per-repo and cross-repo evidence is complete and reviewed | `READY_FOR_BRIEF_REVIEW` | Prepare the product brief for upstream review in the coordinating repository. |

Normative evidence: `A-NORM-011`–`A-NORM-013`, `A-NORM-020`.

## Recovery Contract

Every non-ready result must include: gate ID, exact `GateResult`, missing evidence, why it matters, evidence owner, materiality decision owner/evidence when applicable, safe next action, source trace IDs, source version, exact `SourceStatus`, and current posture. `[A-NORM-003] [A-NORM-014] [A-NORM-015] [A-NORM-017] [A-INF-002]`

Recovery must never:

- claim AI resolved a human decision; `[A-NORM-003]`
- ask the browser to inspect local files; `[A-NORM-016]`
- overwrite conflicts or hide unknowns; `[A-NORM-011] [A-NORM-018]`
- imply `READY_FOR_BRIEF_REVIEW` means implementation or Factory execution is approved. `[A-NORM-017] [A-NORM-020]`

## Cross-Lane Contract

PORTAL-B owns presentation, focus, responsive, accessible, loading, error, and recovery interactions. PORTAL-C owns local-tool prompts, report schemas, and technical fail-closed verification. Lane A owns the meanings and required fields above. `[A-NORM-022]`
