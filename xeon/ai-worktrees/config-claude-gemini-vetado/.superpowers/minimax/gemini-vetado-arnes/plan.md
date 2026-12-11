Zona no sensible (arnés de la skill; no toca credenciales: impide justamente que se toque la sesión de agy). Pedido de Brain (6-dic, prioritario): hoy una sesión volvió a pedir gemini por el arnés con `ARQ_CRITICOS` y se borró otra vez la sesión de agy de César. Construye sonnet por suscripción, headless (roles del 6-dic de César, memoria `feedback-gasto-minimo-claude-20261204`; el lanzador de MiniMax está roto hasta `minimax-entorno-minimo-r3`). Revisión: `COPILOT_ARQUITECTO_MODEL=auto ARQUITECTO_CADENA=copilot,claude CLAUDE_REVISOR_MODEL=opus`.

# gemini-vetado-arnes: el arnés rechaza gemini como crítico mientras no esté agy-token-vuelta

`K=skills/minimax-con-arquitecto-claude`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Base: b8d216e (main de config-claude). Rama `fix/gemini-vetado-arnes`, worktree `~/ai-worktrees/config-claude-gemini-vetado`.

## Datos de cliente: no

## Diagnóstico

- b8d216e sacó gemini de `CRITICOS_DEFECTO` (`$K/scripts/criticos.sh:36-38`), pero `criticos_validos` (`:687-690`) sigue aceptando `gemini` en `ARQ_CRITICOS`, y `criticar_plan` (`:695-735`) llama a `_critico_gemini` (`:472`), que hace una copia efímera de `~/.gemini` (`:560-590`). Con esa copia agy refresca el token, rota el refresh token y deja inválida la sesión real de César (6-dic, dos veces).
- `consultas.log` muestra `criticar gemini` hasta las 15:20 del 6-dic, después de instalar b8d216e (15:01): alguien lo pidió explícito. Hay al menos 30 scripts en scratchpads de otras sesiones y dos en `~/ai-worktrees/_carriles` con `ARQ_CRITICOS=…gemini…` (grep del arquitecto, 6-dic).
- La validación de entorno de `claude-arquitecto.sh` (`_validar_entorno`, `:62-90`, llamada en `:610` antes de cualquier acción con slug, `criticar` y `sellar` incluidas) ya llama a `criticos_validos` (`:70`) y muere con `die` (`comun.sh:9`, sale 1) antes de gastar modelo.
- Los tests de `criticos.bats` y `critico-gemini-copia.bats` usan gemini con un HOME temporal (`criticos.bats:79`, `critico-gemini-copia.bats:17`) y mocks de `agy` y `bwrap`: el daño solo ocurre con el `~/.gemini` real.
- Revisado y fuera: `~/Dev/scripts/frontier-architect:99-110` llama a `agy` directo con el `~/.gemini` real, sin copia (es el «agy directo» permitido). `gemini_lectura` de `proveedores.sh:434-450` (revisor) monta el `~/.gemini` real con `--bind`, sin copia.

**HOME de quienes piden gemini (objeción de la crítica, ronda 7):** `claude-switch` (`~/.local/bin/claude-switch`) no reasigna `HOME` (`grep -nE '(^|[^_A-Z])HOME=' ~/.local/bin/claude-switch` no da nada; `:12` solo lo lee), y en `~/Dev/_carriles` no hay scripts con `ARQ_CRITICOS=…gemini` ni con `HOME=` (grep del 6-dic, vacío). Las sesiones que podían pedir gemini corren con el HOME real, que es justo lo que la guarda veta. Un HOME distinto con un `~/.gemini` copiado a mano queda fuera de alcance (ver abajo).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una guarda en una validación existente.

## Diseño

