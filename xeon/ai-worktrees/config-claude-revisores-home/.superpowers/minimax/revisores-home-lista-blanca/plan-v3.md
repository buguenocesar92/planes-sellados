**Zona SENSIBLE** (aislamiento de credenciales de los revisores). Asignado por Brain el 6-dic. Se planifica y se sella con crítica de otra casa; **construye Codex desde el 10-dic** (roles del 6-dic). La revisión la confirma otra casa distinta de quien construye (no Codex ni Copilot).

# revisores-home-lista-blanca: los revisores Codex y Gemini ven un HOME vacío salvo lo que necesitan

`K=skills/minimax-con-arquitecto-claude`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Base: ccce550 (main de config-claude: máscaras ampliadas de Brain y `/run` en tmpfs con `--unshare-pid` en los dos revisores). Rama `fix/revisores-home-lista-blanca`, worktree `~/ai-worktrees/config-claude-revisores-home`.

## Datos de cliente: no

## Diagnóstico

- `codex_lectura` (`$K/scripts/proveedores.sh:266-377`) y `gemini_lectura` (`:451-480`) montan la raíz entrada por entrada en solo lectura (`_raiz_por_partes`, `:207-223`), y con ella el `$HOME` real. Lo que no tapa una lista negra se ve: `_mascaras_secretos` (`:144-201`) más los tmpfs de `codex_lectura` (`:306-312`) y de `gemini_lectura` (`:456-458`, `:463`). Una lista negra siempre queda corta (6-dic: `~/.config/gh-student2` y unas 50 rutas más; Brain las agregó en 72a9889 y a37730b como contención).
- `/run` ya va en tmpfs con solo el archivo de `resolv.conf` y los dos revisores tienen `--unshare-pid` (ccce550, `:302-305` y `:462-468`). Este plan no lo toca, salvo agregar `--unshare-ipc --new-session --die-with-parent` como `_critico_gemini_args` (`criticos.sh:408`).
- **`gemini_lectura` y `~/.gemini`:** monta el `~/.gemini` real **en lectura y escritura** (`--bind`, `:464`). Gemini puede reescribir `settings.json`, `config/mcp_config.json` o `skills/` (código que corre fuera del sandbox en la siguiente sesión normal de agy) y lee `antigravity/` y `antigravity-cli/` (`brain`, `conversations`, `conversation_summaries.db` y sus `-wal`/`-shm`: conversaciones de otros repos), `projects.json` y `trustedFolders.json` (rutas de todos los repos, incluidos los de `~/Dev/muni`). Tampoco monta el `git-common-dir`.
- **Por qué no basta una copia de `~/.gemini`:** el 6-dic una copia efímera hizo que agy rotara el refresh token y dejó inválida la sesión real de César (por eso existe `gemini-vetado-arnes`). La copia sirve **si los tres archivos de token vuelven al original** al terminar: es el arreglo pendiente `agy-token-vuelta`, que este plan absorbe para `gemini_lectura`.
- Los binarios viven bajo el HOME: `codex` es `~/.nvm/versions/node/v22.23.4/lib/node_modules/@openai/codex/bin/codex.js` (enlace en `.../v22.23.4/bin/codex`, intérprete `node` en el mismo `bin/`); `agy` es el ELF `~/.local/bin/agy`.
- No hay tests de `gemini_lectura`. `tests/codex-aislado.bats` (17 tests) prueba `codex_lectura` con un `codex` falso en `$BASE/bin` (fuera del HOME de prueba) y `bwrap` real.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de política de montaje (lista blanca en vez de lista negra) dentro de dos funciones existentes, con tres funciones auxiliares.

## Diseño

Todas las funciones nuevas: variables `local`, sin `eval`, `if …; then …; fi` (nunca un `[[ … ]] && …` como última línea) y `return 0` explícito al final. Todas van en `proveedores.sh`, junto a `_raiz_por_partes`.

