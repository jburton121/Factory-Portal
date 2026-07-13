# PORTAL-C Handoff

## Status

`LANE_READY`

The eight planning drafts were corrected after an independent Red Team `CHANGES_REQUIRED` review. An independent correction recheck passed, and the coordinator completion review confirmed the Lane C quality bar. `LANE_READY` means ready for cross-lane planning integration only; it is not merge, implementation, production, or Factory-execution approval.

## Scope Completed

- Defined the common Portal-to-local-tool bootstrap contract and trust boundary.
- Defined exact prompt inputs, output reports, stable ordering, redaction, and deterministic semantics.
- Covered Codex, Claude Code, and Cursor across Windows/macOS, all three project modes, and URL/source-identical fallback delivery.
- Defined stable fail-closed reason codes, threat controls, representative fixture specifications, and verification hooks.
- Added canonical/expected/observed/final URL and redirect/retrieval evidence, safe multi-target path serialization/scope controls, ordering/approval/report/scope codes, and tool capability gates.
- Instantiated an explicit 36-cell tool × OS × mode × delivery inventory and adversarial correction fixtures.
- Removed assumptions about local-tool network behavior and required disclosure, consent, retention review, and fail-closed handling for project-data transmission.
- Preserved `PLANNING_ONLY`, browser local-directory prohibition, inspect-before-write, dry run, conflict stop/no silent overwrite, source pinning, and truthful readiness.

## Outputs

- `BOOTSTRAP_INSTRUCTION_CONTRACT.md` — parties, invariants, protocol, gates, source/fallback, reports, and approval semantics.
- `PROMPT_INPUT_AND_OUTPUT_SCHEMA.md` — exact input envelope, prompt sections, report envelopes, specialized outputs, determinism, and privacy.
- `TOOL_AND_PROJECT_MODE_MATRIX.md` — orthogonal definition and conformance rules for all 36 supported combinations.
- `FAIL_CLOSED_SCENARIOS.md` — stable reason codes, stop points, evidence, recovery, and prohibited fallback.
- `SECURITY_AND_PRIVACY_NOTES.md` — trust zones, threat model, privacy rules, and acceptance hooks.
- `FIXTURE_CATALOG.md` — non-executable positive, negative, adversarial, and browser-boundary fixture specifications.
- `VERIFICATION_STRATEGY.md` — V0–V4 proof plan, requirement mapping, deterministic properties, and lane checks.
- `HANDOFF.md` — review status, blockers, dependencies, and requested decisions.

## Source Versions

- Factory Starter Kit: `https://github.com/EduardoRemedios/factory-starter-kit` at `06646d789c82cff25cb0acd45372d85274d21750`.
- Portal drafting base: `9213bef7550bf2e3d9c6e94d157969ed791860d2`.
- Phase Brief: `docs/Factory/ProductOwner/phases/PHASE_20260712_FACTORY_GUIDE_MVP/PHASE_BRIEF.md`, approved for PORTAL-A/B/C planning and `PLANNING_ONLY`.
- Theo feature review: absent/deferred; no approval inferred.

## Decisions Made

- One common contract governs every tool variant; tool-specific wording cannot change authority or safety.
- All 36 tool/OS/mode/delivery cells require conformance, with risk-based representative fixtures rather than copied fixtures.
- URL and fallback payloads must be source-identical by immutable identity/digest.
- Required-gate unknown/error/not-run states are blocked; planning success is `REVIEW_REQUIRED`, never execution-ready.
- Reports use stable reason codes and deterministic field/list ordering.
- Path confirmation authorizes inspection only; this planning work grants no write or overwrite authority.
- Sequence 0 is always validation; dry run is required before approval/write/readiness; all reports use one `exact_next` object and allowed per-type statuses.
- Embedded fallback repairs source delivery only and never repairs missing tool/version safety capabilities.
- Evidence IDs derive deterministically from canonical redacted tuples, and exact-next selection follows a fixed priority while preserving simultaneous blockers.
- No local-tool network/locality behavior is assumed; project-data transmission requires reviewed disclosure, consent, destination/data scope, and retention controls.

## Assumptions

- A future approved release can provide a human-readable immutable bootstrap artifact and digest.
- Supported tool versions can accept the same reviewable prompt contract even if invocation wording differs.
- Lane A and Lane B may refine user-facing terminology/state presentation without weakening Lane C invariants.

## Blocking Issues

- None for Lane C planning completion.

## Non-Blocking Issues

