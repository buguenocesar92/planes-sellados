# Reporte r4 — isla-propia-sin-muni-r4

Tarea 3 hecha y commiteada: `d77718c` «fix(despliegue): la app no recibe la clave root de MariaDB, candado que cubre package-lock y checkout fijado por commit». Las Tareas 1 (`aa37b38`) y 2 (`8a94c75`) no se tocaron ni se re-verificaron.

- Rojo: los cinco casos nuevos salen FAILED en `rojo.txt` (`rojo=1`, exit 1).
- Cambios (los tres puntos de la Tarea 3): `docker-compose.prod.yml` suma `- DB_ROOT_PASSWORD=` (vacía) al final del `environment` de `app` y de `worker`, con un comentario encima que dice que pisa la del `env_file`; `README-despliegue.md` agrega la línea de la clave root después de la última fila de la tabla; `SinInfraestructuraMunicipalTest.php` saca `package-lock.json` y `public/vendor` de las exclusiones por ruta y agrega el caso que cubre el lock de npm; `imagen.yml` clava el checkout al commit y le quita `persist-credentials`.
- Verde: pint (exit 0), pest de los 14 archivos de la lista del plan (exit 0), `actionlint` (exit 0), los dos `grep` de `- DB_ROOT_PASSWORD=` (exit 0).

## Lo que hay que saber

- `public/vendor` era redundante: la exclusión por nombre (`vendor`) ya cubría ese directorio y `public/vendor` no existe ni en disco ni en git. Por eso la entrada por ruta se quitó sin perder cobertura.
- El job de `imagen.yml` se llama `construir` (nombre real, confirmado en el archivo).
- El pin v7 de `actions/checkout` (`3d3c42e5aac5ba805825da76410c181273ba90b1`) **no está validado hasta la primera ejecución de `Imagen` en `main`**: hasta ese momento nadie corrió el workflow con ese SHA. Si falla por el checkout, no se despliega: corresponde una rN que fije `actions/checkout` a un SHA conocido de v4.

## Desviación: el 4b tal cual no puede salir 0 en este worktree

- El 4b literal del plan exige que los cinco casos aparezcan con `✓`. En este worktree no hay archivo de entorno, y la política del entorno bloquea escribirlo (`cp … .env` → deny). Sin ese archivo, `phpdotenv` avisa al leerlo en cada arranque de Laravel y PHPUnit marca con `!` (warning) todo test que arranca la app: 103 de 109. Es la misma condición que ya aceptó el reporte de la r3 («vienen de `.env` ausente en el worktree… previstos en la enmienda r2»).
- Evidencia registrada, en orden y con el mismo comando del plan: 4b literal → exit 1 (los cinco casos con `!`, ninguno FAILED); 4b-bis (los mismos 14 archivos) → exit 0: pest sale 0, cero `FAILED`, y los cinco casos aparecen con el aviso del `.env` ausente como único evento.
- En GitHub los cinco saldrán con `✓`: el CI hace `cp .env.example .env` antes de la suite (`.github/workflows/ci.yml`), que es el archivo de ejemplos versionado, sin secretos. La evidencia remota queda para el arquitecto.
- El primer intento de 4b salió 2: se transcribió mal un nombre de archivo (`GeneradorRenombaIdentidadDockerTest.php` en vez de `GeneradorRenombraIdentidadDockerTest.php`). El plan se reejecutó literal, extraído del propio `plan.md`.

## Archivos tocados en esta tarea

- `docker-compose.prod.yml:64,107`: la clave root vacía en `app` y en `worker` (antes el `env_file` se la llevaba a los dos).
- `README-despliegue.md:69`: la línea que dice que solo `db` recibe la clave root.
- `.github/workflows/imagen.yml:34-40`: el checkout clavado al commit y sin credenciales persistidas.
- `tests/Guardrails/SinInfraestructuraMunicipalTest.php:39,41,97`: salen `package-lock.json` y `public/vendor` de las exclusiones; el candado ahora cubre `package-lock.json`.
- `tests/Feature/ComposeDeIslaTest.php:125,144` y `tests/Feature/WorkflowDeDespliegueTest.php:160,168`: los cinco casos nuevos.
- Ninguna coincidencia municipal nueva. Las de la Tarea 1 siguen como en el reporte de su propio slug.

## Notas

- Nada de docker, push, PR, red ni instalaciones. Lo que es del arquitecto (la comprobación de `gh api` del SHA y de la etiqueta `v7` antes del push, y la CI del PR) no se tocó.
- La suite dejó un archivo `sistema_test` (SQLite) sin versionar en la raíz del worktree; se borró para que el árbol quedara limpio. No lo produce el repo: aparece al correr la suite en local sin base de datos.
- `verificacion.txt` solo se anexó con `verificar.sh`.
