# Plan shlink-kit-r3: la precondición del respaldo es que la base responde (y el respaldo no enciende `app` si estaba detenido)

## Datos de cliente: no

Repo Hefesto-spa/hefesto-enlaces-shlink-supabase. Worktree `/home/cesar/Dev/ai-worktrees/hefesto-enlaces-shlink-supabase-minimax-grupo-a`
(en adelante `$W`), rama `feature/minimax-grupo-a-shlink-integracion-8dic`, base de este plan = HEAD `cbfeb8d`.
Reemplaza a `shlink-kit-r2`, que no convergió en 8 rondas. Decisión de César (10-dic): rN corto, 1 tarea, el resto a
`## Fuera de alcance` con su slug siguiente.

## Diagnóstico (medido hoy en `$W`, HEAD `cbfeb8d`, árbol limpio)

- `scripts/backup.py:77-82`: la precondición del respaldo es `dc("ps", "--status", "running", "-q", "app")` no vacío; si
  `app` está detenido, sale 1 con «El servicio app no esta activo en este contexto.». Pero el mismo script detiene `app`
  antes de volcar (`:96` `dc("stop", servicio)`): que `app` corra no es lo que el respaldo necesita; lo que necesita es
  que la base responda. Hoy, con `app` detenido (p. ej. tras una restauración, que exige `app` detenido, `scripts/restore.py:178`),
  no se puede respaldar aunque la base esté bien.
- `scripts/backup.py:142-143`: el `finally` siempre llama `dc("start", "app")`. Si el respaldo se corre con `app`
  detenido a propósito, lo enciende. Con la precondición nueva eso pasaría a ser alcanzable, así que va en la misma tarea.
- `deploy/compose.yaml:78-82`: el servicio `dbtools` (perfil `tools`, imagen postgres:17-alpine fijada por digest) ya
  existe y `scripts/restore.py:75-77` ya lo usa con `dc("run","--rm","--no-deps","-T","--entrypoint","psql","dbtools","--no-psqlrc","-Atc", …)`.
  La sonda nueva usa la misma forma.
- `tests/stubs/docker:157-158`: la rama `run` + `psql` imprime siempre `STUB_PSQL_OUT` (por omisión `0`, y la suite fija
  `STUB_PSQL_OUT=0` en `tests/backup_restore.bats:16`); no distingue una sonda ni permite simular la base caída.
  `:96-98` (`start`) no deja marca: hoy ningún test puede saber si el respaldo llamó a `start`.
- `tests/backup_restore.bats`: 18 tests (`grep -c @test` = 18, medido; `bats` informa `1..18`), ninguno cubre la precondición ni el `start`.
- El borrador sin commitear del constructor del 9-dic (cambio de precondición en `backup.py`, stub, y además
  `scripts/ensayo_restauracion.sh`, `scripts/estado-coolify.sh`, `.gitleaks.toml`) quedó guardado por el arquitecto en
  `git stash` con el mensaje «shlink-kit-r3: borrador del constructor del 9-dic …» (stash@{0} al sellar). Este plan
  **no lo usa**: la tarea se construye desde HEAD para que el rojo se mida contra el código real. Nadie hace `stash pop`.
- `scripts/kit.json:9-11` (`"requiere": ["app"]`): no lo lee ningún script ni test
  (`git grep -n -i requiere -- scripts tests docs ':!scripts/kit.json'` solo da dos frases de `docs/`). Queda fuera.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: es una precondición y una condición en un `finally` de un script de operación.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo con `env -C $W` o `git -C $W`; nunca `cd`.
- TDD: tests y stub primero → rojo con `verificar.sh --rojo` → código mínimo → verde → commit.
- El rojo solo vale si el comando focal termina con **exit=1** y la salida muestra `not ok` en los tests nuevos que
  este plan dice que fallan. Un exit distinto (2, 127…) es un error del comando, no un rojo: parar y reportar.
