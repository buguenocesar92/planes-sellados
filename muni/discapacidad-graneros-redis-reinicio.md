# discapacidad-graneros: Redis sobrevive al reinicio de su contenedor (2026-11-16/17)

Cerrado y en producción. Verificado el 17-11-2026 contra GitHub y el servidor (solo lectura).

## Qué se hizo y por qué

- **PR #118** (hotfix a `main`): el comando del servicio `redis` borra `/tmp/redis.conf` antes de escribirlo.
- **PR #119**: el test de reinicio de Redis (bats) corre en el CI (job «Redis sobrevive reinicios (bats)») y es requisito para construir la imagen y desplegar.

Causa: el comando escribía `/tmp/redis.conf` como root y lo entregaba a `redis`. Al reiniciar el mismo contenedor el archivo ya existía, era de `redis`, y `/tmp` es sticky: con `fs.protected_regular` el kernel le niega a root reescribirlo. Resultado el 16-nov: Redis en bucle de reinicios y la aplicación en 502 tras el reinicio del servidor.

## Evidencia verificada hoy

| Qué | Resultado |
|---|---|
| PR #118 | MERGED a `main` el 16-11 10:17 UTC, merge `850b751`; CI verde (pruebas, gitleaks, Trivy, Playwright) |
| PR #119 | MERGED a `main` el 16-11 12:35 UTC, merge `0b8ef5a`; incluye el job bats en verde |
| Runs de `main` | #118 → run 43847580503 y #119 → run 43868025202: todos los jobs en éxito, incluidos «Build & Push» y «Deploy to VPS» |
| Despliegue que dejó la versión final | run 44012925787 (`workflow_dispatch`, 17-11 03:49 UTC) sobre `0b8ef5a`: todos los jobs en éxito, con el job bats |
| Servidor (isla `app-inclusion`) | los contenedores `frankenphp`, `worker` y `reverb` corren `discapacidad-graneros:sha-0b8ef5a` (healthy); `redis:7-alpine` healthy, con `rm -f /tmp/redis.conf` en su comando |

## Cómo se comprobó

CI y runs consultados con `gh`; imagen y comando de Redis con `docker ps` / `docker inspect` de solo lectura en la isla. El test de regresión levanta el Redis de producción tal como lo define el compose y lo reinicia; según el PR, falla sin el arreglo y pasa con él.

## No verificado por mí hoy

- La prueba de reiniciar Redis en producción (reportada por la sesión que hizo el despliegue): no la repetí para no tocar producción. Hoy el contenedor lleva ~22 h arriba, sano.

## Pendientes y riesgos

- Otros sistemas con el mismo patrón de comando deben tener el arreglo y el test: ver los informes de ferias-api, seguridad y atencionvecino del mismo día.
- PR #120 del mismo repo (piloto de base parchada) sigue abierto y con un job en rojo a propósito; es otro tema (ver `base-parchada-migraciones-20261117.md`).
