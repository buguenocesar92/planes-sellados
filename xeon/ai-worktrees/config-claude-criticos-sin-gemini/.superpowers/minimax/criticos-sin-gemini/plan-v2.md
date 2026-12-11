Zona sensible: arnés de crítica (`criticos.sh`). Construye sonnet vía claude-api (César, 6-dic). Revisa Opus.

# criticos-sin-gemini: `sellar` no lanza agy por defecto

`K=skills/minimax-con-arquitecto-claude`, `S=$PWD/$K/scripts`.

## Datos de cliente: no

## Diagnóstico

`criticos.sh:37` fija `CRITICOS_DEFECTO='gemini,copilot,deepseek,opus'`. Cada `sellar` o `criticar` sin `ARQ_CRITICOS` lanza agy como primer crítico, en una copia efímera de `~/.gemini`. Esa copia rota el refresh token y no lo devuelve, así que César pierde la sesión de agy en cada sellado de cualquier chat (confirmado por Brain; el 6-dic dev-c9 tuvo que cortar una crítica de agy a los 10 min). El arreglo de fondo (`agy-token-vuelta`) está en pausa. Mientras tanto, gemini sale del valor por defecto; sigue disponible pidiéndolo explícitamente con `ARQ_CRITICOS`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: cambio de un valor por defecto.

## Tarea 1: gemini fuera de `CRITICOS_DEFECTO`

**Código** (únicos cambios permitidos fuera de tests):

- `criticos.sh:37` pasa a `CRITICOS_DEFECTO='copilot,deepseek,opus'`, con un comentario encima: `# gemini fuera del defecto hasta instalar agy-token-vuelta: la copia efímera rota el refresh token y borra la sesión de agy de César (6-dic). Se pide con ARQ_CRITICOS=gemini,…`.
- `criticos.sh:2`: el orden del comentario pasa a `(copilot → deepseek → opus; gemini solo con ARQ_CRITICOS)`.
- `claude-arquitecto.sh:10`: `criticar <slug>  críticos del plan (copilot → deepseek → opus; gemini con ARQ_CRITICOS)`. Es el único cambio permitido en ese archivo.
- `SKILL.md`: el título `## Crítica del plan (gemini → copilot → deepseek → opus)` pasa a `## Crítica del plan (copilot → deepseek → opus)`, y la fila `| ARQ_CRITICOS | gemini,copilot,deepseek,opus |` pasa a `` | `ARQ_CRITICOS` | `copilot,deepseek,opus` (gemini solo pidiéndolo: `ARQ_CRITICOS=gemini,…`) | `` respetando el formato exacto de la tabla existente.

**Tests nuevos en `$K/tests/criticos.bats`** (al final; cada `@test` empieza con su ID y dos puntos):

- **csg1: el defecto no incluye gemini.** `run bash -c 'source "$1"; printf %s "$CRITICOS_DEFECTO"' _ "$BATS_TEST_DIRNAME/../scripts/criticos.sh"`; `[ "$status" -eq 0 ]`; `[ "$output" = "copilot,deepseek,opus" ]`.
- **csg2: `criticar` sin `ARQ_CRITICOS` recorre copilot → deepseek → opus y nunca agy.** `unset ARQ_CRITICOS`; `responder copilot-worker default "modelo no habilitado" 3`; `ds_clave sinsaldo`; `responder claude default "fallo" 1`; `responder agy default "$OK_TXT"`; `run bash "$ARQ" criticar demo`. Aserciones: `[ "$status" -eq 1 ] || [ "$status" -eq 6 ]`; `[ "$(llamadas agy)" -eq 0 ]`; `[ ! -f "$HOME/mockout/bwrap.n" ]`; `[ "$(orden)" = "copilot-worker deepseek claude" ]`; `! grep -q 'criticar gemini' "$(estado)/consultas.log"` (dentro de un `if`, porque bats ignora un `!` suelto). Si los helpers `responder`, `ds_clave`, `llamadas`, `orden` o `estado` tienen otra firma en el archivo, se usan con su firma real conservando la intención.
- **csg3 (no regresión, puede estar verde antes del cambio): gemini sigue disponible explícito.** `ARQ_CRITICOS=gemini,opus`, mocks de agy/bwrap respondiendo `$OK_TXT`; `run bash "$ARQ" criticar demo`; `[ "$status" -eq 0 ]`; `[ "$(llamadas agy)" -ge 1 ]`; `[ "$(cut -d' ' -f1 "$(estado)/critico-plan.txt")" = gemini ]`.

**Tests existentes que dependen del defecto** (`criticos.bats`): en estos siete, agregar `export ARQ_CRITICOS=gemini,copilot,deepseek,opus` como primera línea del cuerpo, sin cambiar sus aserciones:

- `:207` «repo municipal» (busca `criticar gemini sin-entidad`);
- `:223` «COPILOT_CUENTA=muni-graneros» (`llamadas agy -eq 1`);
- `:233` «ARQ_GEMINI_MUNI=1» (`llamadas agy -eq 1`);
- `:255` y `:435` (bucle que busca `criticar gemini datos-cliente`);
- `:556` y `:569` (los dos t5): además, en su nombre, «orden por defecto» pasa a «orden explícito».

**Excepción escrita a «sin cambiar aserciones»:** en t4 (`criticos.bats:539-551`), las dos aserciones sobre `SKILL.md` pasan a los textos nuevos del título y de la fila de la tabla. `criticos.bats:2` pasa a `# Cadena de críticos del plan (sellar / criticar): copilot → deepseek → opus por defecto; gemini con ARQ_CRITICOS.`

No se tocan `critico-gemini-copia.bats` (fija `ARQ_CRITICOS=gemini`) ni `critica-deepseek.bats` (fija `deepseek`).

**Verificación:**

- Con los tests escritos y antes de tocar `criticos.sh`, `SKILL.md` y `claude-arquitecto.sh`: `bash $S/verificar.sh criticos-sin-gemini 1 --rojo 'bats --filter "csg[12]" skills/minimax-con-arquitecto-claude/tests/criticos.bats'` (deben fallar csg1 y csg2).
- `bash $S/verificar.sh criticos-sin-gemini 1 'bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats skills/minimax-con-arquitecto-claude/tests/critica-deepseek.bats'`
- `bash $S/verificar.sh criticos-sin-gemini 1 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh'`
- `bash $S/verificar.sh criticos-sin-gemini 1 '! grep -rn "gemini,copilot,deepseek,opus" skills/minimax-con-arquitecto-claude/scripts skills/minimax-con-arquitecto-claude/SKILL.md'`

## Verificación final

- `bash $S/verificar.sh criticos-sin-gemini final '~/bin/carga-segura criticos-sin-gemini-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh criticos-sin-gemini final 'red-team-fuzzer .'`
- `bash $S/verificar.sh criticos-sin-gemini final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- El arreglo de la sesión de agy (`agy-token-vuelta`).
- `_validar_entorno` y la ERE de nombres válidos: gemini sigue siendo un nombre válido.
- Cualquier otro script, y en `claude-arquitecto.sh` todo salvo la línea 10.

PLAN_LISTO
