Zona sensible: arnés de crítica (`criticos.sh`). Construye sonnet vía claude-api (César, 6-dic). Revisa Opus.

# criticos-sin-gemini: `sellar` no lanza agy por defecto

`K=skills/minimax-con-arquitecto-claude`, `S=$PWD/$K/scripts`.

## Datos de cliente: no

## Diagnóstico

`criticos.sh:37` fija `CRITICOS_DEFECTO='gemini,copilot,deepseek,opus'`. Cada `sellar` o `criticar` sin `ARQ_CRITICOS` lanza agy como primer crítico, en una copia efímera de `~/.gemini`. Esa copia rota el refresh token y no lo devuelve, así que César pierde la sesión de agy en cada sellado de cualquier chat (confirmado por Brain; el 6-dic dev-c9 tuvo que cortar una crítica de agy a los 10 min). El arreglo de fondo (`agy-token-vuelta`) está en pausa. Mientras tanto, gemini sale del valor por defecto; sigue disponible pidiéndolo explícitamente con `ARQ_CRITICOS`.

**Efecto en datos (Ley 21.719):** con el orden nuevo, Copilot pasa a ser el primer crítico y recibe en cada sellado el plan y el código rastreado de la lista blanca (`copilot_context`, `proveedores.sh:633-711`), redactado solo por RUT y correo; antes lo recibía solo cuando gemini fallaba. Queda registrado en `copilot-envios.log`. El orden `copilot,deepseek,opus` lo pidió Brain (6-dic) y está dentro de la decisión de César del 4-dic («todo en todo»: solo viaja código, nunca datos); los planes con `## Datos de cliente: sí` siguen sin salir a críticos externos. Hoy Copilot está sin cuota y cae a opus. DeepSeek pasa de tercer a segundo crítico: recibe el plan y los fragmentos citados, redactados por RUT y correo, cada vez que Copilot no responde (antes, solo si fallaban gemini y copilot); queda en `deepseek-envios.log` y sigue vetado en repos municipales. Hoy no tiene saldo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: cambio de un valor por defecto.

## Tarea 1: gemini fuera de `CRITICOS_DEFECTO`

**Código** (únicos cambios permitidos fuera de tests; cada línea nueva va **literal**, entre las comillas invertidas exteriores):

- `criticos.sh:37` → `CRITICOS_DEFECTO='copilot,deepseek,opus'`, con esta línea encima: `# gemini fuera del defecto hasta instalar agy-token-vuelta: la copia efímera rota el refresh token y borra la sesión de agy de César (6-dic). Se pide con ARQ_CRITICOS=gemini,…`
- `criticos.sh:2` → `# criticos: la CADENA DE CRÍTICOS del plan (copilot → deepseek → opus; gemini solo con ARQ_CRITICOS).`
- `claude-arquitecto.sh:10` → `#   bash claude-arquitecto.sh criticar <slug>                 críticos del plan (copilot → deepseek → opus; gemini con ARQ_CRITICOS) antes de sellar`
- `claude-arquitecto.sh:40`: en el comentario, `(gemini → copilot → deepseek → opus)` pasa a `(copilot → deepseek → opus; gemini con ARQ_CRITICOS)`; el resto de la línea igual. Son los dos únicos cambios en ese archivo.
- `SKILL.md:58` → `## Crítica del plan (copilot → deepseek → opus)`
- `SKILL.md:60`: la frase `El orden por defecto es `gemini,copilot,deepseek,opus` y se cambia con `ARQ_CRITICOS`.` pasa a `El orden por defecto es `copilot,deepseek,opus` y se cambia con `ARQ_CRITICOS` (gemini solo pidiéndolo: `ARQ_CRITICOS=gemini,…`).`; el resto del párrafo igual.
- `SKILL.md:70` y `SKILL.md:72`: «primer eslabón» pasa a «segundo eslabón» (solo esa palabra cambia en cada línea).
- `SKILL.md:143` y `SKILL.md:260`: `gemini → copilot → deepseek → opus` pasa a `copilot → deepseek → opus`; el resto de cada línea igual.
- `SKILL.md:300` → `` | `ARQ_CRITICOS` | `copilot,deepseek,opus` | Orden de la cadena de críticos del plan; gemini solo pidiéndolo (`ARQ_CRITICOS=gemini,…`); un valor inválido falla cerrado | ``
- `SKILL.md:28` (cadena de revisores de la sesión MiniMax, `codex → gemini → copilot → …`) **no** se toca: es otra cadena.

