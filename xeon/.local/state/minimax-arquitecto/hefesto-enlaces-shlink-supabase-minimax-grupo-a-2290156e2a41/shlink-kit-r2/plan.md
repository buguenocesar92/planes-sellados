# Plan shlink-kit-r2: terminar el Grupo A del kit `hefesto-enlaces-shlink-supabase` (tareas 3 a 6 y la precondición del respaldo)

## Datos de cliente: no

Repo Hefesto-spa/hefesto-enlaces-shlink-supabase. Worktree `/home/cesar/Dev/ai-worktrees/hefesto-enlaces-shlink-supabase-minimax-grupo-a`
(en adelante `$W`), rama `feature/minimax-grupo-a-shlink-integracion-8dic`, base de este plan = HEAD `cbfeb8d`.
Zona sensible: respaldo de datos personales (enlaces, visitas, IP) cifrado con `age`, token de Coolify.

## Diagnóstico

Medido hoy (10-dic) en `$W`:
- Plan anterior `shlink-kit` (sellado con la crítica omitida por falta de cuota, ver su «Nota de sellado»): de sus 6 tareas
  solo hay evidencia de la 1 y la 2 (`verificacion.txt`: `tarea=1 … exit=0` con `bash scripts/coolify-check.sh deploy compose.yaml && bats tests/deploy.bats && python3 scripts/check-env.py --modo ejemplo`,
  y `tarea=2 … exit=0` con `bats tests/backup_restore.bats`). Commits: `14c8ece feat(deploy): lleva la receta unica a deploy/`
  y `cbfeb8d feat(respaldo): contrato de respaldo con el payload cifrado`. Nunca se revisó.
- El constructor anterior (sesión del 9-dic, PID 2115330, ya muerto) dejó trabajo **sin commitear**:
  - `scripts/backup.py:77-85` (modificado): cambia la precondición del respaldo de «el servicio `app` está corriendo»
    (`dc("ps", "--status", "running", "-q", "app")`) a «la base responde» (`dc("run", "--rm", "--no-deps", "-T", "--entrypoint", "psql", "dbtools", "--no-psqlrc", "-Atc", "SELECT 1")` debe imprimir `1`; si no, sale 1 con
    «La base de datos no responde: no se hace el respaldo.»). Motivo escrito en el comentario: `app` se detiene durante el
    volcado, así que no tiene por qué estar corriendo antes. `dbtools` existe en `deploy/compose.yaml:78` (perfil `tools`).
  - `tests/stubs/docker:157-163` (modificado): el stub de `psql` responde `1` a la sonda `SELECT 1` y `STUB_PSQL_OUT` al resto.
  - Sin rastrear: `scripts/ensayo_restauracion.sh` (286 líneas, borrador de la Tarea 3 original),
    `scripts/estado-coolify.sh` (262 líneas, borrador de la Tarea 6), `.gitleaks.toml` (24 líneas, borrador de la Tarea 4).
  - Ningún test cubre todavía la precondición nueva, el ensayo, los secretos, el catálogo ni el estado de Coolify:
    `ls tests/` → `ayudante.bash backup_restore.bats coolify_check_binds.bats deploy.bats env_example.bats tls_destino.bats` (+ stubs).
- `.gitleaks.toml:22` trae `'''^CAMBIAR_[A-Z_]+$'''`: un comodín de prefijo, que el plan anterior (Tarea 4) prohíbe
  («ancla los marcadores exactos … no comodines de prefijo»).
- `scripts/estado-coolify.sh:49-50`: `COOLIFY_URL` por omisión `http://10.77.0.1:8000`, token desde `COOLIFY_TOKEN` o
  `COOLIFY_TOKEN_FILE` (por omisión `~/.config/coolify/token`, existe con modo 600). Salidas documentadas (`:44-45`):
  0 respondió, 3 kit no dado de alta, 2 falta token, 6 URL insegura, 4 falló la API.
- Kit de referencia ya cerrado, mismo contrato: `/home/cesar/Dev/personal/mvp/hefesto-base-datos-baserow` con
  `tests/secretos.bats` (8 tests), `tests/catalogo.bats` (6), `tests/estado_coolify.bats` (10) y `catalogo.yaml`.
  Se adaptan (no se copian a ciegas: rutas y nombres de este kit).

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: son scripts de operación y sus tests, con el contrato de respaldo ya existente; nada tiene variantes que justifiquen una estructura nueva.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada comando con `env -C $W` o `git -C $W`.
  Cada verificación: `env -C $W bash $S/verificar.sh shlink-kit-r2 <N|final> [--rojo] '<cmd>'`.
- TDD por tarea: primero el test, `--rojo` (debe salir 0 = el test falló), luego el código mínimo, luego el verde.
- Commit por tarea: antes, `git -C $W add -- <exactamente las rutas nuevas de ese commit>`; luego
  `git -C $W commit --only -m "<mensaje literal>" -- <rutas>` (ronda 8, J2). Sin atribución a IA, sin `--no-verify`,
  sin `*_OMITIR`, sin `core.hooksPath`. Nunca `git add -A`, `git stash`, `reset`, `rebase`.
- Docker: solo lo de `## Docker permitido` y solo por `/home/cesar/bin/carga-segura`. Sin subir `CARGA_*`.
- No leer ni imprimir secretos: el token de Coolify lo lee `scripts/estado-coolify.sh`, nunca tú (ni `cat`, ni `echo`).
- No editar `verificacion.txt` a mano. Si un test del plan es contradictorio o el código no coincide con el diagnóstico:
  parar, `bloqueo.md` con la salida exacta, reportar.
- Sin push, PR ni `gh`.

## Tarea 1: la precondición del respaldo es que la base responde

> **Manda la sección «Correcciones de la crítica» (C1–C3) sobre lo que diga esta tarea.**

**Pasos**
1. Guardar el trabajo sin commitear: `cp $W/scripts/backup.py $W/.superpowers/minimax/shlink-kit-r2/backup.py.wip` y
   `cp $W/tests/stubs/docker $W/.superpowers/minimax/shlink-kit-r2/stub-docker.wip`. Luego
   `git -C $W restore --worktree --source=HEAD -- scripts/backup.py tests/stubs/docker` (vuelven a `cbfeb8d`).
2. En `tests/backup_restore.bats` agregar dos tests (con el mismo `setup`/ayudante que ya usa el archivo):
   - `@test "el respaldo no exige que app este corriendo si la base responde"`: stub con `app` detenido (la salida de
     `ps --status running -q app` vacía) y la sonda `SELECT 1` respondiendo `1`, receptor `age` configurado como en los
     tests existentes. Aserción: `[ "$status" -eq 0 ]` y existe el directorio de respaldo con `COMPLETED`.
   - `@test "el respaldo se niega con codigo 1 si la base no responde"`: la sonda devuelve vacío (una variable del stub,
     `STUB_DB_DOWN=1`, ver C2). Aserción: `[ "$status" -eq 1 ]`, la salida contiene
     `La base de datos no responde`, y no se creó ningún directorio nuevo bajo `backups/`.
3. Rojo: `env -C $W bash $S/verificar.sh shlink-kit-r2 1 --rojo 'bats tests/backup_restore.bats'` → sale 0 (el primer
   test nuevo falla con el código de `cbfeb8d`, que exige `app` corriendo).
4. Restaurar el trabajo guardado: `cp $W/.superpowers/minimax/shlink-kit-r2/backup.py.wip $W/scripts/backup.py` y
   `cp $W/.superpowers/minimax/shlink-kit-r2/stub-docker.wip $W/tests/stubs/docker`, y ajustar el stub solo lo necesario
   para que la sonda vacía del segundo test sea posible (la variable del paso 2). En `backup.py` se aplica exactamente E1 y F2 sobre el `.wip` (ronda 6, H1); nada más.

**Tests de aceptación**: los dos nuevos (rojo hoy el primero; el segundo puede pasar ya: se anota); los existentes de
`tests/backup_restore.bats` son regresión y quedan verdes.

**Verificación**: `env -C $W bash $S/verificar.sh shlink-kit-r2 1 'bats tests/backup_restore.bats && python3 -m py_compile scripts/backup.py'` → 0.

**Commit**: `fix(respaldo): la precondicion del respaldo es que la base responde, no que app este corriendo` sobre
`scripts/backup.py tests/stubs/docker tests/backup_restore.bats`.

## Tarea 2: ensayo real de respaldo y restauración

> **Manda «Correcciones de la crítica» (C4–C11) sobre lo que diga esta tarea.**

Parte del borrador sin rastrear `scripts/ensayo_restauracion.sh`; se conserva lo que cumple y se corrige lo que no.

