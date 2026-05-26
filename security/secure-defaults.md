# Secure-by-default patterns

## Auth at every layer

- **Edge (api-gateway)**: every public endpoint validates the bearer token. NO exceptions for "internal" endpoints.
- **Internal services**: validate the JWT signature + check scopes. NO trust based on network location alone.
- **Cross-service calls**: use service tokens, not user tokens. Service tokens have their own scopes.

## Secrets

- Never commit secrets. Pre-commit hook scans for AWS keys, Stripe keys, etc.
- Never log secrets. Even at DEBUG. Use redaction utilities (`logger.redact()` in our shared lib).
- Rotate quarterly: GitHub App private key, Stripe webhook secret, Discord bot token, all OAuth client secrets.
- Storage: AWS Secrets Manager via External Secrets Operator. Apps never call Secrets Manager directly.

## Input validation

- Every public endpoint has a Zod (TS) / Pydantic (Py) schema validating the request.
- DB queries are parameterized — no string interpolation. Prisma / SQLAlchemy enforce this.
- File uploads: check MIME type AND magic-byte signature; size limits at the edge.

## CSRF / XSRF

- Same-site cookies + CORS allowlist.
- API-token auth (bearer) is exempt from CSRF since cookies aren't sent for those requests.

## Output sanitization

- Auto-escape HTML in the admin-ui (React does this by default; don't use `dangerouslySetInnerHTML`).
- Content-Security-Policy header set at the edge for all admin-ui responses.

## What to do when you spot a vulnerability

1. Don't post it in a public PR or open Slack channel
2. DM the security-lead or post in private `#security-disclosure`
3. Security team triages, decides on disclosure timing, assigns to a fixer
4. After fix is shipped + announced, the discovery gets a writeup in the security retrospective

## What we explicitly do NOT do

- Roll our own crypto. We use libsodium / well-known libraries.
- Store password hashes (we use OAuth + magic links — no passwords)
- Build "security through obscurity" (we don't hide endpoints; they're scope-gated instead)
