# Factory Portal Content Model

## Status and Purpose

`COMPLETED_DRAFT — PLANNING_ONLY`

This conceptual model defines the information needed to render source-backed guidance and connect areas, roles, gates, and stories. It is not a database, API, CMS, or framework decision. The entity approach is `INFERENCE` `A-INF-001` pending integration review.

## Common Classification

Every normative content record must use one `claim_class`: `SOURCED`, `HUMAN_DECISION`, `INFERENCE`, `NON_BLOCKING`, or `BLOCKING`. `SOURCED` and `HUMAN_DECISION` records require evidence; unsupported claims cannot default to `SOURCED`. `[A-NORM-003] [A-NORM-014] [A-NORM-015]`

## SourceRef

| Field | Required | Meaning |
|---|---:|---|
| `source_id` | Yes | Stable local identifier, such as `SK-ORCH`. |
| `repository_url` | Yes | Canonical repository URL. |
| `commit_sha` | Yes | Full immutable commit SHA. |
| `path` | Yes | Repository-relative source path. |
| `section` | Yes | Exact heading/section that supports the claim. |
| `version_label` | No | Human-readable tag/description; never replaces `commit_sha`. |
| `reviewed_at` | Yes | Date source was actually reviewed. |
| `source_status` | Yes | Exact `SourceStatus`: `CURRENT`, `STALE_SOURCE`, `UNAVAILABLE`, or `UNRESOLVED`. |
| `drift_note` | Conditional | Required when status is not `CURRENT`. |

These fields implement `A-NORM-014` and `A-NORM-015`.

## NormativeClaim

| Field | Required | Meaning |
|---|---:|---|
| `trace_id` | Yes | Stable ID resolving to the traceability matrix. |
| `instruction` | Yes | Plain-language instruction or constraint. |
| `claim_class` | Yes | Classification from the common vocabulary. |
| `source_refs` | Conditional | One or more `SourceRef` entries for sourced claims. |
| `decision_evidence` | Conditional | Recorded human decision for `HUMAN_DECISION`. |
| `unresolved_effect` | Conditional | Required for `BLOCKING`/`NON_BLOCKING`. |
| `applies_to_modes` | Yes | One or more of greenfield, single-repo, multi-repo. |
| `applies_to_roles` | Yes | One or more of the five audiences. |

No content page may present a normative claim without a valid trace ID and evidence/classification. `[A-NORM-014]`

## Area

| Field | Required | Meaning |
|---|---:|---|
| `area_id` | Yes | Stable key for one of the eight areas. |
| `title` | Yes | Approved top-level label. |
| `user_question` | Yes | Plain-language decision the area answers. |
| `summary` | Yes | Decision-first explanation. |
| `mode_links` | Yes | Applicable project-mode entries. |
| `role_emphasis` | Yes | Role-specific explanation references, not alternate rules. |
| `claim_ids` | Yes | Normative trace IDs used in the area. |
| `source_status` | Yes | Aggregated exact `SourceStatus`; it cannot contain a `GateResult`. |

Exactly eight `Area` records are allowed by the current contract. `[A-NORM-006]`

## Journey

| Field | Required | Meaning |
|---|---:|---|
| `journey_id` | Yes | Stable audience-and-mode key. |
| `audience` | Yes | One of the five audiences. |
| `project_mode` | Yes | One of the three project modes. |
| `current_question` | Yes | Immediate human question. |
| `responsibilities` | Yes | Evidence the role contributes/reviews/decides. |
| `prohibited_authority` | Yes | Authority the role must not be shown as having. |
| `steps` | Yes | Ordered references to areas, decisions, and gates. |
| `claim_ids` | Yes | Supporting normative trace IDs. |

Role wording cannot alter gate logic or grant execution authority. `[A-NORM-003] [A-NORM-004] [A-NORM-017]`

## Gate

| Field | Required | Meaning |
|---|---:|---|
| `gate_id` | Yes | `G`, `B1`, or `B2`. |
| `project_mode` | Yes | Mode evaluated. |
| `required_evidence` | Yes | Ordered evidence checklist. |
| `materiality_notes` | Yes | Evidence presented to an authorized human/integration reviewer; it is not an AI adjudication. |
| `materiality_decision_owner` | Yes | Authorized human or integration owner who decides whether an evidence gap is material. `UNKNOWN` fails closed. |
| `materiality_decision_evidence` | Conditional | Required when a material/not-material determination affects the result. |
| `result` | Yes | Exact `GateResult` value. |
| `missing_evidence` | Conditional | Exact gaps for every result except `READY_FOR_BRIEF_REVIEW`. |
| `evidence_owner` | Conditional | Human owner, or `UNKNOWN` which remains blocking when material. |
| `recovery_action` | Conditional | Safe next action; required unless result is `READY_FOR_BRIEF_REVIEW`. |
| `claim_ids` | Yes | Gate trace IDs. |
| `source_snapshot` | Yes | SourceRefs used for the evaluation. |
| `posture` | Yes | Must remain `PLANNING_ONLY` for this phase. |