**Pasos**
1. Escribir `tests/ensayo_restauracion.bats` (estático, sin Docker) con estos tests:
   - `"el ensayo solo usa las imagenes fijadas por digest"`: todo `docker pull`/`docker run`/`docker create` del script
     nombra una de las tres imágenes con digest de `## Docker permitido` (grep de `@sha256:` en esas líneas; ninguna
     imagen sin digest).
   - `"el ensayo no usa privilegios ni el socket de docker"`: el script no contiene `--privileged`, `--cap-add`,
     `--device`, `--network host`, `--pid host`, `--ipc host`, `docker.sock` ni `-p `/`--publish`.
   - `"el ensayo nunca poda recursos ajenos"`: no contiene `prune` ni `down -v`.
   - `"sin docker el ensayo se omite con 77"`: `PATH` con un directorio vacío más `/usr/bin:/bin` sin `docker`
     (crear un `PATH` temporal que excluya el directorio de docker), `run bash scripts/ensayo_restauracion.sh` →
     `[ "$status" -eq 77 ]`.
   - `"la linea base del destino vacio se lee de la imagen"`: el script cuenta `pg_tables` del esquema `public` en el
     contenedor recién creado y no trae una lista fija de tablas (grep `pg_tables` presente).
2. Rojo: `env -C $W bash $S/verificar.sh shlink-kit-r2 2 --rojo 'mv scripts/ensayo_restauracion.sh .superpowers/minimax/shlink-kit-r2/ensayo.borrador && bats tests/ensayo_restauracion.bats; r=$?; mv .superpowers/minimax/shlink-kit-r2/ensayo.borrador scripts/ensayo_restauracion.sh; exit $r'`
   → sale 0 (sin el script, los tests fallan).
3. Corregir el borrador hasta que los tests estáticos pasen, sin cambiar lo que ya cumple.
4. Ensayo real (Docker permitido):
   `env -C $W bash $S/verificar.sh shlink-kit-r2 2 '/home/cesar/bin/carga-segura ensayo-hefesto-shlink -- bash scripts/ensayo_restauracion.sh'`
   → 0. Debe imprimir que el enlace vuelve tras restaurar y que el destino ocupado se rechazó con código 5. Al terminar,
   `docker ps -a --filter name=hefesto-shlink-ensayo -q` vacío y nada nuevo en `/tmp` ni en el repo
   (`git -C $W status --porcelain` sin archivos nuevos fuera de los de la tarea).

**Verificación**: `env -C $W bash $S/verificar.sh shlink-kit-r2 2 'bats tests/ensayo_restauracion.bats && shellcheck scripts/ensayo_restauracion.sh'` → 0, más el ensayo real del paso 4 → 0.

**Commit**: `test(respaldo): ensayo real de respaldo y restauracion con destino vacio leido de la imagen` sobre
`scripts/ensayo_restauracion.sh tests/ensayo_restauracion.bats`.

## Tarea 3: secretos solo por variable de entorno o gestor

> **Manda «Correcciones de la crítica» (C12–C13).**

**Pasos**
1. Escribir `tests/secretos.bats` adaptando los 8 tests de `/home/cesar/Dev/personal/mvp/hefesto-base-datos-baserow/tests/secretos.bats`
   a este kit (inventario en `deploy/.env.example`). Agregar uno más:
   `"la allowlist de gitleaks solo ancla marcadores exactos"`: `.gitleaks.toml` tiene exactamente una sección
   `[allowlist]`, ninguna `[[allowlists]]`, y cada regex de `regexes` es de la forma `^[A-Z_]+$` sin `+`, `*`, `.` ni
   clases dentro del nombre (es decir: `^GENERAR$`, `^REEMPLAZAR$`, `^CONFIRMAR_RESTAURACION$` y los marcadores
   exactos que el repo use de verdad).
2. Rojo: `env -C $W bash $S/verificar.sh shlink-kit-r2 3 --rojo 'bats tests/secretos.bats'` → 0 (hoy falla por el
   comodín `^CAMBIAR_[A-Z_]+$` de `.gitleaks.toml:22`).
3. En `.gitleaks.toml` reemplazar el comodín por los marcadores `CAMBIAR_*` exactos que existan en el repo
   (`git -C $W grep -ohE "CAMBIAR_[A-Z_]+" | sort -u`), uno por línea `'''^CAMBIAR_XXX$'''`. Si no hay ninguno, borrar la línea.

**Verificación**: `env -C $W bash $S/verificar.sh shlink-kit-r2 3 'bats tests/secretos.bats && gitleaks detect --source . --no-banner --redact --config .gitleaks.toml && gitleaks dir . --no-banner --redact --config .gitleaks.toml'` → 0.

**Commit**: `chore(secretos): gitleaks con allowlist de valores exactos y prueba de que no hay secretos en el kit` sobre
`.gitleaks.toml tests/secretos.bats` (solo esas dos rutas; ronda 8, J8).

## Tarea 4: entrada en el catálogo del portal

> **Manda «Correcciones de la crítica» (C14–C15).**

**Pasos**
1. Escribir `tests/catalogo.bats` adaptando los 6 tests de `hefesto-base-datos-baserow/tests/catalogo.bats`: claves
   mínimas (`id`, `nombre`, `descripcion`, `software{nombre,version,imagen,licencia.spdx}`, `estado`, `url`, `receta`,
   `variables`, `documentacion`, `despliegue{plataforma,estado,verificado,url}`, `respaldo{respaldar,verificar,restaurar,alcance,prueba,frecuencia}`);
   archivos de `receta`/`variables`/`documentacion` existen; `url` nula mientras `despliegue.estado` no sea `desplegado`;
   `software.imagen` igual a la imagen de la línea `FROM` de `Dockerfile` y `deploy/compose.yaml` con `hefesto-enlaces:<version>` (C14);
   `respaldo.alcance` dice qué no entra; `respaldo.prueba` apunta a `scripts/ensayo_restauracion.sh`.
2. Rojo: `env -C $W bash $S/verificar.sh shlink-kit-r2 4 --rojo 'bats tests/catalogo.bats'` → 0 (no existe `catalogo.yaml`).
3. Crear `catalogo.yaml` en la raíz con esos datos (licencia de Shlink: `MIT`; `despliegue.estado: no-desplegado`,
   `verificado: false`, `url: null` hasta la Tarea 5).

**Verificación**: `env -C $W bash $S/verificar.sh shlink-kit-r2 4 'bats tests/catalogo.bats && python3 -c "import yaml,sys; yaml.safe_load(open(\"catalogo.yaml\"))"'` → 0.

**Commit**: `feat(catalogo): entrada del kit en el catalogo del portal` sobre `catalogo.yaml tests/catalogo.bats`.

## Tarea 5: estado real de despliegue en Coolify

> **Manda «Correcciones de la crítica» (C16–C17).**

Parte del borrador sin rastrear `scripts/estado-coolify.sh`.

**Pasos**
1. Escribir `tests/estado_coolify.bats` adaptando los 10 tests de `hefesto-base-datos-baserow/tests/estado_coolify.bats`
   (con `curl` y `ssh` simulados por stubs en `tests/stubs/`, nunca la red real). Deben cubrir, como mínimo:
   - `http://127.0.0.1.atacante.example` → salida 6 sin llamar a curl;
   - URL con usuario/contraseña → 6; esquema `ftp://` → 6; carácter de control en la URL → 6;
   - `http://` a host no loopback sin ruta por WireGuard y sin SSH → 6;
   - el token no aparece en los argumentos de `curl` (el stub registra su `argv` y el test lo busca);
   - un 3xx de la API → salida 4 (no se siguen redirecciones: `curl` sin `-L`);
   - sin token → 2; kit no dado de alta → 3;
   - en modo SSH la URL no se interpola en el comando remoto (el stub de `ssh` registra su `argv`; la URL no está ahí).
2. Rojo: `env -C $W bash $S/verificar.sh shlink-kit-r2 5 --rojo 'mv scripts/estado-coolify.sh .superpowers/minimax/shlink-kit-r2/estado.borrador && bats tests/estado_coolify.bats; r=$?; mv .superpowers/minimax/shlink-kit-r2/estado.borrador scripts/estado-coolify.sh; exit $r'` → 0.
3. Corregir el borrador hasta el verde.
4. Consulta real (solo lectura; el script lee el token, tú no):
   `env -C $W bash $S/verificar.sh shlink-kit-r2 5 'COOLIFY_KIT=enlaces bash scripts/estado-coolify.sh; c=$?; echo "estado-coolify salida=$c"; true'`
   → 0 siempre (entrada informativa: la salida real queda escrita en `salida=<c>`). El estado que se escribe sale de la
   tabla de C17.
