# Plan r2: integración del kit `hefesto-academia-moodle-supabase` (cierre del grupo A)

## Datos de cliente: no

Slug: `integ-academia-moodle-supabase-r2`. Sustituye al slug `integ-academia-moodle-supabase` (sellado 6-dic), que NO se
reescribe: su `verificacion.txt` quedó con un bloque abierto (`### VERIFICAR inicio tarea=2`, línea 8, sin `fin`) porque el
timeout de la herramienta mató la verificación de la Tarea 2 durante el build de Moodle (su `bloqueo.md`). `verificar.sh`
sale 65 sobre ese archivo, así que toda la evidencia se rehace aquí desde cero.

Repo: `/home/cesar/ai-worktrees/hefesto-academia-moodle-supabase-integ` (abreviado `<repo>`), rama
`feature/integracion-ensayo-6dic` en `8380ff3`. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

**Nota para el crítico y el revisor (estado durante el sellado).** `sellar` fija la base con `git rev-parse HEAD`. Para que
`revisar` vea la rama entera (los commits `0290ef7` y `8380ff3` nunca se revisaron), el arquitecto sella con el worktree en
HEAD separado sobre `e578a2b` (= `hefesto/develop`, merge-base de la rama) y con el trabajo sin commitear guardado en el stash
`r2-sellar: trabajo sin commitear del constructor integ-academia` (`git -C <repo> stash list`, `git stash show -p -u stash@{0}`).
Inmediatamente después de sellar vuelve a la rama y hace `stash pop`. Por eso el crítico ve el árbol limpio en `e578a2b`: el
estado real que describe el Diagnóstico está en `git show 8380ff3` + ese stash. Igualmente el plan especifica todo el cambio
para no depender del stash (ver Tarea 2 y Tarea 3).

## Diagnóstico (medido el 2026-12-10 sobre la rama, antes de guardar el stash)

Comandos: `git -C <repo> status -sb`, `git log --oneline hefesto/develop..HEAD`, `git diff`, lectura de los archivos citados.

- Rama 2 commits por delante de `hefesto/develop` (`e578a2b`) y 0 por detrás:
  - `0290ef7` Tarea 1 del slug anterior: quita el `+` sobrante de `catalogo.yaml:1`, `deploy/.env.example:1`,
    `deploy/README.md:1`; crea `tests/receta.bats` con 4 tests. Verificada en el slug anterior (bloque tarea=1, exit=0).
  - `8380ff3` Tarea 4 del slug anterior: `.github/workflows/ci.yml` con YAML válido, `fetch-depth: 0`, paso «Sintaxis de los
    ensayos» (`bash -n tests/*.sh`), paso «Receta de despliegue valida» (render de `deploy/compose.yaml` con
    `deploy/.env.example` y placeholders), gitleaks 8.21.2 conservado. Sin verificación registrada.
- Cambios SIN commitear (autor: el constructor sonnet del slug anterior, cortado por la pausa del 6-dic según su ESTADO.md;
  no son de otra sesión). Son el punto de partida, pero el plan los especifica entero:
  - `scripts/kit.json:39`: `--schema=public` → `--schema=moodle`.
  - `scripts/restore_db.py:108,111,116,126`: `public` → `moodle` en consulta, mensaje y filtro TOC;
    `'--dbname=postgres'` → `'--dbname=postgresql://'`.
  - `tests/backup_restore.bats`: +2 tests al final; `tests/receta.bats`: +1 test de catálogo con PyYAML.
  - `catalogo.yaml` reestructurado con `respaldo.ensayo_resultado: "PENDIENTE"`.
  - `tests/ensayo-restauracion.sh` (sin rastrear, 169 líneas), nunca ejecutado hasta el final.
- Defectos medidos en `e578a2b`/`8380ff3`:
  - `scripts/kit.json:39` vuelca `--schema=public`, pero Moodle usa el esquema `moodle` (`docker/config.php:26-27`,
    `sql/01-supabase.sql:16,19`): el respaldo de producción no contiene las tablas de Moodle.
  - `scripts/restore_db.py:108,116` comprueban/filtran `public`; `:126` fija `--dbname=postgres`, pisando
    `PGDATABASE=${DB_NAME:-postgres}` de `dbtools` (`compose.yaml:52`).
  - `compose.yaml:55` `PGSSLMODE: ${DB_SSLMODE:-require}` sin el respaldo a `DB_SSL` que sí tiene `web` en `compose.yaml:14`
    (`${DB_SSLMODE:-${DB_SSL:-require}}`): con un `.env` antiguo `DB_SSL=verify-full`, respaldo y restauración bajan a `require`.
  - `VALIDACION.md` no tiene sección de ensayo; no hay `VALIDACION.txt` (no se crea).
  - Licencias: `LICENSE:1` = `MIT License` (configuración de despliegue de Hefesto); `LICENSE:5` aclara que Moodle conserva su
    licencia. Moodle es GPL-3.0-or-later (upstream `COPYING.txt` del tgz fijado por sha256 en `Dockerfile:8,11`).
