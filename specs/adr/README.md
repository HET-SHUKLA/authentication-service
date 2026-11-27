# Architecture Decision Records (Authentication-Service)

One file per significant decision: `NNNN-kebab-title.md`, from [`../templates/adr.md`](../templates/adr.md). Accepted ADRs are immutable — supersede with a new one.

| ADR | Title | Status |
|---|---|---|
| [0001](./0001-separate-auth-service.md) | Identity lives in its own service | Accepted |
| [0002](./0002-hashed-rotating-refresh-tokens.md) | Refresh tokens: opaque, hashed at rest, rotated | Accepted (reuse detection planned) |
| [0003](./0003-bullmq-email-queue.md) | Send email through a BullMQ queue, not inline | Accepted |
| [0004](./0004-layered-architecture-prisma.md) | Route → controller → service → repository, Prisma only in repositories | Accepted |
| [0005](./0005-jwt-claims-and-verification.md) | JWT claims and how other services verify them | **Proposed — decision needed** |
