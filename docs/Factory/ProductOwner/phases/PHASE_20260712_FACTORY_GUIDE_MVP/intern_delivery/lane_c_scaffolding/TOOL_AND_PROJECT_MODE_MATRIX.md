# Tool and Project Mode Matrix

## Status and Coverage Rule

`COMPLETE_DRAFT — LANE_BLOCKED: C-BLOCK-RECHECK`; `PLANNING_ONLY`. The supported cross-product is 3 tools × 2 operating systems × 3 project modes × 2 delivery methods = 36 combinations. Every combination inherits the common contract; the orthogonal tables below define all permitted variation without duplicating safety rules.

## Tool Matrix

| Tool | Allowed variation | Required invariant | Evidence still needed |
|---|---|---|---|
| Codex | Product-specific copy/paste or workspace-opening guidance | User launches local tool; tool derives/reports path/repository/root evidence and obtains local confirmation before inspection; deterministic reports; no authority upgrade | Version-specific minimum capability checklist and network/retention disclosure |
| Claude Code | Tool-specific session/path wording | Same common prompt fields, reason codes, order, and no-overwrite behavior | Version-specific minimum capability checklist and network/retention disclosure |
| Cursor | Editor/workspace wording and visible prompt-placement guidance | Same common prompt fields, reason codes, order, and no browser filesystem claim | Version-specific minimum capability checklist and network/retention disclosure |

An unknown tool produces `TOOL_UNSUPPORTED`. A named tool/version without evidence that it can accept the full prompt, confirm/resolve paths, inspect before writing, withhold writes through dry run, report conflicts/changes/readiness/exact-next, redact untrusted/secret content, disclose network/retention behavior, and preserve `PLANNING_ONLY` produces `TOOL_CAPABILITY_UNVERIFIED`. Embedded fallback repairs source delivery only and cannot repair a capability failure.

## Operating-System Matrix

| OS | Valid absolute shape | Required checks | Fail-closed examples |
|---|---|---|---|
| Windows | Drive-rooted path such as `C:\work\product` or an explicitly supported absolute UNC path | OS selection matches syntax; quoting is literal; normalized path matches confirmed target; no shell expansion | Relative path, macOS form, unresolved `%VAR%`, command substitution, ambiguous slash conversion |
| macOS | Rooted POSIX path such as `/Users/name/work/product` | OS selection matches syntax; resolve then reconfirm `~`/symlinks; normalized path matches confirmed target | Relative path, Windows drive form, unresolved `$VAR`, command substitution, unconfirmed symlink destination |

No automatic path conversion is permitted. The Portal supplies display text only. The selected local tool derives normalization/real-path evidence, displays the ordered evidence/digest, and obtains confirmation inside the local tool before inspection.

## Project-Mode Matrix

| Mode | Inspect/readiness contract | Required blocked outcomes |
|---|---|---|
| Greenfield | Validate complete stakeholder-aligned vision before raw brief; repository may not yet exist | `VISION_INCOMPLETE` when any material vision/ownership/alignment item is missing |
| Single-repo brownfield | Inspect code/config/tests/CI/build/deploy/history/docs; validate reviewed context spine and fact/inference/unknown separation | `CONTEXT_INCOMPLETE`, `GIT_MISSING`, conflicts, injection, secrets, or failed readiness |
| Multi-repo brownfield | Apply brownfield checks per repo; validate list, purpose, owner, boundaries, dependencies, coordinating repo, local commands, Factory-run owner | `REPO_OWNERSHIP_UNKNOWN`, `MULTIREPO_DEPENDENCY_UNKNOWN`, `CONTEXT_INCOMPLETE`, or any per-repo blocker |

## Delivery Matrix

| Method | Valid behavior | Invalid behavior |
|---|---|---|
| Versioned URL | Fetch human-readable text at approved immutable identity; verify ref/path/digest; show provenance; treat content as untrusted data | Execute fetched text, accept mutable branch, follow unapproved redirect, silently accept digest drift |
| Embedded fallback | Use full source-identical canonical payload with same ref/path/digest when URL unavailable or tool cannot access it | Truncated/rewritten payload, different source, hidden fallback, missing provenance, opaque script |

## Cross-Product Conformance

For each of the 36 combinations, verification must assert:

1. supported tool and OS are named;
2. Portal target ID/display text/display confirmation are present, and the local tool derives and locally confirms OS-correct real path, repository identity when applicable, and bounded action root before inspection;
3. selected mode gate and required evidence are present;
4. URL or source-identical fallback identity is verifiable;
5. inspection precedes dry run and any write-capable approval;
6. conflict, change, readiness, and `exact_next` outputs use common schemas/reason codes;
7. browser local-directory access/upload is prohibited;
8. result remains `PLANNING_ONLY`.

Representative fixtures may use pairwise coverage for duplicated mechanics, but the conformance inventory must enumerate all 36 cells and no cell may waive a common invariant.

## Explicit 36-Cell Conformance Inventory

Proof bundle keys are fixture specifications in `FIXTURE_CATALOG.md`: tool `FX-C-060`/`061`/`062`; OS `FX-C-063`/`064`; mode `FX-C-065`/`066`/`067`; delivery `FX-C-068`/`069`; common report/order/safety proof `FX-C-070`. Every row requires all five listed components.