- Herramientas presentes (2026-12-10): bats, shellcheck, gitleaks (`~/.local/bin`), age-keygen, PyYAML,
  `red-team-fuzzer`, `universal-pattern-detector`, `/home/cesar/bin/carga-segura`.
- Rondas anteriores: no hay `revision-*.md`. Las 14 objeciones de la crítica del 6-dic siguen siendo contrato: 1, 2, 3, 4, 5,
  6, 7, 13 se cierran en la Tarea 2; 8, 9 en la Tarea 1 (ya en 0290ef7); 10, 11 en Tareas 2-3; 12 en la Tarea 4 (ya en
  8380ff3); 14 en la Tarea final (`PYTHONDONTWRITEBYTECODE=1`) y `deploy/README.md:14` (ya corregido).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son scripts de operación lineales, configuración YAML/JSON y tests
  bats de un kit de terceros; no hay tres variantes de comportamiento ni acoplamiento probado que un patrón ordene.

## Docker permitido

Justificación: el criterio de cierre del grupo A es «contrato de respaldo probado restaurando sobre destino vacío», y eso solo
se prueba con la base y el volumen reales del kit. Alcance estricto:
- `docker compose ... config -q` (Tarea 1) y el ensayo `tests/ensayo-restauracion.sh` (Tarea 2), este último SOLO vía
  `/home/cesar/bin/carga-segura ensayo-hefesto-academia-moodle-supabase -- bash tests/ensayo-restauracion.sh`.
- Solo recursos propios del ensayo (proyecto Compose `ensayo-academia-$$`, imagen `ensayo-academia-web-$$:5.3`), borrados
  por el `trap`. Prohibido `docker ps -a`, `rm`, `stop`, `prune`, `system`, `volume rm`, `network rm` sobre recursos ajenos.
- Red solo para descargar imágenes y el tgz de Moodle verificado por sha256 en el `Dockerfile`.
- Nada de `CARGA_MAX*`, subir el cupo de carga-segura, `SKIP_PREPUSH*`, `*_OMITIR` ni `--no-verify`.

## Reglas para el constructor

- **Paso 0 obligatorio antes de todo:** `git -C <repo> switch feature/integracion-ensayo-6dic` (si ya está, no-op) y
  `test "$(git -C <repo> rev-parse HEAD)" = "$(git -C <repo> rev-parse 8380ff3)"`. El stash es compartido entre worktrees y
  sesiones: NUNCA `git stash pop` a ciegas. Si el working tree ya tiene los cambios (el arquitecto hizo el `pop` al sellar:
  `git -C <repo> status --porcelain` lista `scripts/kit.json`), no tocar el stash. Si no los tiene:
  `n=$(git -C <repo> stash list --format='%gd %gs' | grep -c 'r2-sellar: trabajo sin commitear del constructor integ-academia')`;
  solo si `n` = 1: `ref=$(git -C <repo> stash list --format='%gd %gs' | awk '/r2-sellar: trabajo sin commitear del constructor integ-academia/{print $1; exit}')`,
  `git -C <repo> stash apply "$ref"`, y después recalcular `ref` igual y `git -C <repo> stash drop "$ref"`. Si `n` ≠ 1, HEAD
  no cuadra o el `apply` choca: PARAR con `bloqueo.md`.
- TDD: cada tarea con código registra primero su rojo con `bash $S/verificar.sh integ-academia-moodle-supabase-r2 <N> --rojo '<cmd>'`
  (sale 0 si el comando falló), luego el código, luego el verde sin `--rojo`. Tareas 1 y 4: solo verde.
- `verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`. Nunca editarlo, moverlo ni crear hermanos.
- **El ensayo (Tarea 2, verificación 3) se lanza SIEMPRE con la herramienta Bash en `run_in_background: true`** y se espera la
  notificación de fin; prohibido en primer plano (el timeout de la herramienta fue lo que rompió el slug anterior). Los demás
  comandos, de a uno; nunca dos `verificar.sh` en paralelo. Si uno deja un bloque abierto (salida 65), PARAR con `bloqueo.md`.
- Commit por tarea: `git -C <repo> commit --only -- <rutas> -m '<mensaje literal>'`, en español, sin atribución a IA, sin
  `--no-verify`. Nada de push, PR ni `gh`.
- No tocar `.githooks`, hooks, `~/.claude/**`, otros kits ni `~/Dev/personal/mvp`. No leer ni imprimir `.env` reales.
- Si un test de aceptación contradice el código real del kit, PARAR y reportar en `bloqueo.md` (archivo:línea y motivo); no
  debilitar el test.

## Tarea 1: Receta de despliegue (ya commiteada en 0290ef7: solo evidencia)

**Pasos**
1. No cambiar archivos. Confirmar con `git -C <repo> show --stat 0290ef7` que toca `catalogo.yaml`, `deploy/.env.example`,
   `deploy/README.md`, `tests/receta.bats`.
