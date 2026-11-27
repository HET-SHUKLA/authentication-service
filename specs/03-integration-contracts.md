# 03 — Integration Contracts (owned by Authentication-Service)

What Connect-Frontend and Connect-Backend rely on. They keep consumer-side mirrors of this file (`05-auth-integration.md` in the frontend, `04-auth-integration.md` in the backend). **Any change here is potentially breaking — say so in the PR and update both mirrors' owners.** Last verified 2026-11-01.

## For the web frontend

- Base `/api/v1`, default port 3000. Every register/login request needs `X-Client-Type: web` (or `mobile`).
- Responses use the envelope `{ status, success, message, data }`.
- Login returns `data.accessToken`; the refresh token is set as cookie `refreshToken` — `HttpOnly`, `SameSite=Lax`, `Secure` in production/staging, `path=/api/v1/auth`. The client must send `credentials: "include"` for `/auth/refresh` and `/auth/logout*`.
- Authenticated calls use `Authorization: Bearer <accessToken>`.
- Rate limit: 429 after 10 req/min/IP in production.
- **Gap:** no CORS configuration exists, so a browser app on another origin cannot call the API with credentials yet (see gap analysis G4).

## For Connect-Backend (token verification)

- Access token is a JWT, HS256, signed with `JWT_SECRET`, claims `sub` (user id, UUID), `iat`, `exp`. No `tokenVersion`, role or email claim today.
- Two verification options (**Decision needed**, [ADR-0005](./adr/0005-jwt-claims-and-verification.md)): (a) share `JWT_SECRET` and verify locally — fast, but any holder of the secret can mint tokens and logout-all is not honoured until expiry; (b) call `GET /auth/me` — authoritative, one extra HTTP call per join.
- The backend must treat `sub` as the stable user identity; display name/email come from `/auth/me`.

## Open decisions

| # | Question | Owner |
|---|---|---|
| 1 | Claim names: keep `sub`, or add `userId`/`tokenVersion` as in report §4.6? | Project owner |
| 2 | Cookie `SameSite`: `Lax` (code) vs `Strict` (report) | Project owner — `Strict` breaks cross-site entry via emailed links only if cookies are needed there; `Lax` is the current choice |
| 3 | Do `rooms` / `room_participants` tables belong to this service's DB, or to Connect-Backend's own database? | Project owner |
| 4 | Are guests (no account) allowed to join meetings? | Project owner |
| 5 | Must email be verified before a user can create/join rooms? | Project owner |
