# Reporte del constructor: deps-20261128

## Commits
- 2247a98: Tarea 1 (composer.lock)
- 39d36ea: Tarea 2 (astro 7.4.13)
- a6836e1: Tarea 3 (SecretosDeArchivo, test y CHANGELOG)

## Resultados (ver verificacion.txt)
- El primer `tarea=1 exit=1` no es un fallo de pruebas: la suite abortó antes de correr porque el contenedor tenía
  `DB_DATABASE=sistema`. Se repitió con `sistema_test` (igual que `make test`) y salió 0.
- Tarea 3: en rojo fallan 6 de 19; en verde, 19 sin fallos y 48 aserciones.
- Final: exit 0. Pest: 877 warnings, 1 risky, 65 passed (3745 aserciones). Escáneres: 0 hallazgos.
- Raíz, e2e/ y schemas/typespec: npm audit sin vulnerabilidades.
- Las 877 advertencias son `file_get_contents(/app/.env)`: archivo inexistente en el worktree (no se creó).
- Risky: `MfaCodeNotificationSeEnviaTest`, «el código no aparece en los registros del sistema», sin aserciones.
  La rama no toca ese archivo; no hay línea base de la suite para compararlo.

## Desviaciones de entorno
- `docker compose exec -T` (sin TTY).
- Override temporal en /tmp/deps-cotizador-compose, proyecto compose `deps-cotizador-tmp`:
  - imagen local `hefesto-scaffold-app:release-20261122` (PHP 8.5.13), porque Docker Hub respondió 429 al construir `php-base`;
  - sin puertos publicados (8021 y 8022 ocupados), sin worker, claves desechables, `DB_DATABASE=sistema_test`;
  - volumen propio `deps_cotizador_tmp_pgdata`, para no usar `postgres_hefesto-cotizador_data` (nombre fijo).
- `npm ci && npm run build` en la raíz para generar public/build (ignorado por git).
- Los `.env` no se leyeron ni se crearon. Un `test -e` que nombraba el archivo fue bloqueado por el hook.

## Pendiente
- Contenedores y red temporales bajados. El comando que además borraba el volumen y el directorio temporal fue
  denegado: quedan `deps_cotizador_tmp_pgdata` (solo datos de prueba) y `/tmp/deps-cotizador-compose`
  (contiene claves desechables generadas para esta corrida).
