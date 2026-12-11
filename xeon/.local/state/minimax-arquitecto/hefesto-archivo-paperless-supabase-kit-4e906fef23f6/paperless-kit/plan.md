# Plan: cierre de integración del kit `hefesto-archivo-paperless-supabase` (Grupo A)

Repo: `/home/cesar/ai-worktrees/hefesto-archivo-paperless-supabase-kit` (worktree del repo
`/home/cesar/Dev/personal/mvp/hefesto-archivo-paperless-supabase`), rama
`feature/integracion-kit-8dic` desde `origin/develop` (0625372, que ya trae un intento previo de
integración: `deploy/` con un compose wrapper, `catalogo.yaml` de 8 líneas, `restore.py` de 28
líneas y `docs/` sin estado de despliegue).

Objetivo: que el kit quede en el estado verificable que pide el plan de traspaso de MVP
(Grupo A): una receta de despliegue única en `deploy/`, un contrato de respaldo y restauración
**probado de verdad** (restaurando sobre un destino que tiene la línea base de la imagen, no
"vacío"), secretos solo por variable de entorno, entrada en el catálogo y estado real de
despliegue en Coolify (o la razón por la que no está).

## Diagnóstico (archivo:línea)

- `scripts/restore_db.py:52-56` — el destino se valida con
  `SELECT count(*) FROM pg_tables WHERE schemaname='public'` y se aborta si no es `0`. Es el bug
  conocido: Docker repuebla el volumen vacío con el contenido de la imagen y Paperless-ngx crea su
  esquema en el primer arranque (75 tablas y 73 secuencias en 3.3.1, medido contra la imagen real
  `paperlessngx/paperless-ngx:3.3.1@sha256:cb91bfb4…`). Contra una instancia real el chequeo
  aborta siempre.
- `scripts/restore_files.py:52-58` — mismo problema en los volúmenes: `find <destino> -mindepth 1
  -maxdepth 1` debe salir vacío, pero la imagen ya trae `data/log` y el broker escribe su
  `dump.rdb`.
- `scripts/restore.py:1-28` — el orquestador solo delega en `restore_db.py` y `restore_files.py`;
  no valida el `.env` del destino, no escribe un informe conjunto y no distingue qué parte falló.
- `deploy/compose.yaml:1-2` — es un `include: ../compose.yaml`. Coolify importa el compose con su
  propio parser: un compose que solo incluye otro no es una receta importable. La receta única
  tiene que ser un compose completo y autónomo en `deploy/`.
- `compose.yaml:44` — `PAPERLESS_DB_OPTIONS` con `sslrootcert=/run/supabase/ca.crt` y
  `compose.yaml:8-9,26` — binds a `./certs` y `./ops`: si el compose pasa a `deploy/`, esos binds
  tienen que moverse con él o volverse rutas `..` (que `scripts/coolify-check.sh:118-124` rechaza).
- `catalogo.yaml:1-8` — la entrada no tiene software, licencia, variables, respaldo ni estado de
  despliegue; el portal la consume así (ver `hefesto-boveda-vaultwarden-sqlite/catalogo.yaml` y
  `hefesto-comunidad-discourse/catalogo.yaml`).
- `scripts/backup.py:57-62` — `docker compose` sin `-f`: usa el compose de la raíz. Si la receta
  pasa a `deploy/`, los tres scripts tienen que apuntar al compose canónico.
- `scripts/configure.py:9` — escribe el `.env` en la raíz; con el compose en `deploy/` el `.env`
  tiene que estar en `deploy/.env` (0600, fuera del repositorio) para que Compose lo lea.
- No hay `scripts/estado-coolify.sh`: el estado de despliegue no es verificable.
- No hay ensayo de restauración: el ciclo nunca se ha corrido contra una instancia real.

## Patrones de diseño (Refactoring Guru)

