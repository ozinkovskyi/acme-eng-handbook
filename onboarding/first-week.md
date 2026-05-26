# Onboarding: your first week

## Day 1

Goal: be set up to read code and ask questions.

- [ ] Get laptop, accounts (GitHub, Slack, AWS, Snowflake, Discord)
- [ ] Clone all 30 acme-* repos: `mkdir ~/acme && cd ~/acme && for r in $(gh repo list ozinkovskyi --json name --jq '.[].name' --limit 50 | grep ^acme-); do gh repo clone "ozinkovskyi/$r"; done`
- [ ] Read [architecture/overview.md](../architecture/overview.md)
- [ ] Pair with your buddy on a "free trial" PR — fix a typo, improve a doc, anything trivial that exercises the workflow

## Day 2-3

Goal: understand the service you'll work on.

- [ ] Clone + run the service locally end-to-end
- [ ] Skim its `docs/runbook.md`, `docs/architecture.md` if it exists, and `README.md`
- [ ] Trace a typical request through the code (use traces in Grafana to follow a real one)
- [ ] Read the last 10 merged PRs on that repo — gives you a feel for what kind of changes happen here

## Day 4-5

Goal: ship something tiny.

- [ ] Pick a "good first issue" labeled bug or doc fix
- [ ] Open a PR. Tag your buddy AND your tech lead
- [ ] Merge it

## End of week 1 checklist

- You can describe your service's main responsibility in one sentence
- You know the three or four files that handle the hot path
- You've found the runbook for the most common incident type
- You've shipped one PR

## Pacing

If you're not at "Day 4-5" by end of week 1, that's fine — onboarding pace varies. Talk to your tech lead about what's blocking you, not your manager (yet). Most blockers are missing access, missing tribal knowledge, or unclear ownership — all easy to fix.
