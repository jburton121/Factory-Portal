# Factory Portal Project — Intern AI Development Work Packet

## Document Control

- **Project:** Factory Portal Project
- **Phase ID:** `PHASE_20260712_FACTORY_GUIDE_MVP`
- **Assignment type:** Intensive, multi-lane AI-development assignment
- **Expected duration:** 1–3 working days
- **Assignee:** Intern / AI Development Operator
- **Day-to-day reviewer:** Mark Synenkyy
- **Human sponsor:** Eduardo, unless the canonical Phase Brief records a different owner
- **Default execution posture:** `PLANNING_ONLY`
- **Canonical process repository:** <https://github.com/EduardoRemedios/factory-starter-kit>
- **Canonical phase location:** `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/`

This document is an operating manual and work packet. It does not replace the canonical Phase Brief, Theo's feature review, Factory Core, or an approved Factory pack.

## 1. Assignment Outcome

Prepare the Factory Portal Project so it is ready for a formal human review and, if authorized later, a bounded implementation phase.

The Portal is an internal-first, responsive website that explains Factory in plain language and guides product owners, technical leads, QA leads, stakeholders, and non-technical users through safe Factory adoption in:

1. greenfield projects;
2. existing single-repository projects;
3. existing multi-repository products.

The assignment is intentionally split into three independent lanes that can run concurrently through separate AI-agent sessions and Git branches/worktrees. A fourth integration activity combines the lanes after each one reaches `LANE_READY`.

The intern is not expected to manually type production code. The intern is expected to operate AI coding agents professionally: provide correct context, inspect plans and diffs, challenge weak output, run verification, preserve evidence, and explain every result submitted for review.

## 2. Current Authority and Hard Boundary

The current project handoff is planning-only.

The following do **not** authorize implementation:

- receiving this work packet;
- receiving a Slack handoff;
- Theo approving the feature boundary;
- a lane reaching `LANE_READY`;
- a draft pull request;
- a Purple Gate PASS by itself;
- an AI agent claiming that the work is safe to implement.

Production implementation may begin only when all applicable conditions are true:

1. the canonical Phase Brief and Theo feature-review artifact are present;
2. the PO-authored brief has the required Brief Review PASS;
3. the Factory planning pack passes its required stage and pack gates;
4. Mark has reviewed the relevant lane outputs;
5. the human sponsor named by the canonical process gives explicit Go;
6. the run records the required execution authorization and is no longer `PLANNING_ONLY`.

Until then, permitted work is limited to research, source-backed planning, specifications, test and fixture design, content architecture, UX artifacts, risk analysis, verification design, and GitHub/Factory preparation. Do not create production Portal code or silently treat a prototype as production.

## 3. Product Contract to Preserve

The Portal is the human-facing entry point to Factory. It is not a second implementation of Factory Core.

### 3.1 Product purpose

The Portal must help a first-time user understand:

- why Factory exists;
- why intent, constraints, and verification come before implementation;
- what decisions remain human-owned;
- what changes between greenfield and brownfield adoption;
- how multi-repository products establish one coordinating source of product truth;
- what context must exist before the first raw brief;
- how to set up Factory without overwriting an existing project;
- how to reach a verified first `PLANNING_ONLY` Factory run.

### 3.2 Core experience principles

- Lead with the next decision, not the complete stage vocabulary.
- Use plain English and progressive disclosure.
- Keep human authority visible at every consequential checkpoint.
- Fail closed when context, ownership, readiness evidence, or repository boundaries are insufficient.
- Trace normative guidance to a visible Factory Starter Kit source version.
- Never let the browser inspect or upload the user's local project directory.
- Let the local coding tool perform inspection and scaffolding only after explicit user instruction.

### 3.3 Greenfield entry gate

Before a greenfield project may create its first raw brief, the Product Owner must have a stakeholder-aligned product vision covering:

- audience;
- problem or opportunity;
- intended outcome and first useful value;
- why the work matters now;
- constraints and non-goals;
- success measures;
- decision ownership and consulted stakeholders;
- assumptions, disagreements, and open questions.

If these are materially unclear, the Portal must show a visible **Not ready for Factory** result and route the user back to stakeholder alignment. An AI agent may structure or challenge the vision; it must not invent stakeholder agreement.

### 3.4 Brownfield entry gate

Before a brownfield project may create its first raw brief, the chosen AI coding tool must inspect code, configuration, tests, CI/CD, build and deployment files, repository history, and existing documentation. It must create or adapt a reviewed, evidence-backed, repo-local context spine.

