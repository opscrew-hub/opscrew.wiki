# Git Platforms, CI/CD & Edge Proxies

OpsCrew is not tied to GitHub or Cloudflare. It works across multiple Git forges, CI/CD runner setups, reverse proxies, and edge CDN providers.

---

## Supported Git Platforms

| Git Platform | CI/CD & Registry | Previews & Runners | Documentation |
| --- | --- | --- | --- |
| **GitHub** | GitHub Actions + GHCR | PR previews + self-hosted runners | [When deploys run](https://docs.opscrew.dev/when-deploys-run/) |
| **GitLab** (GitLab.com & self-managed) | `.gitlab-ci.yml` + GitLab Container Registry | Merge-request previews + self-hosted GitLab Runners | [GitLab guide](https://docs.opscrew.dev/gitlab/) |
| **Gitea** (cloud & self-hosted) | Gitea Actions + Gitea Registry | Supports [provisioning self-hosted Gitea](https://docs.opscrew.dev/gitea-self-hosted/) | [Gitea guide](https://docs.opscrew.dev/gitea/) |
| **Forgejo** | Forgejo Actions + Registry | Full Forgejo workflow support | [Forgejo guide](https://docs.opscrew.dev/forgejo/) |

### Self-Hosted Runners
Don't want to pay for hosted CI minutes or expose SSH to public runner IPs? OpsCrew can configure [self-hosted runners and dedicated runner machines](https://docs.opscrew.dev/runners/) so builds and deploys execute on your own server or workstation.

---

## Reverse Proxies on the Server

OpsCrew configures your reverse proxy with automatic HTTPS (TLS 1.2/1.3), consistent security headers, hostname validation, and custom routing rules ([Reverse proxy guide](https://docs.opscrew.dev/reverse-proxy/)):

- **Caddy** (default, automatic TLS)
- **nginx**
- **OpenLiteSpeed**

---

## Edge Proxies, CDNs & DNS Providers

| Edge / DNS Provider | Capabilities | Documentation |
| --- | --- | --- |
| **Cloudflare** | DNS management, multi-app zones, Full (strict) TLS, probe blocking, [origin protection](https://docs.opscrew.dev/origin-protection/), and [account migration](https://docs.opscrew.dev/cloudflare-move/) | [Cloudflare guide](https://docs.opscrew.dev/cloudflare/) |
| **Bunny.net** | Edge proxy and DNS integration | [Bunny.net guide](https://docs.opscrew.dev/bunny/) |
| **Gcore** | Edge proxy and DNS integration | [Gcore guide](https://docs.opscrew.dev/gcore/) |
| **Fastly** | Edge proxy integration | [Fastly guide](https://docs.opscrew.dev/fastly/) |

### Buying or Connecting a Domain
- `npx opscrew domain buy <domain>` — buy a domain at cost via Cloudflare, Porkbun, Namecheap, or GoDaddy after confirming the exact price.
- `npx opscrew domain connect <domain>` — move an existing domain's DNS to Cloudflare.
- See [Buying or connecting a domain](https://docs.opscrew.dev/domains/).
