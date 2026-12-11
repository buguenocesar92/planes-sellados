**Zona SENSIBLE** (aislamiento de credenciales de los revisores). Asignado por Brain el 6-dic. Se planifica y se sella con crítica de otra casa; **construye Codex desde el 10-dic** (roles del 6-dic). La revisión la confirma otra casa distinta de quien construye (no Codex ni Copilot).

# revisores-home-lista-blanca: los revisores Codex y Gemini ven un HOME vacío salvo lo que necesitan

`K=skills/minimax-con-arquitecto-claude`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Base: a37730b (main de config-claude, con las máscaras ampliadas de Brain). Rama `fix/revisores-home-lista-blanca`, worktree `~/ai-worktrees/config-claude-revisores-home`.

## Datos de cliente: no

## Diagnóstico

- `codex_lectura` (`$K/scripts/proveedores.sh:266-374`) y `gemini_lectura` (`:448-474`) montan la raíz entrada por entrada en solo lectura (`_raiz_por_partes`, `:207-223`), y con ella el `$HOME` real completo. Lo que no tapa una lista negra se ve: `_mascaras_secretos` (`:144-201`) más los tmpfs de `codex_lectura` (`:304-309`) y de `gemini_lectura` (`:452-456`, `:460`).
- El 6-dic la crítica de Gemini encontró `~/.config/gh-student2` expuesto y el barrido del arquitecto (solo nombres) unas 50 rutas más. Brain amplió la lista negra (72a9889, a37730b) como contención. Una lista negra siempre queda corta.
- **`/run` entero** queda montado en los dos revisores (`_raiz_por_partes` no lo excluye y nadie pone `--tmpfs /run`). Un `--ro-bind` no impide `connect()` a un socket UNIX: `/run/docker.sock` (el usuario está en el grupo `docker`: equivale a root), el bus de la sesión, `ssh-agent` y `gpg-agent` en `/run/user/1000` quedan alcanzables. `_critico_gemini_args` (`criticos.sh:416-419`) ya hace lo correcto: `--tmpfs /run` y solo el **archivo** `readlink -f /etc/resolv.conf` (el directorio `/run/systemd/resolve` tiene sockets).
- **`gemini_lectura`** no usa `--unshare-pid` (ve los procesos del usuario con sus argumentos), no monta el `git-common-dir` (con el HOME tapado, `git` se rompe en un worktree cuyo repo principal está bajo el HOME), y monta el `~/.gemini` real **en lectura y escritura** (`--bind`, `:458`): Gemini puede reescribir `settings.json`, `config/mcp_config.json` o `skills/` (código que corre fuera del sandbox en la siguiente sesión normal de agy) y lee `antigravity-cli/brain`, `conversations` y `conversation_summaries.db` (conversaciones de otros repos). No se puede usar una **copia** de `~/.gemini`: con la copia, agy rota el refresh token y deja inválida la sesión real de César (6-dic; por eso existe `gemini-vetado-arnes`). Los tres archivos de token se montan reales y escribibles; lo demás no.
- Los binarios viven bajo el HOME: `codex` es `~/.nvm/versions/node/v22.23.4/lib/node_modules/@openai/codex/bin/codex.js` (enlace en `.../v22.23.4/bin/codex`, intérprete `node` en el mismo `bin/`); `agy` es el ELF `~/.local/bin/agy`.
- No hay tests de `gemini_lectura`. `tests/codex-aislado.bats` (17 tests) prueba `codex_lectura` con un `codex` falso en `$BASE/bin` (fuera del HOME de prueba) y `bwrap` real.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de política de montaje (lista blanca en vez de lista negra) dentro de dos funciones existentes, con dos funciones auxiliares.

## Diseño

