# Plan: kit `hefesto-enlaces-shlink-supabase` al estado del Grupo A (integración)

Repo: `/home/cesar/Dev/personal/mvp/hefesto-enlaces-shlink-supabase`
Rama: `feature/grupo-a-shlink-integracion-8dic` (base `5d9c8a1`: el guard de destino TLS ya está aplicado)
Objetivo: los cinco puntos del Grupo A del plan de traspaso de MVP (`~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`).

## Datos de cliente: no

## Nota de sellado

La cadena de críticos no tiene cuota en este entorno (copilot sin cuota, deepseek sin saldo con HTTP 402 y
opus excluido por la instrucción de la sesión), así que el plan se sella con la crítica omitida y el motivo
queda escrito aquí. El plan se contrastó con el contrato del kit y con los kits ya cerrados del Grupo A.

## Diagnóstico

- `compose.yaml:1` — la receta vive en la raíz. Los kits ya cerrados la traen en `deploy/` (p. ej. `hefesto-base-datos-baserow/deploy/`): aquí hay dos fuentes de verdad (la raíz y el `compose.bootstrap.yaml:1` de la raíz) y ninguna en `deploy/`.
- `.env.example:1` — el inventario de variables está en la raíz y **trae valores**: la contraseña del Postgres (línea 4) y la clave API inicial (línea 17) llevan el marcador `GENERAR`, y el modo TLS queda en `require` (línea 15). Además `require` no verifica la identidad del servidor y `ops/tls_destino.sh:118` lo reserva al loopback o al nombre de servicio: para el Postgres **remoto** de Supabase solo cabe `verify-full` con la CA dedicada.
- `scripts/backup.py:104` — el manifiesto escribe `"piezas": {n: ... for n in []}`: el respaldo **no declara el hash de sus piezas**. El `data.tar.gz` (enlaces acortados de vecinos, visitas e IP: datos personales) queda **en claro** en el disco y el `.env` se copia aparte con los nombres sueltos.
- `scripts/restore_db.py:118` — las opciones de `pg_restore` viajan en **un solo argumento** (`'--exit-on-error --no-owner --no-acl'`): `pg_restore` no las parsea y la restauración no hace lo que dice.
- `scripts/restore_db.py:124` — `--dbname=postgres` fijo: en la base dedicada (`mvp_<slug>`) restaura en la base equivocada.
- `scripts/restore_db.py:96` — el destino ocupado lanza `SystemExit` (código 1), no el **código 5** del contrato; y no se escribe con `O_EXCL|O_NOFOLLOW` ni se audita el aborto.
- `scripts/restore_db.py:1` — no existe `scripts/restore.py`, que es el nombre que exige `docs/CONTRATO-RESPALDO.md:10`; y `scripts/check_backup.py:1` no comparte el contrato común (`scripts/respaldo_contrato.py`, como en `hefesto-actas-hedgedoc-supabase`): no exige que el manifiesto cubra exactamente los artefactos ni rechaza el payload en claro.
- `scripts/backup.py:34` y `scripts/restore_db.py:36` — el compose que se usa es el de la raíz, sin ruta explícita: no hay forma de apuntar el kit a otra receta.
- `scripts/coolify-check.sh:13` — apunta al compose de la raíz; `scripts/check-env.py:75` y `:90` leen el `.env.example` y los compose de la raíz; `scripts/health-check.sh:26` llama `docker compose ps` sin `-f`; `.github/workflows/ci.yml:23` renderiza `compose.yaml` de la raíz.
- No existe `scripts/estado-coolify.sh`: el estado de despliegue no es verificable con el token en 0600 y sin seguir redirecciones.
- No existe `catalogo.yaml`: el kit no tiene entrada en el catálogo del portal (los kits ya cerrados la tienen en la raíz: `hefesto-base-datos-baserow/catalogo.yaml`).
- No existe `.gitleaks.toml`: el escáner corre sin allowlist y el repo trae marcadores (`GENERAR`, `REEMPLAZAR`) que gitleaks marca como secretos.
- `docs/operacion.md:13` documenta `scripts/restore_db.py`; `tests/ayudante.bash:66` copia `compose.yaml` de la raíz; `tests/backup_restore.bats:98` invoca `restore_db.py`.
- La base es **externa** (PostgreSQL dedicado de Supabase): no hay servicio de base en el compose, así que el ensayo de restauración necesita un PostgreSQL real aparte.

## Patrones de diseño (Refactoring Guru)

No: la solución es un arreglo de causa —ordenar la receta única en `deploy/` y aplicar el contrato de respaldo
que ya existe en el ecosistema (`scripts/respaldo_contrato.py`, el mismo módulo de
`hefesto-actas-hedgedoc-supabase`)— y no introduce una estructura nueva que justifique un patrón.

## Tarea 1 — receta de despliegue única en `deploy/`

Mover la receta a `deploy/` (compose + inventario de variables + README) y dejar la raíz sin recetas duplicadas.