5. Escribir el estado real en `catalogo.yaml` (`despliegue.estado`, `verificado`, con la fecha) y en `deploy/README.md`
   (una sección «Estado en Coolify» con fecha, resultado y motivo si no está dado de alta). Sin URLs internas ni tokens.

**Verificación**: `env -C $W bash $S/verificar.sh shlink-kit-r2 5 'bats tests/estado_coolify.bats tests/catalogo.bats && shellcheck scripts/estado-coolify.sh'` → 0.

**Commit**: `feat(despliegue): estado real del kit en Coolify con consulta de solo lectura` sobre
`scripts/estado-coolify.sh tests/estado_coolify.bats tests/stubs/coolify catalogo.yaml deploy/README.md` (ronda 7, I2).

## Correcciones de la crítica (Opus, 10-dic) — mandan sobre las tareas

**Tarea 1**
- C1. `scripts/backup.py`: antes de `stop`, guardar si `app` estaba corriendo (`dc("ps","--status","running","-q","app")`
  con salida no vacía). Llamar a `stop` y, en el `finally` (`:146`), a `start` **solo si estaba corriendo**: un respaldo
  no debe encender `app` si alguien lo dejó detenido (p. ej. durante `restore.py`, que exige `app` detenido, `restore.py:178`).
  Test nuevo en `tests/backup_restore.bats`: `@test "el respaldo no enciende app si estaba detenido"`: con `app` detenido
  (`STUB_RUNNING=0` o la variable que use el stub para `ps`) y la base respondiendo, el stub de `docker` escribe la marca
  `$BATS_TEST_TMPDIR/stub-start` al recibir `start`; aserción `[ ! -e "$BATS_TEST_TMPDIR/stub-start" ]` y `status` 0.
- C2. Stub: variable explícita `STUB_DB_DOWN=1` → la sonda no imprime nada y sale con 2. El patrón de la sonda es exacto
  `*"SELECT 1"` (no `*[Ss][Ee][Ll][Ee][Cc][Tt]*1*`). El test «se niega con código 1» usa `STUB_DB_DOWN=1`.
- C3. Después del commit de la Tarea 1: `rm $W/.superpowers/minimax/shlink-kit-r2/backup.py.wip $W/.superpowers/minimax/shlink-kit-r2/stub-docker.wip`.

**Tarea 2**
- C4. `scripts/ensayo_restauracion.sh`: `DB_DRIVER=postgres` (no `pdo_pgsql`, `:187`; la receta usa `postgres`,
  `deploy/compose.yaml:33`); los `GRANT … ON SCHEMA public` se ejecutan con `-d "$BASE"` (no `-d postgres`, `:166-177`, `:256`).
  Se quita el respaldo al esquema `sintetico` (`:209`): si las migraciones de Shlink fallan, `die`. El paso 4 exige
  `grep -q "ENSAYO OK (esquema: shlink-real)"` sobre la salida (el script imprime exactamente eso al terminar bien).
- C5. El argumento del sandbox se valida contra `^[a-z0-9][a-z0-9-]{0,40}$` **antes** del preflight de Docker; si no
  calza, sale 2 sin tocar nada. Test estático nuevo: `run bash scripts/ensayo_restauracion.sh ../x` → `status` ≠ 0 y
  `[ "$status" -ne 77 ]`.
- C6. Antes de llamar a `backup.py`/`restore.py`: `mkdir -m 700 -p "$SANDBOX/tmp"; export TMPDIR="$SANDBOX/tmp"` (los
  binds de `restore.py:115,131` quedan bajo el sandbox, no en `/tmp`).
- C7. `mkdir -p "$KITDIR/certs"` (la ruta que monta `dbtools`, `deploy/compose.yaml:82`) en vez de `$SANDBOX/certs`.
  Criterio del paso 4: `test ! -e "${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-shlink-ensayos/ensayo"` tras el ensayo.
- C8. La red del ensayo se crea con `--label com.docker.compose.project=hefesto-shlink-ensayo --label com.docker.compose.network=default`
  además de la etiqueta propia. Si `docker compose run dbtools` igual rechaza la red: `bloqueo.md` con el error literal.
- C9. Tests estáticos: (a) privilegios: buscar solo en las líneas que contienen `docker run` o `docker create`, con
  `-p[[:space:]]+[0-9]|--publish` (no un `-p ` suelto, que choca con `mkdir -p`); (b) digest: cada asignación
  `IMAGEN_[A-Z]+=` es exactamente uno de los tres literales con digest de «Docker permitido», y cada línea
  `docker (run|pull|create)` referencia imágenes solo como `"$IMAGEN_[A-Z]+"`.
- C10. Test de omisión con 77: el `PATH` del test es un directorio temporal con stubs de `age`, `age-keygen`, `python3`
  y `tar` (y `/usr/bin:/bin` para `bash`, `mkdir`, etc.) **sin** `docker`; si `/usr/bin/docker` existe, el test crea su
  propio directorio con enlaces solo a los binarios que necesita y usa `PATH` = ese directorio. Aserciones: `status` 77 y
  `[[ "$output" == *"falta docker"* ]]`.
- C11. El paso 4 agrega a su comando: antes, `a=$(ls /tmp | grep -c hefesto-enlaces- || true)`; después,
  `[ -z "$(docker ps -a --filter name=hefesto-shlink-ensayo -q)" ] && [ -z "$(docker network ls --filter name=hefesto-shlink-ensayo -q)" ] && [ "$(ls /tmp | grep -c hefesto-enlaces- || true)" = "$a" ]`.

**Tarea 3**
- C12. Al adaptar `secretos.bats` de baserow: el test del historial usa
  `gitleaks detect --source "$RUTA" --config "$RUTA/.gitleaks.toml" --no-banner --redact --exit-code 1` (el de baserow
  `:58-62` es tautológico); el del árbol también lleva `--config`; la lista de variables obligatorias es la de este kit
  (`POSTGRES_HOST POSTGRES_USERNAME POSTGRES_PASSWORD LINKS_HOST PANEL_HOST DB_NAME`); el patrón de secretos impresos es
  `POSTGRES_PASSWORD|INITIAL_API_KEY|COOLIFY_TOKEN|AGE_IDENTITY_FILE`, excluyendo `scripts/estado-coolify.sh:200`
  (escribe el token en el archivo de configuración de curl, no en la salida).
- C13. El test de la allowlist parsea `.gitleaks.toml` con `python3 -c 'import tomllib …'` y exige que cada regex calce
  completa con `^\^[A-Z_]+\$$`. Si gitleaks marca las claves sintéticas del ensayo (`ensayo_restauracion.sh:45-46`), no
  se amplía la allowlist: se generan al correr (`openssl rand -hex 24`) en vez de estar escritas.

**Tarea 4**
- C14. `software.imagen` se compara con la imagen de la línea `FROM` de `Dockerfile` (`shlinkio/shlink:5.1.7@sha256:844e…`),
  y aparte se comprueba que `deploy/compose.yaml` contiene `hefesto-enlaces:5.1.7` (`:26-27`).
- C15. Valores fijos: `id: hefesto-enlaces-shlink-supabase`; clave `secretos` presente (lista de los nombres de
  variables secretas, sin valores), como exige la referencia (`catalogo.bats:14`); `respaldo.frecuencia` contiene
  `diario`; `respaldo.alcance` contiene `NO entran` y nombra lo que no entra (el `.env` en claro, los certificados y la
  base de otros kits).

**Tarea 5**
- C16. Aislamiento de cada test de `estado_coolify.bats`: `HOME="$BATS_TEST_TMPDIR"`, `COOLIFY_TOKEN=token-sintetico-123`,
  `COOLIFY_TOKEN_FILE=$BATS_TEST_TMPDIR/no-existe`, `unset COOLIFY_SSH_HOST`, `PATH` con los stubs `curl`, `ssh` e `ip`
  primero, y `HEFESTO_KIT_TEST=1` (los stubs fallan cerrado sin ella, como `tests/stubs/docker:19-22`). El stub de `curl`
  escribe el cuerpo en el archivo de `-o`, imprime el código con `-w`, y comprueba que el archivo de `--config` contiene
  `Authorization: Bearer token-sintetico-123`. «Sin token → 2» usa `COOLIFY_TOKEN=` vacía con el archivo inexistente.