- Nueva constante en `$K/scripts/criticos.sh`, después de `CRITICO_GEMINI_ARCHIVOS` (`:47-55`): `readonly -a CRITICO_GEMINI_CREDENCIALES=(oauth_creds.json google_accounts.json antigravity-cli/antigravity-oauth-token)`. El `cmp` recorre solo esta lista: `settings.json` e `installation_id` no son credenciales y darían falsos positivos (un `settings.json` con `{}` es común).
- Nueva función en `$K/scripts/criticos.sh`, junto a `criticos_validos`:

  ```
  # gemini_critico_vetado: 0 si ARQ_CRITICOS pide gemini y el ~/.gemini en uso es el real (la copia
  # efímera rota el refresh token y borra la sesión de agy de César). Compara el directorio de
  # credenciales, no el HOME, para que un symlink no lo esquive, y veta también una copia idéntica
  # (cmp, sin imprimir contenido) de cualquier archivo de credenciales; si no se puede saber el home
  # real, veta (falla cerrado). No cubre copias transformadas (reformateadas o viejas) de la credencial.
  # Se levanta al instalar agy-token-vuelta.
  gemini_critico_vetado() {
    local lista="${ARQ_CRITICOS:-$CRITICOS_DEFECTO}" real
    [[ ",$lista," == *,gemini,* ]] || return 1
    real="$(getent passwd "$(id -u)" 2>/dev/null | cut -d: -f6)"
    [[ -n "$real" ]] || return 0
    [[ "$(realpath -m -- "$HOME/.gemini")" == "$(realpath -m -- "$real/.gemini")" ]] && return 0
    local f
    for f in "${CRITICO_GEMINI_CREDENCIALES[@]}"; do
      [[ -f "$real/.gemini/$f" && -f "$HOME/.gemini/$f" ]] && cmp -s -- "$HOME/.gemini/$f" "$real/.gemini/$f" && return 0
    done
    return 1
  }
  ```

- `claude-arquitecto.sh`, `_validar_entorno`, justo después de la línea 70: `if [[ "$accion" == criticar || ( "$accion" == sellar && "${ARQ_CRITICA_PLAN:-1}" != 0 ) ]] && gemini_critico_vetado; then _gemini_veto_registrar; die "gemini por el arnés deshabilitado: usar agy directo (ARQ_CRITICOS sin gemini)"; fi` (con `if`, no con `&&`: así no depende de no ser la última línea de la función). `_gemini_veto_registrar` (nueva, en `criticos.sh`, literal: `_gemini_veto_registrar() { mkdir -p "$ARQ_GLOBAL" 2>/dev/null || true; printf '%s criticar gemini vetado %s\n' "$(date -Iseconds)" "$(basename -- "$PWD")" >> "$ARQ_GLOBAL/vetos-gemini.log" 2>/dev/null || true; return 0; }`): deja rastro de qué repos siguen pidiendo gemini aunque `die` corte antes de `iniciar`. `accion` es la global de `:58`. Solo esas dos acciones usan críticos, y `sellar` con `ARQ_CRITICA_PLAN=0` no llama a ninguno (`claude-arquitecto.sh:1354-1357`), así que la salida explícita documentada sigue disponible: `revisar`, `confirmar`, `estado`, `pendientes` y `planificar` siguen funcionando aunque el entorno traiga gemini en `ARQ_CRITICOS`.
- Defensa en profundidad en `criticar_plan`, en un solo punto: justo después de `mkdir -p "$STATE" "$WORK"` (`criticos.sh:704`) y antes de `CRITICO_NOMBRE=""` (`:705`) (un plan inválido sigue cayendo antes en `plan-invalido`, y `$STATE` ya existe): `if gemini_critico_vetado; then echo "crítica: gemini por el arnés deshabilitado: usar agy directo" >&2; _critico_registrar gemini vetado; printf 'ninguno\n' > "$STATE/critico-plan.txt"; return 1; fi`.
- Comentarios: `criticos.sh:692-694` pasa a decir «si ninguno responde (o gemini queda vetado), `sellar` no sella»; `criticos.sh:2` y `:37`, `claude-arquitecto.sh:10` y `:40` y `tests/criticos.bats:2` dicen ahora que gemini queda **rechazado** con el `~/.gemini` real hasta instalar agy-token-vuelta (no «gemini con ARQ_CRITICOS»).
- `SKILL.md`, dos líneas: en `:60` el paréntesis «(gemini solo pidiéndolo: `ARQ_CRITICOS=gemini,…`)» pasa a «(gemini queda rechazado por el arnés con el `~/.gemini` real hasta instalar agy-token-vuelta: para una crítica de Gemini, usar agy directo)», y en la lista de resultados de esa misma línea se agrega `` `vetado` `` después de `` `sesion-minimax` ``; en la fila de la tabla `:300`, «gemini solo pidiéndolo (`ARQ_CRITICOS=gemini,…`)» pasa a «gemini rechazado con el `~/.gemini` real hasta agy-token-vuelta (usar agy directo)». Y en la misma frase de `:60`, al final: «Cada rechazo queda anotado, sin contenido, en `$ARQ_GLOBAL/vetos-gemini.log`.» Únicos cambios en `SKILL.md`.

