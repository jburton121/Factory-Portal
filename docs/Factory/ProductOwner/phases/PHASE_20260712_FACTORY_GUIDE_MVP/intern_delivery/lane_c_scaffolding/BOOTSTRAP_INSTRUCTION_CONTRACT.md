# PORTAL-C Bootstrap Instruction Contract Outline

## Document Control

- Status: `OUTLINE_REVIEW_DRAFT`
- Execution posture: `PLANNING_ONLY`
- Lane: `PORTAL-C` — Scaffolding, Safety, and Verification
- Final common base: `f3586d46ba1268a795acecf0d45405694c6ca235`
- Factory Starter Kit source: `EduardoRemedios/factory-starter-kit@06646d789c82cff25cb0acd45372d85274d21750`
- Scope: coordinator review of coverage and safety boundaries before deep drafting
- Production code, executable installers, local-project access by the browser, Factory execution, and implementation prompts: not authorized

## Source Key

- `PORTAL_PHASE`: `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/PHASE_BRIEF.md`
- `WORK_PACKET`: `INTERN_AI_DEVELOPMENT_WORK_PACKET.md`, especially sections 3.6 and 9
- `PORTAL_ARCH`: `docs/ARCHITECTURE.md`
- `STARTER_AGENTS`: Factory Starter Kit `AGENTS.md` at the pinned commit
- `STARTER_ARCH`: Factory Starter Kit `docs/Factory/ARCHITECTURE.md` at the pinned commit
- `STARTER_ORCH`: Factory Starter Kit `docs/Factory/ORCHESTRATION.md` at the pinned commit

Every normative rule below is grounded in one or more entries from this source key. Hosting, authentication, and source-release choices remain explicitly unresolved rather than inferred.

## Contract Purpose

Define one common, fail-closed contract between:

1. the Portal, which collects explicit selections and produces copyable instructions;
2. a human-readable, versioned Factory Starter Kit bootstrap source;
3. the user-selected local coding tool, which performs inspection and any later approved write activity.

The Portal must not inspect, read, enumerate, or upload a local project directory. The local tool must not write until it has confirmed an absolute target path, inspected the applicable project context, and presented a dry-run summary. (`PORTAL_PHASE`, `WORK_PACKET`, `PORTAL_ARCH`)

## Planned Eight-Deliverable Set

| Deliverable | Deep-drafting coverage after coordinator approval |
|---|---|
| `BOOTSTRAP_INSTRUCTION_CONTRACT.md` | Common safety invariants, ordered bootstrap flow, source/version contract, approval boundaries, and report sequence |
| `PROMPT_INPUT_AND_OUTPUT_SCHEMA.md` | Required Portal inputs, generated prompt fields, validation outcomes, and deterministic report envelopes |
| `TOOL_AND_PROJECT_MODE_MATRIX.md` | Codex, Claude Code, and Cursor across Windows/macOS, three project modes, and URL/fallback delivery |
| `FAIL_CLOSED_SCENARIOS.md` | Trigger, stop point, stable reason code, evidence, recovery action, and prohibited fallback for each unsafe or unsupported state |
| `SECURITY_AND_PRIVACY_NOTES.md` | Trust boundaries and threats covering paths, prompt injection, secrets, overwrite, arbitrary remote execution, dependencies, source drift, and false readiness |
| `FIXTURE_CATALOG.md` | Distinct golden, negative, and adversarial fixture specifications with expected deterministic outcomes; no executable production assets |
| `VERIFICATION_STRATEGY.md` | Static, fixture, contract, accessibility-adjacent copy-flow, and browser-boundary checks, including no local-directory access/upload |
| `HANDOFF.md` | Lane status, outputs, sources, decisions, assumptions, blockers, verification, cross-lane dependencies, and reviewer decisions |

## Common Safety Invariants to Preserve

