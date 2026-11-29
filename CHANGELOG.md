# Changelog

All notable changes to **Homelab OS** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.0.2] - 2026-11-29

### 🔒 Second-Pass Security Hardening & Zero-Overhead Optimization

#### Security Fixes
* **Empty Signing Secret Forgery Prevention:** Added `resolve_dashboard_secret()` so blank `DASHBOARD_SECRET` env values safely generate a 256-bit CSPRNG fallback rather than initializing HMAC signing with `""`.
* **Eco-Sleep/Wake Container IDOR Remediation:** Restricted `POST /api/sleep/now`, `POST /api/sleep/wake`, `apply_container_sleep()`, `wake_sleeping_containers()`, and `wake_service_and_wait()` strictly to sleepable `MANAGED` services excluding protected containers.
* **Dependency CVE Remediation & Bloat Removal:** Upgraded `fastapi>=0.135.0`, `starlette>=1.0.1` (CVE-2024-47874, CVE-2025-54121, CVE-2026-48710), `werkzeug>=3.1.9` (CVE-2024-34069, CVE-2024-49766, CVE-2024-49767, `safe_join` CVEs), `uvicorn>=0.32.0`, `pydantic>=2.9.0`, `yt-dlp>=2026.7.4` (CVE-2026-55404, CVE-2026-26331), and explicitly declared `httpx>=0.27.0` while dropping unused `jinja2`/`typer`/`rich`/`fastapi-cli` runtime dependencies.
* **Container & Secret Configuration Hardening:** Removed hardcoded `:-changeme` Samba password fallback and enabled `no-new-privileges:true` across `admin-dashboard`, `redis`, `navidrome`, and `maloja` in `docker-compose.yml`.
* **SSRF & Subprocess Argument Hardening:** Blocked integer/hex/octal IPs, IPv4-mapped IPv6, unspecified (`0.0.0.0`, `::`), Tailscale CGNAT (`100.64.0.0/10`), and internal service hostnames, added worker-time re-check against DNS rebinding, and passed `--no-exec --` to `yt-dlp`.
* **Auth, Headers & Proxy Spoofing:** Validated `token_version` in `/api/auth/me` and `/`, used constant-time SHA-256 comparison, reordered `security_headers_middleware` outside Zero Trust blocks, parsed `X-Forwarded-For` right-to-left, sanitized `resolve_navidrome_url()` schemes/hosts, enforced IP bans on `/register` and `/svc/{service}`, and added schema/flood caps on `/register`.
* **Secret Isolation, M3U & `.env` Hardening:** Switched Redis compaction to `REDISCLI_AUTH` env isolation, contained M3U exports to `MUSIC_DIR` with CRLF stripping, tightened backup file modes (`0700`/`0600`), and enforced atomic `0600` + newline-sanitized `.env` creation.

#### Performance & Zero Post-Install Overhead
* Eliminated per-request SQLite token lookup overhead via thread-safe in-memory `_token_version_cache` invalidated on login/logout/password change/init.
* Skipped redundant per-connection `PRAGMA journal_mode=WAL` executions once initialized per DB path.
* Reused container network counters from `_refresh_container_stats()` in background `_collect_net()`, halving Docker `c.stats` IPC calls.
* Added hourly pruning for expired `ip_bans` / stale `login_attempts` (>30d) and `--no-cache-dir` in `scripts/get-homelab.sh`.

---

## [2.0.1] - 2026-11-29

### 🛡️ Comprehensive Security Hardening & Vulnerability Remediation

#### Security Fixes
* **Container IDOR & Scope Enforcement:**
  - Whitelisted all container control and log inspection endpoints (`POST /api/container/{name}/{action}`, `GET /api/container/{name}/logs`) strictly to `MANAGED` services.
  - Clamped log streaming to a maximum ceiling of 2,000 lines to prevent memory exhaustion DoS.
* **Anti-Spoofing & Zero Trust Protection:**
  - Hardened `get_client_ip` to only trust proxy headers (`CF-Connecting-IP`, `X-Forwarded-For`) when arriving from verified local reverse proxies.
  - Blocked spoofed Cloudflare headers on direct public connections in `CloudflareZeroTrustMiddleware`.
* **Container & Infrastructure Confinement:**
  - Removed `security_opt: - apparmor:unconfined` from `docker-compose.yml`, restoring default container AppArmor profiles.
* **Elimination of Insecure Default Credentials:**
  - Removed `admin123` fallback; automated setup now generates a cryptographically random initial admin password if none is provided in `.env`.