**Tests nuevos en `$K/tests/criticos.bats`** (al final; cada `@test` empieza con su ID y dos puntos):

- **csg1: el defecto no incluye gemini.** `run bash -c 'source "$1"; printf %s "$CRITICOS_DEFECTO"' _ "$BATS_TEST_DIRNAME/../scripts/criticos.sh"`; `[ "$status" -eq 0 ]`; `[ "$output" = "copilot,deepseek,opus" ]`.
- **csg2: `criticar` sin `ARQ_CRITICOS` recorre copilot → deepseek → opus y nunca agy.** `unset ARQ_CRITICOS`; `responder copilot-worker default "modelo no habilitado" 3`; `ds_clave sinsaldo`; `responder claude default "fallo" 1`; `responder agy default "$OK_TXT"`; `run bash "$ARQ" criticar demo`. Aserciones: `[ "$status" -eq 1 ] || [ "$status" -eq 6 ]`; `[ "$(llamadas agy)" -eq 0 ]`; `[ "$(llamadas claude)" -eq 1 ]`; `[ ! -f "$HOME/mockout/bwrap.n" ]`; `[ "$(orden)" = "copilot-worker deepseek claude" ]`; `[[ "$output" != *"CRITICO: gemini"* ]]`; y `if grep -q 'criticar gemini' "$(estado)/consultas.log"; then false; fi`. Si los helpers `responder`, `ds_clave`, `llamadas`, `orden` o `estado` tienen otra firma en el archivo, se usan con su firma real conservando la intención.
- **csg3 (no regresión; está verde antes del cambio y no cuenta como evidencia del cambio): gemini sigue disponible explícito.** `export ARQ_CRITICOS=gemini,opus`; `responder agy default "$OK_TXT"` (sin tocar el mock de `bwrap`, que ya hace `exec`); `run bash "$ARQ" criticar demo`; `[ "$status" -eq 0 ]`; `[ "$(orden)" = "agy" ]`; `[ "$(cat "$(estado)/critico-plan.txt")" = "gemini gemini-4-neon-high" ]` (primer modelo de `CRITICO_GEMINI_MODELOS_DEFECTO`, `criticos.sh:42`).

**Tests existentes que dependen del defecto** (`criticos.bats`): en estos siete, agregar `export ARQ_CRITICOS=gemini,copilot,deepseek,opus` como primera línea del cuerpo, sin cambiar sus aserciones:

- `:207` «repo municipal» (busca `criticar gemini sin-entidad`);
- `:223` «COPILOT_CUENTA=muni-graneros» (`llamadas agy -eq 1`);
- `:233` «ARQ_GEMINI_MUNI=1» (`llamadas agy -eq 1`);
- `:255` y `:435` (bucle que busca `criticar gemini datos-cliente`);
- `:556` y `:569` (los dos t5).

**Excepciones escritas a «sin cambiar aserciones»** (solo estas):

- Nombres: en `:111` (t3) y en `:556` (t5), «orden por defecto» pasa a «orden explícito». El nombre de `:569` no se toca.
- `:578` (t5 «ningún crítico responde»): se agrega la aserción `[ "$(llamadas agy)" -eq 0 ]`.
- `criticos.bats:2` → `# Cadena de críticos del plan (sellar / criticar): copilot → deepseek → opus por defecto; gemini con ARQ_CRITICOS.`
- t4 (`criticos.bats:539-551`): sus dos aserciones sobre `SKILL.md` pasan a, literalmente, `grep -qx '## Crítica del plan (copilot → deepseek → opus)' "$f"` y `` grep -qE '^\| `ARQ_CRITICOS` \| `copilot,deepseek,opus` \|' "$f" ``, y se agrega `if grep -qF 'gemini,copilot,deepseek,opus' "$f"; then false; fi` y `if grep -qF 'gemini → copilot → deepseek' "$f"; then false; fi`.

