# Acme Engineering Handbook

Internal handbook for the Acme Workflow engineering team. Replaces our previous Notion + Confluence sprawl. Single source of truth for: how we work, how we make decisions, how we onboard, and how we deploy.

## Table of contents

- [Working here](./working-here/) — culture, comms, calendar
- [Engineering practices](./practices/) — code review, testing, observability
- [On-call](./on-call/) — rotation, runbooks index, escalation
- [Architecture](./architecture/) — system overview, ADR index
- [Onboarding](./onboarding/) — first 30 days
- [Decisions](./decisions/) — ADRs
- [Security](./security/) — secure-by-default patterns

## How to update this

1. Open a PR with your changes
2. Tag the affected page's owner (see [./owners.md](./owners.md))
3. Owner approves within 2 business days; if not, the change merges with a "no objection" tag
4. CI publishes the static site at https://handbook.acmeworkflow.example/

## Why is this in git?

Because:
1. **Diffable** — Notion edits are invisible; git shows who changed what and why
2. **Reviewable** — PRs force a moment of "is this the right thing to say?"
3. **Testable** — broken links, missing pages, stale ADRs are detectable by CI
4. **Searchable from the terminal** — `grep` works, `notion search` doesn't
