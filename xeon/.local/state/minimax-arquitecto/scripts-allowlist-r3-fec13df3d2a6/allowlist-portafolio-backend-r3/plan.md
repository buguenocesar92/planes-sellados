# Plan allowlist-portafolio-backend-r3: llevar la rama allowlist (APROBADA en r2) a main sin conflictos

Repo `buguenocesar92/scripts` (personal). Worktree NUEVO `/home/cesar/ai-worktrees/scripts-allowlist-r3`, rama
`bugfix/claude-allowlist-portafolio-backend-r3`, creada desde `origin/main` = `a589de9` (merge de la PR #27). La
base sellada de este plan es `a589de9`: la revisión verá exactamente lo que la rama allowlist aporta a main.
La rama de origen es `bugfix/claude-allowlist-portafolio-backend` (worktree
`/home/cesar/ai-worktrees/scripts-allowlist-portafolio`, punta `7c693dc8a6b390f7ab45c4ea6b516929f35aec85`): NO se
toca ni se reescribe.

## Datos de cliente: no

Solo tests del gate con claves sintéticas generadas en tiempo de ejecución.

## Diagnóstico

Medido hoy (2026-12-10):

1. La rama `bugfix/claude-allowlist-portafolio-backend` tiene `revision-3.md` con `VEREDICTO: APROBADO` (slug
   `allowlist-portafolio-backend-r2`, base sellada `4073674`), pero está **353 commits detrás de main** y nunca se
   publicó. Su primer commit propio, `5d9961e` (gate: artefactos de build, cuota, rango `--not --remotes`), nunca se
   revisó: es la base de r1. El código del escáner de `5d9961e` ya llegó a main por otra vía.
2. `git merge-tree --write-tree origin/main 7c693dc` → un solo conflicto: `strix-guard/tests/hooks-regression.bats`.
   - Lado rama (`5d9961e`): renombra el test `pre-push: con la ref remota nueva el rango es el sha local` a
     `…el rango son los commits NO publicados` y espera `llamada secreto $local --not --remotes $top`.
   - Lado main: ese mismo test ya existe como `pre-push: con la ref remota nueva el rango excluye los remotos`
     (`origin/main:strix-guard/tests/hooks-regression.bats:410-418`) con la misma aserción, dentro de un archivo
     muy ampliado. **Resolución: la versión de main, entera** (se descarta el lado rama porque main ya fija la
     misma aserción; la Tarea 1 lo demuestra ejecutando ese test por nombre).
3. En el árbol fusionado, `strix-guard/strix-guard` queda **idéntico** a main (blob `d304c523`): el escáner, cuyo
   sha256 está pineado en la flota, no cambia. Es invariante de este plan.
4. Lo que la fusión aporta de verdad a main (`git diff --stat origin/main <arbol fusionado>`):
   - `strix-guard/allowlist/README.md` (documentación de la allowlist acotada por commit y ruta);
   - `strix-guard/tests/preflight-allowlist.bats` (nuevo en main, 12 tests, con el helper de clave AWS aleatoria de r2);
   - `strix-guard/tests/secreto-gate.bats` (+2 tests: rama nueva con patrón en commit intermedio, rango nuevo lo ve y
     el viejo no; 15 → 17 tests, sin nombres duplicados);
   - `strix-guard/verificacion/pre-vuelo.sh:15-18,236-240` (corre también `preflight-allowlist.bats`).
5. Pre-vuelo con stub: `pre-vuelo.sh:183-190` pone primero en el `PATH` un gitleaks falso que siempre sale 0.
   El arquitecto lo reprodujo hoy en el worktree de origen (`PATH="<stub>:$PATH" bats tests/preflight-allowlist.bats`):
   12/12 `ok`, con (j) y (k) en `# skip` (sin allowlist del operador en `strix-guard/allowlist/`). La Tarea 2 lo
   vuelve a probar sobre el árbol fusionado.
6. Skips por diseño: `preflight-allowlist.bats:271-273` (j) se salta sin `allowlist/plataforma-graneros.toml` y
   `:290-292` (k) sin `portafolio-backend.toml` ni `STRIX_GUARD_ALLOWLIST_DIR_REAL`. En este repo SIEMPRE se saltan
   (la allowlist real es configuración del operador, fuera del repo). Se aceptan exactamente esos dos skips.
7. `red-team-fuzzer --help` → `usage: red-team-fuzzer [-h] [--base BASE] …` / `--base BASE  ref git contra la que se
   calcula el diff`: la opción existe.
8. Skips de las 12 suites de `strix-guard/tests/` (medido el 2026-12-10 con `grep -n skip` sobre `a589de9`):
   `strix-guard.bats:540` es el único incondicional; todos los demás son `command -v gitleaks … || skip` y no saltan
   con gitleaks instalado (`hallazgos-rango.bats:237,253`, `instalar-hooks.bats:352`, `gate-regression.bats:363`,
   `secreto-gate.bats` varios). `hallazgos-marcador`, `post-rotacion`, `propagar-instalador-real`,
   `propagar-hooks-rango` y `salud-hooks` no tienen ningún `skip`. Con la fusión se suman (j) y (k) de
   `preflight-allowlist.bats`: total esperado en `bats tests/*.bats`, exactamente 3 skips.

Esta versión resuelve las 7 objeciones de la crítica Opus (ronda 1, 2026-12-10): skips (j)/(k) aceptados por
nombre, pre-vuelo con stub probado, shellcheck comparado con `-eq` y presencia comprobada, límites de
`.superpowers/`, índice sin conflictos y commit de fusión, `--base` citado, test de main ejecutado por nombre; y las 4 de la ronda 2 (fusión por SHA con padres comprobados,
exactamente dos skips, Tarea 2 sin rojo explícito, alcance real del gitleaks falso) y las 3 de la ronda 3
(entorno de bats sin la allowlist del operador, gitleaks que ejecuta el gate, PARA en la Tarea final) y las 6 de la ronda 4 (cadena `&&` en la línea 3 de la Tarea 2,
`STRIX_GUARD_GITLEAKS_BIN` anulada, skips contados en toda línea de bats con la lista exacta de skips admitidos,
lista de aceptación de la Tarea 2 sin cortar).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una fusión con resolución de un conflicto de tests; no hay diseño nuevo.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación pasa por
  `env -C /home/cesar/ai-worktrees/scripts-allowlist-r3 bash "$S/verificar.sh" allowlist-portafolio-backend-r3 <N|final> [--rojo] '<comando>'`.
  Nunca `cd` en tus propios comandos (dentro del `'<comando>'` sí se puede).
- TDD: el `--rojo` primero (debe salir 0), después el cambio, después la verificación en verde.
- Commits en español, sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`, sin `SKIP_PREPUSH`.
- Prohibido: Docker, `git reset --hard`, `rebase`, borrar ramas o worktrees, push, PR, merge a main, editar
  `verificacion.txt` a mano, tocar el worktree `/home/cesar/ai-worktrees/scripts-allowlist-portafolio` y el checkout
  `/home/cesar/Dev/scripts`, y modificar `strix-guard/strix-guard`.
- Comandos pesados (bats de gitleaks) con `~/bin/carga-segura <etiqueta> -- <comando>` si la carga del host lo pide;
  nunca subir `CARGA_MAX`.
- Si un test es contradictorio o la fusión trae más conflictos que el del Diagnóstico, PARA y escribe
  `.superpowers/minimax/allowlist-portafolio-backend-r3/bloqueo.md` con la salida literal.

## Tarea 1 — Fusionar la rama allowlist en la rama r3 resolviendo el único conflicto

**Pasos**

1. Rojo (antes de fusionar, el archivo de tests de la allowlist no existe en main):
   `verificar.sh … 1 --rojo 'test -f strix-guard/tests/preflight-allowlist.bats'`.
2. Precondición: `test "$(git -C <worktree> rev-parse HEAD)" = "$(git -C <worktree> rev-parse a589de9)"` (si no, PARA).
   Fusiona el SHA literal, no el nombre de la rama:
   `git -C /home/cesar/ai-worktrees/scripts-allowlist-r3 merge --no-ff --no-commit 7c693dc8a6b390f7ab45c4ea6b516929f35aec85`.
   Debe quedar en conflicto SOLO `strix-guard/tests/hooks-regression.bats` (`git diff --name-only --diff-filter=U`).
   Si hay otro archivo en conflicto, PARA (bloqueo.md).
3. Resuelve tomando la versión de main entera:
   `git -C <worktree> checkout a589de9 -- strix-guard/tests/hooks-regression.bats`.
   Luego: `test -z "$(git -C <worktree> diff --name-only --diff-filter=U)"` (si no sale 0, PARA).
4. Comprueba el invariante del escáner antes de commitear:
   `git -C <worktree> diff --quiet a589de9 -- strix-guard/strix-guard strix-guard/tests/hooks-regression.bats`
   (sale 0). Si no, PARA.
5. Commit de fusión (es la única forma de commit de esta tarea; no uses `--only` porque es un merge):
   `git -C <worktree> commit -m 'merge: trae la allowlist de portafolio-backend (r2 aprobada) sobre main; hooks-regression queda como en main, que ya fija el rango nuevo'`.

**Tests de aceptación**

- `test -f strix-guard/tests/preflight-allowlist.bats`: ROJO hoy, verde tras la fusión.
- Invariante: `git diff --quiet a589de9 -- strix-guard/strix-guard strix-guard/tests/hooks-regression.bats` → 0.
- `git diff --name-only a589de9 HEAD` lista EXACTAMENTE estos 4 archivos (más nada fuera de `.superpowers/`):
  `strix-guard/allowlist/README.md`, `strix-guard/tests/preflight-allowlist.bats`,
  `strix-guard/tests/secreto-gate.bats`, `strix-guard/verificacion/pre-vuelo.sh`.
- Lo que entra en `.superpowers/` es solo evidencia de los slugs de la allowlist
  (`.superpowers/minimax/allowlist-portafolio-backend/` y `…-r2/`).
- `HEAD` es un commit de fusión (`HEAD^2` existe).
- El test de main `pre-push: con la ref remota nueva el rango excluye los remotos` corre (exactamente 1) y pasa.

**Verificación** (cada línea, un `verificar.sh … 1 '<comando>'`):

1. `test -f strix-guard/tests/preflight-allowlist.bats && git diff --quiet a589de9 -- strix-guard/strix-guard strix-guard/tests/hooks-regression.bats && test "$(git diff --name-only a589de9 HEAD -- . ":(exclude).superpowers" | sort | tr "\n" " ")" = "strix-guard/allowlist/README.md strix-guard/tests/preflight-allowlist.bats strix-guard/tests/secreto-gate.bats strix-guard/verificacion/pre-vuelo.sh "`
2. `test -z "$(git diff --name-only a589de9 HEAD -- .superpowers | grep -v "^\.superpowers/minimax/allowlist-portafolio-backend\(-r2\)\?/")" && test "$(git rev-parse HEAD^1)" = "$(git rev-parse a589de9)" && test "$(git rev-parse HEAD^2)" = 7c693dc8a6b390f7ab45c4ea6b516929f35aec85`
3. `grep -qF -- "--not --remotes" strix-guard/tests/hooks-regression.bats && cd strix-guard && out="$(bats -f "rango excluye los remotos" tests/hooks-regression.bats)"; rc=$?; printf "%s\n" "$out"; test $rc -eq 0 && test "$(grep -c "^ok" <<<"$out")" -eq 1 && ! grep -q "# skip" <<<"$out"`

**Commit**

El commit de fusión del paso 5 (mensaje literal ahí).

## Tarea 2 — Las suites del gate en verde sobre el árbol fusionado

No se cambia código: solo se demuestra que lo fusionado funciona sobre main. Si algo falla, PARA y escribe
`bloqueo.md` con la salida (no "arregles" tests: el arquitecto replanifica).

**Tests de aceptación**

- `preflight-allowlist.bats`: 12 tests, todos `ok` (incluye el helper de clave AWS aleatoria de r2 y la no-regresión
  con gitleaks 8.30.1). Se aceptan EXACTAMENTE dos `# skip`: `preflight (j)` y `preflight (k)` (Diagnóstico 6).
- `secreto-gate.bats`: 17 tests, todos `ok` sin ningún `# skip` (`gitleaks version` = `8.30.1`).
- `preflight-allowlist.bats` pasa bajo el entorno de `pre-vuelo.sh` (stub de gitleaks primero en el `PATH`); el gate
  ignora el stub porque `strix-guard/strix-guard:172` antepone las rutas del sistema al `PATH` (precondición
  comprobada en la línea 3). Esto prueba que el pre-vuelo no rompe la suite, no que la suite pase con un gitleaks
  falso.

- `hooks-regression.bats`, `gate-regression.bats`, `strix-guard.bats`, `pre-push-wrapseguro.bats`: verdes
  (regresión de main).
- `bash -n strix-guard/verificacion/pre-vuelo.sh` y el conteo de avisos de `shellcheck -x` IGUAL (`-eq`) al de
  `a589de9`, medidos los dos sobre un archivo con la misma ruta relativa.

Sin `--rojo` en esta tarea: no cambia código; el rojo de la fusión es el de la Tarea 1.

**Verificación** (cada línea, un `verificar.sh … 2 '<comando>'`):

1. `test -z "${STRIX_GUARD_GITLEAKS_BIN:-}" || { echo "STRIX_GUARD_GITLEAKS_BIN definido"; exit 1; }; test "$(/usr/local/bin/gitleaks version)" = "8.30.1" && test ! -e /usr/local/sbin/gitleaks && { ! test -e "$HOME/.local/bin/gitleaks" || cmp -s "$HOME/.local/bin/gitleaks" /usr/local/bin/gitleaks; }`
   (medido hoy: `/usr/local/bin/gitleaks` y `~/.local/bin/gitleaks` son el mismo binario 8.30.1; no hay
   `/usr/local/sbin/gitleaks`; así la versión verificada es la que ejecuta el gate, sea cual sea el `PATH`).
2. `test -z "$(ls strix-guard/allowlist/*.toml 2>/dev/null)" && cd strix-guard && test "$(bats --count tests/preflight-allowlist.bats)" -eq 12 && test "$(bats --count tests/secreto-gate.bats)" -eq 17 && out="$(env -u STRIX_GUARD_ALLOWLIST_DIR_REAL -u PORTAFOLIO_BACKEND_DIR -u STRIX_GUARD_GITLEAKS_BIN bats tests/preflight-allowlist.bats tests/secreto-gate.bats)"; rc=$?; printf "%s\n" "$out"; test $rc -eq 0 && test "$(grep "# skip" <<<"$out" | grep -vc -e "preflight (j)" -e "preflight (k)")" -eq 0 && test "$(grep -c "# skip" <<<"$out")" -eq 2 && test "$(grep "# skip" <<<"$out" | grep -c "preflight (j)")" -eq 1 && test "$(grep "# skip" <<<"$out" | grep -c "preflight (k)")" -eq 1`
3. `grep -q "export PATH=\"\$HOME/.local/bin:/usr/local/sbin:/usr/local/bin" strix-guard/strix-guard || { echo "el gate ya no antepone las rutas del sistema al PATH"; exit 1; }; d=$(mktemp -d) && printf "#!/usr/bin/env bash\nif [[ \"\${1:-}\" == version ]]; then echo \"gitleaks stub 0.0.0\"; exit 0; fi\nexit 0\n" > "$d/gitleaks" && chmod +x "$d/gitleaks" && cd strix-guard && out="$(PATH="$d:$PATH" env -u STRIX_GUARD_ALLOWLIST_DIR_REAL -u PORTAFOLIO_BACKEND_DIR -u STRIX_GUARD_GITLEAKS_BIN bats tests/preflight-allowlist.bats)"; rc=$?; printf "%s\n" "$out"; test $rc -eq 0 && test "$(grep -c "^ok" <<<"$out")" -eq 12 && test "$(grep -c "# skip" <<<"$out")" -eq 2 && test "$(grep "# skip" <<<"$out" | grep -c "preflight (j)")" -eq 1 && test "$(grep "# skip" <<<"$out" | grep -c "preflight (k)")" -eq 1`
   (todo encadenado: si falla el `grep` del `PATH`, `mktemp`, `printf` o `chmod`, la línea sale distinto de 0 sin
   correr `bats`; `rc` es el de `bats`).
4. `cd strix-guard && out="$(env -u STRIX_GUARD_GITLEAKS_BIN bats tests/hooks-regression.bats tests/gate-regression.bats tests/strix-guard.bats tests/pre-push-wrapseguro.bats)"; rc=$?; printf "%s\n" "$out"; test $rc -eq 0 && test "$(grep -c "# skip" <<<"$out")" -eq 1 && test "$(grep "# skip" <<<"$out" | grep -c "pre-push reenvia stdin al hook previo y coexiste con setup-ai-gitflow.sh")" -eq 1`
   (el único skip admitido es el incondicional de main, `strix-guard/tests/strix-guard.bats:540`, «conflicto real con
   setup-ai-gitflow.sh»; los demás `skip` de estas suites solo saltan sin gitleaks, y la línea 1 exige gitleaks 8.30.1).
5. `command -v shellcheck >/dev/null || { echo "falta shellcheck"; exit 1; }; bash -n strix-guard/verificacion/pre-vuelo.sh && t=$(mktemp -d) && git archive a589de9 strix-guard/verificacion/pre-vuelo.sh | tar -x -C "$t" && a=$(cd "$t" && shellcheck -x -f gcc strix-guard/verificacion/pre-vuelo.sh | wc -l); b=$(shellcheck -x -f gcc strix-guard/verificacion/pre-vuelo.sh | wc -l); echo "antes=$a despues=$b"; test "$b" -eq "$a"`
6. `cd strix-guard && out="$(env -u STRIX_GUARD_GITLEAKS_BIN bats tests/hallazgos-marcador.bats tests/hallazgos-rango.bats tests/instalar-hooks.bats tests/post-rotacion.bats tests/propagar-instalador-real.bats tests/propagar-hooks-rango.bats tests/salud-hooks.bats)"; rc=$?; printf "%s\n" "$out"; test $rc -eq 0 && test "$(grep -c "# skip" <<<"$out")" -eq 0`
   (las 7 suites que no corren en las líneas 2-4; con gitleaks instalado no tienen ningún skip, Diagnóstico 8).

Si la línea 3 falla, PARA y escribe `bloqueo.md` (el arquitecto replanifica `pre-vuelo.sh`); no toques el archivo.

**Commit**

Ninguno (la tarea no cambia archivos versionados).

## Tarea final

Cada uno con `verificar.sh … final '<comando>'`, todos exit 0:

1. `cd strix-guard && out="$(env -u STRIX_GUARD_ALLOWLIST_DIR_REAL -u PORTAFOLIO_BACKEND_DIR -u STRIX_GUARD_GITLEAKS_BIN bats tests/*.bats)"; rc=$?; printf "%s\n" "$out"; test $rc -eq 0 && test "$(grep -c "# skip" <<<"$out")" -eq 3 && test "$(grep "# skip" <<<"$out" | grep -c -e "preflight (j)" -e "preflight (k)" -e "pre-push reenvia stdin al hook previo y coexiste con setup-ai-gitflow.sh")" -eq 3`
   (skips admitidos, exactamente tres: `preflight (j)`, `preflight (k)` y el incondicional de `strix-guard.bats:540`).
2. `git diff --quiet a589de9 -- strix-guard/strix-guard`
3. `~/bin/carga-segura esc-rtf -- red-team-fuzzer --base a589de9 .` (`--base` existe: Diagnóstico 7; el diff desde
   `a589de9` incluye la evidencia de `.superpowers/` que entra con la fusión, así que también se escanea)
4. `~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep --base a589de9 .`
   (`universal-pattern-detector --help`: `--base BASE  ref git contra la que se calcula el diff`; sin `--todo` analiza
   solo el diff, así que un hallazgo preexistente de main fuera de los 4 archivos fusionados no la hace fallar).
5. `s=$(git status --porcelain -- strix-guard) || exit 1; test -z "$s"`

Si `universal-pattern-detector` sale 0 con 0 archivos analizados (no analiza shell), se anota como «sin cobertura»,
no como «sin hallazgos».

Si cualquier línea sale distinto de 0, PARA y escribe `bloqueo.md` con la salida literal; no edites tests ni código.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (7, 4, 3, 6 y 2 objeciones). Las dos de la ronda 5 quedaron aplicadas en esta versión y
no se re-sella con crítica (tope de 5 rondas, decisión de César del 10-dic):

1. *Skips no medidos en 7 suites de la Tarea final.* Aplicada: Diagnóstico 8 (medición estática por archivo:línea) y
   Tarea 2, línea 6 (esas 7 suites con 0 skips). Es menor: no cambia código ni tests; solo agrega una comprobación
   anterior a la Tarea final, y los únicos `skip` de esas suites dependen de gitleaks, que la Tarea 2, línea 1, exige.
2. *`universal-pattern-detector` sin base.* Aplicada: `--base a589de9` (opción comprobada en `--help`). Es menor: sin
   `--todo` el detector ya analiza solo el diff; la opción solo fija la base explícita, igual que en `red-team-fuzzer`.

Ninguna toca seguridad ni deja un test trivial o imposible; el revisor Opus comprueba ambas en `verificacion.txt`.

## Fuera de alcance

- Tocar o reescribir la rama `bugfix/claude-allowlist-portafolio-backend` y su worktree.
- La rama `feature/mavis-gate-wrapper-v2-2026-10-20` (su `8534748` va en el plan `mavis-gate-instalador-canonico`).
- La allowlist real de `portafolio-backend` (configuración del operador, fuera del repo).
- Push, PR y merge (los hace el arquitecto tras APROBADO).

PLAN_LISTO
