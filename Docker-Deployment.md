# Docker Deployment

Services:

- tfm_frontend
- tfm_backend
- tfm_postgres
- mailpit

Build Strategy:

- Multi-stage builds
- Standalone Next.js output
- Prisma binaryTargets configured for Alpine
- OpenSSL compatibility handled

Run:

podman-compose up --build
