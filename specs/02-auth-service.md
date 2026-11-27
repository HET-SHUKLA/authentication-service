# 02 — Authentication-Service design

This repo **owns** the auth contract (`/api/v1/auth`, `/user`, and the access-token format) consumed by Connect-Frontend and Connect-Backend; see [03-integration-contracts.md](./03-integration-contracts.md). Fastify 5, Prisma 7, PostgreSQL 16, Redis, BullMQ, AWS SES. Detailed request/response shapes: [API.md](../API.md) (note its §3 is leftover) and Swagger at `/docs`. Last verified against code 2026-11-01.

## Responsibilities

Identity only: registration, login (email + Google), JWT issuance, refresh, logout/session revocation, email verification, password reset (planned), per-IP rate limiting. It is intentionally separate from signaling so it can scale and be hardened independently.

## Module layout (`src/`)

`app.ts` (plugins, routes, error handler) · `server.ts` (listen) · `config/env.config.ts` (Zod env) · `db/{prisma,redis}.ts` · `modules/{auth,users,health}/{routes,controller,service,repository,schema,validators,types}` · `jobs/email/*` (BullMQ queue, worker, SES sender, templates) · `lib/{error,logger,password,response}.ts` · `util/{tokens,ratelimit,time,header}.ts`.

Layering rule: **route → controller → service → repository (Prisma)**. Controllers do HTTP only, services hold business rules, repositories are the only place that touches Prisma.

## REST API (as implemented)

Base `/api/v1`. All `/auth/*` routes pass an `onRequest` per-IP Redis rate limit (10/min production, 100/min development). Success envelope: `{ status, success, message, data }`.

| Method | Path | Auth | Notes |
|---|---|---|---|
| POST | `/auth/register` | — | Email+password; requires `X-Client-Type: web|mobile`; queues verification email |
| POST | `/auth/login` | — | Same header; returns access token; refresh token as cookie (web) or body (mobile) |
| POST | `/auth/google` | — | Body carries Google ID token; verified with `google-auth-library` |
| POST | `/auth/refresh` | refresh token (cookie or `Authorization: Bearer`) | Rotates session `tokenHash` |
| GET | `/auth/me` | Bearer access token | Profile: id, email, isEmailVerified, accountType |
| GET | `/auth/verify/:item/:token` | — | Consume verification token |
| DELETE | `/auth/logout` · `/auth/logout/all` · `/auth/logout/:sessionId` | refresh token | Revoke session(s) |
| GET | `/user/me`, `/user/sessions`, `/user/verify-email`; DELETE `/user/me` | Bearer | **Stubs** (handlers reuse `handleGetUser`) |
| GET | `/health`, `/health/prisma`, `/health/redis`, `/health/error/:type` | — | Unprotected |
| — | `/url/*` | — | **Leftover from the URL-shortener origin; not part of Connect — remove** |

Planned (report §5.2, not built): `POST /auth/logout-all` as POST, `POST /auth/forgot-password`, `POST /auth/reset-password` (code comment: "v1.1.0").

## Token design

- **Access token**: JWT HS256, `JWT_EXPIRES_IN` seconds (report: 15 min), claims `sub` (user id), `iat`, `exp`. Report target also names `userId` and `tokenVersion` claims — **decide on claim names before the signaling service consumes the token**.
- **Refresh token**: random value; only its SHA-256 is stored in `sessions.tokenHash`. Web: HttpOnly cookie `refreshToken`, `SameSite=Lax`, `Secure` in production/staging, `path=/api/v1/auth` (report says `Strict` — decide); mobile: response body. Refresh token is 64 random bytes, base64.
- **Rotation**: `/auth/refresh` replaces `tokenHash` and extends `expiresAt`. A token is single-use (conditional update) and revoked/expired/unknown tokens return 401. The refresh route requires the `X-Client-Type` header (declared in its header schema) and rejects `Content-Type: application/json` with an empty body.
- **Target, not built**: reuse detection (presenting an already-rotated token revokes all of the user's sessions, with a short idempotency window for duplicate retries) and `tokenVersion` increment to invalidate outstanding access tokens.
- Passwords: bcrypt cost 12.

## Data model (Prisma, `prisma/schema.prisma`)

Implemented and part of Connect: `users`, `user_auth` (unique `(email, authProvider)` and `(authProvider, providerId)`), `sessions`, `verification_tokens` (`EMAIL_VERIFY | PASSWORD_RESET`). `User` soft-deletes via `deletedAt`.

Not part of Connect (leftovers): `urls`, `url_analytics`, `notifications` + enums `ProtectionMethod`, `NotificationType`.

**Planned (report §4.5, owned by signaling service or shared DB):** `rooms` (id, hostId FK, protectionMethod, passwordHash, status `PENDING|ACTIVE|CLOSING|CLOSED`, createdAt) and `room_participants` (id, roomId FK, userId FK, role, joinedAt, leftAt). Decide which service owns the migrations before adding them (**Decision needed**).

## Operational facts

- Ports: app 3000, Grafana 3001. Compose: `compose.yaml` (dev, server idles with `sleep infinity`), `compose.prod.yml`. Observability: Pino → Grafana Alloy → Loki → Grafana (`observability/`).
- Env: see `.env.sample`; validated at boot by `src/config/env.config.ts`. No CORS plugin is registered (browser clients on another origin will be blocked — see gap analysis).
- Manual API testing: Bruno collection in `Bruno collection/`.
- Email: BullMQ queue (exp. backoff, DLQ) → SES; HTTP response never waits for email.

## Acceptance for "auth ready for Connect"

1. Refresh flow returns the raw new token and rejects reused tokens. 2. Access token carries `tokenVersion` and is rejected after logout-all/refresh rotation. 3. Password reset works end to end. 4. `/url` module and unrelated Prisma models are removed. 5. Connect-Backend can verify the access token (shared `JWT_SECRET` or `/auth/me` introspection — **Decision needed**, see [ADR-0005](./adr/0005-jwt-claims-and-verification.md)). 6. The web frontend can call the API with credentials (CORS allow-list).