- C17. `scripts/estado-coolify.sh:257`: la búsqueda del kit es por igualdad exacta (`name == kit or uuid == kit`), no
  `kit in name`; test con la lista `[{"name":"enlaces-otro"}]` → salida 3. Tabla de lo que se escribe en
  `catalogo.yaml`/`deploy/README.md`: salida 3 → `despliegue.estado: no-desplegado`, `verificado: true`; salida 0 →
  `dado-de-alta`, `verificado: true`, `url: null` hasta que haya dominio público; salidas 2, 4 o 6 → `no-verificado`
  con el motivo. La consulta real se registra como entrada informativa (`…; echo "salida=$c"; true`).

## Correcciones de la crítica, ronda 2 (Opus, 10-dic) — mandan sobre C1–C17

- D1 (sustituye el test de C5). El test es: con `HOME="$BATS_TEST_TMPDIR"`, `XDG_CACHE_HOME="$BATS_TEST_TMPDIR/cache"`
  y **sin** cargar `ayudante.bash` (para que no entre el stub de docker),
  `run bash scripts/ensayo_restauracion.sh ../x` → `[ "$status" -eq 2 ]` y `[[ "$output" == *"nombre de sandbox invalido"* ]]`
  (el script imprime exactamente ese texto). La validación es lo primero que hace el script, antes de `preflight` y de
  cualquier `rm`; así el test no llega nunca a Docker.
- D2 (Tarea 1). Respaldo durante una restauración: `scripts/restore.py` crea `backups/.restauracion-en-curso` con
  `O_EXCL|O_NOFOLLOW` al empezar y lo borra en su `finally`; `scripts/backup.py` sale con **5** y
  «Hay una restauración en curso: no se hace el respaldo.» si ese archivo existe. Tests nuevos en
  `tests/backup_restore.bats`: «el respaldo se niega con 5 durante una restauración» (crea el marcador, `status` 5, no
  hay respaldo nuevo) y «la restauración deja y borra su marcador» (con el stub, tras `restore.py` el marcador no existe).
  `scripts/restore.py` entra en los archivos del commit de la Tarea 1.
- D3 (sustituye C9). Los tests estáticos unen primero las líneas continuadas
  (`sed -e ':a' -e '/\\$/N; s/\\\n//; ta' scripts/ensayo_restauracion.sh`) y recién ahí buscan en las órdenes
  `docker (run|create|pull)` las banderas prohibidas y las referencias `"$IMAGEN_[A-Z]+"`.
- D4 (ajusta C17). `COOLIFY_KIT` es el nombre exacto de la aplicación en Coolify. Salida 3 se escribe como
  `despliegue.estado: no-encontrado`, `verificado: true`, con la nota «ninguna aplicación de Coolify se llama exactamente
  `<COOLIFY_KIT>`» (no `no-desplegado`). No se escriben en el repo los nombres de otras aplicaciones.
- D5 (ajusta C11). Las comprobaciones de limpieza también van por carga-segura:
  `/home/cesar/bin/carga-segura ensayo-hefesto-shlink-limpieza -- bash -c '[ -z "$(docker ps -a --filter name=hefesto-shlink-ensayo -q)" ] && [ -z "$(docker network ls --filter name=hefesto-shlink-ensayo -q)" ]'`.
- D6 (sustituye C10). El `PATH` del test de 77 es un directorio temporal con enlaces a **todos** los binarios de
  `/usr/bin` y `/bin` salvo `docker` (`for b in /usr/bin/* /bin/*; do [ "${b##*/}" = docker ] || ln -sf "$b" "$D/"; done`).
  Aserciones: `status` 77 y `*"falta docker"*`.
- D7 (Tarea 2). El `trap … EXIT` del ensayo borra `$SANDBOX` (identidad age, `.env`, respaldos) también cuando falla,
  salvo `--conservar`. Criterio: tras un ensayo que termina mal, el directorio no existe.
- D8 (sustituye el patrón de C12). Test «ningún script imprime un secreto»: unir líneas continuadas y buscar
  `(echo|printf)` con `$TOKEN`, `$token`, `$TOKEN_ESC`, `$POSTGRES_PASSWORD`, `$INITIAL_API_KEY` o `$AGE_IDENTITY`; una
  línea así solo se acepta si en la misma línea redirige con `>` o `>>` a un archivo (no a `&2` ni a la salida). Sin
  exclusiones por número de línea.
- D9 (Tarea 3; **sustituido por F4**). Los escaneos del árbol miran solo lo versionado: `t=$(mktemp -d); git archive HEAD | tar -x -C "$t"; gitleaks dir "$t" --config .gitleaks.toml --no-banner --redact; r=$?; rm -rf "$t"; exit $r`,
  y el test «no hay ningún .env» usa `git ls-files`, no `find`.
- D10 (Tarea 5). Los stubs `curl`, `ssh` e `ip` van en `tests/stubs/coolify/`, que solo `estado_coolify.bats` pone
  primero en su `PATH`; `ayudante.bash` no cambia.
- D11 (sustituye «adaptar los 10 tests»). Los tests usan los códigos de ESTE script (0 respondió, 3 no está, 2 falta
  token o token inválido, 6 URL insegura, 4 falló la API) y se escriben uno por caso de C16/C17. «Acepta loopback»:
  `COOLIFY_URL=http://127.0.0.1:18000`, stub de curl con 200 y una lista que contiene el kit → `status` 0. «No imprime el
  token»: el token sintético no aparece en `$output` del mismo `run` que se evalúa.
- D12 (Tarea 5). `scripts/estado-coolify.sh` rechaza un token con caracteres fuera de `[A-Za-z0-9._~+/=|-]` con salida 2
  y «token de Coolify inválido», antes de escribir el archivo de configuración de curl. Test: `COOLIFY_TOKEN=$'abc\r\nheader = x'` → 2.
- D13 (Tarea 4). `estado: receta_preparada_sin_despliegue_verificado` (mismo valor que la referencia) hasta la Tarea 5;
  el test de la prueba del respaldo busca `ensayo_restauracion` (con guion bajo, el nombre de este kit).

## Correcciones de la crítica, ronda 3 (Opus, 10-dic) — mandan sobre C1–C17 y D1–D13

Verificadas contra el código en `cbfeb8d` + borradores sin rastrear (archivo:línea abajo).

**Tarea 1 (respaldo y restauración: zona de borrado)**
- E1 (sustituye el marcador de D2: un archivo `O_EXCL` queda huérfano si `restore.py` muere por SIGKILL/OOM y bloquea
  todos los respaldos para siempre; además hay carrera entre mirar y crear, y `backups/` puede no existir). **Candado
  del kernel**, en un helper nuevo `tomar_candado()` en `scripts/common.py`:
  ```python
  def tomar_candado():
      """Candado exclusivo respaldo/restauración. Devuelve el fd (mantenerlo abierto) o None si otro lo tiene."""
      import fcntl
      carpeta = RAIZ / "backups"
      carpeta.mkdir(parents=True, exist_ok=True, mode=0o700)
      fd = os.open(carpeta / ".candado", os.O_RDWR | os.O_CREAT | os.O_NOFOLLOW, 0o600)
      try:
          fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
      except BlockingIOError:
          os.close(fd)
          return None
      return fd
  ```
  (`os` ya se importa en `common.py`; si no, agregarlo.) El kernel suelta el candado cuando el proceso muere; el archivo
  `.candado` vacío queda y no estorba (el ensayo busca respaldos con `-type d`, `ensayo_restauracion.sh:243`).
  - `scripts/backup.py`: llama a `tomar_candado()` **después** del chequeo de `AGE_RECIPIENT` y **antes** de la sonda
    `SELECT 1` y del `stop` (`backup.py:77-85`). Si devuelve `None`: imprime a stderr exactamente
    «Hay una restauración o un respaldo en curso: no se hace el respaldo.» y `return 5`. Guarda el fd en una variable
    viva hasta el final de `main` (no cerrarlo antes del `finally`).
  - `scripts/restore.py`: llama a `tomar_candado()` **justo después** del `return 0` del modo `dry-run`
    (`restore.py:158-163`) y dentro del `try` (`restore.py:165`). Si devuelve `None`:
    `raise RespaldoError("Hay otra restauración o un respaldo en curso", 5)` (queda auditado como los demás rechazos).
    El modo `--dry-run` **nunca** toca el candado.
  - Docstrings de códigos de salida: `backup.py:25-26` agrega «5 … o hay una restauración/respaldo en curso»;
    `restore.py:27-28` agrega lo mismo a la descripción del 5.
  - `scripts/common.py` entra en el commit de la Tarea 1.
