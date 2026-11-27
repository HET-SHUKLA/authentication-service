# 01 — Requirements (Authentication-Service)

Status as of 2026-11-01, verified against the code. Source: project report §2.4–2.5, §4.6, §5.2. Only requirements this repo implements are listed.

## Functional

| ID | Requirement | Status | Notes |
|---|---|---|---|
| FR-AUTH-01 | Register with email + password; password hashed (bcrypt cost 12) | Implemented | `X-Client-Type` header required |
| FR-AUTH-02 | Login with email + password; issue access JWT + refresh token | Implemented | |
| FR-AUTH-03 | Short-lived access JWT (report: 15 min) | Implemented | `JWT_EXPIRES_IN` seconds; HS256; only `sub` claim |
| FR-AUTH-04 | Refresh-token rotation with silent refresh | Implemented (no reuse detection) | Raw rotated token returned, single-use, 401 on unknown/expired (D1/D2/D8 fixed); reuse detection and `tokenVersion` still open (D3) |
| FR-AUTH-05 | Logout current session / all sessions / one session | Implemented | `DELETE /auth/logout`, `/all`, `/:sessionId` |
| FR-AUTH-06 | Email verification via emailed link | Implemented | BullMQ → SES |
| FR-AUTH-07 | Google sign-in | Implemented | ID token verified server-side |
| FR-AUTH-08 | Password reset (forgot/reset) | Planned | Commented out, "v1.1.0" |
| FR-AUTH-09 | Profile + session list endpoints (`/user/*`) | Stub | Handlers are placeholders |
| FR-AUTH-10 | Access tokens invalidated by logout-all (`tokenVersion`) | Planned | TODO in code |
| FR-AUTH-11 | Refresh-token reuse detection (revoke all sessions) | Planned | |

## Non-functional

| ID | Requirement | Status |
|---|---|---|
| NFR-SEC-01 | Refresh token stored only as SHA-256 hash; HttpOnly cookie for web | Implemented |
| NFR-SEC-02 | Per-IP rate limit on `/auth/*` (10/min prod, 100/min dev) | Implemented (Redis) |
| NFR-SEC-03 | No secrets in repo; env validated at boot | Implemented (Zod) |
| NFR-SEC-06 | Strict CORS allow-list with credentials for the web frontend | Not met (no CORS plugin) |
| NFR-API-01 | Consistent response envelope and error handler | Implemented (`{status,success,message,data}`; report says RFC 7807 — not used) |
| NFR-OBS-01 | Structured logs → Loki/Grafana | Implemented (Pino, Alloy, Loki) |
| NFR-OBS-02 | Prometheus metrics | Planned |
| NFR-QA-01 | Unit + integration tests | Not met (no tests) |
| NFR-QUAL-01 | Prettier + ESLint + pre-commit hook | Partial (Prettier scripts only) |
| NFR-PORT-01 | Docker images for dev/prod | Implemented (`Dockerfile`, compose files) |
