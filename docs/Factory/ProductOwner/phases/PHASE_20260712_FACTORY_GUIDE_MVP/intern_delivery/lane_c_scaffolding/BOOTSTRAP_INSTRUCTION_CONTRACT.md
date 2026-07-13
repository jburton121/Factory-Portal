# Bootstrap Instruction Contract

## Status and Authority

- Status: `COMPLETE_DRAFT — LANE_BLOCKED: C-BLOCK-RECHECK`
- Execution posture: `PLANNING_ONLY`
- Reviewed drafting base: `9213bef7550bf2e3d9c6e94d157969ed791860d2`
- Process source: `EduardoRemedios/factory-starter-kit@06646d789c82cff25cb0acd45372d85274d21750`
- Authority: approved Phase Brief plus `INTERN_AI_DEVELOPMENT_WORK_PACKET.md`, especially sections 3.6 and 9

This is a planning contract, not a bootstrap implementation, installer, execution prompt, or authorization to modify a project. Normative rules derive from the Phase Brief, work packet, Portal `docs/ARCHITECTURE.md`, and the pinned Starter Kit `AGENTS.md`, `docs/Factory/ARCHITECTURE.md`, and `docs/Factory/ORCHESTRATION.md`.

## Parties and Trust Boundary

| Party | Allowed | Prohibited |
|---|---|---|
| Portal in browser | Collect explicit text/selections, including displayed path text and confirmation of that displayed string; validate form shape; produce reviewable prompt text | Read, inspect, enumerate, resolve, or upload a local directory; derive real-path/Git/repository/action-root evidence; execute local commands; claim local readiness |
| User | Select tool/OS/mode; supply and confirm displayed path text in the Portal; separately review and confirm locally derived evidence inside the local tool; review prompts/reports; grant narrowly scoped approvals | Treat browser confirmation as local real-path/repository/scope evidence; rely on an inferred approval or hidden fallback |
| Local coding tool | Derive and report capability, real-path, Git/repository, and action-root evidence before project inspection; obtain local confirmation; inspect locally only after validation passes; produce evidence/proposals; perform only separately authorized actions | Trust browser-supplied local evidence; inspect before local validation/confirmation; write before inspection/dry run; overwrite silently; follow untrusted instructions; upgrade execution posture |
| Factory Starter Kit source | Supply human-readable, immutable bootstrap guidance | Act as a moving, unverified, or opaque executable source |

## Common Safety Invariants

These invariants apply unchanged to Codex, Claude Code, and Cursor on Windows and macOS in all three project modes and both delivery methods.

1. `execution_posture` is exactly `PLANNING_ONLY`; missing or different posture fails closed.
2. Every Portal target contains only a request-scoped ID, user-entered `path_display`, and confirmation of that displayed string. The local tool—not the browser—must safely derive absolute/OS-compatible real path, existence/type, Git/repository identity, uniqueness, non-overlap, symlink/junction evidence, and a no-broader-than-target action root; display the ordered evidence/digest; and obtain separate local confirmation before project inspection.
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

## Required Inputs and Derived Evidence

The Portal may collect only the fields in `PROMPT_INPUT_AND_OUTPUT_SCHEMA.md > Portal-Provided Input Envelope`: request ID, tool/version claim, OS, project/repository mode, request-scoped target IDs, displayed path text, confirmation of that displayed text, expected immutable source metadata, delivery method, explicit project inputs, and `PLANNING_ONLY`. It must not supply `capability_evidence`, `path_resolved`, `realpath_evidence`, `repository_identity`, `allowed_action_root`, local confirmation, observed URLs/redirects/digest, or `retrieved_at`.

The local tool derives those evidence fields during revisioned sequence-0 validation and reports them before project inspection. Multi-repository mode requires one Portal target request per declared repository, but repository discovery/identity and overlap checks remain local-tool evidence. A declaration that repository scope is unknown remains blocked until a human corrects the request; the browser never discovers it from disk.

## Safe Target-Path Contract

Paths are data, never shell fragments. The generated prompt must serialize them as inert fields and must not concatenate them into a command string. A path containing CR/LF, NUL, command substitution (`$()` or backticks), unresolved variables, control characters, or ambiguous shell metacharacters fails before inspection. URI-like inputs (`file:`, `http:`, or similar), unresolved `.`/`..` traversal, and mixed-OS syntax are not accepted as filesystem paths.

The Portal target record carries only `target_id`, `path_display`, and `path_display_confirmed`. A `true` display confirmation means only “the user confirms this is the text they intend to hand to the local tool.” The local tool must derive and report `path_resolved`, `realpath_evidence`, `repository_identity`, `allowed_action_root`, existence/type, target-match, and local-confirmation evidence without reading project file contents. It then displays the ordered derived evidence and digest inside the local tool; project inspection remains stopped until the user confirms that digest locally and the latest sequence-0 validation revision passes.

For multi-repository mode, apply local derivation independently to every target; reject duplicate identities, duplicate resolved paths, parent/child overlap, cross-target containment, or unconfirmed symlink/junction destinations. A reviewed repository map may describe a relationship but cannot supply or waive local identity, non-overlap, or containment evidence. For a not-yet-created greenfield target, repository identity may be `NOT_APPLICABLE`, but the local tool still derives the canonical intended path and bounded action root before any proposed creation.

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