2. Registrar la verificación. El filtro `^deploy|sobrante` selecciona exactamente los 4 tests de 0290ef7 (el de catálogo
   empieza por «catalogo» y es de la Tarea 3).

**Tests de aceptación** (regresión, verdes hoy, probados por el arquitecto): «deploy/compose.yaml es la receta del compose
efectivo», «deploy/.env.example solo declara nombres, nunca valores», «deploy/.env.example declara toda variable sin valor por
defecto del compose efectivo», «ningun archivo de la receta empieza con un + sobrante».

**Verificación**
`bash $S/verificar.sh integ-academia-moodle-supabase-r2 1 'T=$(mktemp) && sed -E "s/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example >"$T" && { out=$(bats -f "^deploy|sobrante" tests/receta.bats 2>&1); printf "%s\n" "$out"; } && test "$(grep -c "^ok " <<<"$out")" -eq 4 && docker compose --env-file "$T" -f deploy/compose.yaml config -q; rc=$?; rm -f "$T"; exit $rc'` → sale 0.

**Commit**: ninguno.

## Tarea 2: Respaldo y restauración sobre el esquema moodle, probados de verdad

Archivos: `scripts/kit.json`, `scripts/restore_db.py`, `compose.yaml`, `tests/backup_restore.bats`,
`tests/ensayo-restauracion.sh`, `VALIDACION.md`.

**Pasos**
1. Eliminar cualquier test que el stash haya añadido al final de `tests/backup_restore.bats` (los posteriores al último test
   de `8380ff3`, `git show 8380ff3:tests/backup_restore.bats`) y dejar al final EXACTAMENTE estos 3, con su texto literal:
   ```bash
   @test "el volcado de la base cubre el esquema moodle, no public" {
     run python3 -c "import json;c=' '.join(json.load(open('$RAIZ/scripts/kit.json'))['comandos']['public.dump']);assert '--schema=moodle' in c and '--schema=public' not in c"
     [ "$status" -eq 0 ]
   }

   @test "restore_db.py trabaja sobre el esquema moodle y la base de PGDATABASE" {
     run grep -nE "schemaname='moodle'|SCHEMA\\\\s\+-\\\\s\+moodle" "$RAIZ/scripts/restore_db.py"
     [ "$status" -eq 0 ]
     run grep -nE "schemaname='public'|SCHEMA\\\\s\+-\\\\s\+public|--dbname=postgres'" "$RAIZ/scripts/restore_db.py"
     [ "$status" -ne 0 ]
   }

   @test "dbtools hereda DB_SSL como web y nunca baja a require por un .env antiguo" {
     grep -qE '^[[:space:]]*PGSSLMODE: \$\{DB_SSLMODE:-\$\{DB_SSL:-require\}\}$' "$RAIZ/compose.yaml"
   }
   ```
   (`$RAIZ` lo define el `setup` existente del archivo.)
2. Rojo, contra el código de HEAD con los tests nuevos, exigiendo que fallen exactamente esos 3 y por aserción:
   `bash $S/verificar.sh integ-academia-moodle-supabase-r2 2 --rojo 'T=$(mktemp -d) && git archive HEAD | tar -x -C "$T" && cp tests/backup_restore.bats "$T/tests/" && out=$(bats "$T/tests/backup_restore.bats" 2>&1); printf "%s\n" "$out"; rm -rf "$T"; n=$(grep -cE "^not ok [0-9]+ (el volcado de la base cubre el esquema moodle|restore_db.py trabaja sobre el esquema moodle|dbtools hereda DB_SSL)" <<<"$out"); t=$(grep -c "^not ok" <<<"$out"); [ "$n" -ne 3 ] || [ "$t" -ne 3 ]'`
   (el comando sale 1 —rojo correcto— solo si fallan exactamente esos 3 tests y ninguno más).
3. `scripts/kit.json`, `comandos["public.dump"]`: reemplazar `"--schema=public"` por `"--schema=moodle"`. Nada más.
4. `scripts/restore_db.py`, función `restaurar`:
   - `:108`: `"SELECT count(*) FROM pg_tables WHERE schemaname='moodle'"`.
   - `:111`: `raise SystemExit('El esquema moodle no esta vacio: no se sobrescribiran datos')` (el ensayo busca `no esta vacio`).
   - `:116`: regex `r'^\d+;\s+\d+\s+\d+\s+SCHEMA\s+-\s+moodle(?:\s|$)'` (el esquema lo crea `sql/01-supabase.sql` antes).
   - `:126`: `'--dbname=postgresql://'`, con un comentario encima: `# URI vacía: libpq toma PGDATABASE/PGHOST/PGUSER de dbtools; sin --dbname pg_restore escribiría a stdout`.
