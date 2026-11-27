# ADR-0005 — JWT claims and how other services verify them

- **Status:** Proposed — **decision needed from the project owner**
- **Date:** 2026-11-01

## Context

Access tokens are HS256 JWTs with only `sub`, `iat`, `exp`. The report names `userId` and `tokenVersion` claims and requires Connect-Backend to validate tokens. Logout-all and refresh rotation cannot invalidate already-issued access tokens without `tokenVersion` or introspection. Mirrors Connect-Backend ADR-0004.

## Options considered

1. **Keep `sub`; share `JWT_SECRET` with Connect-Backend** — simplest; secret shared; no revocation until expiry (TTL is short).
2. **Add `tokenVersion` claim and let Connect-Backend call `GET /auth/me`** — authoritative; one extra call per join.
3. **Move to asymmetric signing (RS256/ES256) + JWKS endpoint** — consumers can verify without being able to mint tokens; requires key management and a migration.

## Decision

_Pending._ Recommendation: option 1 now (keep `sub`, short TTL), plan option 3 together with `tokenVersion`. Don't rename `sub` to `userId` — standard claim, no benefit.

## Consequences

Whatever is chosen must be written into [03-integration-contracts.md](../03-integration-contracts.md) and announced to the Frontend/Backend repos before release.