Archivos: `deploy/compose.yaml` (nuevo, desde `compose.yaml`), `deploy/compose.bootstrap.yaml` (nuevo, desde la raíz),
`deploy/.env.example` (nuevo), `deploy/README.md` (nuevo), se borran `compose.yaml`, `compose.bootstrap.yaml` y
`.env.example` de la raíz, y se actualizan `scripts/coolify-check.sh`, `scripts/check-env.py`,
`scripts/health-check.sh`, `scripts/backup.py`, `scripts/restore.py`, `tests/ayudante.bash`, `.github/workflows/ci.yml`,
`README.md`, `docs/despliegue.md`, `docs/operacion.md`.

Prueba de aceptación:
- `deploy/compose.yaml` renderiza con `docker compose --env-file <env sintético> -f deploy/compose.yaml config` y el
  contrato de Coolify se cumple (sin `ports:`, `container_name`, `privileged`, `cap_add`, `devices`, `network_mode: host`,
  binds fuera del repo ni socket de Docker en los servicios sin `profiles`).
- `deploy/.env.example` **no tiene ni una sola asignación con valor** y nombra todas las variables que el compose interpola.
- `deploy/README.md` dice el orden de instalación en Coolify, qué se respalda y cada cuánto, y cómo se restaura.
- En la raíz no queda `compose.yaml` ni `.env.example`.
- El compose apunta a la base dedicada (`DB_NAME`) y a `DB_SSLMODE=verify-full` con la CA dedicada.

Comando de verificación:
`bash scripts/coolify-check.sh deploy compose.yaml && bash tests/deploy.bats`

## Tarea 2 — contrato de respaldo y restauración (scripts `backup.py` / `check_backup.py` / `restore.py`)

Aplicar el contrato común de `docs/CONTRATO-RESPALDO.md` con el módulo `scripts/respaldo_contrato.py`
(escrituras con `O_EXCL|O_NOFOLLOW`, manifiesto que cubre exactamente los artefactos, auditoría append-only).

Archivos: `scripts/respaldo_contrato.py` (nuevo), `scripts/backup.py` (reescrito), `scripts/check_backup.py` (reescrito),
`scripts/restore.py` (nuevo, sustituye a `scripts/restore_db.py`, que se borra), `docs/CONTRATO-RESPALDO.md`,
`tests/backup_restore.bats` (reescrito).

Prueba de aceptación:
- `backup.py` produce `data.tar.gz.age` (payload cifrado con `age`), `SHA256SUMS`, `manifest.json` con las cinco claves,
  `env.vars`, `env.age` y `COMPLETED`; el manifiesto declara el sha256 de cada artefacto.
- **El payload con datos personales no queda en claro**: sin receptor `age` el respaldo se niega (código 5) y con
  receptor el `data.tar.gz` en claro no existe en el disco.
- `check_backup.py` devuelve 0 con un respaldo íntegro, 2 con el hash alterado, 2 con un manifiesto incompleto y
  **4 con el payload en claro**.
- `restore.py` sin `--confirmar CONFIRMAR_RESTAURACION` no escribe nada (código 1/3); con `--dry-run` tampoco;
  valida manifiesto y sha256 **antes** de escribir; un destino ocupado se rechaza con **código 5**; escribe con
  `O_EXCL|O_NOFOLLOW` (no sigue enlaces simbólicos y no sobrescribe); deja `restore-report.json` y una línea de
  auditoría; el aborto queda auditado.
- `restore.py` restaura en la base **dedicada** (`--dbname=$DB_NAME`), no en `postgres`, y las opciones de
  `pg_restore` van como argumentos separados.

Comando de verificación:
`bats tests/backup_restore.bats`

## Tarea 3 — ensayo real de respaldo y restauración (Docker)

Probar el ciclo de verdad: base real, respaldo real, destino vacío real, restauración real.

Archivos: `scripts/ensayo_restauracion.sh` (nuevo), `tests/ensayo_restauracion.bats` (nuevo).

Prueba de aceptación:
- La **línea base del destino vacío se lee de la IMAGEN**: se levanta el PostgreSQL 17 desde la imagen fijada por
  digest y se cuenta lo que trae (`pg_tables` en `public`), sin una lista fija escrita a mano.
- Se crea el esquema real de Shlink (imagen oficial `shlinkio/shlink:5.1.7`) y un enlace sintético; se respalda;
  se destruye el destino; se restaura sobre la base vacía; las filas vuelven.
- Un destino **ocupado** se rechaza con **código 5**.
- El ensayo no deja artefactos en el repo ni en `/tmp`, y borra sus contenedores, red, volúmenes e imágenes al terminar.
- Si no hay Docker, el ensayo se **omite** con código 77 (nunca un verde falso).

Comando de verificación:
`bash scripts/ensayo_restauracion.sh`

## Tarea 4 — secrets solo por variable de entorno o gestor

Archivos: `.gitleaks.toml` (nuevo), `tests/secretos.bats` (nuevo), `.gitignore` (ajuste si hace falta).

Prueba de aceptación:
- No hay ningún `.env`, clave privada ni certificado en el repo.
- `deploy/.env.example` no lleva valores.
- `.gitleaks.toml` declara **solo** `[allowlist]` (nunca `[[allowlists]]` junto a `[allowlist]`), es allowlist **de
  valor** y ancla los marcadores exactos (`^GENERAR$`, `^REEMPLAZAR$`), no comodines de prefijo.