Gate results must not hide missing evidence or imply implementation approval. AI may report missing evidence and propose questions, but materiality is a human/integration decision. `[A-NORM-003] [A-NORM-007] [A-NORM-013] [A-NORM-017]`

## GateResult Enum

| Value | Meaning |
|---|---|
| `NOT_READY_FOR_FACTORY` | Greenfield evidence has a human-determined material gap; visible label is **Not ready for Factory**. |
| `BLOCKED` | A brownfield or shared prerequisite cannot safely advance. |
| `REVIEW_REQUIRED` | Required evidence exists but an authorized human review or determination remains. |
| `READY_FOR_BRIEF_REVIEW` | Evidence can enter brief review; this is not Factory-run, pack, Go, implementation, or production readiness. |

`READY` and `NOT_READY` are not valid `GateResult` values. `[A-INF-002]`

## SourceStatus Enum

| Value | Meaning |
|---|---|
| `CURRENT` | The exact repository, commit, path, and section were reviewed and remain the selected evidence. |
| `STALE_SOURCE` | The selected evidence has drifted or cannot be revalidated against its recorded pin. |
| `UNAVAILABLE` | The identified source cannot currently be obtained. |
| `UNRESOLVED` | Required provenance is missing, contradictory, or not yet adjudicated. |

`SourceStatus` never doubles as a gate result. A `STALE_SOURCE`, `UNAVAILABLE`, or `UNRESOLVED` source contributes evidence to a separate fail-closed `GateResult`. `[A-NORM-015] [A-INF-002]`

## DecisionRecord

| Field | Required | Meaning |
|---|---:|---|
| `decision_id` | Yes | Stable decision identifier. |
| `question` | Yes | Decision asked. |
| `owner` | Yes | Named authorized human/role, or unresolved. |
| `consulted` | Yes | Consulted stakeholders/roles. |
| `outcome` | Conditional | Explicit decision; absent while unresolved. |
| `evidence_reference` | Conditional | Reviewable record of the human decision. |
| `status` | Yes | `PROPOSED`, `DECIDED`, `DISAGREED`, or `UNRESOLVED`. |
| `assumptions` | Yes | Explicit assumptions, including none. |

AI-generated summaries cannot set `DECIDED` without human evidence. `[A-NORM-003]`

## Story

| Field | Required | Meaning |
|---|---:|---|
| `story_id` | Yes | Stable backlog ID. |
| `sprint` | Yes | Provisional allocation 1–4. |
| `user_story` | Yes | Audience, need, and outcome. |
| `acceptance_criteria` | Yes | Inspectable criteria. |
| `dependencies` | Yes | Each dependency classified as `BLOCKING_PREREQUISITE` or `COORDINATION`; `None` if none. |
| `non_goals` | Yes | Explicit exclusions. |
| `trace_ids` | Yes | Normative claim links. |
| `verification_owner` | Yes | Proposed reviewing lane/role. |
| `size_points` | Yes | Relative planning estimate using the declared backlog sizing scale. |

The backlog must contain 12–20 stories and stay within four sprints. `[A-NORM-019]`

## Source Drift Behavior

When a source commit/path/section cannot be revalidated, affected claims become `STALE_SOURCE` or `UNRESOLVED`, their dependent areas/gates show the affected scope, and readiness cannot rely on them until review. `[A-NORM-015]`

Eduardo's unavailable revision is recorded as `UNAVAILABLE` and `A-BLOCK-001`; Mark's waiver allows planning to continue but does not create a `SourceRef` claiming that revision was read. Theo's absent review is `A-BLOCK-002` and cannot produce approval metadata.

## Cross-Lane Fields

PORTAL-B may map `GateResult`, `SourceStatus`, and content entities into accessible responsive views. PORTAL-C may map gate inputs and SourceRefs into prompt/report schemas. Neither mapping changes the semantic requirements or merges the enum domains without integration review. `[A-NORM-021] [A-NORM-022]`
