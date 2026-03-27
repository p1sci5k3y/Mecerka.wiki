# Docker Deployment

## Current deployment model

El despliegue actual es dual y automatizado:

- producción en `mecerka.me`
- demo en `demo.mecerka.me`
- misma base de código
- misma imagen publicada
- entornos diferenciados por secretos, variables y base de datos

## Key files

- `.github/workflows/deploy.yml`
- `docker-compose.prod.yml`
- `infrastructure/nginx.conf`
- `scripts/render-deploy-env.sh`
- `scripts/ensure-dual-tls.sh`
- `scripts/smoke-check-stack.sh`
- `scripts/smoke-check-public-urls.sh`

## Remote deploy behavior

El workflow de deploy hace, en orden:

1. valida secretos y variables obligatorias
2. sincroniza el checkout remoto
3. genera `prod.env` y `demo.env`
4. valida `docker compose config`
5. limpia stacks y puertos ocupados si hace falta
6. hace `pull` de imágenes
7. levanta `mecerka-prod` y `mecerka-demo`
8. asegura TLS para `mecerka.me`, `www.mecerka.me` y `demo.mecerka.me`
9. valida y recarga Nginx
10. ejecuta smoke checks locales y públicos

## Runtime config rule

La regla importante de arquitectura es esta:

- `demo.mecerka.me` debe usar `"/api"` sobre su propio host
- no debe llamar a `mecerka.me/api`

Por eso el smoke check valida explícitamente `runtime-config`.

## Local development

La ruta local sigue siendo:

```bash
docker compose up -d --build
```

Servicios locales:

- `postgres`
- `backend`
- `frontend`
- `mailpit`

## Demo dataset

El modo demo no crea una aplicación distinta. Activa:

- dataset demo
- usuarios demo
- endpoints de seed/reset demo
- Stripe dummy en frontend

Esto permite validar casos de uso reales sobre datos de prueba, que es el modelo correcto para SDD.

## Estado operativo verificado

A fecha `27/03/2026`, el despliegue dual deja verificables estos puntos:

- `mecerka.me` y `demo.mecerka.me` levantados desde la misma base de código
- `demo.mecerka.me/runtime-config` sirviendo `"/api"` en el mismo host
- credenciales demo compartidas y conocidas
- circuito cliente demo validado hasta `orders -> payments -> demo pay -> track`
- backend defendido por `122` suites y `95.84%` de cobertura de líneas antes del push
