**Zona SENSIBLE** (aislamiento de credenciales de los revisores). Asignado por Brain el 6-dic. Se planifica y se sella con crítica de otra casa; **construye Codex desde el 10-dic** (roles del 6-dic). La revisión la confirma otra casa distinta de quien construye (no Codex ni Copilot).

# revisores-home-lista-blanca: los revisores Codex y Gemini ven un HOME vacío salvo lo que necesitan

`K=skills/minimax-con-arquitecto-claude`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Base: ccce550 (main de config-claude: máscaras ampliadas de Brain y `/run` en tmpfs con `--unshare-pid` en los dos revisores). Rama `fix/revisores-home-lista-blanca`, worktree `~/ai-worktrees/config-claude-revisores-home`.

## Datos de cliente: no

## Diagnóstico

- `codex_lectura` (`$K/scripts/proveedores.sh:266-377`) y `gemini_lectura` (`:451-479`) montan la raíz entrada por entrada en solo lectura (`_raiz_por_partes`, `:207-223`), y con ella el `$HOME` real. Lo que no tapa una lista negra se ve: `_mascaras_secretos` (`:144-201`) más los tmpfs de `codex_lectura` (`:306-312`) y de `gemini_lectura` (`:456-459`, `:463`). Una lista negra siempre queda corta (6-dic: `~/.config/gh-student2` y unas 50 rutas más; Brain las agregó en 72a9889 y a37730b como contención).
- `/run` ya va en tmpfs con solo el archivo de `resolv.conf` y los dos revisores tienen `--unshare-pid` (ccce550, `:302-305` y `:462-467`). Este plan no lo toca, salvo agregar `--unshare-ipc --new-session --die-with-parent` como `_critico_gemini_args` (`criticos.sh:408`).
- **`gemini_lectura` y `~/.gemini`:** monta el `~/.gemini` real **en lectura y escritura** (`--bind`, `:464`). Gemini puede reescribir `settings.json`, `config/mcp_config.json` o `skills/` (código que corre fuera del sandbox en la siguiente sesión normal de agy) y lee `antigravity/` y `antigravity-cli/` (`brain`, `conversations`, `conversation_summaries.db` y sus `-wal`/`-shm`: conversaciones de otros repos), `projects.json` y `trustedFolders.json` (rutas de todos los repos, incluidos los de `~/Dev/muni`). Tampoco monta el `git-common-dir`.
- **Por qué no basta una copia de `~/.gemini`:** el 6-dic una copia efímera hizo que agy rotara el refresh token y dejó inválida la sesión real de César (por eso existe `gemini-vetado-arnes`). La copia sirve **si los tres archivos de token vuelven al original** al terminar: es el arreglo pendiente `agy-token-vuelta`, que este plan absorbe para `gemini_lectura`.
- Los binarios viven bajo el HOME: `codex` es `~/.nvm/versions/node/v22.23.4/lib/node_modules/@openai/codex/bin/codex.js` (enlace en `.../v22.23.4/bin/codex`, intérprete `node` en el mismo `bin/`); `agy` es el ELF `~/.local/bin/agy`.
- No hay una suite dedicada de aislamiento de `gemini_lectura` (`respaldo.bats` la prueba como eslabón de la cadena, con un test de bwrap real en `:953-989`). `tests/codex-aislado.bats` (17 tests) prueba `codex_lectura` con un `codex` falso en `$BASE/bin` (fuera del HOME de prueba) y `bwrap` real.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de política de montaje (lista blanca en vez de lista negra) dentro de dos funciones existentes, con tres funciones auxiliares.

## Diseño

Todas las funciones nuevas: variables `local`, sin `eval`, `if …; then …; fi` (nunca un `[[ … ]] && …` como última línea) y `return 0` explícito al final. Todas van en `proveedores.sh`, junto a `_raiz_por_partes`.

**`_home_lista_blanca <comando...>`** llena el array global `EXPONER` (declarado `EXPONER=()` junto a `RAIZ=()`).
- Si `HOME` no es absoluto (`[[ "${HOME:-}" == /* ]]`), lo mismo que abajo. `home_real="$(realpath -m -- "$HOME" 2>/dev/null || true)"`. Si está vacío, es `/` o es distinto de `$HOME` (el HOME pasa por un enlace: los binds `"$HOME/…"` no calzarían con el `--tmpfs "$home_real"`): `EXPONER=()`, `echo "revisor: HOME inválido" >&2` y `return 1`. Así, en todo lo que sigue, `$HOME` es canónico.
- `EXPONER=(--tmpfs "$home_real")`.
- **Raíces permitidas** (función interna `_raiz_permitida <ruta>`, que imprime la raíz o nada): si la ruta está bajo `$home_real/.nvm/versions/node/<v>/` o `$home_real/.local/share/<x>/`, la raíz es ese directorio; `<v>` y `<x>` deben calzar con `^[A-Za-z0-9._-]+$` y no ser `.` ni `..`; y la raíz debe cumplir `[[ -d "$raiz" && "$(readlink -f -- "$raiz")" == "$raiz" ]]` (ni ella ni sus padres son enlaces). Si la ruta es `$home_real/.local/bin/<nombre>` (`<nombre>` sin `/`, distinto de `.` y `..`), con `$home_real/.local/bin` directorio real (`readlink -f` igual a sí mismo), la «raíz» es el propio archivo, y debe ser un archivo regular no enlace. Cualquier otra ruta no tiene raíz.
- Por cada comando, **todo se valida antes de agregar nada**:
  - `r="$(command -v -- "$c" 2>/dev/null || true)"`; si no es ruta absoluta, se omite sin aviso.
  - `logica="$(realpath -m -s -- "$r")"`, `real="$(readlink -f -- "$r" 2>/dev/null || true)"`; si `real` está vacío o no es un archivo (`[[ -n "$real" && -f "$real" ]]`), se omite el comando sin agregar nada.
  - Si `real` está bajo `$home_real/`, necesita raíz permitida (`Rr`). Si no la tiene: aviso y se omite el comando.
  - Si `logica` está bajo `$home_real/` y es distinta de `real`, hay dos casos válidos: (a) `logica` tiene raíz permitida de directorio (`Rl`, se monta), o (b) `logica` es un **enlace** directamente en un `$home_real/.local/bin/` real y `real` ya es aceptable (fuera del HOME o con `Rr`): entonces se agrega `--ro-bind "$real" "$logica"` (el destino en el lugar del enlace). Cualquier otro caso: aviso y se omite el comando.
  - Solo si todo es válido se agregan, sin repetir, `--ro-bind "$Rr" "$Rr"`, `--ro-bind "$Rl" "$Rl"` y el caso (b).
  - El aviso es exactamente `revisor: <comando> está instalado en <real> bajo el HOME y no se expone`, por stderr (`>&2`).