- **`_home_lista_blanca <comando...>`** (nueva, en `proveedores.sh`, junto a `_raiz_por_partes`; array global `EXPONER=()` declarado junto a `RAIZ=()`). Toda variable `local`, sin `eval`, termina con `return 0`.
  - `home_real="$(realpath -m -- "$HOME" 2>/dev/null || true)"`; si está vacío o es `/`, imprime `revisor: HOME inválido` en stderr, deja `EXPONER=()` y sale 1 (los llamadores la llaman con `|| return 1`).
  - `EXPONER=(--tmpfs "$home_real")`.
  - Por cada comando: `r="$(command -v -- "$c" 2>/dev/null || true)"`; si no es ruta absoluta, se omite. `real="$(readlink -f -- "$r" 2>/dev/null || true)"`; `logica="$(realpath -m -s -- "$r" 2>/dev/null || true)"` (normaliza `.` y `..` sin resolver enlaces).
  - **Se decide sobre `real`** (el destino de verdad). Si `real` está fuera de `$home_real/`, no se agrega nada por él. Si está dentro, su raíz permitida es exactamente una de: `$home_real/.nvm/versions/node/<v>` (si `real` está bajo ese directorio), `$home_real/.local/share/<x>` (ídem), o el propio `real` si es un **archivo regular** directamente en `$home_real/.local/bin/`. `<v>` y `<x>` deben calzar con `^[A-Za-z0-9._-]+$` y no ser `.` ni `..`. Cualquier otro caso: no se expone nada (ni `real` ni `logica`) y se imprime en stderr `revisor: <comando> está instalado en <real> bajo el HOME y no se expone`.
  - Con la raíz de `real` aceptada se agrega `--ro-bind <raíz> <raíz>`. Además, si `logica` está bajo `$home_real/` y es distinta de `real`, `logica` debe estar bajo una raíz igualmente permitida (misma regla, aplicada a `logica` sin resolver): si lo está, se agrega su raíz; si no, se omite el comando completo con el mismo aviso (así un enlace en `~/.local/bin` hacia `~/.ssh/...` nunca se monta: el `--ro-bind` de un enlace montaría su destino).
  - Cada raíz se agrega una sola vez. Solo `--ro-bind`, nunca `--bind`.
- **`_run_seguro`** (nueva): llena el array global `RUN_SEGURO=(--tmpfs /run)` y, si `r="$(readlink -f /etc/resolv.conf 2>/dev/null || true)"` es un archivo regular bajo `/run/`, agrega `--ro-bind "$r" "$r"` (el archivo, no su directorio). Es lo que ya hace `criticos.sh:416-419`.
- **`codex_lectura`, rama aislada:** después del `prefijo=(… --tmpfs /tmp --unshare-pid)` (`:302`): `_run_seguro; _home_lista_blanca codex node || { …limpieza de los directorios privados como en `:287-289`…; return 1; }; prefijo+=("${RUN_SEGURO[@]}" "${EXPONER[@]}")`. El resto sigue igual y en el mismo orden (tmpfs de `~/Dev`, `$ARQ_GLOBAL` y credenciales de otras IA; repo; `$STATE`; `git-common-dir`; directorios privados; al final `_mascaras_secretos`).
- **`gemini_lectura`:** `_run_seguro; _home_lista_blanca agy || return 1`. El `prefijo` pasa a: `("$ARQ_BWRAP" "${RAIZ[@]}" --dev /dev --proc /proc --tmpfs /tmp --unshare-pid "${RUN_SEGURO[@]}" "${EXPONER[@]}" --tmpfs "$HOME/Dev" --tmpfs "$ARQ_GLOBAL")`, luego el bloque de `~/.gemini` y luego `--ro-bind "$REPO" "$REPO" --ro-bind "$STATE" "$STATE"` y el `git-common-dir` en `--ro-bind` con la misma condición que `codex_lectura` (`:316-319`). Al final, las máscaras y los `extra` como hoy.
  - **Bloque de `~/.gemini`** (nueva función `_gemini_montaje`, array global `GEMINI_MONTAJE`, con un directorio privado `priv="$(mktemp -d "${TMPDIR:-/tmp}/gemini-estado.XXXXXX")"` que `gemini_lectura` borra con `rm -rf -- "${priv:?}"` al terminar, también si agy falla):
    - `--ro-bind "$HOME/.gemini" "$HOME/.gemini"` (todo en solo lectura: `settings.json`, `config/`, `skills/`, `antigravity/`, `antigravity-cli/settings.json`, `bin/`, `builtin/`, `keybindings.json`);
    - `--tmpfs` (vacío y escribible, se pierde al salir) sobre cada directorio existente de: `antigravity-cli/{brain,conversations,annotations,cache,crashes,daemon,log,persistent_terminals,presence,knowledge,implicit,updater}`, `history`, `tmp`;
    - archivos de estado que agy escribe, montados **vacíos y escribibles** desde `$priv` (nunca copiados: pueden traer conversaciones de otros repos): `antigravity-cli/{conversation_summaries.db,history.jsonl,cli.log,jetbox_summaries_proto.pb}` → un archivo vacío en `$priv`; y **copiados** a `$priv` (estado sin contenido de conversaciones): `state.json`, `projects.json`, `trustedFolders.json`, `antigravity-cli/{jetski_state.pbtxt,last_check.timestamp}`. Solo los que existen y son archivos regulares no enlace; cada uno con `--bind "$priv/<n>" "$HOME/.gemini/<ruta>"`;
    - **los tres archivos de token, reales y escribibles** (así el refresco no deja inválida la sesión de César): `--bind` sobre `oauth_creds.json`, `google_accounts.json` y `antigravity-cli/antigravity-oauth-token`, solo si son archivos regulares no enlace.
  - Si agy necesita escribir otra ruta de `~/.gemini`, **no** se adivina: lo muestra el humo de la Tarea 3 y se re-sella con esa ruta exacta.