The minimum context spine is:

- `AGENTS.md`
- `docs/PRODUCT_CONTEXT.md`
- `docs/PROJECT_STATE.md`
- `docs/ARCHITECTURE.md`
- `docs/REPOSITORY_MAP.md` when relevant
- `docs/ROADMAP.md`
- `docs/VERIFICATION.md`
- `docs/CHANGELOG.md`

Observed facts, inference, and unknowns must be separated. Business rationale and ownership must not be inferred from code alone. Jira and Confluence may support the evidence, but they cannot be the only canonical working context.

### 3.5 Multi-repository gate

For multi-repository products, the user and agent must identify:

- every repository in scope;
- each repository's purpose and owner;
- test, deployment, and operational boundaries;
- cross-repository dependencies;
- one coordinating repository for cross-repository product truth;
- repo-local commands and constraints;
- the repository that owns the Factory run.

The process must halt when a material repository or ownership boundary remains unknown.

### 3.6 Scaffolding product decision

The Portal will ask for project type, coding tool, operating system, target path, and single- or multi-repository mode. It will generate a copyable launch prompt for Codex, Claude Code, or Cursor.

The generated prompt must point to a human-readable, versioned bootstrap instruction in the Factory Starter Kit repository. The local coding tool must:

1. confirm the absolute target path;
2. determine the project mode;
3. inspect before writing;
4. present a dry-run summary;
5. report conflicts and stop before overwrite;
6. preserve existing application files;
7. create or adapt only approved context and Factory files;
8. map repositories when the product is multi-repo;
9. run readiness checks;
10. report commands, changed files, results, gaps, and the next action;
11. remain `PLANNING_ONLY` until explicit authorization exists.

The Portal must not use an opaque `curl | bash` installer as the primary path. It should provide an embedded full-prompt fallback for tools that cannot open the canonical URL.

## 4. AI-Native Operating Model

### 4.1 Intern responsibilities

The intern is the operator and accountable reviewer of agent output. The intern must:

- understand the source material before prompting an agent;
- keep each lane inside its allowed scope and paths;
- review every generated file and diff;
- reject unsupported claims and invented approvals;
- run the documented verification commands;
- preserve command output and evidence paths;
- identify contradictions across lanes;
- communicate blockers promptly;
- prepare concise handoffs for Mark;
- be able to explain why every submitted decision was made.

"The AI wrote it" is never acceptable evidence.

### 4.2 Agent separation

Run three independent AI-agent sessions:

- `PORTAL-A` — Product, content, and information architecture
- `PORTAL-B` — UX, responsive behavior, and accessibility
- `PORTAL-C` — Scaffolding, safety, and verification

Do not run these agents against the same mutable working directory. Use separate Git worktrees or separate clones. Each lane must have:

- its own branch;
- its own issue;
- its own allowed path list;
- its own context summary;
- its own handoff artifact;
- its own draft pull request or reviewable commit series.

An integration agent may be started only after the three lane handoffs exist. The integration agent may reconcile conflicts but must not invent new requirements.

### 4.3 Recommended branch/worktree layout

Adapt names to the repository convention if necessary:

```text
codex/factory-portal-lane-a-content
codex/factory-portal-lane-b-experience
codex/factory-portal-lane-c-scaffolding
codex/factory-portal-integration
```

Example worktrees:

```text
../factory-portal-a
../factory-portal-b
../factory-portal-c
../factory-portal-integration
```

No lane may edit another lane's evidence directory. Shared canonical files are integration-owned unless Mark explicitly assigns a different owner.

## 5. GitHub Setup

Before lane work begins:

1. Confirm the correct target repository with Mark. Do not assume the Harmony repository is the Portal implementation repository.
2. Confirm the canonical phase files exist in the target repository. If they do not, stop and request the maintained sources; do not recreate them from memory.
3. Update the local default branch without discarding local changes.
4. Create one parent GitHub issue for the Factory Portal assignment.
5. Create one child issue per lane and link all three to the parent.
6. Put scope, deliverables, acceptance criteria, forbidden actions, and reviewer in every issue.
7. Create a separate branch/worktree for every lane.
8. Open draft PRs early so Mark can inspect progress and comments remain attached to the correct lane.

Every lane PR description must contain:

