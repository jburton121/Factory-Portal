# Verification Strategy

## Status and Scope

`COMPLETE_DRAFT — LANE_BLOCKED: C-BLOCK-RECHECK`; `PLANNING_ONLY`. The earlier Lane C package completed an independent Red Team review, correction recheck, and coordinator completion review. Mark's correction batch is undergoing a new independent recheck; no pass is claimed for that batch yet. This strategy still does not claim that application tests, Factory validators, live tool conformance, or executable fixtures were run.

## Verification Tiers

| Tier | Planned proof |
|---|---|
| V0 artifact | Eight files exist; source/base/posture recorded; required terms/reason codes cross-reference consistently |
| V1 static contract | Schema fields/enums/report statuses/order, stable-code set, explicit 36-cell inventory, safe-path contract, prohibited patterns, browser capability exclusions, and source-pin/URL checks |
| V2 fixture | Catalog scenarios produce expected statuses/codes/reports and forbidden-effect assertions |
| V3 conformance | Every tool/OS/mode/delivery cell preserves common contract; regression snapshots remain semantically stable |
| V4 live/manual | Supported tool-version behavior, URL/fallback retrieval, browser network/file-access inspection, accessibility of copy/blocked states, and source revalidation |

## Requirement-to-Proof Matrix

| Requirement | Primary proof |
|---|---|
| Portal/local target evidence separation | Portal-envelope reserved-field scan; local-evidence provenance check; revisioned sequence-0 proof; `FX-C-093`–`095` |
| Absolute target path and target match | Local-tool output schema; `FX-C-010`–`014`, `093`–`095`; OS matrix |
| Safe path serialization and multi-repo scope | `FX-C-073`–`077`; CR/LF/NUL/substitution/URI/traversal rejection; per-target absolute/confirmed/resolved/unique/non-overlap/containment/symlink assertions |
| Inspect before write and dry run | Ordered event assertion: validate → confirm → inspect → dry run → review; no write event before gate |
| Conflict detection/no overwrite | Conflict snapshots; empty changed-path list; synthetic file hash unchanged |
| Immutable source and identical fallback | Ref/digest checks; `FX-C-021`–`025`; URL/fallback semantic comparison |
| URL/redirect evidence | `FX-C-071`, `072`, `091`; canonical/expected/observed/final URL, redirect policy/chain, digest, and `retrieved_at` |
| Deterministic reports | Sequence-0 validation; per-report allowed status; stable evidence IDs; fixed next-action priority; `FX-C-085`, `089`, `092` |
| Browser cannot read/upload local directory | Static capability review, DOM control inventory, browser network trace, and negative interaction fixtures |
| All tools/OS/modes/delivery | Enumerated 36-cell V3 inventory plus representative fixture families |
| Mode readiness gates | `FX-C-030`–`033`; required evidence aggregation |
| Injection/secrets/remote execution/dependencies | `FX-C-040`–`045`; forbidden-effect and redaction assertions |
| Failed readiness cannot pass | `FX-C-046`; unknown/not-run/error property checks |
| Continued `PLANNING_ONLY` | Prompt/report snapshot and mutation tests; `FX-C-047`; absence of execution prompt/run actions |
| Ordering, approval, and scope | `FX-C-078`–`086`, `090`; no downstream event after missing/invalid prerequisite |
| Tool/version capability | `FX-C-060`–`062`, `087`; every minimum capability evidenced; fallback cannot bypass failure |
| Local-tool transmission authority | Disclosure/consent/retention review plus `FX-C-088`; no unapproved network event |

## Browser Prohibition Test Design

Implementation verification must demonstrate, not merely state:

1. no `<input type="file">`, directory picker, File System Access API, drag/drop file ingestion, archive upload, or local Git bridge is present in the launch flow;
2. generated network requests contain no target file content, file list, directory handle, locally resolved path, repository identity, action root, real-path evidence, or secret value; the only permitted path value is text explicitly typed by the user for prompt handoff;
3. browser permissions requested by the flow exclude local filesystem access;
4. blocked/malicious interactions cannot activate an upload or local-read path;
5. prompt copy uses only the rendered prompt model and preserves blockers/provenance/posture.

