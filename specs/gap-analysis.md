# Gap Analysis and Roadmap (Authentication-Service)

Differences between the project report (target) and this repo's code, plus known defects. Update when a gap closes or a new one appears. Last verified 2026-11-01.

## A. Report vs code

| # | Area | Report says | Code today | Action |
|---|---|---|---|---|
| G1 | JWT claims | `userId`, `tokenVersion`, … | `sub` only | Decide ([ADR-0005](./adr/0005-jwt-claims-and-verification.md)) |
| G2 | Cookie | `SameSite=Strict` | `Lax` | Decide (see integration contracts) |
| G3 | Errors | RFC 7807 problem details | Custom envelope | Keep envelope; fix report or migrate (feature) |
| G4 | CORS | Strict allow-list | No CORS plugin — **not needed in dev**: Connect-Frontend proxies `/api/v1` same-origin. Required for a separately hosted frontend | Add `@fastify/cors` with env allow-list + credentials when the frontend is not same-origin |
| G5 | Password reset | `forgot-password`, `reset-password` | Commented out | FR-AUTH-08 |
| G6 | Reuse detection / `tokenVersion` | Specified | TODO | FR-AUTH-10/11 |
| G7 | Rooms tables | `rooms`, `room_participants` in PostgreSQL | Not in schema | Decide owner ([03](./03-integration-contracts.md)) |
| G8 | `/user/*` | Profile, sessions, delete account | Stubs | FR-AUTH-09 |
| G9 | Metrics | Prometheus | Logs only (Loki) | NFR-OBS-02 |
| G10 | Tests / hooks | Jest, pre-commit | None | NFR-QA-01, NFR-QUAL-01 |
| G11 | Versions/logging | Report table | Fastify 5, Prisma 7 | Docs only |

## B. Known defects

| # | Where | Defect |
|---|---|---|
| D1 | `auth.service.ts` `updateRefreshTokenService` | **Fixed 2026-11-01**: returned `newHashedToken` (the hash) instead of the raw new token |
| D2 | `auth.repository.ts` `updateRefreshToken` | **Fixed**: now checks the session exists, is not revoked/expired, and rotates with a conditional `updateMany` (single use); unknown/expired token ⇒ 401 instead of an unhandled error |
| D3 | refresh flow | Single-use rotation works, but **no reuse detection** (a replayed old token just gets 401; the stolen new token stays valid) and `tokenVersion` is a TODO |
| D4 | `/user/*` handlers | Stubs reuse `handleGetUser` |
| D5 | `modules/urls`, Prisma `Url`/`UrlAnalytics`/`Notification`, `API.md` §3, `package.json` metadata, `SERVICE` default `url_shortener_backend` | Leftovers from the URL-shortener origin |
| D6 | `auth.routes.ts` | `/verify/:item/:token` reuses `meSchema` (wrong Swagger schema) |
| D7 | `package.json` | `test` script exits 1; description/homepage/repo URLs point at URLShortener |
| D8 | `auth.schema.ts` `refreshHeader` | **Fixed**: `additionalProperties:false` stripped `x-client-type`, so every web refresh failed with "X-Client-Type header is missing" |
| D9 | `auth.controller.ts` logout | **Fixed**: `clearCookie("refreshToken")` omitted `path: "/api/v1/auth"`, so the browser kept the cookie |
| D10 | `auth.service.ts` register | Verification email is forced to a hard-coded developer address (`template.to = …`) — remove before real use |
| D11 | refresh endpoint | Rejects a request that sends `Content-Type: application/json` with an empty body (Fastify default); clients must omit the header |
| D12 | `auth.repository.ts` logout | **Fixed**: `revokeRefreshToken` / `revokeSesionWithSessionId` used `session.update`, which throws for an unknown/revoked token → HTTP 500. Now `updateMany` ⇒ clean 401 |
| D13 | `auth.schema.ts` `meSuccessData` | **Fixed**: schema named the field `emailVerified` while the controller returns `isEmailVerified`, so the serializer dropped it from `/auth/me` |
| D14 | `getRefreshToken` | The refresh **cookie wins over** the `Authorization` header; a leftover web cookie overrides a mobile Bearer token (documented in the Bruno collection) |

## C. Suggested roadmap (each becomes a feature spec)

1. **001 Refresh-token hardening** — reuse detection and `tokenVersion` (G6, D3). The basic refresh flow is fixed and verified.
2. **002 CORS + cookie settings** — G4, G2 so the web app can log in.
3. **003 Cleanup** — remove URL leftovers, fix metadata/schemas (D5–D7).
4. **004 Token verification for Connect-Backend** — ADR-0005, claims (G1).
5. **005 Password reset** — G5.
6. **006 `/user/*` endpoints** — G8.
7. **007 Tests + pre-commit hooks** — G10.
8. **008 Metrics** — G9.
9. **009 Rooms schema** — only after the ownership decision (G7).
