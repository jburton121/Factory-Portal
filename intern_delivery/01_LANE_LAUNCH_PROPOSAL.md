# Factory Portal Lane Launch Proposal

## Status and Launch Gate

`PROPOSED_FOR_REVIEW — DO_NOT_LAUNCH`

All lanes remain `PLANNING_ONLY`. The target repository, default branch, base commit, canonical process repository, immutable process commit, and completed draft Phase Brief are confirmed. Human sponsor confirmation remains pending; `THEO_FEATURE_REVIEW.md` is explicitly deferred and no approval is inferred. Create no branch, worktree, issue, pull request, Factory run, or agent session until required pre-launch context is available and Mark reviews this setup.

## Shared Setup

The Portal repository has no `AGENTS.md` or other naming convention at current HEAD. Unless Mark directs otherwise, create every lane from Portal `main` at reviewed base commit `3b463851754ed61e31f565c11d6b7a9364204dce` using:

| Lane | Branch | Worktree sibling | Owned deliverable path |
|---|---|---|---|
| PORTAL-A | `codex/factory-portal-lane-a-content` | `N:\Factory-Portal-WorkSpace\factory-portal-a` | `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_a_product_content/` |
| PORTAL-B | `codex/factory-portal-lane-b-experience` | `N:\Factory-Portal-WorkSpace\factory-portal-b` | `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_b_experience/` |
| PORTAL-C | `codex/factory-portal-lane-c-scaffolding` | `N:\Factory-Portal-WorkSpace\factory-portal-c` | `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_c_scaffolding/` |

Shared canonical files and `intern_delivery/integration/` remain integration-owned. Each lane gets a child issue linked to one parent issue and an early draft PR only after setup approval and lane launch. If Portal `main` moves before launch, re-check the new base and update this proposal rather than silently using another commit.

## Common Allowed and Forbidden Scope

Allowed in every lane:

- Read all confirmed canonical context.
- Write only the lane-owned Markdown planning artifacts listed below.
- Record sources, evidence, assumptions, blockers, and reviewer decisions.
- Perform non-production research, specification, fixture design, risk analysis, and verification design.

Forbidden in every lane:

- Production Portal code, executable installers, or implementation prompts.
- Edits to Factory Core or canonical shared context.
- Edits to another lane's directory or the integration directory.
- Factory run initialization, execution authorization, merge, direct push to the default branch, or invented approval.
- Claims that Theo, Mark, or the sponsor approved anything not recorded in canonical evidence.
- Browser access to or upload of a user's local project directory.

## PORTAL-A — Product, Content, and Information Architecture

### Deliverables

- `SOURCE_TRACEABILITY_MATRIX.md`
- `INFORMATION_ARCHITECTURE.md`
- `ROLE_JOURNEYS.md`
- `ENTRY_GATES.md`
- `CONTENT_MODEL.md`
- `MVP_BACKLOG.md`
- `HANDOFF.md`

### Launch Prompt

> You are PORTAL-A, the Product, Content, and Information Architecture planning lane for phase `PHASE_20260712_FACTORY_GUIDE_MVP`. Execution posture is `PLANNING_ONLY`. First read `AGENTS.md`, then the nine mandatory context sources in the exact order recorded in the assignment packet. Confirm the immutable Factory Starter Kit source version and cite it in every normative artifact. Work only under `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_a_product_content/`. Produce only the seven required Markdown deliverables. Inventory every normative Portal claim and classify it as sourced, `BLOCKING`, `NON_BLOCKING`, or `INFERENCE`; never invent stakeholder agreement, approval, or execution authority. Cover the eight top-level Portal areas, five audience journeys, three project modes, explicit greenfield and brownfield entry gates, provenance metadata, and 12–20 issue-ready MVP stories bounded to four sprints. Red-team jargon, contradictions, unsupported promises, role drift, and any suggestion that the Portal replaces Factory Core. Do not edit shared/canonical files, another lane, integration files, or production code. Before deep drafting, submit a concise outline and source map for coordinator review. Finish with `HANDOFF.md` in the mandated format and mark `LANE_READY` only if every quality gate is evidenced; otherwise mark `LANE_BLOCKED`.

## PORTAL-B — UX, Responsive Behavior, and Accessibility

### Deliverables

