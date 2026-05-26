# Observability

## Three signals, each with a clear purpose

| Signal | Tool | Purpose |
|---|---|---|
| Metrics | Prometheus + Grafana | Aggregate trends, SLO tracking, dashboards |
| Logs | Loki | Per-request debugging, "what happened to this user at 14:32" |
| Traces | Tempo / OTel | Cross-service latency, dependency mapping |

## Logging guidelines

### DO

- Use structured logging (JSON). `pino` for Node, `structlog` for Python.
- Include the request id / run id in every log line for a request lifecycle.
- Log at INFO for happy path; DEBUG for verbose; WARN for recoverable failures; ERROR for unrecoverable.

### DON'T

- Log user PII (email, name, full request body). Hash or redact.
- Log secrets — ever. Even at DEBUG. Use the [`secret-scan` pre-commit hook](https://github.com/ozinkovskyi/acme-docs/blob/main/internal/security-tooling.md).
- Log at INFO+ for every iteration of a tight loop. Sample to 1% if you need visibility.

## Metric naming

`acme_<service>_<resource>_<verb>_<unit>` — e.g. `acme_workflows_engine_runs_started_total`. Use the OTel semantic conventions where they exist.

Counters get `_total` suffix; histograms get a `_seconds` or `_bytes` suffix; gauges are bare.

## SLO discipline

Every user-facing service has SLOs documented in the service's `docs/slo.md`. Format:

- **What we measure**: latency, availability, correctness, freshness
- **How we measure**: explicit metric / log query
- **Target**: e.g. 99% of requests < 300ms over 30 days
- **Error budget**: 30 days × 1% = 7.2h of "bad" time per month

When the error budget burns more than 50% before EOM, halt new feature work and fix reliability.