**`_home_lista_blanca <comando...>`** llena el array global `EXPONER` (declarado `EXPONER=()` junto a `RAIZ=()`).
- `home_real="$(realpath -m -- "$HOME" 2>/dev/null || true)"`. Si está vacío o es `/`: `EXPONER=()`, `echo "revisor: HOME inválido" >&2` y `return 1`.
- `EXPONER=(--tmpfs "$home_real")`.
- **Raíces permitidas** (función interna `_raiz_permitida <ruta>`, que imprime la raíz o nada): si la ruta está bajo `$home_real/.nvm/versions/node/<v>/` o `$home_real/.local/share/<x>/`, la raíz es ese directorio; `<v>` y `<x>` deben calzar con `^[A-Za-z0-9._-]+$` y no ser `.` ni `..`; y la raíz debe cumplir `[[ -d "$raiz" && "$(readlink -f -- "$raiz")" == "$raiz" ]]` (ni ella ni sus padres son enlaces). Si la ruta es `$home_real/.local/bin/<nombre>`, con `$home_real/.local/bin` directorio real (`readlink -f` igual a sí mismo), la «raíz» es el propio archivo, y debe ser un archivo regular no enlace. Cualquier otra ruta no tiene raíz.
- Por cada comando, **todo se valida antes de agregar nada**:
  - `r="$(command -v -- "$c" 2>/dev/null || true)"`; si no es ruta absoluta, se omite sin aviso.
  - `logica="$(realpath -m -s -- "$r")"`, `real="$(readlink -f -- "$r" 2>/dev/null || true)"`.
  - Si `real` está bajo `$home_real/`, necesita raíz permitida (`Rr`). Si no la tiene: aviso y se omite el comando.
  - Si `logica` está bajo `$home_real/` y es distinta de `real`, hay dos casos válidos: (a) `logica` tiene raíz permitida de directorio (`Rl`, se monta), o (b) `logica` es un **enlace** directamente en un `$home_real/.local/bin/` real y `real` ya es aceptable (fuera del HOME o con `Rr`): entonces se agrega `--ro-bind "$real" "$logica"` (el destino en el lugar del enlace). Cualquier otro caso: aviso y se omite el comando.
  - Solo si todo es válido se agregan, sin repetir, `--ro-bind "$Rr" "$Rr"`, `--ro-bind "$Rl" "$Rl"` y el caso (b).
  - El aviso es exactamente `revisor: <comando> está instalado en <real> bajo el HOME y no se expone`.
- Solo `--ro-bind`, nunca `--bind`, salvo el `--tmpfs` inicial.

**`_gemini_privado <priv>`** arma en `$priv` (creado por el llamador con `mktemp -d "${TMPDIR:-/tmp}/gemini-estado.XXXXXX"`, modo 700, comprobado `[[ -d "$priv" && -O "$priv" ]]`) un `~/.gemini` mínimo por **lista blanca**: los mismos siete archivos de `CRITICO_GEMINI_ARCHIVOS` (`criticos.sh:47-55`: `oauth_creds.json`, `google_accounts.json`, `settings.json`, `installation_id`, `antigravity-cli/antigravity-oauth-token`, `antigravity-cli/installation_id`, `antigravity-cli/settings.json`). Se copian con `install -m 600` solo si son archivos regulares no enlace, con `$HOME/.gemini` y `$HOME/.gemini/antigravity-cli` directorios no enlace (si alguno es enlace: `return 1`). Además guarda una copia intacta de los tres archivos de token en `$priv/.orig/` (para comparar al volver). Nada más de `~/.gemini` entra: ni `antigravity/`, ni `config/`, ni `skills/`, ni `projects.json`, ni `trustedFolders.json`, ni bases de datos. Si el humo de la Tarea 3 muestra que agy necesita otro archivo, se re-sella con esa ruta exacta.

