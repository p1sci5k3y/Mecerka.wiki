# Docker Deployment

The production deployment path is based on:

- GitHub Actions workflow [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml)
- SSH deployment to the target host
- [`docker-compose.prod.yml`](../docker-compose.prod.yml)
- Nginx reverse proxy from [`infrastructure/nginx.conf`](../infrastructure/nginx.conf)

## Production services

- `postgres`
- `backend`
- `frontend`

## Deployment behavior

The remote deploy script:

- validates required environment variables before Docker Compose runs;
- writes a complete `.env` with restrictive permissions;
- derives `DATABASE_URL` for the internal Compose network;
- runs `docker compose down --remove-orphans`;
- removes legacy explicitly named containers if they still exist from older deployments;
- rebuilds and recreates the production stack safely;
- validates and reloads Nginx;
- prunes dangling images.

## Security and reliability notes

- secrets remain externalized through GitHub Actions secrets / environment;
- no secrets are hardcoded in the repository or printed in the deploy logs;
- `docker-compose.prod.yml` no longer relies on explicit `container_name`, so Compose manages container names directly;
- the deployment is safe to run repeatedly on the same host.

## Local vs production

- local development uses `docker compose up -d --build`
- production deployment is performed by the GitHub Actions SSH workflow rather than by manually copying commands from local development
