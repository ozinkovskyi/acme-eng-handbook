# ADR-002: TypeScript + Python + Go as primary languages

**Status**: Accepted (2024-04-18)
**Supersedes**: none

## Context

We needed to pick a stable language set. Hiring is the long pole: every additional language doubles the recruiting surface and halves the team's depth in each.

## Decision

We adopt **three primary languages**:
- **TypeScript** — frontend, API edge, BullMQ workers, integrations
- **Python** — workflow engine, data pipelines, ML
- **Go** — CPU-sensitive services (auth-svc token mint, notifications fan-out)

We adopt **two secondary languages**:
- **HCL** — Terraform only
- **SQL** — Snowflake transforms

We do NOT adopt:
- **Java / Kotlin** — too much rebuild cost; great workforce but our existing skill is elsewhere
- **Rust** — would be great for the worker pool, but we don't have a Rust expert and onboarding cost is steep
- **Ruby** — irrelevant; no compelling use case

## Why these three

| Language | Strength | Where used |
|---|---|---|
| TypeScript | Velocity, ecosystem, full-stack | Edge HTTP, integrations, frontend |
| Python | ML/data ecosystem, expressiveness | Engine, data pipelines, ML |
| Go | Performance, simplicity, ops story | Auth, notification fan-out |

## When to revisit

- We hit a hard performance ceiling that TypeScript or Python can't reach for a hot path → consider Rust for that one path
- We struggle to hire Python engineers → consider Rust as a Python alternative
- We discover a third-party library we depend on is dropping support for any of these

As of 2026-05, no signal to revisit.
