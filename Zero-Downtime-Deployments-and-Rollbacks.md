# Zero-Downtime Deployments & Instant Rollbacks

Standard `docker compose up -d` stops your old container before starting the new one, causing `502` errors on every deploy. OpsCrew eliminates deploy downtime automatically using **`kamal-proxy` behind Caddy** (or nginx / OpenLiteSpeed).

<p align="center">
  <img src="https://raw.githubusercontent.com/opscrew-hub/opscrew/main/.github/assets/opscrew-zero-downtime-deploy-flow.jpg" alt="OpsCrew zero-downtime deploy flow with kamal-proxy behind Caddy: one-off DB migrations, 60-second health check, 30-second draining, external domain verification, and automatic rollback by digest" width="100%">
</p>

---

## How OpsCrew Switches Releases Without Downtime

1. **Migrations run first:** If `app.releaseCommand` is set in `opscrew/plan.yaml` (e.g., `prisma migrate deploy`), OpsCrew runs it in a one-off container of the new image. If it fails, the deploy stops and the running version stays live.
2. **New container starts alongside the running one:** Databases, caches, and the proxy are never restarted during an app deploy.
3. **Health check (`≤ 60s`):** `kamal-proxy` polls the new container's health route. If it fails to pass within 60 seconds, the new container is removed without ever receiving a single visitor request.
4. **Traffic switch & graceful drain (`30s`):** `kamal-proxy` routes all new requests to the healthy new container while the old container gets 30 seconds (configurable) to finish in-flight requests.
5. **External domain verification:** OpsCrew verifies your live site from outside through your domain. If that check fails, OpsCrew **automatically switches back** to the previous working version and fails the deploy run.

> **Low-memory servers (< 1 GB RAM):** On tiny VPS instances without enough memory to run two copies concurrently, OpsCrew restarts the app in place instead and holds incoming requests for up to 90 seconds while the new container boots.

---

## Instant Rollbacks by Image Digest

```bash
npx opscrew rollback
```

- Redeploys the previous working image **by its immutable SHA-256 digest** (no rebuild required).
- Goes through the exact same health-checked, zero-downtime switch.
- Pauses automatic deploys until you explicitly resume them, preventing a new push from re-breaking production.

---

## Best Practices for Zero-Downtime Releases

- **Expand-and-contract database migrations:** Because old and new containers overlap briefly during the switch, add new columns/tables in one release and drop deprecated ones in a subsequent release.
- **Keep sessions external:** Store sessions in PostgreSQL, Valkey/Redis, or signed cookies rather than in-process memory.
- **Fast, local health endpoint:** Ensure `/api/health` (or your configured route) returns HTTP `200` quickly once the app can serve requests.

---

## Deep Dives & Empirical Benchmarks

- [Official zero-downtime deployment documentation](https://docs.opscrew.dev/zero-downtime/)
- [Official rollback documentation](https://docs.opscrew.dev/rollback/)
- [When a deploy fails, and how to recover](https://docs.opscrew.dev/when-a-deploy-fails/)
- [Zero-downtime deployment with Docker Compose (tested under 53,978 requests)](https://opscrew.dev/blog/zero-downtime-deployment-docker-compose/)
