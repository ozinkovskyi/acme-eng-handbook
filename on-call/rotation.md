# On-call rotation

## Structure

Two rotations:
- **Platform** — covers api-gateway, auth-svc, workflows-engine, notifications-svc, billing-svc
- **Data** — covers data-pipelines, ml-features, snowflake usage

Each rotation is 7 days, Mon 09:00 PT → Mon 09:00 PT. Two engineers per rotation: **primary** (page goes to them first) and **secondary** (escalation after 15 min un-acked).

## What's in scope for paging

- Service down (`/health` returning 5xx for > 5 min)
- Error rate > 1% over 10-min window
- Latency p95 > 2x SLO over 10-min window
- SLO error budget burning > 5% per hour

NOT in scope:
- Slow CI
- Code review backlogs
- Non-prod environment issues (unless blocking a deploy)

## Acknowledging

When PagerDuty pages you:
1. Ack within 5 minutes
2. Post in `#oncall` confirming you're investigating
3. Update at least every 30 min while the incident is open
4. Close out with a one-line summary

## After an incident

- Sev1 (customer impact, > 1h): formal post-mortem within 5 business days
- Sev2 (no customer impact OR < 1h): incident notes in the runbook
- Sev3 (you can sleep through it): just close out

## Compensation

- $200/week base pay for primary rotation
- $50/week for secondary
- $100 per paged event between 22:00 and 07:00 PT
