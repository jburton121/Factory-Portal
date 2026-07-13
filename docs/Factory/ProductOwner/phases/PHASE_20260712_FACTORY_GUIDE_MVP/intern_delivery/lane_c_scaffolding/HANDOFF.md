# PORTAL-C Handoff

## Status

`LANE_READY`

The eight-file package and Mark's correction batch passed independent correction rechecks and coordinator completion reviews. The sequence-order and durable-evidence residuals are resolved. `LANE_READY` means ready for cross-lane planning only. The posture remains `PLANNING_ONLY`; no merge, implementation, production, or Factory-execution approval is inferred.

## Scope Completed

- Defined the common Portal-to-local-tool bootstrap contract and trust boundary.
- Defined exact prompt inputs, output reports, stable ordering, redaction, and deterministic semantics.
- Covered Codex, Claude Code, and Cursor across Windows/macOS, all three project modes, and URL/source-identical fallback delivery.
- Defined stable fail-closed reason codes, threat controls, representative fixture specifications, and verification hooks.
- Added canonical/expected/observed/final URL and redirect/retrieval evidence, safe multi-target path serialization/scope controls, ordering/approval/report/scope codes, and tool capability gates.
- Separated Portal-provided target display text/confirmation from local-tool-derived capability, real-path, repository identity, action-root, local confirmation, and retrieval-observation evidence; revisioned sequence-0 validation prevents browser filesystem claims and validation deadlock.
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
- Only the latest locally confirmed sequence-0 `PASS`, bound to the current full capability/target/source-observation evidence digest, authorizes bounded project inspection; Portal display confirmation alone grants no local authority, and this planning work grants no write or overwrite authority.
- Sequence 0 is always validation; dry run is required before approval/write/readiness; all reports use one `exact_next` object and allowed per-type statuses.
- Sequence-0 validation may emit deterministic revisions: local derivation reports `REVIEW_REQUIRED`, confirmation occurs inside the local tool, and only the latest unchanged-evidence revision may `PASS` and unlock project inspection.
- Embedded fallback repairs source delivery only and never repairs missing tool/version safety capabilities.
- Evidence IDs derive deterministically from canonical redacted tuples, and exact-next selection follows a fixed priority while preserving simultaneous blockers.
- No local-tool network/locality behavior is assumed; project-data transmission requires reviewed disclosure, consent, destination/data scope, and retention controls.

## Assumptions

- A future approved release can provide a human-readable immutable bootstrap artifact and digest.
- Supported tool versions can accept the same reviewable prompt contract even if invocation wording differs.
- Lane A and Lane B may refine user-facing terminology/state presentation without weakening Lane C invariants.

## Blocking Issues

No open `BLOCKS_LANE` issue remains. `C-BLOCK-RECHECK` is resolved by the passing independent Mark-correction recheck and coordinator completion review recorded below.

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
- Earlier independent correction recheck: PASS — no remaining P1/P2 issue or regression in the pre-Mark package; schema, path, protocol, determinism, capability, privacy, 36-cell coverage, fixture, boundary, and format checks passed.
- Coordinator completion review: PASS for the pre-Mark package and for the current Mark-correction batch; `C-BLOCK-RECHECK` is resolved.
- Stable-code validation: PASS — 43 definitions, 43 unique; `LOCAL_EVIDENCE_PROVENANCE_INVALID` covers browser-attested local evidence; zero duplicates.
- Fixture validation: PASS — 68 unique fixture definitions; original correction fixtures `FX-C-071`–`FX-C-092` and Mark-correction fixtures `FX-C-093`–`FX-C-095` have expected result and forbidden-effect columns.
- Matrix validation: PASS — exactly 36 unique tuples, zero missing/extra combinations, and zero undefined proof references.
- Schema validation: PASS — Portal input fields and local-tool evidence fields are separate; locally observed URL/retrieval, capability, realpath, repository, action-root, local-confirmation, validation-revision, report-status, evidence-ID, and `exact_next` fields are defined; zero deprecated `exact_next_action`/`exact_next_prompt` fields.
- Path validation: PASS — CR/LF, NUL, substitution, metacharacter, URI/traversal, displayed-text confirmation, local derivation/confirmation, absolute, resolved, unique, non-overlap, containment, and symlink controls are present with reason codes and fixtures.
- Privacy validation: PASS — tool/network behavior is not assumed; disclosure, consent, retention review, and unapproved-transmission failure are specified and fixture-backed.
- Changed-path validation: PASS — exactly eight changed/created files, all under the Lane C owned path; zero outside-lane paths.
- `git diff --check`: PASS on 2026-07-13 with no whitespace errors.
- Direct whitespace scan: PASS — zero trailing-whitespace findings across all eight artifacts.
- Factory validators: not run/not applicable; no Factory run, stage, or pack exists.

