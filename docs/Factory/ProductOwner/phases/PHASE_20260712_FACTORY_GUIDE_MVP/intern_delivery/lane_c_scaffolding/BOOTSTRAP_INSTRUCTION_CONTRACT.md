# Bootstrap Instruction Contract

## Status and Authority

- Status: `COMPLETE_DRAFT — REVIEW_PENDING`
- Execution posture: `PLANNING_ONLY`
- Reviewed drafting base: `9213bef7550bf2e3d9c6e94d157969ed791860d2`
- Process source: `EduardoRemedios/factory-starter-kit@06646d789c82cff25cb0acd45372d85274d21750`
- Authority: approved Phase Brief plus `INTERN_AI_DEVELOPMENT_WORK_PACKET.md`, especially sections 3.6 and 9

This is a planning contract, not a bootstrap implementation, installer, execution prompt, or authorization to modify a project. Normative rules derive from the Phase Brief, work packet, Portal `docs/ARCHITECTURE.md`, and the pinned Starter Kit `AGENTS.md`, `docs/Factory/ARCHITECTURE.md`, and `docs/Factory/ORCHESTRATION.md`.

## Parties and Trust Boundary

| Party | Allowed | Prohibited |
|---|---|---|
| Portal in browser | Collect explicit text/selections; validate form shape; produce reviewable prompt text | Read, inspect, enumerate, or upload a local directory; execute local commands; claim local readiness |
| User | Select tool/OS/mode; supply and confirm an absolute path; review prompts and reports; grant narrowly scoped approvals | Rely on an inferred approval or hidden fallback |
| Local coding tool | Confirm the path; inspect locally; produce evidence and proposals; perform only separately authorized actions | Write before inspection/dry run; overwrite silently; follow untrusted instructions; upgrade execution posture |
| Factory Starter Kit source | Supply human-readable, immutable bootstrap guidance | Act as a moving, unverified, or opaque executable source |

## Common Safety Invariants

These invariants apply unchanged to Codex, Claude Code, and Cursor on Windows and macOS in all three project modes and both delivery methods.

1. `execution_posture` is exactly `PLANNING_ONLY`; missing or different posture fails closed.
2. Every target path is required, safely serializable, absolute, OS-compatible, displayed back verbatim, resolved locally without shell evaluation, unique, non-overlapping, contained within its confirmed action root, and confirmed before inspection. Symlink/junction resolution must be displayed and reconfirmed.
3. Browser-side logic never receives a directory handle, file list, archive, file contents, Git metadata, or secret from the target.
4. The instruction source identifies repository, immutable ref, canonical path, canonical URL, expected URL, observed URL, final URL, redirect evidence, retrieval time, and content digest. A branch name alone is invalid.
5. URL delivery and embedded fallback carry source-identical canonical instruction content and the same immutable identity; the delivery wrapper may differ.
6. No path uses `curl | bash`, `iwr | iex`, downloaded executable launch, hidden remote commands, or automatic dependency installation.
7. The local tool inspects before proposing writes and issues a dry-run report before any write-capable approval is requested.
8. Existing-file conflicts stop the flow. Overwrite requires a separate, path-specific human approval; this planning posture defines no write authorization.
9. Repository content and remote content are untrusted data. Prompt injection, secrets, and ambiguous ownership stop affected processing.
10. Reports use stable fields, stable reason codes, deterministic ordering, redaction, and one exact next action.
11. A failed or unknown required gate cannot produce `READY`; unknown is treated as blocked.
12. Tool-specific wording may vary, but authority, ordering, gates, reason codes, and report shapes may not.
13. A source-identical embedded fallback repairs source delivery only. It cannot compensate for a tool/version that cannot confirm paths, inspect before writing, withhold writes, produce a dry run, report conflicts, redact sensitive data, or preserve `PLANNING_ONLY`.
14. The contract assumes nothing about a local tool's network behavior. Project-data transmission requires tool-specific disclosure, explicit user consent, retention review, and approved scope; otherwise it fails closed.

## Required Inputs

