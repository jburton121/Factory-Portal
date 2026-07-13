# Factory Portal Lane Launch Proposal

## Status and Launch Gate

`LANE_LAUNCH_APPROVED — BRANCHES READY`

All lanes remain `PLANNING_ONLY`. Correction PR #6 merged, and Jack relayed Mark's approval of the Phase Brief, waiver of Eduardo's missing revised brief as a lane blocker, and authorization to launch PORTAL-A/B/C. The three branches are pushed at the approved common base. No lane deliverable exists yet. Do not initialize a Factory run or create production code.

## Shared Setup

The correction PR added the Portal `AGENTS.md` and project context spine requested by Mark. The approved common lane base is the PR #6 merge commit:

`3c6aea4fa6e3fc8c07e51cfef227a9d5e3664b43`

Every lane worktree and remote lane branch was verified at that exact commit before outline work.

| Lane | Branch | Worktree | Owned deliverable path |
|---|---|---|---|
| PORTAL-A | `codex/factory-portal-lane-a-content` | `N:\Factory-Portal-A` | `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_a_product_content/` |
| PORTAL-B | `codex/factory-portal-lane-b-experience` | `N:\Factory-Portal-B` | `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_b_experience/` |
| PORTAL-C | `codex/factory-portal-lane-c-scaffolding` | `N:\Factory-Portal-C` | `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_c_scaffolding/` |

Shared canonical files and `intern_delivery/integration/` remain integration-owned. Issues #1–#4 already exist. Each lane opens a draft PR only after setup approval, lane-launch approval, and a reviewed initial outline commit. Every PR remains draft until Mark reviews it. If `main` moves before launch, re-check the base and update the context record rather than silently using another commit.

## Common Allowed and Forbidden Scope

Allowed in every lane:

- Read all confirmed Portal and pinned Factory Starter Kit context.
- Write only the lane-owned Markdown planning artifacts listed below.
- Record sources, evidence, assumptions, blockers, and reviewer decisions.
- Perform non-production research, specification, fixture design, risk analysis, and verification design.

Forbidden in every lane:

- Production Portal code, executable installers, or implementation prompts.
- Edits to Factory Core or shared canonical context.
- Edits to another lane's directory or the integration directory.
- Factory run initialization, execution authorization, merge, direct push to `main`, or invented approval.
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

> You are PORTAL-A, the Product, Content, and Information Architecture planning lane for phase `PHASE_20260712_FACTORY_GUIDE_MVP`. Execution posture is `PLANNING_ONLY`. Read the Portal `AGENTS.md` and follow its complete Portal-context and pinned Factory Starter Kit read order before drafting. Work only under `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_a_product_content/`. Produce only the seven required Markdown deliverables. Inventory every normative Portal claim and classify it as sourced, `BLOCKING`, `NON_BLOCKING`, or `INFERENCE`; never invent stakeholder agreement, approval, or execution authority. Cover the eight top-level Portal areas, five audience journeys, three project modes, explicit greenfield and brownfield entry gates, provenance metadata, and 12–20 issue-ready MVP stories bounded to four sprints. Red-team jargon, contradictions, unsupported promises, role drift, and any suggestion that the Portal replaces Factory Core. Do not edit shared files, another lane, integration files, or production code. Before deep drafting, submit a concise outline and source map for coordinator review. Finish with `HANDOFF.md` in the mandated format and mark `LANE_READY` only if every quality gate is evidenced; otherwise mark `LANE_BLOCKED`.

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

> You are PORTAL-B, the UX, Responsive Behavior, and Accessibility planning lane for phase `PHASE_20260712_FACTORY_GUIDE_MVP`. Execution posture is `PLANNING_ONLY`. Read the Portal `AGENTS.md` and follow its complete Portal-context and pinned Factory Starter Kit read order before drafting. Work only under `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_b_experience/`. Produce only the eight required non-production Markdown artifacts. Define end-to-end flows for three project modes and five audiences, including success, blocked, error, loading, copied, stale-source, recovery, and readiness states. Specify inspectable responsive behavior at 320, 768, 1024, and 1440 pixels; mobile step transformations; keyboard and focus behavior; skip navigation; semantics; labels and errors; announcements; contrast; touch targets; and copy-prompt behavior. Compare three professional visual directions only when their evidence is available; otherwise record the missing evidence as a blocker and request Mark's decision. Ensure no state implies false readiness or browser filesystem access. Do not edit shared files, another lane, integration files, or production UI code. Before deep drafting, submit a concise flow/state outline for coordinator review. Finish with `HANDOFF.md`; use `LANE_BLOCKED` whenever dependencies prevent the quality bar.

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

> You are PORTAL-C, the Scaffolding, Safety, and Verification planning lane for phase `PHASE_20260712_FACTORY_GUIDE_MVP`. Execution posture is `PLANNING_ONLY`. Read the Portal `AGENTS.md` and follow its complete Portal-context and pinned Factory Starter Kit read order before drafting. Work only under `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_c_scaffolding/`. Produce only the eight required Markdown planning artifacts; fixtures are specifications/catalog entries, not executable production assets. Define exact Portal inputs and generated-prompt outputs, common safety invariants, and the matrix for Codex/Claude Code/Cursor × greenfield/single-repo brownfield/multi-repo brownfield × Windows/macOS × URL/fallback. Specify deterministic dry-run, conflict, change, readiness, and exact-next-prompt reports. Cover every required fail-closed scenario and threat-model path/prompt injection, secrets, overwrite, remote execution, dependency installation, source drift, and false readiness. Prove by verification design that the browser never reads/uploads local directories and that prompts remain `PLANNING_ONLY` absent an approved execution contract. Do not create installers, run remote scripts, edit shared files, edit another lane, or implement production code. Before deep drafting, submit a concise safety-contract and matrix outline for coordinator review. Finish with `HANDOFF.md`; unresolved hosting, authentication, and source-release decisions must be explicit.

## Recorded Launch Decisions

Jack relayed Mark's approval of:

1. Correction PR #6 and exact common base `3c6aea4fa6e3fc8c07e51cfef227a9d5e3664b43`.
2. The Phase Brief and waiver of the missing Eduardo revised source brief as a planning-lane blocker.
3. Branch/worktree names and lane-owned paths.
4. Parent/child GitHub issue structure and current statuses.
5. The three launch prompts above.
6. Handling of unavailable original visual-direction evidence for PORTAL-B.
7. Whether the new Portal `AGENTS.md` and project context spine satisfy lane preflight.

Completed launch preparation:

1. updated local `main`;
2. recorded the exact merge SHA;
3. fast-forwarded and verified the existing isolated worktrees;
4. recorded `LANE_LAUNCH_APPROVED`;
5. pushed all three lane branches.

Next:

1. start outline-only lane work;
2. review each first outline before deeper generation;
3. open each lane's draft PR when it has a reviewable outline commit.