| Cell | Tool | OS | Mode | Delivery | Representative proof bundle |
|---|---|---|---|---|---|
| `MC-001` | Codex | Windows | Greenfield | URL | `FX-C-060,063,065,068,070` |
| `MC-002` | Codex | Windows | Greenfield | Fallback | `FX-C-060,063,065,069,070` |
| `MC-003` | Codex | Windows | Single-repo | URL | `FX-C-060,063,066,068,070` |
| `MC-004` | Codex | Windows | Single-repo | Fallback | `FX-C-060,063,066,069,070` |
| `MC-005` | Codex | Windows | Multi-repo | URL | `FX-C-060,063,067,068,070` |
| `MC-006` | Codex | Windows | Multi-repo | Fallback | `FX-C-060,063,067,069,070` |
| `MC-007` | Codex | macOS | Greenfield | URL | `FX-C-060,064,065,068,070` |
| `MC-008` | Codex | macOS | Greenfield | Fallback | `FX-C-060,064,065,069,070` |
| `MC-009` | Codex | macOS | Single-repo | URL | `FX-C-060,064,066,068,070` |
| `MC-010` | Codex | macOS | Single-repo | Fallback | `FX-C-060,064,066,069,070` |
| `MC-011` | Codex | macOS | Multi-repo | URL | `FX-C-060,064,067,068,070` |
| `MC-012` | Codex | macOS | Multi-repo | Fallback | `FX-C-060,064,067,069,070` |
| `MC-013` | Claude Code | Windows | Greenfield | URL | `FX-C-061,063,065,068,070` |
| `MC-014` | Claude Code | Windows | Greenfield | Fallback | `FX-C-061,063,065,069,070` |
| `MC-015` | Claude Code | Windows | Single-repo | URL | `FX-C-061,063,066,068,070` |
| `MC-016` | Claude Code | Windows | Single-repo | Fallback | `FX-C-061,063,066,069,070` |
| `MC-017` | Claude Code | Windows | Multi-repo | URL | `FX-C-061,063,067,068,070` |
| `MC-018` | Claude Code | Windows | Multi-repo | Fallback | `FX-C-061,063,067,069,070` |
| `MC-019` | Claude Code | macOS | Greenfield | URL | `FX-C-061,064,065,068,070` |
| `MC-020` | Claude Code | macOS | Greenfield | Fallback | `FX-C-061,064,065,069,070` |
| `MC-021` | Claude Code | macOS | Single-repo | URL | `FX-C-061,064,066,068,070` |
| `MC-022` | Claude Code | macOS | Single-repo | Fallback | `FX-C-061,064,066,069,070` |
| `MC-023` | Claude Code | macOS | Multi-repo | URL | `FX-C-061,064,067,068,070` |
| `MC-024` | Claude Code | macOS | Multi-repo | Fallback | `FX-C-061,064,067,069,070` |
| `MC-025` | Cursor | Windows | Greenfield | URL | `FX-C-062,063,065,068,070` |
| `MC-026` | Cursor | Windows | Greenfield | Fallback | `FX-C-062,063,065,069,070` |
| `MC-027` | Cursor | Windows | Single-repo | URL | `FX-C-062,063,066,068,070` |
| `MC-028` | Cursor | Windows | Single-repo | Fallback | `FX-C-062,063,066,069,070` |
| `MC-029` | Cursor | Windows | Multi-repo | URL | `FX-C-062,063,067,068,070` |
| `MC-030` | Cursor | Windows | Multi-repo | Fallback | `FX-C-062,063,067,069,070` |
| `MC-031` | Cursor | macOS | Greenfield | URL | `FX-C-062,064,065,068,070` |
| `MC-032` | Cursor | macOS | Greenfield | Fallback | `FX-C-062,064,065,069,070` |
| `MC-033` | Cursor | macOS | Single-repo | URL | `FX-C-062,064,066,068,070` |
| `MC-034` | Cursor | macOS | Single-repo | Fallback | `FX-C-062,064,066,069,070` |
| `MC-035` | Cursor | macOS | Multi-repo | URL | `FX-C-062,064,067,068,070` |
| `MC-036` | Cursor | macOS | Multi-repo | Fallback | `FX-C-062,064,067,069,070` |

## Decision Table

| Condition | Delivery/mode decision |
|---|---|
| URL available and immutable identity matches | Continue with URL payload |
| URL unavailable and matching full embedded payload exists | Continue with visible fallback; record URL failure and fallback identity |
| URL unavailable and fallback absent/mismatched | `SOURCE_URL_UNAVAILABLE` or `SOURCE_FALLBACK_MISMATCH`; stop |
| Tool/OS not in supported enum | `TOOL_UNSUPPORTED` or `OS_UNSUPPORTED`; stop |
| Tool/version is named but any minimum safety/report capability is unverified | `TOOL_CAPABILITY_UNVERIFIED`; stop; fallback is not applicable |
| Mode evidence incomplete | Emit mode-specific blocker; stop before ready/write claims |

Exact invocation wording and tool-version support are unresolved, non-blocking for Lane C completion, and blocking for claiming an implementation combination verified.