**`_gemini_tokens_devolver <priv>`** devuelve al `~/.gemini` real los tres archivos de token **renovados**, uno por uno. Un archivo `f` vuelve solo si se cumple todo:
- `$priv/f` es un archivo regular no enlace, propio (`-O`), no vacío y con un solo enlace duro (`stat -c %h` = 1);
- `cmp -s "$priv/f" "$priv/.orig/f"` da distinto (agy lo cambió);
- el real no cambió durante la corrida (`cmp -s "$HOME/.gemini/f" "$priv/.orig/f"`); si cambió (César refrescó la sesión por fuera), el nuevo se descarta y se avisa `gemini: <f> cambió fuera del sandbox; no se devuelve`;
- si `$priv/.orig/f` era JSON válido (`python3 -I -c 'import json,sys; json.load(open(sys.argv[1]))' "$priv/.orig/f" 2>/dev/null`), el nuevo también lo es. Este chequeo nunca imprime el contenido.

  Se escribe de forma atómica: `t="$(mktemp "$HOME/.gemini/<dir>/.vuelta.XXXXXX")"`, `install -m 600` del nuevo a `$t` y `mv -f -T -- "$t" "$HOME/.gemini/f"`; si falla, `rm -f -- "$t"`. Lo que no cumple se descarta con un aviso que nombra el archivo y nunca su contenido.

**`gemini_lectura`:**
- Toma un candado exclusivo `flock -w 600` sobre `"$ARQ_GLOBAL/gemini-lectura.lock"` (fd propio, cerrado al salir) para toda la corrida: dos revisiones Gemini no se pisan los tokens. Si no lo obtiene: aviso y `return 1`.
- `priv` como arriba; `_gemini_privado "$priv" || { rm -rf -- "${priv:?}"; return 1; }`; `_home_lista_blanca agy || { rm -rf -- "${priv:?}"; return 1; }`.
- El `prefijo` pasa a: `("$ARQ_BWRAP" "${RAIZ[@]}" --dev /dev --proc /proc --tmpfs /tmp --tmpfs /run --unshare-pid --unshare-ipc --new-session --die-with-parent "${EXPONER[@]}")`, más el `resolv.conf` como hoy. Después, `--tmpfs "$HOME/Dev"` y `--tmpfs "$ARQ_GLOBAL"`, cada uno solo `if [[ -d … ]]`. Luego `--bind "$priv" "$HOME/.gemini"` (escribible y efímero: SQLite y los renombres atómicos de agy funcionan ahí sin tocar el disco real), `--tmpfs "$HOME/.gemini/.orig"` (agy no ve la copia de comparación), `--ro-bind "$REPO" "$REPO"`, `--ro-bind "$STATE" "$STATE"` y el `git-common-dir` en `--ro-bind` con la misma condición que `codex_lectura` (`:317-322`). Al final, las máscaras y los `extra` como hoy.
- La corrida es `local rc=0; timeout … agy … </dev/null || rc=$?`; después, siempre `_gemini_tokens_devolver "$priv"`, `rm -rf -- "${priv:?}"` y `return "$rc"`.

**`codex_lectura`, rama aislada:** al `prefijo` de `:302` se agregan `--unshare-ipc --new-session --die-with-parent`. Después del `resolv.conf`: `_home_lista_blanca codex node || { rm -rf -- "$privado" "$home_codex"; return 1; }; prefijo+=("${EXPONER[@]}")`. El resto sigue igual y en el mismo orden.

**Textos:** los comentarios de cabecera de `codex_lectura` (`:256-258`, «EL RESTO de la raíz sigue legible…») y de `gemini_lectura` (`:446-450`) describen lo de arriba. En `SKILL.md`:
- en **Secretos**, «**El resto de la raíz sigue legible en solo lectura**, salvo los archivos enmascarados» pasa a «El resto de la raíz **fuera del HOME** sigue legible en solo lectura; el HOME es un tmpfs salvo el binario del revisor, el repo, el estado y el `git-common-dir`»;
- en `:32`, «Gemini corre con la raíz entera en solo lectura (`--ro-bind / /`)» pasa a «Gemini corre con la raíz en solo lectura, el HOME tapado y un `~/.gemini` efímero con solo su credencial y su configuración (los tokens renovados vuelven validados al original)».