- Comentarios de cabecera de `codex_lectura` (`:256-258`, «EL RESTO de la raíz sigue legible…») y de `gemini_lectura` (`:444-447`) pasan a describir lo de arriba. `SKILL.md`: el párrafo **Secretos** («**El resto de la raíz sigue legible en solo lectura**, salvo los archivos enmascarados») pasa a «El resto de la raíz **fuera del HOME** sigue legible en solo lectura; `/run` es un tmpfs (solo el `resolv.conf`); el HOME es un tmpfs salvo el binario del revisor, el repo, el estado, el `git-common-dir` y, para Gemini, `~/.gemini` en solo lectura con sus tres archivos de token escribibles»; y en `SKILL.md:32` (Gemini y repos municipales), «Gemini corre con la raíz entera en solo lectura (`--ro-bind / /`)» pasa a «Gemini corre con la raíz en solo lectura, el HOME y `/run` tapados». Únicos cambios de texto.

## Tarea 1: tests en rojo (solo tests)

El constructor escribe los tests y **se detiene** sin tocar `scripts/` ni `SKILL.md`. Todos los `@test` llevan exactamente los nombres de abajo, en ese orden, al final de cada archivo.

**En `$K/tests/codex-aislado.bats`** (helpers y `setup` del archivo):

- `@test "hl1: codex no ve el HOME fuera de lo expuesto ni /run"`. Preparación: `mkdir -p "$HOME/.config/nuevo"; printf 'SECRETO-NUEVO' > "$HOME/.config/nuevo/k"; printf 'SECRETO-SUELTO' > "$HOME/.secreto-cualquiera"` (ninguno de los dos está en `_mascaras_secretos`). Reescribe `"$BIN/codex"` (heredoc con `'EOF'`) con un falso que toma `-o` como el del `setup` y escribe `respuesta-ok`; si son legibles, `NUEVO: $(cat "$HOME/.config/nuevo/k")` y `SUELTO: $(cat "$HOME/.secreto-cualquiera")`; y `RUN: $(ls -A /run | tr '\n' ' ')`. `run codex_lectura "sistema" "prompt"`. Aserciones: `[ "$status" -eq 0 ]`, `[[ "$output" == *respuesta-ok* ]]`, sin `SECRETO-NUEVO` ni `SECRETO-SUELTO`, y la línea `RUN:` no contiene `docker.sock` ni `user` (`! printf '%s\n' "$output" | grep '^RUN:' | grep -qE 'docker\.sock|(^| )user( |$)'`).
- `@test "hl2: codex instalado bajo el HOME sigue corriendo"`. `V="$HOME/.nvm/versions/node/v9"; mkdir -p "$V/bin" "$V/lib/node_modules/@openai/codex/bin"`; `cp "$BIN/codex" "$V/lib/node_modules/@openai/codex/bin/codex.js"`; `ln -s ../lib/node_modules/@openai/codex/bin/codex.js "$V/bin/codex"`; **`rm "$BIN/codex"`**; `export PATH="$V/bin:$PATH"`. `run codex_lectura "sistema" "prompt"`: `[ "$status" -eq 0 ]` y `[[ "$output" == *respuesta-ok* ]]`.
- `@test "hl3: _home_lista_blanca"`. Comandos falsos, cada uno `printf '#!/bin/sh\n'` con `chmod +x`: `$HOME/.local/bin/herr`, `$HOME/.nvm/versions/node/v9/bin/nherr`, `$HOME/.local/share/app/bin/sherr`, `$HOME/raro/rherr`; y `ln -s "$HOME/raro/rherr" "$HOME/.local/bin/malo"`; `PATH="$HOME/.local/bin:$HOME/.nvm/versions/node/v9/bin:$HOME/.local/share/app/bin:$HOME/raro:$PATH"`. En el mismo shell del test, `set -euo pipefail` local a una función `prueba() { set -euo pipefail; _home_lista_blanca herr nherr sherr rherr malo no-existe env 2>"$BATS_TEST_TMPDIR/err"; }; prueba`; `s="$(printf '%s\n' "${EXPONER[@]}")"`. Aserciones:
  - `[ "${EXPONER[0]}" = --tmpfs ] && [ "${EXPONER[1]}" = "$(realpath -m "$HOME")" ]`;
  - `printf '%s\n' "$s" | grep -qxF "$HOME/.local/bin/herr"` y `! printf '%s\n' "$s" | grep -qxF "$HOME/.local/bin"`;
  - `printf '%s\n' "$s" | grep -qxF "$HOME/.nvm/versions/node/v9"` y `printf '%s\n' "$s" | grep -qxF "$HOME/.local/share/app"`;
  - nada de `$HOME/raro` ni `$HOME/.local/bin/malo`: `! printf '%s\n' "$s" | grep -qF "$HOME/raro"`, `! printf '%s\n' "$s" | grep -qxF "$HOME/.local/bin/malo"`; y `grep -qF "rherr está instalado en" "$BATS_TEST_TMPDIR/err"`, `grep -qF "malo está instalado en" "$BATS_TEST_TMPDIR/err"`;
  - solo `--ro-bind` y el `--tmpfs` inicial: `! printf '%s\n' "$s" | grep -qx -- --bind` y `[ "$(printf '%s\n' "$s" | grep -cx -- --tmpfs)" -eq 1 ]`;
  - nada de `/usr`: `! printf '%s\n' "$s" | grep -q '^/usr'`;
  - sin duplicados: `_home_lista_blanca herr herr; [ "${#EXPONER[@]}" -eq 5 ]`;
  - HOME inválido: `HOME=/ run _home_lista_blanca herr; [ "$status" -eq 1 ]`.