5. `compose.yaml:55`: `PGSSLMODE: ${DB_SSLMODE:-${DB_SSL:-require}}` (igual que `web` en `:14`). `deploy/compose.yaml` solo
   incluye `../compose.yaml`, así que no cambia.
6. `tests/ensayo-restauracion.sh` (crear, o conservar el del stash si cumple TODO lo siguiente; si no, corregir):
   - Cabecera con el LÍMITE: Moodle no se instala (asistente web); base sintética, solo la tabla testigo en `moodle`.
   - `set -euo pipefail`; copia temporal del kit (`mktemp -d`, fuera de `<repo>`) con `tar --exclude=.git --exclude=backups
     --exclude=logs --exclude=.superpowers --exclude='.env' --exclude='.env.*' --exclude=restore-report.json`; `umask 077`.
   - `.env` sintético 600, completo y cerrado (exactamente estas 6 claves):
     `MOODLE_URL=https://ensayo.example.invalid/`, `DB_HOST=127.0.0.1`, `DB_NAME=ensayo_moodle`, `DB_USER=moodle_app`,
     `DB_PASSWORD=<secrets.token_hex(24)>`, `DB_SSLMODE=verify-full`. La contraseña del superusuario de `pgensayo`
     (`<secrets.token_hex(24)>`) va SOLO en el `environment.POSTGRES_PASSWORD` del override. Clave age desechable si hay
     `age-keygen`. Nunca imprime secretos.
   - TLS de verdad: en la copia, `rm -f certs/supabase-ca.crt`; generar con `openssl` una CA desechable (escrita como
     `certs/supabase-ca.crt` de la copia, que `compose.yaml:56-58` monta como `PGSSLROOTCERT`) y un certificado de servidor
     firmado por ella con SAN `DNS:ensayo-db,IP:127.0.0.1`. Prohibido bajar `DB_SSLMODE` a `require`/`disable`/`allow`/`prefer`
     o dejar `PGSSLROOTCERT` vacío para que pase.
   - `COMPOSE_PROJECT_NAME=ensayo-academia-$$`; `trap` en EXIT que hace `docker compose --profile tools down -v
     --remove-orphans`, `docker image rm ensayo-academia-web-$$:5.3` y `rm -rf` del temporal.
   - `compose.override.yaml` en la copia: servicio `pgensayo` con la imagen `postgres:` del `compose.yaml` del kit, `ssl=on`
     con ese certificado; `web` con `image: ensayo-academia-web-$$:5.3`, `entrypoint: [sleep, infinity]`, sin red; `cron` con
     `image: ensayo-academia-web-$$:5.3` y `profiles: [nunca]` (así nunca se construye ni se etiqueta
     `hefesto-academia-moodle:5.3`, que es una imagen ajena del host); `dbtools` con `network_mode: "service:pgensayo"`.
   - Build y arranque SIEMPRE nombrando servicio: `docker compose build web`, `docker compose up -d --no-deps pgensayo`,
     `docker compose up -d --no-deps web`. Prohibido `docker compose build`/`up` sin servicio y `--build`.
   - Crea la base `ensayo_moodle` y los roles `anon`/`authenticated` (NOLOGIN). Para `sql/01-supabase.sql`: generar con `sed`
     una copia temporal 0600 DENTRO del directorio temporal que reemplace `REEMPLAZAR_PASSWORD_LARGO_UNICO` (`:6`) por la clave
     del ensayo y `ON DATABASE postgres` (`:17`) por `ON DATABASE ensayo_moodle`, y aplicarla por stdin con
     `docker compose exec -T pgensayo psql -v ON_ERROR_STOP=1 -U postgres -d ensayo_moodle` (ninguna contraseña en argv).
     Prohibido editar `sql/01-supabase.sql` del repo.
   - Siembra como `moodle_app` la tabla `moodle.mdl_ensayo_testigo(id integer PRIMARY KEY, nota text NOT NULL)` con UNA fila
     `(1, <valor aleatorio md5(random()::text)>)` y un archivo `/var/moodledata/ensayo.txt` con contenido aleatorio
     (`secrets.token_hex(16)`).
   - Imprime `seeded_rows=1`, `seeded_digest=<md5 de string_agg(id||':'||nota ORDER BY id)>` y
     `files_digest_before=<sha256 de "find /var/moodledata -type f -print0 | sort -z | xargs -0 sha256sum">`.
   - Llama, en este orden y sin herramientas directas: `python3 scripts/backup.py` (con `web` arrancado),
     `python3 scripts/check_backup.py <respaldo>`, `docker compose stop web`, `DROP TABLE`, imprime `tables_after_drop=<count
     de pg_tables en moodle>`, vacía el MISMO volumen con exactamente
     `docker compose run --rm --no-deps -T --user 0 --entrypoint find web /var/moodledata -mindepth 1 -delete`
     (prohibido `docker volume rm` o recrearlo), `python3 scripts/restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION`,
     `python3 scripts/restore_files.py <respaldo> --confirmar CONFIRMAR_RESTAURACION`.
   - Imprime `restored_rows=<count>`, `restored_digest=<mismo cálculo>`, `restored_files=<n> (moodledata)`,
     `files_digest_after=<mismo cálculo>`.
   - Repite `restore.py` y `restore_files.py` sobre el destino ya poblado: ambos deben salir ≠ 0 con `no esta vacio`; imprime
     `nonempty_rejected=1` (o `nonempty_rejected=0` y `exit 1`).
   - Sale 0 solo si `restored_rows=1`, `restored_digest == seeded_digest` y `files_digest_after == files_digest_before`.