- `EXPERIENCE_CONTRACT.md`
- `USER_FLOW_MAP.md`
- `RESPONSIVE_BEHAVIOR_MATRIX.md`
- `ACCESSIBILITY_VERIFICATION_PLAN.md`
- `VISUAL_DIRECTION_COMPARISON.md`
- `WIREFRAMES.md`
- `UX_ACCEPTANCE_CRITERIA.md`
- `HANDOFF.md`

### Launch Prompt

> You are PORTAL-B, the UX, Responsive Behavior, and Accessibility planning lane for phase `PHASE_20260712_FACTORY_GUIDE_MVP`. Execution posture is `PLANNING_ONLY`. First read `AGENTS.md`, then the nine mandatory context sources in the exact order recorded in the assignment packet. Work only under `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_b_experience/`. Produce only the eight required non-production Markdown artifacts. Define end-to-end flows for three project modes and five audiences, including success, blocked, error, loading, copied, stale-source, recovery, and readiness states. Specify inspectable responsive behavior at 320, 768, 1024, and 1440 pixels; mobile step transformations; keyboard and focus behavior; skip navigation; semantics; labels and errors; announcements; contrast; touch targets; and copy-prompt behavior. Compare three professional visual directions only when their evidence is available; otherwise record the missing artifacts as a blocker and request Mark's decision. Ensure no state implies false readiness or browser filesystem access. Follow the packet's visual constraints. Do not edit shared/canonical files, another lane, integration files, or production UI code. Before deep drafting, submit a concise flow/state outline for coordinator review. Finish with the mandated `HANDOFF.md`; use `LANE_BLOCKED` whenever dependencies prevent the quality bar.

## PORTAL-C — Scaffolding, Safety, and Verification

### Deliverables

- `BOOTSTRAP_INSTRUCTION_CONTRACT.md`
- `PROMPT_INPUT_AND_OUTPUT_SCHEMA.md`
- `TOOL_AND_PROJECT_MODE_MATRIX.md`
- `FAIL_CLOSED_SCENARIOS.md`
- `SECURITY_AND_PRIVACY_NOTES.md`
- `FIXTURE_CATALOG.md`
- `VERIFICATION_STRATEGY.md`
- `HANDOFF.md`

### Launch Prompt

> You are PORTAL-C, the Scaffolding, Safety, and Verification planning lane for phase `PHASE_20260712_FACTORY_GUIDE_MVP`. Execution posture is `PLANNING_ONLY`. First read `AGENTS.md`, then the nine mandatory context sources in the exact order recorded in the assignment packet. Confirm and cite an immutable Factory Starter Kit source version. Work only under `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_c_scaffolding/`. Produce only the eight required Markdown planning artifacts; fixtures are specifications/catalog entries, not executable production assets. Define exact Portal inputs and generated-prompt outputs, common safety invariants, and the matrix for Codex/Claude Code/Cursor × greenfield/single-repo brownfield/multi-repo brownfield × Windows/macOS × URL/fallback. Specify deterministic dry-run, conflict, change, readiness, and exact-next-prompt reports. Cover every required fail-closed scenario and threat-model path/prompt injection, secrets, overwrite, remote execution, dependency installation, source drift, and false readiness. Prove by verification design that the browser never reads/uploads local directories and that all prompts remain `PLANNING_ONLY` absent an approved execution contract. The primary path must not be opaque remote script execution. Do not create installers, run remote scripts, edit shared/canonical files, edit another lane, or implement production code. Before deep drafting, submit a concise safety-contract and matrix outline for coordinator review. Finish with the mandated `HANDOFF.md`; unresolved hosting, authentication, and source-release decisions must be explicit.

## Coordinator Review Before Launch

Approve or amend:

1. Confirm Portal `main` at `3b463851754ed61e31f565c11d6b7a9364204dce` as the proposed common base.
2. Confirm or amend the completed Phase Brief and later provide Theo's feature review before the applicable launch gate. Factory Starter Kit source is pinned to `06646d789c82cff25cb0acd45372d85274d21750`.
3. Branch/worktree names and lane-owned paths.
4. Parent/child GitHub issue structure and reviewer assignment.
5. The three launch prompts above.
6. Whether original visual-direction artifacts exist for PORTAL-B.
7. Whether Mark wants a Portal `AGENTS.md` or another repository convention established separately before lane launch; none exists at current HEAD.

Only after approval: repeat context preflight, update `00_CONTEXT_CONFIRMATION.md`, create issues and isolated worktrees, launch the lanes, and review each first outline before deeper generation.
