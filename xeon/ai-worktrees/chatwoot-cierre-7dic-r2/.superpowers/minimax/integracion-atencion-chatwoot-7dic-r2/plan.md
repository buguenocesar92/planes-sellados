# Plan integracion-atencion-chatwoot-7dic-r2 — traer sobre develop el cierre del 7/8-dic del kit Chatwoot y probarlo de verdad

Entidad: **Hefesto** (`Hefesto-spa/hefesto-atencion-chatwoot-supabase`). Worktree NUEVO
`/home/cesar/ai-worktrees/chatwoot-cierre-7dic-r2`, rama `feature/cierre-atencion-chatwoot-r2`, creada el 2026-12-10
desde `origin/develop` = `e4db5e43`. La base sellada es ese commit: `revisar` ve el diff completo del cierre.
Constructor: `implementador-tdd` (Claude Sonnet). Crítica: Opus. Revisión: Claude (`ARQUITECTO_CADENA=claude`).
Excepción a la cadena global (`copilot,codex,claude,claude-api,minimax`, MiniMax construye): decisión de César del
2026-12-10 («cerrar todos los planes de muni y Hefesto solo con Claude Opus 5.5 y modelos más baratos»; MiniMax sin
cuota ese día). Opus critica y revisa; `implementador-tdd` (Sonnet) construye. Por ser zona sensible, `confirmar` lo da
una casa distinta de Claude (Copilot o Codex, cuando tengan cuota); sin esa confirmación no hay push.

## Datos de cliente: no

Todo es sintético (secretos aleatorios efímeros, una fila sembrada por el ensayo).

## Diagnóstico (medido el 2026-12-10)

- La rama vieja `feature/minimax-integracion-atencion-7dic` (worktree `/home/cesar/ai-worktrees/hefesto-atencion-chatwoot-cierre-7dic`)
  tiene 6 commits sobre `e4db5e43` (`git rev-list --left-right --count origin/develop...HEAD` → `0 6`), construidos con el
  plan sellado `integracion-atencion-chatwoot-7dic` (crítica **omitida**, `critico-plan.txt` = `omitida`) y **nunca
  revisados** (no hay `revision-*.md` en el estado). Commits y archivos (`git show --name-only`):
  - `f11e254` contrato de variables: `.env.example`, `scripts/check-env.py`, `scripts/kit.json`, `tests/ayudante.bash`, `tests/env_example.bats`;
  - `0636dca` filtro del TOC (`COMMENT - SCHEMA public`): `scripts/restore_db.py`, `tests/backup_restore.bats`;
  - `b786ab6` sha256 por pieza en el manifiesto: `deploy/README.md`, `scripts/backup.py`, `scripts/check_backup.py`, `tests/backup_restore.bats`;
  - `089b182` extracción acotada (`kit_piezas`): `scripts/check-env.py`, `scripts/kit_piezas.py`, `scripts/restore.py`, `scripts/restore_db.py`, `tests/backup_restore.bats`;
  - `f153448` catálogo honesto + ensayo e2e: `catalogo.yaml`, `deploy/README.md`, `tests/catalogo.bats`, `tests/ensayo-e2e.sh`;
  - `ab2a933` ruff limpio: `scripts/backup.py`, `scripts/configure.py`, `scripts/restore.py` (solo modo), `scripts/restore_db.py`.
- Evidencia vieja (`.superpowers/minimax/integracion-atencion-chatwoot-7dic/verificacion.txt`, coincide con su espejo):
  verdes de las Tareas 1, 2, 3 y 6 y de la verificación final (`bats tests/` + shellcheck + ruff + compose config), pero
  **sin** `red-team-fuzzer` ni `universal-pattern-detector`, **sin** ningún registro de la Tarea 5 (ensayo real) y la
  Tarea 4 cancelada (refutada). La compuerta de entrega la rechazaría («Tarea 4 sin verificación en verde», escáneres).
- **`catalogo.yaml` afirma un ensayo que no tiene evidencia**: `f153448` escribe `respaldo.ultimo_ensayo.fecha: 2026-12-08`
  y «ensayo real … restauración … con el web del destino sano», pero ningún `verificar.sh` registró `bash tests/ensayo-e2e.sh`,
  y el worktree viejo tiene un cambio SIN commitear en `tests/ensayo-e2e.sh` (`git diff`): agrega `chmod 755 "$dir/initdb"`
  después de `chmod 600 "$dir/.env"` (línea ~136) y `chmod 644 "$dir/initdb/01-kit.sql"` después del heredoc `SQL`
  (línea ~153), con el comentario «El initdb lo lee el usuario postgres del contenedor: necesita permiso de lectura para
  el otro (umask 077 lo deja en 600).». Es decir: el ensayo, tal como está commiteado, falla por permisos. Este plan
  lo corrige, lo corre de verdad y solo entonces el catálogo puede afirmarlo.
