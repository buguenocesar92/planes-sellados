# Plan r2 — Guard de destino TLS canónico: cierre de la revisión 1

Repo: `Hefesto-spa/hefesto-boletines-listmonk-supabase`.
Worktree: `/home/cesar/ai-worktrees/listmonk-guard-tls-r2`.
Rama: `feature/minimax-guard-tls-canonico-r2`, creada desde
`feature/minimax-guard-tls-canonico` (HEAD `5200e9b`). Base de la PR: `develop`
(`5252ed6`). El checkout principal (`~/Dev/personal/mvp/hefesto-boletines-listmonk-supabase`)
NO se toca: tiene un fichero sin rastrear ajeno (`ops/tls_destino.sh`) y la regla del
repo (`AGENTS.md` §1) prohíbe borrar, mover o commitear cambios ajenos.

Plan anterior: `guard-tls-canonico` (v1, sellado con `ARQ_CRITICA_PLAN=0`). Revisión 1
(Opus) = CAMBIOS con 7 ítems. Este plan los cierra; no se reescribe el sellado.

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10) en el worktree, sobre `5200e9b`:

- `bats tests/` → `1..161`, `grep -c '^not ok'` = **0**.
- `shellcheck -S style -x $(find scripts ops tests -type f \( -name '*.sh' -o -name '*.bash' \))` → exit 0, sin salida.
- `bash -n scripts/tls_destino.sh scripts/coolify-check.sh scripts/verificar_base_de_datos.sh ops/preflight.sh ops/configure.sh` → exit 0.
- `sh -n scripts/tls_destino.sh` → exit 0.
- `git diff --stat 5252ed6..HEAD` → 28 ficheros, +4496/−79.
- `grep -rn DB_SSL_PARAMS` (sin `.git`/`.superpowers`): `README.md:45` (fila de la tabla), `README.md:83` (párrafo «definir `DB_SSLMODE` y `DB_SSL_PARAMS`»), `catalogo.yaml:32`, `tests/ensayo-restauracion.sh:95`. Ni `compose.yaml` ni `deploy/compose.yaml` la interpolan: los dos fijan `LISTMONK_db__params: sslrootcert=/run/supabase/ca.crt connect_timeout=15 application_name=hefesto_listmonk` literal (`compose.yaml:30` y `:51`, `deploy/compose.yaml:30` y `:51`).
- `compose.yaml:52` y `:74` montan `./scripts/tls_destino.sh:/opt/hefesto/tls_destino.sh:ro` encima de `./ops:/opt/hefesto:ro`: el guard que corre en el contenedor es **el mismo fichero** `scripts/tls_destino.sh`, sin copia en `ops/`. `ops/preflight.sh:19` y `ops/configure.sh:6` usan `GUARD="${TLS_GUARD:-/opt/hefesto/tls_destino.sh}"`.
- `scripts/coolify-check.sh:392-398`: delega en `scripts/verificar_base_de_datos.sh` (fuente única) y el test `tests/coolify_base_datos.bats:537` («el verificador standalone es la unica fuente del bloque») lo fija.
- La rama hermana `feature/minimax-cierre-contrato-7dic` lleva **byte a byte** los mismos `scripts/tls_destino.sh`, `scripts/verificar_base_de_datos.sh`, `scripts/estado-coolify.sh` y `tests/stubs/verificador_falla.sh` (mismo blob). O sea: el diseño del verificador en fichero aparte ya es del que dependen las dos ramas.
- Checkout principal: `ops/tls_destino.sh` sin rastrear es **idéntico** (`cmp`) a `scripts/tls_destino.sh` de esta rama: no contiene trabajo distinto.

### Objeciones de la revisión 1 y cómo se resuelven

1. **«`coolify-check.sh` no lleva el bloque canónico y depende de un fichero nuevo».**
   Propuesta de re-alcance del arquitecto del carril (la decide César; ver «Fuera de alcance»): se **acepta** `scripts/verificar_base_de_datos.sh`
   como fuente única. Motivo medido: las dos ramas del Grupo A ya dependen de él con el
   mismo blob, y la suite fija que el checker NO tenga copia del bloque (test `:537`). Dos
   copias (bloque + fichero) se separan; un fichero se propaga con `cp` y se comprueba con
   `cmp`. La unidad de propagación pasa a ser **dos ficheros** (`scripts/tls_destino.sh` y
   `scripts/verificar_base_de_datos.sh`), no un bloque. Tarea 1 lo deja escrito en el README
   y Tarea 2 lo fija con test.