7. Ejecutar el ensayo (verificación 3, en segundo plano). Si falla, corregir el ensayo o el defecto real del kit
   (`backup.py`/`check_backup.py`/`restore*.py`) con el mínimo cambio; cada corrección del kit trae su test bats en
   `tests/backup_restore.bats`.
8. `VALIDACION.md`: añadir al final, con las líneas REALES copiadas de la salida registrada en `verificacion.txt`:
   ````
   ## Ensayo de restauración 2026-12-10

   Comando: `/home/cesar/bin/carga-segura ensayo-hefesto-academia-moodle-supabase -- bash tests/ensayo-restauracion.sh`
   Límite: base sintética (solo la tabla testigo en el esquema moodle); Moodle no se instala (asistente web).

   ```
   seeded_rows=1
   tables_after_drop=0
   restored_rows=1
   restored_files=<n> (moodledata)
   nonempty_rejected=1
   ```
   ````
   No crear `VALIDACION.txt`.
9. `git -C <repo> add -- tests/ensayo-restauracion.sh` (está sin rastrear; necesario antes de `commit --only`).
10. Commit (abajo).

**Tests de aceptación**
- Los 3 tests nuevos del paso 1: ROJOS hoy en HEAD (paso 2), verdes tras los pasos 3-5.
- Resto de `tests/backup_restore.bats` y `tests/env_example.bats`: regresión, verdes.
- Ensayo: exit 0 y salida con `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`, `nonempty_rejected=1`,
  `restored_files=[1-9][0-9]* (moodledata)`, `restored_digest` igual a `seeded_digest` y `files_digest_after` igual a
  `files_digest_before`.
- `VALIDACION.md` contiene las cinco líneas y cada una aparece también en `verificacion.txt` de este slug.

**Verificación** (en este orden, de a una):
1. `bash $S/verificar.sh integ-academia-moodle-supabase-r2 2 'bats tests/backup_restore.bats tests/env_example.bats'` → 0.
2. `bash $S/verificar.sh integ-academia-moodle-supabase-r2 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S style -x tests/ensayo-restauracion.sh && test "$(grep -vE "^[[:space:]]*#" tests/ensayo-restauracion.sh | grep -cE "scripts/(backup|check_backup|restore|restore_files)\.py")" -ge 4 && ! grep -qE "^[^#]*(pg_dump|pg_restore|mysqldump)" tests/ensayo-restauracion.sh && ! grep -qE "^[^#]*docker compose (build|up)( -d)?( --no-deps)?[[:space:]]*($|[;&|])" tests/ensayo-restauracion.sh && ! grep -qE "^[^#]*--build" tests/ensayo-restauracion.sh && git diff --quiet e578a2b -- sql/ && PYTHONDONTWRITEBYTECODE=1 python3 -c "import py_compile,glob;[py_compile.compile(f,doraise=True) for f in glob.glob(\"scripts/*.py\")]"'` → 0.
3. EN SEGUNDO PLANO: `bash $S/verificar.sh integ-academia-moodle-supabase-r2 2 'out=$(/home/cesar/bin/carga-segura ensayo-hefesto-academia-moodle-supabase -- bash tests/ensayo-restauracion.sh 2>&1); rc=$?; printf "%s\n" "$out"; [ "$rc" -eq 0 ] || exit 1; for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 nonempty_rejected=1; do grep -qx "$l" <<<"$out" || exit 1; done; grep -qE "^restored_files=[1-9][0-9]* \(moodledata\)$" <<<"$out" || exit 1; s=$(sed -n "s/^seeded_digest=//p" <<<"$out"); r=$(sed -n "s/^restored_digest=//p" <<<"$out"); b=$(sed -n "s/^files_digest_before=//p" <<<"$out"); a=$(sed -n "s/^files_digest_after=//p" <<<"$out"); [ -n "$s" ] && [ "$s" = "$r" ] && [ -n "$b" ] && [ "$b" = "$a" ]'` → 0.
4. `bash $S/verificar.sh integ-academia-moodle-supabase-r2 2 'bloque=$(grep -A12 "^## Ensayo de restauración 2026-12-10" VALIDACION.md) && for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 nonempty_rejected=1; do grep -qx "$l" <<<"$bloque" || exit 1; done; rf=$(grep -E "^restored_files=[1-9][0-9]* \(moodledata\)$" <<<"$bloque") && grep -qxF "$rf" .superpowers/minimax/integ-academia-moodle-supabase-r2/verificacion.txt'` → 0.