- En develop existen `tests/ayudante.bash`, `tests/backup_restore.bats` (12 tests), `tests/env_example.bats` y `tests/stubs/`;
  `tests/catalogo.bats` y `tests/ensayo-e2e.sh` no existen. La CI (`.github/workflows/ci.yml:15-40`) corre shellcheck,
  `docker compose config`, `bats tests/` y la búsqueda de secretos; no corre el ensayo e2e (fuera de alcance, por minutos).
- Herramientas locales: `bats`, `shellcheck`, `ruff` (`~/.local/bin/ruff`) y `docker` presentes.

## Zona sensible: sí

El diff toca `.env.example` (`f11e254`) y `deploy/README.md` (`b786ab6`, `f153448`), que casan con
`zonas-sensibles.txt` de la skill. Con `ARQUITECTO_CADENA=claude` la aprobación de `revisar` queda **provisional** y
exige `confirmar` de otra casa. Push y PR solo tras `confirmar` con salida 0; mientras no exista, la rama queda local
y aprobada provisionalmente (el arquitecto lo reporta como bloqueo, no publica).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: se integran correcciones de causa ya escritas (filtro del TOC,
  digest por pieza, extracción acotada) y un script de ensayo; no hay tres casos ni acoplamiento probado que lo pidan.

## Reglas para el constructor

- `<wt>` = `/home/cesar/ai-worktrees/chatwoot-cierre-7dic-r2`; `<viejo>` = `/home/cesar/ai-worktrees/hefesto-atencion-chatwoot-cierre-7dic`.
  Siempre `git -C <wt>`; nunca `cd` (un hook lo bloquea): para correr algo en el worktree, `env -C <wt> …`.
- `V` = `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh integracion-atencion-chatwoot-7dic-r2`.
  Toda verificación con `env -C <wt> $V <N|final> [--rojo] '<cmd>'`. `verificacion.txt` lo escribe SOLO `verificar.sh`.
  Si su último bloque es un `inicio` sin `fin`: `bloqueo.md` y PARAR.
- TDD: el `--rojo` de cada tarea va ANTES del cherry-pick; el verde, después. En las Tareas 1 a 3 el rojo y el verde
  son los comandos literales de su bloque «Verificación» (el rojo además exige la causa: el número exacto de `not ok`).
  Excepción: en la Tarea 4 el rojo y el verde son los comandos literales de sus pasos 1 y 3 (el rojo es un envoltorio
  con `grep` de la causa; el verde es `bash tests/ensayo-e2e.sh` a secas). Nunca registres el envoltorio como verde.
- La compuerta agrupa por par (tarea, comando): un comando normal que salga ≠ 0 en una tarea queda rojo para siempre.
  No registres nada normal que esperes que falle; para eso está `--rojo`.
- Commits: los de `git cherry-pick -x` (mensaje original + `cherry picked from`). Commits propios, en español y sin
  atribución a IA: `git -C <wt> -c core.fsmonitor=false commit --only -m "<mensaje literal del plan>" -- <rutas>`.
- Prohibido: `--no-verify`, `*_OMITIR`, `git stash`, `git reset --hard`, push, `gh`, leer `.env` reales o `~/.config`,
  subir `CARGA_MAX`. Docker SOLO en la Tarea 4 y dentro del alcance de «## Docker permitido».
- Si un cherry-pick da conflicto: `git -C <wt> cherry-pick --abort`, `bloqueo.md` con la salida y PARAR.
- Si un test de aceptación es contradictorio (con el código o con otro test), **parar y reportarlo** en `bloqueo.md`;
  no se cambia un test para que pase.

## Tarea 1 — Contrato de variables (cherry-pick de `f11e254`)

**Pasos**
1. Rojo: `git -C <wt> checkout f11e254 -- tests/env_example.bats tests/ayudante.bash`; correr el rojo (abajo). Falla
   porque `scripts/check-env.py` de develop no tiene el modo que rechaza variables no declaradas por la receta ni acepta
   un `.env` real sin `DB_HOST`/`DB_PASSWORD` (Diagnóstico (2) del plan viejo).
2. Devolver los tests: `git -C <wt> checkout HEAD -- tests/env_example.bats tests/ayudante.bash`; `git -C <wt> status --short` vacío.
3. `git -C <wt> cherry-pick -x f11e254`.
4. Verdes (abajo).