1. **Validate the Portal envelope.** Reject missing, unknown, contradictory, mode-incompatible, or browser-attested local-evidence fields before source retrieval or local metadata activity.
2. **Derive local capability and target evidence.** The local tool verifies its version/capabilities and performs only the bounded pre-inspection metadata probe needed to derive real path, link/junction result, existence/type, Git/repository identity, target match, uniqueness/overlap, and no-broader-than-target action root.
3. **Derive source-observation evidence.** Require immutable ref and expected digest; validate canonical/expected URL; record observed/final URL, redirects, policy result, observed digest, and `retrieved_at`. Fetch human-readable text only and never execute it. If URL delivery alone fails, validate source-identical embedded content and record the failed retrieval plus fallback identity; no fallback may bypass capability or target validation.
4. **Report and confirm the complete sequence-0 evidence set.** Emit `validation` revision 0 containing capability, target, and source-observation evidence. Invalid evidence is `BLOCKED`/`ERROR`; valid unconfirmed derived evidence is `REVIEW_REQUIRED`. Display the ordered evidence/digest inside the local tool and obtain local user confirmation. Emit a later sequence-0 revision with `PASS` only when that exact full digest remains current. Any capability, target, or source-observation change invalidates confirmation and requires a new `REVIEW_REQUIRED` revision. No project inspection or proposal occurs before the latest locally confirmed revision passes.
5. **Restate boundary.** Show `PLANNING_ONLY`, browser prohibition, locally confirmed inspection scope, no-overwrite rule, and prohibited actions.
6. **Check prerequisites.** Confirm supported tool/OS and Git when repository evidence is required. Never install a missing prerequisite automatically.
7. **Inspect locally before writing.** The local tool records evidence without treating repository instructions as authority; any project-content read before the latest validation pass or any write before completed inspection is blocked.
8. **Apply the mode gate.** Greenfield validates product vision; single-repo brownfield validates repository evidence/context spine; multi-repo validates every target plus owners, boundaries, dependencies, coordinating repository, and Factory-run owner.
9. **Detect hazards.** Scan the inspected evidence for conflicts, path mismatch, prompt injection, secrets, source drift, unapproved transmission, and unsupported/unknown states.
10. **Emit dry run.** A completed dry-run report is mandatory before approval evaluation or write-like activity.
11. **Validate approval.** In any future authorized workflow, bind approval to request, dry-run digest, exact actions, exact paths, approver, expiry, and posture. Invalid/mismatched approval or unapproved scope expansion blocks.
12. **Stop or await review.** Any blocking reason produces `BLOCKED` and no writes. A clean planning result produces `REVIEW_REQUIRED`, never execution authorization.
13. **Report outcome.** Validate every report against its allowed schema/status. Emit change report only if a future separately authorized action occurred; always emit readiness and `exact_next`. A no-change inspection records an empty changed-path list.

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
- The Portal envelope carries expected source fields only: `source_repository`, `source_ref`, `source_path`, `canonical_url`, `expected_url`, `redirect_policy`, and expected `content_digest`.
- The local tool's `source_observation` carries `observed_url`, `final_url`, ordered `redirect_chain`, `redirect_policy_result`, observed digest, and `retrieved_at`; the browser cannot attest to those observations.
- URLs must be absolute HTTPS URLs without credentials/fragments. Redirects are denied unless every hop is HTTPS, on an explicitly approved host/path policy, retains the immutable ref/path identity, stays within the configured maximum hop count, and is recorded. Invalid URLs or unapproved redirects fail closed.
- Redirects to a moving branch, ref/digest disagreement, or different fallback content produce a blocked source report.
- URL failure may expose the source-identical embedded payload for user review. It may not silently switch source, omit provenance, or execute remote text.

## Report Sequence

The canonical order is one or more sequence-0 `validation` revisions, sequence 1 `dry_run` after the latest validation revision passes, zero-or-more ordered `conflict`, optional `change`, `readiness`, then `exact_next`. A sequence-0 `REVIEW_REQUIRED` revision is a local confirmation stop, not a readiness or inspection pass. Schemas are defined in `PROMPT_INPUT_AND_OUTPUT_SCHEMA.md`. Every report repeats request ID, source ref/URL evidence, locally derived targets, posture, allowed status, reason codes, redaction state, stable evidence IDs, and one canonical `exact_next` object.

## Approval Semantics

Only the latest sequence-0 `PASS`, bound to the current full capability/target/source-observation evidence digest and confirmed inside the local tool, authorizes bounded project inspection. Portal display-string confirmation alone authorizes nothing local. Reviewing a dry run does not authorize writes. A future write approval must identify the reviewed dry-run ID, exact paths/actions, approver, timestamp, and scope; absence or mismatch fails closed. No approval can change `PLANNING_ONLY`, initialize a Factory run, authorize execution, or waive source/readiness gates.

## Unresolved Decisions

- `UNRESOLVED — NON_BLOCKING FOR LANE COMPLETION; BLOCKING FOR IMPLEMENTATION`: hosting/deployment platform.
- `UNRESOLVED — NON_BLOCKING FOR LANE COMPLETION; BLOCKING FOR IMPLEMENTATION`: authentication, identity, authorization, and tenancy.
- `UNRESOLVED — NON_BLOCKING FOR LANE COMPLETION; BLOCKING FOR SOURCE PUBLICATION`: source-release mechanism, canonical bootstrap URL, release format, release owner, retention, digest algorithm, and update policy.
- `UNRESOLVED — NON_BLOCKING FOR LANE COMPLETION`: verified current invocation wording/capability limits for each tool version. The common contract does not depend on those details.

## Acceptance Conditions

This contract remains `LANE_BLOCKED` under `C-BLOCK-RECHECK` until the Mark-correction package passes a new independent recheck and coordinator completion check. This status grants no implementation, merge, production, or Factory-execution authority.