**Commit**: `git -C /home/cesar/ai-worktrees/hefesto-academia-moodle-supabase-integ commit --only -- scripts/kit.json scripts/restore_db.py compose.yaml tests/backup_restore.bats tests/ensayo-restauracion.sh VALIDACION.md -m 'Respaldo: vuelca y restaura el esquema moodle en la base de PGDATABASE, dbtools respeta DB_SSL y se agrega el ensayo real de restauración'`

## Tarea 3: Entrada de catálogo con el resultado real del ensayo

Archivos: `catalogo.yaml`, `tests/receta.bats`.

**Pasos**
1. Eliminar cualquier test que el stash haya añadido al final de `tests/receta.bats` (los posteriores a los 4 de `0290ef7`,
   `git show 8380ff3:tests/receta.bats`) y dejar al final EXACTAMENTE este test, con su texto literal:
   ```bash
   @test "catalogo.yaml declara software, licencia, receta, respaldo con ensayo y despliegue" {
     run python3 -c "
   import re, yaml
   d = yaml.safe_load(open('$RAIZ/catalogo.yaml'))
   m = re.search(r'restored_files=([1-9][0-9]*) \(moodledata\)', d['respaldo']['ensayo_resultado'])
   assert m
   assert ('restored_files=' + m.group(1) + ' (moodledata)') in open('$RAIZ/VALIDACION.md').read()
   assert d['software']['sha256'] == re.search(r'MOODLE_SHA256=([0-9a-f]{64})', open('$RAIZ/Dockerfile').read()).group(1)
   assert d['id'] == 'hefesto-academia-moodle-supabase'
   assert d['software']['nombre'] and d['software']['version'] and d['software']['licencia'] == 'GPL-3.0-or-later'
   assert d['kit']['licencia'] == 'MIT'
   assert d['receta']['compose'] == 'deploy/compose.yaml'
   assert d['respaldo']['ensayo'] == 'tests/ensayo-restauracion.sh'
   assert 'PENDIENTE' not in str(d['respaldo']['ensayo_resultado']) and 'restored_rows=1' in d['respaldo']['ensayo_resultado']
   assert d['despliegue']['estado'] == 'no-desplegado' and 'url' in d['despliegue'] and d['despliegue']['verificado']
   assert 'estado' not in d and 'url' not in d and 'recipe' not in d
   "
     [ "$status" -eq 0 ]
   }
   ```
2. Rojo sobre el working tree, ANTES de tocar `catalogo.yaml` (con `PENDIENTE` y sin `kit:` si viene del stash, o con la
   estructura vieja si no): `bash $S/verificar.sh integ-academia-moodle-supabase-r2 3 --rojo 'out=$(bats -f "catalogo.yaml declara" tests/receta.bats 2>&1); printf "%s\n" "$out"; ! grep -q "^not ok 1 catalogo.yaml declara" <<<"$out"'`
   (sale 1 —rojo correcto— solo si ese test existe y falla).
3. `catalogo.yaml` (estructura completa; conservar valores del stash donde coincidan):
   ```yaml
   id: hefesto-academia-moodle-supabase
   nombre: Moodle 5.3
   categoria: academia-lms
   software:
     nombre: Moodle
     version: "5.3"
     upstream: https://download.moodle.org/download.php/direct/stable503/moodle-5.3.tgz
     sha256: <el MOODLE_SHA256 del Dockerfile, copiado literal>
     licencia: GPL-3.0-or-later
     componentes:
       - nombre: PostgreSQL 17 (cliente dbtools, imagen fijada por digest)
         licencia: PostgreSQL
   kit:
     licencia: MIT
   licencia_nota: >-
     Software de terceros usado sin modificar, con su licencia y atribuciones
     intactas (Ley 17.336). Hefesto vende implementacion, alojamiento y soporte,
     no el software. La base es Supabase PostgreSQL dedicada y externa.
   receta:
     compose: deploy/compose.yaml
     instrucciones: deploy/README.md
     variables_ejemplo: deploy/.env.example
   respaldo:
     contrato: docs/CONTRATO-RESPALDO.md
     scripts: [scripts/backup.py, scripts/restore.py, scripts/restore_files.py, scripts/check_backup.py]
     frecuencia: "diario; conservar una copia cifrada fuera del VPS y probar restauración mensualmente."
     ensayo: tests/ensayo-restauracion.sh
     ensayo_resultado: "seeded_rows=1, tables_after_drop=0, restored_rows=1, restored_files=<n> (moodledata), nonempty_rejected=1; 2026-12-10"
     cubre: [esquema moodle de PostgreSQL, volumen moodledata]
   despliegue:
     plataforma: coolify
     estado: no-desplegado
     url: null
     verificado: "2026-12-06: proyecto hefesto en Coolify sin aplicaciones; alta manual pendiente"
   ```
   `<n>` = el valor real de la Tarea 2. Licencias: `head -1 LICENSE | grep -qx 'MIT License'` debe salir 0 (kit);
   `software.licencia` es la de Moodle upstream (GPL-3.0-or-later, `COPYING.txt` del tgz fijado por sha256), no la del kit.

