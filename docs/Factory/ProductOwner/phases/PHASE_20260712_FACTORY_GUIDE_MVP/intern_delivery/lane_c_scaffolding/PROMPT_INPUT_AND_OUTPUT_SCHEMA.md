# Prompt Input and Output Schema

## Status

`COMPLETE_DRAFT — LANE_BLOCKED: C-BLOCK-RECHECK`; `PLANNING_ONLY`. This is a language-neutral planning schema, not executable validation code. Normative authority is the Phase Brief, work packet sections 3.6/9, and `BOOTSTRAP_INSTRUCTION_CONTRACT.md`.

## Portal-Provided Input Envelope

These are the only values the Portal may provide to the local tool. They come from explicit user text/selections or canonical public source metadata. The Portal cannot populate or attest to local filesystem, Git, repository, real-path, action-root, capability, or retrieval-observation evidence. Unknown fields may be preserved under `extensions` but cannot alter authority or safety rules; reserved local-evidence field names in the Portal envelope fail with `LOCAL_EVIDENCE_PROVENANCE_INVALID`.

| Field | Type / allowed values | Required rule |
|---|---|---|
| `schema_version` | fixed version string | Required; unknown major version -> `SCHEMA_UNSUPPORTED` |
| `request_id` | non-secret stable identifier | Required and repeated in every output |
| `tool` | `codex`, `claude_code`, `cursor` | Required; other -> `TOOL_UNSUPPORTED` |
| `tool_version` | user-selected or user-entered version/build identifier | Required as a claimed input; the local tool must derive capability evidence before inspection |
| `operating_system` | `windows`, `macos` | Required; other -> `OS_UNSUPPORTED` |
| `project_mode` | `greenfield`, `brownfield_single`, `brownfield_multi` | Required |
| `repository_mode` | `none_yet`, `single`, `multi` | Required and consistent with `project_mode` |
| `targets` | ordered target-record list | Exactly one for single-repo; one per repository for multi-repo; greenfield follows declared repository mode |
| `target.target_id` | stable request-scoped identifier | Required and unique; used to correlate local evidence without trusting a path-derived identity |
| `target.path_display` | user-entered string | Required, non-empty, safely serializable, shown back unchanged |
| `target.path_display_confirmed` | boolean | Records only that the user confirmed the displayed string; it is not real-path, existence, repository, or scope evidence |
| `source_repository` | canonical repository identifier | Required |
| `source_ref` | immutable commit/release | Required; branch-only -> `SOURCE_REF_MUTABLE` |
| `source_path` | human-readable instruction path | Required |
| `canonical_url` | approved immutable human-readable URL | Required for release contract; absolute HTTPS, no credentials/fragments |
| `expected_url` | URL requested by envelope | Required for URL delivery; must match canonical policy |
| `redirect_policy` | approved hosts/paths, max hops, immutable-ref rule | Required for URL delivery |
| `content_digest` | expected algorithm plus digest | Required for URL/fallback identity; observed digest is local-tool evidence |
| `delivery_method` | `versioned_url`, `embedded_fallback` | Required |
| `embedded_payload` | text or absent | Required only for fallback; digest must match |
| `execution_posture` | exactly `PLANNING_ONLY` | Required; any other value -> `POSTURE_INVALID` |
| `explicit_inputs` | greenfield vision or known project facts | Required as applicable; never populated from invention |
| `extensions` | inert key/value metadata | Optional; cannot override required fields |

Windows display examples include `C:\work\product`; macOS display examples begin with `/`, such as `/Users/name/work/product`. The Portal may reject empty, visibly relative, mixed-OS, or unsafely serializable text, but that is form validation only. CR/LF, NUL, control characters, command substitution, unresolved variables, backticks, ambiguous shell metacharacters, URI-like input, and unresolved traversal fail safe serialization. Tilde/symlink/junction resolution, existence checks, repository discovery, identity, overlap, and containment are exclusively local-tool validations.

## Local-Tool Validation Evidence — Never Portal Inputs

The local tool derives and reports these fields during sequence-0 validation without reading project file contents or proposing changes. A pre-inspection metadata probe may parse the path, query filesystem link/type metadata, and query Git root/identity metadata only; it must not enumerate project contents, open project files, scan secrets, or inspect implementation evidence.

