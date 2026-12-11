# ferias-api-graneros: healthcheck de Redis sin clave (2026-11-28)

Resultado: sin cambios y sin PR, por el alcance acotado del coordinador (tras la corrección de dev-6f).

## Hallazgos
- Solo `docker-compose.prod.yml` pone clave a Redis: `REDISCLI_AUTH=${REDIS_PASSWORD:?...}` en el entorno del
  contenedor y `requirepass` escrito en /tmp/redis.conf. El healthcheck `["CMD","redis-cli","ping"]` (línea 218)
  hereda esa variable, así que SÍ se autentica con la clave (no hace falta `-a`).
- `docker-compose.yml` (156) y `docker-compose.demo.yml` (147): Redis sin requirepass, ACL ni secret. Fuera de
  alcance; no se tocan.
- Residual (endurecimiento, no falso sano en la configuración real): `redis-cli ping` sale 0 ante NOAUTH o WRONGPASS.
  Prueba en contenedor efímero (redis:7-alpine, requirepass, --memory 512m, ya borrado):
  sonda vieja sin clave exit 0; sonda vieja con clave mala exit 0; `redis-cli ping | grep -q PONG` sin clave exit 1,
  con clave exit 0. Si la clave del cliente divergiera de la del servidor, prod quedaría healthy. Hoy ambas salen de
  la misma variable, así que no divergen.
- Propuesta opcional, no aplicada: en prod `test: ["CMD-SHELL", "redis-cli ping | grep -q PONG"]`.

## Estado
- Worktree ~/ai-worktrees/redis-noauth-ferias, rama bugfix/healthcheck-redis-noauth-20261128 desde develop (3768b7a), sin commits.
- No se corrió el flujo minimax ni el revisor, no se tocaron contenedores en ejecución.
- Nota: `docker compose config` con ambos archivos no imprimió salida útil en esta sesión (con placeholders
  REDIS_PASSWORD/APP_URL/DB_PASSWORD); la conclusión sale de leer el override de prod y de la prueba en vivo.
