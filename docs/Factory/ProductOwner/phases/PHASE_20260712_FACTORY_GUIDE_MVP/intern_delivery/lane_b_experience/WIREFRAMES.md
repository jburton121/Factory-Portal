# PORTAL-B Low-Fidelity Wireframes

## Status and Use

- Status: `COMPLETE_DRAFT — LANE_BLOCKED: B-BLOCK-VISUAL; STRUCTURE/BEHAVIOR ONLY`
- Posture: `PLANNING_ONLY`
- These Markdown wireframes are not production UI, visual directions, or evidence that the unavailable original designs were reviewed.
- Reading/DOM order follows the numbered regions even when wide layouts place regions side by side.
- Mark's final visual decision remains pending.

`B-BLOCK-VISUAL` is the sole Lane B completion blocker. These wireframes do not resolve it; cross-lane schema/content reconciliation and future implementation evidence remain non-lane dependencies.

## Wireframe Trace Classification

These are structural `INFERENCE-UX` renderings of sourced rules, not new visual requirements.

| Wireframe | Source-backed rule(s) | Proposed mechanics/status |
|---|---|---|
| Shared shells | `WP-8.3-1-6`, `PB-HC-1`, `PB-HC-3-10` | Region placement/order is `INFERENCE-UX` |
| Start/audience/mode | `WP-8.3-1`, `PB-HC-11-13` | Control grouping is `INFERENCE-UX` |
| Greenfield gate/blocked | `PB-HC-4-6`, `PB-HC-11`, `WP-8.3-2` | Counts/card layout are `INFERENCE-UX` |
| Single-repository gate | `PB-HC-7-12`, `SK-A-3`, `SK-AR-2/5` | Report-status controls are an `INTEGRATION_DEPENDENCY` on Lane C schema |
| Multi-repository gate | `PB-HC-13`, `SK-O-0.3` | Record/table mechanics are `INFERENCE-UX` |
| Readiness | `PB-HC-3-6`, `WP-8.5` | Group layout is `INFERENCE-UX` |
| Error/loading | `WP-8.3-2`, `W22` SC 3.3.1, 4.1.3 | Focus/announcement mechanics are `INFERENCE-UX` |
| Stale source | `PB-HC-3`, `PB-HC-14-15`, `WP-8.3-2` | Final reason code is an `INTEGRATION_DEPENDENCY` on Lane C |
| Prompt/copy | `WP-8.3-7`, `PB-HC-7-10` | Final schema is an `INTEGRATION_DEPENDENCY` on Lane C |
| Recovery | `WP-8.3-2`, `PB-HC-3-6` | Retention/restoration is `INFERENCE-UX` |

## Shared Shell — 320 px

```text
+----------------------------------+
| [1] Skip to main content         |  visible on focus
| [2] Factory Portal               |
|     PLANNING_ONLY                |
| [3] Menu                         |
+----------------------------------+
| [4] Your route                   |
|     Product Owner · Greenfield   |
|     [Change]                     |
|     Step 2 of 5                  |
+----------------------------------+
| [5] MAIN: <decision heading>     |
|     Owner: <human role>          |
|     Why this matters             |
|     Source: <repo @ commit>      |
|                                  |
|     <instructions / controls>    |
|     <associated status/errors>   |
|                                  |
|     [Primary action]             |
|     [Safe secondary action]      |
+----------------------------------+
| [6] Optional help [Show]         |
| [7] Source/version · Privacy     |
+----------------------------------+
```

Critical gate, source, status, and recovery information is never moved into optional help.

## Shared Shell — 1024/1440 px

```text
+--------------------------------------------------------------------+
| [1] Skip | [2] Factory Portal · PLANNING_ONLY | [3] Navigation     |
+----------------------+---------------------------------------------+
| [4] Route & steps    | [5] MAIN: active decision                   |
| Audience             | Owner · reason · source                     |
| Mode                 |                                             |
| 1 ✓ Start            | Controls / evidence                         |
| 2 • Gate             | Associated errors/status                    |
| 3   Readiness        |                                             |
| 4   Prompt           | [Primary] [Secondary]                       |
| 5   Local tool       |---------------------------------------------|
|                      | [6] Supporting evidence/help                |
+----------------------+---------------------------------------------+
| [7] Immutable source/version · Browser/local-tool boundary          |
+--------------------------------------------------------------------+
```

At 768 px, region [4] becomes a compact progress block above [5] unless both columns remain readable. Visual columns never alter the order `[1]→[7]`.