## Tarea 1: tests en rojo (solo tests)

El constructor agrega al final de `$K/tests/criticos.bats`, agrega el mock de `getent` al `setup` de `criticos.bats` y `critico-gemini-copia.bats` (usa sus helpers: `setup`, `plan`, `estado`, `llamadas`, `sellado`, `$ARQ`, `$MOCKDIR`), cambia el comentario de `:2` y se detiene sin tocar `scripts/` ni `SKILL.md`.

**`setup` de los dos archivos.** En el `setup()` de `criticos.bats` y de `critico-gemini-copia.bats`, justo después de la línea que exporta `PATH="$MOCKDIR:$PATH"` (`criticos.bats:103`, `critico-gemini-copia.bats:64`), se agrega un mock de `getent` que da un home real inexistente: `printf '#!/bin/sh\n[ "$1" = passwd ] || exec /usr/bin/getent "$@"\necho "x:x:%s:%s::%s:/bin/bash"\n' "$(id -u)" "$(id -g)" "$T/home-real-inexistente" > "$MOCKDIR/getent"; chmod +x "$MOCKDIR/getent"` (solo responde a `passwd`; otro subcomando va al `getent` real). Comprobado por el arquitecto el 6-dic con `grep -ln 'ARQ_CRITICOS.*gemini' tests/*.bats`: solo `criticos.bats` y `critico-gemini-copia.bats` usan gemini, y ningún script ni test usa `getent` hoy. Así ningún test compara contra el `~/.gemini` de quien los corre (`criticos.bats:3-4`) y los tests existentes con gemini no dependen de su contenido. Es el único cambio en `critico-gemini-copia.bats`.

**Ningún test usa el HOME real.** Todos corren con el `HOME=$T/home` del `setup`. Para simular «este es el home real», cada gv **sobrescribe** dentro del test el mock de `getent` del `setup`, con la misma forma (solo `passwd`) y el home `$T/home`: `printf '#!/bin/sh\n[ "$1" = passwd ] || exec /usr/bin/getent "$@"\necho "x:x:%s:%s::%s:/bin/bash"\n' "$(id -u)" "$(id -g)" "$T/home" > "$MOCKDIR/getent"; chmod +x "$MOCKDIR/getent"`. Los tests existentes conservan el mock del `setup` (home inexistente) y siguen usando gemini como hoy.

Los cinco tests van al final del archivo en el orden gv1, gv2, gv3, gv4, gv5 (la verificación cuenta las posiciones). Nombres literales de los tests: `@test "gv1: criticar rechaza gemini con el ~/.gemini real"`, `@test "gv2: sellar rechaza gemini segundo y estado no"`, `@test "gv3: gemini_critico_vetado unidad"` y `@test "gv4: defensa de criticar_plan"` y `@test "gv5: SKILL.md y comentarios dicen que gemini está vetado"`.

