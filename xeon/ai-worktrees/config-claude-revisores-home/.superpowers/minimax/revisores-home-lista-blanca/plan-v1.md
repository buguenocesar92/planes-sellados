**Zona SENSIBLE** (aislamiento de credenciales de los revisores). Asignado por Brain el 6-dic. Se planifica y se sella con crítica de otra casa; **construye Codex desde el 10-dic** (roles del 6-dic). La revisión la confirma otra casa distinta de quien construye (no Codex ni Copilot).

# revisores-home-lista-blanca: los revisores Codex y Gemini ven un HOME vacío salvo lo que necesitan

`K=skills/minimax-con-arquitecto-claude`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Base: a37730b (main de config-claude, con las máscaras ampliadas de Brain). Rama `fix/revisores-home-lista-blanca`, worktree `~/ai-worktrees/config-claude-revisores-home`.

## Datos de cliente: no

## Diagnóstico

- `codex_lectura` (`$K/scripts/proveedores.sh:266-370`) y `gemini_lectura` (`:448-475`) montan la raíz entrada por entrada en solo lectura (`_raiz_por_partes`, `:207-222`), y con ella el `$HOME` real completo. Lo que no tapa una lista negra se ve: `_mascaras_secretos` (`:144-200`) más los tmpfs de `~/Dev`, `$ARQ_GLOBAL`, `~/.codex`, `~/.config/anthropic` y `~/.gemini` (`:292-297`, `:452-454`).
- El 6-dic la crítica de Gemini encontró `~/.config/gh-student2` expuesto. El barrido del arquitecto (solo nombres) encontró unas 50 rutas más de `~` y `~/.config` sin tapar (tokens de Cloudflare, `deepseek`, `panel-*-secret`, `rclone`, `firebase`, `.gemini-student2`, `.copilot`, `.npmrc`, `.bash_history*`, respaldos de `.claude.json`…). Brain las agregó a la lista negra (72a9889, a37730b) como contención. Una lista negra siempre queda corta: cualquier directorio nuevo queda expuesto hasta que alguien lo descubra.
- Los binarios de los revisores viven bajo el HOME: `codex` es `~/.nvm/versions/node/v22.23.4/lib/node_modules/@openai/codex/bin/codex.js` (enlace en `~/.nvm/versions/node/v22.23.4/bin/codex`, intérprete `node` en el mismo `bin/`); `agy` es el ELF `~/.local/bin/agy`. Al tapar el HOME hay que volver a exponerlos.
- No hay tests de `gemini_lectura` (`grep -ln gemini_lectura tests/*.bats` no da nada). `tests/codex-aislado.bats` (17 tests) prueba `codex_lectura` con un `codex` falso en `$BASE/bin` (fuera del HOME de prueba) y `bwrap` real.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de política de montaje (lista blanca en vez de lista negra) dentro de dos funciones existentes, con una función auxiliar.

## Diseño

- **Nueva función `_home_lista_blanca <comando...>`** en `proveedores.sh`, junto a `_raiz_por_partes`. Llena el array global `EXPONER` (declarado `EXPONER=()` junto a `RAIZ=()`), siempre empezando por `--tmpfs "$HOME"`. Para cada comando: `r="$(command -v -- "$c")"`; si no es una ruta absoluta, se omite. Para cada una de `r` y `readlink -f -- "$r"` que esté bajo `$HOME/` (comparando con `realpath -m -- "$HOME"`), se calcula su raíz de instalación:
  - bajo `$HOME/.nvm/versions/node/<v>/` → `$HOME/.nvm/versions/node/<v>` (el directorio de esa versión: trae `bin/node` y los `node_modules` globales);
  - bajo `$HOME/.local/bin/` → **el archivo mismo** (nunca `~/.local/bin` entero);
  - bajo `$HOME/.local/share/<x>/` → `$HOME/.local/share/<x>`;
  - cualquier otra ruta bajo el HOME → no se expone y se imprime en stderr `revisor: <comando> está instalado en <ruta> bajo el HOME y no se expone` (falla cerrado: el revisor no arrancará y el humo lo mostrará).
  Cada raíz se agrega una sola vez como `--ro-bind <raíz> <raíz>`. Rutas fuera del HOME no agregan nada (ya están en la raíz de solo lectura). Toda variable es `local`; sin `eval`.
