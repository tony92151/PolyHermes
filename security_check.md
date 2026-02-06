# Security Check Report

Date: 2025-09-24
Scope: Quick static review of repo defaults/configs and client auth flows.

## Summary
This repo includes sensible warnings about rotating secrets, but there are still several security pitfalls that could lead to credential exposure or weak defaults if deployed without careful configuration.

## Findings

### 1) Default/weak credentials and secrets in configs (High)
**Evidence**
- Docker Compose uses a default MySQL root password of `rootpassword` if `DB_PASSWORD` is not set, and the app service accepts empty DB passwords if not provided.【F:docker-compose.yml†L25-L73】
- Backend `application.properties` ships with a default DB password (`11111111`) and JWT secret that is clearly a placeholder. If these defaults are used in production, they are trivial to guess and compromise.【F:backend/src/main/resources/application.properties†L5-L55】
- Password reset secret has a default `change-me-in-production` placeholder, which is unsafe if left unchanged.【F:backend/src/main/resources/application.properties†L55-L67】

**Risk**
If operators deploy with defaults or forget to override them, attackers can gain database access, forge JWTs, or abuse password reset flows.

**Recommendations**
- Require non-empty strong secrets at startup (fail fast if `JWT_SECRET`, `ADMIN_RESET_PASSWORD_KEY`, `DB_PASSWORD` are unset or match known defaults).
- Provide a `.env.example` with randomized placeholders and explicit warnings, and remove weak defaults from code/configs.

---

### 2) JWT stored in `localStorage` (Medium)
**Evidence**
- Frontend stores the JWT in `localStorage`.【F:frontend/src/utils/auth.ts†L1-L38】

**Risk**
`localStorage` is accessible to any script on the page; an XSS vulnerability would allow token theft.

**Recommendations**
- Prefer `httpOnly` secure cookies for session tokens.
- If tokens must be stored client-side, consider additional defenses (Content Security Policy, short TTLs, refresh tokens in secure cookies).

---

### 3) WebSocket fallback passes JWT in URL query string (Medium)
**Evidence**
- When ticket retrieval fails, the WebSocket client falls back to `?token=...` in the URL query string.【F:frontend/src/services/websocket.ts†L350-L372】

**Risk**
Tokens in URLs can be logged by proxies, browser history, or network infrastructure.

**Recommendations**
- Remove the fallback or gate it behind an explicit configuration for trusted environments only.
- Ensure the ticket-based auth path is reliable and preferred.

## Notes
This is a static inspection; no dynamic tests or dependency vulnerability scans were run. Consider adding CI checks for secret scanning and dependency audits.
