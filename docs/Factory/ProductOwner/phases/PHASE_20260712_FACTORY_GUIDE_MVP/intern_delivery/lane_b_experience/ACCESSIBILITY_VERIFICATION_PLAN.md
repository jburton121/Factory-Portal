# PORTAL-B Accessibility Verification Plan

## Status and Authority

- Status: `COMPLETE_DRAFT — LANE_BLOCKED: B-BLOCK-VISUAL`
- Posture: `PLANNING_ONLY`
- Proposed target: WCAG 2.2 Level AA; organizational adoption is `REQUIRED_BEFORE_CONFORMANCE_CLAIM` but does not block Lane B planning completion.

The sole Lane B completion blocker is `B-BLOCK-VISUAL` as defined in `HANDOFF.md`. Independent correction recheck and coordinator completion review passed; implementation accessibility evidence remains future conformance evidence, not an additional lane blocker.

The normative pin is [WCAG 2.2, W3C Recommendation 12 December 2024](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) (`W22`). The [undated latest URL](https://www.w3.org/TR/WCAG22/) is convenience-only. WAI Understanding/Technique pages are informative, not normative: [Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard), [Bypass Blocks](https://www.w3.org/WAI/WCAG22/Understanding/bypass-blocks), [Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible), [Focus Not Obscured](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum), [Headings and Labels](https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels), [Errors](https://www.w3.org/WAI/WCAG22/Understanding/error-identification), [Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages), [Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum), and [G141](https://www.w3.org/WAI/WCAG22/Techniques/general/G141).

## Normative Thresholds

| Requirement | Rule and application | Trace |
|---|---|---|
| Text contrast | 4.5:1 normal and 3:1 large-scale text, subject to exceptions; measure all states | `W22` SC 1.4.3 |
| Non-text contrast | 3:1 for required control/state information, subject to exceptions | `W22` SC 1.4.11 |
| Reflow | 320 CSS px without loss except genuinely two-dimensional content; readable equivalent required | `W22` SC 1.4.10 |
| Text resize | 200% without content/function loss, subject to exceptions | `W22` SC 1.4.4 |
| Pointer target | 24×24 CSS px or a criterion-defined exception | `W22` SC 2.5.8 |
| Focus | Logical, visible, and not entirely obscured | `W22` SC 2.4.3, 2.4.7, 2.4.11 |
| Status messages | Programmatically determinable without focus where applicable | `W22` SC 4.1.3 |

No 44×44 requirement is claimed as AA; that is SC 2.5.5 Level AAA. A larger product target requires approval. (`W22`, `NON_BLOCKING`)

## Verification Layers

Document review, advisory automated checks, manual keyboard completion, manual screen-reader review, visual reflow/resize/contrast/target measurement, and plain-language false-readiness review are all required. Browser/AT combinations are `NON_BLOCKING` pending selection. (`WP-8.3-6`, `WP-8.5`, `W22`, `INFERENCE-UX`)

## Requirement and Proof Matrix

| ID | Requirement | Method and pass evidence | Trace |
|---|---|---|---|
| A11Y-01 | All functions operate by keyboard; no trap | Complete all modes, recovery, copy; focus exits every component | `WP-8.3-6`, `W22` SC 2.1.1, 2.1.2 |
| A11Y-02 | Focus order preserves meaning | Record DOM/visual sequence at all four widths | `W22` SC 1.3.2, 2.4.3 |
| A11Y-03 | Focus is visible and unobscured | Capture representative evidence at all widths/resize conditions | `WP-8.3-6`, `W22` SC 2.4.7, 2.4.11 |
| A11Y-04 | Skip navigation bypasses repeated blocks | First page control visible on focus; activation focuses main | `WP-8.3-6`, `W22` SC 2.4.1, 2.4.7 |
| A11Y-05 | Semantic regions/headings expose structure | Accessibility tree and heading navigation match hierarchy | `WP-8.3-6`, `W22` SC 1.3.1, 2.4.6 |
| A11Y-06 | Headings/labels describe purpose | No ambiguous action or inaccessible icon-only name | `WP-8.3-6`, `W22` SC 2.4.6 |
| A11Y-07 | Inputs have persistent labels/instructions | Accessible name contains visible label; help precedes input | `WP-8.3-6`, `W22` SC 3.3.2, 2.5.3 |
| A11Y-08 | Errors identify item/problem in text | Summary/inline text point to fields; unrelated input persists | `WP-8.3-6`, `W22` SC 3.3.1 |
| A11Y-09 | Errors are programmatically associated | Field exposes invalid state and associated description | `WP-8.3-6`, `W22` SC 1.3.1, 3.3.1, 4.1.2 |
| A11Y-10 | Dynamic state announced once | Record spoken output/focus for all eight states; no duplicates | `WP-8.3-2`, `W22` SC 4.1.3, `INFERENCE-UX` |
| A11Y-11 | Text/non-text contrast meets AA | Record colors, ratio, state, criterion, exception | `WP-8.3-6`, `W22` SC 1.4.3, 1.4.11 |
| A11Y-12 | State not conveyed by color alone | Grayscale/high-contrast retains text/programmatic meaning | `WP-8.3-2`, `W22` SC 1.4.1 |
| A11Y-13 | Targets meet SC 2.5.8 or exact exception | Record dimensions/spacing/equivalent and exception | `WP-8.3-6`, `W22` SC 2.5.8 |
| A11Y-14 | Content reflows at 320 CSS px | No loss; any 2D scroller has readable equivalent | `WP-8.3-4-5`, `W22` SC 1.4.10 |
| A11Y-15 | Text resizes to 200% | No clipping, overlap, hidden evidence, unreachable control | `WP-8.3-4-6`, `W22` SC 1.4.4 |
| A11Y-16 | Prompt/long values fully reviewable | Paths/URLs/hashes/prompts wrap; copied value exact; fallback works | `WP-8.3-7`, `W22` SC 1.4.10, `INFERENCE-UX` |
| A11Y-17 | Browser/local boundary is nonvisual | Linear text says no inspect/read/upload and copy executes nothing | `PB-HC-7-10`, `WP-8.3-6` |
| A11Y-18 | Readiness exposes every non-pass | Satisfied, unsatisfied, unresolved, not-run, stale distinct | `WP-8.5`, `PB-HC-3-6` |

## Context-Change Focus Contract

| Rule | Required behavior | Verification | Trace |
|---|---|---|---|
| AF-01 | Every deliberate context change has a programmatically focusable named destination | Inspect tree; invoke by keyboard | `W22` SC 2.4.3, `INFERENCE-UX` |
| AF-02 | Scripted focus moves exactly once; status-only updates do not move focus | Record focus events and speech | `W22` SC 2.4.3, 4.1.3, `INFERENCE-UX` |
| AF-03 | Destination focus is visible and unobscured at all widths | Visual evidence plus keyboard record | `W22` SC 2.4.7, 2.4.11 |
| AF-04 | Recovery/Back restores trigger if valid, otherwise next logical control—not body/top | Record before/after target | `W22` SC 2.4.3, `INFERENCE-UX` |
| AF-05 | A focused heading is not duplicated through a live region | Compare spoken output/count | `W22` SC 4.1.3, `INFERENCE-UX` |

## Announcement Contract

| Event | Delivery and content | Trace |
|---|---|---|
| Loading/success | Polite status once; name operation/result | `W22` SC 4.1.3 |
| Input error | Associated description; summary names field/problem/correction | `W22` SC 3.3.1, 4.1.3 |
| Blocked | Exactly-once focus to heading; reason, owner, unavailable action, recovery | `WP-8.3-2`, `W22` SC 2.4.3, `INFERENCE-UX` |
| Recovery | Exactly-once focus; required action, retained evidence, recheck scope | `WP-8.3-2`, `INFERENCE-UX` |
| Readiness | Polite changed counts; details remain navigable | `WP-8.3-2`, `W22` SC 4.1.3 |
| Stale source | Exactly-once focus to independent stale heading; source/reason/recovery | `PB-HC-3`, `WP-8.3-2`, `INFERENCE-UX` |
| Copied | Polite status; focus stays on copy; nothing executed/uploaded | `WP-8.3-7`, `W22` SC 4.1.3 |
| Clipboard failure | Associated error with retry/manual fallback | `WP-8.3-7`, `W22` SC 3.3.1, 4.1.3 |

## Required Fixtures and Exit

Required evidence covers all 15 mode × audience rows, all 32 state × width rows, errors, role/mode change, deep link, refresh, Back, long values, 2D equivalents, clipboard outcomes, source drift, and focus restoration. Accessibility conformance verification remains incomplete until implementation evidence exists for every A11Y/AF rule, automated findings are manually triaged, keyboard/screen-reader checks pass, and the organization confirms its baseline. This plan is not a conformance claim, and those future implementation checks do not add a Lane B completion blocker. (`WP-8.5`, `CONFORMANCE_DEPENDENCY`)