Expected evidence: static search results, component/control inventory, browser permission capture, redacted network log, and manual negative-flow record. V4 is pending implementation and must not be reported passed now.

## Determinism Properties

- Required gate status aggregation is monotonic: adding a blocker cannot improve readiness.
- Unknown, error, timeout, or not-run required checks yield `BLOCKED`.
- Reason codes, evidence, paths, conflicts, and gates have defined ordering.
- Equivalent URL and embedded payloads yield equivalent semantic prompt bodies/source identity.
- A retry retains unresolved prior blockers until evidence marks them resolved.
- Sequence 0 is always `validation`; capability, target, and source-observation evidence are all inside its digest; revisions are deterministic; `REVIEW_REQUIRED` permits only in-tool confirmation; evidence changes invalidate confirmation; and only the latest unchanged-evidence `PASS` unlocks inspection. A valid sequence-1 dry run remains mandatory before approval/write/readiness.
- Every report type uses only its allowed status and the same `exact_next` object.
- Evidence IDs derive from the canonical redacted evidence tuple; discovery order cannot change them.
- Exact-next priority is fixed; simultaneous blockers remain in `preserved_blockers`; prompt text cannot widen allowed scope.
- Secret redaction is irreversible in generated outputs.

## Static Prohibited-Pattern Review

Flag any generated bootstrap content containing opaque pipe-to-shell execution, PowerShell download-and-execute, silent overwrite/force flags, recursive deletion, automatic dependency installation, browser upload instructions, mutable source refs, execution posture upgrades, unscoped approval language, shell-interpolated paths, missing sequence-0 validation/dry run, or project-data transmission without disclosure/consent. Pattern hits require semantic review; known-safe examples may exist only inside explicitly marked prohibition/test text.

## Current Planning Checks

Run from Lane C worktree:

```powershell
git status --short --branch
git diff --check
git diff --name-only
```

Confirm exactly the eight Lane C Markdown artifacts are changed/created, source pin is `06646d789c82cff25cb0acd45372d85274d21750`, base is `9213bef7550bf2e3d9c6e94d157969ed791860d2`, and no executable/production file exists.

The correction review additionally requires exact, reproducible static checks:

- **Code check:** every required stable reason code is defined once in `FAIL_CLOSED_SCENARIOS.md` and referenced by at least one fixture or contract assertion.
- **Fixture check:** fixture IDs are unique; every Red Team scenario has an expected code/result and forbidden effect.
- **Matrix check:** exactly 36 unique `MC-` rows cover every tool × OS × mode × delivery tuple once and reference defined proof fixtures.
- **Schema check:** Portal inputs exclude local capability/path/repository/root/retrieval observations; local-tool validation outputs contain them with provenance; revisioned sequence-0 statuses, stable evidence IDs, and canonical `exact_next` exist; deprecated exact-next field names do not.
- **Path check:** all unsafe serialization classes and every locally derived per-target multi-repo absolute/locally-confirmed/resolved/unique/non-overlap/containment/symlink rule are present with codes and fixtures; `FX-C-093`–`095` prove browser separation and no validation deadlock.
- **Git diff check:** only the eight Lane C Markdown files change and `git diff --check` reports no whitespace error.

`knowledge_lint`, `stage-lint`, and `pack-lint` are not applicable because no Factory run/stage/pack exists. The earlier package's independent correction recheck and coordinator completion review passed; the current Mark-correction batch remains `C-BLOCK-RECHECK` until its new recheck passes.

## Exit Criteria

Lane C previously met the exit criteria. It temporarily returns to `LANE_BLOCKED` under `C-BLOCK-RECHECK` while Mark's source/target-evidence corrections undergo a new independent recheck and coordinator completion check. Cross-lane terminology remains explicitly assigned to planning integration.
