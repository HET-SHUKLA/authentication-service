# Authentication-Service — Agent Guide

Identity microservice for **Connect**, an end-to-end encrypted (E2EE) video conferencing app: registration, login (email + Google), JWT access tokens, rotating refresh-token sessions, email verification. Fastify 5 · Prisma 7 (`pg` adapter) · PostgreSQL · Redis · BullMQ · AWS SES. This repo is **self-contained**: everything an agent needs is here, including the specs. It is one of three sibling repos (`Connect-Frontend`, `Connect-Backend`) that you do **not** need cloned; what they consume from this service is documented in [specs/03-integration-contracts.md](./specs/03-integration-contracts.md).

## Spec-driven workflow

Read the relevant spec **before** changing code; update it in the same change.

1. **Specify** — find/create the spec in `specs/` (`/spec-new` creates `specs/features/NNN-slug.md` from [the template](./specs/templates/feature-spec.md)). Requirements have IDs (`FR-AUTH-04`) in [specs/01-requirements.md](./specs/01-requirements.md).
2. **Decide** — significant choices become an ADR in `specs/adr/` ([template](./specs/templates/adr.md)).
3. **Plan** — affected files, contract changes (REST/JWT/cookies/DB/env), ordered tasks, in the feature spec.
4. **Implement** — schema/contracts first, then repository → service → controller → route, then docs. Small vertical slices (`/spec-implement`).
5. **Verify** — `npm run build`, `npm run prettier:check`; exercise the flow with Swagger (`/docs`) or the Bruno collection.
6. **Sync** — update spec status, requirement table, gap analysis, README/API.md (`/spec-sync`).

Source priority when sources disagree: user instruction > `specs/` > README/AGENTS.md > code comments. `specs/00-system-context.md` summarises the project report (target design); the code is the *current* state; [specs/gap-analysis.md](./specs/gap-analysis.md) lists every known difference. If something is undecided, ask the user.

## Spec map

| File | Contents |
|---|---|
| [00-system-context.md](./specs/00-system-context.md) | Vision, actors, whole-system architecture, sibling repos and contract ownership |
| [01-requirements.md](./specs/01-requirements.md) | Requirements relevant to this repo, with status |
| [02-auth-service.md](./specs/02-auth-service.md) | Responsibilities, layering, REST API, token design, data model, operations |
| [03-integration-contracts.md](./specs/03-integration-contracts.md) | What Frontend/Backend consume (**owned here**) and open decisions |
| [gap-analysis.md](./specs/gap-analysis.md) | Report-vs-code gaps, known defects, roadmap |
| [adr/](./specs/adr) · [features/](./specs/features) · [templates/](./specs/templates) | Decisions, per-feature specs, templates |

Prompts: `/spec-new`, `/spec-implement`, `/spec-sync` in [.github/prompts](./.github/prompts). Path rules: [.github/instructions](./.github/instructions).

## Commands

```bash
docker compose up -d                                  # Postgres, Redis, app container, Loki/Grafana
docker compose exec server npx prisma migrate dev     # apply migrations
docker compose exec server npm run dev:watch          # port 3000, Swagger at /docs
npm run build                                         # tsc
npm run prettier:check                                # Prettier (npm run prettier to fix)
```
Install packages inside the container: `docker compose run --rm --user root server npm install <package>`. No test suite exists (`npm test` exits 1). Don't claim tests passed; state exactly what you ran. Env: copy `.env.sample`; validated at boot in `src/config/env.config.ts`.

## Layout (`src/`)

| Path | Role |
|---|---|
| `server.ts`, `app.ts` | Listen; plugins (helmet, cookie, swagger), route registration, error handler |
| `config/env.config.ts` | Zod-validated env (exits on invalid) |
| `db/prisma.ts`, `db/redis.ts` | Clients |
| `modules/auth/` | Routes, controller, service, repository, schema, validators, hooks (rate limit) |
| `modules/users/` | `/user/*` — **stubs** |
| `modules/health/` | `/health*` |
| `modules/urls/` | **Leftover from the URL-shortener origin — not part of Connect; don't extend** |
| `jobs/email/` | BullMQ queue, worker, SES sender, templates |
| `lib/` | `error`, `logger` (Pino), `password` (bcrypt 12), `response` (envelope) |
| `util/` | `tokens`, `ratelimit`, `time`, `header` |
| `prisma/schema.prisma`, `prisma/migrations/` | Data model |

## Contracts

- This repo **owns** `/api/v1/auth`, `/user` and the JWT format ([03-integration-contracts.md](./specs/03-integration-contracts.md)). Frontend and Backend keep mirrors. Any change to a route, envelope, cookie, header or token claim is potentially breaking: update the spec and call it out in the commit/PR.
- Response envelope: `{ status, success, message, data }`. `X-Client-Type: web|mobile` is required on register/login.

## Rules for every change

- TypeScript strict. **Route → controller → service → repository**; only repositories import Prisma ([ADR-0004](./specs/adr/0004-layered-architecture-prisma.md)). Controllers do HTTP only.
- Every route has a Fastify JSON schema (request and responses) so Swagger stays accurate; reuse the right schema (don't copy `meSchema`).
- Validate env in `config/env.config.ts` **and** add it to `.env.sample` and the README. Never read `process.env` elsewhere. Never commit `.env*` or secrets.
- Never log or return password hashes, refresh tokens (raw or hashed), or JWT secrets. Refresh tokens are stored only as SHA-256 hashes ([ADR-0002](./specs/adr/0002-hashed-rotating-refresh-tokens.md)).
- Schema changes go through `prisma migrate dev` with a migration committed; don't edit applied migrations.
- Email is sent through the BullMQ queue, never inline ([ADR-0003](./specs/adr/0003-bullmq-email-queue.md)).
- No features beyond the active spec; unrelated defects go to `specs/gap-analysis.md`, not into the diff.
- Git: feature branches (`feat/<slug>`); never push, force-push or rewrite history unless asked.
- Keep README, `API.md` and Swagger truthful when behaviour changes.

## Known gaps (don't assume these exist)

Single-use refresh rotation works (fixed 2026-11-01) but there is no reuse detection or `tokenVersion`; no password reset; `/user/*` are stubs; no CORS configuration (Connect-Frontend proxies same-origin, so it works in dev); register sends the verification email to a hard-coded developer address; no tests; no Prometheus; URL-shortener leftovers (`modules/urls`, `Url*` models, `API.md` §3). JWT claims and Backend verification are undecided. See [gap-analysis.md](./specs/gap-analysis.md).
