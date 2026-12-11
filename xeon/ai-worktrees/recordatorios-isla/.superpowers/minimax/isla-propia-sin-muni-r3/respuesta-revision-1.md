# Respuesta del arquitecto a revision-1.md (Copilot cuenta 2, CAMBIOS)

Aceptados (se corrigen en este mismo slug, Tarea 3):
1. DB_ROOT_PASSWORD llega a app y worker por `env_file: ${ISLA_ENV_FILE}`. Corrección: en `docker-compose.prod.yml`, `app` y `worker` declaran en `environment:` `DB_ROOT_PASSWORD: ""` (environment pisa env_file), con comentario del porqué; `README-despliegue.md` lo explica. Test nuevo en `tests/Feature/ComposeDeIslaTest.php`: para `app` y `worker`, `environment.DB_ROOT_PASSWORD` existe y es `''`; `db` sigue recibiendo `MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:?…}`.
2. Exclusiones del candado `SinInfraestructuraMunicipalTest.php:38-44`: se quitan `public/vendor` (el directorio muni-ui ya se borró) y `package-lock.json` si el candado pasa sin ellas. Si alguna hace falta, se deja con un comentario de una línea que diga qué archivo y por qué (clase D o P), y se anota en reporte.md.
3. `imagen.yml`: `actions/checkout@v4` pasa a `actions/checkout@v7`, la misma versión que `ci.yml` (convención del repo), con `persist-credentials: false`. `runs-on` se mantiene `ubuntu-latest`, como todo el repo.

Rechazados:
- «sh -c en MigracionesNoSeAplicanSolasEnProduccionTest»: es intencional. Lo que se quitó es el shell exterior y el armado de texto con escapeshellarg; el `sh -c` interior ejecuta el fragmento del entrypoint, que es justo lo que el test prueba (Enmienda r3).
- «Falta evidencia de CI remoto»: la registra el arquitecto después del push (Solo arquitecto).
- Inmutabilidad del tag en GHCR: GHCR no ofrece etiquetas inmutables; la etiqueta es el SHA del commit y nada la reescribe salvo un rerun del mismo commit, que produce el mismo contenido. Fuera de alcance; se anota en reporte.md.
