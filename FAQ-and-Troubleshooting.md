# FAQ & Troubleshooting

---

## Frequently Asked Questions

### Can I use OpsCrew completely free without an AI API key?
Yes. `npx opscrew scan`, `init`, `interview`, `design`, `provision`, `verify`, `secure`, `logs`, `status`, `drift`, `advise`, `rotate`, and `rollback` are free and never require an LLM key. Pass `--no-ai` to `analyze` and `adapt` to run the entire workflow without an AI model.

### What happens if I stop using or uninstall OpsCrew?
Your production deployment keeps running unchanged. Everything OpsCrew creates—OpenTofu/Terraform code, Docker Compose files, Caddy/nginx configs, and CI/CD workflows—lives as plain files inside your own Git repository on your own cloud account.

### Does OpsCrew work with GitLab, Gitea, Forgejo, or AWS/GCP/Azure?
Yes. OpsCrew supports **GitHub, GitLab (cloud and self-managed), Gitea, and Forgejo** natively. For major cloud managed services, install the official provider plugins via `npx opscrew plugin add aws`, `gcp`, or `azure`.

### How is the Hosted Dashboard different from the open-source CLI?
The CLI is free and Apache-2.0 licensed. The optional [Hosted Dashboard](https://opscrew.dev/pricing/) adds a shared web UI across projects and teams—including multi-project Overview, Alerts, scheduled Drift & Security checks, multi-person Approvals, and Cloud Spend forecasts.

### How does OpsCrew handle Next.js, Node.js, Python, Go, or PHP apps?
`npx opscrew analyze` detects your framework automatically and selects a non-root, pinned container builder (OpsCrew Dockerfile, Buildpacks, Railpack, or your own Dockerfile). For Next.js, `adapt` configures standalone output and `/api/health` automatically ([Builders guide](https://docs.opscrew.dev/builders/)).

---

## Common Troubleshooting

### A deploy failed — is my site down?
No. During a zero-downtime deploy, if the release migration fails, the new container fails its 60-second health check, or the external domain check fails, OpsCrew keeps (or automatically reverts to) the previous working release. See [When a deploy fails, and how to recover](https://docs.opscrew.dev/when-a-deploy-fails/).

### How do I roll back to the previous release?
Run:
```bash
npx opscrew rollback
```
This redeploys the previous image by its immutable digest with no rebuild and pauses deploys until you resume them ([Rollback guide](https://docs.opscrew.dev/rollback/)).

### How do I check if generated files are out of sync with `plan.yaml`?
Run:
```bash
npx opscrew drift
```
`opscrew drift` checks whether generated infrastructure and runtime files match the committed `opscrew/plan.yaml` (and notes which OpsCrew version generated them).

### How do I change one environment variable or secret without re-provisioning?
```bash
npx opscrew values set --env prod MY_VAR
```
Reads the new value from standard input and updates the environment cleanly ([Changing one value](https://docs.opscrew.dev/environments/#changing-one-value)).

### Where can I get help or report a bug?
- **GitHub Issues:** [opscrew-hub/opscrew/issues](https://github.com/opscrew-hub/opscrew/issues)
- **Full Documentation:** [docs.opscrew.dev](https://docs.opscrew.dev/)
- **Contact & Support:** [opscrew.dev/support](https://opscrew.dev/support/)