**Tests de aceptación** (`tests/env_example.bats` de `f11e254`, 9 casos; los nuevos son rojos hoy):
«check-env.py en modo real acepta un .env sin DB_HOST ni DB_PASSWORD», «check-env.py en modo ejemplo rechaza una
variable que la receta no declara», «check-env.py en modo ejemplo avisa si la receta no declara una variable del
compose»; regresión: «existe .env.example», «todo placeholder del compose aparece en .env.example», «ningun valor del
ejemplo parece una credencial real», «ningun valor del ejemplo es una palabra debil», «las claves sensibles del kit usan
marcadores, no valores», «check-env.py en modo ejemplo aprueba el .env.example».

**Verificación** (rojo medido por el arquitecto el 2026-12-10 sobre una copia de `e4db5e43` con los tests de
`f11e254`: `1..9`, 6 `ok` y exactamente 3 `not ok`, los casos 7, 8 y 9 de la lista de arriba; si el número de
`not ok` no es 3, el rojo no se cumple: `bloqueo.md` y PARAR)
```
env -C <wt> $V 1 --rojo 'out="$(bats tests/env_example.bats)"; printf "%s\n" "$out"; test "$(grep -c "^not ok" <<<"$out")" -eq 3 && exit 1; exit 0'
env -C <wt> $V 1 'bats tests/env_example.bats'
env -C <wt> $V 1 'test "$(grep -c "^@test" tests/env_example.bats)" -eq 9'
env -C <wt> $V 1 'bats tests/backup_restore.bats'
```

**Commit**: el del cherry-pick.

## Tarea 2 — Respaldo y restauración: TOC, digest por pieza y extracción acotada (cherry-pick de `0636dca`, `b786ab6`, `089b182`)

**Pasos**
1. Rojo: `git -C <wt> checkout 089b182 -- tests/backup_restore.bats`; correr el rojo (abajo). Falla porque develop no
   tiene `entradas_del_toc` en `scripts/restore_db.py`, ni `piezas` con digest en `scripts/backup.py`/`check_backup.py`,
   ni `scripts/kit_piezas.py`.
2. Devolver el test: `git -C <wt> checkout HEAD -- tests/backup_restore.bats`; árbol limpio.
3. `git -C <wt> cherry-pick -x 0636dca b786ab6 089b182`.
4. Verdes (abajo).

**Tests de aceptación** (`tests/backup_restore.bats` de `089b182`, 19 casos: 12 de develop como regresión + 7 nuevos,
rojos hoy). Los 7 nuevos, con su nombre exacto (`089b182:tests/backup_restore.bats`):
«el filtro del TOC deja fuera el esquema public y su comentario» (:153), «el manifiesto declara el sha256 de cada
pieza y coincide con el tar» (:173), «check_backup.py rechaza un manifiesto que no declara una pieza exigida» (:194),
«check_backup.py rechaza el digest alterado de una pieza» (:209), «kit_piezas rechaza una ruta con .. y una ruta
absoluta» (:224), «kit_piezas extrae solo las piezas pedidas y rechaza una pieza no declarada» (:251) y
«restore_db.py rechaza un respaldo con una pieza no declarada» (:287).

**Verificación** (rojo medido por el arquitecto el 2026-12-10 sobre una copia de `e4db5e43` + el diff de `f11e254` (la
base real tras la Tarea 1; `tests/ayudante.bash` ya sin `DB_HOST`/`DB_PASSWORD`) con el test de `089b182`: `1..19`, 12 `ok` y exactamente 7 `not ok`, los casos 13 a 19 = los 7 nuevos; si el número de `not ok` no
es 7: `bloqueo.md` y PARAR)
```
env -C <wt> $V 2 --rojo 'out="$(bats tests/backup_restore.bats)"; printf "%s\n" "$out"; test "$(grep -c "^not ok" <<<"$out")" -eq 7 && exit 1; exit 0'
env -C <wt> $V 2 'bats tests/backup_restore.bats'
env -C <wt> $V 2 'bash -c "test \$(grep -c ^@test tests/backup_restore.bats) = 19"'
env -C <wt> $V 2 'bats tests/env_example.bats'
```

**Commit**: los tres del cherry-pick.

## Tarea 3 — Catálogo, ensayo y lint (cherry-pick de `f153448` y `ab2a933`)

**Pasos**
1. Rojo: `git -C <wt> checkout f153448 -- tests/catalogo.bats`; correr el rojo (abajo): falla porque `catalogo.yaml`
   de develop dice `coolify.verificado: true` (`catalogo.yaml:32`) y no menciona el `401` que pide el caso 1. Los casos
   2 y 3 ya pasan hoy (develop declara las 3 piezas en `:44-46` y `ultimo_ensayo` en `:49-51`): medido por el
   arquitecto el 2026-12-10 sobre una copia de `e4db5e43` con el test de `f153448`: `not ok 1`, `ok 2`, `ok 3`. Si el
   rojo no es exactamente 1 `not ok` y ese es el caso 1: `bloqueo.md` y PARAR. Luego
   `git -C <wt> rm -qf tests/catalogo.bats` (lo saca del índice y del árbol; el cherry-pick lo vuelve a crear).
   `git -C <wt> status --short` vacío.
