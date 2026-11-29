# Changelog

All notable changes to **Homelab OS** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