- Commit: `git -C $W commit --only -m "<mensaje literal>" -- <rutas>`. Sin atribución a IA, sin `--no-verify`, sin
  `*_OMITIR`, sin `core.hooksPath`. Nunca `git add -A`, `git stash` (ni `pop`), `reset`, `rebase`.
- Sin Docker real: la suite usa el stub (`HEFESTO_KIT_TEST=1`, lo pone `tests/ayudante.bash`). No hay `## Docker permitido`.
- No editar `verificacion.txt` ni este plan. Si el código no coincide con el diagnóstico: `bloqueo.md` y parar.
- Sin push, PR ni `gh`.

## Tarea 1: el respaldo exige que la base responda, no que `app` corra, y no enciende `app` si estaba detenido

**Archivos**: `tests/stubs/docker`, `tests/backup_restore.bats`, `scripts/backup.py`, `docs/operacion.md`. Nada más.

**Paso 1 — stub (infraestructura de test, va con los tests):**
- En `tests/stubs/docker`, rama `run` → `psql)` (`:157-158`), reemplazar la línea única por:
  ```bash
      psql)
        case "$resto" in
          *"SELECT 1"*)
            # Sonda de conexion de backup.py: STUB_DB_DOWN=1 simula la base caida.
            printf '%s\n' "$resto" > "${BATS_TEST_TMPDIR:-/tmp}/stub-sonda-args"
            if [ "${STUB_DB_DOWN:-0}" = "1" ]; then
              printf 'psql: error: connection to server at "db" failed\n' >&2
              exit 2
            fi
            # STUB_DB_ODD=1: la sonda termina bien pero no devuelve 1.
            if [ "${STUB_DB_ODD:-0}" = "1" ]; then printf '0\n'; exit 0; fi
            printf '1\n'
            ;;
          *) printf '%s\n' "${STUB_PSQL_OUT:-0}" ;;
        esac
        ;;
  ```
  (La consulta de `restore.py:77` es `SELECT count(*) …`, no contiene `SELECT 1`: sigue cayendo en `*)`.)
- Al principio de la rama `ps)` (`:68`), antes de `servicio=""`:
  ```bash
    if [ "${STUB_PS_FAIL:-0}" = "1" ]; then exit 1; fi
    # STUB_APP_RESTARTING=1: app solo aparece si se pregunta por el estado restarting.
    if [ "${STUB_APP_RESTARTING:-0}" = "1" ]; then
      case "$resto" in *"--status restarting"*) printf 'stubcontainer0001\n' ;; esac
      exit 0
    fi
  ```
  (El primer bucle del stub consume `-q`; `--status running --status restarting app` queda en `$resto`.)
- En `start)` (`:96-98`), antes de `rm -f "$ESTADO"`, agregar `: > "${BATS_TEST_TMPDIR:-/tmp}/stub-start"`.
- En la cabecera de variables (`:6-16`) agregar `#   STUB_DB_DOWN=1          la sonda "SELECT 1" de la base falla (exit 2, sin salida)`
  , `#   STUB_DB_ODD=1           la sonda "SELECT 1" sale 0 pero imprime 0`
  , `#   STUB_PS_FAIL=1          "compose ps" falla (exit 1)`
  y `#   STUB_APP_RESTARTING=1   app esta en estado restarting (no running)`.

**Paso 2 — tests**, al final de `tests/backup_restore.bats` (usan el `setup` existente: `STUB_RUNNING=1`, receptor age, dump sintético):

