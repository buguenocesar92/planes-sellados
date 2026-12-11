# Plan: healthcheck de Redis que autentica y exige PONG (plataforma-graneros)

## Diagnóstico
`["CMD", "redis-cli", "ping"]` sale 0 aunque Redis conteste `NOAUTH Authentication required.`; el servicio queda
healthy sin haber autenticado. Revisado con `docker compose -f docker-compose.yml -f docker-compose.prod.yml config`
(variables placeholder), solo dos servicios tienen Redis con `requirepass` en producción y healthcheck sin PONG:
- `escaneo-archivos-graneros/docker-compose.prod.yml:74`
- `registro-accesos-graneros/docker-compose.prod.yml:77`
Ambos ya traen `REDISCLI_AUTH` en el `environment` del contenedor redis (líneas 71 / 74), así que el healthcheck
solo debe usarla (sin `-a`) y exigir PONG: `["CMD-SHELL", "redis-cli ping | grep -q PONG"]`.
No afectados (sin requirepass, sin clave): `personas`, `firma`, `mensajeria`, el compose raíz, `glitchtip-redis` y todos
los compose base de desarrollo: NO se tocan.
Tests existentes que fijan el valor viejo y deben actualizarse:
- `escaneo-archivos-graneros/tests/Unit/DespliegueTest.php:139`
- `registro-accesos-graneros/tests/Unit/DespliegueTest.php:104`
Patrón de referencia: seguridad-graneros `docker-compose.prod.yml:295` (ahí la clave es un secret; acá es env).

## Patrones de diseño (Refactoring Guru)
No. Ninguno aplica: cambio de configuración de una línea por servicio más un test de invariante.

## Tarea 1 — test bats de invariante (rojo con el código viejo)
Crear `deploy/tests/compose-redis-healthcheck.bats` (mismo estilo que `deploy/tests/compose-bind.bats`; usa `yq`
mikefarah v4, ya disponible). Recorre todos los `docker-compose*.yml` del repo (excluir vendor, node_modules, .git).
Regla: todo compose que tenga `services.redis.command` conteniendo `requirepass` debe tener
`services.redis.healthcheck.test` tal que:
- el primer elemento sea `CMD-SHELL` y el segundo contenga `redis-cli` y `grep -q PONG`;
- el segundo elemento NO contenga ` -a ` ni `--pass` (la clave nunca va en la línea de comandos);
- el contenedor redis tenga `REDISCLI_AUTH` en `environment` (lista de `K=V`) o `secrets`/`/run/secrets/` referenciado
  en el propio healthcheck (cubre ambos patrones).
Además un test que compruebe que el recorrido encontró al menos 2 compose con requirepass (para que no pase en vacío).
Casos: `@test "healthcheck de redis con clave autentica y exige PONG"` y `@test "el recorrido encuentra los redis con requirepass"`.
Verificación: `bats deploy/tests/compose-redis-healthcheck.bats` debe FALLAR antes de la tarea 2 (`--rojo`) y pasar después.

## Tarea 2 — corregir los dos compose y sus tests Pest
- En ambos `docker-compose.prod.yml` reemplazar `test: ["CMD", "redis-cli", "ping"]` por
  `test: ["CMD-SHELL", "redis-cli ping | grep -q PONG"]` y ajustar el comentario superior con una frase: sin PONG el
  `NOAUTH` salía con código 0.
- En ambos `DespliegueTest.php` cambiar `->toBe(['CMD', 'redis-cli', 'ping'])` por
  `->toBe(['CMD-SHELL', 'redis-cli ping | grep -q PONG'])`.
Verificación: `bats deploy/tests/compose-redis-healthcheck.bats deploy/tests/compose-bind.bats` en verde. (Pest no se
corre: el worktree no tiene vendor; se anota en el informe.)

## Fuera de alcance
Compose base de desarrollo, personas/firma/mensajeria/glitchtip, CI (`.github/workflows/ci.yml`), composer.lock (PR #129),
contenedores en ejecución, cualquier otro archivo.

PLAN_LISTO