- **gv1: `criticar` rechaza gemini.** Mock de `getent`; `plan "" ""` (sin el marcador de datos de cliente: en la fase roja gemini se omite y el mock de agy no corre); `ARQ_CRITICOS=gemini run bash "$ARQ" criticar demo`. Aserciones: `grep -q 'criticar gemini vetado' "$XDG_STATE_HOME/minimax-arquitecto/vetos-gemini.log"`, `[ "$status" -eq 1 ]`, `[[ "$output" == *"claude-arquitecto: gemini por el arnés deshabilitado: usar agy directo"* ]]` (prefijo de `die`, `comun.sh:9`: prueba que cortó `_validar_entorno` y no la defensa de `criticar_plan`), `[ -z "$(estado)" ]` (el directorio del slug lo crea el `mkdir -p "$STATE"` de la acción, `claude-arquitecto.sh:1341` y `:1364`; si `_validar_entorno` corta antes, no existe), `[ "$(llamadas agy)" -eq 0 ]` y `[ ! -s "$HOME/mockout/orden" ]`.
- **gv2: `sellar` lo rechaza con gemini segundo, y `estado` no.** Misma preparación; `ARQ_CRITICOS=copilot,gemini run bash "$ARQ" sellar demo`. Aserciones: `[ "$status" -eq 1 ]` (la salida de `die`, no la 6 de la cadena), el mensaje con el prefijo `claude-arquitecto: ` como en gv1, `[ -z "$(estado)" ]`, `[ "$(llamadas agy)" -eq 0 ]`, `[ ! -s "$HOME/mockout/orden" ]` y `run sellado; [ "$status" -ne 0 ]`. Después, `ARQ_CRITICOS=copilot,gemini run bash "$ARQ" estado`: `[ "$status" -eq 0 ]` y `[[ "$output" != *"gemini por el arnés deshabilitado"* ]]`. Igual con `ARQ_CRITICOS=copilot,gemini run bash "$ARQ" pendientes`: `[ "$status" -eq 0 ]` y sin el mensaje. Después, `ARQ_CRITICA_PLAN=0 ARQ_CRITICOS=gemini run bash "$ARQ" sellar demo` → `[ "$status" -eq 0 ]` (la salida explícita no queda bloqueada). Por último, con un repo nuevo (`nuevo_repo "$T/repo2"`, que deja un plan con marcador), `unset ARQ_CRITICOS`, `responder copilot-worker default "$OK_TXT"` y `run bash "$ARQ" sellar demo` → `[ "$status" -eq 0 ]`, `[ "$(find "$XDG_STATE_HOME" -path '*/demo/plan.md' -type f | wc -l)" -eq 2 ]` (el de `repo` del paso anterior y el de `repo2`) y `[ "$(grep -l '^copilot' "$XDG_STATE_HOME"/minimax-arquitecto/*/demo/critico-plan.txt | wc -l)" -eq 1 ]` (el valor por defecto sigue sellando con el home «real», criticado por copilot). Por último, `ARQ_CRITICOS=copilot,gemini run bash "$ARQ" confirmar demo` y `[[ "$output" != *"gemini por el arnés deshabilitado"* ]]` (muere por «no hay APROBADO-PROVISIONAL pendiente», `claude-arquitecto.sh:1373`, después de pasar por `_validar_entorno`).
- **gv3: unidad de `gemini_critico_vetado`.** Cada caso lleva su aserción `[ "$status" -eq N ]` justo después de su `u`, en el mismo shell (sin subshells). Con `u() { run bash -c 'source "$1/comun.sh"; source "$1/criticos.sh"; gemini_critico_vetado' _ "$BATS_TEST_DIRNAME/../scripts"; }` y el mock de `getent`:
  - `ARQ_CRITICOS=opus,gemini u` → `[ "$status" -eq 0 ]`;
  - `ARQ_CRITICOS=copilot,opus u` → 1;
  - `unset ARQ_CRITICOS; u` → 1 (el defecto no lleva gemini);
  - `ARQ_CRITICOS=geminis u` → 1 (palabra exacta);
  - `mkdir -p "$T/otro/.gemini"; echo '{"x":1}' > "$T/otro/.gemini/oauth_creds.json"; HOME="$T/otro" ARQ_CRITICOS=gemini u` → 1 (otro HOME con credenciales distintas);
  - `echo '{}' > "$T/home/.gemini/settings.json"; cp "$T/home/.gemini/settings.json" "$T/otro/.gemini/"; HOME="$T/otro" ARQ_CRITICOS=gemini u` → 1 (un `settings.json` idéntico no es credencial: no veta);
  - `cp "$T/home/.gemini/oauth_creds.json" "$T/otro/.gemini/"; HOME="$T/otro" ARQ_CRITICOS=gemini u` → 0 (copia idéntica de la credencial «real»);
  - `mv "$T/home/.gemini" "$T/gemini-bak"; mkdir -p "$T/home/.gemini"; rm -rf "$T/otro"; mkdir -p "$T/otro"; ln -s "$T/home/.gemini" "$T/otro/.gemini"; HOME="$T/otro" ARQ_CRITICOS=gemini u` → 0 (symlink a un `.gemini` «real» **sin credenciales**: solo lo puede vetar la comparación con `realpath`, no el `cmp`); luego `rm -rf "$T/home/.gemini"; mv "$T/gemini-bak" "$T/home/.gemini"`;
  - `rm -rf "$T/otro"; mkdir -p "$T/otro"; ln -s "$T/home/.gemini" "$T/otro/.gemini"; HOME="$T/otro" ARQ_CRITICOS=gemini u` → 0 (symlink al `.gemini` «real» con credenciales);
  - con `printf '#!/bin/sh\nexit 1\n' > "$MOCKDIR/getent"`: `ARQ_CRITICOS=gemini u` → 0 (sin home real, veta).
  Si `criticos.sh` necesita otros archivos para cargarse solo, se cargan en el orden de `claude-arquitecto.sh:33-43` (`comun.sh`, `proveedores.sh`, `deepseek.sh`, `criticos.sh`) con `SCRIPT_DIR="$1"`, sin definir funciones falsas.
