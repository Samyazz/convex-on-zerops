<!-- This file is read by Zerops. Only content between the #ZEROPS_EXTRACT markers
     is used; the prose outside the markers is for humans browsing the repo. -->

# Self-Hosted Convex — Zerops recipe

<!-- #ZEROPS_EXTRACT_START:name# -->
Self-Hosted Convex
<!-- #ZEROPS_EXTRACT_END:name# -->

<!-- #ZEROPS_EXTRACT_START:shape# -->
software
<!-- #ZEROPS_EXTRACT_END:shape# -->

<!-- #ZEROPS_EXTRACT_START:intro# -->
The open-source Convex backend and dashboard, self-hosted on Zerops — reactive database, serverless TypeScript functions, cron and file storage. No Docker; SQLite for dev, managed PostgreSQL (single or HA) for production.
<!-- #ZEROPS_EXTRACT_END:intro# -->

<!-- #ZEROPS_EXTRACT_START:cover# -->
![Convex dashboard running on Zerops](https://raw.githubusercontent.com/Samyazz/convex-on-zerops/main/.zerops-recipe/cover.png)
<!-- #ZEROPS_EXTRACT_END:cover# -->

<!-- #ZEROPS_EXTRACT_START:description# -->
Convex is an open-source reactive backend: a document database with **live queries**, **serverless TypeScript functions**, scheduled jobs, file storage and a built-in dashboard. Your app subscribes to query results and the backend pushes updates in real time — no polling, no cache wiring. This recipe runs the **official Convex backend** (the precompiled binary, **no Docker**) and the **dashboard** directly on a Zerops project — your own infrastructure, your own bill — with the database, file storage, TLS and networking fully managed by the platform.

It ships three environments for the whole lifecycle. **Stage** runs the backend on local **SQLite** in a single lightweight container — the cheapest way to develop, preview or kick the tires. **Small Production** moves persistence to a managed single-node **PostgreSQL**, with Convex's files and search indexes on a durable shared-storage volume. **HA Production** upgrades that database to a **3-node PostgreSQL cluster** with automatic failover and a read replica, on production-grade core services and dedicated CPU. Every tier exposes one public origin — API, websockets and HTTP actions (under `/http`) — with automatic TLS, and the same dashboard for managing tables, functions and logs.
<!-- #ZEROPS_EXTRACT_END:description# -->

<!-- #ZEROPS_EXTRACT_START:features# -->
- **Reactive database + serverless functions** — live queries, TypeScript mutations/actions, cron, file and vector storage: the whole Convex backend, self-hosted.
- **One public origin** — API, websockets and HTTP actions (served under `/http`) on a single subdomain with automatic TLS.
- **Pluggable persistence** — local SQLite for dev, or managed PostgreSQL: single-node, or a 3-node HA cluster with automatic failover and a read replica.
- **Durable file & search storage** — Convex blobs and search indexes on a shared-storage volume (PostgreSQL tiers).
- **Built-in dashboard** — the prebuilt Convex dashboard served as a static site: browse tables, run functions, read logs.
- **No Docker** — runs the official precompiled binary on a full Linux container; fast cached builds, version pinned (bump to upgrade).
- **Secure by default** — instance secret generated at import, admin keys minted offline, the database reached only over the private network.
<!-- #ZEROPS_EXTRACT_END:features# -->

<!-- #ZEROPS_EXTRACT_START:takeover-guide# -->
This recipe deploys a **running** backend and dashboard. A couple of one-time steps connect them to you — the backend already knows its own public origin, so there is nothing to configure unless you add a custom domain.

**1. Generate an admin key.** Open the **backend** service in Zerops and run, in its runtime container:

```bash
./convex-local-backend keygen admin-key --instance-name "$INSTANCE_NAME" --instance-secret "$INSTANCE_SECRET"
```

Copy the printed key (it looks like `db|01abc…`).

**2. Open the dashboard.** Visit the **dashboard** service's public URL. On the login screen, enter the **backend** service's public URL as the deployment URL and paste the admin key.

**3. Push your functions.** From your local Convex project:

```bash
export CONVEX_SELF_HOSTED_URL="https://<your-backend-subdomain>.zerops.app"
export CONVEX_SELF_HOSTED_ADMIN_KEY="<the admin key from step 1>"
npx convex deploy
```

**Secrets**

| Variable | What it is | Action |
| --- | --- | --- |
| `INSTANCE_SECRET` | 64-hex root secret, generated at import; mints every admin key | keep safe, never commit; rotate by changing it and regenerating admin keys |
| admin key | derived from `INSTANCE_NAME` + `INSTANCE_SECRET` | use for dashboard login and `npx convex deploy` |

**Custom domain.** The backend auto-detects its Zerops subdomain as its origin. If you route your own domain to it, set `CONVEX_CLOUD_ORIGIN=https://yourdomain` and `CONVEX_SITE_ORIGIN=https://yourdomain/http` on the backend service and restart.
<!-- #ZEROPS_EXTRACT_END:takeover-guide# -->

<!-- #ZEROPS_EXTRACT_START:knowledge-base# -->
### Architecture

Convex is **single-writer**: exactly one backend process owns the instance, so the recipe pins `minContainers: 1 / maxContainers: 1` in every tier. Scale is vertical (a bigger container) and, for durability and read throughput, in the database tier — never by adding backend containers. The backend serves the client API and websockets on port `3210`; HTTP actions are exposed on the **same public origin under `/http`** (internally proxied from port `3211`), so a single subdomain is all you need. The dashboard is a static Next.js export that talks to the backend from the browser using the deployment URL + admin key you enter at login. On the PostgreSQL tiers, relational data lives in managed Postgres while file storage and search indexes live on a mounted shared-storage volume.

### Environment variables

| Variable | Service | Meaning |
| --- | --- | --- |
| `INSTANCE_NAME` | backend | instance identity; on Postgres tiers it is `db` so Convex's derived database name matches Zerops' default database |
| `INSTANCE_SECRET` | backend (secret) | 64-hex root secret, generated at import |
| `CONVEX_CLOUD_ORIGIN` | backend | public API origin; auto-resolves to the Zerops subdomain — set it only for a custom domain |
| `CONVEX_SITE_ORIGIN` | backend | HTTP-actions origin = cloud origin + `/http` |
| `PG_HOST` / `PG_USER` / `PG_PASS` | backend | cross-service references to the `db` service (Postgres tiers) |
| `DATA_DIR` / `FILES_DIR` | backend | SQLite directory (Stage) / file + search-index directory on the mounted volume (Postgres tiers) |

### Persistence and scaling

Stage stores everything in one **SQLite** file on the container's disk — it survives restarts and function pushes, but a full redeploy (rebuild) resets it; treat Stage as disposable. Small and HA Production keep relational data in managed **PostgreSQL** (durable, automatically backed up) and files/indexes on a durable shared-storage volume. The backend connects to Postgres over the private network on port `5432` with `?sslmode=disable` plus `--do-not-require-ssl`: the private network is the security boundary, and the single-container Postgres presents a Zerops-CA TLS certificate that Convex's client would otherwise reject.

### Upgrading

The Convex version is pinned in `zerops.yml` as the release tag in the three download URLs (`REL = precompiled-…`). To upgrade, bump that tag and redeploy. Because upgrading means editing the build repo, **fork this recipe** and point each service's `buildFromGit` at your fork to own the version. Run `npx convex export` to back up your data before changing database providers.

### Multi-tenancy

The backend also supports `--db postgres-v5-multitenant` (the `backendmultitenant` setup in `zerops.yml`): many Convex instances share **one** Postgres database, partitioned by an `instance_name` column, still one backend process per tenant. This densifies many small apps onto one managed database. It is **not** a shared backend — see `MULTITENANCY.md` in the project notes for the full model and a verified two-tenant proof.

### Troubleshooting

- **Backend crash-loops with "Couldn't hexdecode key" / "Hex-decoded key was N bytes".** `INSTANCE_SECRET` must be **exactly 64 hex characters** (32 bytes). The recipe generates it with `<@generateRandomString(<64>)|sha256>`; if you set it yourself, use `openssl rand -hex 32`.
- **Dashboard can't reach the backend.** Enter the backend's **public** URL (not `localhost`) as the deployment URL, and confirm the backend's `CONVEX_CLOUD_ORIGIN` matches it.
- **Postgres TLS error ("invalid peer certificate: UnknownIssuer").** Connect on port `5432` with `?sslmode=disable` and `--do-not-require-ssl` — both are already set in the recipe.
<!-- #ZEROPS_EXTRACT_END:knowledge-base# -->
