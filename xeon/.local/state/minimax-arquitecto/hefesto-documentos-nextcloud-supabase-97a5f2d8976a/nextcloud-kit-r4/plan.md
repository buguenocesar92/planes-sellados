# Plan r4 — cierre de la integración del kit `hefesto-documentos-nextcloud-supabase` (Grupo A)

Repo: `/home/cesar/Dev/personal/mvp/hefesto-documentos-nextcloud-supabase`, rama `feature/integracion-kit-20261208`
(20 commits sobre `origin/develop`, behind 0, medido 2026-12-10). **Base de r4: `bfc423d`** (HEAD al escribir el plan). Plan anterior: `nextcloud-kit-r3` (sellado, revisado).
Objetivo: cerrar los cuatro pendientes de `nextcloud-kit-r3/revision-2.md` (Claude Opus, VEREDICTO: CAMBIOS) con evidencia
nueva y completa en `nextcloud-kit-r4/verificacion.txt`, y dejar `scripts/restore.py` limpio en ruff. No se rehace el
trabajo de fondo de r3: la revisión 2 lo dio por bueno («Lo de fondo está bien»).

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10) en el working tree, limpio salvo `.superpowers/` sin rastrear:

- `git log -1 bfc423d` → `docs(contrato): los volumenes se archivan sin enlaces simbolicos`, 2026-12-10 11:14, solo
  `docs/CONTRATO-RESPALDO.md` (+48). El mismo commit, con el mismo mensaje, está en más de 10 kits de Hefesto
  (`cierre-hefesto-correo-mailu` 23ff68f, `cierre-hefesto-diagramas-drawio` 628224f, `cierre-hefesto-eventos-pretix-supabase`
  b330eeb, `datos-error-hefesto-*-9dic`, …): es una **propagación deliberada del contrato común** hecha por otra sesión, no
  un cambio de MiniMax. La ordena y documenta el informe `~/Dev/reports/symlinks-respaldo-10dic.md`, §8 «El criterio,
  generalizado al módulo común»: regla 13 y sección 7 nuevas en `docs/CONTRATO-RESPALDO.md` (una copia por kit), sha256
  nuevo `7ce52cca539fc251185fbb7e6949cce13eb1558270c9e960fd80668d784d86d3`, y la tabla «Commits de la propagación» lista
  literalmente `bfc423d hefesto-documentos-nextcloud-supabase`. Medido hoy: `sha256sum docs/CONTRATO-RESPALDO.md` da
  exactamente ese sha, o sea que el archivo es la copia canónica byte a byte.
- `nextcloud-kit-r3/verificacion.txt` (1573 líneas): bloques verdes de las tareas 1 a 6 y final; **ningún bloque
  `tarea=1 rojo=1`**; el bloque `tarea=3` corrió `bats tests/preflight_tls.bats` y no `bash tests/prueba-restauracion-real.sh`.
- `catalogo.yaml:49` → `prueba: "tests/backup_restore.bats (13 casos, docker simulado) y tests/prueba-restauracion-real.sh …"`;
  `grep -c '^@test' tests/backup_restore.bats` → **14**; el caso 10 (`tests/backup_restore.bats:100`) corre la prueba real
  solo con `HEFESTO_PRUEBA_REAL=1`. El texto del catálogo es falso.
- `deploy/.env.example:1` es un comentario (`# Solo nombres de variables…`), así que el comando literal de la tarea 5 de r3
  (`open(...).read().split()`) fallaría: el defecto era del plan. Aquí el comando filtra los comentarios.
- `ruff check scripts/` → 8 errores; 3 en `scripts/restore.py`, archivo que esta rama cambió (+103):
  `restore.py:21:1 I001` (imports sin ordenar), `restore.py:68:12 C401` (`set(... for ...)` → comprensión de conjunto),
  `restore.py:83:12 PLW1510` (`subprocess.run` sin `check`). Los 5 de `backup.py` y `respaldo_contrato.py` son previos a la
  rama (no los toca) y quedan fuera de alcance.