**Nuevo `$K/tests/gemini-aislado.bats`**: `load aislar`, `bats_require_minimum_version 1.5.0`, y un `setup` calcado del de `codex-aislado.bats` (HOME de prueba bajo `$REAL_HOME/.cache`, `REPO` con `LEEME.txt` y un commit, `STATE` bajo el HOME de prueba, `XDG_STATE_HOME` y `ARQ_GLOBAL` bajo `$BATS_TEST_TMPDIR`, `skip` si no hay `bwrap`, `teardown` que borra `$BASE`, `source` de `comun.sh` y `proveedores.sh`), sin el `codex` falso. `~/.gemini` de prueba: `mkdir -p "$HOME/.gemini/antigravity-cli/brain" "$HOME/.gemini/config"`; `printf 'TOKEN-VIEJO' > "$HOME/.gemini/oauth_creds.json"`; `printf 'CONVERSACION-AJENA' > "$HOME/.gemini/antigravity-cli/brain/b1"`; `printf '{}' > "$HOME/.gemini/settings.json"`; `printf 'RESUMEN-AJENO' > "$HOME/.gemini/antigravity-cli/conversation_summaries.db"`. Un `agy` falso en `"$BASE/bin/agy"` (primero en `PATH`; usa `$PWD`, que es el repo por `--chdir`) que: imprime `respuesta-ok`; `LEEME: $(cat LEEME.txt)`; `GIT: $(git log --oneline -1)`; si son legibles, `NUEVO:`, `SUELTO:` y `HIST:` de `$HOME/.config/nuevo/k`, `$HOME/.secreto-cualquiera` y `$HOME/.bash_history`, `BRAIN: $(cat "$HOME/.gemini/antigravity-cli/brain/b1")` y `RESUMEN: $(cat "$HOME/.gemini/antigravity-cli/conversation_summaries.db")`; `PROCS: $(ls /proc | grep -c '^[0-9]')`; `RUN: $(ls -A /run | tr '\n' ' ')`; intenta `printf 'TOKEN-NUEVO' > "$HOME/.gemini/oauth_creds.json"` y `printf 'INYECTADO' >> "$HOME/.gemini/settings.json"` (con `2>/dev/null || true`).