2. **«Cambios en `compose.yaml`, `deploy/compose.yaml`, `ops/preflight.sh`, `ops/configure.sh`»**.
   Propuesta de re-alcance del arquitecto del carril (la decide César; ver «Fuera de alcance»): se **aceptan**. Son el cableado del guard en tiempo de ejecución
   (montaje del guard canónico, `sslmode` y `sslrootcert` literales) y están cubiertos por
   `tests/preflight_guard.bats` (18 casos) y `tests/receta.bats`. Revertirlos dejaría el
   guard sin llamante y el kit en el estado inseguro que el v1 diagnosticó. No se modifican
   en este plan; se verifican (Tarea final).
3. **«Cambios de respaldo/restauración sin relación con el plan» (`457960c`, `57e7572`, `5200e9b`)**.
   Propuesta de re-alcance del arquitecto del carril (la decide César; ver «Fuera de alcance»): se **aceptan**. Son correcciones de seguridad (extracción del tar
   que salía por enlace simbólico, puerta de destino vacío que no fallaba cerrado) con sus
   tests (`tests/backup_restore.bats`, `tests/destino_vacio.bats`). Revertir trabajo de
   seguridad verificado no es una mejora. No se modifican; se verifican.
4. **«`verificacion.txt` no cubre el HEAD»** → slug nuevo: `verificacion.txt` empieza vacío y
   la Tarea final corre todo sobre el HEAD final de esta rama.
5. **«Faltan shellcheck, `bash -n`, `sh -n` sobre el código final»** → Tarea final, comandos
   literales abajo.
6. **«`README.md` documenta `DB_SSL_PARAMS`, que no tiene efecto»** → Tarea 1.
7. **«Fichero sin rastrear `ops/tls_destino.sh`»** → este worktree no lo tiene (se creó limpio).
   En el checkout principal es ajeno y se **reporta** a César (no se borra, regla `AGENTS.md`
   §1); es byte a byte igual a `scripts/tls_destino.sh`, así que no se pierde nada si él lo
   borra. Tarea 2 fija con test que el repo versiona **una sola** copia del guard.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos cambios de documentación y un
  candado de tests sobre scripts de shell de una sola pasada; no hay tres casos ni
  acoplamiento probado que justifiquen una estructura nueva.

## Reglas para el constructor

- Trabaja SOLO en `/home/cesar/ai-worktrees/listmonk-guard-tls-r2`. Usa `git -C` o `env -C`; no `cd`.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación pasa
  por `bash $S/verificar.sh guard-tls-canonico-r2 <N|final> [--rojo] '<comando>'` (ejecutado con
  `env -C /home/cesar/ai-worktrees/listmonk-guard-tls-r2`). TDD: primero el test, luego
  `verificar.sh … <N> --rojo` (debe salir 0 = el test falla), después el cambio, después
  `verificar.sh … <N>` en verde.
- Un commit por tarea: `git -C <wt> commit --only -m '<mensaje literal>' -- <rutas>`. Mensajes en
  español, sin atribución a IA, sin `--no-verify`, sin variables `*_OMITIR`.
- Prohibido: Docker, push, PR, merge, `git reset --hard`, borrar ramas o worktrees, force-push,
  editar `verificacion.txt` a mano, tocar el checkout principal, tocar ficheros fuera de los
  nombrados en cada tarea.
- Si un test de este plan es contradictorio con el código o con otro test, **parar y reportar**
  (no ajustar el test para que pase).

## Tarea 1 — El README deja de documentar variables sin efecto y nombra los ficheros canónicos

**Archivos:** `tests/readme_destino.bats` (nuevo), `README.md`.

