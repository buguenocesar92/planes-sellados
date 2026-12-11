# Carril healthchecks-personal (2026-11-27)

Rama `feature/healthchecks-20261127` en 4 repos (worktrees en `~/ai-worktrees/hc-*`), plan sellado `healthchecks-20261127`, constructor haiku (YAML literal), revisión final de Claude (opus) APROBADO en los cuatro. Copilot sin cuota (enfriamiento) y Codex fallaba por `bwrap` (sin namespaces): ambas rondas CAMBIOS fueron fallo de herramienta, no de código.

## Resultado (todos `healthy` tras recrear solo el servicio con `up -d --no-deps`)
| Contenedor | Healthcheck | PR |
|---|---|---|
| hefesto-portal-app-mariadb, recordatorios-app-mariadb | `healthcheck.sh --connect --innodb_initialized` (probado antes en el contenedor vivo, rc 0) | hefesto-portal #36, recordatorios #34 (a develop) |
| hefesto-portal-app-redis, recordatorios-app-redis | `redis-cli ping` (sin auth: redis arranca sin contraseña) | idem |
| vigilancia-ia-mediamtx-1 | wget busybox a HLS :8888 (HTTP/1 aunque sea 404; `api`/`metrics` no están habilitados en mediamtx.yml) | vigilancia-ia #1 (a main, sin develop) |
| xeon-monitor-web-1 | python urllib a `http://$TAILSCALE_BIND_IP:$PORT/healthz` (endpoint existente) | xeon-monitor #1 (a main) |
| xeon-monitor-smart-1 | mtime de `/shared/docker.json` < 90 s | idem |

## Memoria (antes / después, MiB)
- xeon-monitor web 41 -> 43 (límite nuevo 128m), smart 15 -> 13.5 (64m). Eran sin límite.
- mariadb portal 28 -> 116, recordatorios 36 -> 109 (tras reinicio, caches de InnoDB; límite 1g previo conservado).
- redis 9.5/4.8 -> 5.5; mediamtx 20 -> 31 (límite 512m conservado).
- Desvío del encargo: NO se bajó mem_limit a 2x en mariadb/redis/mediamtx porque ya tenían límite y 2x del uso en reposo (~60 MB) mataría a InnoDB (buffer pool 128 MB). Solo se añadió límite donde no había (xeon-monitor).

## Hallazgo: dos proyectos compose de hefesto-portal
`hefesto-portal-app-redis` tenía la etiqueta `working_dir=/home/cesar/Dev/hefesto-portal` (no existe; el repo se movió a `~/Dev/personal/hefesto-portal`) mientras que mariadb ya apuntaba a la ruta nueva. Era un solo proyecto (`hefesto-portal`) con un contenedor creado antes de la mudanza. Al recrearlo la etiqueta quedó en la ruta correcta. No se movió nada.

## Notas operativas
- Recreados con `docker compose --project-directory <checkout vivo> -f <worktree>/docker-compose.yml`, para no tocar los checkouts vivos (portal y recordatorios están en ramas `plan/*` con cambios ajenos sin commitear; vigilancia-ia es de CD por timer). La etiqueta `config_files` de esos contenedores apunta al worktree; el próximo `up` desde el checkout vivo, tras mergear los PR, la corrige. Si se borran los worktrees antes, no pasa nada funcional.
- Respaldos `.bak-20261127`: no hizo falta, no se editó ningún compose vivo (el cambio está en git, rama aparte).
- xeon-monitor y vigilancia-ia no tienen `develop`: PR a `main`, sin merge. En vigilancia-ia el CD por timer fusiona/despliega main: no mergear sin César.
- Lección del plan: en `docker compose config` el `test` normalizado de CMD queda `["CMD","python","-c",<script>]` (índice 3, no 2); los chequeos usados en verificación miran el comando completo.
- La revisión de portal pidió rehacer evidencia (borrar bloques con `/tmp` y `--project-directory`, rojo con `--rojo`); se rehízo en Tarea 2.
- Sin migraciones, sin secretos tocados, sin merge ni tags.
