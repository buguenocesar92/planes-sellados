cuenta=agy (sesión de César, agy directo) modelo=gemini-4-neon-high casa=Google/Gemini
fecha: 2026-12-06T20:12:27-03:00 plan sha256=833ffe6cf33b1be3 HEAD=ccce550
---
Revisión de [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md) frente al código en HEAD (`ccce550`).

## Objeciones de FONDO

### 1. Descriptor escribible del candado filtrado al sandbox en `gemini_lectura` + fuga/deadlock y falta de `mkdir -p`
- **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L50-L53) (vs. [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L525-L526) y [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L648-L654)).
- **Problema:**
  1. **Seguridad (escritura al disco real desde el sandbox):** `bwrap` hereda descriptores abiertos `> 2` (verificado con `bwrap`: el fd llega abierto a `/proc/self/fd/<N>`). El plan toma `flock -w 600` sobre `"$ARQ_GLOBAL/gemini-lectura.lock"` en un fd propio, pero no ordena cerrarlo en el hijo antes de invocar `bwrap`. Así, `agy` dentro del sandbox recibe un **descriptor escribible al archivo real del host**, saltándose el `--tmpfs "$ARQ_GLOBAL"` y la raíz en solo lectura: puede escribir en el disco real y ejecutar `flock -u` sobre ese fd para liberar el candado.
  2. **Fuga del candado / deadlock y directorio ausente:** no se hace `mkdir -p "$ARQ_GLOBAL"` antes de abrir el lock (falla si `$ARQ_GLOBAL` aún no existe) ni se exige cerrar el fd en las salidas tempranas de error (`mktemp`, `_gemini_privado`, `_home_lista_blanca`). Si falla tras tomar el lock sin cerrar el fd en el mismo shell, la siguiente invocación se bloquea 600 s contra sí misma.
  3. **Sin cobertura de test:** `gemini-aislado.bats` no comprueba ni que el candado serialice/falle ocupado ni que `gemini-lectura.lock` no aparezca en `/proc/$$/fd/*` dentro del sandbox (a diferencia de `gc1`/`gc6` en [critico-gemini-copia.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats#L75-L83)).
- **Arreglo concreto:**
  - Ejecutar `mkdir -p "$ARQ_GLOBAL" || return 1` antes de abrir el candado.
  - Cerrar `exec {fd_lock}>&-` en **todas** las ramas de salida (normal y `return 1`) y lanzar la ejecución de `bwrap` en subshell cerrando el fd antes de `exec`: `( exec {fd_lock}>&-; exec timeout ... )`.
  - Añadir en `gemini-aislado.bats` una comprobación en el falso `agy` de que ningún `/proc/$$/fd/*` apunta a `gemini-lectura.lock`, y un test de candado ocupado.

### 2. Traversal por enlace simbólico en directorio intermedio en `_gemini_tokens_devolver`, destino sin validar y sin `trap` para `$priv`
- **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L39-L53).
- **Problema:**
  1. **Symlink en padre intermedio (`$priv/antigravity-cli`):** `agy` tiene acceso de escritura a `$priv` (`--bind "$priv" "$HOME/.gemini"`). Puede ejecutar `rm -rf "$HOME/.gemini/antigravity-cli" && ln -s <dir_del_host> "$HOME/.gemini/antigravity-cli"`. Fuera del sandbox, `_gemini_tokens_devolver` solo exige `-f`, `! -L`, `-O`, `-s` y `stat -c %h = 1` sobre `$priv/$f`: `-L` únicamente comprueba el componente final (`antigravity-oauth-token`), no el subdirectorio `antigravity-cli` (el mismo vector documentado en [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L678-L683)).
  2. **Destino sin validar en `_gemini_tokens_devolver`:** no se comprueba `! -L` sobre `$HOME/.gemini`, `$HOME/.gemini/antigravity-cli` ni `$HOME/.gemini/$f` antes de `cmp`, `mktemp` y `mv -f -T`.
  3. **Symlink en `$priv` en `_gemini_privado`:** `[[ -d "$priv" && -O "$priv" ]]` ([plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L39)) no incluye `! -L "$priv"`.
  4. **Residuo de tokens en `/tmp` ante señal:** `gemini_lectura` ([plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L51-L53)) no instala un `trap` (en subshell propio para no pisar traps del llamador) que borre `$priv` si recibe `INT`/`TERM`/`HUP` mientras corre `agy`, dejando los tokens OAuth en `/tmp/gemini-estado.XXXXXX` (regresión respecto a [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L57-L97)).
- **Arreglo concreto:**
  - En `_gemini_privado`: exigir `[[ -d "$priv" && ! -L "$priv" && -O "$priv" ]]`.
  - En `_gemini_tokens_devolver`: verificar `! -L` en `$priv`, en todo directorio padre dentro de `$priv` (p. ej. `$priv/antigravity-cli`) y exigir `[[ "$(realpath -e -- "$priv/$f")" == "$(realpath -e -- "$priv")/$f" ]]`; en el destino, exigir `[[ -d "$HOME/.gemini" && ! -L "$HOME/.gemini" ]]`, que el subdirectorio padre (`antigravity-cli`) sea directorio no enlace y `[[ ! -L "$HOME/.gemini/$f" ]]`; pasar `--` a `install -m 600 -- "$priv/$f" "$t"`.
  - En `gemini_lectura`: limpiar `$priv` también por `trap` ante `EXIT`/`INT`/`TERM`/`HUP` sin sobrescribir traps del llamador.

### 3. `hl3` no prueba el rechazo de una raíz permitida que es enlace simbólico (`escape`)
- **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L80-L91).
- **Problema:**
  `hl3` crea `ln -s "$HOME" "$HOME/.local/share/escape"` y `escape-dummy` para probar que una raíz symlink no expone el `$HOME`, y luego afirma `run ! grep -qF "escape" <<<"$s"`. Sin embargo:
  - `escape-dummy` no tiene `+x`, no está en un directorio de `PATH` y nunca se pasa como argumento a `_home_lista_blanca`.
  - Todos los comandos pasados (`herr nherr sherr rherr malo bueno vuelta no-existe env`) se resuelven en entradas anteriores de `PATH` (`$HOME/.local/bin`, `.../v9/bin`, `.../app/bin`, `$HOME/raro`); **ninguno atraviesa `$HOME/.local/share/escape`**.
  - Un constructor que omita `$(readlink -f -- "$raiz") == "$raiz"` en `_raiz_permitida` (dejando expuesta la raíz entera del `$HOME` vía symlink en `.local/share/`) **pasa `hl3` en verde**.