## Red Team Findings and Corrections

1. **`C-RT-001` — Schema/source URL:** added canonical, expected, observed, and final URL; redirect chain/policy/evidence; consistent `retrieved_at`; `SOURCE_URL_INVALID`/`SOURCE_REDIRECT_UNAPPROVED`; positive/negative redirect fixtures.
2. **`C-RT-002` — Safe path serialization:** rejected newline/NUL/substitution/control/URI/traversal ambiguity; required absolute/confirmed/resolved/unique/non-overlap/containment/symlink evidence for every target, including every multi-repo target; added path codes/fixtures.
3. **`C-RT-003` — Missing fail-closed states:** added required-field, mode, confirmation, ordering, dry-run, approval, malformed-report, and scope-expansion codes with stop/evidence/recovery/fixtures.
4. **`C-RT-004` — Report determinism:** added sequence-0 validation, per-report statuses, stable evidence-ID generation, one `exact_next` shape, fixed next-action priority, and simultaneous-blocker preservation.
5. **`C-RT-005` — Tool capability:** added version-specific minimum capability checklist and `TOOL_CAPABILITY_UNVERIFIED`; clarified fallback is delivery-only.
6. **`C-RT-006` — Privacy:** removed implicit local-only assumptions; required network/transmission disclosure, consent, destination/data-scope and retention review; added fail-closed code/fixture.
7. **`C-RT-007` — Coverage inventory:** added 36 explicit conformance cells linked to defined reusable proof fixtures plus distinct ordering/approval/contradiction/multi-blocker/scope-widening fixtures.

## Durable Review Evidence

