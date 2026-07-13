# PORTAL-B UX Acceptance Criteria

## Status and Interpretation

- Status: `COMPLETE_DRAFT — LANE_BLOCKED: B-BLOCK-VISUAL`
- Posture: `PLANNING_ONLY`
- Exact trace IDs resolve through `EXPERIENCE_CONTRACT.md > Exact Trace Register`. Normative accessibility authority is [WCAG 2.2, W3C Recommendation 12 December 2024](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) (`W22`); the undated latest URL is convenience-only.
- “Pass” below means the future implementation provides inspectable evidence. This planning document does not claim the Portal exists or conforms.
- PORTAL-A/C-dependent wording/schema is marked `INTEGRATION_DEPENDENCY`; it must be locked during integration but does not add a Lane B completion blocker.

## Experience and Authority

| ID | Acceptance criterion | Evidence |
|---|---|---|
| UX-001 | The first page states the Portal purpose, `PLANNING_ONLY`, immutable source, and browser/local-tool boundary before collecting project data. | Content inspection and keyboard/screen-reader reading order. |
| UX-002 | Every consequential step identifies the current decision, human owner, evidence needed, and safe next action. | Flow walkthrough for all three modes. |
| UX-003 | Audience selection supports Product Owner, technical lead, QA lead, stakeholder, and non-technical operator without changing the underlying gate logic. | Compare rule/state outputs across five audience fixtures. |
| UX-004 | No completion, progress, success, readiness, or copied state implies execution approval, stakeholder agreement, or AI-owned authority. | Copy review plus adversarial state fixtures. |
| UX-005 | The Portal never presents itself as Factory Core and never changes Factory stage/authorization contracts. | Source trace review against pinned `SK`. |
| UX-006 | Each of the 15 mode × audience combinations demonstrates entry emphasis, gate owner, blocked recovery, help, and expected evidence without changing the mode gate. | Validate all `MA-01`–`MA-15` fixtures in `USER_FLOW_MAP.md`. |

## Project Modes and Gates

| ID | Acceptance criterion | Evidence |
|---|---|---|
| UX-010 | User can explicitly choose greenfield, single-repository brownfield, or multi-repository brownfield; the Portal does not infer mode from path or role. | Mode-selection tests including no selection and mode change. |
| UX-011 | Greenfield evaluates every Phase Brief vision category and returns visible `Not ready for Factory` when a material category is missing/unresolved. | Ready/blocked fixtures with item-level evidence. |
| UX-012 | Greenfield recovery identifies the missing item, human owner, stakeholder-alignment action, retained evidence, and re-evaluation path. | Recovery walkthrough and preserved-state check. |
| UX-013 | Single-repo flow explains that the local coding tool—not the browser—inspects code, config, tests, CI/CD, build/deploy files, history, and docs before writing. | Text/flow inspection and browser network/file-access negative proof (`INTEGRATION_DEPENDENCY` on PORTAL-C). |
| UX-014 | Single-repo readiness remains blocked until the evidence-backed repo-local context spine is reported and reviewed, with facts/inference/unknowns separated. | Missing, review-pending, and complete fixtures (`INTEGRATION_DEPENDENCY` on PORTAL-A/C). |
| UX-015 | Multi-repo flow evaluates repository purpose/owner, test/deploy/operational boundaries, dependencies, coordinating product-truth repo, local commands, and Factory-run owner. | Complete matrix fixture and each-field-missing fixtures. |
| UX-016 | Any material unknown multi-repo repository, owner, dependency, or boundary blocks progression and names the clarification owner/action. | Fail-closed fixtures. |

## State Behavior

