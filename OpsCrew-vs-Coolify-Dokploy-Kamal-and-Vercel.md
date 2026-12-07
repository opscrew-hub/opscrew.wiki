# OpsCrew vs Coolify, Dokploy, Kamal, Vercel & Heroku

Developers evaluating self-hosted deployment tools often compare **OpsCrew** with control-plane PaaS tools (**Coolify**, **Dokploy**), SSH deployers (**Kamal**), and managed cloud platforms (**Vercel**, **Render**, **Heroku**).

The core architectural difference: **OpsCrew does not run a permanent management server.** Instead, it commits plain OpenTofu/Terraform, Docker Compose, Caddy/nginx, and CI/CD workflows directly into your Git repository.

---

## Feature & Architecture Comparison

| Capability | OpsCrew | Coolify / Dokploy | Kamal | Vercel / Render / Heroku |
| --- | --- | --- | --- | --- |
| **Control-plane server required** | **No** (runs locally / CI / MCP) | Yes (always-on UI server) | No (CLI over SSH) | Managed by vendor |
| **Plain IaC & CI/CD in your Git repo** | **Yes** (OpenTofu + the Git platform's CI) | Stored in panel database | YAML config only | Platform-managed |
| **Cloud & hosting targets** | **11 cloud server providers plus AWS, Google Cloud and Azure** (Hetzner, DigitalOcean, Contabo, etc.) + Own VPS, Portainer, Home, Cloudflare | Any Linux VPS | Any Linux VPS | Vendor cloud only |
| **Git platforms** | GitHub, GitLab, Gitea, Forgejo, Bitbucket, Azure DevOps | GitHub, GitLab, Gitea | Any Git | GitHub / GitLab |
| **Zero-downtime deploys** | Built-in (`kamal-proxy` + Caddy/nginx) | Built-in | Built-in (`kamal-proxy`) | Built-in |
| **Server hardening & WireGuard** | Built-in (`fail2ban`, SSH, WireGuard, `opscrew secure`) | Basic | Manual | Managed |
| **Free repo secret scanner** | Built-in (`npx opscrew scan`) | No | No | No |
| **Claude Code, Codex & MCP support** | **Native plugins + MCP server** | Official MCP servers | No | Official MCP servers (agent plugins for Vercel and Render) |
| **Vendor lock-in if removed** | **None** (your infra keeps running unchanged) | Medium (panel manages stack) | Low | High |
| **Pricing** | Free & Apache-2.0 CLI (optional Hosted Dashboard) | Free OSS (self-hosted) | Free MIT | Usage / seat markup |

---

## When to Choose OpsCrew

- You want **cloud VPS pricing** (€4–€20/mo on Hetzner, DigitalOcean, Contabo, etc.) instead of PaaS per-seat and bandwidth markups.
- You want **standard OpenTofu, Docker, and CI/CD files in your repo** so any engineer can inspect, version, or take over the stack without learning a proprietary panel.
- You want **built-in security hardening, WireGuard private networking, and secret scanning** out of the box.
- You already build with **Claude Code, OpenAI Codex, Cursor, or VS Code** and want human-approved DevOps workflows right in your editor.

---

## Migration Guides from Managed PaaS

- [Migrate a Heroku app and its Postgres database to a VPS](https://opscrew.dev/blog/migrate-heroku-app-to-a-vps/)
- [Deploy a v0 app without Vercel](https://opscrew.dev/blog/deploy-v0-app-without-vercel/)
- [Deploy a Replit app to a VPS](https://opscrew.dev/blog/deploy-replit-app-to-a-vps/)
- [Deploy Next.js to a VPS with Docker and HTTPS](https://opscrew.dev/blog/deploy-nextjs-to-a-vps/)