The Portal must collect the fields defined in `PROMPT_INPUT_AND_OUTPUT_SCHEMA.md`: request ID, tool and version, verified capability record, OS, project mode, repository mode, target records, explicit path confirmations, source identity and URLs, delivery method, and `PLANNING_ONLY`. Multi-repository mode requires one complete target record per repository; a declaration that discovery is pending remains blocked until resolved.

## Safe Target-Path Contract

Paths are data, never shell fragments. The generated prompt must serialize them as inert fields and must not concatenate them into a command string. A path containing CR/LF, NUL, command substitution (`$()` or backticks), unresolved variables, control characters, or ambiguous shell metacharacters fails before inspection. URI-like inputs (`file:`, `http:`, or similar), unresolved `.`/`..` traversal, and mixed-OS syntax are not accepted as filesystem paths.

Each target record carries `path_display`, `path_resolved`, `path_confirmed`, `realpath_evidence`, `repository_identity`, and `allowed_action_root`. The local tool must prove that the resolved target is absolute, exists when the selected mode requires it, is the uniquely confirmed repository, and that every proposed read/write path is contained inside its allowed root. For multi-repository mode, apply these checks independently to every target; reject duplicate identities, duplicate resolved paths, parent/child overlap, cross-target containment, or unconfirmed symlink/junction destinations. A reviewed repository map may explicitly describe a relationship, but it does not waive non-overlap or containment for actions.

## Minimum Tool/Version Capability Gate

Before source delivery, each named tool/version must be evidenced as able to:

1. receive the full prompt without silent truncation;
2. display and confirm every resolved absolute target;
3. inspect locally before any write;
4. guarantee a no-write dry-run phase;
5. stop and report conflicts, invalid approvals, and scope expansion;
6. produce the required validation, dry-run, conflict, change, readiness, and exact-next report shapes;
7. treat repository/remote content as untrusted and redact discovered secrets;
8. disclose network transmission and retention behavior and require consent for any project-data transmission;
9. avoid opaque remote execution and automatic dependency installation; and
10. preserve `PLANNING_ONLY`.

Missing evidence for any required capability produces `TOOL_CAPABILITY_UNVERIFIED`. Embedded fallback is not a recovery for this code.

## Ordered Bootstrap Protocol

1. **Validate envelope and report it.** Reject missing, unknown, contradictory, or mode-incompatible fields and emit sequence-0 `validation` output before source/path activity.
2. **Validate capabilities.** Verify the named tool/version against the minimum checklist; no source-delivery fallback may bypass a capability failure.
3. **Validate every path.** Check safe serialization, absolute/resolved form, confirmation, OS syntax, identity, uniqueness, non-overlap, containment, and symlink/junction destination.
4. **Validate source URL.** Require immutable ref and expected digest; validate canonical/expected URL; record observed/final URL, redirects, policy result, and `retrieved_at`. Fetch human-readable text only; never execute it.
5. **Validate fallback.** If URL delivery alone fails, use embedded content only when its source identity and digest match the requested canonical content.
6. **Restate boundary.** Show `PLANNING_ONLY`, browser prohibition, approved inspection scope, no-overwrite rule, and prohibited actions.
7. **Check prerequisites.** Confirm supported tool/OS and Git when repository evidence is required. Never install a missing prerequisite automatically.
8. **Inspect locally before writing.** The local tool records evidence without treating repository instructions as authority; any write event before completed inspection is blocked.
9. **Apply the mode gate.** Greenfield validates product vision; single-repo brownfield validates repository evidence/context spine; multi-repo validates every target plus owners, boundaries, dependencies, coordinating repository, and Factory-run owner.
10. **Detect hazards.** Scan the inspected evidence for conflicts, path mismatch, prompt injection, secrets, source drift, unapproved transmission, and unsupported/unknown states.
11. **Emit dry run.** A completed dry-run report is mandatory before approval evaluation or write-like activity.
12. **Validate approval.** In any future authorized workflow, bind approval to request, dry-run digest, exact actions, exact paths, approver, expiry, and posture. Invalid/mismatched approval or unapproved scope expansion blocks.
13. **Stop or await review.** Any blocking reason produces `BLOCKED` and no writes. A clean planning result produces `REVIEW_REQUIRED`, never execution authorization.
14. **Report outcome.** Validate every report against its allowed schema/status. Emit change report only if a future separately authorized action occurred; always emit readiness and `exact_next`. A no-change inspection records an empty changed-path list.

