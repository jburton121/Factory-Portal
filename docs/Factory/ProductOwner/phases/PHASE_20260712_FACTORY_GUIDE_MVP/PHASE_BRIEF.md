# Phase Brief — Factory Guide MVP

> **Document status:** `APPROVED FOR PORTAL-A/B/C PLANNING — PLANNING_ONLY`
> **Approval record:** On 2026-07-13, repository owner Jack relayed Mark's approval of this Phase Brief and the three planning lanes.
> **Source-waiver record:** Eduardo's revised source brief is not available. Mark's waiver, as relayed by Jack, makes that missing revision non-blocking for this planning assignment; this document does not claim the missing source was reviewed.

> **Author:** Jack Burton
> **Human sponsor:** Eduardo — default recorded by the work packet; missing revised brief waived as a planning-lane blocker by the recorded reviewer decision
> **Date:** 2026-07-12
> **Phase ID:** `PHASE_20260712_FACTORY_GUIDE_MVP`
> **Track:** Factory Portal Project
> **Branch:** `main`
> **Execution posture:** `PLANNING_ONLY`

---

## Phase Goal

Deliver an internal-first Factory Portal MVP that helps first-time users understand Factory and begin safe adoption without needing to learn the complete Factory stage vocabulary first.

The Portal should guide users through the decisions and context required for:
1. a new greenfield project;
2. an existing single-repository project;
3. an existing multi-repository product.

By the end of the full phase, authorized work should produce a usable internal MVP whose product content, responsive experience, accessibility behavior, scaffolding boundary, safety controls, fixtures, and verification evidence satisfy the approved Factory plan.

The current intern assignment and three authorized lanes prepare the planning contracts for that delivery. They remain `PLANNING_ONLY` and do not authorize production implementation.

## Current State

Factory currently exists as a repository-based, planning-first software-development process documented in the Factory Starter Kit.

The Factory Starter Kit provides:

- Factory Core process contracts;
- Product Owner guidance;
- planning and review stages;
- context-recall requirements;
- stage and pack validation;
- execution-mode controls;
- human Go/No-go checkpoints;
- onboarding guidance.

What does not yet exist is a dedicated, internal-first Portal that presents this material as a responsive, role-aware, plain-language experience for first-time users.

The new Factory Portal repository is:

`https://github.com/jburton121/Factory-Portal.git`

The canonical Factory process source is:

`https://github.com/EduardoRemedios/factory-starter-kit`

Pinned planning source commit:

`06646d789c82cff25cb0acd45372d85274d21750`

The Portal must present guidance derived from the canonical Factory process. It must not create an independent or conflicting implementation of Factory Core.

## Approximate Scope

### In scope

- Product and content architecture for the Factory Portal.
- Plain-language explanation of why Factory exists.
- Explanation of why intent, constraints, and verification precede implementation.
- Role-aware guidance for:
  - Product Owners;
  - technical leads;
  - QA leads;
  - stakeholders;
  - non-technical operators.
- Guided entry paths for:
  - greenfield projects;
  - existing single-repository projects;
  - existing multi-repository products.
- A visible greenfield readiness gate.
- A brownfield context-spine readiness gate.
- Multi-repository ownership and coordination rules.
- Responsive behavior for desktop, tablet, and mobile layouts.
- Accessibility requirements and verification hooks.
- Source provenance and Factory Starter Kit version visibility.
- A safe launch-prompt generator contract for:
  - Codex;
  - Claude Code;
  - Cursor.
- Windows and macOS prompt variants.
- URL-based bootstrap instructions and an embedded-prompt fallback.
- Dry-run, conflict, change, readiness, and next-action report definitions.
- Fail-closed safety scenarios.
- Security and privacy threat analysis.
- Planning fixtures and verification strategy.
- An issue-ready MVP backlog.
- A proposed four-sprint implementation boundary.

### Likely out of scope

- Production Portal application code during the current planning assignment.
- An independent implementation or fork of Factory Core.
- Automatic execution of Factory runs.
- Automatic authorization of implementation.
- Browser inspection of a user’s local filesystem.
- Browser upload of a user’s project directory.
- Destructive overwrite of existing project files.
- An opaque `curl | bash` or equivalent remote installer as the primary setup path.
- Selection or implementation of an authentication provider.
- Selection or implementation of a hosting platform.
- Multi-tenant account management.
- Analytics provider selection or analytics implementation.
- Localization or translation systems.
- Remote code execution.
- Automatic dependency installation without explicit user approval.
- Treating Jira or Confluence as the sole canonical project context.
- Changes to Factory Core made only to simplify the Portal.
- Implementation work without a reviewed Factory planning pack and explicit human authorization.