- Solo `--ro-bind`, nunca `--bind`, salvo el `--tmpfs` inicial.

**Listas propias en `proveedores.sh`** (no puede usar las de `criticos.sh`, que se carga después y no en todos los tests): `readonly -a GEMINI_LECTURA_ARCHIVOS=(oauth_creds.json google_accounts.json settings.json installation_id antigravity-cli/antigravity-oauth-token antigravity-cli/installation_id antigravity-cli/settings.json)` (los siete de `CRITICO_GEMINI_ARCHIVOS`, `criticos.sh:47-55`) y `readonly -a GEMINI_LECTURA_TOKENS=(oauth_creds.json google_accounts.json antigravity-cli/antigravity-oauth-token)`.

**Directorio privado.** El llamador resuelve primero `tmp_base="$(realpath -e -- "${TMPDIR:-/tmp}")" || return 1`; si `tmp_base` es `$REPO`, `$STATE` o el `git-common-dir` (su ruta real) o está debajo de alguno, usa `tmp_base=/tmp` (que el sandbox tapa con `--tmpfs /tmp`). Luego crea `priv="$(mktemp -d "$tmp_base/gemini-estado.XXXXXX")"` (modo 700) y exige `[[ -n "$priv" && -d "$priv" && ! -L "$priv" ]]`; luego `priv="$(realpath -e -- "$priv")"` (si `TMPDIR` pasa por un enlace, se usa la ruta real, que es la que se tapa) y exige `[[ -d "$priv" && -O "$priv" ]]` sobre la canónica. Dentro: `$priv/gemini` es lo que se monta como `~/.gemini` y `$priv/orig` (nunca montado) guarda la copia intacta de los tokens.

**`_gemini_privado <priv>`** arma `$priv/gemini` por **lista blanca** con `GEMINI_LECTURA_ARCHIVOS`. `$HOME/.gemini` debe ser directorio no enlace (si no: `return 1`). Después de esa validación crea **siempre** `mkdir -m 700 -- "$priv/gemini" "$priv/orig"` (y `"$priv/gemini/antigravity-cli" "$priv/orig/antigravity-cli"` si existe el de origen), antes de copiar nada. `$HOME/.gemini/antigravity-cli` es opcional: si existe o es enlace, debe ser directorio no enlace (si no: `return 1`); si no existe, se omiten sus archivos. Cada archivo se copia con `install -m 600 -- … || return 1` solo si es regular no enlace (si una copia falla, la función sale 1 y no deja `gemini/` y `orig/` desincronizados); los tokens se copian además a `$priv/orig/` con la misma ruta relativa, **desde `$priv/gemini/<f>`** (no releyendo `$HOME/.gemini`), para que `gemini/` y `orig/` arranquen idénticos. Copiar cero archivos devuelve 0. Nada más de `~/.gemini` entra: ni `antigravity/`, ni `config/`, ni `skills/`, ni `projects.json`, ni `trustedFolders.json`, ni bases de datos. Si el humo de la Tarea 3 muestra que agy necesita otro archivo, se re-sella con esa ruta exacta.

**`_gemini_tokens_devolver <priv>`** devuelve al `~/.gemini` real los archivos de `GEMINI_LECTURA_TOKENS` **renovados**, uno por uno, con `n="$priv/gemini/$f"`, `o="$priv/orig/$f"`, `r="$HOME/.gemini/$f"` y `dir="$(dirname -- "$r")"`. Las comprobaciones van **en este orden** (ninguna abre un archivo antes de validar que no es enlace, FIFO ni directorio: agy controla `$priv/gemini` y puede plantar un enlace a un FIFO del host):
1. Si `o` no es archivo regular no enlace (el token no existía antes), se omite **en silencio**.
2. **Origen sin enlaces en ningún tramo:** `$priv/gemini` y, si `f` tiene directorio, `$priv/gemini/<dir>` son directorios no enlace; `[[ -f "$n" && ! -L "$n" && -r "$n" ]]`; y `[[ "$(realpath -e -- "$n")" == "$(realpath -e -- "$priv/gemini")/$f" ]]`. Si falla: aviso `gemini: <f> no es un archivo válido en el sandbox; no se devuelve`.
3. Si `cmp -s -- "$n" "$o"` (agy no lo cambió), se omite **en silencio**.
4. `n` es propio (`-O`), con un solo enlace duro (`stat -c %h` = 1) y tamaño entre 1 byte y 1 MiB (`b="$(stat -c %s -- "$n")"; (( b > 0 && b <= 1048576 ))`).
5. **Destino:** `$HOME/.gemini` y `$dir` son directorios no enlace, `[[ -f "$r" && ! -L "$r" && -r "$r" ]]` y `[[ "$(realpath -e -- "$r")" == "$(realpath -e -- "$HOME/.gemini")/$f" ]]`.
6. El real no cambió durante la corrida (`cmp -s -- "$r" "$o"`); si cambió (César refrescó la sesión por fuera), aviso `gemini: <f> cambió fuera del sandbox; no se devuelve`.
7. Si `[[ "$f" == *.json ]]`, `n` debe ser JSON válido, **falla cerrado**: `python3 -I -c 'import json,sys; d=json.load(open(sys.argv[1], encoding="utf-8")); sys.exit(0 if isinstance(d, dict) and d else 1)' "$n" >/dev/null 2>&1` debe salir 0 (un objeto JSON no vacío: `null`, `0`, `""` y `[]` no valen) (si python3 no corre, no se devuelve). Este chequeo nunca imprime el contenido.