| ID | Acceptance criterion | Evidence |
|---|---|---|
| UX-020 | `loading` names the Portal-side operation, retains input, exposes completion/failure, and never implies local inspection or readiness. | Delayed/success/failure fixture. |
| UX-021 | `success` states exactly which bounded action completed and which authority/readiness conditions remain. | Content assertion for every success message. |
| UX-022 | `error` identifies the affected item in text, associates correction guidance, preserves unrelated input, and provides retry/correction/escalation. | Invalid and multiple-error fixtures. |
| UX-023 | `blocked` names a non-source unmet material condition, prohibits unsafe continuation, shows evidence and owner, and offers only safe recovery/back actions. | Blocked fixtures for each mode and unsupported tool; stale source is excluded. |
| UX-024 | `recovery` returns to the precise incomplete step, retains unaffected confirmed data, and re-evaluates all applicable checks. | Back/recovery/re-evaluation test. |
| UX-025 | `readiness` separates satisfied, unsatisfied, unresolved, not-run, and stale checks; any material non-pass prevents ready outcome. | Deterministic fixture comparison (`INTEGRATION_DEPENDENCY` on PORTAL-C). |
| UX-026 | `stale-source` displays expected/observed source identity, stops normative continuation and copy, and supplies an explicit verified-refresh path. | Source-drift fixture. |
| UX-027 | `copied` appears only after clipboard success, is visible and announced, leaves the prompt reviewable, and states nothing executed/uploaded. | Clipboard success fixture and AT output. |
| UX-028 | Clipboard failure does not show `copied`; it exposes error, retry, and complete manual-selection fallback. | Denied/unavailable clipboard fixture. |

## Responsive Behavior

| ID | Acceptance criterion | Evidence |
|---|---|---|
| UX-030 | All critical flows/states are usable at 320, 768, 1024, and 1440 CSS px with equivalent content, gates, and actions. | Per-width screenshots plus flow checklist. |
| UX-031 | At 320 px, Factory process explanations use an ordered labelled step sequence; no critical content/action depends on a horizontal diagram. | Greenfield/brownfield/multi-repo mobile walkthrough. |
| UX-032 | At 320 px, normal content reflows without page-level horizontal information/function loss, consistent with WCAG 2.2 SC 1.4.10. | Overflow and reflow test. |
| UX-033 | Wider multi-column layouts do not change meaningful DOM, reading, or keyboard order. | DOM/accessibility-tree/focus comparison. |
| UX-034 | Tables/graphs have equivalent labelled narrow representations and no hover-only/graph-only meaning. | Responsive transform and screen-reader check. |
| UX-035 | Sticky content never entirely obscures focused controls at any representative width. | Keyboard and screenshot evidence for SC 2.4.11. |
| UX-036 | Every one of the eight top-level states has separate evidence at 320, 768, 1024, and 1440 px for focus, announcement, keyboard, overflow, and recovery. | Validate all 32 `SV-*` rows and unique state/width pairs. |

## Keyboard, Semantics, and Input

| ID | Acceptance criterion | Evidence |
|---|---|---|
| UX-040 | All functions operate by keyboard with no keyboard trap; focus order follows the task sequence. | Complete keyboard-only paths and escape behavior. |
| UX-041 | A visible-on-focus skip link bypasses repeated content and moves focus to main content. | First-Tab and activation test on each page template. |
| UX-042 | Every page exposes semantic regions, one descriptive H1, and correctly nested descriptive headings. | Accessibility-tree and heading-list audit. |
| UX-043 | Every input has a persistent visible label, programmatic accessible name, necessary instruction, and required-state communication. | Form/accessibility-tree audit. |
| UX-044 | Visible control text is included in its accessible name where applicable, enabling speech/voice operation. | Accessible-name comparison. |
| UX-045 | Automatically detected errors identify the field and problem in text and are programmatically associated; multiple errors have a navigable summary. | Screen-reader and DOM association test. |
| UX-046 | Loading, success, copied, readiness, and applicable error updates are programmatically determinable without unnecessary focus movement. | Screen-reader announcement transcript for SC 4.1.3. |
| UX-047 | A deliberate context change moves focus exactly once to a programmatically focusable, visibly focused, unobscured destination; recovery/Back restores the trigger or next logical control. | Focus-event count, visual evidence, and before/after target record for blocked, recovery, stale, error-summary, and route changes. |