**Otros scripts:** `grep -rnE 'gemini(,| → )copilot' skills/minimax-con-arquitecto-claude/scripts` (6-dic, sobre 743259e) da `criticos.sh:2`, `criticos.sh:37`, `claude-arquitecto.sh:10`, `claude-arquitecto.sh:40` y `comun.sh:18`. Esta última (`codex,gemini,copilot,minimax`) es la cadena de revisores de la sesión MiniMax: no se edita, no cuenta como «otra coincidencia» y no coincide con los grep de verificación. Solo una coincidencia fuera de estas cinco produce `bloqueo.md` (ruta y línea) y detiene al constructor. Fuera de `scripts/` y `SKILL.md`, ningún `.md` versionado del repo repite el orden viejo (grep del 6-dic).

**Otras suites:** revisado con `grep -lE 'criticar|ARQ_CRITICA_PLAN=1' tests/*.bats`: fuera de `criticos.bats`, `critico-gemini-copia.bats` (fija `ARQ_CRITICOS=gemini`) y `critica-deepseek.bats` (fija `deepseek`), **ninguna** suite llama a `criticar` ni enciende la crítica; `aislar.bash:31` fija `ARQ_CRITICA_PLAN=0`. No se toca ninguna otra suite.

**Verificación:**

- Con los tests escritos y antes de tocar `criticos.sh`, `SKILL.md` y `claude-arquitecto.sh`, dos rojos separados (cada uno debe fallar por sí solo):
  - `bash $S/verificar.sh criticos-sin-gemini 1 --rojo 'bats --filter "^csg1:" skills/minimax-con-arquitecto-claude/tests/criticos.bats'`
  - `bash $S/verificar.sh criticos-sin-gemini 1 --rojo 'bats --filter "^csg2:" skills/minimax-con-arquitecto-claude/tests/criticos.bats'`
- `bash $S/verificar.sh criticos-sin-gemini 1 'bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats skills/minimax-con-arquitecto-claude/tests/critica-deepseek.bats'`
- `bash $S/verificar.sh criticos-sin-gemini 1 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh'` (en 743259e sale 0, comprobado el 6-dic; si aparece una advertencia en una línea que esta tarea no toca, no se corrige: va a `bloqueo.md` con ruta, línea y código SC)
- `bash $S/verificar.sh criticos-sin-gemini 1 '! grep -rn "gemini,copilot,deepseek,opus" skills/minimax-con-arquitecto-claude/scripts skills/minimax-con-arquitecto-claude/SKILL.md'`
- `bash $S/verificar.sh criticos-sin-gemini 1 '! grep -rn "gemini → copilot → deepseek" skills/minimax-con-arquitecto-claude/scripts skills/minimax-con-arquitecto-claude/SKILL.md'`

## Verificación final

- `bash $S/verificar.sh criticos-sin-gemini final '~/bin/carga-segura criticos-sin-gemini-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh criticos-sin-gemini final 'red-team-fuzzer .'`
- `bash $S/verificar.sh criticos-sin-gemini final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- El arreglo de la sesión de agy (`agy-token-vuelta`).
- `_validar_entorno` y la ERE de nombres válidos: gemini sigue siendo un nombre válido.
- Cualquier otro script o suite, y en `claude-arquitecto.sh` todo salvo las líneas 10 y 40.
- El caso «gemini sin credencial» de `criticos.bats:484` (t1): queda cubierto solo cuando se pide gemini explícitamente.
- El comentario desactualizado de `criticos.sh:691-693` («si ninguno responde, se sella igual con AVISO»): es previo a este cambio y va en un slug aparte.

PLAN_LISTO
