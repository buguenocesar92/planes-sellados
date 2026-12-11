cuenta=agy (sesión de César, agy directo) modelo=gemini-4-neon-high casa=Google/Gemini
fecha: 2026-12-06T19:51:49-03:00 plan sha256=daa606e9cf7f075e HEAD=a37730b
---
### OBJECIONES DE FONDO

1. **Bypass de lista blanca por dereferenciación de symlink en `~/.local/bin/` (seguridad / symlinks)**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L22-L27)
   - **Problema:** `_home_lista_blanca` evalúa `r` y `readlink -f -- "$r"` de forma independiente y agrega `--ro-bind <raíz> <raíz>` por cada uno que encaje. Si `$HOME/.local/bin/<cmd>` es un enlace simbólico a una ruta prohibida bajo `$HOME` (p. ej. `$HOME/.ssh/id_rsa`, `$HOME/raro/secreto` o incluso un directorio como `$HOME/.config`), la pasada sobre `r` casa con `$HOME/.local/bin/` y agrega `--ro-bind "$r" "$r"`. En `bwrap`, `--ro-bind` sobre un enlace simbólico dereferencia el destino en el host y monta el archivo/directorio prohibido dentro del sandbox, aunque la segunda pasada (`readlink -f`) imprima el aviso de que no se expone.
   - **Arreglo concreto:** Resolver primero `real="$(readlink -f -- "$r" 2>/dev/null || true)"` y validar `real` antes de exponer `r`. Si `real` cae bajo `$home_real/` y fuera de las raíces permitidas, rechazar ambos (`r` y `real`) y avisar por stderr sin agregar ningún `--ro-bind`. Para `$HOME/.local/bin/`, exigir además que `real` sea un archivo regular (`[[ -f "$real" && ! -d "$real" ]]`) y montar `--ro-bind "$real" "$r"` (nunca un symlink a directorio ni a destino fuera de lista blanca).

2. **Path traversal y segmentos `.`/`..` en `_home_lista_blanca` (seguridad / rutas del HOME expuestas)**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L22-L26)
   - **Problema:** `command -v` conserva los segmentos `..` presentes en `PATH` (p. ej. `$HOME/.local/share/..` o `$HOME/.local/bin/../.ssh`). Comparar `r` por prefijo sin normalizar `r` (`realpath -m -s`) y sin validar que `<v>` y `<x>` no sean `.` ni `..` permite que `$HOME/.local/share/../state/x` calcule raíz `$HOME/.local/share/..` (= `$HOME/.local`, exponiendo `~/.local/state` entero y `~/.local/share/keyrings`), o que `$HOME/.local/bin/../.ssh/k` encaje en `.local/bin/`. Además no se valida `HOME` vacío ni `/`.
   - **Arreglo concreto:** Calcular `home_real="$(realpath -m -- "$HOME" 2>/dev/null || true)"`, fallar cerrado si está vacío o es `/`, normalizar la ruta lógica de `r` con `realpath -m -s -- "$r"`, y rechazar `<v>` o `<x>` vacíos, `.` o `..` (o con `/`).

3. **`gemini_lectura` conserva `--bind "$HOME/.gemini" "$HOME/.gemini"` en lectura-escritura directa sobre el HOME real (seguridad / bind escribible + fuga de datos del HOME)**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L29-L31), [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L461)
   - **Problema:** Montar el `~/.gemini` real con `--bind` (lectura-escritura) deja dos huecos ya documentados en este mismo repositorio ([criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L423-L425) y [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L259-L263)):
     1. **Escritura persistente fuera del sandbox:** el revisor Gemini puede modificar `~/.gemini/settings.json`, `~/.gemini/antigravity-cli/settings.json`, MCP servers, hooks o `~/.gemini/skills/*` en el host y ejecutar código arbitrario fuera del sandbox en la siguiente corrida normal de `agy`.
     2. **Lectura del HOME fuera de la credencial:** expone todo `~/.gemini`, incluidos `antigravity-cli/brain/` (transcripciones y artefactos de otras conversaciones/repos) y `skills/`.
     Además, la línea 31 contradice el código al hacer que `SKILL.md` y el comentario de `gemini_lectura` digan que solo se expone «su credencial», y el riesgo ni siquiera figura en `## Fuera de alcance`.
   - **Arreglo concreto:** Aislar `~/.gemini` con un directorio temporal privado (copiando únicamente la lista blanca de archivos de credencial/settings como [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L47-L55) y devolviendo solo el archivo de token renovado tras validarlo con `_archivo_propio` y JSON válido, igual que `codex_lectura` hace con `auth.json`). Si el retorno del token (`agy-token-vuelta`, [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L37)) se difiere a otro slug, explicitarlo en `## Fuera de alcance` y corregir el texto de línea 31 para no afirmar que solo se expone la credencial.