```bash
@test "el respaldo funciona con app detenido si la base responde" {
  export STUB_RUNNING=0
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 0 ]
  dir="$(find "$TMP_REPO/backups" -mindepth 1 -maxdepth 1 -type d | sort -r | sed -n 1p)"
  [ -n "$dir" ]
  [ -f "$dir/COMPLETED" ]
  [ -f "$dir/data.tar.gz.age" ]
  # La sonda va por el servicio dbtools.
  [[ "$(cat "$BATS_TEST_TMPDIR/stub-sonda-args")" == "dbtools "* ]]
}

@test "el respaldo se niega con codigo 1 si la base no responde y no crea directorio" {
  export STUB_DB_DOWN=1
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 1 ]
  [[ "$output" == *"La base de datos no responde"* ]]
  # El diagnostico de psql llega al operador.
  [[ "$output" == *"connection to server"* ]]
  [ -z "$(find "$TMP_REPO/backups" -mindepth 1 -maxdepth 1 -type d 2>/dev/null)" ]
  # La negativa ocurre antes de detener app y fuera del try/finally.
  [ ! -e "$BATS_TEST_TMPDIR/docker-stub-state" ]
  [ ! -e "$BATS_TEST_TMPDIR/stub-start" ]
}

@test "el respaldo se niega si la sonda de la base no devuelve 1" {
  export STUB_DB_ODD=1
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 1 ]
  [[ "$output" == *"La base de datos no responde"* ]]
  [ -z "$(find "$TMP_REPO/backups" -mindepth 1 -maxdepth 1 -type d 2>/dev/null)" ]
  [ ! -e "$BATS_TEST_TMPDIR/docker-stub-state" ]
  [ ! -e "$BATS_TEST_TMPDIR/stub-start" ]
}

@test "el respaldo se niega si no puede consultar el estado de app" {
  export STUB_PS_FAIL=1
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 1 ]
  [[ "$output" == *"No se pudo consultar el estado"* ]]
  [ ! -e "$BATS_TEST_TMPDIR/docker-stub-state" ]
  [ ! -e "$BATS_TEST_TMPDIR/stub-start" ]
  [ -z "$(find "$TMP_REPO/backups" -mindepth 1 -maxdepth 1 -type d 2>/dev/null)" ]
}

@test "el respaldo no enciende app si estaba detenido" {
  export STUB_RUNNING=0
  rm -f "$BATS_TEST_TMPDIR/stub-start"
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 0 ]
  [ ! -e "$BATS_TEST_TMPDIR/stub-start" ]
}

@test "el respaldo vuelve a encender app si estaba en restarting" {
  export STUB_RUNNING=1 STUB_APP_RESTARTING=1
  rm -f "$BATS_TEST_TMPDIR/stub-start"
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 0 ]
  [ -e "$BATS_TEST_TMPDIR/stub-start" ]
}

@test "el respaldo vuelve a encender app ante un volcado fallido" {
  rm -f "$BATS_TEST_TMPDIR/stub-start"
  : > "$BATS_TEST_TMPDIR/vacio.bin"
  export STUB_DUMP_FILE="$BATS_TEST_TMPDIR/vacio.bin"
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 2 ]
  [ -e "$BATS_TEST_TMPDIR/stub-start" ]
}

@test "el respaldo vuelve a encender app si estaba corriendo" {
  rm -f "$BATS_TEST_TMPDIR/stub-start"
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 0 ]
  [ -e "$BATS_TEST_TMPDIR/stub-start" ]
}
```

**Paso 3 — rojo** (contra `scripts/backup.py` de HEAD, con el stub y los tests ya escritos):
`env -C $W bash $S/verificar.sh shlink-kit-r3 1 --rojo 'bats tests/backup_restore.bats -f "app detenido|base no responde|no devuelve 1|consultar el estado|no enciende app|en restarting|volcado fallido|vuelve a encender app si estaba corriendo"'`
Esperado: exit=1 y exactamente estos resultados (8 tests):
- `not ok` «el respaldo funciona con app detenido si la base responde» (HEAD sale 1: «no esta activo»);
- `not ok` «el respaldo se niega con codigo 1 si la base no responde y no crea directorio» (HEAD no sondea: sale 0);
- `not ok` «el respaldo se niega si la sonda de la base no devuelve 1» (ídem);
- `not ok` «el respaldo se niega si no puede consultar el estado de app» (HEAD trata el `ps` fallido como vacío: otro mensaje);
- `not ok` «el respaldo no enciende app si estaba detenido» (HEAD sale 1 antes de respaldar);
- `not ok` «el respaldo vuelve a encender app si estaba en restarting» (HEAD no pregunta por `restarting`: sale 1);
- `ok` «el respaldo vuelve a encender app ante un volcado fallido» (regresión: HEAD ya lo hace en el `finally`);
- `ok` «el respaldo vuelve a encender app si estaba corriendo» (regresión).
Cada `not ok` tiene que caer por la causa anotada (una aserción de status, mensaje o archivo). Si aparece un `not ok`
por otra causa (error de sintaxis del stub o de bats, comando no encontrado) o un resultado distinto de esta lista,
`bloqueo.md` y parar.

