# ADR-0004 — Route → controller → service → repository; Prisma only in repositories

- **Status:** Accepted
- **Date:** 2026-11-01 (records implemented design)

## Context

The service needs testable business rules and a single place for data access.

## Decision

Each module (`src/modules/<name>/`) has routes (schema + wiring), controller (HTTP only), service (business rules), repository (the only code that imports Prisma), plus `schema`/`validators`/`types`. Cross-cutting code lives in `lib/`, `util/`, `db/`.

## Consequences

Services can be unit-tested with mocked repositories. Contributors must not call Prisma from controllers or services. Raw SQL/transactions spanning repositories need an explicit pattern when first required.
