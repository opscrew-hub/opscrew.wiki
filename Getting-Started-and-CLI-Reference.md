# Getting Started & Full CLI Reference

OpsCrew takes an application repository on **GitHub, GitLab, Gitea, or Forgejo** and turns it into a hardened, zero-downtime production deployment on your own cloud account or VPS—without locking you into a control-plane server.

---

## Prerequisites

- **Node.js 22.9+**, `git`, and **OpenTofu** or **Terraform**
- A Git repository (GitHub, GitLab, Gitea, or Forgejo)
- Your cloud provider's API token (e.g., Hetzner, DigitalOcean, AWS, GCP, Azure)
- Optional: `CLOUDFLARE_API_TOKEN` for custom domain DNS and origin protection
- Optional: `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` ([AI models guide](https://docs.opscrew.dev/ai-models/)). **No AI key is required** if you pass `--no-ai` to `analyze` and `adapt`.

---

## 7-Step Deployment Workflow

Run these commands inside your application repository:

```bash
npx opscrew init       # Verify local tools/tokens and add .opscrew/ to .gitignore (free)
npx opscrew analyze    # Detect frameworks, services, and env vars (free with --no-ai)
npx opscrew interview  # Answer traffic, budget, region, provider, and domain questions (free)
npx opscrew design     # Review proposed architectures with estimated monthly cost (free)
npx opscrew adapt      # Open a PR/MR with Dockerfile, .dockerignore, .env.example & /api/health
# Merge the adapt PR/MR, then: git checkout main && git pull
npx opscrew provision  # Approve the exact infra plan, create server, open deploy workflow PR/MR
npx opscrew verify     # Verify live app, health route, and TLS certificate (free)
npx opscrew secure     # Audit server hardening and write SECURITY_REPORT.md (free)
```

To install globally instead of using `npx`:

```bash
npm install -g opscrew
```

---

## Complete CLI Command Reference

| Command | Purpose | Requires LLM? | Docs |
| --- | --- | --- | --- |
| `npx opscrew scan` | Scan repo for leaked secrets, exposed Supabase/Firebase data, and risky config | No (free) | [Security](https://docs.opscrew.dev/security/) |
| `npx opscrew init` | Check local tools and provider tokens | No (free) | [Quickstart](https://docs.opscrew.dev/) |
| `npx opscrew analyze` | Inspect stack, services, and environment variables | Optional (`--no-ai`) | [Quickstart](https://docs.opscrew.dev/) |
| `npx opscrew interview` | Capture traffic, budget, region, provider, and domain | No (free) | [Quickstart](https://docs.opscrew.dev/) |
| `npx opscrew design` | Generate priced architecture options | No (free) | [Quickstart](https://docs.opscrew.dev/) |
| `npx opscrew adapt` | Prepare Dockerfile, health check, and repo files in a PR | Optional (`--no-ai`) | [Builders](https://docs.opscrew.dev/builders/) |
| `npx opscrew provision` | Apply approved OpenTofu plan and open deploy workflow PR | No (free) | [Quickstart](https://docs.opscrew.dev/) |
| `npx opscrew verify` | Verify live endpoint, health check, and TLS | No (free) | [Deeper checks](https://docs.opscrew.dev/deeper-checks/) |
| `npx opscrew secure` | Check server hardening and write `SECURITY_REPORT.md` | No (free) | [Security](https://docs.opscrew.dev/security/) |
| `npx opscrew logs [--follow]` | Stream app logs with secrets masked | No (free) | [Logs & status](https://docs.opscrew.dev/logs-and-status/) |
| `npx opscrew status` | Inspect running containers, CPU, memory, and disk | No (free) | [Logs & status](https://docs.opscrew.dev/logs-and-status/) |
| `npx opscrew rollback` | Redeploy previous image by digest and pause deploys | No (free) | [Rollback](https://docs.opscrew.dev/rollback/) |
| `npx opscrew drift` | Detect drift between generated files and `plan.yaml` | No (free) | [Guide index](https://docs.opscrew.dev/) |
| `npx opscrew advise` | Right-sizing, cost savings, and upkeep recommendations | No (free) | [Advise](https://docs.opscrew.dev/advise/) |
| `npx opscrew rotate` | List credential ages and rotate secrets without downtime | No (free) | [Credential rotation](https://docs.opscrew.dev/credential-rotation/) |
| `npx opscrew values set` | Update a single secret/env var from stdin | No (free) | [Environments](https://docs.opscrew.dev/environments/#changing-one-value) |
| `npx opscrew retarget --to <provider>` | Migrate a live app and database to another cloud | No (free) | [Retarget](https://docs.opscrew.dev/retarget/) |
| `npx opscrew plugin add <aws\|gcp\|azure>` | Install official cloud provider plugins | No (free) | [AWS](https://docs.opscrew.dev/aws/) |
| `npx opscrew mcp install` | Configure OpsCrew MCP in Claude, Codex, Cursor, VS Code | No (free) | [MCP clients](https://docs.opscrew.dev/mcp-clients/) |
| `npx opscrew providers --json` | Print deterministic catalog of providers, sizes, and prices | No (free) | [Guide index](https://docs.opscrew.dev/) |
| `npx opscrew domain buy / connect` | Buy a domain at cost or connect DNS to Cloudflare | No (free) | [Domains](https://docs.opscrew.dev/domains/) |
| `npx opscrew cloudflare move` | Move Cloudflare zone and R2 buckets to another account | No (free) | [Cloudflare move](https://docs.opscrew.dev/cloudflare-move/) |
| `npx opscrew destroy` | Delete infrastructure safely (with confirmation & snapshot option) | No (free) | [Snapshots](https://docs.opscrew.dev/snapshots/) |

---

## Files OpsCrew Commits to Your Repository

```text
your-app/
├── Dockerfile                          # Generated only when needed
├── .github/workflows/                  # (or .gitlab-ci.yml / Gitea / Forgejo)
│   ├── opscrew-deploy.yml              # Zero-downtime deploy pipeline
│   └── opscrew-check.yml               # Scheduled uptime, TLS & disk check
└── opscrew/
    ├── architecture.json               # Detected stack (ARCHITECTURE.md for humans)
    ├── plan.yaml                       # Approved deployment plan
    ├── infra/prod/                     # OpenTofu/Terraform code (server, firewall, DNS)
    ├── runtime/compose.yaml            # Production Docker Compose & proxy config
    ├── secrets.sops.json               # Encrypted recovery copy of secrets
    ├── SECURITY_REPORT.md              # Latest hardening report
    └── RUNBOOK.md                      # Operations, backup & teardown runbook
```

Additional environments (`staging`, `dev`) store their files under `opscrew/environments/<env>/` and `opscrew/infra/<env>/`.
