# Code review

## The mandate

Every PR needs at least one approval before merge. Self-approval (when someone has been on PTO and the change is small/urgent) is allowed but must be flagged in the PR description.

## What we look for (in order)

1. **Does it work?** Are there tests? Did CI pass?
2. **Is it the smallest version of the change?** No drive-by refactors, no unrelated dependencies bumped.
3. **Will the next reader understand it?** Variable names, comments where the *why* isn't obvious.
4. **Does it cross system boundaries safely?** Input validation, error handling at the right layer.
5. **Style and nits** — last. Use the `nit:` prefix; nits don't block merge.

## Response time SLA

- Within 1 business day for non-urgent PRs
- Within 4 hours for incident-driven PRs (tag `incident-fix`)

If you can't review in time, decline the request — the author should re-route, not wait.

## Authors: how to make review easy

- PRs under 400 lines diff. Larger needs justification in description.
- Self-review first; leave inline comments on anything you'd want the reviewer to see.
- Link to the issue, ADR, or Slack thread that prompted the change.
- Use draft PRs liberally — easier to abandon than to "park" a non-draft.

## Reviewers: how to be useful

- Read the linked context first. Don't ask questions answered there.
- Approve with confidence ("I read this carefully, looks good"). Don't approve as a courtesy.
- Block on substantive issues; never block on style.
- Suggest, don't dictate. Code is collectively owned but the author has the last word on style.

## What NEVER blocks merge

- "I'd have done it differently"
- "Could you also fix the unrelated thing in this file"
- Naming nits in code that's already merged elsewhere (raise separately)
