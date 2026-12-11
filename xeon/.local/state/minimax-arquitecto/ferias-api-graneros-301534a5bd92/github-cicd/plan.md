# Plan: la API pasa al patrón GitHub + GHCR + runner de las demás islas

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. Reglas: TDD donde haya
lógica (bats para scripts), commit por tarea `git commit --only -- <rutas>`, español Conventional Commits, sin
Co-Authored-By, sin push, sin tocar `.claude/`. Verificación con
`2>&1 | tee -a .superpowers/minimax/github-cicd/verificacion.txt`: `make test`, PHPStan en el contenedor,
`PATH=/usr/local/bin:/usr/bin:/bin bats tests/bats`, `bash -n deploy/*.sh docker/*.sh`, y
`docker compose -f docker-compose.yml -f docker-compose.prod.yml config -q` con un `.env.host` de ejemplo
(`APP_IMAGE=ghcr.io/muni-graneros/ferias-api-graneros:test`, `FIREBASE_SA_HOST_PATH=/dev/null`).

## Contexto
`README-despliegue.md:316-328` ya dice qué hacer cuando el repo esté en GitHub. `.github/workflows/desplegar.yml`
(del scaffold) construye la imagen en el CI, la publica en GHCR y la instala con un runner `self-hosted, despliegue`
dentro del servidor, en `vars.RUTA_DESPLIEGUE`, con `.env.host`. `docker-compose.prod.yml` ya usa `APP_IMAGE`, el
puerto `127.0.0.1:8140` y el secreto `firebase_sa`.

## Tarea 1 — Retirar el camino rsync
Borrar `deploy/compose.isla.yml`, `deploy/desplegar-isla.sh` y sus tests bats (`tests/bats/desplegar-isla.bats` y
cualquier otro que solo pruebe esos archivos), y los pasos del CI que los validan (`.github/workflows/ci.yml`: dejar
la validación `compose config` y `caddy validate` sin el override de la isla).

## Tarea 2 — Preparar la isla para el runner
Antes de escribir nada, leer cómo lo hace otra isla municipal que ya despliega con runner (por ejemplo
`/home/cesar/Dev/muni/licencias-graneros/README-despliegue.md` y `/home/cesar/Dev/muni/rrhh-graneros/README-despliegue.md`:
usuario, Docker rootless, clon del repo privado, `.env.host`, servicio del runner) y seguir ESE patrón, adaptado a
`app-ferias` (uid 1013, `/srv/app-ferias`, Docker rootless, socket `unix:///run/user/1013/docker.sock`).
`deploy/isla-ferias-api.sh` (se conserva) agrega una opción `--runner` que:
- descarga el runner de GitHub Actions en una versión FIJA con su sha256 verificado (no `latest`);
- lo registra con `--url https://github.com/muni-graneros/ferias-api-graneros --labels despliegue --name ferias-api-isla --unattended`,
  leyendo el testigo de registro desde **stdin** (nunca por argumento ni variable visible en `ps`);
- lo instala como servicio del usuario `app-ferias` con `DOCKER_HOST` apuntando al socket rootless;
- deja el clon del repo en `/srv/app-ferias/app` y mueve el `.env` existente de la isla a `/srv/app-ferias/app/.env.host`
  (0600) si todavía no existe; nunca lo sobrescribe.
Parametrizable por variables con defaults reales (`HOME_ISLA`, etc., como ya hace el script) para los tests.
Tests bats nuevos con stubs (`curl`, `sha256sum`, `tar`, `sudo`, `systemctl`, `git`): el testigo nunca aparece en la
salida ni en los argumentos de los stubs (los stubs registran sus argumentos en un archivo y el test lo revisa); un
sha256 que no calza aborta; la segunda corrida es idempotente; `.env.host` existente no se toca.

## Tarea 3 — README
`README-despliegue.md`, sección de la isla: reemplazar el camino rsync por el del runner (pasos en orden: credencial
de Firebase, `isla-ferias-api.sh`, `isla-ferias-api.sh --runner` con el testigo por stdin, variables en GitHub
`RUTA_DESPLIEGUE=/srv/app-ferias/app` y `URL_SALUD=https://api-ferias.municipalidadgraneros.cl/up`, secreto
`COMPOSER_GH_TOKEN`, Caddy, DNS). Borrar «El día que el repositorio esté en GitHub» (ya pasó). Nada de `/tmp`.

## Fuera de alcance
Crear el repo, registrar el runner real, tocar el VPS (lo hace el arquitecto con César).

PLAN_LISTO