**Tests de aceptación**
- «catalogo.yaml declara software, licencia, receta, respaldo con ensayo y despliegue»: ROJO antes del paso 3, verde después.
- Los 4 tests de la Tarea 1: regresión.

**Verificación**: `bash $S/verificar.sh integ-academia-moodle-supabase-r2 3 'head -1 LICENSE | grep -qx "MIT License" && out=$(bats tests/receta.bats) && printf "%s\n" "$out" && test "$(grep -c "^ok " <<<"$out")" -eq 5'` → 0.

**Commit**: `git -C /home/cesar/ai-worktrees/hefesto-academia-moodle-supabase-integ commit --only -- catalogo.yaml tests/receta.bats -m 'Catálogo: software y licencias, receta, respaldo con el resultado real del ensayo y estado de despliegue'`

## Tarea 4: CI (ya commiteada en 8380ff3: solo evidencia)

**Pasos**
1. No cambiar `.github/workflows/ci.yml` salvo que la verificación falle; si falla, corrección mínima y commit
   `CI: <qué arregla>` con `--only -- .github/workflows/ci.yml`.

**Tests de aceptación** (regresión): el YAML parsea; contiene `fetch-depth: 0`, `bash -n`, el render de `deploy/compose.yaml`
y gitleaks; gitleaks local limpio.

**Verificación**
`bash $S/verificar.sh integ-academia-moodle-supabase-r2 4 'python3 -c "import yaml;yaml.safe_load(open(\".github/workflows/ci.yml\"))" && grep -q "fetch-depth: 0" .github/workflows/ci.yml && grep -q "bash -n" .github/workflows/ci.yml && grep -q "deploy/compose.yaml" .github/workflows/ci.yml && grep -q "gitleaks" .github/workflows/ci.yml && gitleaks detect --source . --no-banner --redact'` → 0.

**Commit**: ninguno si no hubo cambios.

## Tarea final

Con todo commiteado (`git status --porcelain` vacío; `.superpowers/` está ignorado), desde la raíz, cada uno en su entrada:
1. `bash $S/verificar.sh integ-academia-moodle-supabase-r2 final 'bats tests/'` → 0.
2. `bash $S/verificar.sh integ-academia-moodle-supabase-r2 final 'shellcheck -S style -x $(find scripts tests -type f \( -name "*.sh" -o -name "*.bash" \))'` → 0.
3. `bash $S/verificar.sh integ-academia-moodle-supabase-r2 final 'PYTHONDONTWRITEBYTECODE=1 python3 -c "import py_compile,glob;[py_compile.compile(f,doraise=True) for f in glob.glob(\"scripts/*.py\")]"'` → 0.
4. `bash $S/verificar.sh integ-academia-moodle-supabase-r2 final 'red-team-fuzzer .'` → 0.
5. `bash $S/verificar.sh integ-academia-moodle-supabase-r2 final 'universal-pattern-detector --with-semgrep .'` → 0 (solo
   cubre los `.py`; los `.bats` no pasan por shellcheck, los cubren la ejecución de bats del paso 1 y la CI).
6. Remota, la registra el ARQUITECTO tras push y PR (no el constructor):
   `bash $S/verificar.sh integ-academia-moodle-supabase-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-academia-moodle-supabase'` → 0
   (ruta absoluta: `verificar.sh` corre el comando con `bash -c` y `S` no está exportada).
Salida 1 de un escáner = hallazgo alto: se corrige en la tarea que lo originó y se repiten 4 y 5. No se excluye nada.

## Fuera de alcance

- Modificar Moodle, sus versiones o la imagen base; el bundle del portal; otros kits; `~/Dev/personal/mvp`.
- Desplegar en Coolify o llamar a su API.
- Push, PR, merge, release o tag (los hace el arquitecto tras APROBADO).
- `.env` reales, `.githooks`, configuración de hooks, el arnés.
- El slug anterior `integ-academia-moodle-supabase` y su `verificacion.txt`.

## Respuesta a la crítica (ronda 1, opus, 2026-12-10)

