# Security Policy & Vulnerability Disclosure

Security and defense-in-depth are foundational principles of **Homelab OS**. This document outlines our supported versions, vulnerability reporting process, and baseline threat mitigation architecture.

---

## 🛡️ 1. Supported Versions

Security updates, hotfixes, and patch releases are provided for the following versions:

| Version | Supported | Status |
| :--- | :---: | :--- |
| **2.x (Current)** | ✅ Yes | Actively maintained; receives security advisories and patches. |
| **1.x** | ❌ No | Deprecated; users are advised to upgrade to v2.x immediately. |

---

## 🔒 2. Reporting a Vulnerability

We appreciate the efforts of security researchers and community members who practice responsible disclosure.

If you identify a security vulnerability in Homelab OS:

1. **Do NOT report security vulnerabilities via public GitHub issues.**
2. Use **GitHub Security Advisories**: Navigate to the [Homelab-OS Security Advisories](https://github.com/beingbrijesh/Homelab-OS/security/advisories) tab and click **New Draft Advisory**.
3. Alternatively, report the issue directly via encrypted email to:
   * **Maintainer Contact:** `brijeshy9653@gmail.com`
   * **Subject:** `[SECURITY] Homelab OS Vulnerability Disclosure`

### What to Include in Your Report

To help us triage and patch the issue promptly, please include:
* Description of the vulnerability and its potential impact.
* Exact version or commit SHA affected.
* Step-by-step reproduction instructions or a minimal Proof of Concept (PoC).
* Any suggested remediations or workarounds.

---

## ⏱️ 3. Response Timelines

* **Acknowledgment:** Within **48 hours** of receiving your report.
* **Triage & Assessment:** Within **5 business days**, confirming severity and scope.
* **Fix & Release:** Critical vulnerabilities are prioritized for release within **14 business days**.
* **Public Disclosure:** Coordinated disclosure will occur following the release of the patched version.

---

## 🏰 4. Security Architecture & Threat Mitigation

Homelab OS incorporates several layers of defense:

1. **Password Hashing:**
   - All administrator and user passwords in the control plane are hashed using **`scrypt`** ($N=16384, r=8, p=1$) with a unique 16-byte cryptographically secure salt.
   - Legacy SHA-256 hashes from older installations are transparently upgraded upon valid login.

2. **Automated Brute-Force Protection (Fail2ban):**
   - 3 consecutive failed login attempts from an IP address trigger an automated **30-minute block** stored in the database.
   - Administrators can manage, view, or release blocked IPs from the **Security** tab in the dashboard.

3. **Cloudflare Zero Trust Middleware:**
   - When enabled via `CLOUDFLARE_ZERO_TRUST_ENABLED=true`, the dashboard enforces cryptographic validation of the `Cf-Access-Authenticated-User-Email` header, cross-referencing against authorized accounts in `ALLOWED_ZERO_TRUST_EMAILS`.
   - Private LAN (`192.168.0.0/16`, `10.0.0.0/8`) and Tailscale (`100.64.0.0/10`) ranges are permitted direct access.

4. **Secrets Management:**
   - Real passwords and cryptographic keys are strictly confined to the host `.env` file, which is ignored in version control (`.gitignore`).
   - Only `.env.example` with sanitized placeholders is tracked in the repository.

5. **Container Privilege Isolation & IDOR Hardening:**
   - Media storage mounts for Navidrome and Maloja are mounted **read-only** (`:ro`) to prevent accidental or malicious destruction of audio files.
   - Container controls (`start`, `stop`, `restart`) and log retrieval are strictly scoped to the `MANAGED` service whitelist, preventing unauthorized manipulation of host containers.
   - Container log streaming is clamped to a maximum ceiling of 2,000 lines to protect low-spec hosts from memory exhaustion.

6. **Server-Side Session Token Versioning:**
   - Control plane sessions use database-backed `token_version` tracking.
   - Logging out or changing passwords increments the server-side version, instantly invalidating all previously issued session cookies across all devices.

7. **Anti-Clickjacking & HTTP Security Headers:**
   - Every HTTP response—including early middleware rejections—is hardened with `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, and `Content-Security-Policy: frame-ancestors 'self'`.

8. **Anti-Spoofing & Reverse Proxy Validation:**
   - `CF-Connecting-IP`, `X-Forwarded-For`, and `X-Forwarded-Host`/`Proto` headers are only trusted when requests originate from verified local or private reverse proxies, parsing multi-hop `X-Forwarded-For` chains right-to-left to defeat client-supplied prefix spoofing.
   - Banned IP enforcement covers `/login`, public `/register` (with schema validation and pending-queue caps), and `/svc/{service}` HTTP wake-proxy endpoints.

9. **Server-Side Request Forgery (SSRF) & Subprocess Hardening:**
   - Audio download URLs are validated at enqueue and worker execution time against loopback, RFC-1918, Tailscale CGNAT (`100.64.0.0/10`), link-local metadata (`169.254.169.254`), IPv4-mapped IPv6, numeric/hex/octal IPs, internal service hostnames, and `.local`/`.internal` suffixes, and executed safely via `yt-dlp --no-exec --`.

10. **Secrets Isolation, Backups & Container Confinement:**
    - `resolve_dashboard_secret()` guarantees non-empty CSPRNG signing keys even when environment variables are left blank; Samba enforces configured credentials without weak default fallbacks.
    - `.env` and snapshot archives (`0600` files inside `0700` directories) are created atomically with strict file modes, newline injection sanitization, and `REDISCLI_AUTH` environment isolation instead of CLI password arguments.
    - `admin-dashboard`, `redis`, `navidrome`, and `maloja` enforce `no-new-privileges:true` in `docker-compose.yml`.