- **gv4: la defensa de `criticar_plan`.** Mock de `getent`; `plan "" ""`; `ARQ_CRITICOS=gemini run bash -c 'set -eo pipefail; SCRIPT_DIR="$1"; source "$1/comun.sh"; source "$1/proveedores.sh"; source "$1/deepseek.sh"; source "$1/criticos.sh"; iniciar demo; criticar_plan "$WORK/plan.md"' _ "$BATS_TEST_DIRNAME/../scripts"` (con `cd "$REPO"`, como deja `nuevo_repo`). Aserciones: `[ "$status" -eq 1 ]`, `[[ "$output" == *"crítica: gemini por el arnés deshabilitado"* ]]`, `[ "$(cat "$(estado)/critico-plan.txt")" = ninguno ]`, `grep -q 'criticar gemini vetado' "$(estado)/consultas.log"` y `[ "$(llamadas agy)" -eq 0 ]`.
- **gv5: los textos quedan al día.** Las negaciones se escriben con `run !` (el archivo ya exige bats 1.5.0), nunca con `! grep` suelto, que `set -e` no hace fallar. Con `f="$BATS_TEST_DIRNAME/../SKILL.md"`, `a="$BATS_TEST_DIRNAME/../scripts/claude-arquitecto.sh"`, `c="$BATS_TEST_DIRNAME/../scripts/criticos.sh"`, `b="$BATS_TEST_DIRNAME/criticos.bats"`: `run ! grep -qF 'gemini solo pidiéndolo' "$f"`; ``grep -qF '`vetado`' "$f"``; `grep -qF 'hasta instalar agy-token-vuelta' "$f"`; `grep -qF 'vetos-gemini.log' "$f"`; `run ! grep -qF 'gemini con ARQ_CRITICOS' "$a"`; `run ! grep -qF 'gemini solo con ARQ_CRITICOS' "$c"`; `run ! grep -qF 'Se pide con ARQ_CRITICOS=gemini' "$c"`; `run ! grep -qF 'se sella igual con AVISO' "$c"`; `[ "$(grep -c 'agy-token-vuelta' "$c")" -ge 2 ]`; `run ! grep -qF 'gemini con ARQ_CRITICOS' <(sed -n 2p "$b")` (solo la línea 2: el cuerpo de gv5 contiene el literal).

