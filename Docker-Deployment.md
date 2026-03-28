# Despliegue Docker

## Modelo actual de despliegue

El despliegue actual es dual y automatizado:

- producción en `mecerka.me`
- demo en `demo.mecerka.me`
- misma base de código
- mismas imágenes
- entornos diferenciados por secretos, variables y base de datos

## Archivos clave

- `.github/workflows/deploy.yml`
- `docker-compose.prod.yml`
- `infrastructure/nginx.conf`
- `scripts/render-deploy-env.sh`
- `scripts/ensure-dual-tls.sh`
- `scripts/smoke-check-stack.sh`
- `scripts/smoke-check-public-urls.sh`

## Comportamiento del despliegue remoto

El workflow de deploy:

1. valida secretos y variables
2. sincroniza checkout remoto
3. genera `prod.env` y `demo.env`
4. valida `docker compose config`
5. limpia stacks y puertos ocupados si hace falta
6. hace `pull` de imágenes
7. levanta `mecerka-prod` y `mecerka-demo`
8. asegura TLS
9. valida y recarga Nginx
10. ejecuta smoke checks locales y públicos

## Regla de runtime config

- `demo.mecerka.me` debe usar `"/api"` sobre su propio host
- no debe llamar a `mecerka.me/api`

## Modelo SMTP

El despliegue soporta dos modelos:

- SMTP por entorno con secretos
- SMTP editable desde panel admin con persistencia en base de datos

## Estado operativo verificado

A fecha `28/03/2026`:

- `mecerka.me` y `demo.mecerka.me` responden `200`
- `demo.mecerka.me/runtime-config` sirve `"/api"`
- login multirol funciona en demo
- el panel admin expone configuración SMTP efectiva