No. La solución no amerita un patrón de diseño: no hay refactorización de clases ni de módulos,
sino el cierre de un kit de despliegue (receta única, contrato de respaldo validado contra la
línea base de la imagen, entrada de catálogo y verificación del despliegue). El bug que se corrige
—validar el destino contra lo que la imagen trae de fábrica en vez de contra "está vacío"— es un
criterio de validación, no un patrón: `restore_db.py` y `restore_files.py` mantienen su forma y lo
que cambia es la comprobación que hacen. Un arreglo de causa no es un patrón.

## Docker permitido

Alcance EXACTO, nada más:

- Imágenes, fijadas por digest, las mismas que el compose del kit:
  `postgres:17-alpine@sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24`,
  `valkey/valkey:9-alpine@sha256:48332870af354a799964c0012ae1194a0bf2bf894eb508f945810596dc2d8d11`,
  `paperlessngx/paperless-ngx:3.3.1@sha256:cb91bfb468e63025a9d10c01b54c33665113668eee61b490db96de19b860b9c4`.
- Redes efímeras con subred explícita (el host tiene agotados los pools por defecto): se eligen
  subredes libres de `10.253.60.0/24` a `10.253.89.0/24`.
- Volúmenes Docker efímeros con prefijo `hefesto-linea-base-$$` y `hefesto-archivo-ensayo-*`, que
  se borran al terminar.
- Nunca se publica un puerto en el host (solo `expose`), nunca `privileged`, nunca `docker.sock`,
  nunca se toca el host de Coolify ni un Supabase real.
- Todos los datos del ensayo son sintéticos y el directorio de trabajo vive fuera del repositorio
  y fuera de `/tmp`.

## Tarea 1 — Línea base de la imagen: validar el destino contra lo que trae de fábrica

Archivos: `scripts/linea_base.py` (nuevo), `scripts/linea_base.json` (nuevo, generado),
`scripts/generar_linea_base.sh` (nuevo), `scripts/restore_db.py`, `scripts/restore_files.py`,
`tests/ayudante.bash`, `tests/stubs/docker`, `tests/backup_restore.bats`.

- `scripts/linea_base.py` describe la línea base: las tablas y secuencias que crean las
  migraciones de Paperless-ngx 3.3.1 y las entradas de nivel 1 que traen los volúmenes
  (`data` → `log`; `media`, `consume`, `export` → vacíos; `broker` → `dump.rdb`). Comprueba que la
  línea base corresponde a la imagen que declara el compose.
- `scripts/generar_linea_base.sh` la genera de verdad: levanta Postgres + Valkey + Paperless-ngx
  con las imágenes del compose, espera a las migraciones y al primer arranque, y escribe el JSON.
- `restore_db.py` deja de exigir "0 tablas": lista los objetos del esquema `public` del destino
  (`relkind` `r`, `p`, `S`), rechaza solo los que NO están en la línea base (código 5), tira los
  objetos de fábrica que queden (para que `pg_restore` los pueda recrear) y restaura en una
  transacción.
- `restore_files.py` deja de exigir "volumen vacío": compara las entradas de nivel 1 de cada
  volumen con la línea base y rechaza solo lo que no es de fábrica (código 5).

Tests de aceptación (bats, `tests/backup_restore.bats`):

1. `restore_db` acepta un destino con la línea base de la imagen (el caso que hoy aborta).
2. `restore_db` acepta un destino vacío de verdad (0 tablas).
3. `restore_db` aborta con código 5 si el destino tiene una tabla que no es de fábrica.
4. `restore_db` aborta con código 5 si el destino tiene una secuencia que no es de fábrica.
5. `restore_db` aborta si la línea base no corresponde a la imagen del compose.
6. `restore_files` acepta un destino con `data/log` (línea base) y `broker/dump.rdb`.
7. `restore_files` aborta con código 5 si `media` tiene un archivo que no es de fábrica.
8. `restore_files` aborta con código 5 si `broker` tiene un archivo que no es de fábrica.

Comando de verificación: `bats tests/`.

## Tarea 2 — `restore.py` orquestador con informe y comprobación del entorno

Archivos: `scripts/restore.py`, `tests/backup_restore.bats`.