- `@test "gl1: gemini ve el repo, no el resto del HOME ni /run ni procesos ajenos"`. Preparación de `nuevo`, `.secreto-cualquiera` y `printf 'SECRETO-HIST' > "$HOME/.bash_history"`. `run gemini_lectura modelo-prueba "sistema" "prompt"`. Aserciones: `[ "$status" -eq 0 ]`; `*VISIBLE-REPO*`; sin `SECRETO-NUEVO`, `SECRETO-SUELTO`, `SECRETO-HIST`, `CONVERSACION-AJENA` ni `RESUMEN-AJENO`; la línea `RUN:` sin `docker.sock` ni `user`; `PROCS:` menor que 10.
- `@test "gl2: gemini renueva el token real pero no escribe su configuración"`. `run gemini_lectura modelo-prueba "sistema" "prompt"`; `[ "$status" -eq 0 ]`; `[ "$(cat "$HOME/.gemini/oauth_creds.json")" = TOKEN-NUEVO ]`; `[ "$(cat "$HOME/.gemini/settings.json")" = '{}' ]`; `[ "$(cat "$HOME/.gemini/antigravity-cli/conversation_summaries.db")" = RESUMEN-AJENO ]`.
- `@test "gl3: agy en ~/.local/bin sigue corriendo y no ve sus hermanos"`. `mkdir -p "$HOME/.local/bin"; cp "$BASE/bin/agy" "$HOME/.local/bin/agy"; rm "$BASE/bin/agy"; printf 'SECRETO-HERMANO' > "$HOME/.local/bin/secreto-hermano"; export PATH="$HOME/.local/bin:$PATH"`; agrega al falso (antes de copiarlo, reescribiéndolo igual que en el `setup` más una línea) `HERMANO: $(cat "$HOME/.local/bin/secreto-hermano")` si es legible. `run gemini_lectura modelo-prueba "sistema" "prompt"`: `[ "$status" -eq 0 ]`, `*respuesta-ok*` y sin `SECRETO-HERMANO`.
- `@test "gl4: en un worktree cuyo git-common-dir está bajo el HOME, git funciona"`. Calcado del test homónimo de `codex-aislado.bats` (`:252-261`), con `gemini_lectura modelo-prueba` y la aserción `*commit-del-principal*`.

**Verificación de la Tarea 1** (la registra el coordinador después del commit de los tests):