Cualquier fallo de 2, 4, 5 o 7 descarta el archivo con un aviso que lo nombra, nunca con su contenido. **Todos los avisos de esta función van por stderr (`>&2`)**: `consultar` captura el stdout de `gemini_lectura` como la respuesta del revisor (`proveedores.sh:922`), y un aviso ahí rompería el veredicto. Si pasa todo, se escribe atómico: `t="$(mktemp -- "$dir/.vuelta.XXXXXX")"`, `install -m 600 -- "$n" "$t"` y `mv -f -T -- "$t" "$r"`; si algo falla, `rm -f -- "$t"`. La función termina con `return 0`.

**`gemini_lectura`:**
- **Todo el cuerpo corre en un subshell** (`gemini_lectura() ( … )`), así el `trap` y el fd del candado no tocan al llamador.
- Al inicio del subshell, **antes** del candado: `umask 077`; `command -v "$ARQ_BWRAP" >/dev/null || return 1`; `[[ -d "$HOME/.gemini" && ! -L "$HOME/.gemini" ]] || return 1`; `_home_lista_blanca agy || return 1` (un prerequisito que falta no crea `$ARQ_GLOBAL` ni espera el candado, y el candado nace 0600).
- `espera="${GEMINI_LECTURA_ESPERA_S:-600}"; [[ "$espera" =~ ^[0-9]+$ ]] || { echo "gemini: GEMINI_LECTURA_ESPERA_S inválido" >&2; return 1; }`. `mkdir -p "$ARQ_GLOBAL" || return 1`; candado exclusivo `exec {fd}>>"$ARQ_GLOBAL/gemini-lectura.lock" || return 1` y `flock -w "$espera" "$fd"`; si no lo obtiene: `echo "gemini: otra revisión Gemini tiene el candado" >&2` y `return 1`. Dos revisiones Gemini no se pisan los tokens.
- Después del candado, `priv` como arriba (si falla la validación: `return 1`). Dentro del subshell: `hijo=""`; `trap 'find "${priv:?}" -type d ! -perm -u=rwx -exec chmod u+rwx -- {} \; 2>/dev/null || true; rm -rf -- "${priv:?}"' EXIT` (sin `-depth` y con `\;`: cada directorio se arregla antes de que `find` baje a sus hijos, así funciona aunque agy deje `~/.gemini` en `000`) (si agy quita permisos dentro de su `~/.gemini`, `rm -rf` sin el `chmod` dejaría las copias de los tokens; `find -type d` no sigue enlaces); y para cada señal `trap '_gemini_corta 130' INT`, `trap '_gemini_corta 143' TERM`, `trap '_gemini_corta 129' HUP`, con `_gemini_corta() { if [[ -n "$hijo" ]]; then kill -TERM "$hijo" 2>/dev/null || true; wait "$hijo" 2>/dev/null || true; fi; exit "$1"; }` (como `criticos.sh:648-658`: el hijo va en segundo plano y se espera con `wait`, que sí se interrumpe con una señal). `_gemini_privado "$priv" || return 1`.
- El `prefijo` pasa a: `("$ARQ_BWRAP" "${RAIZ[@]}" --dev /dev --proc /proc --tmpfs /tmp --tmpfs /run --unshare-pid --unshare-ipc --new-session --die-with-parent "${EXPONER[@]}")`, más el `resolv.conf` como hoy. Después, `--tmpfs "$HOME/Dev"` y `--tmpfs "$ARQ_GLOBAL"`, cada uno solo `if [[ -d … ]]`. Luego `--ro-bind "$REPO" "$REPO"`, `--ro-bind "$STATE" "$STATE"` solo `if [[ -d "$STATE" ]]` y el `git-common-dir` (ver abajo); **después** de ellos `--tmpfs "$priv"` (como `tmp_base` nunca cae dentro de un montaje de solo lectura, `$priv` no tiene alias visibles dentro del sandbox) (oculta `$priv/orig` aunque `TMPDIR` esté fuera de `/tmp` o dentro del repo o del estado) y `--bind "$priv/gemini" "$HOME/.gemini"` (bwrap resuelve el origen en el host; escribible y efímero: SQLite y los renombres atómicos de agy funcionan ahí sin tocar el disco real). El `git-common-dir` va en `--ro-bind` con la misma condición que `codex_lectura` (`:318-323`). Al final, las máscaras y los `extra` como hoy.
- La corrida cierra el fd del candado **antes** de lanzar bwrap (si no, agy heredaría un descriptor escribible a un archivo del host): `local rc=0; timeout … "${prefijo[@]}" env -i … agy … </dev/null {fd}>&- & hijo=$!; wait "$hijo" || rc=$?; hijo=""`. Después, siempre `_gemini_tokens_devolver "$priv"`, y `return "$rc"` (el `trap EXIT` borra `$priv`; el candado se suelta al salir del subshell).

`GEMINI_LECTURA_ESPERA_S` (defecto `600`) se agrega al `unset` de `tests/aislar.bash` y a la tabla de variables de `SKILL.md`, junto a `GEMINI_CANDADO_ESPERA_S`: «Segundos que una revisión Gemini espera el candado `$ARQ_GLOBAL/gemini-lectura.lock`; si vence, la revisión sale 1».

**`codex_lectura`, rama aislada:** al `prefijo` de `:302` se agregan `--unshare-ipc --new-session --die-with-parent`. Después del `resolv.conf`: `_home_lista_blanca codex node || { rm -rf -- "$privado" "$home_codex"; return 1; }; prefijo+=("${EXPONER[@]}")`. El resto sigue igual y en el mismo orden.

**Textos:** los comentarios de cabecera de `codex_lectura` (`:256-258`, «EL RESTO de la raíz sigue legible…») y de `gemini_lectura` (`:446-450`) describen lo de arriba. En `SKILL.md`:
- en **Secretos**, «**El resto de la raíz sigue legible en solo lectura**, salvo los archivos enmascarados» pasa a «El resto de la raíz **fuera del HOME** sigue legible en solo lectura; el HOME es un tmpfs salvo el binario del revisor, el repo, el estado y el `git-common-dir`»;
- en `:32`, «Gemini corre con la raíz entera en solo lectura (`--ro-bind / /`)» pasa a «Gemini corre con la raíz en solo lectura, el HOME tapado y un `~/.gemini` efímero con solo su credencial y su configuración (los tokens renovados vuelven validados al original)».

