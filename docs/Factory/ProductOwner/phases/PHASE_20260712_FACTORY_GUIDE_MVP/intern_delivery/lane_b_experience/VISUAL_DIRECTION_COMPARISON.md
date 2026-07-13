# PORTAL-B Visual Direction Comparison

## Status

`LANE_BLOCKED — B-BLOCK-VISUAL; NO VISUAL COMPARISON PERFORMED`

The original three visual-direction artifacts are unavailable in the Portal repository and workspace evidence supplied to PORTAL-B. PORTAL-B has not seen those artifacts, has not compared them, and does not claim that any direction satisfies the brief or accessibility requirements.

This document does not invent replacement directions. It defines the evidence package, comparison rubric, and decision process to use if Mark provides the original artifacts or explicitly authorizes three new replacement directions. Mark owns both that authorization decision and the final visual decision.

## Evidence Required for Each Original Direction

This evidence shape is a proposed review mechanism (`INFERENCE-UX`) implementing the three-direction requirement and Mark-owned decision (`WP-8.3-8-9`). It does not assert facts about unseen artifacts.

Each direction must be identified without renaming or reconstructing it and provide:

1. Original direction name/identifier, author, date, version, and source location.
2. Representative screens for Start here, a project-mode gate, a blocked/recovery result, readiness, and prompt review/copy.
3. Evidence at or adaptable to 320, 768, 1024, and 1440 px.
4. Typography, color, spacing, focus, icon, status, and interactive-state samples.
5. Rationale mapping visual choices to plain language, progressive disclosure, human authority, and trustworthy/safe behavior.
6. All critical states: loading, success, error, blocked, recovery, readiness, stale-source, and copied.
7. Accessible-content order or semantic intent for any diagram, multi-column layout, or disclosure.
8. Known limitations, unresolved assets/licensing, and any implementation assumptions.

If any package is materially incomplete, record `INSUFFICIENT_EVIDENCE`; do not fill gaps from memory.

## Comparison Rubric

Use a 0–3 evidence score for each criterion:

- `0`: contradicted or no evidence
- `1`: partial/ambiguous evidence
- `2`: adequate evidence with minor gaps
- `3`: strong evidence across representative flows/states/widths

Scores organize evidence; they do not make the final decision. Any safety/accessibility gate failure remains visible regardless of total.

| Criterion | Governing evidence | Review question | Gate |
|---|---|---|---|
| Next-decision clarity | `WP-8.3-2`, `INFERENCE-UX` | Is the active decision and primary action immediately understandable without exposing full Factory vocabulary? | Required |
| Human authority | `PB-HC-4-6` | Are decision owner, review, and approval boundaries visible without implying AI autonomy? | Required |
| False-readiness resistance | `PB-HC-3-6`, `WP-8.5` | Are failed, unknown, unresolved, stale, and ready states unmistakably distinct without color-only meaning? | Required |
| Browser/local-tool boundary | `PB-HC-7-10` | Does target-path/prompt UI avoid any suggestion that the browser inspected, uploaded, or executed local content? | Required |
| Mode coverage | `WP-8.3-1`, `PB-HC-11-13` | Can greenfield, single-repo, and multi-repo evidence be presented without one mode becoming a visual afterthought? | Required |
| Audience accessibility | `WP-8.3-1` | Can all five audiences use one process contract with role-appropriate emphasis? | Required |
| Responsive resilience | `WP-8.3-4-5`, `W22` SC 1.4.10 | Does the direction support 320/768/1024/1440 and mobile step sequences without horizontal process dependency? | Required |
| Keyboard/focus clarity | `WP-8.3-6`, `W22` SC 2.1.1, 2.4.1, 2.4.3, 2.4.7, 2.4.11 | Are focus, order, skip navigation, blocked recovery, and copy actions visually supportable? | Required |
| Contrast and non-color meaning | [`W22` dated Recommendation](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) SC 1.4.1, 1.4.3, 1.4.11 | Can all text, controls, focus, and states meet applicable AA contrast without undermining the direction? | Required |
| Typography/readability | `WP-8.3-8-9`, `INFERENCE-UX` | Is hierarchy calm, professional, readable, and suitable for long governed content? | Review |
| Progressive disclosure | `PB-HC-3-10`, `INFERENCE-UX` | Can optional detail recede while safety, source, gate, and recovery stay visible? | Required |
| Professional fit | `WP-8.3-8-9` | Does it avoid neon AI gradients, glowing purple/cyan spectacle, robots, decorative networks, and unsupervised-execution cues? | Required |
| Content density | `WP-8.3-4-5`, `INFERENCE-UX` | Can long evidence lists, repository maps, and prompt text remain scannable? | Review |
| State completeness | `WP-8.3-2` | Are all required states represented with a coherent visual grammar? | Required |
| Feasibility and scope | `PB-HC-1`, `PB-HC-7-10` | Can the direction fit the bounded MVP without introducing hosting/authentication/platform scope? | Review |

## Evidence Table to Complete

| Criterion | Direction 1 evidence/score | Direction 2 evidence/score | Direction 3 evidence/score | Finding / risk |
|---|---|---|---|---|
| Next-decision clarity | `NOT REVIEWED` | `NOT REVIEWED` | `NOT REVIEWED` | Original artifacts missing. |
| Human authority | `NOT REVIEWED` | `NOT REVIEWED` | `NOT REVIEWED` | Original artifacts missing. |
| False-readiness resistance | `NOT REVIEWED` | `NOT REVIEWED` | `NOT REVIEWED` | Original artifacts missing. |
| Browser/local-tool boundary | `NOT REVIEWED` | `NOT REVIEWED` | `NOT REVIEWED` | Original artifacts missing. |
| Responsive/accessibility gates | `NOT REVIEWED` | `NOT REVIEWED` | `NOT REVIEWED` | Original artifacts missing. |
| Professional fit and density | `NOT REVIEWED` | `NOT REVIEWED` | `NOT REVIEWED` | Original artifacts missing. |

No score, ranking, recommendation, or inferred winner is valid while these cells remain `NOT REVIEWED`.

## Decision Process

The process below is `WP-8.3-8-9` plus `INFERENCE-UX`; the unresolved evidence and Mark decision comprise the sole lane blocker, `B-BLOCK-VISUAL`.

1. Coordinator supplies the original, versioned evidence package for all three directions.
2. PORTAL-B records evidence without modifying the directions.
3. Accessibility and safety gates are checked first; a gate failure cannot be offset by aesthetic scoring.
4. Comparative scores, evidence links, risks, and unresolved questions are presented to Mark.
5. Mark selects a direction, requests a bounded revision/composite, or asks for further evidence.
6. The recorded decision identifies selected source/version and any conditions; only then may downstream visual acceptance criteria be finalized.

A composite is not automatically authorized: combining directions could create a new direction and therefore requires Mark's explicit decision.

## Decision Requested from Mark

Please either provide/identify the original three artifacts or explicitly authorize three new replacement directions. After the authorized evidence set is available and compared, decide one of the following:

- select one original direction;
- request a specifically bounded revision with named conditions;
- explicitly authorize a new/composite exploration; or
- defer the visual choice and keep Lane B blocked.

Until then, PORTAL-B remains `LANE_BLOCKED`. The planning wireframes define structure and behavior only; they are not substitute visual directions.