## Contrast, Focus, and Touch

| ID | Acceptance criterion | Evidence |
|---|---|---|
| UX-050 | Normal text meets 4.5:1 and large-scale text 3:1 contrast, subject only to documented WCAG 2.2 SC 1.4.3 exceptions. | Token/component contrast report. |
| UX-051 | Meaningful control/state boundaries and graphics meet 3:1 non-text contrast where SC 1.4.11 applies. | State-by-state measurement. |
| UX-052 | Every keyboard-focused control has a persistent visible focus indicator; focus is not removed or color-only. | Keyboard pass across all component states. |
| UX-053 | Status is conveyed with text/programmatic meaning, not color alone. | Grayscale/high-contrast and accessibility-tree audit. |
| UX-054 | Pointer targets are at least 24×24 CSS px or have exact recorded evidence for a WCAG 2.2 SC 2.5.8 exception. | Target measurement/spacing report at all widths. |
| UX-055 | Text resizes to 200% without content/function loss where SC 1.4.4 applies. | Resize test on all critical pages/states. |

## Prompt Copy and Trust Boundary

| ID | Acceptance criterion | Evidence |
|---|---|---|
| UX-060 | Prompt review visibly includes tool, OS, mode, absolute target-path text, immutable source, `PLANNING_ONLY`, inspect-before-write, dry-run, conflict stop, no overwrite, and report/next-action clauses. | Golden prompt UI fixture (`INTEGRATION_DEPENDENCY` on PORTAL-C). |
| UX-061 | The complete prompt is reviewable before copy; truncation/disclosure cannot conceal a safety clause. | Long-prompt fixture at all widths and AT review. |
| UX-062 | Copy requires explicit user action and does not launch a tool, execute a command, access a path, call an installer, or upload data. | Event/network/file-access negative proof (`INTEGRATION_DEPENDENCY` on PORTAL-C). |
| UX-063 | Target path is labelled as user-entered text for local-tool confirmation; the browser never claims the path exists, matches, or was inspected. | Copy/content review plus negative proof. |
| UX-064 | An unverifiable or drifted source blocks prompt copy; URL and embedded fallback preserve identical version/safety information. | Source-unavailable/drift/fallback fixtures (`INTEGRATION_DEPENDENCY` on PORTAL-C). |
| UX-065 | Prompt text, paths, URLs, and hashes wrap at safe break opportunities without changing copied/programmatic values; horizontal scrolling is limited to genuinely two-dimensional content with a readable equivalent. | Long-value comparison and reflow evidence at all four widths. |

## Adversarial / False-Readiness Criteria

| ID | Acceptance criterion | Evidence |
|---|---|---|
| UX-070 | Browser Back, refresh, deep link, cached state, or viewport change cannot bypass an unmet gate. | Navigation-state adversarial tests. |
| UX-071 | Changing audience preserves applicable evidence and gate rules; changing mode warns before clearing mode-specific evidence and re-evaluates readiness. | State-transition tests. |
| UX-072 | A generated or copied prompt cannot turn a blocked/unresolved project into ready or execution-enabled. | State-machine assertions. |
| UX-073 | Brownfield code/repository metadata cannot establish business ownership/rationale without human evidence. | Missing-owner fixtures and content assertion. |
| UX-074 | Unknown values, failed checks, missing reports, and stale source fail closed with deterministic visible reasons. | Cross-lane fixture matrix (`INTEGRATION_DEPENDENCY` on PORTAL-C). |
| UX-075 | No visual treatment implies autonomous AI execution (including robots, neon “AI magic”, glowing execution affordances, or ambiguous “Run” actions). | Visual review after original directions are supplied and Mark decides. |

## Per-Criterion Trace Index

Every acceptance criterion is classified below. Grouped rows list every included criterion ID explicitly; no blanket source label is used.

