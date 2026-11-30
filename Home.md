<p align="center">
  <img src="https://raw.githubusercontent.com/opscrew-hub/opscrew/main/.github/assets/opscrew-architecture.jpg" alt="OpsCrew end-to-end architecture: GitHub, GitLab, Gitea, or Forgejo through OpsCrew CLI, Claude Code, Codex, and MCP to Hetzner, AWS, GCP, Azure, DigitalOcean, or your own VPS" width="100%">
</p>

# OpsCrew Wiki

Welcome to the official **OpsCrew Wiki**—a structured guide to deploying any Git repository to a hardened, zero-downtime production environment on your own cloud or VPS with **plain OpenTofu/Terraform, Docker, Caddy/nginx, and CI/CD workflows committed directly to your repository**.

- **Main Repository:** [opscrew-hub/opscrew](https://github.com/opscrew-hub/opscrew)
- **Full Documentation:** [docs.opscrew.dev](https://docs.opscrew.dev/)
- **Tested Engineering Guides & Benchmarks:** [opscrew.dev/blog](https://opscrew.dev/blog/)
- **npm Package:** [`opscrew`](https://www.npmjs.com/package/opscrew)
- **Hosted Dashboard (Optional Web UI):** [opscrew.dev/pricing](https://opscrew.dev/pricing/)

---

## Explore the Wiki

| Section | What You'll Find |
| --- | --- |
| **[Getting Started & CLI Reference](Getting-Started-and-CLI-Reference)** | Prerequisites, the 7-step deploy workflow, `--no-ai` free mode, full CLI command reference, and the generated `opscrew/` file tree. |
| **[Cloud Providers & Hosting Targets](Cloud-Providers-and-Hosting-Targets)** | All 10 supported clouds (Hetzner, DigitalOcean, Contabo, OVHcloud, Kamatera, Linode, Vultr + AWS, GCP, Azure plugins), Own VPS, Home Hosting, Portainer, Cloudflare, GitHub Pages, and shared hosting. |
| **[Git Platforms, CI/CD & Edge Proxies](Git-Platforms-CI-CD-and-Edge-Proxies)** | GitHub, GitLab (cloud & self-managed), Gitea, Forgejo, self-hosted runners, plus Cloudflare, Bunny.net, Gcore, and Fastly. |
| **[Zero-Downtime Deployments & Rollbacks](Zero-Downtime-Deployments-and-Rollbacks)** | How `kamal-proxy` behind Caddy/nginx switches releases with zero dropped requests, one-off migrations, external domain checks, and instant rollback by digest. |
| **[Security Hardening & Private Networking](Security-Hardening-and-Private-Networking)** | Free `npx opscrew scan`, SSH/firewall/`fail2ban` hardening, WireGuard private networks, closing public SSH, read-only DB access, SOPS secrets recovery, and credential rotation. |
| **[AI Assistants: Claude Code, Codex & MCP](AI-Assistants-Claude-Code-Codex-and-MCP)** | Install OpsCrew in Claude Code, OpenAI Codex, Claude Desktop, Cursor, and VS Code (GitHub Copilot) via plugins and `npx opscrew mcp install`. |
| **[Scaling, Databases & Self-Hosted Monitoring](Scaling-Databases-and-Self-Hosted-Monitoring)** | Multi-server scaling, split placement, monorepos, PR previews, databases, queues, Prometheus/Loki/Grafana monitoring, Beszel, Grafana Cloud, alerts, and snapshots. |
| **[OpsCrew vs Coolify, Dokploy, Kamal & Vercel](OpsCrew-vs-Coolify-Dokploy-Kamal-and-Vercel)** | Objective architecture comparison: repo-first IaC with zero lock-in vs control-plane PaaS vs managed cloud platforms. |
| **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** | Free `--no-ai` usage, zero lock-in guarantees, failed deploy recovery, `opscrew drift`, and cloud-to-cloud migration with `opscrew retarget`. |

---

## Core Design Principles

1. **Zero lock-in:** Everything OpsCrew creates is a plain file in your Git repository (`opscrew/plan.yaml`, OpenTofu HCL, Docker Compose, reverse proxy config, CI/CD workflows, runbook). Remove OpsCrew and your production stack keeps running unchanged.
2. **Human approval by hash:** OpsCrew never provisions servers or applies infrastructure changes silently—you approve the exact plan and monthly cost estimate first.
3. **Free & open source (Apache-2.0):** The CLI, secret scanner (`npx opscrew scan`), hardening audit (`npx opscrew secure`), and `--no-ai` mode are free for individual developers and teams.