1-2. El crítico vio el árbol en `e578a2b` porque se sella en HEAD separado a propósito (nota al inicio). Corregido: Paso 0
obligatorio en «Reglas para el constructor» (switch + comprobación de `8380ff3` + `stash pop`), y las Tareas 2 y 3
especifican todo el cambio (diffs, tests completos, requisitos verificables del ensayo, `catalogo.yaml` completo).
3. Licencias: `software.licencia: GPL-3.0-or-later` (Moodle) y `kit.licencia: MIT` comprobada con `head -1 LICENSE`.
4. Digests de fila y de árbol de archivos antes/después, comparados en la verificación 3.
5. La verificación 4 itera las cinco líneas y cruza `restored_files` con `verificacion.txt`.
6. Rojo de la Tarea 3 sobre el working tree, después de escribir el test y antes de tocar `catalogo.yaml`.
7. Rojos exigen `not ok` con el nombre exacto y el número exacto de fallos.
8. Afirmación sobre `.bats` corregida en el paso 5 de la Tarea final.
9. `compose.yaml:55` igualado a `web` con test bats (Tarea 2, pasos 1 y 5).
10. El ensayo se lanza siempre con `run_in_background: true`.
11. `git add` como paso 9 numerado antes del commit.

## Respuesta a la crítica (ronda 2, opus, 2026-12-10)

1. `.env` del ensayo completo y cerrado (6 claves, `MOODLE_URL` incluida); `POSTGRES_PASSWORD` solo en el override.
2. Paso 0 sin `stash pop` a ciegas: busca por mensaje, exige exactamente 1 coincidencia, `apply` + `drop` por referencia.
3. `cron` del override con la imagen del ensayo y `profiles: [nunca]`; build/up siempre nombrando servicio; grep en la
   verificación 2 que prohíbe `build`/`up` sin servicio y `--build`.
4. Tareas 2 y 3: se eliminan los tests añadidos por el stash y quedan exactamente los del plan, con texto literal.
5. TLS `verify-full` con CA desechable en `certs/supabase-ca.crt` de la copia; prohibido bajar el modo.
6. Vaciado del volumen con el comando exacto; prohibido `docker volume rm`.
7. Verificación 3 imprime la salida antes de evaluar el código de salida (`2>&1; rc=$?`).
8. Ruta absoluta para `ci-github.sh`; la Tarea 1 imprime la salida de bats aunque falle.
9. El test de catálogo cruza `restored_files` con `VALIDACION.md` y `sha256` con `Dockerfile:9`.
10. SQL aplicado desde copia temporal 0600 por stdin; prohibido editar `sql/`; `git diff --quiet e578a2b -- sql/` en la
    verificación 2.

## Correcciones obligatorias de la crítica ronda 3 (opus, 2026-12-10; mandan sobre el texto de arriba)

1. El ensayo hace `cd "$TMP/kit"` y llama solo `python3 "$TMP/kit/scripts/<x>.py"` (los scripts hacen `os.chdir(ROOT)` y
   leen `ROOT/.env`: `backup.py:26-27,66,111`, `restore_db.py:26-27`, `restore_files.py:21-22`). `export
   COMPOSE_PROJECT_NAME=ensayo-academia-${ID}` y `unset COMPOSE_FILE COMPOSE_PROFILES`. Verificación 2 añade
   `grep -qE "^[^#]*export COMPOSE_PROJECT_NAME=ensayo-academia-" tests/ensayo-restauracion.sh && grep -qE "^[^#]*cd \"\\$" tests/ensayo-restauracion.sh`;
   el ensayo comprueba al final que no apareció nada nuevo en `<repo>/backups`, `<repo>/logs` ni `<repo>/restore-report.json`.
2. `ID=$$` al inicio; el override se genera con heredoc SIN comillas usando `${ID}`; antes del build,
   `docker compose config --images | grep -qx "ensayo-academia-web-${ID}:5.3"`.
3. `pgensayo`: material TLS montado en `/tls:ro` y `entrypoint: ["sh","-c","install -o postgres -g postgres -m 0600 /tls/server.key /var/lib/postgresql/server.key && install -o postgres -g postgres -m 0644 /tls/server.crt /var/lib/postgresql/server.crt && exec docker-entrypoint.sh postgres -c ssl=on -c ssl_cert_file=/var/lib/postgresql/server.crt -c ssl_key_file=/var/lib/postgresql/server.key"]`.
4. `ca.key`, `server.key` y `server.crt` en `$TMP/tls/`, fuera de `certs/`; en `certs/` de la copia solo `supabase-ca.crt`.
5. `AGE_RECIPIENTE` se exporta solo si `command -v age && command -v age-keygen`; si no, `unset AGE_RECIPIENTE`
   (`backup.py:104-110` sale 5 sin `age`). La clave privada en `$TMP`, 0600, nunca impresa.
6. Verificación de la Tarea 3: `head -1 LICENSE | grep -qx "MIT License" && { out=$(bats tests/receta.bats 2>&1); printf "%s\n" "$out"; } && test "$(grep -c "^ok " <<<"$out")" -eq 5 && ! grep -q "^not ok" <<<"$out"`.
7. `$RAIZ` lo exporta `tests/ayudante.bash:7` (`load ayudante`); no redefinirlo.
8. La clave del ensayo nunca en argv: el reemplazo en la copia de `sql/01-supabase.sql` se hace con `python3 -c` leyendo la
   clave de `os.environ`.

PLAN_LISTO