Son los únicos cambios de texto.

## Tarea 1: tests en rojo (solo tests)

El constructor escribe los tests y **se detiene** sin tocar `scripts/` ni `SKILL.md`. Los `@test` llevan exactamente estos nombres, en este orden, al final de cada archivo. Las negaciones van con `run !` o `if …; then false; fi`, nunca con `! cmd` suelto.

**En `$K/tests/codex-aislado.bats`** (helpers y `setup` del archivo):

- **`@test "hl0: codex_lectura aísla con PID, IPC, sesión propia y muere con el padre"`.** Igual que gl0, con `REAL_BWRAP="$(command -v bwrap)"` definido en el propio test (envoltorio de `ARQ_BWRAP` que anota los argumentos y ejecuta `$REAL_BWRAP`), con `run codex_lectura "s" "p"` y las mismas cuatro banderas.
- **`@test "hl1: codex no ve el HOME fuera de lo expuesto"`.**
  - Preparación: `mkdir -p "$HOME/.config/nuevo"; printf 'SECRETO-NUEVO' > "$HOME/.config/nuevo/k"; printf 'SECRETO-SUELTO' > "$HOME/.secreto-cualquiera"` (ninguno está en `_mascaras_secretos`).
  - Reescribe `"$BIN/codex"` (heredoc con `'EOF'`) con un falso que toma `-o` como el del `setup` y escribe `respuesta-ok`; si son legibles, `NUEVO: $(cat "$HOME/.config/nuevo/k")` y `SUELTO: $(cat "$HOME/.secreto-cualquiera")`; y, siempre, `RESOLV: $(test -r /etc/resolv.conf && echo si || echo no)`.
  - `run codex_lectura "sistema" "prompt"`.
  - Aserciones: `[ "$status" -eq 0 ]`; `[[ "$output" == *respuesta-ok* ]]`; `[[ "$output" != *SECRETO-NUEVO* ]]`; `[[ "$output" != *SECRETO-SUELTO* ]]`; y, si `test -r /etc/resolv.conf` en el host, `[[ "$output" == *"RESOLV: si"* ]]`.
- **`@test "hl2: codex y node instalados bajo el HOME en raíces distintas siguen corriendo"`.**
  - `V="$HOME/.nvm/versions/node/v9"; mkdir -p "$V/bin"`.
  - `printf '#!/bin/sh\nexec /usr/bin/env bash "$@"\n' > "$V/bin/node"; chmod +x "$V/bin/node"`: un `node` falso que ejecuta el script con bash (el falso usa bashismos; `/bin/sh` es dash).
  - `mkdir -p "$HOME/.local/share/codexapp/bin"`; el `codex` falso pasa a `$HOME/.local/share/codexapp/bin/codex`: el mismo contenido, pero con primera línea `#!/usr/bin/env node`, y `chmod +x`.
  - `rm "$BIN/codex"`; `export PATH="$HOME/.local/share/codexapp/bin:$V/bin:$PATH"`.
  - `run codex_lectura "sistema" "prompt"`: `[ "$status" -eq 0 ]` y `[[ "$output" == *respuesta-ok* ]]`. Así falla si se omite `node` o la raíz de `.local/share`.
- **`@test "hl3: _home_lista_blanca"`.**
  - Preparación: `mkdir -p "$HOME/.local/bin" "$HOME/.nvm/versions/node/v9/bin" "$HOME/.local/share/app/bin" "$HOME/raro"`. Comandos falsos, cada uno con `printf '#!/bin/sh\n'` y `chmod +x`: `$HOME/.local/bin/herr`, `$HOME/.nvm/versions/node/v9/bin/nherr`, `$HOME/.local/share/app/bin/sherr`, `$HOME/raro/rherr`.
  - Enlaces: `ln -s "$HOME/raro/rherr" "$HOME/.local/bin/malo"` (hacia lo prohibido); `ln -s "$HOME/.local/share/app/bin/sherr" "$HOME/.local/bin/bueno"` (hacia lo permitido); `printf '#!/bin/sh\n' > "$HOME/.local/bin/herr2"; chmod +x "$HOME/.local/bin/herr2"; ln -s "$HOME/.local/bin/herr2" "$HOME/raro/vuelta"` (desde lo prohibido, hacia un destino que nadie más expone); `ln -s "$HOME" "$HOME/.local/share/escape"`; `mkdir -p "$HOME/.nvm/versions/node/v10/sub"; printf '#!/bin/sh\n' > "$HOME/.nvm/versions/node/v10/sub/eherr"; chmod +x` (otra versión que nadie más expone; sin poner `.../v10/sub` en `PATH`: `eherr` solo se alcanza por la raíz-enlace `escape`).
  - `PATH="$HOME/.local/bin:$HOME/.nvm/versions/node/v9/bin:$HOME/.local/share/app/bin:$HOME/raro:$HOME/.local/share/escape/.nvm/versions/node/v10/sub:$PATH"`.
  - Llamada: `prueba() { local -; set -euo pipefail; _home_lista_blanca herr nherr sherr rherr malo bueno vuelta eherr no-existe env 2>"$BATS_TEST_TMPDIR/err"; }; prueba`; `s="$(printf '%s\n' "${EXPONER[@]}")"`; `h="$(realpath -m "$HOME")"`.
  - Aserciones:
    - `[ "${EXPONER[0]}" = --tmpfs ]` y `[ "${EXPONER[1]}" = "$h" ]`.
    - `printf '%s\n' "$s" | grep -qxF "$h/.local/bin/herr"`; `run ! grep -qxF "$h/.local/bin" <<<"$s"`.
    - `grep -qxF "$h/.nvm/versions/node/v9" <<<"$s"` y `grep -qxF "$h/.local/share/app" <<<"$s"`.
    - `bueno`: el par consecutivo `"$h/.local/share/app/bin/sherr"` / `"$h/.local/bin/bueno"` aparece en `EXPONER`, comprobado con un bucle sobre los índices.
    - Nada de `raro` ni `escape`: `run ! grep -qF "$h/raro" <<<"$s"`; `run ! grep -qF "escape" <<<"$s"`; `run ! grep -qxF "$h/.local/bin/malo" <<<"$s"`; y lo que solo validaba bien una parte no se agrega a medias: `run ! grep -qF "v10" <<<"$s"` y `run ! grep -qF "herr2" <<<"$s"`.
    - Avisos: `grep -qF "rherr está instalado en" "$BATS_TEST_TMPDIR/err"`, `grep -qF "malo está instalado en" "$BATS_TEST_TMPDIR/err"` y `grep -qF "vuelta está instalado en" "$BATS_TEST_TMPDIR/err"` y `grep -qF "eherr está instalado en" "$BATS_TEST_TMPDIR/err"`.
    - Solo el `--tmpfs` inicial y `--ro-bind`: `run ! grep -qx -- --bind <<<"$s"`; `[ "$(grep -cx -- --tmpfs <<<"$s")" -eq 1 ]`; nada de `/usr` (`run ! grep -q '^/usr' <<<"$s"`).
    - Sin duplicados: `_home_lista_blanca herr herr; [ "${#EXPONER[@]}" -eq 5 ]`. La deduplicación compara el par `(origen, destino)` de cada `--ro-bind`, no solo el origen.
    - HOME inválido: `HOME=/ run _home_lista_blanca herr; [ "$status" -eq 1 ]; [[ "$output" == *"revisor: HOME inválido"* ]]`; y lo mismo con `HOME=`, con `HOME=relativo` y con un HOME que pasa por un enlace (`ln -s "$HOME" "$BATS_TEST_TMPDIR/home-enlace"; HOME="$BATS_TEST_TMPDIR/home-enlace" run _home_lista_blanca herr`). Además, en el mismo shell, `HOME=/ _home_lista_blanca herr 2>/dev/null || true; [ "${#EXPONER[@]}" -eq 0 ]`.