## Start Here / Audience / Mode

```text
MAIN: What are you starting with?

Choose one project mode. We will not infer this from a path.

( ) A new project (greenfield)
    Start from stakeholder-aligned vision evidence.

( ) One existing repository
    A local coding tool must inspect it before Factory readiness.

( ) Multiple existing repositories
    Ownership, boundaries, and dependencies must be mapped.

[Continue]

Browser boundary:
This site collects only what you enter. It cannot inspect or upload a folder.
```

Audience selection precedes this screen and uses the same pattern for Product Owner, technical lead, QA lead, stakeholder, and non-technical operator. Audience changes explanation, not gate logic.

## Greenfield Vision Gate

```text
MAIN: Is the product vision ready for review?
Owner: Product Owner and consulted stakeholders

Progress: 8 satisfied · 2 unresolved · 1 missing

[Missing] Decision ownership
  Who has authority to resolve scope disagreements?
  [Record owner]

[Unresolved] Success measure
  What observable outcome shows first useful value?
  [Review with stakeholders]

[Satisfied] Intended audience
  Evidence: <user-entered summary>
  [Review]

[Evaluate readiness]
```

No percentage or green completion ring substitutes for the explicit results.

## Greenfield Blocked Result

```text
MAIN: Not ready for Factory

Why progression stopped
Decision ownership is missing and the success measure is unresolved.

What this prevents
A raw brief cannot be prepared truthfully yet.

What to do next
1. Identify the human decision owner.
2. Align on the success measure with consulted stakeholders.
3. Return and re-evaluate all vision checks.

[Return to missing items]
[Review all evidence]

AI may structure the discussion. It cannot invent stakeholder agreement.
```

After deliberate progression, focus moves exactly once to the programmatically focusable blocked-result heading, is visibly focused and unobscured, and is not duplicated through a live region. Recovery/Back restores the triggering control if valid or the next valid logical control. (`W22` SC 2.4.3, 2.4.7, 2.4.11; `INFERENCE-UX`)

## Single-Repository Context-Spine Gate

```text
MAIN: Prepare safe repository inspection

The browser has not inspected your repository.
The selected local tool must inspect before writing.

Repository target path (text only)
[ C:\absolute\project\path                     ]
Help: The local tool will confirm this path. This site cannot.

Inspection must cover
• code and configuration
• tests and CI/CD
• build and deployment files
• history and documentation

Required reviewed context spine
[ ] AGENTS.md                         Unknown
[ ] docs/PRODUCT_CONTEXT.md           Unknown
[ ] docs/PROJECT_STATE.md             Unknown
[ ] docs/ARCHITECTURE.md              Unknown
[ ] docs/REPOSITORY_MAP.md if relevant
[ ] docs/ROADMAP.md
[ ] docs/VERIFICATION.md
[ ] docs/CHANGELOG.md

[Review inspection prompt]
```

The checkboxes above display report status; they are not user-controlled claims of inspection.

## Multi-Repository Map Gate — Mobile Records

```text
MAIN: Confirm repository boundaries

Repository 1 of 3
Name/path text: <declared value>
Purpose: <declared value>
Owner: Missing
Test boundary: Confirmed
Deployment boundary: Unknown
Dependencies: repo-2
State: BLOCKED
[Record owner] [Clarify deployment]

Coordinating source of product truth: Unknown
Factory-run owner repository: Unknown

[Review all repositories]
[Prepare local inspection prompt] (unavailable while blocked)
```

At wide widths these records may become a correctly headed table plus dependency detail. An ordered record representation remains available; no graph-only meaning.

## Readiness Summary

```text
MAIN: Readiness review
Mode: Single-repository brownfield
Source: factory-starter-kit @ 06646d7...
Posture: PLANNING_ONLY

Unsatisfied (1)
! Context-spine human review is pending
  Owner: Technical lead / named reviewer
  [Open recovery]

Unresolved (1)
? Business ownership evidence
  Code cannot establish this fact.
  [Ask product owner]

Satisfied (5)
✓ Repository inspection report received
✓ Required artifact paths reported
...

Result: NOT READY
[Resolve blockers]
```

When all material checks pass, the result says “Ready to review a PLANNING_ONLY launch prompt,” not “Ready to execute.”

## Error Summary and Associated Field

```text
MAIN: Choose your local-tool settings

There are 2 errors
1. [Go to coding tool] Choose a supported coding tool.
2. [Go to target path] Enter an absolute target path.

Coding tool
( ) Codex ( ) Claude Code ( ) Cursor
Error: Choose one coding tool.

Target path (text only)
[ projects/factory ]
Error: Enter an absolute path. The local tool will verify it exists.

[Review prompt]
```

