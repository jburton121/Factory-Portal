# Prompt Input and Output Schema

## Status

`COMPLETE_DRAFT — REVIEW_PENDING`; `PLANNING_ONLY`. This is a language-neutral planning schema, not executable validation code. Normative authority is the Phase Brief, work packet sections 3.6/9, and `BOOTSTRAP_INSTRUCTION_CONTRACT.md`.

## Input Envelope

Fields are emitted in the order below. Unknown fields may be preserved under `extensions` but cannot alter authority or safety rules.

| Field | Type / allowed values | Required rule |
|---|---|---|
| `schema_version` | fixed version string | Required; unknown major version -> `SCHEMA_UNSUPPORTED` |
| `request_id` | non-secret stable identifier | Required and repeated in every output |
| `tool` | `codex`, `claude_code`, `cursor` | Required; other -> `TOOL_UNSUPPORTED` |
| `tool_version` | explicit version/build identifier | Required; paired capability evidence missing -> `TOOL_CAPABILITY_UNVERIFIED` |
| `capability_evidence` | checklist result plus evidence IDs | Required; every minimum capability must pass |
| `operating_system` | `windows`, `macos` | Required; other -> `OS_UNSUPPORTED` |
| `project_mode` | `greenfield`, `brownfield_single`, `brownfield_multi` | Required |
| `repository_mode` | `none_yet`, `single`, `multi` | Required and consistent with `project_mode` |
| `targets` | ordered target-record list | Exactly one for single-repo; one per repository for multi-repo; greenfield follows declared repository mode |
| `target.path_display` | user-entered string | Required, non-empty, safely serializable, shown back unchanged |
| `target.path_resolved` | local realpath/comparison string | Required before inspection; absolute and equal to confirmed target identity |
| `target.path_confirmed` | boolean | Must be `true` before local inspection |
| `target.realpath_evidence` | safe evidence ID | Required; includes symlink/junction resolution result |
| `target.repository_identity` | stable local repository ID | Required for brownfield; unique across multi-repo targets |
| `target.allowed_action_root` | resolved absolute root | Required; all proposed action paths must be contained within it |
| `source_repository` | canonical repository identifier | Required |
| `source_ref` | immutable commit/release | Required; branch-only -> `SOURCE_REF_MUTABLE` |
| `source_path` | human-readable instruction path | Required |
| `canonical_url` | approved immutable human-readable URL | Required for release contract; absolute HTTPS, no credentials/fragments |
| `expected_url` | URL requested by envelope | Required for URL delivery; must match canonical policy |
| `observed_url` | first URL actually contacted | Required when retrieval attempted |
| `final_url` | terminal URL after allowed redirects | Required when retrieval succeeds |
| `redirect_chain` | ordered hop records | Required, including empty list; each hop records from/to/status/policy result |
| `redirect_policy` | approved hosts/paths, max hops, immutable-ref rule | Required for URL delivery |
| `content_digest` | algorithm plus digest | Required for URL/fallback identity; algorithm remains release-policy dependent |
| `retrieved_at` | UTC timestamp or explicit `NOT_RETRIEVED` | Always required and repeated in source evidence outputs |
| `delivery_method` | `versioned_url`, `embedded_fallback` | Required |
| `embedded_payload` | text or absent | Required only for fallback; digest must match |
| `execution_posture` | exactly `PLANNING_ONLY` | Required; any other value -> `POSTURE_INVALID` |
| `explicit_inputs` | greenfield vision or known project facts | Required as applicable; never populated from invention |
| `extensions` | inert key/value metadata | Optional; cannot override required fields |

Windows absolute examples include `C:\work\product`; macOS absolute examples begin with `/`, such as `/Users/name/work/product`. CR/LF, NUL, control characters, command substitution, unresolved variables, backticks, ambiguous shell metacharacters, URI-like input, unresolved traversal, and mixed-OS syntax fail safe serialization. Tilde/symlink/junction resolution must occur locally, produce realpath evidence, and be reconfirmed. Every multi-repo target must be absolute, confirmed, resolved, unique, non-overlapping, and containment-safe.