**Paso 4 — código mínimo** en `scripts/backup.py` (reemplaza el bloque `servicio = "app"` / `if not dc("ps", …)` / `return 1` de `:77-82`, mismo lugar: después del chequeo de `AGE_RECIPIENT`, antes de crear `destino`):
```python
    servicio = "app"
    # Se recuerda si app corria: el respaldo lo detiene para un volcado
    # coherente y solo lo vuelve a encender si estaba encendido.
    # "restarting" cuenta como encendido: un stop explicito anularia restart: unless-stopped.
    ps = dc("ps", "--status", "running", "--status", "restarting", "-q", servicio,
            capture_output=True, text=True)
    if ps.returncode != 0:
        print("No se pudo consultar el estado de " + servicio + ": no se hace el respaldo.",
              file=sys.stderr)
        return 1
    estaba_corriendo = bool(ps.stdout.strip())
    # La precondicion real es que la base responda, no que app este corriendo.
    sonda = dc("run", "--rm", "--no-deps", "-T", "--entrypoint", "psql", "dbtools",
               "--no-psqlrc", "-Atc", "SELECT 1", capture_output=True, text=True)
    if sonda.returncode != 0 or sonda.stdout.strip() != "1":
        print("La base de datos no responde: no se hace el respaldo.", file=sys.stderr)
        # Diagnostico acotado de psql (TLS, clave, host); psql no imprime la clave.
        detalle = (sonda.stderr or "").strip()[-500:]
        if detalle:
            print(detalle, file=sys.stderr)
        return 1
```
y el bloque `finally:` / `dc("start", servicio, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)` (`:142-143`) pasa a:
```python
    finally:
        if estaba_corriendo:
            dc("start", servicio, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
```
Nada más cambia en `backup.py`.
Nota para el revisor (no va en ningún archivo): la sonda no imprime credenciales; `psql` toma las variables de
`dbtools` (`*db-env`). Su `stderr` puede mostrar host, usuario y base (p. ej. «password authentication failed for user
…»): se acepta, va al stderr del operador del servidor y no son secretos. Un `app` en estado `restarting` cuenta como encendido
y se vuelve a encender al terminar.

**Paso 5 — documentación de operación**: en `docs/operacion.md:6` reemplazar la oración «Detiene app para pausar escrituras y realiza pg_dump de public (custom, sin propietarios/ACL). Reinicia app incluso ante fallo.» por:
«Antes de tocar nada consulta el estado de app (si no puede, sale con código 1 sin detenerla) y comprueba que la base responde (sonda `SELECT 1` por `dbtools`); si no, sale con código 1 sin crear directorio. Detiene app para pausar escrituras (si ya estaba detenida, sigue detenida), hace pg_dump de public (custom, sin propietarios/ACL) y, solo si app estaba corriendo o reiniciándose, la vuelve a encender incluso ante fallo.»

**Verificación (verde)**:
`env -C $W bash $S/verificar.sh shlink-kit-r3 1 'bats tests/backup_restore.bats && python3 -c "import ast; ast.parse(open(\"scripts/backup.py\").read())"'` → exit=0, 26 tests `ok` (`1..26`;
los 18 previos son regresión). Ensayado en seco por el arquitecto el 10-dic en una copia de HEAD: rojo exactamente
como el Paso 3 (exit=1, 6 `not ok` y 2 `ok`) y verde 26/26 con el código del Paso 4; `bats tests/` sin `not ok`.