- `gitleaks detect` sobre el árbol y sobre el historial no encuentra nada.

Comando de verificación:
`bats tests/secretos.bats`

## Tarea 5 — entrada en el catálogo del portal

Archivos: `catalogo.yaml` (nuevo, en la raíz del kit: es el archivo que consume el portal, como en los kits ya
cerrados), `tests/catalogo.bats` (nuevo).

Prueba de aceptación:
- `catalogo.yaml` trae `id`, `nombre`, `descripcion`, `software` (con `nombre`, `version`, `imagen` y `licencia.spdx`),
  `estado`, `url`, `receta`, `variables`, `documentacion`, `despaliegue`/`despliegue` (plataforma, estado, verificado, url)
  y `respaldo` (respaldar, verificar, restaurar, alcance, prueba, frecuencia).
- `receta`, `variables` y `documentacion` apuntan a archivos que **existen**.
- La `url` es nula mientras el despliegue no conste como desplegado.
- El alcance del respaldo dice qué **no** entra y la prueba apunta al ensayo reproducible.

Comando de verificación:
`bats tests/catalogo.bats`

## Tarea 6 — estado real de despliegue en Coolify

Archivos: `scripts/estado-coolify.sh` (nuevo), `tests/estado_coolify.bats` (nuevo), `catalogo.yaml` y
`deploy/README.md` (estado real escrito).

Prueba de aceptación:
- Consulta de **solo lectura** (GET) a la API del panel: el token se lee de un fichero **0600** y **nunca** viaja en
  los argumentos del proceso (se entrega por un fichero de configuración efímero 0600 que se borra, o por stdin en
  modo SSH).
- La URL se **parsea** (`urllib.parse`): se rechazan usuario/contraseña, caracteres de control, esquemas que no sean
  http/https y el loopback es **exacto** (`127.0.0.1`, `::1`, `localhost`; un prefijo `127.*` dejaría pasar
  `127.0.0.1.atacante.example`). Un `http://` a un host que no sea loopback solo se admite si la ruta pasa por una
  interfaz WireGuard (salto cifrado de extremo a extremo) o si la consulta va por SSH.
- En modo SSH la URL **no se interpola** en el shell remoto: se manda un script fijo y la URL viaja por stdin.
- No se siguen redirecciones: un 3xx es un fallo.
- La consulta se **ejecuta de verdad** y el estado real queda escrito en `catalogo.yaml` y `deploy/README.md`, con el
  motivo si el kit no está dado de alta.

Comando de verificación:
`bats tests/estado_coolify.bats`

## Docker permitido

Solo para la Tarea 1 (render del compose) y la Tarea 3 (ensayo real). Alcance EXACTO:

- `docker pull` de las imágenes fijadas por digest: `postgres:17-alpine@sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24`,
  `shlinkio/shlink:5.1.7@sha256:844e1f2b6455331c5b49207bad3a2455ccd65e62bb9daa09a6c57afff26bd9c8` y
  `shlinkio/shlink-web-client:4.8.1@sha256:dc8bf3565a25bd0602ff11ee352920830ce457ab58a2b2c62f2ebb23e8c8b9ee`.
  Nada más: ninguna otra imagen.
- Contenedores efímeros con nombre propio `hefesto-shlink-ensayo-*`, red propia `hefesto-shlink-ensayo`, **sin**
  `privileged`, `cap_add`, `devices`, `network_mode: host`, `pid: host`, `ipc: host`, `security_opt: unconfined` ni
  montajes de `/var/run/docker.sock`. Sin puertos publicados al host: se habla con `docker exec`.
- Binds solo dentro del directorio de ensayo (`${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-shlink-ensayos`). Nada de
  `/home/cesar/Dev`.
- Antes de empezar, el ensayo comprueba que los nombres que va a usar **no existen**; si existen, se retiran solo si
  llevan su propia etiqueta. Nunca toca un contenedor, red, volumen o imagen que sea de otro carril.
- Prohibido: `docker system prune`, `docker volume prune`, `docker image prune`, `docker compose down -v` sobre recursos
  ajenos, usar el daemon de otra persona o tocar los contenedores de los kits hermanos.
- El ensayo borra al terminar lo que creó (salvo `--conservar`) y no deja nada en `/tmp`.

## Fuera de alcance

- Push, PR, merge, tags y despliegue real.
- Tocar `main` o publicar la rama.
- Cambiar versiones o digests de las imágenes upstream.
- Conectar a un proyecto real de Supabase (no hay cuenta): la base del ensayo es local y efímera.
- Tocar el panel de Coolify o su configuración (la consulta es de solo lectura).
- Mover el compose del registro `hefesto-mvps-coolify/apps.tsv:26` (vive en otro repo): queda documentado como
  pendiente en el informe.
- Leer o imprimir valores de secretos; `.env` reales; cualquier clave del gestor.
- Agregar funcionalidades al producto (Shlink, su panel y su base no se tocan).
- `git add -A`, `git stash`, `reset`, `rebase` y commits con atribución a IA.

PLAN_LISTO