- E2 (tests de E1, en `tests/backup_restore.bats`; sustituyen los dos de D2):
  - Stub `tests/stubs/docker`, rama `run` + `pg_restore` (`:149-156`), agregar antes del `case "$resto"`:
    `if [ -n "${STUB_CANDADO:-}" ]; then if flock -n "$STUB_CANDADO" true; then echo libre; else echo retenido; fi > "${BATS_TEST_TMPDIR:-/tmp}/stub-candado-durante"; fi`.
    Documentar `STUB_CANDADO` en la cabecera del stub (`:5-16`).
  - `@test "la restauracion retiene el candado mientras restaura"`: el mismo arranque que el test existente de
    restauración confirmada que llega a `pg_restore` (reusar sus variables y ayudantes), más
    `export STUB_CANDADO="$TMP_REPO/backups/.candado"`. Aserciones: `grep -qx retenido "$BATS_TEST_TMPDIR/stub-candado-durante"`
    y, después, `flock -n "$TMP_REPO/backups/.candado" true` sale 0 (quedó libre).
  - `@test "el respaldo se niega con 5 si otro proceso tiene el candado"`: `mkdir -p "$TMP_REPO/backups"`; contar los
    directorios de `backups/` (`find … -mindepth 1 -maxdepth 1 -type d | wc -l`); con el entorno de un respaldo que
    pasaría (receptor age, base respondiendo) correr
    `run flock "$TMP_REPO/backups/.candado" python3 "$TMP_REPO/scripts/backup.py"`. Aserciones: `[ "$status" -eq 5 ]`,
    `[[ "$output" == *"Hay una restauración o un respaldo en curso"* ]]`, la cuenta de directorios no cambió y
    `[ ! -e "$BATS_TEST_TMPDIR/stub-volco" ]` y no existe `$BATS_TEST_TMPDIR/docker-stub-state` (no hubo `stop`).
  - `@test "restore.py en modo ensayo no toca el candado"`: `respaldar >/dev/null`, luego
    `run flock "$TMP_REPO/backups/.candado" python3 "$TMP_REPO/scripts/restore.py" "$RESPALDO" --dry-run` →
    `[ "$status" -eq 0 ]` (si el dry-run intentara el candado, saldría 5).
- E3 (C1 con test positivo): stub `start)` (`tests/stubs/docker:96-99`) agrega `: > "${BATS_TEST_TMPDIR:-/tmp}/stub-start"`.
  `@test "el respaldo vuelve a encender app si estaba corriendo"`: `STUB_RUNNING=1`, sin `docker-stub-state` previo,
  base respondiendo, receptor age → `[ "$status" -eq 0 ]` y `[ -e "$BATS_TEST_TMPDIR/stub-start" ]`. Junto con el de C1
  (`app` detenido → no existe `stub-start`) fijan las dos ramas.
- E4 (C2 concreto): en la rama `run` + `psql` del stub (`:157-163`), primera línea del `case`:
  `*"SELECT 1") if [ "${STUB_DB_DOWN:-0}" = 1 ]; then exit 2; fi; printf '1\n' ;;` y se elimina el patrón
  `*[Ss][Ee][Ll][Ee][Cc][Tt]*1*`. El `exit 2` va dentro de la rama, antes del `exit 0` común (`:173`).
- E5 (orden de la Tarea 1, sustituye los pasos 2–3): paso 1 también restaura `scripts/restore.py` y `scripts/common.py`
  a `HEAD` (ya están limpios; explícito). Paso 2 escribe **todos** los tests nuevos de la Tarea 1 antes del rojo: los dos
  del paso 2, el de C1, el de E3 y los tres de E2 (siete). Paso 3, rojo:
  `env -C $W bash $S/verificar.sh shlink-kit-r2 1 --rojo 'bats tests/backup_restore.bats'` → 0. Verificación de la
  tarea: `… 1 'bats tests/backup_restore.bats && python3 -m py_compile scripts/backup.py scripts/restore.py scripts/common.py'`.
  Commit sobre `scripts/backup.py scripts/restore.py scripts/common.py tests/stubs/docker tests/backup_restore.bats`.

**Tests estáticos (Tareas 2, 3 y 5)**
- E6. Todo test estático que busca con `grep` empieza con `[ -f "$ARCHIVO" ]` del archivo que examina, y un «no
  contiene» exige `[ "$status" -eq 1 ]` (nunca `-ne 0`: `grep` sale 2 si el archivo no existe). En `secretos.bats`, los
  bucles que en baserow recorren `scripts/backup-baserow.sh` recorren aquí solo archivos que existen en este kit
  (`scripts/backup.py`, `scripts/restore.py`, `scripts/estado-coolify.sh`, `scripts/ensayo_restauracion.sh`), cada uno
  con su `[ -f … ]`.
- E7 (ajusta D8). Única excepción por patrón: una línea que entrega el valor **por tubería a `ssh`**
  (`\|[[:space:]]*ssh[[:space:]]`) se acepta: es el canal cifrado legítimo de `estado-coolify.sh:216`
  (`printf '%s\n%s' "$URL" "$TOKEN" | ssh -o BatchMode=yes …`). Las líneas `:200` y `:226` ya cumplen D8 (redirigen a
  `"$cfg"` / `"$TMP_CONFIG"`). Ninguna otra excepción.

**Tarea 3 (secretos en la evidencia)**
- E8 (sustituye la verificación de la Tarea 3 y completa D9). `gitleaks dir .` miraría `.superpowers/`, los `.wip`, los
  borradores y un `.env` real del worktree, y su salida va a `verificacion.txt`. La verificación de la Tarea 3 es:
  `env -C $W bash $S/verificar.sh shlink-kit-r2 3 'bats tests/secretos.bats && gitleaks detect --source . --no-banner --redact --config .gitleaks.toml && t=$(mktemp -d) && git ls-files -z --cached --others --exclude-standard -- . ":!.superpowers" | tar --null -T - -cf - | tar -x -C "$t" && gitleaks dir "$t" --config .gitleaks.toml --no-banner --redact; r=$?; rm -rf "$t"; exit $r'`.
  El test «no hay clave privada ni certificado» (baserow `secretos.bats:13-17`) también recorre `git ls-files`, no `find`.
- E9 (corrige el paso 3 de la Tarea 3; la objeción de borrar la línea era falso positivo): `.superpowers/` está en
  `.gitignore:11`, así que `git grep` no lo ve; igual se acota:
  `git -C $W grep -ohE "CAMBIAR_[A-Z_]+" -- . ':!.superpowers' | sort -u`. Hoy devuelve exactamente
  `CAMBIAR_HOST_SUPABASE` (`scripts/configure.py:12`), así que `.gitleaks.toml:22` pasa a `'''^CAMBIAR_HOST_SUPABASE$''',`.
  Si devuelve otro conjunto, se anclan esos, uno por línea.

**Tarea 2**
- E10. En `scripts/ensayo_restauracion.sh`, después de contar `ENLACES` y del `die` de `:238`, y antes de
  «Respaldando con scripts/backup.py» (`:241`): `docker rm -f "$CONT_SHLINK" >/dev/null` (el contenedor de Shlink del
  ensayo, `:183`, no es el servicio `app` del compose y seguiría escribiendo durante el volcado y la restauración).
  Test estático en `tests/ensayo_restauracion.bats`: en el script unido (D3), la primera línea con `docker rm -f "$CONT_SHLINK"`
  aparece antes de la primera con `scripts/backup.py` (comparar números de línea con `grep -n`).
- E11 (fija D6). `docker` es el **primer** binario del bucle de `preflight` (`ensayo_restauracion.sh:54`, ya lo es); el
  test de 77 queda como en D6.

**Tarea 4**
- E12. Valores fijos en `catalogo.yaml`: `receta: deploy/compose.yaml`, `variables: deploy/.env.example`,
  `documentacion: deploy/README.md`. Tests agregados a `tests/catalogo.bats`: «el catalogo no promete un despliegue
  que no existe» (como baserow `catalogo.bats:101-104`, con E6: `[ -f ]` y `status -eq 1`); y en el de claves
  mínimas, `datos["id"] == "hefesto-enlaces-shlink-supabase"`, `"NO entran" in datos["respaldo"]["alcance"]` y
  `datos["software"]["licencia"]["spdx"] == "MIT"`.

**Tarea 5 (URL interna en la evidencia)**
- E13 (sustituye el comando del paso 4). `estado-coolify.sh:217` y `:231` imprimen `$HOST_SSH` y `$URL` por stderr al
  fallar; eso iría a `verificacion.txt`. La entrada informativa es:
  `env -C $W bash $S/verificar.sh shlink-kit-r2 5 'COOLIFY_KIT=enlaces bash scripts/estado-coolify.sh >/dev/null 2>&1; c=$?; echo "estado-coolify salida=$c"; true'`
  (solo queda el código; el estado se escribe con la tabla de C17/D4). Además, en el script, esos dos mensajes dejan
  de nombrar el valor: «no se pudo consultar la API de Coolify por SSH (COOLIFY_SSH_HOST)» y «… en COOLIFY_URL»; test en
  `estado_coolify.bats`: con `COOLIFY_URL=http://127.0.0.1:18000` y el stub de curl fallando (salida 7), `status` 4 y
  `[[ "$output" != *"127.0.0.1:18000"* ]]`.