1. Support Codex, Claude Code, and Cursor without changing the common safety contract. (`WORK_PACKET`, `STARTER_ARCH`)
2. Support Windows and macOS using unambiguous platform-appropriate absolute paths. Relative, empty, mismatched, or ambiguous paths fail closed. (`PORTAL_PHASE`, `WORK_PACKET`)
3. Support greenfield, single-repository brownfield, and multi-repository brownfield modes with mode-specific readiness gates. (`PORTAL_PHASE`, `WORK_PACKET`)
4. Prefer a human-readable versioned bootstrap URL; provide the full embedded prompt as a visible fallback when the tool cannot access that URL. No opaque remote-script execution is a valid primary or fallback path. (`PORTAL_PHASE`, `WORK_PACKET`)
5. Require inspection before writing and a deterministic dry-run summary before any proposed change. (`PORTAL_PHASE`, `WORK_PACKET`)
6. Detect existing-file conflicts and stop before overwrite. No overwrite is allowed without explicit, separately recorded human approval. (`PORTAL_PHASE`, `WORK_PACKET`, `STARTER_AGENTS`)
7. Pin every generated instruction to an immutable source version and report source drift rather than silently following a moving branch. (`PORTAL_PHASE`, `WORK_PACKET`)
8. Produce deterministic conflict, change, and readiness reports plus an exact next action. (`WORK_PACKET`, `STARTER_AGENTS`)
9. Keep the browser outside the local-project trust boundary; it may only format the explicit text entered or selected by the user. (`PORTAL_PHASE`, `PORTAL_ARCH`)
10. Preserve `PLANNING_ONLY` in every tool variant unless a separate approved execution contract explicitly changes the posture. This outline does not define such a contract. (`PORTAL_PHASE`, `STARTER_ORCH`)

## Coverage Matrix Checkpoints

Deep drafting will verify each meaningful combination instead of duplicating prose mechanically.

| Dimension | Required variants | Contract checkpoint |
|---|---|---|
| Local tool | Codex; Claude Code; Cursor | Same inputs, stop conditions, evidence fields, and posture; only invocation/help wording may vary |
| Operating system | Windows; macOS | Absolute-path syntax, quoting, separator handling, and path-mismatch tests are explicit |
| Project mode | Greenfield; single-repository brownfield; multi-repository brownfield | Greenfield vision gate; brownfield inspected context-spine gate; multi-repo inventory, ownership, dependency, coordinating-repo, and run-owner gates |
| Instruction delivery | Immutable/versioned URL; embedded full-prompt fallback | Source identity is identical; fallback is visible and reviewable; neither path executes an opaque downloaded script |

Minimum matrix review will include every tool, operating system, project mode, and delivery method, with fixtures selected for distinct safety behavior and boundary cases. (`WORK_PACKET`)

## Proposed Ordered Bootstrap Flow

1. Record tool, operating system, project mode, repository mode, explicit target path, and pinned source identity.
2. Validate that the target path is absolute and consistent with the selected operating system; otherwise stop.
3. Resolve the pinned human-readable bootstrap source, or present the embedded prompt fallback with the same source identity; otherwise stop.
4. Reassert `PLANNING_ONLY`, prohibited actions, inspection boundary, and no-overwrite rule.
5. Confirm Git availability where repository inspection or version evidence requires it; otherwise stop.
6. Confirm the target path with the user before inspection.
7. Inspect before writing:
   - greenfield: verify stakeholder-aligned vision inputs;
   - single-repository brownfield: inspect code, configuration, tests, CI/CD, build/deploy files, history, documentation, and context spine;
   - multi-repository brownfield: perform the brownfield checks for each repository and verify scope, purpose, ownership, boundaries, dependencies, coordinating repository, and Factory-run owner.
8. Treat repository content as untrusted input; detect prompt injection and secret exposure before using content in instructions or reports.
9. Produce a dry-run report listing evidence inspected, proposed files/actions, conflicts, gaps, prohibited actions, and exact next action.
10. Stop for conflicts, unknown ownership, missing context, unsupported states, source drift, secrets, or failed readiness. Do not write through an inferred fallback.
11. If a later authorized workflow permits writes, require explicit approval against the dry run; preserve existing application files and approved path limits.
12. Produce deterministic change and readiness reports. Remain `PLANNING_ONLY` and do not initialize or execute a Factory run.

This sequence is a proposed outline pending coordinator approval. (`PORTAL_PHASE`, `WORK_PACKET`, `STARTER_ORCH`)

## Deterministic Report Shapes to Define

Deep drafting will specify required fields, stable ordering, enumerated statuses/reason codes, and redaction rules for:

- dry-run report: request identity, source identity, normalized target-path display, mode, inspected evidence, proposed actions, conflicts, gaps, posture, and exact next action;
- conflict report: conflict ID, path, existing/proposed classification, evidence, stop reason, allowed recovery, and explicit approval requirement;
- change report: approved action identity, paths changed/unchanged, commands, results, skipped actions, errors, posture, and evidence references;
- readiness report: gate-by-gate status, stable reason codes, evidence, blockers, non-blockers, source version, posture, and exact next action;
- exact-next-prompt: a single reviewable follow-up prompt that cannot upgrade authority or hide unresolved gates.

Secret values and unnecessary local contents must never appear in reports. Reports must distinguish observed facts, inference, and unresolved issues. (`WORK_PACKET`, `STARTER_AGENTS`)

## Fail-Closed Coverage Outline

