cuenta=agy (sesión de César, agy directo) modelo=gemini-4-neon-high casa=Google/Gemini
fecha: 2026-12-07T05:19:37-03:00 plan sha256=a16488113ff13fcb HEAD=ccce550
---
Todas las referencias `archivo:línea` del plan ([plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md)) coinciden con `HEAD` (`ccce550`) en [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh), [criticos.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/criticos.sh), [codex-aislado.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats), [respaldo.bats](file:///home/cesar/ai-worktrees/config-claude-revisores-home/tests/respaldo.bats) y [SKILL.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/SKILL.md).

Sin embargo, hay tres problemas de **FONDO** (dos de seguridad/aislamiento y uno en un test de aceptación que no prueba lo que dice y rompe el rojo de la Tarea 1):

### FONDO

1. **Test `gl1b` no verifica que `$priv/orig` quede oculto y su rojo de Tarea 1 depende de que falle `teardown` dejando basura en `~/.cache`** — [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L130), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L162), [proveedores.sh](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L436)
   - **Problema A (falso positivo en Tarea 2):** `gl1b` exporta `TMPDIR="$BASE/tmp"` y pone en `$BASE/bin/agy` la lectura `cat "$TMPDIR"/gemini-estado.*/orig/oauth_creds.json 2>/dev/null`. Pero `_entorno_agy` (`proveedores.sh:436`) ejecuta `agy` con `env -i ... TMPDIR=/tmp`. Dentro del sandbox `"$TMPDIR"` siempre es `/tmp` (el `--tmpfs /tmp`), nunca `$BASE/tmp`: incluso si `gemini_lectura` omitiera `--tmpfs "$priv"` y dejara `$BASE/tmp/gemini-estado.*/orig/oauth_creds.json` legible, `gl1b` pasaría igual.
   - **Problema B (rojo inválido en Tarea 1):** En `HEAD`, `gemini_lectura` no crea `gemini-estado.*` y monta `$HOME/.gemini` con `--bind` (escribible). Las tres aserciones de `gl1b` (`status -eq 0`, `ORIG:` sin `{"t":`, `restos` vacío) **pasan** en `HEAD`. Lo único que puede poner `gl1b` en rojo es que `chmod 500 "$HOME/.gemini/antigravity-cli" "$HOME/.gemini"` mute el `$HOME/.gemini` real del test y haga fallar `teardown` (`rm -rf -- "$BASE"` → `Permiso denegado`), dejando `$BASE` huérfano en `$REAL_HOME/.cache/`; y si `teardown` corrige permisos antes de borrar, `gl1b` pasa en verde en Tarea 1 rompiendo la verificación `--rojo` de `plan.md:162`.
   - **Arreglo concreto:**
     - Interpolar la ruta literal del host `"$BASE/tmp"` en el script falso `$BASE/bin/agy` (sin usar `$TMPDIR` en tiempo de ejecución).
     - Añadir un control positivo en `$BASE/tmp/centinela` que el `agy` falso imprima (`CENTINELA: si`), probando que `$BASE/tmp` sí se ve dentro del sandbox mientras `gemini-estado.*/orig/` no.
     - Hacer que el `agy` falso ejecute `chmod 500 "$HOME/.gemini/antigravity-cli"; chmod 000 "$HOME/.gemini"` (ver objeción 2) y asertar en `gl1b` que `[ -w "$HOME/.gemini" ]` (el `~/.gemini` del host sigue intacto y escribible; esto garantiza además un rojo legítimo en Tarea 1).
     - En `teardown` de `gemini-aislado.bats`, restaurar permisos antes de borrar `$BASE`: `find "$BASE" -type d ! -perm -u=rwx -exec chmod u+rwx -- {} \; 2>/dev/null || true; rm -rf -- "$BASE"`.

2. **El `trap EXIT` con `find -depth ... {} +` falla ante `chmod 000 "$HOME/.gemini"` y deja copias de tokens abandonadas en disco** — [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L59)
   - **Problema:** La orden `find "${priv:?}" -depth -type d ! -perm -u=rwx -exec chmod u+rwx -- {} +` intenta descender a los subdirectorios **antes** de arreglar los permisos del padre (por `-depth`). Verificado en este host: si `agy` ejecuta `chmod 500 "$HOME/.gemini/antigravity-cli"; chmod 000 "$HOME/.gemini"`, `find` recibe `Permiso denegado` al intentar entrar en `$priv/gemini`, deja `antigravity-cli` en modo `500`, y `rm -rf -- "${priv:?}"` falla (`Permiso denegado` sobre `antigravity-cli/antigravity-oauth-token`), dejando el token copiado en disco.
   - **Arreglo concreto:** Quitar `-depth` y usar `\;` para corregir cada directorio de arriba hacia abajo antes de que `find` descienda a sus hijos (`-type d` sigue sin seguir enlaces simbólicos):
     `trap 'find "${priv:?}" -type d ! -perm -u=rwx -exec chmod u+rwx -- {} \; 2>/dev/null || true; rm -rf -- "${priv:?}"' EXIT`.