**Nuevo `$K/tests/gemini-aislado.bats`**:
- Cabecera: `load aislar` y `bats_require_minimum_version 1.5.0`.
- `setup`: calcado del de `codex-aislado.bats`, sin el `codex` falso. Define `REAL_BWRAP="$(command -v bwrap)"` (como `respaldo.bats:51`). HOME de prueba bajo `$REAL_HOME/.cache`, con **`mkdir -p "$HOME/Dev"`**. `REPO` con `LEEME.txt` (`VISIBLE-REPO`) y un commit. `STATE` bajo el HOME de prueba. `XDG_STATE_HOME` y `ARQ_GLOBAL` bajo `$BATS_TEST_TMPDIR`, con `mkdir -p "$ARQ_GLOBAL"`. `skip` si no hay `bwrap`. `teardown` restaura permisos y borra: `find "$BASE" -type d ! -perm -u=rwx -exec chmod u+rwx -- {} \; 2>/dev/null || true; rm -rf -- "$BASE"`. Hace `source` de `comun.sh` y `proveedores.sh`.
- `~/.gemini` de prueba:
  - `mkdir -p "$HOME/.gemini/antigravity-cli/brain" "$HOME/.gemini/antigravity" "$HOME/.gemini/config"`;
  - tokens: `printf '{"t":"VIEJO"}' > "$HOME/.gemini/oauth_creds.json"`, `printf '{"g":"VIEJO"}' > "$HOME/.gemini/google_accounts.json"`, `printf 'AG-VIEJO' > "$HOME/.gemini/antigravity-cli/antigravity-oauth-token"`;
  - configuración: `printf '{}' > "$HOME/.gemini/settings.json"`;
  - contenido que no debe verse: `printf 'CONVERSACION-AJENA' > "$HOME/.gemini/antigravity-cli/brain/b1"`, `printf 'RESUMEN-AJENO' > "$HOME/.gemini/antigravity-cli/conversation_summaries.db"`, `printf 'MCP-AJENO' > "$HOME/.gemini/config/mcp_config.json"`, `printf 'RUTAS-AJENAS' > "$HOME/.gemini/projects.json"`, `printf 'ANTIGRAVITY-AJENO' > "$HOME/.gemini/antigravity/x"`.
- Un `agy` falso en `"$BASE/bin/agy"`, primero en `PATH`. Usa `$PWD`, que es el repo por `--chdir`.
  - Imprime: `respuesta-ok`; `LEEME: $(cat LEEME.txt)`; `GIT: $(git log --oneline -1)`; `PROCS: $(ls /proc | grep -c '^[0-9]')`; `FDS: $(ls -l /proc/$$/fd 2>/dev/null | grep -c gemini-lectura.lock || true)`. El falso no usa `set -e` y cada `cat` lleva `2>/dev/null` (en gl4 no hay `LEEME.txt`).
  - Imprime con `cat … 2>/dev/null`, si son legibles: `$HOME/.config/nuevo/k`, `$HOME/.secreto-cualquiera`, `$HOME/.bash_history`, `brain/b1`, `conversation_summaries.db`, `config/mcp_config.json`, `projects.json` y `antigravity/x`.
  - Escribe, con `2>/dev/null || true`: `printf '{"t":"NUEVO"}' > "$HOME/.gemini/oauth_creds.json"`, `printf 'AG-NUEVO' > "$HOME/.gemini/antigravity-cli/antigravity-oauth-token"`, `printf 'INYECTADO' >> "$HOME/.gemini/settings.json"` y `printf 'ESCRITO' > "$HOME/.gemini/antigravity-cli/conversation_summaries.db"`.