| Field | Local derivation and rule |
|---|---|
| `capability_evidence` | Local tool/version checklist with evidence IDs; every minimum capability must pass before inspection. |
| `local_targets[].target_id` | Exact correlation to the Portal-provided request target. |
| `local_targets[].path_display` | Exact echoed user text; mismatch with the envelope is invalid. |
| `local_targets[].path_resolved` | Locally derived absolute comparison path or explicit unresolved result. |
| `local_targets[].realpath_evidence` | Safe evidence ID for symlink/junction/real-path derivation; never supplied by the browser. |
| `local_targets[].repository_identity` | Locally derived stable Git/repository identity for brownfield, or `NOT_APPLICABLE` for a valid not-yet-created greenfield target. |
| `local_targets[].allowed_action_root` | Locally derived resolved target root; it cannot be broader than the resolved target and is not write approval. |
| `local_targets[].path_matches_display` | Local comparison result between the user-confirmed display path and derived target. |
| `local_targets[].target_exists` | Local existence/type result appropriate to the selected project mode. |
| `local_confirmation.evidence_digest` | Digest over the ordered derived target evidence displayed inside the local tool. |
| `local_confirmation.confirmed` | User confirmation performed inside the local tool after derived evidence is displayed; browser confirmation cannot populate it. |
| `local_confirmation.confirmed_at` | Local-tool UTC observation metadata; excluded from semantic equality. |
| `source_observation` | Locally observed URL, final URL, redirect chain/result, observed digest, and `retrieved_at`; none is Portal-attested evidence. |

### Sequence-0 validation revisions and deadlock prevention

1. Revision 0 validates the Portal envelope and derives the complete local capability, target, and source-observation evidence set. Invalid form/provenance stops with `BLOCKED` or `ERROR` and no inspection.
2. If derived evidence is valid but not yet confirmed locally, sequence 0 emits `REVIEW_REQUIRED`, displays the ordered evidence/digest, and sets `exact_next` to local confirmation. No project inspection or proposed change is allowed.
3. After the user confirms that exact full evidence digest inside the local tool, sequence 0 emits the next deterministic `validation_revision` with `PASS`. Any capability, target, retrieval, redirect, fallback, or digest change invalidates the confirmation and returns to `REVIEW_REQUIRED`.
4. Only the latest sequence-0 revision with `PASS` unlocks local project inspection. This revision mechanism prevents a validation deadlock without asking the Portal to know local facts.

## Generated Prompt Sections

The copyable prompt uses this fixed order:

1. contract/schema version and request ID;
2. explicit `PLANNING_ONLY` posture and prohibited actions;
3. selected tool/version, required local capability checks, OS, and project/repository mode;
4. every target ID, displayed path, display-string confirmation, and explicit instruction for the local tool to derive/report real path, repository identity, action root, and local confirmation before inspection;
5. immutable expected source identity, canonical/expected URL, redirect policy, delivery method, and expected digest, plus required locally observed retrieval evidence;
6. browser/local-tool trust boundary;
7. inspection scope and mode-specific gate;
8. hazard checks and no-overwrite rule;
9. dry-run/report requirements;
10. stop conditions and stable reason codes;
11. exact required next output.

The prompt must not contain an executable remote-install command, hidden write approval, secret value, or instruction to upload local content.

## Common Output Envelope

| Field | Rule |
|---|---|
| `schema_version`, `report_type`, `request_id` | Always present; missing required field -> `REQUIRED_FIELD_MISSING` |
| `sequence` | Integer; deterministic within request |
| `validation_revision` | Required for `validation`; starts at 0 and increments only when sequence-0 evidence/confirmation changes |
| `status` | Must be allowed for the report type below; other/malformed -> `REPORT_MALFORMED` |
| `reason_codes` | Sorted stable-code list; empty list is explicit |
| `source_identity` | Repository, immutable ref/path, canonical/expected/observed/final URL, redirect chain/policy result, digest, and `retrieved_at` |
| `targets` | Ordered local-tool-derived display/resolved/local-confirmation/identity/root/realpath records; no unrelated paths and no browser-attested local evidence |
| `execution_posture` | Always `PLANNING_ONLY` |
| `facts`, `inferences`, `unresolved` | Separate, deterministically sorted arrays |
| `evidence` | Ordered stable IDs with safe description and provenance; no secret values |
| `redactions` | Count and safe classifications; never recovered values |
| `exact_next` | One object with `priority`, `action_code`, `action_text`, `prompt_text`, and `preserved_blockers`; same field name/shape in every report |

