# gh-actions-monorepo-build-deploy

A reusable GitHub Actions workflow for a common deployment shape:

1. Build N Docker images **in parallel** (frontend, backend, worker, …)
2. Push each to GHCR with both `:latest` and `:<sha>` tags
3. SSH to a single VM, pull the new images, `docker compose up -d --force-recreate`
4. Health-check; fail the workflow if it doesn't come up

Total time: ~5 min on warm cache, ~12 min cold.

## When to use

- One VM, one `docker-compose.yml`, several services baked from the same monorepo.
- You're past "just push to PaaS" but not yet at "we run Kubernetes."
- You want the deploy to be transparent and inspectable — no opinionated tool in the middle.

If you've outgrown that shape (multi-region, blue/green, k8s, infra-as-code), this isn't for you.

## Install

```bash
mkdir -p .github/workflows
cp gh-actions-monorepo-build-deploy/.github/workflows/build-deploy.yml \
   .github/workflows/build-deploy.yml
```

## Configure

### Repository secrets

| Secret | What |
|---|---|
| `SSH_PRIVATE_KEY` | Private key (PEM body) that authorizes you to SSH to the VM |
| `GITHUB_TOKEN` | Auto-provided by Actions — used to pull from GHCR |

### Repository variables

| Variable | Example |
|---|---|
| `DEPLOY_HOST` | `203.0.113.42` (the VM's public IP or DNS name) |
| `HEALTH_CHECK_HOST` | `app.example.com` (where `/health` should return 200 after deploy) |

### Image matrix

Edit the `matrix.include` block in `build-deploy.yml` to list your images:

```yaml
matrix:
  include:
    - image: app-frontend
      context: ./frontend
      dockerfile: ./frontend/Dockerfile
    - image: app-backend
      context: ./backend
      dockerfile: ./backend/Dockerfile
```

Each entry runs in parallel.

## On the VM

You need a `docker-compose.yml` at `~/app/` that references the images by their GHCR paths:

```yaml
services:
  frontend:
    image: ghcr.io/<your-org>/app-frontend:latest
    restart: unless-stopped
    # ...
  backend:
    image: ghcr.io/<your-org>/app-backend:latest
    restart: unless-stopped
    # ...
```

The deploy step `cd ~/app && docker compose up -d --force-recreate` does the actual rotation.

## Manual deploy

```bash
gh workflow run build-deploy.yml
```

## Rollback

`:latest` is the current; `:<sha>` is each previous version. To roll back:

```bash
ssh <deploy-host>
cd ~/app
# In docker-compose.yml, change image: ghcr.io/...:latest → :<previous-sha>
docker compose up -d --force-recreate
```

For a one-command rollback, see [`docker-rollback-tag`](https://github.com/dpkdhingra91/docker-rollback-tag).

## License

MIT — see [LICENSE](LICENSE).