- **Arreglo concreto:**
  Crear un ejecutable cuyo único acceso en `PATH` pase por `escape` —por ejemplo `mkdir -p "$HOME/.nvm/versions/node/v9/sub"; printf '#!/bin/sh\n' > "$HOME/.nvm/versions/node/v9/sub/eherr"; chmod +x "$HOME/.nvm/versions/node/v9/sub/eherr"` (sin añadir `.../v9/sub` a `PATH`), poner `$HOME/.local/share/escape/.nvm/versions/node/v9/sub` en `PATH`, pasar `eherr` a `_home_lista_blanca` y afirmar tanto `run ! grep -qF "escape" <<<"$s"` como `grep -qF "eherr está instalado en" "$BATS_TEST_TMPDIR/err"`.

### 4. `hl2` falla siempre en rojo por bashismos bajo `dash`, y el comando `--rojo` de Tarea 1 contradice el comportamiento real
- **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L74-L79) y [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L139).
- **Problema:**
  1. El falso `node` de `hl2` ejecuta `exec /bin/sh "$@"`, pero el falso `codex` del `setup` ([codex-aislado.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats#L79-L131)) usa bashismos (`args+="${a//$'\n'/ } "` en `:84` y `[[ ... ]]` en `:85` y siguientes). En este host `/bin/sh -> dash`, que falla con `Bad substitution`: **`hl2` quedará en rojo incluso tras completar la Tarea 2**.
  2. Además, `:77` escribe en `$HOME/.local/share/codexapp/bin/codex` sin crear ese directorio (mientras `:75` crea `$V/lib/node_modules/@openai/codex/bin`, que no se usa).
  3. En `:139`, la explicación «la función de lista blanca no existe y el test falla igual» es incorrecta: sobre `ccce550` ni `codex_lectura` ni `hl2` invocan `_home_lista_blanca`. Una vez corregido el bug de `dash`, `hl2` **pasa en verde** en la Tarea 1, lo que hace que el comando `verificar.sh ... 1 --rojo` de `:139` (que exige `grep -q "^not ok 2 hl2:"`) falle con código 1.
- **Arreglo concreto:**
  - En `hl2`: crear `mkdir -p "$HOME/.local/share/codexapp/bin"` y cambiar `$V/bin/node` a `printf '#!/bin/sh\nexec /usr/bin/env bash "$@"\n'` (o escribir un falso `codex` POSIX `sh` sin bashismos).
  - En `:139`: filtrar el `--rojo` a `bats --filter "^(hl1|hl3):"` y comprobar `^not ok 1 hl1:` y `^not ok 2 hl3:` (verificando `hl2` en verde en Tarea 2, o aparte sin `--rojo`).

### 5. `gl2` falla siempre en verde por mala precedencia de `run ! ... | grep -q .`
- **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L124).
- **Problema:**
  En `run ! find "$HOME/.gemini" -name '.vuelta.*' -print -quit | grep -q .`, Bash enlaza `|` fuera de `run`, ejecutando `(run ! find ...) | grep -q .`. Como `run` captura toda la salida estándar en `$output` y no escribe nada a stdout, `grep -q .` recibe entrada vacía y **sale 1 siempre**, haciendo que `gl2` falle en rojo aunque no queden temporales `.vuelta.*`.
- **Arreglo concreto:**
  Reemplazar `:124` por `restos="$(find "$HOME/.gemini" -name '.vuelta.*' -print -quit)"; [ -z "$restos" ]` (o `run ! bash -c 'find "$1" -name ".vuelta.*" -print -quit | grep -q .' _ "$HOME/.gemini"`).

### 6. `gl5` tiene el Caso 4 ineficaz (symlink roto), el Caso 5 roto por el symlink previo y no cubre `antigravity-cli/antigravity-oauth-token` ni `google_accounts.json`
- **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L117-L124) y [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L130-L136).
- **Problema:**
  1. **Caso 4 (`:135`):** `ln -s "$HOME/.ssh/x" "$priv/oauth_creds.json"` apunta a una ruta inexistente (`gemini-aislado.bats` nunca crea `$HOME/.ssh/x`). Con un enlace roto, `[[ -f ... ]]` ya es falso aunque el constructor olvide `! -L`.
  2. **Caso 5 (`:136`):** escribe `printf '{"t":"N3"}' > "$priv/oauth_creds.json"` **sin hacer `rm -f "$priv/oauth_creds.json"` antes**. Al seguir siendo un enlace a `$HOME/.ssh/x` y no existir `$HOME/.ssh`, la redirección falla con `No such file or directory` (y si existiera, seguiría siendo un symlink y no probaría `stat -c %h`).
  3. **Caso 3 (`:134`):** afirma sobre `$output` sin especificar `run _gemini_tokens_devolver "$priv"` (sin `run`, `$output` conserva el del Caso 2).
  4. **Cobertura incompleta de los 3 tokens:** ni `gl2` ni `gl5` prueban `antigravity-cli/antigravity-oauth-token` (subdirectorio con `mktemp` en `$HOME/.gemini/antigravity-cli/.vuelta.XXXXXX`, posible token no-JSON y ataque de symlink en `$priv/antigravity-cli`) ni `google_accounts.json`. Un constructor que solo devuelva `oauth_creds.json` pasa todos los tests.
