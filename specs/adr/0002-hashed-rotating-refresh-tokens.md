# ADR-0002 — Refresh tokens: opaque, hashed at rest, rotated

- **Status:** Accepted (reuse detection and `tokenVersion` are planned follow-ups, not part of this decision's implementation yet)
- **Date:** 2026-11-01 (records implemented design)

## Context

Long-lived credentials must survive a database leak and be revocable per session.

## Options considered

1. Long-lived JWT refresh tokens — stateless, not revocable.
2. Opaque random refresh token, SHA-256 stored in `sessions.tokenHash`, rotated on every refresh (chosen).

## Decision

Option 2. The token is 64 random bytes (base64). Web clients receive it in an HttpOnly cookie, mobile clients in the response body. `/auth/refresh` replaces the hash and extends `expiresAt`.

## Consequences

Sessions are listable/revocable. Known defects: the refresh endpoint currently returns the hash instead of the raw token and throws on unknown tokens (gap analysis D1, D2); reuse detection (revoke all sessions on replay) is a separate feature.
