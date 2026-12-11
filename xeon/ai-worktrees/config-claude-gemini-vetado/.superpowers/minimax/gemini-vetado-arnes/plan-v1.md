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

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una guarda en una validación existente.

## Diseño

- Nueva función en `$K/scripts/criticos.sh`, junto a `criticos_validos`:

  ```
  # gemini_critico_vetado: 0 si ARQ_CRITICOS pide gemini con el HOME real (la copia efímera de
  # ~/.gemini rota el refresh token y borra la sesión de agy de César). Se levanta al instalar
  # agy-token-vuelta. Con un HOME de prueba (bats con mocks) no aplica: el daño es al ~/.gemini real.
  gemini_critico_vetado() {
    local lista="${ARQ_CRITICOS:-$CRITICOS_DEFECTO}" real
    [[ ",$lista," == *,gemini,* ]] || return 1
    real="$(getent passwd "$(id -u)" | cut -d: -f6)"
    [[ -n "$real" && "$(realpath -m -- "$HOME")" == "$(realpath -m -- "$real")" ]]
  }
  ```

- `claude-arquitecto.sh`, `_validar_entorno`, justo después de la línea 70: `gemini_critico_vetado && die "gemini por el arnés deshabilitado: usar agy directo (ARQ_CRITICOS sin gemini)"`.
- Defensa en profundidad en `criticar_plan`, antes de `IFS=',' read -ra criticos`: `if gemini_critico_vetado; then echo "crítica: gemini por el arnés deshabilitado: usar agy directo" >&2; _critico_registrar gemini vetado; printf 'ninguno\n' > "$STATE/critico-plan.txt"; return 1; fi`.
- El comentario de `criticos.sh:2` y `:37` dice ahora que gemini está **rechazado** con el HOME real hasta instalar agy-token-vuelta (no «se pide con ARQ_CRITICOS»).
- `SKILL.md`, dos líneas: en `:60` el paréntesis «(gemini solo pidiéndolo: `ARQ_CRITICOS=gemini,…`)» pasa a «(gemini queda rechazado por el arnés con el HOME real hasta instalar agy-token-vuelta: para una crítica de Gemini, usar agy directo)»; en la fila de la tabla `:300`, «gemini solo pidiéndolo (`ARQ_CRITICOS=gemini,…`)» pasa a «gemini rechazado con el HOME real hasta agy-token-vuelta (usar agy directo)». Únicos cambios en `SKILL.md`.

## Tarea 1: tests en rojo (solo tests)

El constructor agrega al final de `$K/tests/criticos.bats` (usa sus helpers: `setup`, `plan`, `estado`, `orden`, `$ARQ`), y se detiene sin tocar `scripts/` ni `SKILL.md`:

- **gv1: con el HOME real, `criticar` rechaza gemini.** Dentro del test: `real="$(getent passwd "$(id -u)" | cut -d: -f6)"`; `plan "" ""` (plan **sin** el marcador `## Datos de cliente: no`: así, sin el arreglo, gemini se omite por datos de cliente y nunca se toca el `~/.gemini` real); `run env HOME="$real" ARQ_CRITICOS=gemini bash "$ARQ" criticar demo`. Aserciones: `[ "$status" -ne 0 ]`, `[[ "$output" == *"gemini por el arnés deshabilitado: usar agy directo"* ]]` y `[ ! -s "$T/home/mockout/orden" ]` (no se llamó a ningún crítico; el mock escribe en el HOME de prueba).
- **gv2: igual con `sellar` y con gemini segundo en la lista.** Misma preparación; `run env HOME="$real" ARQ_CRITICOS=copilot,gemini bash "$ARQ" sellar demo`. Aserciones: `[ "$status" -ne 0 ]`, el mensaje, `[ ! -s "$T/home/mockout/orden" ]` y `run sellado; [ "$status" -ne 0 ]` (helper de `criticos.bats:45`: el plan no quedó sellado). La lista lleva **solo críticos externos** (copilot y gemini), que sin el marcador se omiten por datos de cliente: en la fase roja ningún mock escribe en el HOME real (opus llamaría al mock de `claude`, que escribe en `$HOME/mockout`; por eso queda fuera de gv1 y gv2).
- **gv3: unidad de `gemini_critico_vetado`.** `run bash -c 'source "$1/comun.sh"; source "$1/criticos.sh"; HOME="$2" ARQ_CRITICOS=opus,gemini gemini_critico_vetado' _ "$BATS_TEST_DIRNAME/../scripts" "$real"` sale 0; con `ARQ_CRITICOS=copilot,opus` sale 1; con `HOME="$T/home"` y `ARQ_CRITICOS=gemini` sale 1; con `ARQ_CRITICOS=geminis` (no es la palabra exacta; la ERE de `criticos_validos` lo rechaza aparte) sale 1. Si `criticos.sh` necesita otras variables para cargarse solo, se exportan las mínimas, sin definir funciones falsas.

Los tests existentes con gemini no cambian: corren con el HOME temporal del `setup`.

**Verificación de la Tarea 1** (la registra el coordinador, después del commit de los tests):

- `bash $S/verificar.sh gemini-vetado-arnes 1 --rojo 'out="$(bats --filter "^gv[12]:" skills/minimax-con-arquitecto-claude/tests/criticos.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -qx "1..2"; }'`
- `bash $S/verificar.sh gemini-vetado-arnes 1 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Tarea 2: la guarda

Únicos archivos que cambian: `$K/scripts/criticos.sh`, `$K/scripts/claude-arquitecto.sh` (una línea en `_validar_entorno`) y `$K/SKILL.md` (dos líneas), según el Diseño.

**Verificación de la Tarea 2** (la registra el coordinador; la última después del commit):

- `bash $S/verificar.sh gemini-vetado-arnes 2 'out="$(bats --filter "^gv[123]:" skills/minimax-con-arquitecto-claude/tests/criticos.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx "1..3" && ! printf "%s\n" "$out" | grep -q "^not ok"'`
- `bash $S/verificar.sh gemini-vetado-arnes 2 'bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats skills/minimax-con-arquitecto-claude/tests/calidad.bats'`
- `bash $S/verificar.sh gemini-vetado-arnes 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh'`
- Después del commit: `bash $S/verificar.sh gemini-vetado-arnes 2 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Verificación final

- `bash $S/verificar.sh gemini-vetado-arnes final '~/bin/carga-segura gemini-vetado-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh gemini-vetado-arnes final 'red-team-fuzzer .'`
- `bash $S/verificar.sh gemini-vetado-arnes final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra las verificaciones y hace los commits con `git -c core.fsmonitor=false commit --only -- <rutas>`. El constructor no corre `verificar.sh` ni `carga-segura`, no commitea, no usa el `~/.gemini` real ni el `agy` real, y no toca nada fuera del worktree.

## Fuera de alcance

- agy-token-vuelta (levanta este veto al instalarse; ese slug quita la guarda).
- El revisor Gemini de `consultar` (`gemini_lectura`, sin copia) y `frontier-architect` (agy directo).
- Los scripts de scratchpads y `_carriles` que piden gemini: quedan rechazados por esta guarda sin tocarlos.

PLAN_LISTO