- **Arreglo concreto:**
  - En Caso 4: crear primero un JSON válido real (`printf '{"robado":1}' > "$HOME/otro.json"`) y apuntar el enlace allí; ejecutar con `run _gemini_tokens_devolver "$priv"`.
  - En Caso 5: anteponer `rm -f "$priv/oauth_creds.json"` antes de crear el archivo regular y el enlace duro `ln`; ejecutar con `run _gemini_tokens_devolver "$priv"`.
  - Ejecutar el Caso 3 con `run _gemini_tokens_devolver "$priv"` y crear `priv` bajo `$BATS_TEST_TMPDIR` (para que no queden temporales en `/tmp`).
  - Añadir casos en `gl2` y `gl5` para `antigravity-cli/antigravity-oauth-token` (renovación en subdirectorio y rechazo si `$priv/antigravity-cli` es enlace) y `google_accounts.json`.

### 7. Huecos de contrato en `_gemini_privado` y `_gemini_tokens_devolver` que pueden romper `respaldo.bats` y dejan sin listar los 3 tokens en Diseño
- **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L39-L47), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L148) vs. [respaldo.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/respaldo.bats#L76), [respaldo.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/respaldo.bats#L688-L704) y [respaldo.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/respaldo.bats#L953-L989).
- **Problema:**
  1. La sección **Diseño** habla dos veces de «los tres archivos de token» (`:39`, `:41`) sin listar cuáles 3 de los 7 archivos son (solo se nombran en la nota de respaldo manual de Tarea 3, `:154`). Además, [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh) se carga **antes** que [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh) (y sin él en los tests), por lo que no puede referenciar `CRITICO_GEMINI_ARCHIVOS`.
  2. En los 9 tests de Gemini de `respaldo.bats` (exigidos en verde en la Tarea 2, `:148`), `$HOME/.gemini` se crea **vacío y sin subdirectorio `antigravity-cli/`**. La frase de `:39` «con `$HOME/.gemini` y `$HOME/.gemini/antigravity-cli` directorios no enlace (si alguno es enlace: `return 1`)» permite al constructor exigir que `antigravity-cli/` exista o que se copie al menos un archivo (como [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L616)), rompiendo todos esos tests.
  3. En `_gemini_tokens_devolver` (`:41-47`), no se define el comportamiento cuando `$priv/.orig/$f` no existe (token ausente antes de la corrida) ni cuando el token no cambió (`cmp -s` = 0): si se evalúa `cmp -s "$HOME/.gemini/$f" "$priv/.orig/$f"` sin comprobar antes que `$priv/.orig/$f` existe, `cmp` devuelve 2 y se dispara un aviso espurio (`cambió fuera del sandbox`), o se avisa en cada corrida normal donde `agy` no rotó tokens.
- **Arreglo concreto:**
  - Listar explícitamente en Diseño los 3 archivos de token (`oauth_creds.json`, `google_accounts.json`, `antigravity-cli/antigravity-oauth-token`) y definir la lista propia en `proveedores.sh`.
  - Especificar en `_gemini_privado`: `$HOME/.gemini` debe ser directorio no enlace; `$HOME/.gemini/antigravity-cli` es opcional (si `-e` o `-L`, exigir `-d` y `! -L`, si no `return 1`; si no existe, omitir `antigravity-cli/*`); copiar 0 archivos sigue devolviendo `0`.
  - Especificar en `_gemini_tokens_devolver`: si `! [[ -f "$priv/.orig/$f" && ! -L "$priv/.orig/$f" ]]`, omitir en silencio (`continue`); si `cmp -s -- "$priv/$f" "$priv/.orig/$f"`, no cambió y omitir en silencio (`continue`).

### 8. Validaciones faltantes en `_home_lista_blanca` (`real` vacío por TOCTOU, `<nombre>` en `.local/bin/` y `HOME` relativo)
- **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L27-L35).
- **Problema:**
  1. Si `readlink -f -- "$r"` devuelve vacío (desaparición entre `command -v` y `readlink -f`), `real` no empieza por `$home_real/` y pasa como «fuera del HOME», haciendo que el caso (b) agregue `--ro-bind "" "$logica"` y rompa `bwrap`.
  2. En `:29`, `_raiz_permitida` valida `^[A-Za-z0-9._-]+$` para `<v>` y `<x>`, pero para `$home_real/.local/bin/<nombre>` no impide `/` en `<nombre>` (a diferencia del caso (b) en `:34` que sí exige estar directamente en `.local/bin/`).
  3. En `:27`, un `HOME` relativo (p. ej. `HOME=.`) produce `home_real="$PWD"` con `realpath -m`, montando `--tmpfs` sobre el directorio actual sin devolver error.