3. **`--tmpfs "$priv_crudo"` rompe `bwrap` cuando `TMPDIR` pasa por un enlace simbólico y no evita la fuga de `$priv/orig` cuando `$REPO` es un enlace simbólico bajo `$HOME`** — [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L41), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L60)
   - **Problema A (fallo de arranque en `bwrap 0.11.1`):** Verificado en este host: cuando `TMPDIR` atraviesa cualquier enlace simbólico fuera de `$HOME` (p. ej. `TMPDIR=/var/tmp/link` → `/var/tmp/real`), `priv_crudo != priv` y pasar `--tmpfs "$priv_crudo"` hace abortar a `bwrap` con `bwrap: Can't mkdir <priv_crudo>: No such file or directory`.
   - **Problema B (exposición de `$priv/orig`):** Si `$REPO` es un enlace simbólico bajo `$HOME` (`$HOME/link-repo` → `$HOME/real-repo`) y `TMPDIR="$HOME/real-repo/sub"`, entonces `priv_crudo == priv == "$HOME/real-repo/sub/gemini-estado.XXXXXX"`. El plan solo agrega `--tmpfs "$priv"` (en `real-repo`), pero dentro del sandbox `--ro-bind "$REPO" "$REPO"` monta el repo como directorio real en `$HOME/link-repo`, dejando `$HOME/link-repo/sub/gemini-estado.XXXXXX/orig/oauth_creds.json` **legible** para `agy`.
   - **Arreglo concreto:**
     - Resolver `tmp_base="$(realpath -e -- "${TMPDIR:-/tmp}")"` **antes** de `mktemp -d` para trabajar siempre con `$priv` canónico, y **eliminar** `--tmpfs "$priv_crudo"`.
     - Para cada montaje de solo lectura `m` en `("$REPO" "$STATE" "$comun")` (si es directorio), calcular `m_real="$(realpath -e -- "$m" 2>/dev/null || true)"`; si `"$priv"` está bajo `"$m_real/"` (o coincide), ocultar también el alias montado con `--tmpfs "${m}${priv#"$m_real"}"` (o bien caer a `/tmp` cuando `tmp_base` caiga bajo `m_real`, ya que `/tmp` siempre va en tmpfs). Cubrir un `TMPDIR` vía enlace simbólico en `gemini-aislado.bats`.

---

### FORMA

1. **Deduplicación de `_home_lista_blanca` por par `(origen, destino)`** — [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L35)
   - Si un enlace en `~/.local/bin/agy` apunta a un archivo regular `~/.local/bin/agy-bin`, `Rr` genera `--ro-bind .../agy-bin .../agy-bin` y el caso (b) genera `--ro-bind .../agy-bin .../agy` (mismo origen, distinto destino). Especificar explícitamente que la deduplicación compara el par `(origen, destino)` del `--ro-bind`, no solo el origen.

2. **Legibilidad `-r` en `_gemini_tokens_devolver` antes de `cmp -s`** — [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L47-L50)
   - Si `agy` deja `antigravity-cli/antigravity-oauth-token` en modo `000`, pasa el Paso 2 (`-f && ! -L`), `cmp -s` devuelve `2` (error, no cambio), pasa el Paso 4 y falla recién en `install -m 600` (sin el aviso del Paso 2). Añadir `-r "$n"` en el Paso 2 y `-r "$r"` en el Paso 5.

3. **Orden de `umask 077` y guardas tempranas en `gemini_lectura`** — [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L58-L59)
   - Fijar `umask 077` al inicio del subshell y ejecutar `command -v "$ARQ_BWRAP"`, `[[ -d "$HOME/.gemini" && ! -L "$HOME/.gemini" ]]` y `_home_lista_blanca agy` **antes** de `mkdir -p "$ARQ_GLOBAL"` y `flock`, para que el archivo de candado nazca 0600 y un fallo de prerequisito o `HOME` inválido no cree `$ARQ_GLOBAL` ni espere el candado.

4. **Erratas menores en descripción de tests `gl5` (caso 8) y `gl6` (`b` y `a2`)** — [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L154), [plan.md](file:///home/cesar/ai-worktrees/config-claude-revisores-home/.superpowers/minimax/revisores-home-lista-blanca/plan.md#L156)
   - En `gl5` caso 8 y 8b: fijar `SCRIPT_DIR="$1";` dentro del `bash -c` antes de `source "$1/proveedores.sh"` (por [proveedores.sh:26](file:///home/cesar/ai-worktrees/config-claude-revisores-home/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh#L26)).
   - En `gl6`: en `(b)` escribir `run _gemini_privado "$priv"` (falta el argumento `"$priv"`); en `(a2)` crear explícitamente `"$HOME/.gemini/oauth_creds.json"` porque `(a)` vació `$HOME/.gemini`.

CRITICA: OBJECIONES
--- rc=0