**Commit**: `fix(respaldo): exige que la base responda y no enciende app si estaba detenido` sobre
`scripts/backup.py tests/stubs/docker tests/backup_restore.bats docs/operacion.md`.

## Tarea final

`env -C $W bash $S/verificar.sh shlink-kit-r3 final 'bats tests/backup_restore.bats tests/coolify_check_binds.bats tests/tls_destino.bats'` → exit=0.
`bats tests/` completo **no** está en verde en HEAD y no lo arregla este plan: `tests/env_example.bats` falla 3 tests
(«existe .env.example», «ningun valor del ejemplo parece una credencial real», «ningun valor del ejemplo es una palabra
debil») porque busca `.env.example` en la raíz y el commit `14c8ece` lo movió a `deploy/.env.example` (medido por el
arquitecto el 10-dic en el worktree limpio). Queda para el slug `shlink-env-example` (ver Fuera de alcance).

## Fuera de alcance

- Ensayo real de respaldo y restauración (`scripts/ensayo_restauracion.sh`, borrador en el stash): slug siguiente
  `shlink-ensayo-restauracion`. Queda **fuera de todo alcance** `crear_red` con subredes fijas (`--subnet`): la red del
  ensayo, si se hace, usa solo el pool por defecto de Docker (decisión de César, 10-dic).
- Secretos solo por variable de entorno y `.gitleaks.toml` (borrador en el stash): slug `shlink-secretos-gitleaks`.
- Entrada en el catálogo del portal (`catalogo.yaml`): slug `shlink-catalogo`.
- Estado real en Coolify (`scripts/estado-coolify.sh`, borrador en el stash; el nombre del recurso en Coolify es
  `enlaces`, `apps.tsv:26`): slug `shlink-estado-coolify`.
- Candado contra respaldo y restauración simultáneos (E1 de la r2): slug `shlink-candado-respaldo`.
- `scripts/kit.json` `"requiere"` (sin consumidores) y cualquier otro cambio a `restore.py`, `check_backup.py`, `deploy/`.
- `restore.py:cuenta_tablas` trata un `psql` fallido como esquema vacío (`:79`, `:185`); debe fallar cerrado con
  código 5: slug `shlink-restore-sonda`.
- El orquestador externo del respaldo (`hefesto-monitor-uptime-kuma`, `docs/CONTRATO-RESPALDO.md:4-5`) no se revisó: si
  lee `"requiere": ["app"]` de `kit.json`, seguirá exigiendo `app` encendido. Se revisa en `shlink-candado-respaldo`.
- `tests/deploy.bats` no entra en la verificación: llama a `docker compose config` real (`scripts/coolify-check.sh:75`)
  y este plan no tiene `## Docker permitido`; este cambio no lo afecta.
- `tests/env_example.bats` busca `.env.example` en la raíz (falla en HEAD por el movimiento a `deploy/` de `14c8ece`):
  slug `shlink-env-example`.
- Recuperar el stash: lo decide el arquitecto del slug siguiente, no este constructor.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. La 5.ª dejó solo objeciones menores, todas aplicadas arriba: sacar `tests/deploy.bats`
(Docker real) de la verificación final, corregir la oración de `docs/operacion.md` para que diga lo que hace el código
(`stop` sin condición, `start` solo si corría o se reiniciaba), quitar una aserción que no probaba nada (la clave que el
stub nunca imprime) y declarar en Fuera de alcance `restore.py:cuenta_tablas` y el orquestador externo. Ninguna es de
seguridad ni de diseño. Por la regla de César (tras la 5.ª, solo menores → se fuerza) se sella con `ARQ_CRITICA_PLAN=0`.
Rojo y verde ensayados en seco por el arquitecto en una copia de HEAD (ver Tarea 1).

PLAN_LISTO