4. **`gemini_lectura` omite `--unshare-pid` (seguridad / procesos ajenos)**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L29), [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L459)
   - **Problema:** A diferencia de `codex_lectura` ([proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L302)) y `_critico_gemini_args` ([criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L395-L396)), `gemini_lectura` no pasa `--unshare-pid`. Con `/proc` compartido, `agy` ve los procesos del host del usuario `cesar` (líneas de comando y procesos de otras sesiones).
   - **Arreglo concreto:** Agregar `--unshare-pid` al `prefijo` de `gemini_lectura` en línea 29 y comprobar en `gemini-aislado.bats` que `/proc` dentro del sandbox no lista procesos ajenos del host.

5. **`/run` montado con `--ro-bind` expone sockets privilegiados (incluido `/run/docker.sock`) en ambos revisores (seguridad)**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L28-L29), [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L210-L222)
   - **Problema:** `_raiz_por_partes --ro-bind` monta `/run` entero. En Linux, `--ro-bind` no bloquea `connect()` sobre Unix domain sockets; como el usuario `cesar` pertenece al grupo `docker` (y tiene sockets de `ssh-agent`, `gnupg` y bus en `/run/user/1000`, ya documentado en [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L397-L398)), cualquiera de los dos revisores puede conectar a `/run/docker.sock` y escapar del aislamiento del `$HOME`. Ni se cubre ni se declara en `## Fuera de alcance`.
   - **Arreglo concreto:** Añadir `--tmpfs /run` seguido de `--ro-bind` únicamente del archivo resuelto de `/etc/resolv.conf` (mismo patrón de [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh#L417-L420)) en `codex_lectura` y `gemini_lectura`, o bien declarar explícitamente `/run` en `## Fuera de alcance` y ajustar la promesa de `SKILL.md`.

6. **`gemini_lectura` no monta `git-common-dir`: contradice la línea 31 y rompe `git` en worktrees**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L29), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L31), [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L448-L474)
   - **Problema:** La línea 31 especifica que el comentario de `gemini_lectura` y `SKILL.md` documentan que se expone el `git-common-dir`, pero la línea 29 nunca lo agrega al `prefijo` de `gemini_lectura` (y el código actual tampoco lo tiene). Al tapar `$HOME` con `--tmpfs "$HOME"`, cualquier worktree cuyo repo principal esté bajo `$HOME` (como este mismo worktree, cuyo `git-common-dir` es `/home/cesar/.config-claude/.git`, o los worktrees de `~/Dev`) queda con `git` roto dentro de `gemini_lectura`.
   - **Arreglo concreto:** Incorporar en `gemini_lectura` (línea 29) el mismo bloque de `git-common-dir` en `--ro-bind` que ya existe en [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L317-L320) y añadir un test de worktree en `gemini-aislado.bats` (análogo al de [codex-aislado.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats#L252-L261)).

7. **Test `hl2` no prueba lo que dice (pasa en verde aunque `_home_lista_blanca` falle completamente)**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L40)
   - **Problema:** `hl2` copia `"$BIN/codex"` a `"$V/bin/codex"` y prepone `$V/bin` a `PATH`, pero **no borra `"$BIN/codex"`** (a diferencia de `gl2`, que sí borra `$BASE/bin/agy`). Si `_home_lista_blanca` no expone `$V`, dentro del sandbox `$V/bin/codex` no existe y la resolución de `PATH` cae en `"$BIN/codex"` (fuera de `$HOME`, visible por `--ro-bind /home`), devolviendo `respuesta-ok` y pasando el test en falso.
   - **Arreglo concreto:** Añadir `rm "$BIN/codex"` en `hl2` (igual que `gl2` en línea 52). Además, estructurar `$V/bin/codex` como symlink a `$V/lib/node_modules/@openai/codex/bin/codex.js` (o invocar un `node` dentro de `$V/bin`) para verificar el caso real de nvm descrito en el Diagnóstico.

8. **Test `gl1` incluye una aserción muerta (`SECRETO-HIST`) que el falso nunca lee**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L49-L51)
   - **Problema:** En línea 49, el `agy` falso solo imprime `LEEME`, `GEM`, `NUEVO`, `CODEX` y `S2`; nunca intenta leer `$HOME/.bash_history`. En línea 51, `gl1` crea `$HOME/.bash_history` con `SECRETO-HIST` y afirma que `$output` no lo contiene, aserción que siempre pasa de forma vacua.
   - **Arreglo concreto:** Agregar la lectura condicional de `$HOME/.bash_history` (`HIST: $(cat "$HOME/.bash_history")`) en el `agy` falso del `setup` de `gemini-aislado.bats`.