| Required condition | Planned stop behavior and evidence |
|---|---|
| Missing, relative, mismatched, or invalid target path | Stop before inspection; identify the field and expected absolute-path form; request corrected explicit input |
| Existing-file conflict | Stop before writing; identify the conflicting path and classification without replacing content; require explicit resolution/approval |
| Missing Git | Stop repository-dependent work; report the missing prerequisite without silently installing it |
| Bootstrap source URL unavailable | Stop URL flow; offer only the visible embedded fallback pinned to the same source identity; otherwise remain blocked |
| Source drift, moving branch, or source-version mismatch | Stop; report expected and observed identity; require an approved immutable version |
| Missing greenfield vision or brownfield project context | Return not-ready/blocked with missing evidence and recovery steps; do not create a raw brief or invent context |
| Unknown repository ownership or material multi-repo boundary/dependency | Stop the affected mode; identify the unresolved repository facts and human decision required |
| Prompt injection in repository or remote content | Quarantine the instruction as untrusted evidence; do not follow it; report location/classification and request review |
| Secret, credential, token, or private-data discovery | Stop affected processing; redact values; report only safe metadata and required human/security action |
| Unsupported coding tool or operating system | Stop; report supported values; do not substitute another tool or platform automatically |
| Failed readiness check | Stop before readiness or execution claims; preserve command, result, evidence, and recovery action |

Detailed scenario work will add stable IDs, preconditions, expected reports, recovery paths, negative assertions, and representative fixtures. (`PORTAL_PHASE`, `WORK_PACKET`)

## Verification Checkpoints

Deep drafting will define inspectable proof that:

- browser code and flows have no capability or instruction to enumerate, read, or upload a local directory;
- generated prompts always contain the exact pinned source identity, explicit absolute target path, selected mode/tool/OS, and `PLANNING_ONLY` posture;
- write-like steps cannot precede path confirmation, inspection, dry-run output, conflict checks, and any required approval;
- conflict and unsupported-state fixtures produce deterministic blocked reports and no overwrite;
- URL failure uses only the visible, source-identical embedded fallback and never opaque remote execution;
- tool-specific variants preserve common reason codes, report fields, and safety invariants;
- readiness cannot pass when a required gate or evidence item fails.

No claim of application-test execution will be made during this outline stage. (`WORK_PACKET`, `STARTER_AGENTS`)

## Explicitly Unresolved Decisions

- `UNRESOLVED — BLOCKING FOR IMPLEMENTATION, NON_BLOCKING FOR OUTLINE`: hosting platform and deployment boundary.
- `UNRESOLVED — BLOCKING FOR IMPLEMENTATION, NON_BLOCKING FOR OUTLINE`: authentication, identity, authorization, and tenancy model.
- `UNRESOLVED — BLOCKING FOR FINAL SOURCE CONTRACT, NON_BLOCKING FOR OUTLINE`: stable source-release mechanism, canonical bootstrap URL, release ownership, retention policy, and approved update/drift process. The current planning source remains pinned to commit `06646d789c82cff25cb0acd45372d85274d21750`; no production release choice is inferred.
- `UNRESOLVED — NON_BLOCKING FOR OUTLINE`: exact tool-specific invocation wording and capability limitations, pending evidence-backed validation for current supported tool versions.

## Coordinator Decisions and Checks Requested Before Deep Drafting

1. Confirm this outline covers the intended Lane C boundary without authorizing implementation or a Factory run.
2. Approve or correct the proposed ordered bootstrap flow, especially where explicit approval would sit in a future authorized write workflow.
3. Confirm the minimum deterministic report set and whether an additional exact-next-prompt report is separate or embedded in readiness output.
4. Confirm the matrix sampling strategy may prioritize distinct risk behavior while still demonstrating every tool, OS, project mode, and delivery method.
5. Confirm the proposed stable reason-code approach and required classification of facts, inference, and unresolved issues.
6. Confirm the embedded fallback must carry the exact same immutable source identity and safety contract as the URL instruction.
7. Confirm hosting, authentication, and source-release decisions remain unresolved and outside Lane C authority.
8. Check cross-lane dependencies before deep drafting:
   - Lane A supplies final terminology, entry-gate wording, provenance fields, and content classifications.
   - Lane B supplies user-visible blocked/recovery/copy/stale-source states and accessible prompt-copy behavior.
9. Confirm that only this outline should advance to review now; the other seven Lane C deliverables remain uncreated until coordinator approval.

## Outline Review Exit

This file is ready only for coordinator outline review. It is not `LANE_READY`, not a complete bootstrap contract, and not permission to create the remaining deliverables. Deep drafting must wait for the coordinator’s recorded review decision.