Son los únicos cambios de texto.

## Tarea 1: tests en rojo (solo tests)

El constructor escribe los tests y **se detiene** sin tocar `scripts/` ni `SKILL.md`. Los `@test` llevan exactamente estos nombres, en este orden, al final de cada archivo. Las negaciones van con `run !` o `if …; then false; fi`, nunca con `! cmd` suelto.

**En `$K/tests/codex-aislado.bats`** (helpers y `setup` del archivo):

- **`@test "hl1: codex no ve el HOME fuera de lo expuesto"`.**
  - Preparación: `mkdir -p "$HOME/.config/nuevo"; printf 'SECRETO-NUEVO' > "$HOME/.config/nuevo/k"; printf 'SECRETO-SUELTO' > "$HOME/.secreto-cualquiera"` (ninguno está en `_mascaras_secretos`).
  - Reescribe `"$BIN/codex"` (heredoc con `'EOF'`) con un falso que toma `-o` como el del `setup` y escribe `respuesta-ok`; si son legibles, `NUEVO: $(cat "$HOME/.config/nuevo/k")` y `SUELTO: $(cat "$HOME/.secreto-cualquiera")`; y, siempre, `RESOLV: $(test -r /etc/resolv.conf && echo si || echo no)`.
  - `run codex_lectura "sistema" "prompt"`.
  - Aserciones: `[ "$status" -eq 0 ]`; `[[ "$output" == *respuesta-ok* ]]`; `[[ "$output" != *SECRETO-NUEVO* ]]`; `[[ "$output" != *SECRETO-SUELTO* ]]`; y, si `test -r /etc/resolv.conf` en el host, `[[ "$output" == *"RESOLV: si"* ]]`.
- **`@test "hl2: codex y node instalados bajo el HOME en raíces distintas siguen corriendo"`.**
  - `V="$HOME/.nvm/versions/node/v9"; mkdir -p "$V/bin" "$V/lib/node_modules/@openai/codex/bin"`.
  - `printf '#!/bin/sh\nexec /bin/sh "$@"\n' > "$V/bin/node"; chmod +x "$V/bin/node"`: un `node` falso que ejecuta el script con sh.
  - El `codex` falso pasa a `$HOME/.local/share/codexapp/bin/codex`: el mismo contenido, pero con primera línea `#!/usr/bin/env node`, y `chmod +x`.
  - `rm "$BIN/codex"`; `export PATH="$HOME/.local/share/codexapp/bin:$V/bin:$PATH"`.
  - `run codex_lectura "sistema" "prompt"`: `[ "$status" -eq 0 ]` y `[[ "$output" == *respuesta-ok* ]]`. Así falla si se omite `node` o la raíz de `.local/share`.