- lane name and owner;
- parent and child issue links;
- Factory run ID, if a run is authorized and initialized;
- execution posture;
- source documents and source versions used;
- files changed;
- verification commands and results;
- blocking and non-blocking issues;
- known limitations;
- exact reviewer decisions requested.

Do not push directly to `main`. Do not merge a lane because CI is green. Do not force-push after review without explaining why and identifying the replaced commit range.

## 6. Mandatory Context and Factory Preflight

Read the target repository in this order:

1. `AGENTS.md`
2. `docs/PROJECT_STATE.md`
3. `docs/ROADMAP.md`
4. `docs/Factory/ARCHITECTURE.md`
5. `docs/Factory/ORCHESTRATION.md`
6. `docs/Factory/ProductOwner/PO_PROCESS.md`
7. `docs/Factory/SCRATCHPAD.md` — only `## Active Pitfalls (Mandatory)`
8. `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/PHASE_BRIEF.md`
9. `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/THEO_FEATURE_REVIEW.md`

Create `intern_delivery/00_CONTEXT_CONFIRMATION.md` with:

- files actually read;
- current branch and HEAD;
- current Factory Starter Kit source version;
- confirmed project status;
- Theo review status;
- known blockers;
- assumptions that still need human confirmation.

Before Stage A of any authorized Factory run:

```bash
bash scripts/knowledge_lint.sh
```

Persist the output in the run root as `KNOWLEDGE_LINT.txt`. If it fails, halt run initialization and repair context drift first.

Use the target repository's canonical context-recall command before drafting or reviewing a PO sprint brief. If the recall report remains weak or required references are unresolved, halt the brief cycle.

After every Factory stage handoff:

```bash
./scripts/factoryctl stage-lint --run <RUN_ID> --stage <STAGE>
```

After Stage I2:

```bash
./scripts/factoryctl pack-lint --run <RUN_ID>
```

Do not initialize a Factory run until the brief has the required Brief Review PASS. Default the run to `PLANNING_ONLY`.

## 7. Parallel Lane A — Product, Content, and Information Architecture

### 7.1 Objective

Turn the Phase Brief into a source-backed product/content contract that a first-time user can follow without learning the full Factory vocabulary first.

### 7.2 Required outputs

Create these artifacts under:

```text
docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_a_product_content/
```

Required files:

1. `SOURCE_TRACEABILITY_MATRIX.md`
2. `INFORMATION_ARCHITECTURE.md`
3. `ROLE_JOURNEYS.md`
4. `ENTRY_GATES.md`
5. `CONTENT_MODEL.md`
6. `MVP_BACKLOG.md`
7. `HANDOFF.md`

### 7.3 Tasks

1. Inventory every normative claim proposed for the Portal.
2. Map each claim to a Factory Starter Kit source path and source version.
3. Mark unsupported or ambiguous claims as `BLOCKING`, `NON_BLOCKING`, or `INFERENCE`.
4. Design the eight top-level Portal areas:
   - Start here
   - Why Factory
   - How Factory works
   - New project guide
   - Existing project guide
   - Roles and decisions
   - Templates and examples
   - Readiness
5. Define the user journey for Product Owner, tech lead, QA lead, stakeholder, and non-technical operator.
6. Define greenfield, single-repo brownfield, and multi-repo decision trees.
7. Specify the greenfield **Not ready for Factory** gate and recovery path.
8. Specify the brownfield context-spine gate and human review requirements.
9. Define content metadata needed to show canonical source version and prevent silent drift.
10. Produce 12–20 issue-ready MVP stories with acceptance criteria, dependencies, and explicit non-goals.
11. Red-team the content for jargon, contradictory role guidance, accidental execution authority, and unsupported promises.

### 7.4 Quality bar

Lane A is `LANE_READY` only when:

- every normative instruction has a source or an explicit unresolved status;
- all five audiences have a journey and decision responsibilities;
- all three project modes have a complete entry path;
- greenfield and brownfield raw-brief gates are explicit;
- role-specific wording does not change the underlying process contract;
- content does not imply that the Portal replaces Factory Core;
- the backlog fits the four-sprint phase budget;
- `HANDOFF.md` reports verification and unresolved decisions.

## 8. Parallel Lane B — UX, Responsive Behavior, and Accessibility

### 8.1 Objective

Define a professional, responsive, accessible experience that makes a complex governed workflow understandable without flattening its safety controls.

### 8.2 Required outputs

Create these artifacts under:

```text
docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_b_experience/
```

Required files:

1. `EXPERIENCE_CONTRACT.md`
2. `USER_FLOW_MAP.md`
3. `RESPONSIVE_BEHAVIOR_MATRIX.md`
4. `ACCESSIBILITY_VERIFICATION_PLAN.md`
5. `VISUAL_DIRECTION_COMPARISON.md`
6. `WIREFRAMES.md`
7. `UX_ACCEPTANCE_CRITERIA.md`
8. `HANDOFF.md`

### 8.3 Tasks

1. Map end-to-end flows for the three project modes and five audience types.
2. Define page, step, decision, error, blocked, loading, copied, stale-source, and readiness states.
3. Produce low-fidelity wireframes in Markdown or another reviewer-approved non-production format.
4. Define responsive behavior at representative widths such as 320, 768, 1024, and 1440 pixels.
5. Explain how long Factory diagrams become readable step sequences on small screens.
6. Define keyboard order, visible focus, skip navigation, semantic heading structure, labels, error association, screen-reader announcements, and contrast expectations.
7. Define touch targets and copy-prompt interaction behavior.
8. Compare three clean, professional visual directions. If the original three direction artifacts are unavailable, record that as a blocker; do not claim to be evaluating unseen work.
9. Recommend a visual direction or a decision plan for Mark. Mark owns the final visual choice after the vision and feature boundary are accepted.
10. Red-team the design for hidden jargon, false readiness signals, inaccessible process diagrams, mobile dead ends, and misleading calls to action.

### 8.4 Visual constraints

Prefer:

- calm neutral surfaces;
- strong typography;
- clear spacing;
- a limited professional accent palette;
- obvious next actions;
- progressive disclosure;
- human, trustworthy language.

Avoid:

- neon AI gradients;
- glowing purple/cyan effects;
- robots;
- decorative network graphics;
- excessive dark-mode spectacle;
- visual choices that imply automatic or unsupervised execution.

### 8.5 Quality bar

Lane B is `LANE_READY` only when:

- all critical user flows include success, blocked, error, and recovery states;
- desktop and mobile behavior are explicit rather than implied;
- accessibility requirements have executable or inspectable verification hooks;
- no UI state implies that a user is ready when required context is missing;
- the launch-prompt flow never implies browser filesystem access;
- Mark has a clear visual decision to review;
- `HANDOFF.md` reports open dependencies on Lane A or Lane C.

## 9. Parallel Lane C — Agent Scaffolding, Safety, and Verification

### 9.1 Objective

Define the safe contract between the Portal, the canonical GitHub bootstrap instruction, and the user's local AI coding tool.

### 9.2 Required outputs

Create these artifacts under:

```text
docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/lane_c_scaffolding/
```

Required files:

1. `BOOTSTRAP_INSTRUCTION_CONTRACT.md`
2. `PROMPT_INPUT_AND_OUTPUT_SCHEMA.md`
3. `TOOL_AND_PROJECT_MODE_MATRIX.md`
4. `FAIL_CLOSED_SCENARIOS.md`
5. `SECURITY_AND_PRIVACY_NOTES.md`
6. `FIXTURE_CATALOG.md`
7. `VERIFICATION_STRATEGY.md`
8. `HANDOFF.md`

### 9.3 Tasks

1. Define the exact Portal inputs: project type, tool, operating system, target path, and repository mode.
2. Define the generated prompt output schema and required fields.
3. Define the source/versioning contract using a stable release or immutable commit.
4. Produce a matrix covering:
   - Codex, Claude Code, and Cursor;
   - greenfield, single-repo brownfield, and multi-repo brownfield;
   - macOS and Windows;
   - URL-based bootstrap and embedded-prompt fallback.
5. Create representative golden fixtures for the matrix. Aim for broad coverage, not copy-pasted variants with no distinct verification value.
6. Define fail-closed behavior for at least:
   - missing or relative target path;
   - target path mismatch;
   - existing-file conflict;
   - missing Git;
   - inaccessible bootstrap URL;
   - moving or unapproved source branch;
   - missing greenfield vision;
   - incomplete brownfield context spine;
   - unknown repository ownership;
   - unknown multi-repo dependency;
   - prompt injection found in repository content;
   - secret or credential discovery;
   - unsupported tool or operating system;
   - failed readiness command.