**Renombre de csg3** (además de los cinco tests): `criticos.bats:634`, cuerpo sin cambios, pasa a `@test "csg3: gemini por ARQ_CRITICOS solo corre fuera del ~/.gemini real (home real simulado inexistente)"`.

**Verificación de la Tarea 1** (la registra el coordinador, después del commit de los tests):

- `bash $S/verificar.sh gemini-vetado-arnes 1 --rojo 'out="$(bats --filter "^gv[1-5]:" skills/minimax-con-arquitecto-claude/tests/criticos.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -qx "1..5" && printf "%s\n" "$out" | grep -q "^not ok 1 gv1:" && printf "%s\n" "$out" | grep -q "^not ok 2 gv2:" && printf "%s\n" "$out" | grep -q "^not ok 3 gv3:" && printf "%s\n" "$out" | grep -q "^not ok 4 gv4:" && printf "%s\n" "$out" | grep -q "^not ok 5 gv5:"; }'`
- `bash $S/verificar.sh gemini-vetado-arnes 1 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Tarea 2: la guarda

Únicos archivos que cambian: `$K/scripts/criticos.sh`, `$K/scripts/claude-arquitecto.sh` (la línea de `_validar_entorno` y los comentarios de `:10` y `:40`) y `$K/SKILL.md` (dos líneas, `:60` y `:300`), según el Diseño.

**Verificación de la Tarea 2** (la registra el coordinador; la última después del commit):

- `bash $S/verificar.sh gemini-vetado-arnes 2 'out="$(bats --filter "^gv[1-5]:" skills/minimax-con-arquitecto-claude/tests/criticos.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx "1..5" && ! printf "%s\n" "$out" | grep -q "^not ok"'`
- `bash $S/verificar.sh gemini-vetado-arnes 2 'bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats skills/minimax-con-arquitecto-claude/tests/calidad.bats'`
- `bash $S/verificar.sh gemini-vetado-arnes 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh'`
- Después del commit: `bash $S/verificar.sh gemini-vetado-arnes 2 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Verificación final

- `bash $S/verificar.sh gemini-vetado-arnes final '~/bin/carga-segura gemini-vetado-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh gemini-vetado-arnes final 'red-team-fuzzer .'`
- `bash $S/verificar.sh gemini-vetado-arnes final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra las verificaciones y hace los commits con `git -c core.fsmonitor=false commit --only -- <rutas>`. El constructor no corre `verificar.sh` ni `carga-segura`, no commitea, no usa el `~/.gemini` real ni el `agy` real, y no toca nada fuera del worktree.

## Fuera de alcance

- Un HOME distinto del real con un `~/.gemini` copiado que ya no sea idéntico (agy reescribe el access token): la guarda no lo ve. Hoy no hay quien lo haga (Diagnóstico); lo cierra de verdad `agy-token-vuelta`.

- **Instalación (la hace Brain con el rango aprobado):** merge a `main` de config-claude e instalación en `~/.claude/skills`. Comprobación sin gastar modelo, en la copia instalada: `grep -q gemini_critico_vetado "$S/criticos.sh"` y, en un repo temporal con un plan sin marcador, `ARQ_CRITICOS=gemini bash "$S/claude-arquitecto.sh" criticar x` sale 1 con «gemini por el arnés deshabilitado». Hasta entonces la guarda no protege las sesiones.

- agy-token-vuelta (levanta este veto al instalarse; ese slug quita la guarda).
- El revisor Gemini de `consultar` (`gemini_lectura`, sin copia) y `frontier-architect` (agy directo).
- Copias transformadas (reformateadas o viejas) de la credencial de Gemini: la guarda cubre el `~/.gemini` real, sus symlinks y sus copias idénticas de credenciales, no más.
- Los scripts de scratchpads y `_carriles` que piden gemini: quedan rechazados por esta guarda sin tocarlos.

PLAN_LISTO