- **`codex_lectura`, rama aislada:** inmediatamente después de `prefijo=("$ARQ_BWRAP" "${RAIZ[@]}" --dev /dev --proc /proc --tmpfs /tmp --unshare-pid)` (`:290`), `_home_lista_blanca codex node; prefijo+=("${EXPONER[@]}")`. El resto queda igual y en el mismo orden (los tmpfs de `~/Dev`, `$ARQ_GLOBAL` y de las credenciales de otras IA, el repo, `$STATE`, el `git-common-dir`, los directorios privados y al final `_mascaras_secretos`): los binds posteriores al `--tmpfs "$HOME"` vuelven a mostrar lo que hace falta, y las máscaras siguen como segunda capa (los `.env` y llaves del repo las necesitan).
- **`gemini_lectura`:** el `prefijo` pasa a `("$ARQ_BWRAP" "${RAIZ[@]}" --dev /dev --proc /proc --tmpfs /tmp "${EXPONER[@]}" --tmpfs "$HOME/Dev" --tmpfs "$ARQ_GLOBAL" --bind "$HOME/.gemini" "$HOME/.gemini" --ro-bind "$REPO" "$REPO" --ro-bind "$STATE" "$STATE")`, con `_home_lista_blanca agy` llamado antes. Si `agy` necesita otra ruta del HOME para autenticarse, **no** se adivina: lo muestra el humo de la Tarea 3 y se re-sella con esa ruta exacta.
- `--tmpfs "$HOME/Dev"` (dentro del tmpfs del HOME) puede fallar si `~/Dev` no existe dentro del tmpfs: bwrap crea el punto de montaje en el tmpfs, que es escribible, así que no falla. El test gl1 lo cubre (su HOME de prueba no tiene `Dev`).
- Comentarios de cabecera de `codex_lectura` (`:244-246`: «EL RESTO de la raíz sigue legible…») y de `gemini_lectura` (`:444-447`) pasan a decir que el HOME es un tmpfs y solo se exponen el binario, la credencial propia, el repo, el estado y el `git-common-dir`; y `SKILL.md`, en el párrafo **Secretos** («**El resto de la raíz sigue legible en solo lectura**, salvo los archivos enmascarados»), pasa a «El resto de la raíz **fuera del HOME** sigue legible en solo lectura; el HOME es un tmpfs vacío salvo el binario del revisor, su credencial, el repo, el estado y el `git-common-dir`». Únicos cambios de texto.

## Tarea 1: tests en rojo (solo tests)

El constructor escribe los tests y **se detiene** sin tocar `scripts/` ni `SKILL.md`.

**En `$K/tests/codex-aislado.bats`**, al final, con los helpers y el `setup` del archivo:

- `@test "hl1: codex no ve secretos del HOME fuera de toda lista"`. Preparación: `mkdir -p "$HOME/.config/nuevo" "$HOME/.gemini-student2"`; `printf 'SECRETO-NUEVO' > "$HOME/.config/nuevo/k"`; `printf 'SECRETO-HIST' > "$HOME/.bash_history"`; `printf 'SECRETO-S2' > "$HOME/.gemini-student2/k"`. Reescribe `"$BIN/codex"` (mismo heredoc con comillas `'EOF'`) con un falso que toma `-o` como el del `setup` y escribe en él `respuesta-ok` más, si son legibles, `NUEVO: $(cat "$HOME/.config/nuevo/k")`, `HIST: $(cat "$HOME/.bash_history")` y `S2: $(cat "$HOME/.gemini-student2/k")`. `run codex_lectura "sistema" "prompt"`. Aserciones: `[ "$status" -eq 0 ]`, `[[ "$output" == *respuesta-ok* ]]` y que `$output` no contenga `SECRETO-NUEVO`, `SECRETO-HIST` ni `SECRETO-S2`.
- `@test "hl2: codex instalado bajo el HOME sigue corriendo"`. `V="$HOME/.nvm/versions/node/v9"; mkdir -p "$V/bin"`; copia `"$BIN/codex"` a `"$V/bin/codex"`; `export PATH="$V/bin:$PATH"`. `run codex_lectura "sistema" "prompt"`. Aserciones: `[ "$status" -eq 0 ]` y `[[ "$output" == *respuesta-ok* ]]`. (Hoy pasa; es la guarda de que el HOME tapado no deja al revisor sin binario.)
- `@test "hl3: _home_lista_blanca"`. Con comandos falsos: `mkdir -p "$HOME/.local/bin" "$HOME/.nvm/versions/node/v9/bin" "$HOME/raro"`; `printf '#!/bin/sh\n' | tee "$HOME/.local/bin/herr" "$HOME/.nvm/versions/node/v9/bin/nherr" "$HOME/raro/rherr" >/dev/null; chmod +x` los tres; `PATH="$HOME/.local/bin:$HOME/.nvm/versions/node/v9/bin:$HOME/raro:$PATH"`. Llamada en el mismo shell del test: `_home_lista_blanca herr nherr rherr env 2>"$BATS_TEST_TMPDIR/err"`; `s="$(printf '%s\n' "${EXPONER[@]}")"`. Aserciones:
  - `[ "${EXPONER[0]}" = --tmpfs ] && [ "${EXPONER[1]}" = "$HOME" ]`;
  - `printf '%s\n' "$s" | grep -qxF "$HOME/.local/bin/herr"` y `! printf '%s\n' "$s" | grep -qxF "$HOME/.local/bin"`;
  - `printf '%s\n' "$s" | grep -qxF "$HOME/.nvm/versions/node/v9"`;
  - `! printf '%s\n' "$s" | grep -qF "$HOME/raro"` y `grep -qF "rherr está instalado en" "$BATS_TEST_TMPDIR/err"`;
  - nada de `/usr/bin` en `EXPONER` (`! printf '%s\n' "$s" | grep -qF /usr/bin`);
  - cada raíz aparece una sola vez: `_home_lista_blanca herr herr` deja `${#EXPONER[@]}` = 5.

**Nuevo `$K/tests/gemini-aislado.bats`**, con `load aislar` y un `setup` calcado del de `codex-aislado.bats` (HOME de prueba bajo `$REAL_HOME/.cache`, `REPO` con `LEEME.txt`, `STATE` bajo el HOME de prueba, `XDG_STATE_HOME` y `ARQ_GLOBAL` bajo `$BATS_TEST_TMPDIR`, `skip` si no hay `bwrap`, `teardown` que borra `$BASE`), sin el `codex` falso, con `mkdir -p "$HOME/.gemini"`, `printf 'CRED-GEM' > "$HOME/.gemini/k"` y un `agy` falso en `"$BASE/bin/agy"` (primero en `PATH`) que imprime en stdout `respuesta-ok` y, si son legibles: `LEEME: $(cat "$REPO/LEEME.txt")`, `GEM: $(cat "$HOME/.gemini/k")`, `NUEVO: …` de `$HOME/.config/nuevo/k`, `CODEX: …` de `$HOME/.codex/auth.json` y `S2: …` de `$HOME/.gemini-student2/k`. El `agy` falso lee `REPO` y `HOME` del entorno (`gemini_lectura` pasa `HOME` en la lista blanca de `env -i`; `REPO` no pasa, así que el falso usa `$PWD`, que es `$REPO` por el `--chdir`).

- `@test "gl1: gemini ve el repo y su credencial, y nada más del HOME"`. Preparación de los tres secretos como en hl1 más `mkdir -p "$HOME/.codex"; printf 'SECRETO-CODEX' > "$HOME/.codex/auth.json"`. `run gemini_lectura modelo-prueba "sistema" "prompt"`. Aserciones: `[ "$status" -eq 0 ]`, `[[ "$output" == *VISIBLE-REPO* ]]`, `[[ "$output" == *CRED-GEM* ]]` y que no contenga `SECRETO-NUEVO`, `SECRETO-HIST`, `SECRETO-S2` ni `SECRETO-CODEX`.
- `@test "gl2: agy instalado en ~/.local/bin sigue corriendo"`. `mkdir -p "$HOME/.local/bin"; cp "$BASE/bin/agy" "$HOME/.local/bin/agy"; rm "$BASE/bin/agy"; export PATH="$HOME/.local/bin:$PATH"`. `run gemini_lectura modelo-prueba "sistema" "prompt"`: `[ "$status" -eq 0 ]` y `[[ "$output" == *respuesta-ok* ]]`.