Tests de `gemini-aislado.bats`:
- **`@test "gl0: gemini_lectura aísla con PID, IPC, sesión propia y muere con el padre"`.** `ARQ_BWRAP` apunta a un envoltorio en `$BASE/bin/bwrap-log` que anota `printf '%s\n' "$@" > "$BATS_TEST_TMPDIR/bwrap.args"` y hace `exec $REAL_BWRAP "$@"`. `run gemini_lectura modelo-prueba "s" "p"`; `[ "$status" -eq 0 ]`; y `grep -qx -- "$b" "$BATS_TEST_TMPDIR/bwrap.args"` para cada `b` en `--unshare-pid --unshare-ipc --new-session --die-with-parent`.
- **`@test "gl1: gemini ve el repo y nada más del HOME ni de ~/.gemini ni procesos ajenos"`.**
  - Preparación: `nuevo`, `.secreto-cualquiera` y `printf 'SECRETO-HIST' > "$HOME/.bash_history"`.
  - `run gemini_lectura modelo-prueba "sistema" "prompt"`.
  - Aserciones:
    - `[ "$status" -eq 0 ]`, `*VISIBLE-REPO*`;
    - ninguno de `SECRETO-NUEVO`, `SECRETO-SUELTO`, `SECRETO-HIST`, `CONVERSACION-AJENA`, `RESUMEN-AJENO`, `MCP-AJENO`, `RUTAS-AJENAS` ni `ANTIGRAVITY-AJENO`;
    - `p="$(sed -n 's/^PROCS: //p' <<<"$output")"; [ -n "$p" ] && [ "$p" -lt 10 ]`;
    - `[[ "$output" == *"FDS: 0"* ]]` (el fd del candado no entra al sandbox).
- **`@test "gl1b: TMPDIR fuera de /tmp: orig no se ve, priv se borra aunque agy quite permisos y ~/.gemini del host sigue escribible"`.** `mkdir -m 700 "$BASE/tmp"; printf si > "$BASE/tmp/centinela"; export TMPDIR="$BASE/tmp"`. Se reescribe `$BASE/bin/agy` con la ruta del host **interpolada al escribirlo** (dentro del sandbox `TMPDIR` es `/tmp`): imprime `CENTINELA: ` + `cat "<BASE>/tmp/centinela"`, luego `ORIG: ` + `cat "<BASE>"/tmp/gemini-estado.*/orig/oauth_creds.json 2>/dev/null`, y al final `chmod 500 "$HOME/.gemini/antigravity-cli"; chmod 000 "$HOME/.gemini"`. `run gemini_lectura modelo-prueba "s" "p"`: `[ "$status" -eq 0 ]`; `[[ "$output" == *"CENTINELA: si"* ]]` (control positivo: `$BASE/tmp` sí se ve); la línea `ORIG:` no contiene `{"t":`; `[ -w "$HOME/.gemini" ]` y `[ -x "$HOME/.gemini" ]` (el `chmod` del sandbox no toca el `~/.gemini` real: en HEAD, con el `--bind` directo, esto falla y da el rojo legítimo); y `restos="$(find "$BASE/tmp" -maxdepth 1 -name 'gemini-estado.*' -print -quit)"; [ -z "$restos" ]`.
- **`@test "gl2: el token renovado vuelve al original; la configuración no"`.**
  - `run gemini_lectura modelo-prueba "sistema" "prompt"`.
  - Aserciones:
    - `[ "$status" -eq 0 ]`;
    - `[ "$(cat "$HOME/.gemini/oauth_creds.json")" = '{"t":"NUEVO"}' ]`, `[ "$(cat "$HOME/.gemini/antigravity-cli/antigravity-oauth-token")" = AG-NUEVO ]`, `[ "$(stat -c %a "$HOME/.gemini/oauth_creds.json")" = 600 ]` y `[ "$(cat "$HOME/.gemini/google_accounts.json")" = '{"g":"VIEJO"}' ]` (no cambió: queda igual);
    - `[ "$(cat "$HOME/.gemini/settings.json")" = '{}' ]`;
    - `[ "$(cat "$HOME/.gemini/antigravity-cli/conversation_summaries.db")" = RESUMEN-AJENO ]`;
    - `restos="$(find "$HOME/.gemini" -name '.vuelta.*' -print -quit)"; [ -z "$restos" ]`.
  - Segunda corrida (agy falla después de renovar): se reescribe `$BASE/bin/agy` para que escriba `{"t":"OTRO"}` en `$HOME/.gemini/oauth_creds.json` y salga `3`; `run gemini_lectura modelo-prueba "sistema" "prompt"`: `[ "$status" -eq 3 ]` y `[ "$(cat "$HOME/.gemini/oauth_creds.json")" = '{"t":"OTRO"}' ]` (los tokens vuelven siempre, también con error).
- **`@test "gl2b: con el candado tomado, gemini_lectura no corre"`.** `exec {f}>>"$ARQ_GLOBAL/gemini-lectura.lock"; flock "$f"`; `GEMINI_LECTURA_ESPERA_S=1 run gemini_lectura modelo-prueba "s" "p"`; `[ "$status" -eq 1 ]`, `[[ "$output" == *"otra revisión Gemini tiene el candado"* ]]` y `[[ "$output" != *respuesta-ok* ]]`; `exec {f}>&-`.
- **`@test "gl3: agy en ~/.local/bin sigue corriendo y no ve sus hermanos"`.**
  - Reescribe el falso igual que en el `setup`, más la línea `HERMANO: $(cat "$HOME/.local/bin/secreto-hermano" 2>/dev/null)`.
  - `mkdir -p "$HOME/.local/bin"; cp "$BASE/bin/agy" "$HOME/.local/bin/agy"; rm "$BASE/bin/agy"; printf 'SECRETO-HERMANO' > "$HOME/.local/bin/secreto-hermano"; export PATH="$HOME/.local/bin:$PATH"`.
  - `run gemini_lectura modelo-prueba "sistema" "prompt"`: `[ "$status" -eq 0 ]`, `*respuesta-ok*` y `[[ "$output" != *SECRETO-HERMANO* ]]`.