2. `git -C <wt> cherry-pick -x f153448 ab2a933`.
3. Verdes (abajo).

**Tests de aceptación**
- ROJO hoy / verde después: `tests/catalogo.bats` («el catalogo declara el estado de despliegue sin afirmar una
  verificacion pendiente», «el catalogo declara exactamente las mismas piezas que el kit», «el catalogo declara el
  ultimo ensayo con fecha y resultado»).
- Verde: `ruff check scripts/` sin hallazgos; shellcheck de scripts, ops y tests (incluye `tests/ensayo-e2e.sh`);
  `python3 -m py_compile scripts/*.py`.

**Verificación**
```
env -C <wt> $V 3 --rojo 'out="$(bats tests/catalogo.bats)"; printf "%s\n" "$out"; test "$(grep -c "^not ok" <<<"$out")" -eq 1 && grep -q "^not ok 1 el catalogo declara el estado de despliegue" <<<"$out" && exit 1; exit 0'
env -C <wt> $V 3 'bats tests/catalogo.bats'
env -C <wt> $V 3 'ruff check scripts/'
env -C <wt> $V 3 'bash -c "shellcheck -S style -x \$(find scripts ops tests -type f \( -name \"*.sh\" -o -name \"*.bash\" \)) && python3 -m py_compile scripts/*.py"'
env -C <wt> $V 3 'red-team-fuzzer --base e4db5e43 .'
env -C <wt> $V 3 'universal-pattern-detector --with-semgrep --base e4db5e43 .'
```
Los dos escáneres van aquí, antes de la Tarea 4 (Docker), porque `tests/ensayo-e2e.sh` trae claves sintéticas
literales (`:143`, `:160`, `:202`). Medido por el arquitecto el 2026-12-10 sobre la rama vieja (mismos 6 commits más
las 4 líneas de la Tarea 4): `red-team-fuzzer --base e4db5e43 .` → «16 archivos analizados · 0 ALTO, 0 MEDIO», salida 0;
`universal-pattern-detector --with-semgrep --base e4db5e43 .` → salida 0 (solo sugerencias de patrón, no hallazgos).
Si cualquiera sale 1: `bloqueo.md` con el hallazgo y PARAR antes de la Tarea 4; el arquitecto decide (parametrizar
las claves o excluirlas de forma explícita), no el constructor.
Gitleaks (lo corre la CI, `.github/workflows/ci.yml:39-41`): medido por el arquitecto el 2026-12-10 con
`gitleaks detect --source <viejo> --no-banner --redact` con la MISMA versión que la CI, gitleaks 8.21.2 (binario
oficial `gitleaks_8.21.2_linux_x64.tar.gz`, sha256 `5bc41815…16e3ba` igual al de `gitleaks_8.21.2_checksums.txt`),
con el `.gitleaks.toml` del repo, sobre la rama vieja, que contiene los 6 commits: «52 commits scanned · no leaks
found», salida 0; y sobre `<wt>` en `e4db5e43`: «no leaks found». (Con 8.30.1 local, el mismo resultado.) El constructor no corre
gitleaks por Docker; si `ci-github.sh` lo marca después del push: `bloqueo.md` y re-plan `-r3`.

**Commit**: los dos del cherry-pick.

## Tarea 4 — El ensayo real corre de verdad (permisos del initdb) y el catálogo dice la fecha observada

**Reglas de ejecución de esta tarea (obligatorias)**
- El ensayo dura más de 10 min (espera de PostgreSQL hasta 600 s, migraciones de Chatwoot, espera del web 300 s, dos
  veces). Todo `verificar.sh` que corra `tests/ensayo-e2e.sh` se lanza **en segundo plano** (`run_in_background: true`
  del Bash, o `nohup … > <archivo> 2>&1 &`), **nunca en primer plano**, y no se lanza ningún otro comando de esta tarea
  hasta que el último bloque de `verificacion.txt` sea su `### VERIFICAR fin`. Si una llamada lo corta y queda un
  `inicio` sin `fin`: `bloqueo.md` y PARAR.
- Mientras corre, el ÚNICO comando permitido es este sondeo, que no se registra:
  `sleep 60; tail -n 3 <wt>/.superpowers/minimax/integracion-atencion-chatwoot-7dic-r2/verificacion.txt`.
  El resultado se lee SOLO de la última marca de ese archivo (el código de salida de un `nohup … &` se pierde):
  - el rojo del paso 1 se cumple si y solo si la última marca es exactamente `### VERIFICAR fin tarea=4 rojo=1 exit=1`;
    con `### VERIFICAR fin tarea=4 rojo=1 exit=0` se aplica la rama de bloqueo del paso 1;
  - el verde del paso 3 se cumple si y solo si la última marca es exactamente `### VERIFICAR fin tarea=4 rojo=0 exit=0`;
    cualquier otro `exit=` es «el verde salió ≠ 0».