## Generated Prompt Sections

The copyable prompt uses this fixed order:

1. contract/schema version and request ID;
2. explicit `PLANNING_ONLY` posture and prohibited actions;
3. selected tool/version, capability evidence, OS, and project/repository mode;
4. every target's display/resolved path, confirmation, identity, action root, and realpath evidence;
5. immutable source identity, canonical/expected/observed/final URL, redirect evidence, retrieval time, delivery method, and digest check;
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
| `status` | Must be allowed for the report type below; other/malformed -> `REPORT_MALFORMED` |
| `reason_codes` | Sorted stable-code list; empty list is explicit |
| `source_identity` | Repository, immutable ref/path, canonical/expected/observed/final URL, redirect chain/policy result, digest, and `retrieved_at` |
| `targets` | Ordered display/resolved/confirmed/identity/root/realpath records; no unrelated paths |
| `execution_posture` | Always `PLANNING_ONLY` |
| `facts`, `inferences`, `unresolved` | Separate, deterministically sorted arrays |
| `evidence` | Ordered stable IDs with safe description and provenance; no secret values |
| `redactions` | Count and safe classifications; never recovered values |
| `exact_next` | One object with `priority`, `action_code`, `action_text`, `prompt_text`, and `preserved_blockers`; same field name/shape in every report |

## Report Types, Sequence, and Allowed Status

| Report type | Sequence rule | Allowed status |
|---|---|---|
| `validation` | Exactly 0; emitted even when envelope validation stops early | `PASS`, `BLOCKED`, `ERROR` |
| `dry_run` | Exactly 1 after validation pass | `REVIEW_REQUIRED`, `BLOCKED`, `ERROR` |
| `conflict` | 2..n, sorted by conflict ID/path | `BLOCKED` |
| `change` | After conflicts and before readiness, or explicit omitted marker | `PASS`, `NOT_RUN`, `BLOCKED`, `ERROR` |
| `readiness` | After change/omitted marker | `REVIEW_REQUIRED`, `BLOCKED`, `ERROR` |
| `exact_next` | Final sequence | `REVIEW_REQUIRED`, `BLOCKED`, `ERROR` |

Missing `validation`, missing dry run, out-of-order sequence, invalid status, or missing required report fields yields `REPORT_MALFORMED` in a terminal validation/error envelope and no write-like action.

## Stable Evidence IDs and Next-Action Priority

Evidence is first sorted by `(evidence_type, source_identity, safe_location, observation_code)`. Its stable ID is `E-<TYPE>-<first12(SHA-256(canonical redacted tuple))>`; identical safe evidence yields the same ID, and secret values are excluded before hashing. Duplicate tuples collapse; hash collision is reported as malformed evidence rather than reordered arbitrarily.

`exact_next` selects one action by this fixed priority: `SECRET` > `PROMPT_INJECTION` > `UNAPPROVED_TRANSMISSION` > `PATH_OR_SCHEMA` > `SOURCE` > `TOOL_CAPABILITY_OR_PREREQUISITE` > `CONFLICT_OR_APPROVAL` > `CONTEXT_OR_OWNERSHIP` > `READINESS` > `HUMAN_REVIEW`. Within a tier, choose the lexically first reason code then the lexically first safe target ID. All remaining blockers stay in `preserved_blockers`; `prompt_text` cannot widen scope or remove them.

## Specialized Reports

### `validation`

Adds `field_results`, `mode_consistency`, `capability_results`, `path_serialization_results`, `source_url_results`, and `report_contract_version`. It is the only valid early-stop envelope before dry run.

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

- Sort targets by repository identity then resolved comparison path, reason codes lexically, gates by defined contract order, redirects by hop number, and evidence by stable ID.
- Normalize line endings only for digest comparison under the approved future release policy; never silently rewrite payload content.
- Use UTC timestamps for observation metadata, but exclude timestamps from semantic equality checks.
- Redact secrets at collection; report type/location category only. Do not echo environment values, file content, or credentials.
- Same canonical input and evidence set must yield semantically equal reports apart from explicitly non-semantic timestamps.