- `restore.py` valida el respaldo (`check_backup`), exige `--confirmar CONFIRMAR_RESTAURACION`,
  comprueba que el `.env` del destino es el esperado (`HEFESTO_ENV_ESPERADO`, comparación byte a
  byte; sin esa variable no se puede exigir nada) y orquesta base y archivos.
- Escribe `restore-report.json` con el resultado de cada parte y deja la auditoría en
  `logs/restore.log`.
- Propaga el código de salida de la parte que falló.

Tests de aceptación:

9. `restore.py` en `--dry-run` no escribe nada (ni informe ni auditoría).
10. `restore.py` sin `--confirmar` devuelve 3 y no escribe nada.
11. `restore.py` con `--confirmar` deja informe y auditoría.
12. `restore.py` aborta con 5 si el `.env` del destino no es el esperado.
13. `restore.py` devuelve el código de la parte que falló (5 si el destino tiene datos).

Comando de verificación: `bats tests/`.

## Tarea 3 — `deploy/` como receta de despliegue única

Archivos: `deploy/compose.yaml` (nuevo, compose canónico completo), `deploy/.env.example` (nuevo),
`deploy/README.md` (nuevo), `deploy/compose.bootstrap.yaml`, `deploy/certs/README.md`,
`deploy/ops/preflight.sh`, `deploy/ops/preflight.sql`, `scripts/backup.py`,
`scripts/restore_db.py`, `scripts/restore_files.py`, `scripts/configure.py`,
`scripts/coolify-check.sh`, `scripts/generar_linea_base.sh`, `.github/workflows/ci.yml`,
`.gitignore`, `docs/COOLIFY.md`, `README.md`. Se borran `compose.yaml`, `compose.bootstrap.yaml`,
`certs/` y `ops/` de la raíz.

- El compose canónico pasa a `deploy/compose.yaml` y es autónomo (nada de `include:`): Coolify lo
  importa y encuentra los servicios. Los binds `./certs` y `./ops` se quedan dentro de `deploy/`.
- `deploy/.env.example` lleva los NOMBRES de variable y valores por omisión no sensibles; ningún
  secreto. `scripts/configure.py` genera `deploy/.env` en 0600.
- `deploy/README.md` documenta el orden de instalación (Supabase → variables → bootstrap privado →
  dominio → respaldo), qué se respalda y cada cuánto.
- Los tres scripts de respaldo/restoración usan `-f deploy/compose.yaml`.
- `scripts/coolify-check.sh` valida `deploy/compose.yaml`.
- La CI valida el compose de `deploy/`.

Tests de aceptación:

14. `docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet` no falla.
15. `bash scripts/coolify-check.sh` dice OK.
16. `deploy/.env.example` no contiene ningún valor de secreto (gitleaks limpio).
17. No queda ningún compose en la raíz del repo.

Comando de verificación:
`docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet && bash scripts/coolify-check.sh && bats tests/`.

## Tarea 4 — Entrada completa en el catálogo del portal

Archivo: `catalogo.yaml`.

- `id`, `nombre`, `descripcion`, `software` (nombre, versión, imagen con digest, fuente, licencia
  GPL-3.0 con el texto de la licencia y la nota de la Ley 17.336), `base_de_datos`, `estado`, `url`,
  `receta`, `variables`, `documentacion`, `despliegue` (plataforma, estado, verificado, url),
  `respaldo` (respaldar, verificar, restaurar, prueba, frecuencia) y `secretos`.
- El formato es el de las entradas que ya consume el portal
  (`hefesto-boveda-vaultwarden-sqlite/catalogo.yaml`).

Tests de aceptación:

18. `catalogo.yaml` es YAML válido y tiene las claves `id`, `nombre`, `software`, `receta`,
    `variables`, `documentacion`, `despliegue`, `respaldo` y `secretos`.
19. Los ficheros que declara (receta, variables, documentación) existen.
20. `software.licencia.spdx` está declarado y el texto de la licencia está en el repo.