**Pasos**
1. Crear `tests/readme_destino.bats` con este contenido literal (los cinco tests comprueban
   texto NUEVO o retirado, así que los cinco son rojos hoy):
   ```bash
   #!/usr/bin/env bats
   # El README describe la politica de destino tal como la aplica el codigo.

   setup() {
     RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
   }

   @test "el README no documenta DB_SSL_PARAMS como variable con efecto" {
     run grep -n 'DB_SSL_PARAMS' "$RAIZ/README.md"
     [ "$status" -eq 1 ]
   }

   @test "el README dice que los params de la conexion van literales en el compose" {
     run grep -cF 'el entorno no puede quitar la CA' "$RAIZ/README.md"
     [ "$output" = "1" ]
   }

   @test "el README nombra los dos ficheros canonicos y su relacion" {
     grep -qF 'Ficheros canónicos' "$RAIZ/README.md"
     grep -qF 'No se versionan copias en `ops/`' "$RAIZ/README.md"
     grep -qF '`scripts/coolify-check.sh` delega en `scripts/verificar_base_de_datos.sh`' "$RAIZ/README.md"
   }

   @test "el README no ofrece elegir el modo TLS desde el entorno" {
     run grep -cF 'según el modo TLS' "$RAIZ/README.md"
     [ "$output" = "0" ]
   }

   @test "el README no vende el configure como contrato completo" {
     grep -qF 'Pendiente: `ops/configure.sh` todavía no falla' "$RAIZ/README.md"
   }
   ```
2. Rojo, en dos registros:
   - `bash $S/verificar.sh guard-tls-canonico-r2 1 --rojo 'bats tests/readme_destino.bats'` → sale 0;
   - `bash $S/verificar.sh guard-tls-canonico-r2 1 'o="$(bats tests/readme_destino.bats || true)"; printf "%s\n" "$o"; [ "$(grep -c "^not ok" <<<"$o")" = 5 ]'`
     → sale 0 (los cinco tests están en rojo, no solo alguno).
3. Editar `README.md`, solo en estas cuatro zonas. **Cada fragmento literal que un test busca
   (`el entorno no puede quitar la CA`, `Ficheros canónicos`, ``No se versionan copias en `ops/` ``,
   `` `scripts/coolify-check.sh` delega en `scripts/verificar_base_de_datos.sh` ``) debe quedar en
   UNA sola línea física**; el resto del párrafo puede ajustarse a ~78 columnas.
   a. Borrar la fila completa de `README.md:45` (`| \`DB_SSL_PARAMS\` | … |`).
   b. Reemplazar el párrafo de `README.md:82-85` por:
      «Después, en Coolify, definir `DB_NAME=mvp_<slug>`. El modo TLS no se elige desde el
      entorno: el compose fija `verify-full`. Los parámetros de la conexión de listmonk
      (`LISTMONK_db__params`, con `sslrootcert=/run/supabase/ca.crt`) van literales en el compose:
      el entorno no puede quitar la CA. Con `verify-full`, inyectar la CA del servidor Postgres
      como file storage de Coolify en `certs/ca.crt` (que `ops/preflight.sh` y el driver de
      listmonk leen desde `/run/supabase/ca.crt`).»
   c. En `README.md:100-105` («Política de destino de la base de datos»), reemplazar el texto que
      va desde «`` `scripts/tls_destino.sh` es el guard que aplica``» (a mitad de `README.md:102`)
      hasta «``` `command`/`entrypoint`).```» (`README.md:105`), ambos incluidos. Es exactamente:
      «`scripts/tls_destino.sh` es el guard que aplica / la política y `scripts/coolify-check.sh` lo
      invoca sobre cada DSN que / encuentra (en `environment`, en el `env_file` resuelto y en las
      cadenas de / `command`/`entrypoint`).» (las `/` marcan los saltos de línea actuales). Se conserva
      lo anterior de la línea 102 («demuestra nada del host real.») y la línea queda
      «demuestra nada del host real. » seguida del texto nuevo. Reemplazo: «`scripts/tls_destino.sh` es el guard que
      aplica la política; `scripts/coolify-check.sh` delega en `scripts/verificar_base_de_datos.sh`,
      que aplica el guard sobre cada DSN que encuentra (en `environment`, en el `env_file`
      resuelto y en las cadenas de `command`/`entrypoint`).»
   **Orden final de 3d y 3e:** el bloque nuevo queda entre `README.md:135` (la línea que termina
   «…la puerta mira el mismo valor que usa la acción.») y `README.md:137` («Comprobar sólo la base
   de datos: …»), en este orden: línea en blanco, párrafo de 3e, línea en blanco, párrafo de 3d,
   línea en blanco. La línea 137 no se toca. (La línea en blanco que hoy es `README.md:136` es la
   primera de esas líneas en blanco: no se duplica.)
   d. En el lugar indicado arriba, añadir el párrafo:
      «**Ficheros canónicos.** La política vive en dos ficheros que se propagan byte a byte a
      los demás kits del Grupo A y se comprueban con `cmp`: `scripts/tls_destino.sh` (el guard,
      montado en el contenedor como `/opt/hefesto/tls_destino.sh`) y
      `scripts/verificar_base_de_datos.sh` (el verificador estático). No se versionan copias en `ops/`.»
   e. En el lugar indicado arriba (antes del párrafo de 3d), añadir en UNA sola línea física: «Pendiente: `ops/configure.sh` todavía no falla si
      falta `PGSSLMODE` ni valida `PGHOSTADDR`; hoy solo `ops/preflight.sh` cumple el contrato completo.»
   No tocar la fila `DB_SSLMODE` de `README.md:44` ni ninguna otra línea.
