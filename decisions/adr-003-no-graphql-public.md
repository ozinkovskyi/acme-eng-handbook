# ADR-003: REST for public API, GraphQL internal only

**Status**: Accepted (2024-08-29)
**Supersedes**: none

## Context

Engineering proposed exposing a GraphQL endpoint to customers as a "thin client SDK alternative". This ADR is the rejection of that proposal.

## Decision

- Customer-facing API is **REST/JSON only**. OpenAPI 3.1 spec at [acme-api-gateway/openapi.yaml](https://github.com/ozinkovskyi/acme-api-gateway/blob/main/openapi.yaml).
- The workflows-engine has a GraphQL schema for internal use only (admin-ui, internal tools). Not exposed to customers.

## Why

1. **Operational simplicity.** GraphQL N+1 monitoring, query cost analysis, persisted queries — these are all real costs we'd take on. We don't have engineers begging for it.
2. **Auth model.** REST scopes per endpoint are simple to reason about. GraphQL field-level auth is its own discipline.
3. **Customer surface.** Customers want predictable rate limits. GraphQL's "one POST with arbitrary cost" is hostile to rate limiting.
4. **The internal use case** (admin-ui needing complex queries) is real, and GraphQL is genuinely a good fit there.

## Trade-offs accepted

- We hand-build the SDKs (acme-sdk-js, acme-sdk-python) because we don't have GraphQL codegen
- Some customers asking for GraphQL get told "no, but here's the OpenAPI client"
- The admin-ui's queries are sometimes more complex than the REST API would gracefully support — that's fine, that's why we have GraphQL internally

## When to revisit

- > 20% of customer support tickets ask "do you have GraphQL?"
- A specific use case (e.g. nested data fetching for a mobile SDK) is shown to be 10x easier in GraphQL