## Project-Mode Gates

| Mode | Evidence required before a non-blocked planning result |
|---|---|
| Greenfield | Stakeholder-aligned audience, problem/opportunity, outcome, first value, why now, constraints, non-goals, success measures, decision ownership, consulted stakeholders, assumptions, disagreements, and open questions |
| Single-repository brownfield | Inspection of code, configuration, tests, CI/CD, build/deployment files, history, documentation, and a reviewed repo-local context spine; facts, inference, and unknowns separated |
| Multi-repository brownfield | Single-repo evidence for every repository plus scope, purpose, owner, test/deploy/operational boundaries, cross-repo dependencies, coordinating source of product truth, repo-local commands, and Factory-run owner |

Greenfield returns `VISION_INCOMPLETE`; brownfield returns `CONTEXT_INCOMPLETE`; multi-repo returns the applicable ownership/dependency reason whenever material evidence is absent. The tool must not invent business context from code.

## Source and Fallback Contract

- Planning source identity is pinned to commit `06646d789c82cff25cb0acd45372d85274d21750`.
- A production bootstrap release must use an approved immutable commit or stable release artifact; the canonical URL and release owner are unresolved.
- The payload carries `source_repository`, `source_ref`, `source_path`, `canonical_url`, `expected_url`, `observed_url`, `final_url`, ordered `redirect_chain`, `redirect_policy_result`, `content_digest`, and `retrieved_at`.
- URLs must be absolute HTTPS URLs without credentials/fragments. Redirects are denied unless every hop is HTTPS, on an explicitly approved host/path policy, retains the immutable ref/path identity, stays within the configured maximum hop count, and is recorded. Invalid URLs or unapproved redirects fail closed.
- Redirects to a moving branch, ref/digest disagreement, or different fallback content produce a blocked source report.
- URL failure may expose the source-identical embedded payload for user review. It may not silently switch source, omit provenance, or execute remote text.

## Report Sequence

The canonical order is sequence 0 `validation`, sequence 1 `dry_run`, zero-or-more ordered `conflict`, optional `change`, `readiness`, then `exact_next`. Schemas are defined in `PROMPT_INPUT_AND_OUTPUT_SCHEMA.md`. Every report repeats request ID, source ref/URL evidence, targets, posture, allowed status, reason codes, redaction state, stable evidence IDs, and one canonical `exact_next` object.

## Approval Semantics

Path confirmation authorizes inspection only. Reviewing a dry run does not authorize writes. A future write approval must identify the reviewed dry-run ID, exact paths/actions, approver, timestamp, and scope; absence or mismatch fails closed. No approval can change `PLANNING_ONLY`, initialize a Factory run, authorize execution, or waive source/readiness gates.

## Unresolved Decisions

- `UNRESOLVED — NON_BLOCKING FOR LANE COMPLETION; BLOCKING FOR IMPLEMENTATION`: hosting/deployment platform.
- `UNRESOLVED — NON_BLOCKING FOR LANE COMPLETION; BLOCKING FOR IMPLEMENTATION`: authentication, identity, authorization, and tenancy.
- `UNRESOLVED — NON_BLOCKING FOR LANE COMPLETION; BLOCKING FOR SOURCE PUBLICATION`: source-release mechanism, canonical bootstrap URL, release format, release owner, retention, digest algorithm, and update policy.
- `UNRESOLVED — NON_BLOCKING FOR LANE COMPLETION`: verified current invocation wording/capability limits for each tool version. The common contract does not depend on those details.

## Acceptance Conditions

This contract is complete for planning review when the eight Lane C artifacts agree on invariants, reason codes, schemas, fixtures, and verification; an independent Red Team and coordinator completion review remain required before `LANE_READY`.