## Correcciones de la crítica, ronda 4 (Opus, 10-dic) — mandan sobre C, D y E

- F1 (Tarea 1, test «se niega con código 1 si la base no responde»). `tomar_candado()` crea `backups/` antes de la
  sonda, así que la aserción de «ningún respaldo nuevo» es exactamente
  `[ "$(find "$TMP_REPO/backups" -mindepth 1 -maxdepth 1 -type d 2>/dev/null | wc -l)" -eq 0 ]` más
  `[ ! -e "$BATS_TEST_TMPDIR/stub-volco" ]`. **Prohibido** en los tests que corren después del candado el patrón
  `find … ; [ "$status" -ne 0 ]` de `tests/backup_restore.bats:82-83` (ese test existente no cambia: el chequeo de
  `AGE_RECIPIENT` va antes del candado y ahí `backups/` aún no existe).
- F2 (C1 literal). En `scripts/backup.py`, en este orden: chequeo de `AGE_RECIPIENT` → `tomar_candado()` (E1) → sonda
  `SELECT 1` → `estaba = bool(dc("ps", "--status", "running", "-q", "app", capture_output=True, text=True).stdout.strip())`.
  En `:99`: `if estaba: dc("stop", servicio)`. En el `finally` de `:146`:
  `if estaba: dc("start", servicio, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)`. El test de C1 (`app`
  detenido) agrega `[ ! -e "$BATS_TEST_TMPDIR/docker-stub-state" ]` (no hubo `stop`) además de `[ ! -e … stub-start ]`.
- F3 (Tarea 2, paso 4: comando único literal; sustituye el paso 4, C4-grep, C7-criterio, C11 y D5):
  `env -C $W bash $S/verificar.sh shlink-kit-r2 2 'a=$(ls /tmp | grep -c hefesto-enlaces- || true); out=$(/home/cesar/bin/carga-segura ensayo-hefesto-shlink -- bash scripts/ensayo_restauracion.sh 2>&1); r=$?; printf "%s\n" "$out"; [ "$r" -eq 0 ] && grep -qF "ENSAYO OK (esquema: shlink-real)" <<<"$out" && /home/cesar/bin/carga-segura ensayo-hefesto-shlink-limpieza -- bash -c "[ -z \"\$(docker ps -a --filter name=hefesto-shlink-ensayo -q)\" ] && [ -z \"\$(docker network ls --filter name=hefesto-shlink-ensayo -q)\" ]" && test ! -e "${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-shlink-ensayos/ensayo" && [ "$(ls /tmp | grep -c hefesto-enlaces- || true)" = "$a" ]'` → 0.
- F4 (Tarea 3; sustituye D9 en todo el plan: `git archive HEAD` queda eliminado). El test del árbol de
  `tests/secretos.bats` y la verificación usan el mismo método que E8: copiar a un `mktemp -d` los archivos de
  `git ls-files -z --cached --others --exclude-standard -- . ':!.superpowers'` que existan (`[ -e ]`, descarta los
  borrados), y `gitleaks dir "$t" --config "$RUTA/.gitleaks.toml" --no-banner --redact --exit-code 1`; borrar `$t` al
  final. Así entran `.gitleaks.toml`, `tests/secretos.bats` y `scripts/estado-coolify.sh` aunque aún no estén commiteados.
- F5 (Tarea 3, paso 0). `env -C $W bash $S/verificar.sh shlink-kit-r2 3 'v=$(gitleaks version); echo "$v"; printf "%s\n8.19.0\n" "${v#v}" | sort -V -C -r'`
  → 0 (versión ≥ 8.19, la que trae `gitleaks dir`; medido el 10-dic: 8.30.1). Si sale ≠ 0: `bloqueo.md` con la salida
  literal, sin degradar a `detect --no-git`.
- F6 (línea base de shellcheck, antes de la Tarea 1):
  `env -C $W bash $S/verificar.sh shlink-kit-r2 1 'shellcheck scripts/coolify-check.sh scripts/health-check.sh scripts/test-coolify-check-binds.sh'`
  (medido el 10-dic: sale 0). Si sale ≠ 0, la Tarea final usa solo
  `shellcheck scripts/ensayo_restauracion.sh scripts/estado-coolify.sh` y `reporte.md` anota el motivo (esos scripts
  están fuera de alcance).
- F7 (Tarea 4, valores fijos y test). `catalogo.yaml`: `respaldo.respaldar: python3 scripts/backup.py`,
  `respaldo.verificar: python3 scripts/check_backup.py <respaldo>`,
  `respaldo.restaurar: python3 scripts/restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION`,
  `secretos: [POSTGRES_PASSWORD, INITIAL_API_KEY]` (`deploy/compose.yaml:6,38,62`). Test de claves mínimas agrega:
  `datos["secretos"] == ["POSTGRES_PASSWORD", "INITIAL_API_KEY"]`; `"scripts/backup.py" in datos["respaldo"]["respaldar"]`,
  `"scripts/check_backup.py" in datos["respaldo"]["verificar"]`, `"scripts/restore.py" in datos["respaldo"]["restaurar"]`,
  y que los tres archivos existan en `$RUTA`.

## Correcciones de la crítica, ronda 5 (Opus, 10-dic) — mandan sobre C, D, E y F

- G1 (Tarea 1; la marca del volcado). El volcado del kit es `run --entrypoint pg_dump dbtools`
  (`scripts/kit.json:26-38`, `backup.py:101`), que cae en la rama `run` `pg_dump|mysqldump|mariadb-dump)` del stub
  (`tests/stubs/docker:144-148`), que hoy no deja marca. Primera línea de esa rama:
  `: > "${BATS_TEST_TMPDIR:-/tmp}/stub-volco"`; documentar la marca en la cabecera (`:5-16`). En el test existente
  «backup produce el payload cifrado, SHA256SUMS, manifest y marca COMPLETED» (`tests/backup_restore.bats:35-46`) agregar
  `[ -e "$BATS_TEST_TMPDIR/stub-volco" ]` tras el `status -eq 0`: prueba que la marca funciona antes de usarla en
  negativo (E2, F1).
- G2 (Tarea 5; **seguridad**: inyección en la config de curl del servidor). D12 se implementa en un solo lugar común a
  las dos ramas: en `scripts/estado-coolify.sh`, inmediatamente después del bloque que rechaza el token vacío
  (`:162-165`) y antes de `CONSULTA_REMOTA` y del `if [ -n "$HOST_SSH" ]` (`:210`):
  `case "$TOKEN" in *[!A-Za-z0-9._~+/=\|-]*) printf 'estado-coolify: token de Coolify invalido\n' >&2; exit 2 ;; esac`.
  (Cubre `"`, `\r`, espacios y cualquier byte fuera de la lista, venga de `COOLIFY_TOKEN` o de `COOLIFY_TOKEN_FILE`.)
  Tests nuevos en `estado_coolify.bats` (con el aislamiento de C16 y los stubs de D10):
  - modo SSH: `COOLIFY_SSH_HOST=x`, `COOLIFY_TOKEN=$'abc"\r\nurl = http://evil'` → `status` 2, salida con
    «token de Coolify invalido» y **no existe** el archivo de argv del stub de `ssh`;
  - modo SSH con el token desde archivo: `COOLIFY_TOKEN=` vacía, `COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/tok"` con
    `printf 'abc"\r\nurl = http://evil' > "$BATS_TEST_TMPDIR/tok"` → mismo resultado;
  - modo directo: el caso de D12 (`$'abc\r\nheader = x'`) → 2 y el stub de `curl` no se invoca.
- G3 (Tarea 1; rojo focal, sustituye el paso 3 de E5):
  `env -C $W bash $S/verificar.sh shlink-kit-r2 1 --rojo 'test "$(grep -c "@test" tests/backup_restore.bats)" -eq 26 || { echo "faltan tests"; exit 0; }; for t in "no exige que app" "no enciende app si estaba detenido" "se niega con codigo 1" "retiene el candado" "se niega con 5 si otro proceso"; do bats -f "$t" tests/backup_restore.bats >/dev/null && { echo "PASA EN ROJO: $t"; exit 0; }; done; exit 1'`
  → `verificar.sh` sale 0 solo si los cinco fallan uno por uno con el código de `HEAD` (18 tests existentes + 8 nuevos =
  26; ronda 8, J1). Los nombres de los tests llevan esos fragmentos tal cual (sin tildes). «vuelve a encender app» y «modo ensayo no
  toca el candado» pasan en `HEAD` por diseño y no entran en el rojo.
