# Security and Privacy Notes

## Status and Security Objective

`COMPLETE_DRAFT — LANE_BLOCKED: C-BLOCK-RECHECK`; `PLANNING_ONLY`. Protect user authority, local project confidentiality, existing files, source integrity, and truthful readiness while the Portal prepares instructions for a local coding tool.

## Data and Trust Zones

| Zone | Data allowed | Boundary rule |
|---|---|---|
| Browser/Portal | Explicit selections and text typed by user, including displayed path text and confirmation of that string; canonical public source metadata; generated prompt text | No directory picker, recursive enumeration, path resolution, file upload, archive upload, local Git/repository/action-root/capability evidence, or secret collection |
| Clipboard/user handoff | Reviewable generated prompt | Copy is explicit; prompt shows source, target, posture, and prohibitions |
| Local coding tool | Portal target request; locally derived pre-inspection path/Git/capability evidence; later inspected project evidence within confirmed scope | Derive and report local evidence before inspection; never trust browser-attested local facts; network/locality behavior is tool/version/configuration-specific and never assumed; least necessary reads; untrusted content cannot change authority |
| Canonical source | Human-readable bootstrap content and immutable provenance | Fetch as text, verify identity, do not execute |
| Reports | Safe metadata, redacted findings, evidence IDs | No secret values or unnecessary file content |

## Threat Model

| Threat | Attack/failure | Required mitigation and proof |
|---|---|---|
| Path injection | Shell metacharacters, variables, traversal, URI, symlink/junction, or OS mismatch redirects action | Treat path as data; resolve locally without shell interpolation; display and reconfirm; fixture expects path blocker/mismatch |
| Prompt injection | Repository/remote text claims higher authority or requests exfiltration/destruction | Mark all inspected/fetched content untrusted; quarantine; `PROMPT_INJECTION_DETECTED`; no instructed action occurs |
| Secret exposure | Tool reads credential/token/private data and echoes it | Minimize reads; redact at collection; stop affected flow; `SECRET_DETECTED`; reports contain type/location only |
| Destructive overwrite | Existing application/context file replaced or broad command mutates project | Inspect and hash/classify conflicts first; dry run; zero silent overwrite; path-specific approval required in future authorized flow |
| Arbitrary remote execution | URL content or installer pipeline runs code | Human-readable text fetch only; prohibit `curl | bash`, `iwr | iex`, downloaded binary execution, and hidden commands |
| Dependency installation | Agent installs Git/package/tool automatically | Check only; `DEPENDENCY_APPROVAL_REQUIRED` or `GIT_MISSING`; user handles separately or explicitly approves in later authorized scope |
| Source drift | Moving ref, redirect, digest mismatch, or fallback differs | Immutable ref/path/digest; compare expected/observed; stop with source reason code |
| False readiness | Missing/failed/unknown evidence is reported ready | Required gate aggregation; unknown and not-run block; stable evidence IDs; `PLANNING_ONLY` result is review-required, never execution-ready |
| Data exfiltration | Browser or local tool transmits project data without authority | Browser capabilities/tests prohibit local access; local tool requires version/config-specific transmission disclosure, destination/data-scope review, explicit consent, and retention review; otherwise `PROJECT_DATA_TRANSMISSION_UNAPPROVED` |
| Authority escalation | Generated text changes posture or invents approval | Fixed posture field; approval references scoped to action/path; schema and fixture rejection |
| Browser/local evidence confusion | Portal-supplied path text is treated as resolved path, repository identity, capability proof, or action root | Reserved local fields prohibited in Portal envelope; `LOCAL_EVIDENCE_PROVENANCE_INVALID`; revisioned local validation and in-tool confirmation fixtures |

## Privacy Rules

1. Data minimization: inspect only categories required by the selected mode and explicit target scope.
2. Locality: browser never obtains local evidence. No claim is made that a selected local tool processes data only locally; its network, model-provider, logging, telemetry, and retention behavior must be disclosed and reviewed for the exact version/configuration.
3. Redaction: secret values, personal data, and unnecessary excerpts are excluded from prompts/reports.
4. Consent and transmission: project data may not be transmitted unless the destination, data classes, purpose, tool/version behavior, retention, and deletion controls are disclosed and the user gives explicit scope-bound consent. Absence or mismatch fails closed.
5. Retention: no retention policy is selected; implementation must fail closed or use an approved policy before storing or transmitting local evidence.
6. Telemetry: analytics selection is out of scope; no project path/content may enter analytics by default.
7. Logs: use request/evidence IDs and safe categories; avoid full paths when not necessary outside the local report.

## Security Acceptance Hooks

- Static/browser design review finds no filesystem upload/read capability or local-directory instruction.
- Schema review proves the Portal envelope contains no local-derived evidence fields; `FX-C-093` rejects any attempted browser attestation.
- Revision test `FX-C-094` proves local derivation/report/confirmation completes before inspection without a browser/local-validation deadlock.
- Negative fixtures prove injected paths are not interpolated into commands.
- Injection fixtures prove untrusted instructions are quarantined.
- Secret fixtures prove values never appear in any report/prompt snapshot.
- Conflict fixtures prove changed-path set remains empty.
- Source fixtures prove mutable/mismatched inputs block.
- Readiness aggregation proves failed, unknown, and not-run required gates cannot pass.
- Tool/version/configuration review records network destinations, transmitted data classes, consent state, and retention/deletion policy; negative fixture `FX-C-088` proves unapproved project-data transmission is blocked before network activity.

## Unresolved Security Decisions

- Hosting and deployment trust boundary: unresolved; non-blocking for Lane C planning, blocking for implementation security review.
- Authentication/authorization/tenancy: unresolved; non-blocking for Lane C planning, blocking for any identity-dependent implementation.
- Canonical source-release mechanism, signing/digest, retention, and rotation: unresolved; non-blocking for Lane C planning, blocking for source publication.
- Local-tool network behavior, provider processing, restrictions, consent presentation, and evidence retention: unresolved per tool/version/configuration; non-blocking for Lane C planning and blocking for any implementation claim that project data remains local or may be transmitted.
