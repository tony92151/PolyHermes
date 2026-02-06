# Security Check Report

Date: 2025-09-24
Scope: Static review of repo defaults/configs, client auth flows, and update mechanisms. Includes a quick scan for suspicious patterns (eval/exec, shelling out, etc.).

## Summary
This repo includes sensible warnings about rotating secrets, but there are still several security pitfalls that could lead to credential exposure or weak defaults if deployed without careful configuration. A review of the update service found a supply‑chain risk (unsigned downloads + unsafe tar extraction). I did **not** find obvious hidden malicious code, but the automated update path increases the blast radius if a release artifact is compromised.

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

---

### 4) Update service downloads and executes unsigned artifacts (Supply‑chain risk) (High)
**Evidence**
- The update service pulls release assets from GitHub, downloads a `*-update.tar.gz`, extracts it, and replaces runtime JAR/frontend files without signature verification or integrity pinning.【F:docker/update-service.py†L64-L213】【F:docker/update-service.py†L252-L389】
- `tar.extractall` is used without path validation, which can be abused for path traversal if an attacker controls the archive contents.【F:docker/update-service.py†L244-L252】

**Risk**
If the GitHub release or network path is compromised, a malicious update package could be executed automatically, leading to remote code execution. The unsafe tar extraction could also overwrite arbitrary files on disk.

**Recommendations**
- Require release artifact signatures (e.g., cosign, GPG) and verify them before extracting or executing.
- Validate tar members before extraction (reject absolute paths, `..` path traversal).
- Consider pinning release checksums and enforcing HTTPS + strict TLS settings.

## Malicious Code Check (Static)
I scanned for common obfuscation or command‑execution patterns (e.g., `eval`, `exec`, shelling out, suspicious download‑and‑execute chains). The only notable code execution path is the **intended** update service (see Finding #4). No other clear signs of hidden malicious logic were found in this static review.

## Notes
This is a static inspection; no dynamic tests or dependency vulnerability scans were run. Consider adding CI checks for secret scanning and dependency audits.