- `DOES NOT BLOCK LANE COMPLETION; BLOCKS IMPLEMENTATION`: hosting/deployment decision unresolved.
- `DOES NOT BLOCK LANE COMPLETION; BLOCKS IMPLEMENTATION`: authentication/identity/authorization/tenancy unresolved.
- `DOES NOT BLOCK LANE COMPLETION; BLOCKS SOURCE PUBLICATION`: source-release mechanism, canonical bootstrap URL, release format/owner, digest/signing, retention, and update policy unresolved.
- `DOES NOT BLOCK LANE COMPLETION; BLOCKS IMPLEMENTATION CLAIMS`: current tool-version invocation and capability validation pending.
- `DOES NOT BLOCK LANE COMPLETION; BLOCKS PRODUCTION/FACTORY EXECUTION`: Theo review, Factory planning pack, execution authorization, and human Go absent.

## Verification

- Mandatory Portal context re-read in `AGENTS.md` order at base `9213bef7550bf2e3d9c6e94d157969ed791860d2`: completed.
- Pinned Starter Kit context re-read in required order at `06646d789c82cff25cb0acd45372d85274d21750`: completed.
- Initial independent Red Team: `CHANGES_REQUIRED`; all enumerated corrections were applied.
- Independent correction recheck: PASS — no remaining P1/P2 issue or regression; schema, path, protocol, determinism, capability, privacy, 36-cell coverage, fixture, boundary, and format checks passed.
- Coordinator completion review: PASS — all Lane C required outputs and quality-bar controls are present; unresolved implementation/source-publication decisions remain explicitly classified below and cross-lane terminology remains an integration task.
- Stable-code validation: PASS — 42 definitions, 42 unique; all 19 Red Team-required new codes present; zero duplicates.
- Fixture validation: PASS — 65 unique fixture definitions; all 22 correction fixtures `FX-C-071`–`FX-C-092` present with expected result and forbidden-effect columns; all 19 correction codes mapped.
- Matrix validation: PASS — exactly 36 unique tuples, zero missing/extra combinations, and zero undefined proof references.
- Schema validation: PASS — all required URL/retrieval, validation, report-status, evidence-ID, `exact_next`, realpath, and action-root fields present; zero deprecated `exact_next_action`/`exact_next_prompt` fields.
- Path validation: PASS — CR/LF, NUL, substitution, metacharacter, URI/traversal, absolute, confirmed, resolved, unique, non-overlap, containment, and symlink controls present with reason codes and fixtures.
- Privacy validation: PASS — tool/network behavior is not assumed; disclosure, consent, retention review, and unapproved-transmission failure are specified and fixture-backed.
- Changed-path validation: PASS — exactly eight changed/created files, all under the Lane C owned path; zero outside-lane paths.
- `git diff --check`: PASS on 2026-07-13 with no whitespace errors.
- Direct whitespace scan: PASS — zero trailing-whitespace findings across all eight artifacts.
- Factory validators: not run/not applicable; no Factory run, stage, or pack exists.

## Red Team Findings and Corrections

1. **Schema/source URL:** added canonical, expected, observed, and final URL; redirect chain/policy/evidence; consistent `retrieved_at`; `SOURCE_URL_INVALID`/`SOURCE_REDIRECT_UNAPPROVED`; positive/negative redirect fixtures.
2. **Safe path serialization:** rejected newline/NUL/substitution/control/URI/traversal ambiguity; required absolute/confirmed/resolved/unique/non-overlap/containment/symlink evidence for every target, including every multi-repo target; added path codes/fixtures.
3. **Missing fail-closed states:** added required-field, mode, confirmation, ordering, dry-run, approval, malformed-report, and scope-expansion codes with stop/evidence/recovery/fixtures.
4. **Report determinism:** added sequence-0 validation, per-report statuses, stable evidence-ID generation, one `exact_next` shape, fixed next-action priority, and simultaneous-blocker preservation.
5. **Tool capability:** added version-specific minimum capability checklist and `TOOL_CAPABILITY_UNVERIFIED`; clarified fallback is delivery-only.
6. **Privacy:** removed implicit local-only assumptions; required network/transmission disclosure, consent, destination/data-scope and retention review; added fail-closed code/fixture.
7. **Coverage inventory:** added 36 explicit conformance cells linked to defined reusable proof fixtures plus distinct ordering/approval/contradiction/multi-blocker/scope-widening fixtures.

## Cross-Lane Dependencies

- Lane A: canonical user-facing entry-gate wording, provenance metadata, fact/inference/unresolved taxonomy, and content terminology.
- Lane B: visible blocked/error/recovery/stale-source/readiness states, accessible prompt-copy behavior, and safe user confirmation presentation.
- Integration: reconcile state names and ensure every content/UX rule maps to a reason code, report field, fixture, and verification hook.

## Reviewer Decisions Requested

1. Integration: reconcile Lane A gate/source terms and Lane B visible states with Lane C reason codes and report fields without weakening fail-closed behavior.
2. Mark: review any integration decision that changes scope or human authority; do not treat technical completeness as merge or execution approval.
3. Future authorized implementation planning: resolve the explicitly listed hosting, authentication, source-publication, and current tool-version decisions before making implementation claims.
