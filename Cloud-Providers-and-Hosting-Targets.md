# Supported Cloud Providers & Hosting Targets

OpsCrew deploys your app to **11 cloud server providers plus AWS, Google Cloud and Azure**, servers you already own, home hardware, Portainer, serverless static hosts, or shared hosting accounts—using plain infrastructure-as-code in your repository.

---

## Cloud VPS Providers (Built-In)

| Provider | Best For | Documentation |
| --- | --- | --- |
| **Hetzner Cloud** | Best price/performance European & US VPS | [Hetzner guide](https://docs.opscrew.dev/hetzner/) |
| **DigitalOcean** | Simple global Droplets & managed Spaces | [DigitalOcean guide](https://docs.opscrew.dev/digitalocean/) |
| **Contabo** | High-RAM / low-cost VPS servers | [Contabo guide](https://docs.opscrew.dev/contabo/) |
| **OVHcloud** | European & global cloud infrastructure | [OVHcloud guide](https://docs.opscrew.dev/ovhcloud/) |
| **Kamatera** | Flexible global VPS locations | [Kamatera guide](https://docs.opscrew.dev/kamatera/) |
| **Akamai Cloud (Linode)** | Global developer-friendly cloud VPS | [Linode guide](https://github.com/opscrew-hub/opscrew/blob/main/docs/guide/linode.md) |
| **Vultr** | Worldwide high-frequency VPS regions | [Vultr guide](https://github.com/opscrew-hub/opscrew/blob/main/docs/guide/vultr.md) |

---

## Major Clouds: AWS, Google Cloud & Azure (Official Plugins)

To keep the core `opscrew` CLI fast and lightweight, major cloud providers ship as pinned, signature-verified official plugins (`@opscrew/provider-*`):

```bash
npx opscrew plugin add aws    # Amazon Web Services
npx opscrew plugin add gcp    # Google Cloud Platform
npx opscrew plugin add azure  # Microsoft Azure
```

- **[Amazon Web Services (AWS)](https://docs.opscrew.dev/aws/):** Lambda Web Functions, Lightsail Containers, ECS Fargate, EC2 + Docker Compose, RDS PostgreSQL/MySQL, ElastiCache Valkey, S3 + CloudFront, and CloudWatch—generated as clean OpenTofu HCL.
- **[Google Cloud (GCP)](https://docs.opscrew.dev/gcp/):** GCP infrastructure design, OpenTofu generation, and security checks.
- **[Microsoft Azure](https://docs.opscrew.dev/azure/):** Azure infrastructure design, OpenTofu generation, and security checks.

---

## Self-Hosted, Local, Serverless & Shared Hosting Targets

| Target | When to Use It | Documentation |
| --- | --- | --- |
| **Own VPS / Existing Server** | Harden and deploy to any Linux server you already rent (supports multiple apps) | [Own server guide](https://docs.opscrew.dev/own-server/) |
| **Home Hosting** | Host your app on home hardware safely | [Home hosting guide](https://docs.opscrew.dev/home-hosting/) |
| **Existing Portainer** | Deploy directly to a Portainer instance (e.g., on a NAS) or install Portainer on a VPS | [Portainer target](https://docs.opscrew.dev/portainer-target/) · [Portainer UI](https://docs.opscrew.dev/portainer/) |
| **Local Production Stack** | Run the exact production Docker stack on your own laptop without a cloud account | [Localhost guide](https://docs.opscrew.dev/localhost/) |
| **Cloudflare** | Serverless hosting for static and server-rendered sites (free for static files) | [Cloudflare hosting](https://docs.opscrew.dev/cloudflare-hosting/) |
| **GitHub Pages** | Free static site publishing for public repositories | [GitHub Pages](https://docs.opscrew.dev/github-pages/) |
| **Shared Hosting** | Deploy static sites and PHP apps to cPanel, Plesk, DirectAdmin, or SFTP-only accounts | [Hosting accounts](https://docs.opscrew.dev/hosting-accounts/) ([cPanel](https://docs.opscrew.dev/cpanel/), [Plesk](https://docs.opscrew.dev/plesk/), [DirectAdmin](https://docs.opscrew.dev/directadmin/), [SFTP](https://docs.opscrew.dev/sftp/)) |

---

## Moving Between Cloud Providers (`opscrew retarget`)

Because OpsCrew commits standard OpenTofu and Docker Compose files to your repository, you are never stuck with one provider:

```bash
npx opscrew retarget --to <provider>
```

OpsCrew provisions the new server next to the old one, copies your database during a short maintenance window, switches DNS, and removes the old server only when you run `npx opscrew retarget --finish` ([Retarget guide](https://docs.opscrew.dev/retarget/)).

---

## Machine-Readable Provider & Pricing Catalog

Run `npx opscrew providers` (or `npx opscrew providers --json`) to inspect every supported cloud provider, required credential variables, regions, server sizes, and OpsCrew's built-in dated price list—offline, with no token required.

### Related Blog Guides
- [How to deploy a web app to a VPS: the complete guide](https://opscrew.dev/blog/deploy-web-app-to-a-vps/)
- [Hetzner vs DigitalOcean for a small production app](https://opscrew.dev/blog/hetzner-vs-digitalocean/)
- [Deploy a Docker Compose app to Hetzner with GitHub Actions](https://opscrew.dev/blog/deploy-docker-compose-to-hetzner/)
- [Deploy a Docker app to a DigitalOcean Droplet](https://opscrew.dev/blog/deploy-to-a-digitalocean-droplet/)