- `git show --stat af30be3` → la tarea 1 de r3 metió en un solo commit `scripts/restore.py`, `tests/ayudante.bash`,
  `tests/backup_restore.bats` y `tests/stubs/docker`. El código previo al arreglo es el de `e43ecda` (merge del PR #2).
  `tests/ayudante.bash:6` calcula `RAIZ` desde la ruta del `.bats`, así que la suite corre contra el árbol donde vive.

### Objeciones de `nextcloud-kit-r3/revision-2.md` y cómo se resuelven

1. **«`docs/CONTRATO-RESPALDO.md` (commit `bfc423d`): cambio fuera de alcance; revertir».** No se revierte. No lo hizo el
   constructor: es la propagación del contrato común a todos los kits (ver Diagnóstico), decidida fuera de este plan, y
   revertirla aquí dejaría a este kit con un contrato distinto del de sus hermanos y borraría trabajo ajeno. El plan r4 lo
   declara **trabajo ajeno aceptado** (sección `## Fuera de alcance`) y el constructor **no** toca ese archivo. El revisor
   de r4 no lo cuenta como cambio del constructor: la base de r4 es el HEAD actual, que ya lo contiene.
2. **«Tarea 1 sin evidencia de rojo».** Tarea 1 de este plan: se reconstruye el código de antes del arreglo (`e43ecda`) en
   un directorio temporal, con los tests y el stub de hoy, y se registra el rojo con `verificar.sh … --rojo`; después el
   verde con el código actual.
3. **«Tarea 3: el comando no es el del plan».** Tarea 2 de este plan corre `bash tests/prueba-restauracion-real.sh` y su
   aceptación incluye, explícitamente, el criterio de la tarea 3 de r3 (la instancia instala y queda `healthy`; el log no
   dice `Preflight DB fallo`).
4. **«`catalogo.yaml` dice 13 casos, docker simulado».** Tarea 3 de este plan corrige el texto con test rojo primero.

Observaciones aceptadas por la revisión 2 (no bloquean y van al informe de cierre): `chown` en `Dockerfile` y en el hook,
`verify-full` obligatorio con destino no local en `preflight.php`/`hefesto.config.php`, allowlist de gitleaks por valor y
`docker build` en `ci.yml`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son una corrección de texto, una limpieza de lint y evidencia de
  verificación; no hay estructura nueva ni tres casos que la justifiquen.

## Docker permitido

Para la Tarea 2 (prueba real) y la Tarea final, con este alcance exacto:

- `docker build` de la imagen del kit (`hefesto-documentos-nextcloud:35.0.1`) y de la imagen PostgreSQL de prueba
  (`hefesto-nc-prueba-pg:local`).
- Contenedores, redes y volúmenes de nombre propio del ejercicio (`ncprueba-*`), que el script crea y borra al terminar.
  Literalmente, lo que ejecuta `tests/prueba-restauracion-real.sh`, siempre sobre nombres `ncprueba-*`: `docker network
  create/rm` (`:44`, `:157-159`), `docker run -d` del PostgreSQL de prueba (`:160-165`), `docker compose up/stop/run/exec/
  down -v` sobre los proyectos `ncprueba-*` (`:40`, `:177`, `:197`, `:202`) y el pull implícito de `postgres:17-alpine`,
  `redis:7.4-alpine@sha256:…` y `nextcloud:35.0.1-apache`.
- `docker rm -f ncprueba-pg-origen ncprueba-pg-destino` (`:43`), `docker compose ps` de los proyectos `ncprueba-*` (`:147`)
  y `docker exec` con `pg_isready` y `psql` sobre `ncprueba-pg-*` (`:169`, `:183`, `:206`, `:223`; `psql` escribe en esas
  bases de prueba, no en otras).
- `docker network ls -q` y `docker network inspect` (solo lectura) para la precondición de subredes de la Tarea 2.
- Lectura sobre contenedores de prueba (`docker exec`, `docker logs`, `docker volume inspect`) y los listados filtrados
  `docker ps -a --filter name=ncprueba-`, `docker volume ls --filter name=ncprueba-`, `docker network ls --filter name=ncprueba-`.
- Tarea final: `docker compose config` (solo render, lo hacen `tests/coolify_check.bats` y `scripts/coolify-check.sh`) y el
  `docker run --rm` de la imagen del kit que hace `tests/preflight_tls.bats`; nada más.
- Tarea 2: también lo que ejecutan, invocados por la prueba, `scripts/respaldar.sh`, `scripts/backup.py`,
  `scripts/check_backup.py` y `scripts/restore.py` en los espacios `ncprueba-*`: `docker compose run/exec` de esos
  proyectos (incluido `dbtool` con `--profile tools`, que descarga `postgres:17-alpine@sha256:…`, `compose.yaml:112`, y
  `run --entrypoint tar cron`, `scripts/restore.py:133`) y `docker run --rm --entrypoint find hefesto-documentos-nextcloud:35.0.1 …`
  (`scripts/restore.py:83-85`; contenedor efímero sin nombre, solo lectura de la imagen).
- **Prohibido**: tocar contenedores, redes o volúmenes ajenos, `docker compose down -v` sobre proyectos ajenos, cambiar la
  configuración de Docker del host o desplegar en Coolify.

## Reglas para el constructor

- **Orden de ejecución: Tarea 1 → Tarea 3 → Tarea 4 → Tarea 2 → Tarea final.** La prueba real (Tarea 2) corre después
  de la limpieza de `restore.py` (Tarea 4), para que la evidencia real sea sobre el archivo que se entrega.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación con
  `bash $S/verificar.sh nextcloud-kit-r4 <N|final> [--rojo] '<comando>'`, ejecutado con `env -C <repo>` (no uses `cd`).
- TDD: en cada tarea con cambio de comportamiento, primero el rojo con `--rojo` (tiene que salir 0, es decir, el comando
  falló), después el cambio mínimo, después el verde. Las tareas sin cambio de código (1, 2) solo registran evidencia.
- Un commit por tarea que cambie archivos, con `git commit --only -- <rutas>` y el mensaje literal del plan. Sin
  atribución a IA, sin `--no-verify`, sin variables `*_OMITIR`, sin subir `CARGA_MAX`.
- Prohibido: editar `verificacion.txt` a mano, `git reset --hard`, borrar worktrees o ramas, force-push, push, PR, tocar
  `docs/CONTRATO-RESPALDO.md`, revertir `bfc423d`, Docker fuera de lo listado en `## Docker permitido`.
- Si un test o una instrucción del plan resulta contradictorio con el código, **parar y reportar** en `bloqueo.md` sin
  inventar una salida.
- Comandos largos (paso 2 de la Tarea 2 y paso 1 de la Tarea final, `bats tests/`): lánzalos **siempre en segundo
  plano** (`run_in_background`), nunca con timeout de la herramienta Bash (la prueba real puede pasar de 10 minutos:
  construye la imagen y espera hasta 3×360 s a que `app` quede sana, `tests/prueba-restauracion-real.sh:146-150`), y
  espera a que terminen. **No los interrumpas**: un
  `verificar.sh` cortado deja un bloque abierto y el slug inservible. Si `verificar.sh` sale 65 o 75, para y reporta en
  `bloqueo.md`.
- Después de cada commit, registra `bash $S/verificar.sh nextcloud-kit-r4 <N> 'git show --stat --format=%H%n%s HEAD'` y
  comprueba que el asunto es el mensaje literal del plan y que el único archivo es el de la tarea (no uses `HEAD~1` para
  aceptar: otra sesión podría haber commiteado en medio).
- Si la prueba real falla por el entorno (Docker caído, sin espacio, red), registrar la salida tal cual con
  `verificar.sh` y reportar: no reintentar en bucle más de 3 veces.

## Tarea 1 — Evidencia de rojo y verde del arreglo de `restore.py` (sin cambio de código)

**Pasos**

1. No se edita ningún archivo. Precondición (registrarla):
   `bash $S/verificar.sh nextcloud-kit-r4 1 'git merge-base --is-ancestor bfc423d HEAD && test -z "$(git diff --name-only bfc423d HEAD -- docs/CONTRATO-RESPALDO.md)" && echo BASE_OK'` →
   `BASE_OK`. Si no, parar y reportar. (Admite los commits de las Tareas 3 y 4 si hay una ronda siguiente.)
2. Registrar el rojo: el código de `e43ecda` (antes del arreglo) con los tests y el stub de hoy. Comando literal:

   ```
   bash $S/verificar.sh nextcloud-kit-r4 1 --rojo 'set -o pipefail; d=$(mktemp -d "$HOME/.cache/nc-rojo.XXXXXX") && git archive e43ecda | tar -x -C "$d" && git archive HEAD tests/backup_restore.bats tests/ayudante.bash tests/stubs/docker | tar -x -C "$d" || { echo PREPARACION_FALLIDA; rm -rf "$d"; exit 0; }; bats "$d/tests/backup_restore.bats"; rc=$?; rm -rf "$d"; exit $rc'
   ```

   El `rm -rf` borra solo el directorio temporal que el propio comando creó con `mktemp`. Si la preparación falla
   (`mktemp`, `git archive` o `tar`, con `pipefail`), el comando imprime `PREPARACION_FALLIDA` y sale 0: con `--rojo`
   eso hace salir 1 a `verificar.sh` (rojo inválido), nunca un rojo falso.
2b. Rojo por mutación (prueba que el caso 14 detecta un dump que no llega a `pg_restore`, cosa que el paso 2 no aísla
   porque con el código viejo 13 y 14 fallan antes, en la validación del destino). Sobre una copia temporal de HEAD:

   ```
   bash $S/verificar.sh nextcloud-kit-r4 1 --rojo 'set -o pipefail; d=$(mktemp -d "$HOME/.cache/nc-mut.XXXXXX") && git archive HEAD | tar -x -C "$d" && sed -i "s/\"--entrypoint\", \"pg_restore\",//" "$d/scripts/restore.py" || { echo PREPARACION_FALLIDA; rm -rf "$d"; exit 0; }; if grep -q "\"--entrypoint\", \"pg_restore\"" "$d/scripts/restore.py"; then echo MUTACION_NO_APLICADA; rm -rf "$d"; exit 0; fi; bats "$d/tests/backup_restore.bats"; rc=$?; rm -rf "$d"; exit $rc'
   ```

   Si el `sed` no cambió nada, el comando imprime `MUTACION_NO_APLICADA` y sale 0, así `verificar.sh --rojo` sale 1
   (rojo inválido) en vez de registrar un rojo falso (`scripts/restore.py:128` trae hoy `"--entrypoint", "pg_restore",`).
   Comprobado por el arquitecto en una copia: con un `sed` sin efecto imprime `MUTACION_NO_APLICADA` rc=0; con el real llega a `bats`.
3. Registrar el verde con el código actual: `bash $S/verificar.sh nextcloud-kit-r4 1 'bats tests/backup_restore.bats'`.

**Tests de aceptación**

- Rojo (hoy debe fallar con el código viejo): la salida del paso 2 contiene literalmente
  `not ok 13 restore acepta un destino que solo tiene linea base de la imagen` y
  `not ok 14 restore aplica el dump del respaldo en la base con pg_restore`; los casos 1 a 9 salen `ok` (descarta un rojo
  por montaje roto con `git archive`); el bloque cierra con `rojo=1 exit=` distinto de 0 y `verificar.sh` sale 0.
- El caso 12 puede salir `ok` con el código viejo (también devuelve 5): si sale `not ok`, es un dato, no un bloqueo.
- Si los casos 13 o 14 salen `ok`, o alguno de 1 a 9 sale `not ok`, **parar y reportar**.
- Rojo por mutación (paso 2b): la salida contiene `not ok 14 restore aplica el dump del respaldo en la base con pg_restore`
  y `ok 13 restore acepta un destino que solo tiene linea base de la imagen`; `verificar.sh` sale 0. Si el caso 14 sale
  `ok`, **parar y reportar** (el test no detecta el arreglo).
- Si el paso 2 sale 1 (el comando pasó en verde con el código viejo), **parar y reportar**: los tests no prueban el arreglo.
- Las salidas de los pasos 2 y 2b contienen `1..14`. Si alguna contiene `PREPARACION_FALLIDA` o `MUTACION_NO_APLICADA`
  (o `verificar.sh` sale 1), **parar y reportar**.
- Verde (regresión): `1..14`, catorce `ok` (el caso 10 en `# skip` sin `HEFESTO_PRUEBA_REAL`), `exit=0`.

**Verificación**: los dos comandos de arriba. **Commit**: ninguno (no hay cambios).

## Tarea 2 — Prueba real de respaldo y restauración, y el preflight sano (sin cambio de código)

**Pasos**

1. No se edita ningún archivo. Precondición (no hay otra corrida en curso; el script borra redes `ncprueba-red-*`):
   `bash $S/verificar.sh nextcloud-kit-r4 2 'test -z "$(docker ps -a --filter name=ncprueba- -q)" && test -z "$(docker network ls --filter name=ncprueba- -q)" && echo LIBRE'`
   → `LIBRE`. Si no, parar y reportar.
   Además, las subredes fijas del script (`tests/prueba-restauracion-real.sh:19-22`, `10.199.10-13.0/24`) no deben chocar
   con redes del host (registrarlo; hoy medido sin choque):
   `bash $S/verificar.sh nextcloud-kit-r4 2 '! docker network inspect $(docker network ls -q) --format "{{range .IPAM.Config}}{{.Subnet}} {{end}}" | grep -q "10\.199\.1[0-3]\." && ! ip -4 route | grep -q "10\.199\.1[0-3]\." && echo SUBREDES_LIBRES'`
   → `SUBREDES_LIBRES`. Si no, es un fallo del entorno: parar y reportar (no modificar el script).
2. `bash $S/verificar.sh nextcloud-kit-r4 2 'bash tests/prueba-restauracion-real.sh'`, en segundo
   plano (`run_in_background`), sin interrumpir (dice «Tarda varios minutos»).

**Tests de aceptación** (regresión; hoy deben pasar)

- El bloque contiene, en este orden y sin ninguna línea `FALLO:` entre ellas, líneas que **empiezan** por:
  `==> Esperando a que la instancia de origen quede sana`, `==> Vaciando la base del destino (base vacia)`,
  `Datos restaurados.`, `==> Levantando la instancia de destino ya restaurada`, `==> Comprobando la restauracion`,
  `==> PRUEBA REAL OK`; y cierra con `exit=0`.
- Por `set -e` y `die` del script, llegar a `PRUEBA REAL OK` implica que `app` quedó `healthy` en origen y en el destino
  restaurado (`tests/prueba-restauracion-real.sh:144-152`, `:218`) y que `occ status` dio `"maintenance":false`
  (`:226-234`, `:233`): ese es el criterio de las tareas 2 y 3 de r3 (el preflight conectó, si no `app` nunca queda sana).
- Decisión explícita: no se exige el log `Preflight DB fallo` (el script no vuelca `docker logs` y `limpiar` borra los
  contenedores); la prueba de que el preflight conecta es que `app` queda `healthy`. Modificar el script está fuera de alcance.
- Después de la prueba no quedan restos (registrarlo):
  `bash $S/verificar.sh nextcloud-kit-r4 2 'test -z "$(docker ps -a --filter name=ncprueba- -q)" && test -z "$(docker volume ls --filter name=ncprueba- -q)" && test -z "$(docker network ls --filter name=ncprueba- -q)" && echo LIMPIO'`
  → imprime `LIMPIO`, `exit=0`.

**Verificación**: los dos comandos de arriba. **Commit**: ninguno.

## Tarea 3 — `catalogo.yaml` describe la suite de respaldo con la verdad

**Pasos**

1. Rojo primero (el número de casos se cuenta del archivo, no se fija a mano):

   ```
   bash $S/verificar.sh nextcloud-kit-r4 3 --rojo 'n=$(grep -c "^@test" tests/backup_restore.bats); python3 -c "import sys,yaml; n=sys.argv[1]; p=yaml.safe_load(open(\"catalogo.yaml\",encoding=\"utf-8\"))[\"respaldo\"][\"prueba\"]; assert \"13 casos, docker simulado)\" not in p, p; assert \"HEFESTO_PRUEBA_REAL=1\" in p, p; assert n+\" casos\" in p, (n,p); print(\"prueba OK\")" "$n"'
   ```

2. En `catalogo.yaml:49`, clave `respaldo.prueba`, reemplazar el valor por exactamente:
   `"tests/backup_restore.bats (14 casos: 13 con docker simulado y 1 que corre la prueba real con HEFESTO_PRUEBA_REAL=1) y tests/prueba-restauracion-real.sh (Docker de verdad: restaura sobre una base vacia y comprueba archivo, datos y estado del servicio)"`.
   No tocar ninguna otra línea del archivo.
3. Verde: el mismo comando del paso 1 sin `--rojo` (hoy `n` = 14).
4. Regresión del catálogo completo (comando de la tarea 5 de r3 corregido para ignorar comentarios):

   ```
   bash $S/verificar.sh nextcloud-kit-r4 3 'python3 -c "import yaml; d=yaml.safe_load(open(\"catalogo.yaml\", encoding=\"utf-8\")); faltan=[k for k in (\"id\",\"kit\",\"nombre\",\"software\",\"licencia\",\"estado\",\"url\",\"recipe\",\"variables\",\"despliegue\",\"respaldo\") if k not in d]; assert not faltan, faltan; assert d[\"recipe\"][\"compose\"]==\"deploy/compose.yaml\"; v=[l.strip() for l in open(\"deploy/.env.example\", encoding=\"utf-8\") if l.strip() and not l.strip().startswith(\"#\")]; assert d[\"variables\"]==v, (d[\"variables\"], v); print(\"catalogo OK\")"'
   ```

**Tests de aceptación**

- Paso 1 (rojo hoy): falla con `AssertionError` en la primera aserción; `verificar.sh` sale 0. Si la salida del rojo no
  contiene literalmente `AssertionError` (p. ej. `ModuleNotFoundError: yaml`), **parar y reportar** aunque `verificar.sh`
  haya salido 0.
- Paso 3 (verde): imprime `prueba OK`, `exit=0`.
- Paso 4 (regresión): imprime `catalogo OK`, `exit=0`.
- Tras el commit, `git show --stat --format=%H%n%s HEAD` (registrado): asunto = mensaje literal de abajo, único archivo `catalogo.yaml`, `1 insertion(+), 1 deletion(-)`.

**Commit**: `git commit --only -m "El catalogo describe la suite de respaldo con sus 14 casos y la prueba real" -- catalogo.yaml`

## Tarea 4 — `scripts/restore.py` sin I001, C401 ni PLW1510, sin cambiar comportamiento

**Pasos**

0. Registrar la versión y la configuración: `bash $S/verificar.sh nextcloud-kit-r4 4 'ruff --version && ruff check --show-settings scripts/restore.py | grep -n -E "preview"'`.
   Aceptación: la salida contiene `ruff 0.` y una línea con `preview` (medido hoy: `linter.preview = disabled`), `exit=0`.
   Si `preview` está activado, anotarlo y seguir.
   Medido hoy: `ruff 0.17.6` y `ruff check --select PLW1510 scripts/restore.py` → `Found 1 error` sin `--preview`. Si en
   el constructor `PLW1510` exigiera `--preview`, añadir `--preview` a los tres comandos de ruff (rojo, verde, final 4).
1. Rojo, con las reglas fijadas en el comando (no depende de la configuración del entorno):
   `bash $S/verificar.sh nextcloud-kit-r4 4 --rojo 'ruff check --select I001,C401,PLW1510 scripts/restore.py'` (hoy: 3 errores).
2. `scripts/restore.py:21-22` — I001 se debe al formato del bloque `from respaldo_contrato import ...`, no al orden de los
   nombres: `ruff check --select I001 --fix scripts/restore.py` está permitido y lo reescribe como import entre paréntesis.
   Debe conservar exactamente los seis nombres (`RespaldoError, auditar, ejecutar, ejecutar_check, escribir_informe,
   opciones_restore`) y no mover el `sys.path.insert` de la línea 20. Resultado esperado exacto (medido por el arquitecto
   con `ruff check --select I001 --diff scripts/restore.py`; el repo no tiene configuración de ruff, ancho 88), en lugar
   de las líneas 21-22:
   ```python
   from respaldo_contrato import (
       RespaldoError,
       auditar,
       ejecutar,
       ejecutar_check,
       escribir_informe,
       opciones_restore,
   )
   ```
3. `scripts/restore.py:68` (`nombres`) — `return set(nombre.rsplit("/", 1)[-1] for nombre in listado.split())` →
   `return {nombre.rsplit("/", 1)[-1] for nombre in listado.split()}`.
4. `scripts/restore.py:83` (`linea_base_de_imagen`) — añadir `check=False` al `subprocess.run(...)`, en su última línea
   (`:85`): `capture_output=True, text=True)` → `capture_output=True, text=True, check=False)`: el código ya mira
   `proc.returncode` a mano y lanza `RespaldoError(..., 5)`; con `check=False` el comportamiento queda idéntico.
5. No tocar ninguna otra función ni archivo.
6. Verde: `bash $S/verificar.sh nextcloud-kit-r4 4 'ruff check --select I001,C401,PLW1510 scripts/restore.py'`.
7. Regresión: `bash $S/verificar.sh nextcloud-kit-r4 4 'bats tests/backup_restore.bats'`.
8. Imports intactos (verificado hoy por el arquitecto con el archivo actual: `IMPORTS OK`):
   `bash $S/verificar.sh nextcloud-kit-r4 4 'python3 -c "import ast;t=ast.parse(open(\"scripts/restore.py\").read());n=sorted(a.name for x in t.body if isinstance(x,ast.ImportFrom) and x.module==\"respaldo_contrato\" for a in x.names);assert n==[\"RespaldoError\",\"auditar\",\"ejecutar\",\"ejecutar_check\",\"escribir_informe\",\"opciones_restore\"],n;print(\"IMPORTS OK\")"'`
9. Tras el commit, diff acotado (registrado):
   `bash $S/verificar.sh nextcloud-kit-r4 4 'git show --stat --format=%H%n%s HEAD && git show --numstat --format= HEAD -- scripts/restore.py | awk "{exit !(\$1<=10 && \$2<=4)}" && git show --name-only --format= HEAD | grep -qx scripts/restore.py && echo DIFF_ACOTADO'`
   → `DIFF_ACOTADO` (esperado: 10 líneas añadidas y 4 quitadas: import +8/−2, comprensión +1/−1, `check=False` +1/−1;
   como mucho 10 y 4).

**Tests de aceptación**

- Paso 1: `Found 3 errors`, `verificar.sh` sale 0 (rojo). Si la salida no contiene literalmente `Found 3 errors` (p. ej.
  `ruff` ausente, 127), **parar y reportar** aunque `verificar.sh` haya salido 0.
- Paso 6: `All checks passed!`, `exit=0`.
- Paso 7: `1..14`, catorce `ok`, `exit=0`.
- Paso 8: `IMPORTS OK`, `exit=0`. Paso 9: `DIFF_ACOTADO`, `exit=0`.
- Tras el commit, `git show --stat --format=%H%n%s HEAD` (registrado): asunto literal y único archivo `scripts/restore.py`.
  En `git show HEAD -- scripts/restore.py`: el bloque `from respaldo_contrato import (...)` cambia solo de formato y conserva
  los mismos seis nombres; además la comprensión de conjunto en `nombres` y `check=False` en `linea_base_de_imagen`;
  ninguna otra línea.

**Commit**: `git commit --only -m "restore.py pasa ruff: imports ordenados, comprension de conjunto y check explicito" -- scripts/restore.py`

## Tarea final

En este orden, cada uno con `bash $S/verificar.sh nextcloud-kit-r4 final '<comando>'`:

1. `bats tests/` → todas en verde, `exit=0`. La salida contiene `ok` (sin `# skip`) para
   `el preflight rechaza require cuando el destino no es local`, `el preflight rechaza un modo sin TLS` y
   `con destino local el preflight pasa el control de TLS` (`tests/preflight_tls.bats:36`, `:42`, `:48`). Si salen en
   skip, **parar y reportar**: la imagen `hefesto-documentos-nextcloud:35.0.1` debía quedar construida por la Tarea 2.
2. `bats tests/coolify_check.bats && bash scripts/coolify-check.sh` → `exit=0`.
3. `gitleaks detect --source . --redact --no-banner --config .gitleaks.toml` → sin hallazgos, `exit=0`.
4. `ruff check --select I001,C401,PLW1510 scripts/restore.py` → `exit=0`.
5. `red-team-fuzzer .` → `exit=0`.
6. `o=$(universal-pattern-detector --with-semgrep . 2>&1); printf "%s\n" "$o"; printf "%s\n" "$o" | grep -q "Hallazgos: 0 ALTO"`
   → `exit=0` (el detector sale 0 aunque encuentre algo: por eso se mira su resumen).
   Si el paso 5 o el 6 sale 1, registrar la salida, **parar y reportar** en `bloqueo.md` (archivo, regla y línea), esté o
   no el hallazgo en archivos del plan. No se corrige en esta ronda.
7. `bash $S/verificar.sh nextcloud-kit-r4 final 'git log --format="%h %an %s" --name-only bfc423d..HEAD'` (comando literal,
   comillas dobles dentro) → aparecen los dos commits del plan con sus mensajes
   literales, en orden Tarea 4 y luego Tarea 3, cada uno con su único archivo (`scripts/restore.py`, `catalogo.yaml`).
   Si aparece algún commit más, es trabajo ajeno: anotarlo en `bloqueo.md` sin revertirlo y seguir.
8. `git status --short` → solo `?? .superpowers/` (nada sin commitear).

No hay PHPStan (el PHP del kit son dos scripts de contenedor sin composer) ni tsc (sin TypeScript).

## Crítica Opus ronda 3 (10-dic): resolución

Las 8 objeciones se aplicaron: (1) los rojos de la Tarea 1 imprimen `PREPARACION_FALLIDA`/`MUTACION_NO_APLICADA` y salen 0
si la preparación o la mutación fallan, con `pipefail`; (2) rojos de las Tareas 3 y 4 exigen el texto literal; (3) orden
1 → 3 → 4 → 2 → final; (4) la Tarea final exige los tres casos de TLS en `ok`, no en skip; (5) precondición con
`merge-base --is-ancestor`; (6) comandos Docker que faltaban, acotados a `ncprueba-*`; (7) precondición de subredes;
(8) verificación AST de los imports y diff acotado.

## Crítica Opus ronda 4 (10-dic): resolución

(1) Medido: `ruff --fix` deja el import en 8 líneas; `DIFF_ACOTADO` acepta 10/4 y el paso 2 trae el resultado literal.
(2) Comandos largos solo en segundo plano. (3) El paso 7 final tolera commits ajenos y los reporta.

## Sellado forzado (César, 10-dic)

Ronda 5 de Opus (la última). Sus cuatro objeciones quedaron **aplicadas** (ninguna pendiente): (1) paso 7 final con el
comando literal y comillas dobles (medido hoy: rc=0); (2) el paso 0 de la Tarea 4 busca `preview` (medido hoy:
`linter.preview = disabled`, rc=0); (3) `## Docker permitido` nombra el Docker que lanzan los scripts del kit dentro de la
prueba real; (4) hallazgos de los escáneres → parar y reportar, sin corregir en esta ronda (el detector se juzga por
«Hallazgos: 0 ALTO»). Menores tras aplicarlas: no bloquean la construcción, no son de seguridad y ningún test queda
imposible ni trivial.

## Fuera de alcance

- `docs/CONTRATO-RESPALDO.md` y el commit `bfc423d`: **trabajo ajeno aceptado** (propagación del contrato común a todos
  los kits). No se revierte ni se edita.
- Los 5 errores de ruff de `scripts/backup.py` y `scripts/respaldo_contrato.py`: previos a la rama.
- Desplegar en Coolify, `apps.tsv` de `hefesto-mvps-coolify`, push, PR y merge (los hace el coordinador).
- Cualquier cambio a `restore.py` que no sea el de la Tarea 4, y a `tests/prueba-restauracion-real.sh`.

PLAN_LISTO