4. Verde: `bash $S/verificar.sh guard-tls-canonico-r2 1 'bats tests/readme_destino.bats && bats tests/receta.bats'`
   → `readme_destino` `1..5` todos `ok`; `receta` sin `not ok`.

**Tests de aceptación:** los 5 de arriba (rojos hoy). Regresión: `tests/receta.bats` verde.

**Verificación:** `bash $S/verificar.sh guard-tls-canonico-r2 1 'bats tests/readme_destino.bats && bats tests/receta.bats'`

**Commit:** `docs(readme): DB_SSL_PARAMS y el modo TLS no salen del entorno; los ficheros canonicos son dos`
(rutas: `README.md tests/readme_destino.bats`)

## Tarea 2 — Candado: una sola copia del guard, montada, delegada y con la CA literal

**Archivos:** `tests/guard_unico.bats` (nuevo), `tests/mordida_guard_unico.sh` (nuevo). Ningún
fichero de producción.

**Pasos**
1. Crear `tests/guard_unico.bats` con este contenido literal:
   ```bash
   #!/usr/bin/env bats
   # Candado: el guard de destino tiene una sola copia, montada y delegada.

   setup() {
     RAIZ="${GUARD_UNICO_RAIZ:-$(cd "$BATS_TEST_DIRNAME/.." && pwd)}"
   }

   @test "el repo versiona una sola copia del guard de destino" {
     run git -C "$RAIZ" ls-files -- '*tls_destino.sh'
     [ "$status" -eq 0 ]
     [ "$output" = "scripts/tls_destino.sh" ]
   }

   @test "los dos composes montan el guard canonico en sus dos servicios" {
     [ "$(grep -cF ', ./scripts/tls_destino.sh:/opt/hefesto/tls_destino.sh:ro]' "$RAIZ/compose.yaml")" = "2" ]
     [ "$(grep -cF ', ../scripts/tls_destino.sh:/opt/hefesto/tls_destino.sh:ro]' "$RAIZ/deploy/compose.yaml")" = "2" ]
   }

   @test "el preflight y el configure usan el guard montado" {
     grep -qF 'GUARD="${TLS_GUARD:-/opt/hefesto/tls_destino.sh}"' "$RAIZ/ops/preflight.sh"
     grep -qF 'GUARD="${TLS_GUARD:-/opt/hefesto/tls_destino.sh}"' "$RAIZ/ops/configure.sh"
   }

   @test "el checker delega y no lleva copia propia del verificador" {
     run grep -c '^verificar_base_de_datos()' "$RAIZ/scripts/coolify-check.sh"
     [ "$output" = "0" ]
     grep -qF 'VERIFICADOR_BASE="$SCRIPT_DIR/verificar_base_de_datos.sh"' "$RAIZ/scripts/coolify-check.sh"
     grep -qF 'bash "$VERIFICADOR_BASE"' "$RAIZ/scripts/coolify-check.sh"
   }

   @test "el verificador prueba primero el guard de scripts/" {
     grep -qF 'for candidato in "$SCRIPT_DIR/tls_destino.sh"' "$RAIZ/scripts/verificar_base_de_datos.sh"
   }

   @test "los params de la app son literales con la CA" {
     for f in compose.yaml deploy/compose.yaml; do
       [ "$(grep -cE '^ +LISTMONK_db__params: sslrootcert=/run/supabase/ca\.crt ' "$RAIZ/$f")" = "2" ]
       [ "$(grep -c 'LISTMONK_db__params:.*\${' "$RAIZ/$f" || true)" = "0" ]
     done
   }

   @test "el modo TLS es literal en los composes" {
     for f in compose.yaml deploy/compose.yaml; do
       [ "$(grep -cE '^ +(PGSSLMODE|LISTMONK_db__ssl_mode): verify-full$' "$RAIZ/$f")" = "3" ]
       [ "$(grep -cE '(PGSSLMODE|LISTMONK_db__ssl_mode):.*\$\{' "$RAIZ/$f" || true)" = "0" ]
     done
   }
   ```
   (El test 7 fija lo que afirma el README nuevo, «el compose fija `verify-full`»: `compose.yaml:13`
   `PGSSLMODE`, `:25` y `:50` `LISTMONK_db__ssl_mode`, igual en `deploy/compose.yaml`; la línea `:29`
   es un comentario que no termina en `: verify-full` y no cuenta.)
