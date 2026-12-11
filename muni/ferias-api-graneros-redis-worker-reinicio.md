# ferias-api-graneros: Redis y worker de colas sobreviven a un reinicio (2026-11-16/17)

Cerrado y en producción. Verificado el 17-11-2026 contra GitHub y el servidor (solo lectura).

## Qué se hizo y por qué

**PR #82** (hotfix a `main`), dos arreglos:

1. Redis: se borra `/tmp/redis.conf` antes de escribirlo. Causa: el comando lo escribía como root y lo entregaba a `redis`; en el reinicio del mismo contenedor `/tmp` sticky y `fs.protected_regular` impedían reescribirlo (bucle de reinicios y 502 tras el reinicio del servidor del 16-nov).
2. Worker de colas: mientras Redis estuvo caído, supervisord agotó los 3 reintentos por omisión y dejó `laravel-worker` en FATAL; no se recuperaba al volver Redis. Se sube `startretries` para que siga reintentando.

Tests nuevos: el de reinicio de Redis (lo reinicia dos veces, rojo sin el arreglo) y `tests/despliegue/worker-se-recupera.sh`.

## Evidencia verificada hoy

| Qué | Resultado |
|---|---|
| PR #82 | MERGED a `main` el 16-11 10:23 UTC, merge `c6e1dc2`; CI verde (Pint + Pest, gitleaks, Trivy, Playwright) |
| Despliegue | run 44009467216 («Despliegue», `workflow_dispatch`, 17-11 03:20 UTC) sobre `c6e1dc2`: éxito en «Construir, comprobar y publicar la imagen» e «Instalar en el servidor de despliegue» |
| Servidor (isla `app-ferias`) | `frankenphp` y `worker` corren `ferias-api-graneros:c6e1dc28…` (healthy); Redis 7.4.12 healthy, 0 reinicios, con `rm -f /tmp/redis.conf` en su comando |

## Cómo se comprobó

`gh pr view` y `gh run view` para PR y despliegue; `docker ps` / `docker inspect` de solo lectura en la isla.

## No verificado por mí hoy

- La prueba de reiniciar Redis dos veces en producción (reportada por la sesión del despliegue): no la repetí para no tocar producción.

## Pendientes y riesgos

- Un cambio solo de secretos no recrea los contenedores (ver nota operativa de ferias): requiere reiniciar app y worker.
- Si un Redis queda en `Restarting` con `can't create /tmp/redis.conf`: `docker compose up -d --no-deps --force-recreate redis` (con `--env-file .env.host` y `APP_IMAGE` del contenedor en ejecución).
