# Factory Portal Verification

## Current Verification Scope

The repository currently contains planning documentation. Verification therefore checks source authority, repository state, path ownership, posture, and artifact completeness. It does not claim application tests exist.

## Correction PR Checks

Run from the correction checkout:

```powershell
git status --short --branch
git diff --check
git diff --name-status origin/main...HEAD
git log --oneline origin/main..HEAD
```

Confirm:

- The PR remains draft until Mark reviews it.
- No production code or executable installer is present.
- `AGENTS.md` and every project-context document exist.
- `PHASE_BRIEF.md` is clearly non-canonical while sponsor source/approval is pending.
- `00_CONTEXT_CONFIRMATION.md` records issues #1–#4 and merged PR #5.
- `01_LANE_LAUNCH_PROPOSAL.md` does not use `3b46385` as the lane base.
- The exact correction-PR merge SHA is recorded before lane launch.

## Source-Pin Check

```powershell
git -C 'N:\Factory-Portal-WorkSpace\factory-starter-kit' rev-parse HEAD
```

Expected:

```text
06646d789c82cff25cb0acd45372d85274d21750
```

## Lane Setup Check

For every lane, confirm:

- correct branch name;
- clean tracked tree before launch;
- exact reviewed common base;
- Phase Brief and Portal context spine present;
- writes restricted to the lane-owned path;
- remote branch and draft PR created only after launch approval.

Approved common base for the current lane launch:

```text
3c6aea4fa6e3fc8c07e51cfef227a9d5e3664b43
```

Remote lane branches were created only after the launch decision was relayed on 2026-07-13. A lane draft PR is not required until that lane has a reviewable outline commit.

## Factory Validator Status

- `knowledge_lint`: not applicable until a compatible Factory run/context is initialized; no run exists.
- `stage-lint`: not applicable; no Factory stage exists.
- `pack-lint`: not applicable; no Factory pack exists.

Never report these validators as passing when they did not run.