2. Verde (candados de regresión, verdes hoy):
   `bash $S/verificar.sh guard-tls-canonico-r2 2 'bats tests/guard_unico.bats'` → `1..7`, todos `ok`.
   Si alguno sale rojo hoy, el candado está mal escrito o el código no es el medido: parar y reportar.
3. Crear `tests/mordida_guard_unico.sh` (ejecutable, `chmod +x`) que demuestra que cada candado
   muerde, SIEMPRE sobre un clon temporal y nunca sobre el worktree. Requisitos exactos:
   - `#!/usr/bin/env bash` y `set -euo pipefail`.
   - `RAIZ="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"`, `T="$(mktemp -d)"` y un
     `trap` en `EXIT` que borra `$T`.
   - Función `copia`: borra `$T/r` si existe, `git clone -q --no-hardlinks "$RAIZ" "$T/r"`, después literal `git -C "$T/r" checkout -q --detach "$(git -C "$RAIZ" rev-parse HEAD)"`, y
     copia encima `"$RAIZ/tests/guard_unico.bats"` a `"$T/r/tests/"` (así funciona antes del commit).
   - Función `corre`: `GUARD_UNICO_RAIZ="$T/r" bats "$T/r/tests/guard_unico.bats" > "$T/out" || true`.
   - Función `espera_falla N` (literal):
     ```bash
     espera_falla() {
       local n_ok
       corre
       n_ok="$(grep -c '^ok ' "$T/out" || true)"
       if ! grep -q "^not ok $1 " "$T/out" || [ "$n_ok" != 6 ]; then
         echo "MORDIDA $1 NO MUERDE" >&2
         cat "$T/out" >&2
         exit 1
       fi
     }
     ```
   - Control antes de las mordidas: `copia; corre; [ "$(grep -c '^ok ' "$T/out" || true)" = 7 ] || { echo 'CONTROL ROJO' >&2; exit 1; }`.
   - **Forma de cada mordida (obligatoria):** cada mordida en líneas separadas: `copia`, después (solo
     en las que llevan `$` literal dentro de comillas simples: 7, 8, 9, 10 y 11) una línea de comentario
     con el motivo `# el $ es texto literal del fichero, no una expansion`, después la directiva **sola** en
     su línea `# shellcheck disable=SC2016`, después el `sed` (o el `printf`/`cp`) en su propia línea, y
     después `espera_falla N`. Nunca varias órdenes en una línea con `;`.
   - Once mordidas, cada una con una `copia` nueva, editando solo ficheros de `$T/r`:
     1. copiar `$T/r/scripts/tls_destino.sh` a `$T/r/ops/tls_destino.sh` y `git -C "$T/r" add ops/tls_destino.sh` → `espera_falla 1`;
     2. `sed -i '0,/, \.\/scripts\/tls_destino\.sh:/s//, .\/scripts\/otro.sh:/' "$T/r/compose.yaml"` → `espera_falla 2`;
     3. `sed -i '0,/, \.\.\/scripts\/tls_destino\.sh:/s//, ..\/scripts\/otro.sh:/' "$T/r/deploy/compose.yaml"` → `espera_falla 2`;
     4. `sed -i 's#/opt/hefesto/tls_destino.sh}#/opt/hefesto/otro.sh}#' "$T/r/ops/configure.sh"` → `espera_falla 3`;
     5. `sed -i 's#/opt/hefesto/tls_destino.sh}#/opt/hefesto/otro.sh}#' "$T/r/ops/preflight.sh"` → `espera_falla 3`;
     6. `printf '\nverificar_base_de_datos() { :; }\n' >> "$T/r/scripts/coolify-check.sh"` → `espera_falla 4`;
     7. (con el comentario y la directiva de arriba)
        `sed -i 's#for candidato in "$SCRIPT_DIR/tls_destino.sh"#for candidato in "$SCRIPT_DIR/../ops/tls_destino.sh"#' "$T/r/scripts/verificar_base_de_datos.sh"` → `espera_falla 5`;
     8. (con el comentario y la directiva de arriba)
        `sed -i '0,/LISTMONK_db__params: sslrootcert=\/run\/supabase\/ca.crt/s//LISTMONK_db__params: ${DB_SSL_PARAMS:-sslrootcert=\/run\/supabase\/ca.crt}/' "$T/r/compose.yaml"` → `espera_falla 6`.
     9. (con el comentario y la directiva de arriba)
        `sed -i '0,/application_name=hefesto_listmonk/s//application_name=hefesto_listmonk ${X:-}/' "$T/r/compose.yaml"` → `espera_falla 6`.
     10. (con el comentario y la directiva de arriba)
        `sed -i 's#bash "\$VERIFICADOR_BASE"#true#' "$T/r/scripts/coolify-check.sh"` → `espera_falla 4`
        (quita la llamada al verificador: el candado 4 no puede quedar en verde solo por el comentario de
        `scripts/coolify-check.sh:393`).
     11. (con el comentario y la directiva de arriba)
        `sed -i '0,/PGSSLMODE: verify-full/s//PGSSLMODE: ${DB_SSLMODE:-verify-full}/' "$T/r/compose.yaml"` → `espera_falla 7`.
     Ningún otro `disable` de shellcheck en el fichero.
   - Al final imprime `MORDIDAS OK 11/11` y sale 0.
