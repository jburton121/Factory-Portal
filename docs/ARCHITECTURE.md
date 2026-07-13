# Factory Portal Architecture Context

## Status

Planning contract only. This document does not select a framework, hosting platform, authentication provider, or production architecture.

## System Boundary

Factory Portal is a human-facing guide and prompt-preparation experience. Factory Core remains in the Factory Starter Kit and is not reimplemented here.

## Conceptual Components

1. **Source-backed content layer** — presents plain-language Factory guidance with immutable source provenance.
2. **Decision and readiness layer** — evaluates greenfield, brownfield, and multi-repository prerequisites and shows blocked/recovery states.
3. **Responsive experience layer** — presents the same governed process to five audiences across mobile and desktop layouts.
4. **Prompt-generation boundary** — turns explicit user inputs into a copyable prompt for Codex, Claude Code, or Cursor.
5. **Local-tool boundary** — the selected local coding tool confirms paths, inspects repositories, reports conflicts, and proposes changes.
6. **Verification and evidence layer** — records deterministic reports, source versions, gaps, and next actions.

## Trust Boundary

```text
Browser / Portal
  - displays guidance
  - collects explicit text selections
  - generates copyable prompt text
  - never reads or uploads local project directories

User
  - chooses the tool and target path
  - reviews the generated prompt
  - explicitly launches the local tool

Local coding tool
  - confirms absolute target path
  - inspects before writing
  - stops on conflicts or unknown boundaries
  - reports evidence and remains PLANNING_ONLY
```

## Architectural Constraints

- No opaque remote execution as the primary bootstrap path.
- No silent overwrite or silent fallback.
- No inference of business ownership from code alone.
- No source guidance without immutable provenance or unresolved classification.
- No framework or platform decision during the current correction/lane planning work.
