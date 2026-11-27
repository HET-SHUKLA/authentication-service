---
description: "Use when editing Authentication-Service code: Fastify routes/controllers/services/repositories, Prisma schema and migrations, JWT and refresh tokens, BullMQ email jobs, Redis rate limiting, Zod env config"
applyTo: ["src/**", "prisma/**"]
---
# Authentication-Service code rules

- Read [specs/02-auth-service.md](../../specs/02-auth-service.md) first; token/cookie/envelope changes also need [specs/03-integration-contracts.md](../../specs/03-integration-contracts.md) (other repos consume them).
- Layering: route → controller → service → repository. Only repositories import Prisma; controllers do HTTP only; business rules live in services.
- Every route needs a Fastify schema for request and responses; reuse the correct schema object.
- Responses use the helpers in `src/lib/response.ts` (`{ status, success, message, data }`); throw the typed errors from `src/lib/error.ts` rather than sending ad-hoc replies.
- Never log or return password hashes, raw or hashed refresh tokens, or secrets. Refresh tokens are stored only as SHA-256 hashes.
- Environment variables are declared in `src/config/env.config.ts` (Zod), `.env.sample` and the README. Don't read `process.env` elsewhere.
- Schema changes: edit `prisma/schema.prisma` and create a migration with `prisma migrate dev`; never edit an applied migration. Don't extend the URL-shortener leftovers (`urls`, `Url*` models).
- Email goes through the BullMQ queue in `src/jobs/email`, never inline in a request.
- Format with Prettier (`npm run prettier`); verify with `npm run build`. There are no automated tests yet.