4. Registrar, en este orden:
   - `bash $S/verificar.sh guard-tls-canonico-r2 2 'bash tests/mordida_guard_unico.sh'` → `MORDIDAS OK 11/11`, exit 0;
   - `bash $S/verificar.sh guard-tls-canonico-r2 2 'shellcheck -S style -x tests/mordida_guard_unico.sh'` → sin salida, exit 0;
   - `bash $S/verificar.sh guard-tls-canonico-r2 2 'test "$(git status --porcelain | sort)" = "$(printf "?? tests/guard_unico.bats\n?? tests/mordida_guard_unico.sh")"'` → exit 0 (antes del commit).

**Tests de aceptación:** los 7 candados (regresión, verdes hoy) y las 11 mordidas (cada una
hace fallar exactamente el test indicado y deja los otros 6 en `ok`). Si una mordida no muerde,
el candado está mal escrito: parar y reportar (no relajar la mordida).

**Verificación:** `bash $S/verificar.sh guard-tls-canonico-r2 2 'bats tests/guard_unico.bats && bash tests/mordida_guard_unico.sh && shellcheck -S style -x tests/mordida_guard_unico.sh'`

**Commit:** `test(tls): el guard de destino tiene una sola copia versionada, montada y delegada`
(rutas: `tests/guard_unico.bats tests/mordida_guard_unico.sh`)

## Tarea final — Verificación sobre el HEAD final

Ejecutar en este orden con `bash $S/verificar.sh guard-tls-canonico-r2 final '<cmd>'`; todos deben salir 0:

1. `b="$(mktemp)"; bats tests/ | tee "$b"; ! grep -q '^not ok' "$b" && grep -qx '1..173' "$b"; rc=$?; rm -f "$b"; exit $rc`
   (161 + 5 de `readme_destino` + 7 de `guard_unico` = 173).
2. `shellcheck -S style -x $(find scripts ops tests -type f \( -name '*.sh' -o -name '*.bash' \))`
3. `bash -n scripts/tls_destino.sh scripts/coolify-check.sh scripts/verificar_base_de_datos.sh ops/preflight.sh ops/configure.sh tests/mordida_guard_unico.sh`
4. `sh -n scripts/tls_destino.sh`
5. `bash scripts/coolify-check.sh --base-datos compose.yaml` (sin Docker)
6. `bash scripts/coolify-check.sh --base-datos deploy/compose.yaml` (sin Docker)
7. `gitleaks detect --source . --no-banner --redact`
8. `red-team-fuzzer .`
9. `universal-pattern-detector --with-semgrep .`
10. `test -z "$(git status --porcelain)"`

