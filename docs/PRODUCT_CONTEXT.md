# Factory Portal Product Context

## Product Purpose

Factory Portal is the internal-first, human-facing entry point to Factory. It should help first-time users understand the next decision, establish the context required for safe adoption, and reach a verified first `PLANNING_ONLY` Factory run without replacing Factory Core.

## Intended Audiences

- Product Owners
- Technical leads
- QA leads
- Stakeholders
- Non-technical operators

## Project Modes

- Greenfield projects
- Existing single-repository projects
- Existing multi-repository products

## Core Product Contract

- Lead with the next decision and use progressive disclosure.
- Keep human authority visible at consequential checkpoints.
- Show a visible `Not ready for Factory` outcome when a greenfield vision is materially incomplete.
- Require an inspected, evidence-backed repository context spine for brownfield adoption.
- Halt multi-repository adoption when material repository, ownership, or dependency boundaries are unknown.
- Trace normative guidance to a visible immutable Factory Starter Kit source.
- Generate safe prompts for a local coding tool; the browser does not inspect or upload local project files.
- Preserve `PLANNING_ONLY` unless an approved execution contract explicitly changes it.

## Current Delivery Boundary

The intended phase outcome is an internal Factory Portal MVP. The current correction and lane assignment are planning-only inputs to that outcome. They do not authorize implementation.

## Source Classification

### Observed facts

- The target repository is `https://github.com/jburton121/Factory-Portal`.
- The canonical process repository is `https://github.com/EduardoRemedios/factory-starter-kit`.
- The pinned process commit is `06646d789c82cff25cb0acd45372d85274d21750`.
- PR #5 merged the initial setup without Mark's required review.
- Mark requested a correction PR before lane launch.
- PR #6 merged the correction setup at `3c6aea4fa6e3fc8c07e51cfef227a9d5e3664b43`.
- On 2026-07-13, repository owner Jack relayed Mark's decision that the Phase Brief is approved for the planning lanes, Eduardo's missing revised brief is waived as a lane blocker, and PORTAL-A/B/C may launch.

### Inferences

- The MVP will likely need a content provenance model, responsive application shell, and deterministic prompt-generation boundary. These remain planning hypotheses until reviewed.

### Waived for planning-lane launch

- Eduardo's revised source brief is not present in the repository or workspace. Mark's waiver, relayed by Jack on 2026-07-13, means its absence does not block these planning lanes; the file must not be represented as reviewed.

### Unresolved

- Theo's feature review is deferred and absent.
- The original visual-direction evidence is unavailable.
- Hosting, authentication, analytics, localization, and tenancy decisions are outside the current approved planning boundary.
