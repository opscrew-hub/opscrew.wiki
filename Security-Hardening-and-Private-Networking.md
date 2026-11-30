# Security Hardening, Secret Scanning & Private Networking

Security in OpsCrew is built into every deploy, requires **no AI model**, and is **free**. Every infrastructure change is approved by its plan hash, and no plaintext secret is ever written into a plan, log, report, pull request, or repository.

---

## 1. Free Repository Secret & Config Scanner (`npx opscrew scan`)

Run `npx opscrew scan` inside any repository at any time (even if you don't deploy with OpsCrew):

- Detects leaked API keys, tokens, and hardcoded credentials
- Checks for exposed **Supabase** and **Firebase** data configurations
- Flags risky Dockerfile, CI/CD workflow, and production settings

---

## 2. Automated Server Hardening (`npx opscrew secure`)

On servers OpsCrew provisions (or an existing server configured through the host plan), OpsCrew sets up and verifies:

- **SSH hardening:** Dedicated `deploy` user, key-only SSH (no password logins), modern SSH algorithms only
- **Host firewall & intrusion prevention:** Only SSH and web ports (80/443) exposed, **`fail2ban`** enabled, and automatic security updates configured
- **Container isolation:** Docker log rotation limits, non-root container images, and internal-only database/cache ports (never exposed on public interfaces)
- **HTTPS & TLS:** TLS 1.2/1.3 only, consistent security headers on Caddy/nginx, hostname rejection for unconfigured domains, and [CAA records](https://docs.opscrew.dev/tls-and-caa/)
- **Cloudflare origin protection:** Restricts server ingress so only Cloudflare acting for your zone can reach the origin, with Full (strict) TLS and probe blocking (`/.env`, etc.) ([Origin protection guide](https://docs.opscrew.dev/origin-protection/))
- **Supply chain security:** SBOM, provenance, optional image signing, Dependabot, and immutable deploy tags ([Supply chain guide](https://docs.opscrew.dev/supply-chain/))

---

## 3. WireGuard Private Network, Zero Public SSH & Database Access

- **[Private network for your devices](https://docs.opscrew.dev/private-network/):** Join your laptop/workstation to your app's private **WireGuard** network so SSH, monitoring dashboards, and internal services are reachable only privately.
- **[Close public SSH](https://docs.opscrew.dev/public-ssh/):** Once your devices are on the WireGuard private network, close port 22 on the public internet completely.
- **[Production database access](https://docs.opscrew.dev/database-access/):** Grant your device a dedicated, read-only database login over WireGuard (off by default).
- **[Split placement](https://docs.opscrew.dev/split-placement/):** Databases running on a separate server only accept connections from your app servers over WireGuard.

---

## 4. Secrets Recovery & Zero-Downtime Credential Rotation

- **Encrypted secrets recovery (`secrets.sops.json`):** Encrypted to your key so you can restore all deployment secrets on a new machine ([Secrets recovery guide](https://docs.opscrew.dev/secrets-recovery/)).
- **Credential rotation (`npx opscrew rotate`):** Lists every password, key, and token OpsCrew created along with its age, and rotates any credential without breaking the running app ([Credential rotation guide](https://docs.opscrew.dev/credential-rotation/)).

### Official Security Documentation
- [Security overview](https://docs.opscrew.dev/security/)
- [Deeper security checks](https://docs.opscrew.dev/deeper-checks/)
- [TLS certificates & CAA](https://docs.opscrew.dev/tls-and-caa/)