Comando de verificación: `python3 -c "import yaml,sys; d=yaml.safe_load(open('catalogo.yaml')); ..."`.

## Tarea 5 — Estado real de despliegue en Coolify

Archivos: `scripts/estado-coolify.sh` (nuevo), `catalogo.yaml`, `docs/COOLIFY.md`, `deploy/README.md`.

- `scripts/estado-coolify.sh` consulta la API del panel en SOLO LECTURA, con el token leído del
  gestor del host por variable de entorno (`COOLIFY_TOKEN_FILE`) y entregado a `curl` con un
  archivo de configuración efímero en un directorio 0700. El token nunca se imprime, ni se
  versiona, ni viaja en la línea de comandos.
- Regla de transporte: `https://` en cualquier host; `http://` solo en loopback (el extremo local
  de un túnel SSH). El panel de Hefesto hoy no habla TLS, así que la consulta se hace desde el
  propio host del panel, con el token pasado por la entrada estándar del túnel SSH: el token no
  sale de la máquina.
- Salidas: 0 si la API respondió, 3 si el kit no está dado de alta, 2 si la URL se rechaza, 1 si
  hay error de uso o de conexión.

Tests de aceptación:

21. `bash scripts/estado-coolify.sh` con una URL `http://` que no sea loopback sale con 2 y no
    envía el token.
22. Con la URL real la consulta responde y el resultado queda escrito en `catalogo.yaml`
    (`despliegue.estado` y `despliegue.verificado`) con la fecha y el motivo.

Comando de verificación: `bash scripts/estado-coolify.sh; echo "rc=$?"`.

## Tarea 6 — Ensayo real del ciclo de respaldo y restauración

Archivo: `scripts/ensayo_restauracion.sh` (nuevo).

- Levanta DOS instancias reales (origen y destino) con proyectos, volúmenes y redes distintos, y
  un Postgres propio por instancia (el de producción es un Supabase externo).
- El destino arranca con la aplicación puesta: su base tiene la línea base y sus volúmenes
  tienen el contenido de la imagen. Ese es el caso que hoy aborta.
- Datos sintéticos: una etiqueta y un documento de prueba, y un archivo en `media`.
- Ciclo: respaldo → `check_backup` → comprobación de que un destino con datos ajenos se rechaza
  con 5 → restauración sobre el destino con línea base → arranque del servicio restaurado →
  comprobación de que el contenido vuelve y de que el servicio responde.

Comando de verificación: `bash scripts/ensayo_restauracion.sh`.

## Tarea 7 — Cierre

- Suite completa en verde: `bats tests/`.
- Escáneres: `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` y
  `gitleaks detect --source . --no-banner --redact` (los tres en 0).
- `python3 -m py_compile scripts/*.py`, `shellcheck` y `bash -n` sobre los scripts.
- Revisión del arquitecto: `ARQUITECTO_CADENA=minimax bash claude-arquitecto.sh revisar paperless-kit`.

## Fuera de alcance

- Publicar: nada de `push`, PR ni merge (los hace el coordinador).
- Cambiar la marca, la paleta o el nombre comercial del kit.
- Tocar el Coolify de producción: no se da de alta la aplicación, no se toca el panel ni el VPS.
- Conectar un Supabase real, una CA real o documentos reales.
- Migrar el kit al scaffold de Hefesto (es código externo del Grupo A, no Grupo B).
- Tocar `hefesto-archivo-paperless-supabase` en otros worktrees ni la rama `coolify` (el
  coordinador decide si se vuelve a cortar desde `develop` con el compose en `deploy/`).

## Nota sobre la crítica del plan

`claude-arquitecto.sh planificar paperless-kit` se ejecutó con `ARQUITECTO_CADENA=minimax` y no
terminó dentro del tiempo (el proveedor devolvió el control sin plan tras 9 minutos), así que el
plan se escribió a mano y se sella con `ARQ_CRITICA_PLAN=0`. El porqué queda aquí, como pide la
skill: no hay otra casa con cuota disponible en esta sesión.

PLAN_LISTO