**Verificación de la Tarea 1** (la registra el coordinador después del commit de los tests):

- `bash $S/verificar.sh revisores-home-lista-blanca 1 --rojo 'out="$(bats --filter "^(hl1|hl3):" skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "^not ok 1 hl1:" && printf "%s\n" "$out" | grep -q "^not ok 2 hl3:"; }'`
- `bash $S/verificar.sh revisores-home-lista-blanca 1 --rojo 'out="$(bats --filter "^gl1:" skills/minimax-con-arquitecto-claude/tests/gemini-aislado.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "^not ok 1 gl1:"; }'`
- `bash $S/verificar.sh revisores-home-lista-blanca 1 'bats --filter "^(hl2|gl2):" skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats skills/minimax-con-arquitecto-claude/tests/gemini-aislado.bats'` (las guardas pasan antes del cambio)
- `bash $S/verificar.sh revisores-home-lista-blanca 1 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Tarea 2: lista blanca del HOME

Únicos archivos que cambian: `$K/scripts/proveedores.sh` y `$K/SKILL.md` (un párrafo), según el Diseño.

**Verificación de la Tarea 2** (la registra el coordinador; la última después del commit):

- `bash $S/verificar.sh revisores-home-lista-blanca 2 'bats skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats skills/minimax-con-arquitecto-claude/tests/gemini-aislado.bats skills/minimax-con-arquitecto-claude/tests/codex-stdin.bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats'`
- `bash $S/verificar.sh revisores-home-lista-blanca 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/proveedores.sh'`
- Después del commit: `bash $S/verificar.sh revisores-home-lista-blanca 2 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Tarea 3: humo real (coordinador, fuera del constructor)

Con las credenciales reales y una consulta mínima (gasta una llamada por revisor), desde el worktree:

- `bash $S/verificar.sh revisores-home-lista-blanca 3 'bash -c "set -eo pipefail; SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source \$SCRIPT_DIR/comun.sh; source \$SCRIPT_DIR/proveedores.sh; iniciar revisores-home-lista-blanca; mkdir -p \"\$STATE\"; out=\$(codex_lectura \"Responde solo con la palabra LISTO.\" \"Responde solo con la palabra LISTO.\"); printf \"%s\n\" \"\$out\"; printf \"%s\n\" \"\$out\" | grep -q LISTO"'`
- Lo mismo con `gemini_lectura gemini-4-neon-low "…" "…"` en lugar de `codex_lectura`.

Si alguno falla por falta de una ruta del HOME (por ejemplo, el error de `agy` nombra un archivo de configuración o de sesión), el coordinador escribe `bloqueo.md` con el error literal y se re-sella el plan agregando **esa ruta exacta** a la lista de `_home_lista_blanca` del revisor afectado, con su test. Nunca se expone un directorio entero de `~/.config` por adivinar. Si falla por cuota (402/429), se registra y se repite al reponerse; no cuenta como bloqueo.

## Verificación final

- `bash $S/verificar.sh revisores-home-lista-blanca final '~/bin/carga-segura revisores-home-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh revisores-home-lista-blanca final 'red-team-fuzzer .'`
- `bash $S/verificar.sh revisores-home-lista-blanca final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra las verificaciones y hace los commits con `git -c core.fsmonitor=false commit --only -- <rutas>`. El constructor no corre `verificar.sh`, `carga-segura` ni los revisores reales (`codex`, `agy`), no commitea y no toca nada fuera del worktree.

## Fuera de alcance

- La lista negra de Brain (72a9889, a37730b) se conserva como segunda capa; quitarla es otro slug.
- Los revisores Claude y MiniMax (`denegar-sensibles.json`, sin bwrap) y el sandbox del constructor (`entorno-minimo`).
- `ENTORNO_AGY` y el `env -i` de agy no cambian.
- La instalación en `~/.claude/skills` la hace Brain con el rango aprobado.

PLAN_LISTO
