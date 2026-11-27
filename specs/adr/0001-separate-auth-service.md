# ADR-0001 — Identity lives in its own service

- **Status:** Accepted
- **Date:** 2026-11-01 (records a decision from the project report)

## Context

Signaling/SFU load and identity load scale differently, and credential handling needs a smaller attack surface than a media server.

## Options considered

1. Auth inside Connect-Backend — one deployable, shared process with media code.
2. Separate Authentication-Service with its own PostgreSQL/Redis (chosen).

## Decision

Option 2: its own repo, deployment, database and rate limiting. Other services trust only the tokens it issues.

## Consequences

An explicit token-verification contract is required ([ADR-0005](./0005-jwt-claims-and-verification.md)); CORS and cookie settings must be configured for the web client; one more service to deploy.
