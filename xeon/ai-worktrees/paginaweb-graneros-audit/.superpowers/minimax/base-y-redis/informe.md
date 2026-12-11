# Informe base-y-redis (2026-11-22)

## Imagen: antes (origin/develop `237a61e23ee2389a2e66d7cbbbe6b4f4c0d36acd`) / después (rama `63d8d367a2b754eaf992a4798b373b4db654e53a`)

| Dato | Antes | Después |
|---|---|---|
| FROM php-base | `dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:0b064e00fd2cc0c72546da62f02daeee709635879730d34cbde1922ea43e6b94` | `ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-2026.11@sha256:c6719b5c4c91daa99678b9a3965f2b7190a16c2d615eb52e684e536e24e2918c` |
| `frankenphp version` | `FrankenPHP v1.13.6 PHP 8.5.13 Caddy v2.11.9 h1:bhZtcRKQOq0fuLvEgCdPYvUxXyGn9kzjG4lh2332DTE=` | `FrankenPHP v1.13.6 PHP 8.5.13 Caddy v2.11.9 h1:bhZtcRKQOq0fuLvEgCdPYvUxXyGn9kzjG4lh2332DTE=` |
| `php -v` (1.ª línea) | `PHP 8.5.13 (cli) (built: Nov 19 2026 14:32:49) (ZTS)` | `PHP 8.5.13 (cli) (built: Nov 19 2026 14:32:49) (ZTS)` |
| `php artisan --version` | `Laravel Framework 13.42.0` | `Laravel Framework 13.42.0` |
| Tamaño (bytes) | `681741679` | `742916119` |
| Usuario / WORKDIR | `root` / `/app` | `root` / `/app` |
| Entrypoint / Healthcheck | `/usr/local/bin/harden-octane-maxrequests.sh` / `CMD-SHELL curl -fsS http://localhost:8000/up -o /dev/null || exit 1` | `/usr/local/bin/harden-octane-maxrequests.sh` / `CMD-SHELL curl -fsS http://localhost:8000/up -o /dev/null || exit 1` |
| Directivas de sesión (4) | `session.upload_progress.enabled=''`; `session.upload_progress.cleanup='1'`; `session.serialize_handler='php_serialize'`; `session.use_strict_mode='1'` | `session.upload_progress.enabled=''`; `session.upload_progress.cleanup='1'`; `session.serialize_handler='php_serialize'`; `session.use_strict_mode='1'` |
| Trivy HIGH/CRITICAL (total) | 1 | 0 |
| CVE-2026-116587 | presente (`github.com/go-jose/go-jose/v3 HIGH`) | ausente |
| HIGH/CRITICAL nuevos | — | ninguno |
| `/up` al arrancar | `200` | `200` |

`php -m`: diff (`diff antes.php-m.txt despues.php-m.txt`) → idéntico; no hubo módulos PHP perdidos.

## Redis

| Prueba | Resultado |
|---|---|
| Definición real, 2 reinicios | VERDE: `ok: primer arranque`, `ok: reinicio 1`, `ok: reinicio 2` y `VERDE: el redis de producción sobrevive a dos reinicios.` |
| Fixture root+chown | ROJO esperado: sí; en el reinicio 1 produjo `sh: can't create /tmp/redis.conf: Permission denied` |
| fs.protected_regular del host | `2` |
| ¿Hizo falta `rm -f`? | no |

## Pendiente / evidencia en CI

- La prueba de arranque antes/después ya corrió en verde en este host: `antes=/up 200 · despues=/up 200`. Corre **aislada del host**: el Redis va con `--network none` y la app comparte su namespace (`--network container:<redis>`), así que el puerto 8000 que fija el entrypoint y el de Redis viven solo ahí; no usa puertos del host, no detiene ningún servicio ajeno y no crea redes. `/up` se consulta desde dentro del contenedor (la imagen trae curl).
- La suite unitaria específica quedó en verde: 63 tests, 775 assertions. La verificación adicional de Redis pasó con 27 tests y 156 assertions; `NingunJobFijoEnGithubTest` emitió 2 warnings ambientales, sin fallos.
- La evidencia de tests Feature completos, `RedisProduccionE2eTest` y la ejecución en el runner de CI queda a cargo del CI del PR, según el alcance del plan.
- `red-team-fuzzer .`: 0 alto, 0 medio. `universal-pattern-detector --with-semgrep .`: 0 alto, 0 medio, 0 bajo.