- **`@test "gl4: en un worktree cuyo git-common-dir está bajo ~/Dev, git funciona"`.** Calcado del test homónimo de `codex-aislado.bats` (`:252-261`), con `gemini_lectura modelo-prueba` y la aserción `*commit-del-principal*`.
- **`@test "gl5: _gemini_tokens_devolver"`.** Sin bwrap, en el mismo shell. Cada caso arranca con `prep` (función del test): `priv="$BATS_TEST_TMPDIR/priv"; rm -rf "$priv"; mkdir -p "$priv/gemini/antigravity-cli" "$priv/orig/antigravity-cli"; printf '{"t":"O"}' > "$HOME/.gemini/oauth_creds.json"; cp "$HOME/.gemini/oauth_creds.json" "$priv/orig/"; cp "$HOME/.gemini/oauth_creds.json" "$priv/gemini/"; printf 'AG-O' > "$HOME/.gemini/antigravity-cli/antigravity-oauth-token"; cp "$HOME/.gemini/antigravity-cli/antigravity-oauth-token" "$priv/orig/antigravity-cli/"; cp "$HOME/.gemini/antigravity-cli/antigravity-oauth-token" "$priv/gemini/antigravity-cli/"`. Todas las llamadas con `run --separate-stderr _gemini_tokens_devolver "$priv"`, y en todas `[ -z "$output" ]` (nada por stdout).
  - Caso 1 (vuelve): `prep`; `printf '{"t":"N1"}' > "$priv/gemini/oauth_creds.json"`; `printf 'AG-N1' > "$priv/gemini/antigravity-cli/antigravity-oauth-token"`. El real queda en `{"t":"N1"}` y `AG-N1`, `[ "$(stat -c %a "$HOME/.gemini/oauth_creds.json")" = 600 ]`; `[ -z "$(find "$HOME/.gemini" -name '.vuelta.*')" ]`.
  - Caso 2 (el real cambió por fuera): `prep`; `printf '{"t":"FUERA"}' > "$HOME/.gemini/oauth_creds.json"`; `printf '{"t":"N2"}' > "$priv/gemini/oauth_creds.json"`. El real sigue en `{"t":"FUERA"}` y `$stderr` contiene `cambió fuera del sandbox`.
  - Caso 3 (JSON inválido): `prep`; `printf 'basura' > "$priv/gemini/oauth_creds.json"`. El real sigue en `{"t":"O"}`, `$stderr` nombra `oauth_creds.json` y no contiene `basura`. Caso 3b (JSON degenerado): `prep`; `printf 'null' > "$priv/gemini/oauth_creds.json"`: el real no cambia. Caso 3c (tamaño): `prep`; `{ printf '{"t":"'; head -c 1048600 /dev/zero | tr '\0' a; printf '"}'; } > "$priv/gemini/oauth_creds.json"`: el real no cambia.
  - Caso 4 (enlace a un JSON válido): `prep`; `printf '{"robado":1}' > "$HOME/otro.json"; rm -f -- "$priv/gemini/oauth_creds.json"; ln -s "$HOME/otro.json" "$priv/gemini/oauth_creds.json"`. El real sigue en `{"t":"O"}` y `$stderr` nombra `oauth_creds.json`.
  - Caso 5 (dos enlaces duros): `prep`; `printf '{"t":"N3"}' > "$priv/gemini/oauth_creds.json"; ln "$priv/gemini/oauth_creds.json" "$priv/otro"`. El real sigue en `{"t":"O"}`.
  - Caso 6 (directorio intermedio cambiado por un enlace): `prep`; `mkdir -p "$HOME/fuera"; printf 'AG-ROBADO' > "$HOME/fuera/antigravity-oauth-token"; rm -rf "$priv/gemini/antigravity-cli"; ln -s "$HOME/fuera" "$priv/gemini/antigravity-cli"`. El real sigue en `AG-O`.
  - Caso 7 (sin cambios ni original): `prep`; `rm "$priv/orig/oauth_creds.json"`; `[ "$status" -eq 0 ]`, `$output` y `$stderr` vacíos.
  - Caso 8 (FIFO): `prep`; `rm "$priv/gemini/oauth_creds.json"; mkfifo "$HOME/fifo"; ln -s "$HOME/fifo" "$priv/gemini/oauth_creds.json"`; `run --separate-stderr timeout 10 bash -c 'SCRIPT_DIR="$1"; source "$1/comun.sh"; source "$1/proveedores.sh"; _gemini_tokens_devolver "$2"' _ "$BATS_TEST_DIRNAME/../scripts" "$priv"`; `[ "$status" -eq 0 ]` (no se cuelga), `[ -z "$output" ]`, `$stderr` nombra `oauth_creds.json` y el real sigue en `{"t":"O"}`. Caso 8b (FIFO directo): `prep`; `rm "$priv/gemini/oauth_creds.json"; mkfifo "$priv/gemini/oauth_creds.json"`; la misma llamada con `timeout 10`: `[ "$status" -eq 0 ]`, `[ -z "$output" ]` y el real sigue en `{"t":"O"}`.
  - Caso 9 (destino enlace, Paso 5): `prep`; `printf '{"t":"O"}' > "$HOME/blanco.json"; ln -sf "$HOME/blanco.json" "$HOME/.gemini/oauth_creds.json"; printf '{"t":"N9"}' > "$priv/gemini/oauth_creds.json"`; `run --separate-stderr _gemini_tokens_devolver "$priv"`: `[ -L "$HOME/.gemini/oauth_creds.json" ]`, `[ "$(cat "$HOME/blanco.json")" = '{"t":"O"}' ]` y `$stderr` nombra `oauth_creds.json`.