- G4 (Tarea 2; **riesgo de borrado** del caché real). El test de 77 (D6/E11) fija `HOME="$BATS_TEST_TMPDIR"` y
  `XDG_CACHE_HOME="$BATS_TEST_TMPDIR/cache"`, igual que D1. El `trap … EXIT` de D7 (que borra `$SANDBOX`) se instala
  **después** de `preflight` y `verificar_nombres` (hoy `ensayo_restauracion.sh:87-89`), nunca antes; un solo `trap`
  que llama a `limpiar` y borra `$SANDBOX`. Test estático nuevo en `tests/ensayo_restauracion.bats`, sobre el script unido
  (D3): el número de línea del primer `trap` es mayor que el de la primera línea que es exactamente `preflight` y que el
  de `verificar_nombres` (`grep -n -m1 -x 'preflight'`, `grep -n -m1 -x 'verificar_nombres'`, `grep -n -m1 '^trap '`).
- G5 (Tarea 3; un solo comando, sustituye el de E8 y precisa F4):
  `env -C $W bash $S/verificar.sh shlink-kit-r2 3 'bats tests/secretos.bats && gitleaks detect --source . --no-banner --redact --config .gitleaks.toml && t=$(mktemp -d) && git ls-files -z --cached --others --exclude-standard -- . ":!.superpowers" | while IFS= read -r -d "" f; do [ -e "$f" ] && printf "%s\0" "$f"; done | tar --null -T - -cf - | tar -x -C "$t" && gitleaks dir "$t" --config .gitleaks.toml --no-banner --redact --exit-code 1; r=$?; rm -rf "$t"; exit $r'`.
  El test del árbol de `secretos.bats` usa la misma tubería (con `$RUTA`).
- G6 (Tareas 3 y 4; sin listas copiadas a mano). El test «el inventario declara las variables obligatorias» lee
  `env_requeridas` de `scripts/kit.json:40-49` (hoy `POSTGRES_HOST POSTGRES_USERNAME POSTGRES_PASSWORD LINKS_HOST
  PANEL_HOST TRUSTED_PROXIES DB_NAME DB_SSLMODE`) y exige `^NOMBRE=` en `deploy/.env.example` para cada una (sustituye la
  lista de C12). El test de F7 compara `datos["secretos"]` con `env_secretas` de `scripts/kit.json:50-53`
  (hoy `["POSTGRES_PASSWORD", "INITIAL_API_KEY"]`), no con un literal.

## Correcciones de la crítica, ronda 6 (Opus, 10-dic, ronda extra autorizada por César) — mandan sobre C, D, E, F y G

- H1 (Tarea 1). La frase del paso 4 ya dice «aplicar en `backup.py` exactamente E1 y F2 sobre el `.wip`; nada más»:
  el candado y el `stop`/`start` condicional son obligatorios.
- H2 (Tarea 1; contrato del kit). Antes del código: `git -C $W grep -n '"requiere"\|kit\[.requiere' -- scripts tests docs`.
  Si algo consume `requiere`, se ajusta ese consumidor y el cambio se documenta en `docs/CONTRATO-RESPALDO.md`; si nada
  lo consume, `scripts/kit.json:9-11` pasa a `"requiere": []`. El `["stop","app"]` de `pasos` (`:16-19`) se mantiene y
  `docs/CONTRATO-RESPALDO.md` dice que el `stop`/`start` de `app` es condicional (solo si estaba corriendo, F2).
  `scripts/kit.json` (y el doc, si cambia) entran en el commit de la Tarea 1.
- H3 (Tarea 2; `--conservar`). La validación del nombre de D1 va **justo después** del `shift` de `--conservar`
  (`ensayo_restauracion.sh:31-32`) y antes de `SANDBOX=` (`:33`), de `preflight` y de cualquier `rm`; valida
  `${1:-ensayo}`. Tests nuevos: `run bash "$RUTA/scripts/ensayo_restauracion.sh" --conservar ../x` → `status` 2, y con
  `--conservar` y un nombre válido la validación no lo rechaza (llega a `preflight`: con el `PATH` sin `docker` de D6 sale
  77). Todos los tests del ensayo invocan `"$RUTA/scripts/…"`, nunca rutas relativas.
- H4 (Tarea 2; alcance de Docker). `## Docker permitido` se amplía (ver esa sección): la comprobación de limpieza de F3
  corre como `carga-segura ensayo-hefesto-shlink-limpieza -- …` y solo con `docker ps -a --filter name=hefesto-shlink-ensayo`
  y `docker network ls --filter name=hefesto-shlink-ensayo`; y el ensayo puede usar
  `docker compose -p hefesto-shlink-ensayo -f "$KITDIR/deploy/compose.yaml" run --rm dbtools …` (contenedores
  `hefesto-shlink-ensayo-dbtools-run-*`, que se borran con `--rm` y con la limpieza del ensayo).
- H5 (Tarea 2; **secretos**). Ninguna clave literal en el script: `CLAVE`, `CLAVE_API` y la del superusuario
  (`:144`, hoy `POSTGRES_PASSWORD=clave-del-superusuario-ensayo`) se generan al correr con
  `python3 -c 'import secrets;print(secrets.token_hex(24))'` (`python3` ya está en `preflight`; no se agrega `openssl`).
  Nunca se imprimen. Test estático nuevo en `tests/ensayo_restauracion.bats`:
  `run grep -nE '(PASSWORD|CLAVE[A-Z_]*)=["'"'"']?[a-z]' "$RUTA/scripts/ensayo_restauracion.sh"` → `status` 1.
- H6 (Tareas 4 y 5; catálogo). En todas las salidas de la consulta (0, 2, 3, 4, 6) el campo `estado` de primer nivel de
  `catalogo.yaml` se queda en `receta_preparada_sin_despliegue_verificado`; solo cambian los `despliegue.*`.
  `tests/catalogo.bats` lo afirma.
- H7 (Tarea 5; nombre real). El nombre de la aplicación en Coolify es el `slug` de su fila en
  `/home/cesar/Dev/personal/mvp/hefesto-mvps-coolify/apps.tsv` (solo lectura; la fila cuyo repo es
  `hefesto-enlaces-shlink-supabase`, ver I3). La consulta real usa `COOLIFY_KIT=enlaces` tras comprobar esa fila con
  `awk -F'\t' '$2=="hefesto-enlaces-shlink-supabase"{print $1}' …/apps.tsv` → `enlaces`. Si la fila no existe o da
  otro valor, no se consulta con un nombre adivinado: `despliegue.estado: no-verificado` con el motivo «nombre de la
  aplicación en Coolify sin confirmar».
- H8 (Tarea 5; rama SSH). Test nuevo en `estado_coolify.bats`: `COOLIFY_SSH_HOST=host-sintetico-xyz`, token válido y el
  stub de `ssh` saliendo 255 → `status` 4 y `[[ "$output" != *"host-sintetico-xyz"* ]]`. `estado-coolify.sh:217` deja de
  imprimir `$HOST_SSH` (mensaje genérico «falló la conexión SSH al servidor de Coolify»).
- H9 (Tarea 3; Python). El test «ningún script imprime un secreto» agrega, con `[ -f ]` previo (E6):
  `grep -nE 'print\([^)]*(POSTGRES_PASSWORD|INITIAL_API_KEY|COOLIFY_TOKEN)' scripts/*.py` → `status` 1.
  `AGE_IDENTITY_FILE` queda fuera a propósito: `restore.py:106` imprime la ruta, no la clave.
- Conteo: 26 tests en `backup_restore.bats` (18 + 8, ver I5 y J1; H3, H5 y H8 van en otros archivos).

## Correcciones de la crítica, ronda 7 (Opus, 10-dic, ronda extra autorizada por César) — mandan sobre C, D, E, F, G y H

