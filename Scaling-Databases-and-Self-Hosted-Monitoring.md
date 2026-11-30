# Scaling, Databases, Workers & Self-Hosted Monitoring

OpsCrew scales cleanly from a single €4–€8/month VPS to multi-server production architectures with dedicated database nodes, background workers, message brokers, and private observability.

---

## Multi-Server Scaling, Monorepos & Environments

- **[Scaling across servers](https://docs.opscrew.dev/scaling/):** Run multiple web and worker replicas across separate servers.
- **[Split placement](https://docs.opscrew.dev/split-placement/):** Place PostgreSQL, Redis/Valkey, or heavy stateful services on their own dedicated server connected over WireGuard.
- **[Several apps in one repository (monorepos)](https://docs.opscrew.dev/several-apps/):** Deploy multiple apps independently from a single Git repo.
- **[Shared server](https://docs.opscrew.dev/shared-server/):** Run a second app on another OpsCrew app's existing server to save cost.
- **[Environments (`dev`, `staging`, `prod`)](https://docs.opscrew.dev/environments/):** Promote the exact same tested container image from staging to production without rebuilding.
- **[Pull request previews](https://docs.opscrew.dev/previews/):** Give every PR/MR its own live preview URL on a dedicated small preview server ([PR previews blog guide](https://opscrew.dev/blog/preview-environments-on-your-own-server/)).

---

## Databases, Storage, Brokers & Search Engines

Every component gets a generated password, explicit memory limit, cost breakdown ([Components guide](https://docs.opscrew.dev/components/)), and internal-only network isolation:

| Category | Supported Technologies | Documentation |
| --- | --- | --- |
| **Databases** | PostgreSQL, MySQL, MariaDB, MongoDB, SQLite | [Databases](https://docs.opscrew.dev/databases/) |
| **Workers & Cron** | Background job processors & scheduled cron jobs from your app's image | [Workers & cron](https://docs.opscrew.dev/workers-and-cron/) |
| **Object Storage** | Cloudflare R2, DigitalOcean Spaces, Hetzner Object Storage, Garage | [Object storage](https://docs.opscrew.dev/object-storage/) |
| **Caches & Brokers** | Valkey, Redis 8, Dragonfly, RabbitMQ, NATS, Kafka, Redpanda | [Brokers](https://docs.opscrew.dev/brokers/) |
| **Search & Analytics** | OpenSearch, Elasticsearch, Meilisearch, Typesense, ClickHouse, Neo4j | [Search & analytics](https://docs.opscrew.dev/search-and-analytics/) |

---

## Observability, Monitoring, Alerts & Snapshots

| Option | What It Provides | Cost | Documentation |
| --- | --- | --- | --- |
| **CLI Logs & Status** | `npx opscrew logs --follow` (secrets masked) & `npx opscrew status` (CPU/RAM/disk) | Free | [Logs & status](https://docs.opscrew.dev/logs-and-status/) |
| **Scheduled Alerts** | GitHub Actions check opens an issue + optional Slack/Discord/ntfy alert on downtime, expiring TLS cert, or full disk | Free | [Alerts](https://docs.opscrew.dev/alerts/) |
| **Self-Hosted Monitoring** | Private **Prometheus + Loki + Grafana** stack on your own servers (never exposed publicly) | Free (your server) | [Monitoring](https://docs.opscrew.dev/monitoring/) |
| **Beszel** | Lightweight server charts and metric history | Free | [Beszel](https://docs.opscrew.dev/beszel/) |
| **Grafana Cloud** | Opt-in searchable logs and 14-day metrics on Grafana's free tier | Free tier | [Grafana Cloud](https://docs.opscrew.dev/grafana-cloud/) |
| **Server Agent** | Lightweight agent streaming live logs to the OpsCrew dashboard | Optional | [Server agent](https://docs.opscrew.dev/server-agent/) |
| **Snapshots & Restores** | Create and restore server snapshots directly from OpsCrew | Cloud storage cost | [Snapshots](https://docs.opscrew.dev/snapshots/) |