- **`@test "hl3: _home_lista_blanca"`.**
  - Preparación: `mkdir -p "$HOME/.local/bin" "$HOME/.nvm/versions/node/v9/bin" "$HOME/.local/share/app/bin" "$HOME/raro"`. Comandos falsos, cada uno con `printf '#!/bin/sh\n'` y `chmod +x`: `$HOME/.local/bin/herr`, `$HOME/.nvm/versions/node/v9/bin/nherr`, `$HOME/.local/share/app/bin/sherr`, `$HOME/raro/rherr`.
  - Enlaces: `ln -s "$HOME/raro/rherr" "$HOME/.local/bin/malo"` (hacia lo prohibido); `ln -s "$HOME/.local/share/app/bin/sherr" "$HOME/.local/bin/bueno"` (hacia lo permitido); `ln -s "$HOME/.local/bin/herr" "$HOME/raro/vuelta"` (desde lo prohibido); `ln -s "$HOME" "$HOME/.local/share/escape"` y `printf '#!/bin/sh\n' > "$HOME/.local/share/escape-dummy"` (raíz que es enlace).
  - `PATH="$HOME/.local/bin:$HOME/.nvm/versions/node/v9/bin:$HOME/.local/share/app/bin:$HOME/raro:$HOME/.local/share/escape/.local/bin:$PATH"`.
  - Llamada: `prueba() { local -; set -euo pipefail; _home_lista_blanca herr nherr sherr rherr malo bueno vuelta no-existe env 2>"$BATS_TEST_TMPDIR/err"; }; prueba`; `s="$(printf '%s\n' "${EXPONER[@]}")"`; `h="$(realpath -m "$HOME")"`.
  - Aserciones:
    - `[ "${EXPONER[0]}" = --tmpfs ]` y `[ "${EXPONER[1]}" = "$h" ]`.
    - `printf '%s\n' "$s" | grep -qxF "$h/.local/bin/herr"`; `run ! grep -qxF "$h/.local/bin" <<<"$s"`.
    - `grep -qxF "$h/.nvm/versions/node/v9" <<<"$s"` y `grep -qxF "$h/.local/share/app" <<<"$s"`.
    - `bueno`: el par consecutivo `"$h/.local/share/app/bin/sherr"` / `"$h/.local/bin/bueno"` aparece en `EXPONER`, comprobado con un bucle sobre los índices.
    - Nada de `raro` ni `escape`: `run ! grep -qF "$h/raro" <<<"$s"`; `run ! grep -qF "escape" <<<"$s"`; `run ! grep -qxF "$h/.local/bin/malo" <<<"$s"`.
    - Avisos: `grep -qF "rherr está instalado en" "$BATS_TEST_TMPDIR/err"`, `grep -qF "malo está instalado en" "$BATS_TEST_TMPDIR/err"` y `grep -qF "vuelta está instalado en" "$BATS_TEST_TMPDIR/err"`.
    - Solo el `--tmpfs` inicial y `--ro-bind`: `run ! grep -qx -- --bind <<<"$s"`; `[ "$(grep -cx -- --tmpfs <<<"$s")" -eq 1 ]`; nada de `/usr` (`run ! grep -q '^/usr' <<<"$s"`).
    - Sin duplicados: `_home_lista_blanca herr herr; [ "${#EXPONER[@]}" -eq 5 ]`.
    - HOME inválido: `HOME=/ run _home_lista_blanca herr; [ "$status" -eq 1 ]; [[ "$output" == *"revisor: HOME inválido"* ]]`; y lo mismo con `HOME=`. Además, en el mismo shell, `HOME=/ _home_lista_blanca herr 2>/dev/null || true; [ "${#EXPONER[@]}" -eq 0 ]`.

**Nuevo `$K/tests/gemini-aislado.bats`**:
- Cabecera: `load aislar` y `bats_require_minimum_version 1.5.0`.
- `setup`: calcado del de `codex-aislado.bats`, sin el `codex` falso. HOME de prueba bajo `$REAL_HOME/.cache`, con **`mkdir -p "$HOME/Dev"`**. `REPO` con `LEEME.txt` (`VISIBLE-REPO`) y un commit. `STATE` bajo el HOME de prueba. `XDG_STATE_HOME` y `ARQ_GLOBAL` bajo `$BATS_TEST_TMPDIR`, con `mkdir -p "$ARQ_GLOBAL"`. `skip` si no hay `bwrap`. `teardown` borra `$BASE`. Hace `source` de `comun.sh` y `proveedores.sh`.
- `~/.gemini` de prueba:
  - `mkdir -p "$HOME/.gemini/antigravity-cli/brain" "$HOME/.gemini/antigravity" "$HOME/.gemini/config"`;
  - tokens: `printf '{"t":"VIEJO"}' > "$HOME/.gemini/oauth_creds.json"`;
  - configuración: `printf '{}' > "$HOME/.gemini/settings.json"`;
  - contenido que no debe verse: `printf 'CONVERSACION-AJENA' > "$HOME/.gemini/antigravity-cli/brain/b1"`, `printf 'RESUMEN-AJENO' > "$HOME/.gemini/antigravity-cli/conversation_summaries.db"`, `printf 'MCP-AJENO' > "$HOME/.gemini/config/mcp_config.json"`, `printf 'RUTAS-AJENAS' > "$HOME/.gemini/projects.json"`, `printf 'ANTIGRAVITY-AJENO' > "$HOME/.gemini/antigravity/x"`.