| Review ID | Review type | Reviewer/session identity | Date | Finding IDs | Correction commit | Recheck method and result | Evidence reference |
|---|---|---|---|---|---|---|---|
| `C-REV-RT-20260713` | Independent Red Team and correction recheck | Codex agent session `/root/portal_b_outline` | 2026-07-13 | `C-RT-001`–`C-RT-007` (the seven rows in **Red Team Findings and Corrections**) | `26dfd53e69210d2972299f37611e93caebcbf4f4` | Re-ran URL/retrieval/redirect, safe-path/multi-repo, protocol-code, report-determinism, capability/fallback, privacy, 36-cell matrix, fixture, boundary, and format checks; `PASS` with no remaining P1/P2 issue or regression. | This file: **Verification** and **Red Team Findings and Corrections**; `VERIFICATION_STRATEGY.md`; PR #13 at the correction commit. |
| `C-REV-COORD-20260713` | Coordinator completion review | Codex coordinator session `/root` | 2026-07-13 | `C-RT-001`–`C-RT-007`; Lane C completion gate | `26dfd53e69210d2972299f37611e93caebcbf4f4` | Confirmed the independent `PASS`, eight-file boundary, common safety contract, explicit unresolved implementation/source-publication decisions, and planning-only authority; `ACCEPTED_FOR_CROSS_LANE_PLANNING`. | This file: **Status**, **Blocking Issues**, **Verification**, and **Cross-Lane Dependencies**; `VERIFICATION_STRATEGY.md > Exit Criteria`. |
| `C-REV-MARK-20260713-01` | Mark correction batch and independent recheck | Mark review message supplied by Jack to coordinator session `/root`; independent recheck by Codex agent session `/root/portal_b_outline` | 2026-07-13 | `MARK-C-004`, `MARK-C-005`, `MARK-ALL-006`; residuals `C-RC-001`, `C-RC-002` | `a62483b4b2212a399db72d4edf1c7495e0dd1886` | Rechecked Portal/local field ownership, sequence-0 ordering, source observations, confirmation authority, 43 reason codes, 68 fixtures, 36 matrix cells, status synchronization, review evidence, path boundary, and format. Result `CHANGES_REQUIRED`: sequence 0 could pass before source observations, approval wording was ambiguous, and the current Mark review chain was not yet durable. | This row durably records the supplied Mark review without claiming a GitHub review thread; this file at the next correction commit, `BOOTSTRAP_INSTRUCTION_CONTRACT.md > Ordered Bootstrap Protocol`, and `VERIFICATION_STRATEGY.md`. |
| `C-REV-MARK-20260713-02` | Final independent Mark-correction recheck | Codex agent session `/root/portal_b_outline`, commissioned by coordinator session `/root` | 2026-07-13 | `MARK-C-004`, `MARK-C-005`, `MARK-ALL-006`; residuals `C-RC-001`, `C-RC-002` | `fcdb1e0f90a9876c0d0bd09937b9844334c51e8a` | Rechecked source observations before sequence-0 confirmation/PASS, full-evidence digest invalidation, local-only approval, Portal/local evidence separation, 43 reason codes, 68 fixtures, 36 matrix cells, status synchronization, exact path boundary, and format. Result `PASS` with no remaining finding or prior-safety regression. | Independent recheck returned to coordinator on 2026-07-13; `BOOTSTRAP_INSTRUCTION_CONTRACT.md` Ordered Bootstrap Protocol and Approval Semantics; `PROMPT_INPUT_AND_OUTPUT_SCHEMA.md`; `FAIL_CLOSED_SCENARIOS.md`; `FX-C-094`; this durable table. |
| `C-REV-COORD-MARK-20260713` | Coordinator review of Mark correction batch | Codex coordinator session `/root` | 2026-07-13 | `MARK-C-004`, `MARK-C-005`, `MARK-ALL-006`, `C-RC-001`, `C-RC-002`; resolved blocker `C-BLOCK-RECHECK` | `fcdb1e0f90a9876c0d0bd09937b9844334c51e8a` | Reviewed the independent final `PASS`; confirmed all eight artifacts synchronize on `LANE_READY`, Portal inputs do not assert local evidence, the complete locally derived evidence digest precedes confirmation/PASS, browser authority remains prohibited, and changes stay inside the exact planning-only path set. Result `ACCEPTED_FOR_CROSS_LANE_PLANNING`. | This file: **Status**, **Blocking Issues**, **Verification**, and this durable evidence table; `VERIFICATION_STRATEGY.md`; schema/protocol evidence references in the independent row. |

## Cross-Lane Dependencies

- Lane A: canonical user-facing entry-gate wording, provenance metadata, fact/inference/unresolved taxonomy, and content terminology.
- Lane B: visible blocked/error/recovery/stale-source/readiness states, accessible prompt-copy behavior, and safe user confirmation presentation.
- Integration: reconcile state names and ensure every content/UX rule maps to a reason code, report field, fixture, and verification hook.

## Reviewer Decisions Requested

1. Integration: reconcile Lane A gate/source terms and Lane B visible states with Lane C reason codes and report fields without weakening fail-closed behavior.
2. Mark: review any integration decision that changes scope or human authority; do not treat technical completeness as merge or execution approval.
3. Future authorized implementation planning: resolve the explicitly listed hosting, authentication, source-publication, and current tool-version decisions before making implementation claims.