- Antes del rojo y antes del verde, comprobar que no hay restos de otra corrida (el script usa nombres de proyecto
  fijos y su limpieza hace `down -v`):
  `docker ps -a --filter label=com.docker.compose.project=hefesto-ensayo-origen -q` y lo mismo con
  `hefesto-ensayo-destino`, y `docker volume ls -q --filter label=com.docker.compose.project=hefesto-ensayo-origen`
  (y `-destino`), `docker network ls -q --filter label=com.docker.compose.project=hefesto-ensayo-origen` (y
  `-destino`) vacíos, y ninguna red del host con las subredes fijas del ensayo (`tests/ensayo-e2e.sh:41-44`):
  `docker network inspect $(docker network ls -q) --format '{{range .IPAM.Config}}{{.Subnet}} {{end}}' | grep -E '10\.246\.1[01]\.'`
  sin coincidencias (una red ocupada hace morir `dco … up -d` por `set -e` sin imprimir `FALLO:`). Si alguno imprime
  algo: `bloqueo.md` y PARAR, **sin limpiar a mano**.

**Pasos**
1. Rojo, con la causa exigida (el `initdb` en 700/600 por el `umask 077` no lo puede leer el usuario `postgres` del
   contenedor: o PostgreSQL no queda sano, o el rol del kit no existe y falla `prepare`):
   ```
   env -C <wt> $V 4 --rojo 'bash -c "out=\$(bash tests/ensayo-e2e.sh 2>&1); printf \"%s\n\" \"\$out\"; printf \"%s\" \"\$out\" | grep -qE \"FALLO: (el PostgreSQL del origen no quedo healthy|prepare fallo)\" && exit 1; exit 0"'
   ```
   Si `verificar.sh` reporta que el rojo no se cumplió (el comando salió 0): si la salida contiene `ENSAYO OK`, escribe
   en `bloqueo.md` «el defecto no se reproduce en este host» con la salida y PARA (el arquitecto decide si la Tarea 4
   sigue siendo necesaria; no edites sin rojo); si no, el ensayo falló por otra causa (puerto, subred, `docker pull`
   o daemon): `bloqueo.md` con la salida y PARAR.
2. Editar `tests/ensayo-e2e.sh` con EXACTAMENTE estas tres inserciones (las dos primeras son las de
   `git -C <viejo> diff -- tests/ensayo-e2e.sh`; la tercera la añade este plan, crítica ronda 2, objeción 6):
   - después de la línea `  chmod 600 "$dir/.env"`:
     ```
       # El initdb lo lee el usuario postgres del contenedor: necesita permiso de
       # lectura para el otro (umask 077 lo deja en 600).
       chmod 755 "$dir/initdb"
     ```
   - después de la línea `SQL` que cierra el heredoc de `"$dir/initdb/01-kit.sql"`:
     ```
       chmod 644 "$dir/initdb/01-kit.sql"
     ```
   - después de la línea `  cp "$RAIZ/compose.yaml" "$RAIZ/compose.bootstrap.yaml" "$dir/"` (antes de `  umask 077`;
     el `umask 077` de la primera llamada sigue activo en la segunda, la del destino, y deja `ops/`, que se monta en
     `/opt/hefesto:ro` y de donde salen `start.sh` y `health.rb` (`compose.yaml:40,64,70`), en 700/600; si el usuario
     de la imagen de Chatwoot no es root, el web del destino no arrancaría por otra causa de permisos):
     ```
       # Lo montado en los contenedores lo lee su usuario, que puede no ser root.
       chmod -R go+rX "$dir/scripts" "$dir/ops" "$dir/certs"
     ```
   El rojo del paso 1 solo reproduce el `01-kit.sql` en 600 del origen (en la primera llamada a `preparar_proyecto`,
   `mkdir -p "$dir/initdb"` y los `cp -R` corren antes del `umask 077`); el `chmod 755` del initdb y el `chmod -R
   go+rX` son preventivos para el destino y los cubre solo el verde del paso 3.
   Las líneas del script van con DOS espacios de sangría (la del cuerpo de `preparar_proyecto`), no con la sangría de
   este Markdown. Resultado exigido (verificación de este paso, sin depender de números de línea):
   ```
   env -C <wt> $V 4 'f=tests/ensayo-e2e.sh; grep -qxF "  chmod 755 \"\$dir/initdb\"" $f && grep -qxF "  chmod 644 \"\$dir/initdb/01-kit.sql\"" $f && grep -qxF "  chmod -R go+rX \"\$dir/scripts\" \"\$dir/ops\" \"\$dir/certs\"" $f && test "$(git diff --numstat f153448 -- $f | cut -f1,2)" = "$(printf "6\t0")"'
   env -C <wt> $V 4 'awk '\''/^  chmod 600 "\$dir\/.env"$/{a=NR} /^  chmod 755 "\$dir\/initdb"$/{b=NR} /^SQL$/{s=NR} /^  chmod 644 "\$dir\/initdb\/01-kit.sql"$/{c=NR} /^  cp "\$RAIZ\/compose.yaml"/{p=NR} /^  chmod -R go\+rX/{r=NR} /^  umask 077$/{u=NR} END{exit !(a<b && s<c && c==s+1 && p<r && r<u)}'\'' tests/ensayo-e2e.sh'
   ```
   (la segunda línea comprueba el ORDEN: `chmod 755` después del `chmod 600` del `.env`, `chmod 644` justo después del
   `SQL` que cierra el heredoc, y `chmod -R` entre el `cp` del compose y el `umask 077`.)
   (`verificar.sh` corre el comando con `bash -c`: dentro, `\"` es una comilla y `\$` un `$` literal, así que cada
   `grep -qxF` busca la línea exacta con dos espacios; el `numstat` contra `f153448` exige 6 líneas añadidas — 2+1 de
   la primera inserción, 1 de la segunda, 1+1 de la tercera — y 0 borradas.) Antes de registrarlo, córrelo SIN `verificar.sh`
   (`env -C <wt> bash -c '<el mismo comando>'`) y corrige la edición (nunca el comando) hasta que salga 0; solo
   entonces regístralo con `verificar.sh` (un registro normal ≠ 0 dejaría el par en rojo). Va antes del verde del paso 3.
