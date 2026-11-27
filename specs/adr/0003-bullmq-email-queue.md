# ADR-0003 — Send email through a BullMQ queue, not inline

- **Status:** Accepted
- **Date:** 2026-11-01 (records implemented design)

## Context

Verification emails go through AWS SES; SES latency or failure must not slow or fail registration.

## Options considered

1. Send inline during the request.
2. BullMQ queue on Redis with a worker, exponential backoff and a dead-letter queue (chosen).

## Decision

Option 2 (`src/jobs/email/*`). The HTTP response never waits for email.

## Consequences

Redis is a hard dependency; failed jobs need monitoring; the worker must run in the same or a sibling process.
