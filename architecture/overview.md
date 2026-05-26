# System overview

## One paragraph

Acme Workflow is a workflow execution platform. Users define workflows (graphs of steps), trigger them via the API or integrations, and we run them on a worker pool. Workflows can pause for human approval, route on conditions, call out to user-provided code, and emit notifications. Pricing is per-execution + per-active-user.

## High-level diagram

```
                  ┌─────────────┐
                  │  admin-ui   │  React 18 + Vite
                  └──────┬──────┘
                         │
              ┌──────────▼──────────┐
              │    api-gateway      │  Fastify, public entry point
              └─┬───────┬───────────┘
                │       │
        ┌───────▼─┐  ┌──▼──────────┐
        │auth-svc │  │workflows-   │  ◄── BullMQ queue
        │  (Go)   │  │   engine    │  ◄── worker pool
        └────┬────┘  │   (Python)  │
             │       └──┬──────────┘
             │          │
       ┌─────▼──────────▼─────┐
       │ Postgres + Redis     │
       └──────────────────────┘
                  │
            ┌─────▼──────────┐
            │ Snowflake      │  via acme-data-pipelines
            └────────────────┘
```

## Service boundaries

- **api-gateway** — HTTP edge, auth check, rate limiting, request validation. NO business logic.
- **auth-svc** — Token mint + verify, OAuth flows. Sole source of truth for "who is the requester?"
- **workflows-engine** — Workflow execution + worker pool. Heavy lifting.
- **billing-svc** — Stripe integration, usage tracking, invoice generation.
- **notifications-svc** — Email + Slack + Discord + webhook fanout.
- **admin-ui** — React SPA dashboard.

## Infra

EKS in us-east-1 (terraform). Postgres on RDS (multi-AZ in prod). Redis on ElastiCache. S3 for blob storage. Snowflake for warehouse.

See [acme-terraform](https://github.com/ozinkovskyi/acme-terraform) for the IaC and [acme-helm-charts](https://github.com/ozinkovskyi/acme-helm-charts) for the deployment.

## Cross-cutting concerns

- **Auth**: short-lived JWT, signed by auth-svc, verified at api-gateway (and by each internal service that needs identity)
- **Observability**: Prometheus → Grafana, Loki for logs, Tempo for traces. See [observability.md](../practices/observability.md)
- **Secrets**: AWS Secrets Manager → External Secrets Operator → k8s Secret. See [acme-helm-charts/docs/secrets.md](https://github.com/ozinkovskyi/acme-helm-charts/blob/main/docs/secrets.md)