3. Verde (en segundo plano, regla de arriba): `env -C <wt> $V 4 'bash tests/ensayo-e2e.sh'` → exit 0 (respaldo →
   `check_backup.py` → restauración sobre base y volúmenes nuevos → web del destino sano, fila y adjunto recuperados).
   Antes del verde, comprobaciones previas SIN `verificar.sh` (no se registran): `docker pull` de las cuatro imágenes de
   «## Docker permitido» (todas salen 0) y `ss -ltn '( sport = :3999 or sport = :3998 )'` sin filas de datos (solo la
   cabecera). Si alguna falla: `bloqueo.md` y PARAR sin lanzar el verde.
   Si el verde sale ≠ 0: `bloqueo.md` con las últimas 80 líneas de su salida (el script no imprime secretos) y PARAR,
   **sin reintentar**: la compuerta deja ese par (Tarea 4, comando) en rojo para siempre (`comprobar-entrega.sh:143-150`),
   así que el slug ya no sirve para la Tarea 4 y la salida es un re-plan `-r3` del arquitecto.
   **No** se toca `catalogo.yaml` si el ensayo no pasó.
4. Registrar el digest de la imagen sin fijar que usó el ensayo:
   `env -C <wt> $V 4 'docker image inspect --format "{{index .RepoDigests 0}}" pgvector/pgvector:pg17'`.
5. Solo con el verde: en `catalogo.yaml`, `respaldo.ultimo_ensayo.fecha` pasa a la fecha de la marca que el propio
   ensayo imprimió al terminar, `[AAAA-MM-DDThh:mm:ss±hh:mm] ENSAYO OK: …` (`tests/ensayo-e2e.sh:50` y `:273`), que
   `verificar.sh` dejó en `verificacion.txt`: los 10 primeros caracteres tras el `[` de la ÚLTIMA línea `ENSAYO OK`.
   No uses `date +%F`. `resultado` y `comando` quedan como están.
6. `bats tests/` completo, shellcheck del script y la fecha anclada a `ultimo_ensayo` (abajo).
7. Commit con el mensaje literal:
   `El ensayo real corre: el initdb del ensayo es legible para postgres y el catálogo fecha la corrida observada`
   y las rutas `tests/ensayo-e2e.sh catalogo.yaml`.

**Tests de aceptación**
- ROJO hoy: el ensayo falla por la causa del initdb (comando del paso 1).
- Verde: `bash tests/ensayo-e2e.sh` → 0.
- Verde: `bats tests/` y shellcheck de `tests/ensayo-e2e.sh` (regresión; `catalogo.bats` **no** prueba la fecha del
  ensayo: su `fecha:` también la cumple `coolify.fecha`).
- Verde: la línea siguiente a `ultimo_ensayo:` en `catalogo.yaml` es `    fecha: <fecha de la marca ENSAYO OK>`
  (única prueba de la fecha).