Errors are text, linked/associated to fields, and announced on attempted progression. Correcting one error does not erase valid input or the other error.

## Loading and Failure

```text
[Validate source and prompt]

Status: Validating the source version…
<control remains identifiable; focus remains stable>

If completed: “Source version verified.”
If failed: “Source could not be verified.” [Retry] [Return]
```

This describes Portal-side validation only. It must never read “Scanning your folder” or imply local-tool activity.

## Stale-Source Stop

This is the independent top-level `stale-source` state, not a `blocked` fixture. Source-integrity reasons route here; non-source gate/evidence/authority failures route to `blocked`. (`WP-8.3-2`, `PB-HC-3`, `INFERENCE-UX`)

```text
MAIN: Source changed — prompt copy stopped

Expected source
factory-starter-kit @ 06646d789c82...

Observed source
<different or unverifiable value>

Why this matters
The prompt must match an immutable reviewed source.

[Refresh source-backed content]
[Return to readiness]

Copy prompt: unavailable
```

Expected/observed URLs and hashes wrap at safe break opportunities without changing their programmatic values. Focus moves exactly once to the programmatically focusable stale heading and remains visible/unobscured; recovery restores the trigger or next logical control after all dependent gates are re-evaluated. The stop is not color-only. (`W22` SC 1.4.1, 1.4.10, 2.4.3, 2.4.7, 2.4.11; `INFERENCE-UX`)

## Prompt Review and Safe Copy

```text
MAIN: Review the complete launch prompt

Summary
Tool: Codex
OS: Windows
Mode: Single-repository brownfield
Target path text: C:\absolute\project
Source: factory-starter-kit @ 06646d7...
Posture: PLANNING_ONLY

Safety requirements included
✓ Confirm absolute target path in local tool
✓ Inspect before writing
✓ Show dry-run summary
✓ Stop on conflicts; no overwrite without approval
✓ Produce deterministic change/readiness reports

Complete prompt
+--------------------------------+
| <fully readable/wrapping text> |
| <no concealed safety clauses>  |
+--------------------------------+

[Copy exact prompt]
Copying does not execute, launch a tool, inspect files, or upload anything.
```

Prompt text, absolute paths, URLs, and hashes use safe break opportunities without changing the complete accessible/copied value. Horizontal scrolling is used only for genuinely two-dimensional content and only with a readable equivalent; prompt/code/identifiers are not automatically two-dimensional. (`WP-8.3-4-5`, `WP-8.3-7`, `W22` SC 1.4.10, `INFERENCE-UX`)

## Copied and Clipboard Error

Success (focus remains on copy button):

```text
[Copy exact prompt]
Status: Prompt copied. Nothing was executed or uploaded.
[How to continue in Codex]
```

Failure:

```text
Error: The prompt could not be copied.
[Try again]
[Select prompt manually]
Nothing was executed or uploaded.
```

The manual fallback exposes the same complete prompt; it is not an abbreviated variant.

## Recovery Pattern

```text
MAIN: Resolve repository ownership

Blocked check
Owner for repository “service-a” is unknown.

Required human action
Ask the product/technical owner to identify the accountable repository owner.

What will be kept
✓ repository list
✓ declared purposes
✓ confirmed test boundaries

What will be rechecked
• owner completeness
• dependency and operational boundaries
• overall readiness

[Record clarified owner]
[Return to repository map]
```

## Accessibility Notes for Implementation Planning

- Use native controls and semantic headings/regions before ARIA repair (`W22` SC 1.3.1, 4.1.2).
- Skip link is first relevant page control and visible on focus (`WP-8.3-6`, `W22` SC 2.4.1, 2.4.7).
- Do not visually reorder content away from DOM/focus order (`W22` SC 1.3.2, 2.4.3).
- Do not put essential content only in tooltips, diagrams, placeholder text, or icons (`W22` SC 1.1.1, 1.3.1, 3.3.2).
- Status changes follow `ACCESSIBILITY_VERIFICATION_PLAN.md` (`W22` SC 4.1.3).
- Targets meet SC 2.5.8 or have criterion-level exception evidence (`W22`).
- Contrast/focus are verified in every state after Mark selects a direction (`W22` SC 1.4.3, 1.4.11, 2.4.7; `B-BLOCK-VISUAL`).