* **Server-Side Session Token Versioning:**
  - Implemented database-backed `token_version` tracking in `admins` table.
  - Logging out or updating password increments the server-side version, immediately invalidating all previous cookies.
* **HTTP Security Headers Middleware:**
  - Added middleware setting `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Content-Security-Policy: frame-ancestors 'self'`.
* **Server-Side Request Forgery (SSRF) Defense:**
  - Blocked loopback, RFC-1918 private IP, and link-local cloud metadata addresses in audio download endpoints.
* **Shell & AppleScript Injection Hardening:**
  - Sanitized parameters in `scripts/client_smb_watchdog.sh` before passing to AppleScript.
* **Dependency Upgrades:**
  - Bumped `python-multipart` to `>=0.0.20` to remediate CVE-2024-53981.

---

## [2.0.0] - 2026-11-25

### 🚀 Major Architectural Overhaul & Modernization

#### Added
* **Ultra-Lightweight Preact Bento Frontend:**
  - Complete frontend rewrite in Preact 10, Vite 6, TypeScript, and Tailwind CSS v4.
  - Total production client bundle reduced to **~47 kB gzipped** (~208 kB raw).
  - Zero-dependency custom SVG charting engine (`SmoothLineChart`, `ConcentricRingGauge`, `HourlyBarChart`) with perceptual logarithmic and linear scale toggle.
  - 13 high-density Bento dashboard views: Overview, Containers, Storage, Network, Hardware, Power, Security, Logs, Updates, Backups, Recommendations, Settings, and Music Downloads.
  - Full PWA support (`homelab-pwa-v4`) with cache-first asset delivery and offline network indicator.
* **Turnkey Multi-Platform CLI & Package Distribution:**
  - Global npm package executable via `npx homelab-os` or `npm install -g homelab-os`.
  - Python package distribution with entry point `homelab` on PyPI (`pipx install homelab-os`).
  - Homebrew formula (`packaging/homebrew/homelab-os.rb`) and Windows Scoop manifest (`packaging/scoop/homelab-os.json`).
  - Headless `--skip-deps` flag for CI pipeline testing and automated verification.
* **System Logging & Event Deduplication Engine:**
  - Automated container log harvester normalizing timestamps, PIDs, and message hashes.
  - In-memory 10-minute deduplication window suppressing transient retry chatter (e.g., Navidrome scrobble notices, Pi-hole DNS retries).
  - System event management endpoints: `POST /api/system-events/{eid}/resolve` and `POST /api/system-events/resolve-all`.
* **Zero-Downtime Updates & Disaster Recovery:**
  - Container updater with automatic pre-update snapshots, health check verification, and automatic rollback upon container failure.
  - Hands-free Nextcloud upgrade engine preventing skipped major version tags.
  - Online SQLite `VACUUM INTO` atomic snapshot creation.
* **Cross-Platform Process Management:**
  - Integrated `psutil` process termination for download cancellation, replacing POSIX `signal.SIGKILL` with seamless compatibility across Linux, macOS, and Windows.
* **Comprehensive Test & CI Suite:**
  - 76 regression tests covering API schemas, password migration, PWA assets, and CLI packaging.
  - GitHub Actions matrix testing automated builds on `ubuntu-latest`, `macos-latest`, and `windows-latest`.

#### Changed
* **Container Optimization & Alpine Multi-Stage Build:**
  - Replaced monolithic Debian container with 3-stage Alpine build (`node:20-alpine` -> `python:3.11-alpine` stripped builder -> runtime).
  - Production Docker image shrunk from **642 MB down to 236 MB (-63.2%)**.
  - Runtime memory footprint optimized to **~53 MiB** (~29% of 180 MB memory cap).
* **Enhanced Password Security:**
  - Upgraded authentication to salted `scrypt` ($N=16384, r=8, p=1$).
  - Transparent in-flight migration for legacy SHA-256 hashes without user disruption.
* **Database Concurrency:**
  - Enforced SQLite Write-Ahead Logging (`PRAGMA journal_mode=WAL`) and `busy_timeout=30000` to prevent database lock contention.

#### Removed
* Legacy Jinja2 server-rendered HTML templates (`admin-dashboard/templates/`).
* Heavy runtime build utilities (pip, setuptools, wheel, C compiler headers) from the production container image.

---

## [1.0.0] - 2026-10-15

### Initial Release
* Baseline multi-container compose architecture with Pi-hole, Nextcloud, MariaDB, Redis, Samba, Navidrome, and Maloja.
* Initial FastAPI admin dashboard using server-rendered Jinja2 HTML templates.
* Shell-based installer (`install.sh`) for Debian and Ubuntu servers.