7. Threat-model path injection, prompt injection, secret exposure, destructive overwrite, arbitrary remote execution, dependency installation, source drift, and false readiness reporting.
8. Define the dry-run report, conflict report, change report, readiness report, and exact-next-prompt output shapes.
9. Define tests that prove the browser never reads or uploads the local directory.
10. Define verification that generated prompts remain `PLANNING_ONLY` unless an approved execution contract explicitly says otherwise.
11. Red-team the contract for destructive commands, silent fallback, ambiguous paths, missing evidence, and tool-specific drift.

### 9.4 Quality bar

Lane C is `LANE_READY` only when:

- every generated prompt identifies source version and absolute target path;
- inspection happens before writing;
- conflicts stop the flow rather than being overwritten;
- unsupported states fail with clear explanations;
- no prompt asks the browser to access local files;
- no primary path uses opaque remote script execution;
- evidence and next actions are deterministic enough to test;
- tool-specific variants preserve one common safety contract;
- `HANDOFF.md` identifies unresolved hosting, authentication, and source-release decisions.

## 10. Cross-Lane Integration

Integration starts only after all active lanes have a `HANDOFF.md` and are marked `LANE_READY` or `LANE_BLOCKED` with evidence.

Create these integration artifacts:

```text
docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/intern_delivery/integration/
├── CROSS_LANE_CONFLICTS.md
├── INTEGRATION_DECISIONS.md
├── REQUIREMENT_TO_VERIFICATION_MATRIX.md
├── FOUR_SPRINT_BOUNDARY_PROPOSAL.md
├── REVIEW_READY_SUMMARY.md
└── REVIEW_CHECKLIST.md
```

The integration activity must:

1. compare terminology and state names across all lanes;
2. ensure every UX state has a corresponding product rule and verification hook;
3. ensure every normative content instruction maps to the scaffolding contract;
4. ensure every fail-closed scenario has user-visible behavior and evidence;
5. remove duplicated or contradictory requirements;
6. identify scope expansion rather than normalizing it;
7. propose four bounded sprint areas:
   - product/content foundation;
   - responsive experience;
   - safe scaffolding flow;
   - validation and polish;
8. separate `BLOCKING` from `NON_BLOCKING` decisions;
9. prepare the inputs for a canonical Factory planning pack;
10. stop before implementation.

The integration agent may reconcile wording. It may not approve its own scope expansion, select an authentication provider, choose a hosting platform, or authorize execution.

## 11. Optional Implementation Mode After Human Go

This section is dormant until the canonical Factory authorization conditions are satisfied.

After explicit Go, the reviewed Factory pack may map the same lanes into implementation workstreams:

- Lane A: source-backed content model, content loading, provenance metadata, and role-aware copy structure.
- Lane B: application shell, responsive components, accessibility behavior, and approved visual direction.
- Lane C: prompt generator, bootstrap contract integration, fixtures, validators, and fail-closed tests.

Implementation concurrency is allowed only when the approved envelope confirms non-overlapping file ownership and a safe integration order. Each implementation lane must still use its own branch/worktree and draft PR.

Do not begin implementation merely because this section exists.

## 12. Suggested 1–3 Day Schedule

### First 2 hours

- Confirm repository and authority.
- Read mandatory context.
- Run knowledge lint where applicable.
- Create parent and lane issues.
- Create branches/worktrees.
- Write lane charters and allowed paths.
- Submit `00_CONTEXT_CONFIRMATION.md` to Mark.

### Remaining Day 1

- Run Lanes A, B, and C concurrently.
- Review each agent's first outline before allowing deep artifact generation.
- Perform one independent Red Team pass per lane.
- Open draft PRs with partial evidence.
- Send Mark a concise end-of-day status with blockers and links.

### Day 2

- Resolve review comments.
- Deepen source traceability, responsive states, fixtures, and verification hooks.
- Run cross-lane terminology and contract checks.
- Complete lane handoffs.
- Mark each lane `LANE_READY` or `LANE_BLOCKED`.

### Day 3

- Run integration only if lane handoffs are complete.
- Produce the requirement-to-verification matrix and four-sprint proposal.
- Prepare or repair the authorized Factory planning inputs.
- Run applicable lints.
- Deliver `REVIEW_READY_SUMMARY.md` and draft PR links to Mark.
- Stop before implementation unless the required human Go has been recorded.

If the assignment is limited to one day, prioritize correct lane contracts and explicit blockers over shallow completion. If three days are available, use the additional time for adversarial review, fixture quality, cross-lane convergence, and verification—not speculative features.

