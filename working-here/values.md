# Engineering values

We have four. They're operational, not aspirational.

## 1. Write things down

Decisions, runbooks, architecture, the why behind code. If it's only in someone's head, it's already lost.

How we live this:
- ADRs for non-trivial decisions
- Comments answer "why", not "what"
- Slack threads get summarized into docs after they conclude

## 2. Default to simple

The right answer is usually the smaller one. Three similar lines beat a premature abstraction. A working bash script beats a half-finished microservice.

How we live this:
- "What's the smallest change that solves the problem?" is the first question in code review
- Premature abstractions get flagged in review, not after merge
- We have one architecture page; it fits on one screen

## 3. Optimize for being wrong

We're wrong all the time. Make it cheap.

How we live this:
- Reversible decisions move fast; irreversible decisions get an ADR
- Feature flags on every risky launch
- The "kill switch" is a deploy, not an ops ticket

## 4. Treat trust like a budget

Earn it by being right when it counts. Spend it by overriding others. Lose it by being right too loudly when the stakes are low.

How we live this:
- Senior engineers don't review every PR — they review high-leverage ones
- Disagreements get a forum; the path forward is decided by the most-impacted owner, not by seniority
- After being overridden, you support the decision — you don't "I told you so" later