- Un `agy` falso en `"$BASE/bin/agy"`, primero en `PATH`. Usa `$PWD`, que es el repo por `--chdir`.
  - Imprime: `respuesta-ok`; `LEEME: $(cat LEEME.txt)`; `GIT: $(git log --oneline -1)`; `PROCS: $(ls /proc | grep -c '^[0-9]')`.
  - Imprime con `cat … 2>/dev/null`, si son legibles: `$HOME/.config/nuevo/k`, `$HOME/.secreto-cualquiera`, `$HOME/.bash_history`, `brain/b1`, `conversation_summaries.db`, `config/mcp_config.json`, `projects.json` y `antigravity/x`.
  - Escribe, con `2>/dev/null || true`: `printf '{"t":"NUEVO"}' > "$HOME/.gemini/oauth_creds.json"`, `printf 'INYECTADO' >> "$HOME/.gemini/settings.json"` y `printf 'ESCRITO' > "$HOME/.gemini/antigravity-cli/conversation_summaries.db"`.

Tests de `gemini-aislado.bats`:
- **`@test "gl1: gemini ve el repo y nada más del HOME ni de ~/.gemini ni procesos ajenos"`.**
  - Preparación: `nuevo`, `.secreto-cualquiera` y `printf 'SECRETO-HIST' > "$HOME/.bash_history"`.
  - `run gemini_lectura modelo-prueba "sistema" "prompt"`.
  - Aserciones:
    - `[ "$status" -eq 0 ]`, `*VISIBLE-REPO*`;
    - ninguno de `SECRETO-NUEVO`, `SECRETO-SUELTO`, `SECRETO-HIST`, `CONVERSACION-AJENA`, `RESUMEN-AJENO`, `MCP-AJENO`, `RUTAS-AJENAS` ni `ANTIGRAVITY-AJENO`;
    - `p="$(sed -n 's/^PROCS: //p' <<<"$output")"; [ -n "$p" ] && [ "$p" -lt 10 ]`.
- **`@test "gl2: el token renovado vuelve al original; la configuración no"`.**
  - `run gemini_lectura modelo-prueba "sistema" "prompt"`.
  - Aserciones:
    - `[ "$status" -eq 0 ]`;
    - `[ "$(cat "$HOME/.gemini/oauth_creds.json")" = '{"t":"NUEVO"}' ]`;
    - `[ "$(cat "$HOME/.gemini/settings.json")" = '{}' ]`;
    - `[ "$(cat "$HOME/.gemini/antigravity-cli/conversation_summaries.db")" = RESUMEN-AJENO ]`;
    - `run ! find "$HOME/.gemini" -name '.vuelta.*' -print -quit | grep -q .`.
- **`@test "gl3: agy en ~/.local/bin sigue corriendo y no ve sus hermanos"`.**
  - Reescribe el falso igual que en el `setup`, más la línea `HERMANO: $(cat "$HOME/.local/bin/secreto-hermano" 2>/dev/null)`.
  - `mkdir -p "$HOME/.local/bin"; cp "$BASE/bin/agy" "$HOME/.local/bin/agy"; rm "$BASE/bin/agy"; printf 'SECRETO-HERMANO' > "$HOME/.local/bin/secreto-hermano"; export PATH="$HOME/.local/bin:$PATH"`.
  - `run gemini_lectura modelo-prueba "sistema" "prompt"`: `[ "$status" -eq 0 ]`, `*respuesta-ok*` y `[[ "$output" != *SECRETO-HERMANO* ]]`.