**Verificación** (además de los pasos 1, 3 y 4)
```
env -C <wt> $V 4 'bash -c "bats tests/ && shellcheck -S style -x tests/ensayo-e2e.sh"'
env -C <wt> $V 4 'd="$(grep -oE "^\[[0-9]{4}-[0-9]{2}-[0-9]{2}T[^]]*\] ENSAYO OK" .superpowers/minimax/integracion-atencion-chatwoot-7dic-r2/verificacion.txt | tail -1 | cut -c2-11)"; test -n "$d" && grep -A1 "ultimo_ensayo:" catalogo.yaml | grep -qx "    fecha: $d"'
```

**Commit**: el del paso 7.

## Tarea final

```
env -C <wt> $V final 'bash -c "bats tests/ && shellcheck -S style -x \$(find scripts ops tests -type f \( -name \"*.sh\" -o -name \"*.bash\" \)) && python3 -m py_compile scripts/*.py && ruff check scripts/"'
env -C <wt> $V final 'bash -c "docker compose --env-file .env.example -f compose.yaml config -q && docker compose --env-file .env.example -f compose.yaml -f compose.bootstrap.yaml config -q"'
env -C <wt> $V final 'bash -c "set -euo pipefail; t=\$(mktemp); trap \"rm -f \$t\" EXIT; sed -E \"s/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*\$/\\1__PLACEHOLDER__/\" deploy/.env.example > \$t; docker compose --env-file \$t -f deploy/compose.yaml config -q"'
env -C <wt> $V final 'git diff --check e4db5e43 HEAD'
env -C <wt> $V final 'bash -c "test -z \"\$(git ls-files .superpowers)\" && test -z \"\$(git status --porcelain)\""'
env -C <wt> $V final 'bash -c "! git log --format=%B e4db5e43..HEAD | grep -qiE \"co-authored-by|generated with|🤖|noreply@anthropic\" && test -z \"\$(git log --format=%ae%x09%ce e4db5e43..HEAD | grep -vx \"buguenocesar92@gmail.com.buguenocesar92@gmail.com\")\""'
env -C <wt> $V final 'red-team-fuzzer --base e4db5e43 .'
env -C <wt> $V final 'universal-pattern-detector --with-semgrep --base e4db5e43 .'
```
`docker compose … config -q` solo valida el archivo (no levanta nada): está dentro del alcance de «## Docker permitido».
El comando de autoría exige que ningún mensaje de `e4db5e43..HEAD` lleve atribución a una IA y que autor y committer de
cada commit sean `buguenocesar92@gmail.com` (medido por el arquitecto el 10-dic: los 6 commits originales `f11e254`,
`0636dca`, `b786ab6`, `089b182`, `ab2a933` y `f153448` tienen ese autor y committer y 0 líneas de atribución; el
`user.email` del worktree es el mismo, así que los cherry-pick y el commit de la Tarea 4 lo cumplen). Si sale ≠ 0:
`bloqueo.md` y PARAR, sin reescribir commits (`rebase` y `commit --amend` quedan fuera del alcance del constructor); la
corrección de identidad la decide el arquitecto en un `-r3`.
Ambos escáneres aceptan `--base <ref>` (comprobado el 10-dic en `--help` de `/usr/local/bin/red-team-fuzzer` y
`/usr/local/bin/universal-pattern-detector`). Si un escáner sale 1 (hallazgo alto en el diff): `bloqueo.md` con el
hallazgo y PARAR.

Después, y solo tras `revisar` aprobado y `confirmar` con salida 0 (zona sensible), el ARQUITECTO empuja la rama,
abre la PR a `develop` y registra la CI de GitHub:
```
env -C <wt> $V final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-atencion-chatwoot-supabase'
```
Si `ci-github.sh` sale ≠ 0: `bloqueo.md` y re-plan `-r3`.
La PR se integra con merge normal (regla de César: sin squash), así que el commit `f153448` con la fecha 2026-12-08
sin evidencia queda en el historial. La descripción de la PR lo dice literal: «`f153448` declaró un ensayo del
2026-12-08 que no se registró; el commit de la Tarea 4 corrige la fecha a la de la corrida observada en
`verificacion.txt`; el `401` de Coolify del 2026-12-08 (`catalogo.yaml`, `coolify`) proviene de la sesión del 8-dic y
no está registrado en `verificacion.txt`; no se re-verifica en esta PR».

## Docker permitido