## Hard Constraints

1. The project remains `PLANNING_ONLY` until the required execution authorization and human Go are explicitly recorded.

2. The Portal must not replace or independently reimplement Factory Core.

3. Normative Portal guidance must cite an identifiable Factory Starter Kit source path and immutable source version.

4. Human authority must remain visible at consequential decisions and approval checkpoints.

5. AI agents must not invent stakeholder agreement, business rationale, ownership, approval, or execution authority.

6. The Portal must fail closed when required context, ownership, repository boundaries, source provenance, or readiness evidence is materially incomplete.

7. The browser must never inspect, read, or upload a user’s local project directory.

8. Local project inspection and scaffolding may occur only through a user-selected local AI coding tool after explicit user instruction.

9. The local coding tool must confirm the absolute target path and inspect before writing.

10. Existing-file conflicts must stop the flow and produce a conflict report. Files must not be silently overwritten.

11. Greenfield projects must not proceed to a raw brief when the stakeholder-aligned product vision is materially incomplete.

12. Brownfield projects must not proceed to a raw brief until an evidence-backed, repository-local context spine has been inspected and reviewed.

13. Multi-repository projects must halt when a material repository, owner, dependency, deployment boundary, or coordinating source of product truth is unknown.

14. Generated prompts must preserve `PLANNING_ONLY` unless an approved execution contract explicitly states otherwise.

15. The primary bootstrap path must not depend on opaque remote script execution.

## Sprint Budget

- **Maximum sprints:** 4
- **Budget rationale:** The MVP is divided into four bounded areas that can be independently planned, verified, and reviewed without expanding into hosting, authentication, remote execution, or other platform concerns.

Proposed sprint areas:

1. Product and content foundation
2. Responsive and accessible experience
3. Safe scaffolding and launch-prompt flow
4. Validation, integration, and polish

These sprint areas are provisional until the lane outputs and Factory planning process confirm the final boundaries.

## Priority Guidance

When trade-offs are required, use this priority order:

1. Preserve human authority, safety boundaries, and fail-closed behavior.
2. Make the next required user decision understandable.
3. Preserve traceability to the canonical Factory Starter Kit.
4. Support greenfield, single-repository, and multi-repository adoption.
5. Provide accessible mobile and desktop behavior.
6. Keep the MVP within the four-sprint budget.
7. Defer visual polish or convenience features that weaken safety, clarity, or scope discipline.

## PO Authority Notes

The Product Owner agent may:

- organize approved requirements into bounded planning artifacts;
- propose plain-language wording;
- identify ambiguity and contradictions;
- propose issue-ready stories within the approved phase boundary;
- propose acceptance criteria and verification hooks;
- classify issues as blocking or non-blocking;
- recommend trade-offs that preserve the approved goal and constraints.

The Product Owner agent must escalate:

- any proposed expansion beyond this Phase Brief;
- unclear sponsor or reviewer ownership;
- disagreement about the intended audience or outcome;
- authentication, hosting, analytics, localization, or tenancy decisions;
- requests for browser filesystem access;
- requests for destructive overwrite or opaque remote execution;
- unsupported changes to Factory Core;
- missing repository ownership or multi-repository boundaries;
- any request to change the execution posture;
- any requirement that cannot be traced to the Phase Brief or canonical Factory source.

The Product Owner agent may not:

- authorize implementation;
- mark a Factory run `EXECUTION_ENABLED`;
- invent stakeholder agreement;
- approve its own scope expansion;
- orchestrate or merge production work;
- treat an AI recommendation as human approval.

## Entry Readiness Requirements

### Greenfield readiness

Before a greenfield project creates its first raw brief, the Product Owner must have a stakeholder-aligned product vision covering:

- intended audience;
- problem or opportunity;
- intended outcome;
- first useful value;
- reason the work matters now;
- constraints;
- non-goals;
- success measures;
- decision ownership;
- consulted stakeholders;
- assumptions;
- disagreements;
- open questions.

If these are materially incomplete, the Portal must return:

`Not ready for Factory`

The user must be directed back to stakeholder alignment. An AI agent may structure or challenge the vision but must not invent agreement.

### Brownfield readiness

Before a brownfield project creates its first raw brief, the chosen local AI coding tool must inspect:

- source code;
- configuration;
- tests;
- CI/CD;
- build files;
- deployment files;
- repository history;
- existing documentation.

The tool must create or adapt an evidence-backed context spine containing:

- `AGENTS.md`
- `docs/PRODUCT_CONTEXT.md`
- `docs/PROJECT_STATE.md`
- `docs/ARCHITECTURE.md`
- `docs/REPOSITORY_MAP.md` when relevant
- `docs/ROADMAP.md`
- `docs/VERIFICATION.md`
- `docs/CHANGELOG.md`

Observed facts, inference, and unknowns must be clearly separated. Business rationale and ownership must not be inferred from code alone.

### Multi-repository readiness

Before a multi-repository product proceeds, the user and local coding tool must identify:

- every repository in scope;
- the purpose of each repository;
- the owner of each repository;
- test boundaries;
- deployment boundaries;
- operational boundaries;
- cross-repository dependencies;
- the coordinating repository for product truth;
- repository-local commands and constraints;
- the repository that owns the Factory run.

The process must halt when a material repository or ownership boundary remains unknown.

## Key Context Documents

| Document | Why it matters for this phase |
|---|---|
| Portal: `INTERN_AI_DEVELOPMENT_WORK_PACKET.md` | Defines the assignment, lane structure, required outputs, quality gates, and stop conditions. It is an operating manual, not a replacement for this brief or Factory Core. |
| Starter Kit `06646d7`: `AGENTS.md` | Defines canonical repository reading order, commands, and hard guardrails. |
| Starter Kit `06646d7`: `docs/PROJECT_STATE.md` | Records the current canonical Factory Starter Kit state. |
| Starter Kit `06646d7`: `docs/ROADMAP.md` | Identifies completed Factory work and current maintenance candidates. |
| Starter Kit `06646d7`: `docs/Factory/ARCHITECTURE.md` | Defines Factory Core, adapters, validators, extensions, and project boundaries. |
| Starter Kit `06646d7`: `docs/Factory/ORCHESTRATION.md` | Defines planning-first execution, run stages, authorization, and validation requirements. |
| Starter Kit `06646d7`: `docs/Factory/ProductOwner/PO_PROCESS.md` | Defines the upstream Phase Brief, Phase Intent, sprint brief, and review process. |
| Starter Kit `06646d7`: `docs/Factory/SCRATCHPAD.md`, `## Active Pitfalls (Mandatory)` only | Records mandatory active cross-run pitfalls. |
| Portal phase: `THEO_FEATURE_REVIEW.md` | Will record Theo’s review of the Portal feature boundary; currently pending. |
| Portal: `intern_delivery/00_CONTEXT_CONFIRMATION.md` | Records sources read, versions, assumptions, posture, and blockers. |
| Portal: `intern_delivery/01_LANE_LAUNCH_PROPOSAL.md` | Defines proposed lane prompts, branches, worktrees, paths, and deliverables. |

## Review and Approval Status

- **Phase Brief status:** APPROVED FOR PORTAL-A/B/C PLANNING
- **Eduardo source reconciliation:** WAIVED AS A PLANNING-LANE BLOCKER — source remains unavailable and unreviewed
- **Approval evidence:** Mark decision relayed by repository owner Jack on 2026-07-13
- **Theo feature review:** DEFERRED AND ABSENT — no Theo approval is inferred
- **Mark lane-setup review:** REVIEW WAIVED; SETUP AND LANE LAUNCH APPROVED
- **Factory planning-pack review:** NOT STARTED
- **Execution authorization:** NOT GRANTED
- **Current posture:** PLANNING_ONLY

The recorded lane-launch decision permits only the three `PLANNING_ONLY` lanes. It does not infer Theo approval, authorize a Factory run, authorize production implementation, or waive later Factory planning-pack and human-Go gates.

## Success Looks Like

After the full phase completes, intended users should be able to:

1. Use a source-backed internal Factory Portal MVP to understand why Factory exists and identify the next required decision.

2. Follow role-appropriate journeys for Product Owners, technical leads, QA leads, stakeholders, and non-technical operators without changing the underlying Factory process.

3. Complete or be visibly blocked by explicit entry gates for greenfield, brownfield, and multi-repository adoption.

4. Use critical flows at supported mobile and desktop widths with the approved accessibility behavior.

5. Generate a deterministic, fail-closed launch prompt for a supported local AI coding tool without giving the browser local-directory access.

6. Trace normative Portal guidance to a canonical immutable source or an explicit unresolved status.

7. Receive clear protection and recovery behavior for security, privacy, overwrite, source drift, and false readiness risks.

The human sponsor and reviewer should be able to inspect the evidence, understand remaining risk, and decide whether each authorized sprint outcome satisfies the approved plan.