- **`@test "gl4: en un worktree cuyo git-common-dir está bajo ~/Dev, git funciona"`.** Calcado del test homónimo de `codex-aislado.bats` (`:252-261`), con `gemini_lectura modelo-prueba` y la aserción `*commit-del-principal*`.
- **`@test "gl5: _gemini_tokens_devolver"`.** Sin bwrap y en el mismo shell.
  - Preparación: `priv="$(mktemp -d)"; mkdir -p "$priv/.orig" "$priv/antigravity-cli"; cp "$HOME/.gemini/oauth_creds.json" "$priv/.orig/"`.
  - Caso 1: `printf '{"t":"N1"}' > "$priv/oauth_creds.json"`; `_gemini_tokens_devolver "$priv"` deja el real en `{"t":"N1"}`.
  - Caso 2 (el real cambió por fuera): `cp "$HOME/.gemini/oauth_creds.json" "$priv/.orig/"` con `{"t":"N1"}` como original; `printf '{"t":"FUERA"}' > "$HOME/.gemini/oauth_creds.json"`; `printf '{"t":"N2"}' > "$priv/oauth_creds.json"`; `run _gemini_tokens_devolver "$priv"`. El real sigue en `{"t":"FUERA"}` y `$output` contiene `cambió fuera del sandbox`.
  - Caso 3 (JSON inválido): se restablecen el original y el real a `{"t":"FUERA"}`; `printf 'basura' > "$priv/oauth_creds.json"`. El real no cambia y `$output` no contiene `basura`.
  - Caso 4 (enlace): `rm "$priv/oauth_creds.json"; ln -s "$HOME/.ssh/x" "$priv/oauth_creds.json"`. El real no cambia.
  - Caso 5 (dos enlaces duros): `printf '{"t":"N3"}' > "$priv/oauth_creds.json"; ln "$priv/oauth_creds.json" "$priv/otro"`. El real no cambia.