- **Arreglo concreto:**
  - Exigir `[[ "${HOME:-}" == /* ]]` antes de `realpath -m`.
  - Exigir en `:29` que `<nombre>` no contenga `/` ni sea `.`/`..`.
  - Tras `:32`, exigir `[[ -n "$real" && -f "$real" ]] || continue`.

---

## Objeciones de FORMA

1. **Rangos `archivo:línea` ligeramente desfasados:**
   - [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L11): `gemini_lectura (:451-480)` termina en [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L451-L479) (`:480` está en blanco), y los tmpfs citados como `:456-458` cierran el bucle en `:459`.
   - [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L52): cita `codex_lectura (:317-322)` para el `git-common-dir`, pero `:317` es `$STATE` y el bloque de `git-common-dir` está en [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L320-L323) (`:318-323` con comentario).
2. **Ubicación de `.orig` fuera del directorio montado en `--bind`:**
   - En [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L39) y [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L52), usar `$priv/gemini` (montado en `$HOME/.gemini`) y `$priv/orig` (nunca montado en el sandbox) evita depender de `--tmpfs "$HOME/.gemini/.orig"` sobre el bind escribible y evita dejar un directorio `.orig` vacío visible dentro de `~/.gemini`.
3. **Montaje condicional de `$STATE` en `gemini_lectura`:**
   - En [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L52), usar `if [[ -d "$STATE" ]]; then prefijo+=(--ro-bind "$STATE" "$STATE"); fi` como en [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L317) (actualmente es incondicional).

CRITICA: OBJECIONES
--- rc=0