No hay Docker en este plan: el contrato completo de `coolify-check.sh` (render con
`docker compose config`) lo corre la CI de GitHub sobre la PR. Stack de shell: no aplica
PHPStan ni `tsc`; `ruff` no aplica (sin configuración de ruff en el repo).

## Fuera de alcance

- No se modifica ningún script de producción (`scripts/*`, `ops/*`, composes): solo se
  documenta y se candadea lo ya construido.
- **Re-alcance pendiente de decisión de César.** Las objeciones 1-3 de la revisión 1 se cierran
  con una propuesta del arquitecto del carril, no con una decisión de César. El informe de cierre
  lista como cambios ajenos al objetivo original del plan v1: el verificador en fichero aparte
  (`52f2d87`), el cableado en compose/preflight/configure (`102142c`, `d73a9f2`, `3386a9b`, `869dc0d`)
  y, sobre todo, los de respaldo/restauración `457960c`, `57e7572` y `5200e9b`, con la opción de
  llevarlos a una PR separada antes de la release a `main`.
- `DB_SSLMODE` (`README.md:44`, `.env.example:14`, `deploy/.env.example:20`) es declarativa: ningún
  compose la interpola (`compose.yaml:13` fija `PGSSLMODE: verify-full`; `:25` y `:50` fijan
  `LISTMONK_db__ssl_mode: verify-full`). Su fila queda; retirarla de los `.env.example` y del
  catálogo es del plan del catálogo canónico.
- `catalogo.yaml:32` y `tests/ensayo-restauracion.sh:95` también nombran `DB_SSL_PARAMS`; los
  reescribe la rama `feature/minimax-cierre-contrato-7dic` (catálogo canónico).
- `scripts/verificar_base_de_datos.sh:20-21` todavía acepta `ops/tls_destino.sh` como candidato
  de respaldo. Blob compartido con la rama del catálogo canónico: se elimina en el plan de esa
  rama. Aquí solo se fija con test que el primer candidato es `scripts/tls_destino.sh`.
- **Pendientes que se reportan a César (`ops/configure.sh` no tiene el mismo contrato que `ops/preflight.sh`):**
  1. `ops/configure.sh:8` pasa `"${PGSSLMODE:-verify-full}"`: si falta el modo, asume el más
     estricto en vez de fallar como `ops/preflight.sh:22-25`.
  2. `ops/configure.sh` no valida `PGHOSTADDR`, que el preflight sí valida (`ops/preflight.sh:28-35`)
     porque libpq lo prioriza sobre `PGHOST`. Vector: un `PGHOSTADDR` en el entorno del contenedor
     `configure` lo haría conectar a un destino que el guard no validó. Hoy no se alcanza porque el
     compose no lo declara.
- No se toca el checkout principal ni su `ops/tls_destino.sh` sin rastrear (ajeno, se reporta).
- No se propaga a otros kits (otro carril).
- Tras `revisar` APROBADO se publica la rama y se abre la PR a `develop` en borrador; **no se hace
  merge** hasta que César decida el re-alcance de las objeciones 1-3 (incluido separar los commits
  de respaldo y restauración en otra PR). El informe de cierre lo pide explícitamente.

## Crítica del plan (registro)

- Ronda 1 (10-dic, Opus, 5 objeciones), incorporadas: control `grep -c` del test 6, mordida 9, rojo con
  recuento de `not ok`, `checkout --detach` del HEAD en el clon, PR en borrador sin merge, párrafo «Pendiente».
- Ronda 2 (10-dic, Opus, 7 objeciones), incorporadas: el test 4 exige la asignación y la llamada
  `bash "$VERIFICADOR_BASE"` (mordida 10); test 7 del modo TLS literal (mordida 11; recuentos 7/6, final 173);
  «los 5 de arriba»; rango exacto de 3c; forma de cada mordida en líneas separadas con la directiva sola;
  orden de 3e y 3d entre `README.md:135` y `:137`; cita `ops/preflight.sh:28-35`.

PLAN_LISTO