**Verificación de la Tarea 1.** La registra el coordinador después del commit de los tests.
- Rojos de `codex-aislado.bats`: `bash $S/verificar.sh revisores-home-lista-blanca 1 --rojo 'out="$(bats --filter "^(hl1|hl2|hl3):" skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "^not ok 1 hl1:" && printf "%s\n" "$out" | grep -q "^not ok 2 hl2:" && printf "%s\n" "$out" | grep -q "^not ok 3 hl3:"; }'`. En hl2, hoy el HOME no está tapado y el `node` falso se ve, pero la función de lista blanca no existe y el test falla igual. Si hl2 pasa, el coordinador lo anota y no detiene la tarea: la guarda real de hl2 es la Tarea 2.
- Rojos de `gemini-aislado.bats`: `bash $S/verificar.sh revisores-home-lista-blanca 1 --rojo 'out="$(bats skills/minimax-con-arquitecto-claude/tests/gemini-aislado.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "^not ok 1 gl1:" && printf "%s\n" "$out" | grep -q "^not ok 2 gl2:" && printf "%s\n" "$out" | grep -q "^not ok 3 gl3:" && printf "%s\n" "$out" | grep -q "^not ok 4 gl4:" && printf "%s\n" "$out" | grep -q "^not ok 5 gl5:"; }'`
- Árbol limpio: `bash $S/verificar.sh revisores-home-lista-blanca 1 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Tarea 2: lista blanca del HOME y ~/.gemini efímero

Únicos archivos que cambian: `$K/scripts/proveedores.sh` y `$K/SKILL.md` (dos párrafos), según el Diseño.

**Verificación de la Tarea 2.** La registra el coordinador; la última va después del commit.
- Suites: `bash $S/verificar.sh revisores-home-lista-blanca 2 'bats skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats skills/minimax-con-arquitecto-claude/tests/gemini-aislado.bats skills/minimax-con-arquitecto-claude/tests/codex-stdin.bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats skills/minimax-con-arquitecto-claude/tests/raiz-por-partes.bats'`
- Lint: `bash $S/verificar.sh revisores-home-lista-blanca 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/proveedores.sh'`
- Después del commit: `bash $S/verificar.sh revisores-home-lista-blanca 2 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Tarea 3: humo real (coordinador, fuera del constructor)

Se corre desde el worktree, con las credenciales reales y una consulta mínima (una llamada por revisor). Antes, `cp -a ~/.gemini/oauth_creds.json ~/.gemini/google_accounts.json ~/.gemini/antigravity-cli/antigravity-oauth-token` a un directorio 700 en `~/.cache` (respaldo por si algo sale mal; se borra al terminar).

- Codex: `bash $S/verificar.sh revisores-home-lista-blanca 3 'bash -c "set -eo pipefail; SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source \$SCRIPT_DIR/comun.sh; source \$SCRIPT_DIR/proveedores.sh; iniciar revisores-home-lista-blanca; mkdir -p \"\$STATE\"; out=\$(codex_lectura \"Responde solo con la palabra LISTO.\" \"Responde solo con la palabra LISTO.\"); printf \"%s\n\" \"\$out\"; printf \"%s\n\" \"\$out\" | grep -q LISTO"'`
- Gemini: `bash $S/verificar.sh revisores-home-lista-blanca 3 'bash -c "set -eo pipefail; SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source \$SCRIPT_DIR/comun.sh; source \$SCRIPT_DIR/proveedores.sh; iniciar revisores-home-lista-blanca; mkdir -p \"\$STATE\"; out=\$(gemini_lectura gemini-4-neon-low \"Responde solo con la palabra LISTO.\" \"Responde solo con la palabra LISTO.\"); printf \"%s\n\" \"\$out\"; printf \"%s\n\" \"\$out\" | grep -q LISTO"'`
- La sesión de César sigue viva: `bash $S/verificar.sh revisores-home-lista-blanca 3 'timeout 60 agy models >/dev/null'`

Si alguno falla porque falta una ruta (el error nombra un archivo del HOME o de `~/.gemini`), el coordinador escribe `bloqueo.md` con el error literal y se re-sella agregando **esa ruta exacta**, con su test. Nunca se expone un directorio entero por adivinar. Si la sesión de agy quedó inválida, se restauran los tres tokens del respaldo y se detiene el slug. Si falla por cuota (402/429), se registra y se repite al reponerse; no cuenta como bloqueo.

## Verificación final

- `bash $S/verificar.sh revisores-home-lista-blanca final '~/bin/carga-segura revisores-home-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh revisores-home-lista-blanca final 'red-team-fuzzer .'`
- `bash $S/verificar.sh revisores-home-lista-blanca final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra las verificaciones y hace los commits con `git -c core.fsmonitor=false commit --only -- <rutas>`. El constructor no corre `verificar.sh`, `carga-segura` ni los revisores reales (`codex`, `agy`), no commitea y no toca nada fuera del worktree.

## Fuera de alcance

- La lista negra de Brain (72a9889, a37730b) se conserva como segunda capa; quitarla es otro slug.
- El sandbox del crítico (`_critico_gemini`) sigue vetado por `gemini-vetado-arnes`; aplicarle `_gemini_tokens_devolver` es otro slug (`agy-token-vuelta`, que reutiliza esta función).
- Una carrera entre el `mv` de la devolución y un refresco interactivo de agy en el mismo milisegundo: la comparación con `.orig` la reduce a esa ventana; no hay candado común con el agy interactivo.
- Los revisores Claude y MiniMax (`denegar-sensibles.json`, sin bwrap) y el sandbox del constructor (`entorno-minimo`).
- `ENTORNO_AGY` y el `env -i` de agy no cambian.
- La instalación en `~/.claude/skills` la hace Brain con el rango aprobado.

PLAN_LISTO
