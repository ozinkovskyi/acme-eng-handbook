# ADR-001: Polyrepo over monorepo

**Status**: Accepted (2024-03-12)
**Deciders**: head-of-engineering, platform-architect, tech-leads

## Context

We had to choose how to lay out our code for the Acme platform. The options were:

1. Single monorepo (everything in one repo)
2. Polyrepo (one repo per service)
3. Hybrid (related services together, but separated by domain)

At the time of this decision, the team was 6 engineers. We had no shared tooling (no Bazel/Pants/Nx experience), no monorepo veterans, and no strong opinions either way.

## Decision

We chose **polyrepo**: one repo per service. Each `acme-*` repo is independent. Shared code lives in published libraries (`acme-sdk-js`, `acme-sdk-python`).

## Why

1. **No tooling investment required.** Standard GitHub workflows, no monorepo tools to set up.
2. **Service-level ownership clarity.** Each repo has a clear owner. CODEOWNERS files work cleanly.
3. **Deploy independence.** No "build the world" CI; each repo builds and deploys itself.
4. **Faster onboarding to a single service.** New engineer clones one repo, not 30.

## Trade-offs we accepted

- **Cross-repo refactors are painful.** Changing a shared API across 8 consumers means 8 PRs.
- **Versioning shared libraries is overhead.** We solved this with strict semver + npm/PyPI publishing.
- **CI duplication.** Every repo has its own GitHub Actions setup. We mitigate with a [shared workflow template](https://github.com/ozinkovskyi/.github).

## When to revisit

- If we exceed 50 repos AND find ourselves bundling 5+ related PRs together regularly
- If a unified deploy story (chart-of-charts, etc.) becomes simpler than per-repo
- If we hire someone with monorepo experience who has the bandwidth to lead a migration

As of 2026-05, none of these are true. Decision remains accepted.

## ADR-004 (planned): single-CI vs per-repo CI

After 30 repos, our per-repo CI is showing strain (cross-repo refactor PRs require manual orchestration). Tech leads to draft ADR-004 by end of 2026-Q2 evaluating a shared CI orchestrator vs status quo.