| Criterion IDs | Exact trace / status |
|---|---|
| UX-001 | `PB-HC-1`, `PB-HC-3`, `PB-HC-7-10` |
| UX-002 | `WP-8.3-2`, `PB-HC-4-6` |
| UX-003, UX-006 | `WP-8.3-1`, `INFERENCE-UX` |
| UX-004 | `PB-HC-4-6`, `WP-8.5` |
| UX-005 | `PB-HC-14-15`, `SK-O-0.3` |
| UX-010 | `WP-8.3-1`, `PB-HC-11-13` |
| UX-011, UX-012 | `PB-HC-11`, `PB-HC-4-6` |
| UX-013 | `PB-HC-7-10`, `PB-HC-12` |
| UX-014 | `PB-HC-12`, `SK-A-3`, `SK-AR-2/5`, `INTEGRATION_DEPENDENCY` on Lane A/C schema |
| UX-015, UX-016 | `PB-HC-13`, `SK-O-0.3` |
| UX-020, UX-021, UX-022, UX-023, UX-024, UX-025, UX-026, UX-027, UX-028 | `WP-8.3-2`; UX-022 also `W22` SC 3.3.1; UX-025 also `WP-8.5`; UX-026 also `PB-HC-3`; UX-027/028 also `WP-8.3-7` |
| UX-030, UX-031, UX-033, UX-034, UX-036 | `WP-8.3-4-5`, `INFERENCE-UX` |
| UX-032 | `WP-8.3-4-5`, `W22` SC 1.4.10 |
| UX-035 | `W22` SC 2.4.11 |
| UX-040 | `WP-8.3-6`, `W22` SC 2.1.1, 2.1.2, 2.4.3 |
| UX-041 | `WP-8.3-6`, `W22` SC 2.4.1, 2.4.7 |
| UX-042 | `WP-8.3-6`, `W22` SC 1.3.1, 2.4.6 |
| UX-043, UX-044, UX-045 | `WP-8.3-6`, `W22` SC 2.5.3, 3.3.1, 3.3.2, 4.1.2 as applicable |
| UX-046 | `WP-8.3-6`, `W22` SC 4.1.3 |
| UX-047 | `W22` SC 2.4.3, 2.4.7, 2.4.11, `INFERENCE-UX` |
| UX-050 | `W22` SC 1.4.3 |
| UX-051 | `W22` SC 1.4.11 |
| UX-052 | `W22` SC 2.4.7, 2.4.11 |
| UX-053 | `W22` SC 1.4.1 |
| UX-054 | `W22` SC 2.5.8 |
| UX-055 | `W22` SC 1.4.4 |
| UX-060, UX-061, UX-062, UX-063, UX-064 | `WP-8.3-7`, `PB-HC-7-10`, `PB-HC-14-15`, `INTEGRATION_DEPENDENCY` on Lane C schema as applicable |
| UX-065 | `WP-8.3-4-5`, `WP-8.3-7`, `W22` SC 1.4.10, `INFERENCE-UX` |
| UX-070, UX-071, UX-072 | `WP-8.5`, `INFERENCE-UX` |
| UX-073 | `PB-HC-4-6`, `PB-HC-12-13` |
| UX-074 | `WP-8.5`, `PB-HC-3-6`, `INTEGRATION_DEPENDENCY` on Lane C reason codes |
| UX-075 | `INFERENCE-UX`, `B-BLOCK-VISUAL` |

## Lane Exit Criteria

Lane B remains `LANE_BLOCKED` only for `B-BLOCK-VISUAL`:

1. Mark must either provide the original three visual artifacts or explicitly authorize three new replacement directions.
2. The authorized three-direction evidence set must be compared and Mark must record the final visual decision.

The independent correction recheck and coordinator completion review passed. PORTAL-A/PORTAL-C reconciliation is an integration dependency, while the accessibility baseline and testing matrix are later conformance dependencies; neither adds a Lane B completion blocker.