9. **Huecos de verificación en `hl3` que dejan al constructor cumplir la letra sin cumplir la intención (incluido `--bind` escribible y `set -e`)**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L22-L27), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L41-L47)
   - **Problema:**
     1. `hl3` nunca verifica que `EXPONER` use `--ro-bind` (y no `--bind`): un constructor que emita `--bind` pasa todas las aserciones de `hl3` y deja los binarios/directorios del `$HOME` escribibles.
     2. La rama `$HOME/.local/share/<x>/` (línea 25) no tiene ningún test en toda la suite.
     3. No se prueba un symlink en `$HOME/.local/bin/` apuntando a `$HOME/raro/rherr` (cubriendo la objeción #1).
     4. Línea 22 especifica `r="$(command -v -- "$c")"` sin `|| true` ni `return 0` final en `_home_lista_blanca`. Bajo `set -eo pipefail` (usado por la propia Tarea 3 en línea 75 y por [respaldo.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/respaldo.bats#L834-L847)), si un comando (p. ej. `node`) no está en `PATH` o el último condicional falla, `_home_lista_blanca` aborta con código 1.
   - **Arreglo concreto:** Especificar `|| true` en `command -v` / `readlink -f` y `return 0` final en `_home_lista_blanca`; ampliar `hl3` para comprobar `--ro-bind` (y ausencia de `--bind`), un binario en `$HOME/.local/share/app/bin/sherr`, un symlink `$HOME/.local/bin/malo -> $HOME/raro/rherr` rechazado, y una llamada con un comando inexistente bajo `set -euo pipefail`.

---

### OBJECIONES DE FORMA

1. **Referencias `archivo:línea` que no coinciden con [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh)**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L11), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L28), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L31)
   - **Desajustes encontrados:**
     - Línea 11: `codex_lectura` es `:266-374` (no `:266-370`); `gemini_lectura` es `:448-474` (no `:448-475`); `_raiz_por_partes` es `:207-223` (no `:207-222`); `_mascaras_secretos` es `:144-201` (no `:144-200`); los tmpfs de `codex_lectura` están en `:304-309` (no `:292-297`, que copian `auth.json` a `home_codex`), y los de `gemini_lectura` están en `:452-456` y `:460` (no `:452-454`).
     - Línea 28: `prefijo=("$ARQ_BWRAP" "${RAIZ[@]}" --dev /dev --proc /proc --tmpfs /tmp --unshare-pid)` está en `:302` (no `:290`, que es `return 1`).
     - Línea 31: el texto `«EL RESTO de la raíz sigue legible…»` del comentario de `codex_lectura` está en `:256-258` (no `:244-246`, que trata de `-s danger-full-access` y AppArmor).
   - **Arreglo concreto:** Actualizar cada número de línea citado para que coincida exactamente con HEAD (`a37730b`).

2. **Párrafo adicional desactualizado en `SKILL.md`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L31), [SKILL.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/SKILL.md#L32)
   - **Problema:** La línea 31 indica cambiar solo el párrafo **Secretos** ([SKILL.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/SKILL.md#L45)), dejando sin actualizar la descripción del aislamiento de Gemini en [SKILL.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/SKILL.md#L32) (`--ro-bind / /`, sin mención al `$HOME` en tmpfs).
   - **Arreglo concreto:** Incluir la actualización de `SKILL.md:32` en el diseño y en la Tarea 2.

3. **Comando de verificación de `gemini_lectura` en Tarea 3 escrito con puntos suspensivos**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L76)
   - **Problema:** `Lo mismo con gemini_lectura gemini-4-neon-low "…" "…"` no entrega el comando literal para `verificar.sh` (además `comprobar-entrega.sh` empareja reintentos por `cmd` exacto si se repite tras un 429).
   - **Arreglo concreto:** Escribir el comando `bash $S/verificar.sh revisores-home-lista-blanca 3 '...'` completo para `gemini_lectura` con el prompt literal.

4. **Dos de las tres sondas de `hl1` ya están en la lista negra existente y `gl2` no valida aislamiento de archivos hermanos en `~/.local/bin`**
   - **Ubicación:** [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L39), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L52), [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L157), [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L167)
   - **Problema:** En `hl1`, `$HOME/.bash_history` y `$HOME/.gemini-student2` ya son tapados por `_mascaras_secretos` antes de Tarea 2 (solo `$HOME/.config/nuevo/k` prueba la lista blanca). En `gl2`, no se crea un archivo hermano en `$HOME/.local/bin/` para verificar con `bwrap` real que solo se expuso el archivo `agy` y no el directorio entero.
   - **Arreglo concreto:** Añadir al menos un archivo suelto en la raíz de `$HOME` fuera de `_mascaras_secretos` (p. ej. `$HOME/.secreto-cualquiera`) en `hl1`/`gl1`, y crear `$HOME/.local/bin/secreto-hermano` en `gl2` verificando que `agy` no puede leerlo.

CRITICA: OBJECIONES
--- rc=0