## 13. Reporting Cadence

Provide Mark with updates at these checkpoints:

1. setup complete;
2. first lane outlines ready;
3. first Red Team findings available;
4. each lane ready or blocked;
5. integration conflicts identified;
6. final review package ready.

Each update should contain:

- current branch/PR;
- work completed;
- verification completed;
- decisions needed from Mark;
- blocking and non-blocking issues;
- next planned action.

Do not send raw agent transcripts as a status report. Summarize the evidence and link to the relevant files or PR.

## 14. Standard Lane Handoff Format

Every `HANDOFF.md` must use this structure:

```markdown
# <Lane Name> Handoff

## Status
LANE_READY | LANE_BLOCKED

## Scope Completed
- ...

## Outputs
- `path/to/file.md` — purpose

## Source Versions
- Factory Starter Kit: <tag or commit>
- Phase Brief: <path and version>

## Decisions Made
- ...

## Assumptions
- ...

## Blocking Issues
- ...

## Non-Blocking Issues
- ...

## Verification
- Command/check: result and evidence path

## Cross-Lane Dependencies
- ...

## Reviewer Decisions Requested
- ...
```

## 15. Stop Conditions

Stop the affected lane and report to Mark when:

- the target repository is unclear;
- canonical phase sources are missing or contradictory;
- Theo's approval is being assumed rather than recorded;
- a task requires unapproved production implementation;
- an agent proposes changing Factory Core to simplify the Portal;
- a requirement expands authentication, tenancy, localization, hosting, analytics, or remote execution scope;
- an agent wants to overwrite existing files without approval;
- secrets, credentials, tokens, or private customer data are found;
- a material multi-repo boundary is unknown;
- verification cannot run or evidence cannot be preserved;
- a lane needs to edit another lane's owned paths;
- the current Factory run is `PLANNING_ONLY` but an agent tries to generate or execute an implementation prompt.

Record the reason, evidence, impact, and exact decision required. Do not hide the blocker with a guessed fallback.

## 16. Merge and Final Review Protocol

All lane and integration PRs remain drafts until Mark reviews them.

Before asking for merge authorization on any code or canonical documentation change:

1. run the repository's canonical merge preflight if available;
2. preserve the summary artifact path;
3. confirm the branch contains the reviewed changes and no unrelated modifications;
4. report unresolved risk;
5. ask exactly: `Merge preflight passed. Would you like to merge?`

Only merge after explicit human authorization such as `YES` from the authorized reviewer/sponsor under the repository's merge protocol.

If the target repository does not provide `scripts/merge_preflight.sh`, follow `docs/Factory/MERGE_PROTOCOL.md` and report the missing automation rather than inventing a successful preflight.

## 17. Definition of Done for This Assignment

The 1–3 day assignment is complete when:

- repository and source authority are confirmed;
- the three lane issues and isolated branches/worktrees exist;
- every active lane has the required artifacts and handoff;
- every claim is sourced, inferred, or explicitly unresolved;
- cross-lane contradictions are documented;
- greenfield, brownfield, and multi-repo gates are testable;
- responsive and accessibility behavior is defined;
- the scaffolding contract has fail-closed scenarios and fixtures;
- the four-sprint boundary proposal is reviewable;
- draft PRs contain verification evidence;
- Mark has a concise review package;
- no production implementation or merge occurred without the required authorization.

The quality measure is not the number of generated files. The quality measure is whether Mark can review the evidence, understand every decision, identify remaining risk, and safely decide the next Factory step.

## 18. Immediate Start Checklist

- [ ] Confirm the target repository with Mark.
- [ ] Confirm the Phase Brief and Theo review files exist.
- [ ] Confirm current execution posture is `PLANNING_ONLY`.
- [ ] Read the mandatory context in order.
- [ ] Create `00_CONTEXT_CONFIRMATION.md`.
- [ ] Create parent and lane GitHub issues.
- [ ] Create three isolated branches/worktrees.
- [ ] Start `PORTAL-A`, `PORTAL-B`, and `PORTAL-C` agent sessions.
- [ ] Review the first outline from each agent before deep work.
- [ ] Open draft PRs.
- [ ] Run independent Red Team passes.
- [ ] Produce lane handoffs.
- [ ] Integrate only after lane handoffs exist.
- [ ] Submit the final review package to Mark.
- [ ] Stop before implementation unless the canonical human Go is recorded.