Solo en la Tarea 4 (ensayo) y para `docker compose … config -q` de la Tarea final. Alcance exacto: el que ya fija
`tests/ensayo-e2e.sh`: contenedores efímeros de `pgvector/pgvector:pg17`, `redis:7.4-alpine@sha256:858f009f9709ce576febc734aa78b8f6d624b82571f9ddb6bda4377c833b3499` (la referencia exacta de
`compose.yaml:48`),
`chatwoot/chatwoot:v4.18.0-ce@sha256:faaa58a911cda8f2ab9d717ddf8ca4332163b07da4c5da10711d896e5d667442` y
`postgres:17-alpine@sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24`, en directorios de trabajo
fuera del repo (`mktemp -d`) con los `COMPOSE_PROJECT_NAME` fijos que usa el script: `hefesto-ensayo-origen` y
`hefesto-ensayo-destino` (`tests/ensayo-e2e.sh:214,248`). Permitido: lo que ejecuta el script (`docker compose
up/down/run/exec/logs/ps`, `docker inspect` de sus contenedores, `docker pull` de esas imágenes); los `docker ps -a` /
`docker volume ls` / `docker network ls` con filtro de esos dos proyectos de la Tarea 4; `docker network ls -q` y
`docker network inspect … --format '{{range .IPAM.Config}}{{.Subnet}} {{end}}'` (solo lectura) de la comprobación previa; `docker image inspect` de `pgvector/pgvector:pg17`;
los `docker pull` de las cuatro imágenes como comprobación previa del verde de la Tarea 4;
y `docker compose … config -q` de la Tarea final (incluida la receta `deploy/compose.yaml`). Prohibido: `docker` a mano fuera del script, volúmenes o contenedores ajenos (en
particular `atencion-ensayo_*`), `docker system prune`, `docker volume rm`, `docker compose` en la raíz del repo salvo
`config -q`.

## Críticas incorporadas

- Ronda 1 (Opus, 10-dic): incorporada en esta versión (rojo con causa en la Tarea 4, zona sensible, Docker acotado).
- Ronda 2 (Opus, 10-dic), 9 objeciones, todas aplicadas: (1) excepción de cadena con la decisión de César fechada;
  (2) TDD de la Tarea 4 con comandos literales propios; (3) rojos de las Tareas 1 y 2 con número exacto de `not ok`
  medido; (4) escáneres en la Tarea 3, medidos en 0 hallazgos; (5) comprobaciones previas y «sin reintentar → `-r3`»;
  (6) `chmod -R go+rX` de lo montado, sin depender del usuario de la imagen; (7) fecha tomada de la marca
  `ENSAYO OK`; (8) nota obligatoria en la PR (merge normal, sin squash); (9) resultado del paso 2 verificado con
  `grep -qxF` y sangría de dos espacios.

- Ronda 3 (Opus, 10-dic), 6 objeciones aplicadas: causa del rojo de la Tarea 3 corregida y exigida (1); Redis por
  digest (2); redes y subredes del ensayo comprobadas antes del rojo y del verde (3); gitleaks medido (4); orden de
  las inserciones verificado con `awk` (5); «el defecto no se reproduce» como bloqueo explícito (6).

- Ronda 4 (Opus, 10-dic), 5 objeciones aplicadas: gitleaks medido con 8.21.2, la versión de la CI (1); sondeo único
  y lectura del resultado del ensayo por la última marca de `verificacion.txt` (2); los dos `chmod` preventivos del
  destino declarados como cubiertos solo por el verde (3); el `401` de Coolify del 8-dic declarado sin evidencia en
  la nota de la PR y fuera de alcance (4); rojo de la Tarea 2 re-medido sobre `e4db5e43` + `f11e254`: `1..19`, 12
  `ok`, 7 `not ok` (13-19), igual que antes (5).

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. La única objeción de la ronda 5 (autoría y atribución de los commits integrados no
verificadas) se aplicó en la Tarea final con un comando medido por el arquitecto sobre los 6 commits originales. No
queda ninguna objeción pendiente; se sella sin una sexta ronda por la regla de César (máximo 5).

## Fuera de alcance

- Cambiar la lógica de los 6 commits (solo se integran); `docs/CONTRATO-RESPALDO.md`; `ops/`, `sql/`, `compose*.yaml`.
- Desplegar en Coolify, crear el proyecto Supabase, consultar la API de Coolify (el catálogo deja `verificado: false`).
- Cablear el ensayo e2e en la CI.
- Re-verificar el `401` de la API de Coolify que `catalogo.yaml` (`coolify`, 2026-12-08) trae de `f153448`.
- La rama vieja `feature/minimax-integracion-atencion-7dic` y su worktree: no se tocan ni se borran.
- Release a `main`, tags.
- Fijar por digest `pgvector/pgvector:pg17` en `tests/ensayo-e2e.sh:157` (hoy etiqueta móvil; la Tarea 4 solo registra
  el digest usado) y anclar en `tests/catalogo.bats:30` la fecha a `ultimo_ensayo` (hoy la cumple `coolify.fecha`):
  deuda para otra PR.

PLAN_LISTO