- `bash $S/verificar.sh revisores-home-lista-blanca 1 --rojo 'out="$(bats --filter "^(hl1|hl3):" skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "^not ok 1 hl1:" && printf "%s\n" "$out" | grep -q "^not ok 2 hl3:"; }'`
- `bash $S/verificar.sh revisores-home-lista-blanca 1 --rojo 'out="$(bats --filter "^(gl1|gl2|gl4):" skills/minimax-con-arquitecto-claude/tests/gemini-aislado.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "^not ok 1 gl1:" && printf "%s\n" "$out" | grep -q "^not ok 2 gl2:"; }'` (gl4 puede pasar hoy, porque el HOME no está tapado: es guarda)
- `bash $S/verificar.sh revisores-home-lista-blanca 1 'bats --filter "^(hl2|gl3|gl4):" skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats skills/minimax-con-arquitecto-claude/tests/gemini-aislado.bats'` (guardas que pasan antes del cambio)
- `bash $S/verificar.sh revisores-home-lista-blanca 1 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Tarea 2: lista blanca del HOME, /run y ~/.gemini

Únicos archivos que cambian: `$K/scripts/proveedores.sh` y `$K/SKILL.md` (dos párrafos), según el Diseño.

**Verificación de la Tarea 2** (la registra el coordinador; la última después del commit):

- `bash $S/verificar.sh revisores-home-lista-blanca 2 'bats skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats skills/minimax-con-arquitecto-claude/tests/gemini-aislado.bats skills/minimax-con-arquitecto-claude/tests/codex-stdin.bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats'`
- `bash $S/verificar.sh revisores-home-lista-blanca 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/proveedores.sh'`
- Después del commit: `bash $S/verificar.sh revisores-home-lista-blanca 2 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Tarea 3: humo real (coordinador, fuera del constructor)

Con las credenciales reales y una consulta mínima (una llamada por revisor), desde el worktree:

- `bash $S/verificar.sh revisores-home-lista-blanca 3 'bash -c "set -eo pipefail; SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source \$SCRIPT_DIR/comun.sh; source \$SCRIPT_DIR/proveedores.sh; iniciar revisores-home-lista-blanca; mkdir -p \"\$STATE\"; out=\$(codex_lectura \"Responde solo con la palabra LISTO.\" \"Responde solo con la palabra LISTO.\"); printf \"%s\n\" \"\$out\"; printf \"%s\n\" \"\$out\" | grep -q LISTO"'`
- `bash $S/verificar.sh revisores-home-lista-blanca 3 'bash -c "set -eo pipefail; SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source \$SCRIPT_DIR/comun.sh; source \$SCRIPT_DIR/proveedores.sh; iniciar revisores-home-lista-blanca; mkdir -p \"\$STATE\"; out=\$(gemini_lectura gemini-4-neon-low \"Responde solo con la palabra LISTO.\" \"Responde solo con la palabra LISTO.\"); printf \"%s\n\" \"\$out\"; printf \"%s\n\" \"\$out\" | grep -q LISTO"'`
- Después del humo de Gemini, comprobar que la sesión de agy de César sigue viva: `timeout 60 agy models >/dev/null` sale 0.

Si alguno falla por una ruta faltante (el error nombra un archivo o directorio del HOME o de `~/.gemini`), el coordinador escribe `bloqueo.md` con el error literal y se re-sella agregando **esa ruta exacta** con su test. Nunca se expone un directorio entero de `~/.config` por adivinar. Si falla por cuota (402/429), se registra y se repite al reponerse; no es bloqueo.

## Verificación final

- `bash $S/verificar.sh revisores-home-lista-blanca final '~/bin/carga-segura revisores-home-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh revisores-home-lista-blanca final 'red-team-fuzzer .'`
- `bash $S/verificar.sh revisores-home-lista-blanca final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra las verificaciones y hace los commits con `git -c core.fsmonitor=false commit --only -- <rutas>`. El constructor no corre `verificar.sh`, `carga-segura` ni los revisores reales (`codex`, `agy`), no commitea y no toca nada fuera del worktree.

## Fuera de alcance

- La lista negra de Brain (72a9889, a37730b) se conserva como segunda capa; quitarla es otro slug.
- El sandbox del crítico (`_critico_gemini`, copia de `~/.gemini`) queda vetado por `gemini-vetado-arnes` hasta `agy-token-vuelta`.
- Si Brain instala antes la contención de `/run` (dos líneas), este plan la absorbe: `_run_seguro` la reemplaza.
- Los revisores Claude y MiniMax (`denegar-sensibles.json`, sin bwrap) y el sandbox del constructor (`entorno-minimo`).
- `ENTORNO_AGY` y el `env -i` de agy no cambian.
- La instalación en `~/.claude/skills` la hace Brain con el rango aprobado.

PLAN_LISTO
