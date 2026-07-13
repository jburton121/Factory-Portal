# Factory Portal Agent Context

## Purpose

This file is the project adapter for `jburton121/Factory-Portal`. It governs planning work in this repository and points agents to the separately maintained Factory Starter Kit without copying or redefining Factory Core.

## Current Posture

- Execution posture: `PLANNING_ONLY`
- Production implementation: not authorized
- Factory run: not initialized
- Lane launch: approved for PORTAL-A, PORTAL-B, and PORTAL-C planning work at common base `3c6aea4fa6e3fc8c07e51cfef227a9d5e3664b43`
- Merge rule: every PR remains draft until Mark reviews it; the repository owner must not merge without Mark's recorded authorization

## Source Authority

Use this precedence order:

1. Human sponsor's maintained source brief and recorded decisions
2. Approved `PHASE_BRIEF.md` and `THEO_FEATURE_REVIEW.md`, when present
3. Factory Starter Kit at immutable commit `06646d789c82cff25cb0acd45372d85274d21750`
4. `INTERN_AI_DEVELOPMENT_WORK_PACKET.md`
5. Reviewed Portal project context and lane artifacts

If sources are missing or contradictory, stop and record the issue unless an authorized human decision explicitly waives that source as a blocker. Record the waiver; do not claim the missing source was reviewed.

## Mandatory Read Order

Read the Portal repository in this order:

1. `AGENTS.md`
2. `docs/PRODUCT_CONTEXT.md`
3. `docs/PROJECT_STATE.md`
4. `docs/ROADMAP.md`
5. `docs/ARCHITECTURE.md`
6. `docs/REPOSITORY_MAP.md`
7. `docs/VERIFICATION.md`
8. `docs/CHANGELOG.md`
9. `INTERN_AI_DEVELOPMENT_WORK_PACKET.md`
10. `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/PHASE_BRIEF.md`
11. `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/THEO_FEATURE_REVIEW.md`, when available
12. `intern_delivery/00_CONTEXT_CONFIRMATION.md`
13. `intern_delivery/01_LANE_LAUNCH_PROPOSAL.md`

Then read the separate Factory Starter Kit checkout at the pinned commit in this order:

1. `AGENTS.md`
2. `docs/PROJECT_STATE.md`
3. `docs/ROADMAP.md`
4. `docs/Factory/ARCHITECTURE.md`
5. `docs/Factory/ORCHESTRATION.md`
6. `docs/Factory/ProductOwner/PO_PROCESS.md`
7. `docs/Factory/SCRATCHPAD.md` — only `## Active Pitfalls (Mandatory)`

The current local evidence checkout is `N:\Factory-Portal-WorkSpace\factory-starter-kit`. This machine-specific path is not source authority; the repository URL and immutable commit are.

## Hard Guardrails

- Do not create production Portal code while the project is `PLANNING_ONLY`.
- Do not initialize or execute a Factory run without the required approved brief, pack, authorization, and human Go.
- Do not copy or silently fork Factory Core into this repository.
- Every normative Portal instruction needs a pinned source or an explicit `INFERENCE`, `NON_BLOCKING`, or `BLOCKING` status.
- The browser must never read, inspect, or upload a user's local project directory.
- Local inspection and scaffolding belong to a user-selected local coding tool after explicit instruction.
- Preserve existing files; conflicts stop the flow before overwrite.
- Do not invent sponsor, Mark, Theo, stakeholder, hosting, authentication, or execution decisions.
- Do not merge a PR because it is technically mergeable. Mark's recorded review and explicit merge authorization are required.

## Lane Write Boundaries

- PORTAL-A: `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_a_product_content/**`
- PORTAL-B: `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_b_experience/**`
- PORTAL-C: `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_c_scaffolding/**`
- Integration: `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/integration/**`

No lane may edit another lane, shared context, or integration-owned files without an explicit reviewer decision.

## Current Verification

This repository currently contains planning documentation only. Use:

```powershell
git status --short --branch
git diff --check
git diff --name-status origin/main...HEAD
```

Use the checks in `docs/VERIFICATION.md` for context, path, source-pin, and posture verification. Do not claim that Starter Kit `knowledge_lint`, `stage-lint`, or `pack-lint` ran against this Portal repository unless their required files and applicable run exist.
