# PORTAL-B Responsive Behavior Matrix

## Contract

- Status: `COMPLETE_DRAFT — LANE_BLOCKED: B-BLOCK-VISUAL`
- Posture: `PLANNING_ONLY`
- Representative verification widths are 320, 768, 1024, and 1440 CSS pixels (`WP-8.3-4-5`).
- Widths are evidence viewports, not fixed device classes; state meaning, gates, source evidence, actions, reading order, and focus order remain equivalent. This equivalence rule implements the required responsive proof and false-readiness boundary (`WP-8.3-4-5`, `WP-8.5`, `INFERENCE-UX`).
- Reflow authority is the [WCAG 2.2 Recommendation dated 2024-12-12, SC 1.4.10](https://www.w3.org/TR/2024/REC-WCAG22-20241212/#reflow) (`W22`). The undated latest URL is convenience-only and is not the normative pin.

## Global Width Rules

| Rule | 320 | 768 | 1024 | 1440 | Trace |
|---|---|---|---|---|---|
| RB-01 Skip navigation | First focusable item; visible on focus | Same | Same | Same | `WP-8.3-4-5`, `W22` SC 2.4.1, 2.4.7 |
| RB-02 Context | Labelled summary above active step | May share row if it wraps | Context rail allowed | Context rail plus metadata allowed | `WP-8.3-1`, `INFERENCE-UX` |
| RB-03 Step progress | Ordered vertical sequence; current/total text | Compact sequence if linear | Persistent rail allowed | Rail may include descriptions | `WP-8.3-4-5`, `INFERENCE-UX` |
| RB-04 Main decision | Single column | Main then help | Main plus secondary panel | Same within readable measure | `WP-8.3-4-5`, `W22` SC 1.3.2 |
| RB-05 Gate evidence | Labelled stacked records | Records/two-column list | Headed table plus equivalent | Table/detail plus equivalent | `PB-HC-3-6`, `W22` SC 1.3.1 |
| RB-06 Factory sequence | Ordered text primary | Ordered text primary | Diagram supplemental | Diagram supplemental | `WP-8.3-4-5`, `W22` SC 1.1.1, 1.3.1 |
| RB-07 Actions | Vertical, full available width | Row only if labels fit | Logical group after content | Same | `W22` SC 1.4.10, 2.4.3, `INFERENCE-UX` |
| RB-08 Source/posture | Stack and wrap | Compact wrapped row | Row layout | Row layout | `PB-HC-3`, `PB-HC-7-10` |

## Long-Value and Overflow Contract

| Rule | Required behavior | Trace |
|---|---|---|
| RB-W01 | Prompt text, absolute paths, URLs, commit hashes, and source identifiers wrap at safe break opportunities; the accessible and copied value remains complete and unchanged. | `WP-8.3-4-5`, `WP-8.3-7`, `W22` SC 1.4.10, `INFERENCE-UX` |
| RB-W02 | No path, URL, hash, prompt clause, action label, error, or owner is clipped, ellipsized without full equivalent, or available only by hover. | `PB-HC-3-10`, `W22` SC 1.4.10, 1.4.13 |
| RB-W03 | Horizontal scrolling is allowed only for genuinely two-dimensional content whose relationships require both axes, and a readable labelled equivalent is available. | `W22` SC 1.4.10 |
| RB-W04 | Code, prompt text, a long identifier, or a table is not automatically “genuinely two-dimensional”; each must first use wrapping or a stacked record representation. | `W22` SC 1.4.10, `INFERENCE-UX` |

## Eight States × Four Widths Evidence Matrix

Every row is a separate verification fixture. “Exactly once” means one deliberate focus move for the context change, with no duplicate scripted focus or duplicate announcement. The 32-row evidence shape is a proposed verification mechanism for the required widths and quality bar (`WP-8.3-4-5`, `WP-8.5`, `INFERENCE-UX`).

| Evidence ID | State | Width | Focus destination | Announcement | Keyboard | Overflow | Recovery | Trace |
|---|---|---:|---|---|---|---|---|---|
| SV-LOAD-320 | `loading` | 320 | Initiating control | Polite named operation; no repeated spinner | Control remains reachable; cancel only if supported | Status wraps in flow; no layout jump | Complete to success/readiness or fail to error | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-LOAD-768 | `loading` | 768 | Initiating control | Polite named operation; no repeated spinner | Control remains reachable; cancel only if supported | Status wraps in flow; no layout jump | Complete to success/readiness or fail to error | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-LOAD-1024 | `loading` | 1024 | Initiating control | Polite named operation; no repeated spinner | Control remains reachable; cancel only if supported | Status wraps in flow; no layout jump | Complete to success/readiness or fail to error | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-LOAD-1440 | `loading` | 1440 | Initiating control | Polite named operation; no repeated spinner | Control remains reachable; cancel only if supported | Status wraps in flow; no layout jump | Complete to success/readiness or fail to error | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-SUCCESS-320 | `success` | 320 | Success heading or initiating control | What succeeded and what remains | Next action and Back available | Message and evidence wrap | Continue to next valid step or return | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-SUCCESS-768 | `success` | 768 | Success heading or initiating control | What succeeded and what remains | Next action and Back available | Message and evidence wrap | Continue to next valid step or return | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-SUCCESS-1024 | `success` | 1024 | Success heading or initiating control | What succeeded and what remains | Next action and Back available | Message and evidence wrap | Continue to next valid step or return | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-SUCCESS-1440 | `success` | 1440 | Success heading or initiating control | What succeeded and what remains | Next action and Back available | Message and evidence wrap | Continue to next valid step or return | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-ERROR-320 | `error` | 320 | Error summary on submitted context change; otherwise field | Problem and correction once | Summary links and affected controls operable | Messages/values wrap; no clipping | Correct input, retry, restore logical trigger | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-ERROR-768 | `error` | 768 | Error summary on submitted context change; otherwise field | Problem and correction once | Summary links and affected controls operable | Messages/values wrap; no clipping | Correct input, retry, restore logical trigger | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-ERROR-1024 | `error` | 1024 | Error summary on submitted context change; otherwise field | Problem and correction once | Summary links and affected controls operable | Messages/values wrap; no clipping | Correct input, retry, restore logical trigger | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-ERROR-1440 | `error` | 1440 | Error summary on submitted context change; otherwise field | Problem and correction once | Summary links and affected controls operable | Messages/values wrap; no clipping | Correct input, retry, restore logical trigger | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-BLOCK-320 | `blocked` | 320 | Programmatically focusable blocked heading exactly once | Reason, owner, unavailable action, recovery | No bypass; Back/recovery operable | Reason/evidence stack; no horizontal dependency | Enter recovery; restore trigger/next valid control | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-BLOCK-768 | `blocked` | 768 | Programmatically focusable blocked heading exactly once | Reason, owner, unavailable action, recovery | No bypass; Back/recovery operable | Reason/evidence stack; no horizontal dependency | Enter recovery; restore trigger/next valid control | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-BLOCK-1024 | `blocked` | 1024 | Programmatically focusable blocked heading exactly once | Reason, owner, unavailable action, recovery | No bypass; Back/recovery operable | Reason/evidence stack; no horizontal dependency | Enter recovery; restore trigger/next valid control | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-BLOCK-1440 | `blocked` | 1440 | Programmatically focusable blocked heading exactly once | Reason, owner, unavailable action, recovery | No bypass; Back/recovery operable | Reason/evidence stack; no horizontal dependency | Enter recovery; restore trigger/next valid control | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-RECOVERY-320 | `recovery` | 320 | Programmatically focusable recovery heading exactly once | Required action and retained evidence | Ordered steps, Back, retry operable | Steps/values wrap and stack | Re-evaluate all affected checks; restore logical focus | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-RECOVERY-768 | `recovery` | 768 | Programmatically focusable recovery heading exactly once | Required action and retained evidence | Ordered steps, Back, retry operable | Steps/values wrap and stack | Re-evaluate all affected checks; restore logical focus | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-RECOVERY-1024 | `recovery` | 1024 | Programmatically focusable recovery heading exactly once | Required action and retained evidence | Ordered steps, Back, retry operable | Steps/values wrap and stack | Re-evaluate all affected checks; restore logical focus | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-RECOVERY-1440 | `recovery` | 1440 | Programmatically focusable recovery heading exactly once | Required action and retained evidence | Ordered steps, Back, retry operable | Steps/values wrap and stack | Re-evaluate all affected checks; restore logical focus | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-READY-320 | `readiness` | 320 | Readiness heading after explicit evaluation | Satisfied/unsatisfied/unresolved counts once | Groups and evidence navigable by heading/controls | Groups stack; evidence readable without pan | Open recovery or review prompt if all gates pass | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-READY-768 | `readiness` | 768 | Readiness heading after explicit evaluation | Satisfied/unsatisfied/unresolved counts once | Groups and evidence navigable by heading/controls | Groups stack; evidence readable without pan | Open recovery or review prompt if all gates pass | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-READY-1024 | `readiness` | 1024 | Readiness heading after explicit evaluation | Satisfied/unsatisfied/unresolved counts once | Groups and evidence navigable by heading/controls | Groups stack; evidence readable without pan | Open recovery or review prompt if all gates pass | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-READY-1440 | `readiness` | 1440 | Readiness heading after explicit evaluation | Satisfied/unsatisfied/unresolved counts once | Groups and evidence navigable by heading/controls | Groups stack; evidence readable without pan | Open recovery or review prompt if all gates pass | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-STALE-320 | `stale-source` | 320 | Programmatically focusable stale heading exactly once | Expected/observed source, reason, copy unavailable | Copy absent/disabled; retry and return operable | URL/hash wrap safely; values stay intact | Verify exact pin, re-evaluate gates, restore trigger | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-STALE-768 | `stale-source` | 768 | Programmatically focusable stale heading exactly once | Expected/observed source, reason, copy unavailable | Copy absent/disabled; retry and return operable | URL/hash wrap safely; values stay intact | Verify exact pin, re-evaluate gates, restore trigger | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-STALE-1024 | `stale-source` | 1024 | Programmatically focusable stale heading exactly once | Expected/observed source, reason, copy unavailable | Copy absent/disabled; retry and return operable | URL/hash wrap safely; values stay intact | Verify exact pin, re-evaluate gates, restore trigger | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-STALE-1440 | `stale-source` | 1440 | Programmatically focusable stale heading exactly once | Expected/observed source, reason, copy unavailable | Copy absent/disabled; retry and return operable | URL/hash wrap safely; values stay intact | Verify exact pin, re-evaluate gates, restore trigger | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-COPIED-320 | `copied` | 320 | Copy control retains focus | Prompt copied; nothing executed/uploaded | Copy, manual selection, continuation help operable | Prompt and status wrap; no concealed text | Continue explicitly in local tool or copy again | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-COPIED-768 | `copied` | 768 | Copy control retains focus | Prompt copied; nothing executed/uploaded | Copy, manual selection, continuation help operable | Prompt and status wrap; no concealed text | Continue explicitly in local tool or copy again | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-COPIED-1024 | `copied` | 1024 | Copy control retains focus | Prompt copied; nothing executed/uploaded | Copy, manual selection, continuation help operable | Prompt and status wrap; no concealed text | Continue explicitly in local tool or copy again | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |
| SV-COPIED-1440 | `copied` | 1440 | Copy control retains focus | Prompt copied; nothing executed/uploaded | Copy, manual selection, continuation help operable | Prompt and status wrap; no concealed text | Continue explicitly in local tool or copy again | `WP-8.3-2`, `WP-8.3-4-5`, `W22`, `INFERENCE-UX` |

## Mode-Specific Behavior

| Mode | 320 behavior | 768/1024/1440 behavior | Prohibited | Trace |
|---|---|---|---|---|
| Greenfield | One category record at a time or vertical list | Category index may accompany active record | Radial/color-only completeness or hidden incomplete items | `PB-HC-11`, `WP-8.3-4-5` |
| Single-repository | One context-spine artifact record per block | Headed table only with stacked readable equivalent | Browser “scan folder” action or claimed inspection | `PB-HC-7-12`, `WP-8.3-4-5` |
| Multi-repository | Repository cards with purpose/owner/boundaries/dependencies | Table/diagram may supplement records | Horizontal graph dependency or inferred owner | `PB-HC-7-10`, `PB-HC-13` |

## Mobile Factory Step Record

At 320 px, each stage uses a labelled record (`WP-8.3-4-5`, `INFERENCE-UX`):

```text
Step 2 of 5
Decision: Confirm repository ownership
Owner: Technical lead / named human
Why it matters: Unknown ownership blocks multi-repository readiness
Evidence needed: Repository, purpose, owner
Current state: Unresolved
Primary action: Record owner
Secondary action: Ask the named product owner
Source: Factory Starter Kit <immutable version>
```

The next step is unavailable until prerequisites pass. “See all steps” reveals an ordered list, not a miniature desktop diagram.

## Focus and Layout Invariants

- A deliberate context change has a programmatically focusable destination; focus moves there exactly once, remains visible and not fully obscured, and follows logical reading order (`W22` SC 2.4.3, 2.4.7, 2.4.11; `INFERENCE-UX`).
- Status-only changes do not steal focus and use one appropriate programmatic announcement (`W22` SC 4.1.3).
- Recovery, Back, or dismissal restores the initiating control when still valid, otherwise the next valid logical control; never arbitrary body/top (`W22` SC 2.4.3; `INFERENCE-UX`).
- At all widths and 200% text resize, sticky content does not hide focused controls and content/action labels remain complete (`W22` SC 1.4.4, 2.4.11).

## Required Evidence

For every `SV-*` row, record viewport, fixture, focus sequence/count, visible focus, spoken announcement, complete keyboard path, overflow/clipping result, and recovery/restoration destination. Screenshots alone do not prove keyboard or announcement behavior (`WP-8.5`, `W22`, `INFERENCE-UX`).

## Open Dependencies

- PORTAL-A gate volume/hierarchy is an `INTEGRATION_DEPENDENCY`; it does not block Lane B planning completion.
- PORTAL-C prompt length, report records, and final reason codes are an `INTEGRATION_DEPENDENCY`; they do not block Lane B planning completion.
- `B-BLOCK-VISUAL` is the sole Lane B blocker: the three-direction evidence set and Mark's final visual decision remain unavailable.
