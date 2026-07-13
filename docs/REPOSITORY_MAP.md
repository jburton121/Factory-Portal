# Factory Portal Repository Map

## Coordinating Repository

| Repository | Purpose | Authority |
|---|---|---|
| `jburton121/Factory-Portal` | Portal product context, phase planning, lane artifacts, and eventual Portal implementation after authorization | Coordinating repository for this phase |
| `EduardoRemedios/factory-starter-kit` | Factory Core process, Product Owner process, validators, and canonical process guidance | Canonical process repository at commit `06646d789c82cff25cb0acd45372d85274d21750` |

## Local Workspace Evidence

| Path | Role | Mutability for this assignment |
|---|---|---|
| `N:\Factory-Portal-WorkSpace\Factory-Portal` | Coordinator shared-record checkout | Shared planning records only |
| `N:\Factory-Portal-WorkSpace\Ai development Work` | Primary Portal checkout that owns worktrees | Keep clean; synchronize reviewed `main` |
| `N:\Factory-Portal-WorkSpace\factory-starter-kit` | Pinned process-source checkout | Read-only |
| `N:\Factory-Portal-A` | PORTAL-A worktree | Lane A owned path only after launch approval |
| `N:\Factory-Portal-B` | PORTAL-B worktree | Lane B owned path only after launch approval |
| `N:\Factory-Portal-C` | PORTAL-C worktree | Lane C owned path only after launch approval |

Local paths are evidence for the current workstation, not portable source identifiers.

## Branch Ownership

| Branch | Owner/scope |
|---|---|
| `main` | Reviewed shared state only |
| `codex/factory-portal-review-corrections` | Mark-requested correction PR |
| `agent/record-lane-launch` | Shared launch-decision record |
| `codex/factory-portal-lane-a-content` | PORTAL-A artifacts only |
| `codex/factory-portal-lane-b-experience` | PORTAL-B artifacts only |
| `codex/factory-portal-lane-c-scaffolding` | PORTAL-C artifacts only |

## Repository Rules

- Do not push the local workspace container or the Starter Kit checkout into Factory Portal.
- Do not edit another lane's directory.
- Shared canonical and integration files require coordinator ownership and Mark review.
- Every PR stays draft until Mark reviews it.
- Do not merge without Mark's recorded authorization.
