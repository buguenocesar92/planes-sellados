# Reporte healthchecks-20261127

## Tarea 1 — completada (commit local 60e4f53)

Archivo tocado: `docker-compose.yml` (+14 líneas). Commit con `git commit --only`; sin push, sin merge, sin stash.

- Servicio `web`: `mem_limit: 128m` y `healthcheck` (python + urllib contra `/healthz` en `TAILSCALE_BIND_IP`:`PORT`), según el plan.
- Servicio `smart`: `mem_limit: 64m` y `healthcheck` (mtime de `/shared/docker.json` < 90 s), según el plan.
- Resuelto con `docker compose config`: web 134217728 bytes (128 MiB), smart 67108864 (64 MiB), intervalos y start_period a 30 s, `restart` sigue en `unless-stopped`.

## Desviación del plan: comando de verificación con índice erróneo

El comando de verificación del plan lee `healthcheck.test[2]`, pero en `test` el script queda en el índice 3 (`["CMD","python","-c","<script>"]`). Con el comando literal del plan la verificación da `AssertionError` (exit 1), aunque la configuración es correcta. Lo registré en `verificacion.txt` (rojo inicial, verde literal fallido y verde corregido). Corregí solo la comprobación (índice 3), no el compose ni `plan.md`. Conviene corregir el plan para futuras ejecuciones.

## Evidencia
- Rojo antes del cambio: `KeyError: 'healthcheck'`, exit 1.
- Verde con índice 3: `OK`, exit 0.
- `docker compose config` sin errores sobre una copia temporal con `.env` vacío (el repo no tiene `.env`; no se leyeron secretos).

## No verificado
- No se levantó el stack ni se comprobó que el healthcheck de `web` pase en vivo: la VM/host de producción no se tocó (fuera de alcance).
- `TAILSCALE_BIND_IP` y `PORT` deben existir en el `.env` real del host; si faltan, el healthcheck de `web` fallará con `KeyError` del entorno.