## Report Types, Sequence, and Allowed Status

| Report type | Sequence rule | Allowed status |
|---|---|---|
| `validation` | Sequence exactly 0; one or more deterministic revisions before inspection | `PASS`, `REVIEW_REQUIRED`, `BLOCKED`, `ERROR` |
| `dry_run` | Exactly 1 after validation pass | `REVIEW_REQUIRED`, `BLOCKED`, `ERROR` |
| `conflict` | 2..n, sorted by conflict ID/path | `BLOCKED` |
| `change` | After conflicts and before readiness, or explicit omitted marker | `PASS`, `NOT_RUN`, `BLOCKED`, `ERROR` |
| `readiness` | After change/omitted marker | `REVIEW_REQUIRED`, `BLOCKED`, `ERROR` |
| `exact_next` | Final sequence | `REVIEW_REQUIRED`, `BLOCKED`, `ERROR` |

Missing final passing `validation`, missing dry run, out-of-order sequence/revision, invalid status, or missing required report fields yields `REPORT_MALFORMED` in a terminal validation/error envelope and no inspection or write-like action.

## Stable Evidence IDs and Next-Action Priority

Evidence is first sorted by `(evidence_type, source_identity, safe_location, observation_code)`. Its stable ID is `E-<TYPE>-<first12(SHA-256(canonical redacted tuple))>`; identical safe evidence yields the same ID, and secret values are excluded before hashing. Duplicate tuples collapse; hash collision is reported as malformed evidence rather than reordered arbitrarily.

`exact_next` selects one action by this fixed priority: `SECRET` > `PROMPT_INJECTION` > `UNAPPROVED_TRANSMISSION` > `PATH_OR_SCHEMA` > `SOURCE` > `TOOL_CAPABILITY_OR_PREREQUISITE` > `CONFLICT_OR_APPROVAL` > `CONTEXT_OR_OWNERSHIP` > `READINESS` > `HUMAN_REVIEW`. Within a tier, choose the lexically first reason code then the lexically first safe target ID. All remaining blockers stay in `preserved_blockers`; `prompt_text` cannot widen scope or remove them.

## Specialized Reports

### `validation`

Adds `field_results`, `mode_consistency`, `capability_results`, `local_targets`, `local_confirmation`, `path_serialization_results`, `source_url_results`, `source_observation`, and `report_contract_version`. It is the only valid pre-inspection envelope. `REVIEW_REQUIRED` means valid derived evidence awaits confirmation inside the local tool; only the latest revision with `PASS` unlocks inspection.

### `dry_run`

Adds `prerequisites`, `inspection_plan`, `commands_already_run`, `proposed_actions`, `affected_paths`, `conflicts`, `gaps`, and `prohibited_actions`. Proposed actions are descriptions, not commands that exceed posture.

### `conflict`

Adds `conflict_id`, `path`, `existing_kind`, `proposed_kind`, `comparison`, `stop_reason`, `allowed_recovery`, and `approval_required`. Content excerpts are omitted unless safe and necessary.

### `change`

Adds `approval_reference`, `commands_run`, `changed_paths`, `unchanged_paths`, `skipped_actions`, `results`, and `errors`. Under the current planning contract, absence of a separate write authorization means status `NOT_RUN` and an empty `changed_paths` list.

### `readiness`

Adds an ordered `gates` list. Each gate has `gate_id`, `required`, `status`, `reason_codes`, and evidence IDs. Overall status is `BLOCKED` if any required gate is not `PASS`; a planning-ready result is `REVIEW_REQUIRED`, not execution-ready.

### `exact_next`

Adds `purpose`, `human_decision_required`, `allowed_scope`, `forbidden_scope`, and `required_inputs` alongside the common `exact_next` object. It must preserve every blocker and cannot change posture, source, target, or approval scope.

## Determinism and Privacy Rules

- Sort targets by request-scoped `target_id` then resolved comparison path, reason codes lexically, gates by defined contract order, redirects by hop number, and evidence by stable ID.
- Normalize line endings only for digest comparison under the approved future release policy; never silently rewrite payload content.
- Use UTC timestamps for observation metadata, but exclude timestamps from semantic equality checks.
- Redact secrets at collection; report type/location category only. Do not echo environment values, file content, or credentials.
- Same canonical input and evidence set must yield semantically equal reports apart from explicitly non-semantic timestamps.
