# Plan mavis-gate-instalador-canonico (r1 del rescate de la rama feature/mavis-gate-wrapper-v2-2026-10-20)

Repo `buguenocesar92/scripts` (personal, Hefesto/personal). Worktree
`/home/cesar/ai-worktrees/scripts-salud-hooks-canonico`, rama `bugfix/claude-salud-hooks-canonico`, creada desde
`origin/main` = `a589de9` (merge de la PR #27). Base de publicación: `main` (el repo no tiene `develop` ni CI).

## Datos de cliente: no

Solo scripts del gate de secretos y tests con repos sintéticos en `$BATS_TEST_TMPDIR`.

## Diagnóstico

Medido hoy (2026-12-10) sobre `origin/main` `a589de9`:

1. La rama vieja `feature/mavis-gate-wrapper-v2-2026-10-20` (checkout `/home/cesar/Dev/scripts`, NO se toca: tiene
   cambios ajenos sin commitear) trae dos commits sin plan ni revisión: `5d9961e` y `8534748`.
   - `5d9961e` (gate: artefactos de build, cuota, rango `--not --remotes`): **ya está en main** por otra vía.
     `git grep -n "sites-runtime\|es_cuota_llm" origin/main -- strix-guard/strix-guard` → líneas 268-270, 675, 815-817.
     Su único resto (`strix-guard/tests/preflight-allowlist.bats`) viaja en la rama
     `bugfix/claude-allowlist-portafolio-backend` (otro plan). No se integra aquí.
   - `8534748` (instalador canónico): `strix-guard/hooks/pre-push`, `instalar-hooks`, `lib/contrato-hooks.sh` y
     `lib/escritura-atomica.py` tienen en main **el mismo blob** que en `8534748` (comparado con `git rev-parse
     <rev>:<ruta>`). Lo que **falta en main** es:
     - `strix-guard/verificacion/salud-hooks.sh:48`:
       `INSTALLER_RAW="${STRIX_GUARD_INSTALLER:-$DIR/strix-guard instalar-hook}"` — el chequeo de salud, con
       `--reparar`, reinstala con el subcomando legacy `strix-guard instalar-hook`, cuya copia embebida de la
       plantilla es VIEJA (main `strix-guard/strix-guard:1457`: rama nueva → `rango="$local_sha --not --remotes"`
       sin validar el remoto destino), mientras la plantilla canónica `strix-guard/hooks/pre-push:127` sí valida el
       remoto (`--not --remotes=$strix_remoto`). Reparar con el legacy **degrada** el gate de un repo.
       El comentario de la línea 34 y las 49-50 repiten el defecto viejo.
     - `strix-guard/hooks/pre-push.sha256` (ausente en main): fija el sha256 de la plantilla canónica.
       `sha256sum strix-guard/hooks/pre-push` → `79f51c5d34ea1785fa3521d8b735e12d93c46eb0015243ee2010ec3e1680b042`.
     - `strix-guard/tests/instalar-hook-canonico.bats` (ausente en main): 12 tests del instalador canónico.
       Su línea 36 fija `SHA_ESCANER="da34f9b8…"`, pero el escáner de main cambió con la PR #27:
       `sha256sum strix-guard/strix-guard` → `cf5ef520129b6e5d0c6e7883cffd33e56d621a3d87d432e9e72009a5db8f27eb`.
2. `strix-guard/tests/salud-hooks.bats:72` exporta `STRIX_GUARD_INSTALLER="$GATE/strix-guard instalar-hook"` en el
   `setup`: ningún test cubre el **defecto** del instalador, por eso el defecto viejo pasó.

3. `salud-hooks.sh:79` solo comprueba que exista `$DIR/strix-guard`; con el instalador nuevo, si falta
   `$DIR/instalar-hooks`, cada repo daría «fallo la reinstalacion» y `--reparar` saldría 1 en vez de un error de
   configuración (2).
4. El `instalar-hooks` real (`strix-guard/instalar-hooks`) tiene otra semántica que el stub legacy del `setup`
   (`salud-hooks.bats:40-62`): falla cerrado si ya hay un `.xeon-strix-original` distinto (`instalar-hooks:370-383`),
   rechaza hooks fuera del repo, instala también `pre-push` y su pin, y toma el escáner de `STRIX_GUARD_ESCANER`
   (defecto `$HOME/Dev/scripts/strix-guard/strix-guard`, `instalar-hooks:539`). Un post-commit con la marca
   `# STRIX_GUARD_HOOK_V1` (`lib/contrato-hooks.sh`, `RE_MARCADOR_POST`) se trata como hook del gate y se realinea.
5. Efecto buscado y documentado: `reparar()` (`salud-hooks.sh:313-323`) corre TODAS las suites de `$DIR/tests`.
   Desde que entra `instalar-hook-canonico.bats`, su test «el escaner conserva su sha256» fija `cf5ef520…`: cambiar
   el escáner obliga a actualizar `SHA_ESCANER` en el mismo commit; si no, `--reparar` aborta (fallo cerrado).

No hubo rondas anteriores (no existe plan ni revisión de la rama vieja). Esta versión resuelve las 8 objeciones de
la crítica Opus del 2026-12-10 (shellcheck `-x`, rojo filtrado al test nuevo y conteo de regresión, test de
integración con el instalador real, efecto del pin documentado, cita `:1457`, comentario del stub legacy,
comprobación del instalador con salida 2, escáneres sin cobertura en shell) y las 9 de la segunda ronda
(acoplar `STRIX_GUARD_ESCANER` a `$DIR`, `command -v`, aserción contra doble llamada, pin en la integración,
formato del `.sha256` comprobado, 14 tests previos, conteo de 12, caso de fallo cerrado, sin condicionales).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es cambiar un valor por omisión y agregar tests; un arreglo de causa no es un patrón.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo comando de verificación pasa por
  `bash "$S/verificar.sh" mavis-gate-instalador-canonico <N|final> [--rojo] '<comando>'`, ejecutado con
  `env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico`. Nunca `cd` en tus propios comandos; el `cd` dentro
  de la cadena `'<comando>'` que recibe `verificar.sh` sí está permitido (corre en un `bash -c` desde la raíz del
  worktree, `verificar.sh:175`): no reescribas los comandos de este plan.
- TDD: en cada tarea, primero el test y su `verificar.sh … <N> --rojo` (debe salir 0 = el test falló), después el
  código, después `verificar.sh … <N>` en verde.
- Un commit por tarea: `git -C <worktree> commit --only -m '<mensaje literal>' -- <rutas de la tarea>`. Español,
  sin atribución a IA, sin `--no-verify`, sin variables `*_OMITIR`, sin `SKIP_PREPUSH`.
- Prohibido: Docker, `git reset --hard`, borrar ramas o worktrees, push, PR, merge, editar `verificacion.txt` a
  mano, tocar `/home/cesar/Dev/scripts` (checkout ajeno), tocar `strix-guard/strix-guard` (su sha256 está pineado
  en la flota) y tocar `strix-guard/hooks/pre-push`.
- Si un test de aceptación es contradictorio o imposible, PARA y escribe el motivo en
  `.superpowers/minimax/mavis-gate-instalador-canonico/bloqueo.md`. No lo reescribas para que pase.

## Tarea 1 — Tests: el instalador canónico y el defecto de salud-hooks

**Pasos**

1. Trae del commit `8534748` el archivo de test y el pin, tal cual:
   `git -C <worktree> checkout 8534748 -- strix-guard/tests/instalar-hook-canonico.bats strix-guard/hooks/pre-push.sha256`.
   (Esto no toca la plantilla: `hooks/pre-push` ya es idéntica en main.)
2. En `strix-guard/tests/instalar-hook-canonico.bats:36` cambia el valor de `SHA_ESCANER` a
   `cf5ef520129b6e5d0c6e7883cffd33e56d621a3d87d432e9e72009a5db8f27eb` (el escáner vigente tras la PR #27) y en el
   comentario inmediatamente anterior deja escrito, literal:
   `# sha256 del escaner tras la PR #27 (2026-12-10). Si cambias strix-guard/strix-guard, actualiza este valor en el`
   `# MISMO commit: salud-hooks --reparar corre esta suite y aborta (fallo cerrado) si no coincide.`
   No cambies nada más de ese archivo.
3. En `strix-guard/tests/salud-hooks.bats`, al final del archivo, agrega este test (respeta la convención del
   archivo: los stubs se escriben con `printf`, nunca con heredoc):

   ```bash
   @test "sin STRIX_GUARD_INSTALLER, --reparar usa el instalador canonico instalar-hooks y no el legacy" {
     unset STRIX_GUARD_INSTALLER
     # stub del instalador canonico: anota el repo y copia la fuente del post-commit
     printf '%s\n' \
       '#!/usr/bin/env bash' \
       'for repo in "$@"; do' \
       '  printf "%s\n" "$repo" >> "'"$GATE"'/canonico.log"' \
       '  dir="$(git -C "$repo" rev-parse --git-path hooks)"' \
       '  [[ "$dir" != /* ]] && dir="$repo/$dir"' \
       '  mkdir -p "$dir"' \
       '  cp -a "'"$GATE"'/hooks/post-commit" "$dir/post-commit"' \
       '  chmod +x "$dir/post-commit"' \
       'done' \
       > "$GATE/instalar-hooks"
     chmod +x "$GATE/instalar-hooks"
     run "$SCRIPT" --reparar
     [ "$status" -eq 0 ]
     [ -f "$GATE/canonico.log" ]
     grep -qx "$FAKE/muni/repo-sin-gate" "$GATE/canonico.log"
     grep -qx "$FAKE/muni/repo-desalineado" "$GATE/canonico.log"
     # el legacy simulado imprime "  post-commit -> ..."; el canonico no: si aparece, se llamo a los dos
     [[ "$output" != *"  post-commit -> "* ]]
     run bash -c "sha256sum '$FAKE/muni/repo-sin-gate/.git/hooks/post-commit' | cut -d' ' -f1"
     [ "$output" = "$(sha256sum "$GATE/hooks/post-commit" | cut -d' ' -f1)" ]
   }
   ```

   Agrega además, también al final, este test de integración con el instalador REAL:

   ```bash
   @test "integracion: --reparar con el instalador canonico REAL realinea post-commit y deja la plantilla pre-push" {
     unset STRIX_GUARD_INSTALLER
     cp -a "$RAIZ/instalar-hooks" "$GATE/instalar-hooks"
     cp -a "$RAIZ/lib" "$GATE/lib"
     cp -a "$RAIZ/hooks/pre-push" "$GATE/hooks/pre-push"
     unset STRIX_GUARD_ESCANER   # salud-hooks debe acoplarlo a $STRIX_GUARD_DIR/strix-guard
     run "$SCRIPT" --reparar
     [ "$status" -eq 0 ]
     for r in repo-sin-gate repo-desalineado; do
       cmp -s "$GATE/hooks/post-commit" "$FAKE/muni/$r/.git/hooks/post-commit"
       cmp -s "$GATE/hooks/pre-push" "$FAKE/muni/$r/.git/hooks/pre-push"
       [ "$(tr -d '[:space:]' < "$FAKE/muni/$r/.git/hooks/strix-guard.sha256")" = "$(sha256sum "$GATE/strix-guard" | cut -d' ' -f1)" ]
     done
   }

   @test "integracion: si el instalador real falla cerrado en un repo, --reparar no sale 0 y no toca el original" {
     unset STRIX_GUARD_INSTALLER
     unset STRIX_GUARD_ESCANER
     cp -a "$RAIZ/instalar-hooks" "$GATE/instalar-hooks"
     cp -a "$RAIZ/lib" "$GATE/lib"
     cp -a "$RAIZ/hooks/pre-push" "$GATE/hooks/pre-push"
     local h="$FAKE/muni/repo-desalineado/.git/hooks"
     printf '%s\n' '#!/usr/bin/env bash' '# hook propio sin marca del gate' > "$h/post-commit"
     printf '%s\n' '#!/usr/bin/env bash' '# original preservado distinto' > "$h/post-commit.xeon-strix-original"
     local sha_orig
     sha_orig="$(sha256sum "$h/post-commit.xeon-strix-original" | cut -d' ' -f1)"
     run "$SCRIPT" --reparar
     [ "$status" -ne 0 ]
     [[ "$output" == *"fallo la reinstalacion"* ]]
     [ "$(sha256sum "$h/post-commit.xeon-strix-original" | cut -d' ' -f1)" = "$sha_orig" ]
   }
   ```

   (`$RAIZ` es la variable de `salud-hooks.bats:26` que apunta a la carpeta `strix-guard`; el `setup` no crea
   `$GATE/hooks/pre-push`, por eso se copia.)
   Si el instalador real rechaza `repo-desalineado` en el primer test de integración, o NO falla cerrado en el
   segundo, NO cambies la aserción: PARA y escribe `bloqueo.md` con la salida literal.

   Y este test de configuración (rojo hoy: main no comprueba el instalador y sale 0/1, no 2):

   ```bash
   @test "sin STRIX_GUARD_INSTALLER y sin instalar-hooks, --reparar sale 2 (error de configuracion)" {
     unset STRIX_GUARD_INSTALLER
     rm -f "$GATE/instalar-hooks"
     run "$SCRIPT" --reparar
     [ "$status" -eq 2 ]
     [[ "$output" == *"no existe el instalador"* ]]
   }
   ```

   Y este test de no regresión del modo informe (VERDE hoy y después; fija que la comprobación del instalador es
   solo de `--reparar`):

   ```bash
   @test "sin STRIX_GUARD_INSTALLER y sin instalar-hooks, el modo informe no exige instalador" {
     unset STRIX_GUARD_INSTALLER
     rm -f "$GATE/instalar-hooks"
     run "$SCRIPT" --json
     [ "$status" -eq 1 ]
     [[ "$output" != *"no existe el instalador"* ]]
   }
   ```

   (`status` 1 = hay repos SIN GATE en el árbol falso, igual que el test existente de `salud-hooks.bats:204-205`; una
   comprobación global del instalador daría 2.)

4. En `strix-guard/tests/salud-hooks.bats:41-44` reemplaza las CUATRO líneas del comentario del stub del `setup`
   (de `# instalador canonico simulado` a `# actualiza en sitio y NO toca el original preservado).`) por estas dos
   líneas literales; la línea en blanco 40 y el `printf` de la 45 no cambian:
   `# instalador LEGACY simulado ("strix-guard instalar-hook"): stub explicito de los tests previos; el defecto`
   `# real es instalar-hooks, fijado por el test "sin STRIX_GUARD_INSTALLER...".` (el código del stub no cambia).

   Si la ruta con la que `salud-hooks.sh` invoca al instalador no coincide literalmente con
   `$FAKE/muni/repo-sin-gate` (por ejemplo, la resuelve con `realpath`), ajusta SOLO la forma de comparar
   (`grep -q "repo-sin-gate$"`), nunca la aserción de que el canónico fue invocado; anótalo en el commit.

**Tests de aceptación**

- `instalar-hook-canonico.bats` completo (12 tests): verdes HOY en main (regresión: fijan el instalador canónico,
  la plantilla vigente `79f51c5d…`, el pin del escáner `cf5ef520…` y los casos del gate: limpio pasa, `ghp_`
  bloquea, ascendencia, dos remotos, sin refs y sin pin fallan cerrado).
- `salud-hooks.bats` test nuevo «sin STRIX_GUARD_INSTALLER, --reparar usa el instalador canonico…»: **ROJO hoy**
  (main llama a `$GATE/strix-guard instalar-hook`, así que `canonico.log` no existe).
- `salud-hooks.bats` «integracion: --reparar con el instalador canonico REAL…»: **ROJO hoy** (main repara con el
  stub legacy, que no instala `pre-push`).
- `salud-hooks.bats` «sin STRIX_GUARD_INSTALLER y sin instalar-hooks, --reparar sale 2»: **ROJO hoy**.
- `salud-hooks.bats` «integracion: si el instalador real falla cerrado…»: **ROJO hoy**: el stub legacy copia el
  post-commit sin marca encima de `.xeon-strix-original`, así que `--reparar` sale 1 con «el original preservado
  CAMBIO». El test falla porque no aparece «fallo la reinstalacion» y porque cambió el sha del original, no por el
  código de salida.
- `salud-hooks.bats` «…el modo informe no exige instalador»: VERDE hoy y después (no regresión).
- Los 14 tests previos de `salud-hooks.bats` (`grep -c '^@test'` = 14 hoy): verdes (regresión). Con los 5 nuevos
  el archivo tiene 19 tests: hoy exactamente 4 `not ok` y 15 `ok`; tras la Tarea 2, 19 `ok`.

**Verificación**

1. Rojo de cada test nuevo, uno por comando:
   - `bash "$S/verificar.sh" mavis-gate-instalador-canonico 1 --rojo 'cd strix-guard && bats -f "sin STRIX_GUARD_INSTALLER, --reparar usa" tests/salud-hooks.bats'`
   - `bash "$S/verificar.sh" mavis-gate-instalador-canonico 1 --rojo 'cd strix-guard && bats -f "integracion: --reparar con el instalador canonico REAL" tests/salud-hooks.bats'`
   - `bash "$S/verificar.sh" mavis-gate-instalador-canonico 1 --rojo 'cd strix-guard && bats -f "sin instalar-hooks, --reparar sale 2" tests/salud-hooks.bats'`
   - `bash "$S/verificar.sh" mavis-gate-instalador-canonico 1 --rojo 'cd strix-guard && bats -f "si el instalador real falla cerrado" tests/salud-hooks.bats'`
   - Regresión de los previos: `bash "$S/verificar.sh" mavis-gate-instalador-canonico 1 'cd strix-guard && out="$(bats tests/salud-hooks.bats)"; test "$(grep -c "^not ok" <<<"$out")" -eq 4 && test "$(grep -c "^ok" <<<"$out")" -eq 15'`
2. Regresión en verde (el `pre-push.sha256` de `8534748` tiene el formato estándar `<hash>  pre-push`, comprobado
   por el arquitecto con `git show 8534748:strix-guard/hooks/pre-push.sha256`):
   `bash "$S/verificar.sh" mavis-gate-instalador-canonico 1 'cd strix-guard && test "$(bats --count tests/instalar-hook-canonico.bats)" -eq 12 && bats tests/instalar-hook-canonico.bats && cd hooks && sha256sum -c pre-push.sha256'`

**Commit**

`test(strix-guard): fija el instalador canonico y que salud-hooks no repare con la copia embebida vieja`
(rutas: `strix-guard/tests/instalar-hook-canonico.bats strix-guard/hooks/pre-push.sha256 strix-guard/tests/salud-hooks.bats`)

## Tarea 2 — salud-hooks.sh repara con el instalador canónico

**Pasos**

1. `strix-guard/verificacion/salud-hooks.sh:48-51` (las cuatro líneas desde `INSTALLER_RAW=…` hasta
   `read -r -a INSTALLER <<< "$INSTALLER_RAW"`, ambas incluidas) se reemplazan por este bloque literal, en este orden:

   ```bash
   # EL INSTALADOR. El canonico es "$DIR/instalar-hooks": lee la plantilla del
   # gate de la fuente unica (hooks/pre-push) y la instala byte a byte.
   #
   # POR QUE NO "strix-guard instalar-hook". Ese subcomando lleva DENTRO una
   # COPIA EMBEBIDA de una plantilla VIEJA (rango de rama nueva sin remoto
   # validado): reinstalar con el degradaria el hook v2 de la flota. No se
   # corrige dentro del escaner porque su sha256 esta pineado en los repos de la
   # flota (ver la cabecera de instalar-hooks).
   # El instalador puede llevar argumentos: se parte en piezas para invocarlo
   # sin quoting erroneo del comando completo.
   INSTALLER_RAW="${STRIX_GUARD_INSTALLER:-$DIR/instalar-hooks}"
   read -r -a INSTALLER <<< "$INSTALLER_RAW"
   # el instalador real toma el escaner de STRIX_GUARD_ESCANER (instalar-hooks:539): se acopla a $DIR
   export STRIX_GUARD_ESCANER="${STRIX_GUARD_ESCANER:-$DIR/strix-guard}"
   ```

   (Las líneas siguientes, `SUITES=` y `FUENTE=`, no cambian.)
2. Cabecera: la línea 34 pasa a ser `#   STRIX_GUARD_INSTALLER  (defecto "$STRIX_GUARD_DIR/instalar-hooks")` e
   inmediatamente después de ella, antes de `#   STRIX_GUARD_SUITES`, se inserta
   `#   STRIX_GUARD_ESCANER    (defecto "$STRIX_GUARD_DIR/strix-guard"; se exporta al instalador)`.
3. En `reparar()` (`salud-hooks.sh:308`), entre `log "== Modo --reparar =="` (`:310`) y el comentario
   `# 1) las suites del gate deben estar en verde…` (`:312`), inserta literal (con dos espacios de sangría):
   `command -v -- "${INSTALLER[0]}" >/dev/null 2>&1 || { error "no existe el instalador: ${INSTALLER[0]}"; exit 2; }`
   (solo en `--reparar`: el modo informe no necesita instalador, y el test «…el modo informe no exige instalador» lo
   fija; `command -v` acepta también un override del PATH como `STRIX_GUARD_INSTALLER="bash /ruta/x"`).
   Los números de línea son los de `a589de9`, antes de los pasos 1 y 2; ancla por el texto, no por el número.
4. No cambies nada más (el `setup` de `salud-hooks.bats:72` sigue exportando el legacy para los otros tests: es un
   stub del test, no el defecto).

**Tests de aceptación**

- Los 4 tests rojos de la Tarea 1 pasan a verde; `salud-hooks.bats` con 19 `ok` y ningún `not ok`.
- `salud-hooks.bats`, `instalar-hook-canonico.bats`, `instalar-hooks.bats` y `hooks-regression.bats` en verde.
- `shellcheck -x strix-guard/verificacion/salud-hooks.sh` sin hallazgos.

**Verificación**

`bash "$S/verificar.sh" mavis-gate-instalador-canonico 2 'cd strix-guard && test "$(bats tests/salud-hooks.bats | grep -c "^ok")" -eq 19 && bats tests/salud-hooks.bats tests/instalar-hook-canonico.bats tests/instalar-hooks.bats tests/hooks-regression.bats && cd .. && shellcheck -x strix-guard/verificacion/salud-hooks.sh'`

**Commit**

`fix(strix-guard): salud-hooks repara con el instalador canonico y no con la copia embebida vieja`
(ruta: `strix-guard/verificacion/salud-hooks.sh`)

## Tarea final

Cada uno con `bash "$S/verificar.sh" mavis-gate-instalador-canonico final '<comando>'`, todos en exit 0:

1. `cd strix-guard && bats tests/`
2. `shellcheck -x strix-guard/verificacion/salud-hooks.sh` (desde la raíz del worktree)
3. `red-team-fuzzer .`
4. `universal-pattern-detector --with-semgrep .`

Si `universal-pattern-detector` sale 0 con 0 archivos analizados (no analiza shell), se anota en el informe como
«sin cobertura», no como «sin hallazgos»; no es motivo de bloqueo.

5. `! git grep -nE 'STRIX_GUARD_INSTALLER=.*instalar-hook([^s]|$)' -- . ':!strix-guard/tests'` (ningún otro llamador
   del repo fija el subcomando legacy; medido por el arquitecto el 2026-12-10 sobre `a589de9`: sin coincidencias. Si
   aparece alguno: `bloqueo.md` con la lista; no se corrige fuera de alcance.)
6. `test -z "$(git status --short -- . ':!.superpowers')"` (sin cambios pendientes fuera de `.superpowers/`).

## Crítica ronda 4 (Opus, 10-dic)

Las 6 objeciones aplicadas: bloque literal de `:48-51` en el orden comentario → `INSTALLER_RAW` → `read` → export
(1); posición exacta de la línea de cabecera (2); test del modo informe sin instalador, conteos 15/19 (3); cita
`reparar()` en `:308` con ancla entre `:310` y `:312` (4); `cd` permitido dentro de la cadena de `verificar.sh` (5);
`git grep` de llamadores legacy y `git status` dentro de `verificar.sh … final` (6).

## BLOQUEADO tras 5 rondas (10-dic) — decisión de César pendiente

Crítica Opus ronda 5, objeción 1, comprobada por el arquitecto sobre `a589de9`: `sha256sum strix-guard/strix-guard` =
`cf5ef520…`, pero `strix-guard/tests/instalar-hooks.bats:18` y `strix-guard/tests/hallazgos-rango.bats:19` fijan
`PIN_FLOTA="da34f9b8…"` y lo exigen en `instalar-hooks.bats:73-77` y `hallazgos-rango.bats:136`
(`strix-guard/README.md:69` también cita `da34f9b8…`). Es decir: desde la PR #27 `bats tests/` ya está rojo en main y
`salud-hooks --reparar` aborta en producción. Ni la Tarea 2 ni la Tarea final pueden quedar en verde sin decidir el pin
de la flota: (a) aceptar `cf5ef520…` como nuevo pin (actualizar `PIN_FLOTA` en las dos suites y el README, un solo
valor compartido, y republicar los pins de la flota) o (b) devolver el escáner a `da34f9b8…`. Lo decide César; con la
decisión se re-planifica como `mavis-gate-instalador-canonico-r2`. Objeciones 2-6 de la ronda 5 (no exportar
`STRIX_GUARD_ESCANER` global sino pasarlo solo al instalador en `salud-hooks.sh:354`; comentario literal de
`instalar-hook-canonico.bats:34-35`; comentario del stub; regresión medida de los 12 tests traídos; `STRIX_GUARD_INSTALLER`
vacío → 2) quedan para ese re-plan. **No construir este plan.**

## Fuera de alcance

- `5d9961e` (ya en main) y `preflight-allowlist.bats` (rama allowlist, otro plan).
- Corregir la copia embebida dentro de `strix-guard/strix-guard` (cambiaría su sha256 pineado en la flota).
- Republicar los pins de la flota tras el cambio de sha del escáner de la PR #27 (lo decide César).
- Push, PR y merge (los hace el arquitecto tras APROBADO).
- El checkout `/home/cesar/Dev/scripts` y sus cambios ajenos.

PLAN_LISTO