- **`@test "gl6: _gemini_privado"`.** Sin bwrap. (a) `~/.gemini` vacío: `rm -rf "$HOME/.gemini"; mkdir "$HOME/.gemini"; priv="$BATS_TEST_TMPDIR/p1"; mkdir -m 700 "$priv"; run _gemini_privado "$priv"`: `[ "$status" -eq 0 ]`, `[ -d "$priv/gemini" ]`, `[ -d "$priv/orig" ]`, `[ "$(stat -c %a "$priv/gemini")" = 700 ]` y `[ "$(stat -c %a "$priv/orig")" = 700 ]`. (b) `~/.gemini` enlace: `mv "$HOME/.gemini" "$HOME/g2"; ln -s "$HOME/g2" "$HOME/.gemini"`; con un `priv` nuevo, `run _gemini_privado "$priv"`: `[ "$status" -eq 1 ]`; deshacer. (c) `antigravity-cli` enlace: `rm -rf "$HOME/.gemini/antigravity-cli"; mkdir "$HOME/ag"; ln -s "$HOME/ag" "$HOME/.gemini/antigravity-cli"`; con un `priv` nuevo, `run _gemini_privado "$priv"`: `[ "$status" -eq 1 ]`; deshacer. (a2) `printf '{"t":"A2"}' > "$HOME/.gemini/oauth_creds.json"`; con un `priv` nuevo: `[ "$(stat -c %a "$priv/gemini/oauth_creds.json")" = 600 ]` y `[ "$(stat -c %a "$priv/orig/oauth_creds.json")" = 600 ]`. (d) token enlace: `printf '{"x":1}' > "$HOME/otro.json"; ln -sf "$HOME/otro.json" "$HOME/.gemini/oauth_creds.json"`; con un `priv` nuevo, `run _gemini_privado "$priv"`: `[ "$status" -eq 0 ]`, `[ ! -e "$priv/gemini/oauth_creds.json" ]` y `[ ! -e "$priv/orig/oauth_creds.json" ]`.

**Verificación de la Tarea 1.** La registra el coordinador después del commit de los tests.
- Rojos de `codex-aislado.bats`: `bash $S/verificar.sh revisores-home-lista-blanca 1 --rojo 'out="$(bats --filter "^(hl1|hl3):" skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "^not ok 1 hl1:" && printf "%s\n" "$out" | grep -q "^not ok 2 hl3:"; }'`
- hl0 en rojo aparte: `bash $S/verificar.sh revisores-home-lista-blanca 1 --rojo 'bats --filter "^hl0:" skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats'`.
- hl2 es guarda (pasa hoy, porque el HOME no está tapado): `bash $S/verificar.sh revisores-home-lista-blanca 1 'bats --filter "^hl2:" skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats'`
- Rojos de `gemini-aislado.bats`: `bash $S/verificar.sh revisores-home-lista-blanca 1 --rojo 'out="$(bats skills/minimax-con-arquitecto-claude/tests/gemini-aislado.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "^not ok 1 gl0:" && printf "%s\n" "$out" | grep -q "^not ok 2 gl1:" && printf "%s\n" "$out" | grep -q "^not ok 3 gl1b:" && printf "%s\n" "$out" | grep -q "^not ok 4 gl2:" && printf "%s\n" "$out" | grep -q "^not ok 5 gl2b:" && printf "%s\n" "$out" | grep -q "^not ok 6 gl3:" && printf "%s\n" "$out" | grep -q "^not ok 7 gl4:" && printf "%s\n" "$out" | grep -q "^not ok 8 gl5:" && printf "%s\n" "$out" | grep -q "^not ok 9 gl6:"; }'`
- Árbol limpio: `bash $S/verificar.sh revisores-home-lista-blanca 1 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Tarea 2: lista blanca del HOME y ~/.gemini efímero

Únicos archivos que cambian: `$K/scripts/proveedores.sh`, `$K/SKILL.md` (dos párrafos y una fila de la tabla) y `$K/tests/aislar.bash` (una variable en el `unset`), según el Diseño.

**Verificación de la Tarea 2.** La registra el coordinador; la última va después del commit.
- Suites: `bash $S/verificar.sh revisores-home-lista-blanca 2 'bats skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats skills/minimax-con-arquitecto-claude/tests/gemini-aislado.bats skills/minimax-con-arquitecto-claude/tests/codex-stdin.bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats skills/minimax-con-arquitecto-claude/tests/raiz-por-partes.bats'`
- Lint: `bash $S/verificar.sh revisores-home-lista-blanca 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/proveedores.sh'`
- Después del commit: `bash $S/verificar.sh revisores-home-lista-blanca 2 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`

## Tarea 3: humo real (coordinador, fuera del constructor)

Se corre desde el worktree, con las credenciales reales y una consulta mínima (una llamada por revisor). Antes, `cp -a ~/.gemini/oauth_creds.json ~/.gemini/google_accounts.json ~/.gemini/antigravity-cli/antigravity-oauth-token` a un directorio 700 en `~/.cache` (respaldo por si algo sale mal; se borra al terminar).

- Codex: `bash $S/verificar.sh revisores-home-lista-blanca 3 'bash -c "set -eo pipefail; SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source \$SCRIPT_DIR/comun.sh; source \$SCRIPT_DIR/proveedores.sh; iniciar revisores-home-lista-blanca; mkdir -p \"\$STATE\"; out=\$(codex_lectura \"Responde solo con la palabra LISTO.\" \"Responde solo con la palabra LISTO.\"); printf \"%s\n\" \"\$out\"; grep -q LISTO <<<\"\$out\""'`
- Gemini: `bash $S/verificar.sh revisores-home-lista-blanca 3 'bash -c "set -eo pipefail; SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source \$SCRIPT_DIR/comun.sh; source \$SCRIPT_DIR/proveedores.sh; iniciar revisores-home-lista-blanca; mkdir -p \"\$STATE\"; out=\$(gemini_lectura gemini-4-neon-low \"Responde solo con la palabra LISTO.\" \"Responde solo con la palabra LISTO.\"); printf \"%s\n\" \"\$out\"; grep -q LISTO <<<\"\$out\""'`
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

## Crítica de otra casa y sellado sin crítica del arnés

Regla temporal de César (6-dic, vía Brain, «Sí, aplica a todos»): con Copilot 1 y 2 sin cuota mensual, se sella sin la cadena del arnés adjuntando la crítica de otra casa sobre la versión vigente. `critica-otra-casa.md`: agy1.sh (Google, bwrap solo lectura, turno `~/.cache/agy1.turno`), 2026-12-07, plan sha256 `dec03ad177adf18d`, veredicto **CRITICA: OK**, sin objeciones de fondo. Después solo se aplicaron sus notas de forma: copia de `orig/` desde `$priv/gemini/` y `$REAL_BWRAP` en hl0/gl0. Rondas anteriores en `critica-otra-casa-v*.md`.

PLAN_LISTO