- I1 (Tarea 2; **test que no probaba el cambio**). El test de E10 pasaba con el borrador intacto: `docker rm -f
  "$CONT_SHLINK"` ya aparece en `limpiar()` (`ensayo_restauracion.sh:83`), antes de `:241`. El test busca la orden
  **después** de la línea que cuenta los enlaces y como línea completa, en el script unido `$U` (D3):
  ```
  n_enl=$(grep -n -m1 '^ENLACES=' "$U" | cut -d: -f1)
  n_rm=$(awk -v d="$n_enl" 'NR>d && /^[[:space:]]*docker rm -f "\$CONT_SHLINK" >\/dev\/null[[:space:]]*$/{print NR; exit}' "$U")
  n_bk=$(grep -n -m1 'scripts/backup.py' "$U" | cut -d: -f1)
  [ -n "$n_enl" ] && [ -n "$n_rm" ] && [ -n "$n_bk" ] && [ "$n_rm" -lt "$n_bk" ]
  ```
  El nombre del test contiene `CONT_SHLINK`. Rojo propio antes de editar el script:
  `env -C $W bash $S/verificar.sh shlink-kit-r2 2 --rojo 'bats -f "CONT_SHLINK" tests/ensayo_restauracion.bats'` ≠ 0.
- I2 (Tarea 5). El commit va sobre `tests/stubs/coolify`, no `tests/stubs` (aplicado en la Tarea 5).
- I3 (Tarea 5; H7). `apps.tsv:2` es `reservas`, no `enlaces`: se quitó «hoy la fila 2». Antes de la consulta real:
  `env -C $W bash $S/verificar.sh shlink-kit-r2 5 'awk -F"\t" "\$2==\"hefesto-enlaces-shlink-supabase\"{print \$1}" /home/cesar/Dev/personal/mvp/hefesto-mvps-coolify/apps.tsv | grep -qx enlaces'`.
  Si sale ≠ 0, rama «nombre sin confirmar» de H7 y no se consulta. La nota de la salida 3 en `catalogo.yaml` y en
  `deploy/README.md` dice que el nombre sale de `apps.tsv`, un registro de altas planificadas que no prueba cómo se llama
  la aplicación en Coolify.
- I4 (Tareas 2; D1/H3). Primera línea de `tests/ensayo_restauracion.bats`:
  `RUTA="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"`. Cada test que corre el script exige antes
  `[ -f "$RUTA/scripts/ensayo_restauracion.sh" ]`.
- I5 (Tarea 1; **diseño del candado**). `tomar_candado()` envuelve `mkdir`, `os.open` y `flock` en
  `try/except OSError as exc` y lanza `RuntimeError("No se puede tomar el candado de respaldo: " + exc.strerror)`.
  `backup.py` lo captura, lo imprime a stderr y devuelve 5. `restore.py` lo convierte en `RespaldoError(str(exc), 5)`
  dentro del `try`, para que quede auditado. Test nuevo en `backup_restore.bats`: `mkdir -p "$TMP_REPO/backups";
  ln -s /dev/null "$TMP_REPO/backups/.candado"` → `status` 5, la salida contiene `candado` y
  `[ ! -e "$BATS_TEST_TMPDIR/stub-volco" ]`. G3 pasa a 26 tests (18 + 8); este test no entra en el bucle del rojo.
- I6 (Tarea final). Si un escáner sale ≠ 0, no se cambia código ni tests para silenciarlo: `bloqueo.md` con el hallazgo
  literal (archivo:línea y regla, sin valores) y se para.

## Correcciones de la crítica, ronda 8 (Opus, 10-dic, ronda extra autorizada por César) — mandan sobre C a I

- J1 (Tarea 1). G3 exige `-eq 26` (18 + 8 con el test de I5); corregido en G3 y en la línea «Conteo» de H9.
- J2 (reglas). Archivos nuevos: `git -C $W add -- <solo las rutas nuevas del commit>` antes de `commit --only`
  (corregido en «Reglas para el constructor»).
- J3 (Tarea 2; **seguridad y recursos ajenos**). `crear_red` (`ensayo_restauracion.sh:129-131`) ya no prueba subredes
  fijas: con `--subnet` explícito Docker no detecta el choque con rutas del host y puede tapar la LAN o la VPN. Una sola
  orden: `docker network create --label cl.hefesto.product=hefesto-shlink-ensayo --label com.docker.compose.project=hefesto-shlink-ensayo --label com.docker.compose.network=default "$RED"`;
  si falla, `die "no se pudo crear la red del ensayo"`. Test estático en `tests/ensayo_restauracion.bats`: el script
  unido `$U` no contiene `--subnet` (`run grep -n -- '--subnet' "$U"` → `status` 1). Entra en el rojo de la Tarea 2.
- J4 (Tarea 1; H2). Consumidores de `requiere`: `git -C $W grep -n -i "requiere" -- scripts tests docs ':!scripts/kit.json'`.
  Solo con salida vacía, `"requiere": []`; si no, se ajusta cada consumidor listado.
- J5 (Tarea 2; H5, **el test dejaba pasar claves**). La clase de H5 pasa a `=["'"'"']?[A-Za-z0-9]`:
  `run grep -nE '(PASSWORD|CLAVE[A-Z_]*)=["'"'"']?[A-Za-z0-9]' "$RUTA/scripts/ensayo_restauracion.sh"` → `status` 1.
- J6 (Tarea 3; D8, **el test no cubría las claves del ensayo**). La lista de D8 agrega `$CLAVE` y `$CLAVE_API`, con
  las mismas reglas de redirección a archivo.
- J7 (Tarea 3; **el test aprobaba en vacío**). En `tests/secretos.bats`, sin `gitleaks` el test falla:
  `[ -n "$(command -v gitleaks)" ]` en lugar de `skip`.
- J8 (Tarea 3). El commit va solo sobre `.gitleaks.toml tests/secretos.bats` (corregido).
- J9 (Tarea 5; E13/H8). `estado-coolify.sh:139` deja de imprimir la URL: «La URL de COOLIFY_URL dejaría el bearer en
  claro…». Test en `estado_coolify.bats`: `COOLIFY_URL=http://10.11.12.13:8000` con el stub de `ip` sin WireGuard →
  `status` 6 y `[[ "$output" != *"10.11.12.13"* ]]`.
- Nombre en Coolify (confirmado por el arquitecto el 10-dic, ronda 8): `apps.tsv:26` es `enlaces	hefesto-enlaces-shlink-supabase`.
  Sigue valiendo I3: es un registro de altas planificadas; la comprobación por `verificar.sh` y la rama «nombre sin
  confirmar» se mantienen.

## Tarea final

- `env -C $W bash $S/verificar.sh shlink-kit-r2 final 'bats tests/'` → 0.
- `env -C $W bash $S/verificar.sh shlink-kit-r2 final 'python3 -m py_compile scripts/*.py && shellcheck scripts/*.sh'` → 0.
- `env -C $W bash $S/verificar.sh shlink-kit-r2 final 'red-team-fuzzer .'` → 0.
- `env -C $W bash $S/verificar.sh shlink-kit-r2 final 'universal-pattern-detector --with-semgrep .'` → 0.
- `git -C $W status --porcelain` sin archivos rastreados modificados ni scripts sin rastrear.

## Docker permitido

Solo para la Tarea 2 (ensayo real), por `/home/cesar/bin/carga-segura ensayo-hefesto-shlink -- …`, con el alcance EXACTO
de `## Docker permitido` del plan `shlink-kit` (imágenes por digest `postgres:17-alpine@sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24`,
`shlinkio/shlink:5.1.7@sha256:844e1f2b6455331c5b49207bad3a2455ccd65e62bb9daa09a6c57afff26bd9c8` y
`shlinkio/shlink-web-client:4.8.1@sha256:dc8bf3565a25bd0602ff11ee352920830ce457ab58a2b2c62f2ebb23e8c8b9ee`;
contenedores y red propios `hefesto-shlink-ensayo*`; sin privilegios, sin socket, sin puertos al host; binds solo bajo
`${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-shlink-ensayos`; nunca `prune` ni recursos ajenos; borra lo suyo al terminar).
Ampliación (ronda 6, H4): `carga-segura ensayo-hefesto-shlink-limpieza -- docker ps -a --filter name=hefesto-shlink-ensayo …`
y `… docker network ls --filter name=hefesto-shlink-ensayo …` (solo lectura, para la comprobación de limpieza de F3), y
dentro del ensayo `docker compose -p hefesto-shlink-ensayo -f "$KITDIR/deploy/compose.yaml" run --rm dbtools …`
(contenedores `hefesto-shlink-ensayo-dbtools-run-*`). Nada más.

## Fuera de alcance

- Push, PR, merge, tags y despliegue real; tocar el panel de Coolify (solo GET).
- Cambiar versiones o digests de imágenes; conectar a un Supabase real.
- Rehacer las Tareas 1 y 2 del plan `shlink-kit` (receta en `deploy/` y contrato de respaldo): ya están commiteadas y
  verificadas; solo se toca `backup.py` en lo que dice la Tarea 1 de este plan.
- `hefesto-mvps-coolify/apps.tsv` (otro repo).

PLAN_LISTO
