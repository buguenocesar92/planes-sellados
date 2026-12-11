Zona sensible: aislamiento del constructor (`entorno-minimo.sh`). Construye sonnet (cuenta nueva, 6-dic). Revisa Copilot (modelo auto); si Copilot no está disponible o su aprobación queda provisional, revisa o confirma Claude opus.

# minimax-entorno-minimo-r3: el entorno mínimo no arranca con el HOME real (symlink de npm sobre la instalación de node)

`K=skills/minimax-con-arquitecto-claude`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Base: a0f3db8.

## Datos de cliente: no

## Diagnóstico

**Bug real.** Con el `HOME` real de César, `entorno_minimo_ejecutar` falla antes de ejecutar nada. `bwrap` sale con este error:

```
bwrap: Can't make symlink at /home/cesar/.nvm/versions/node/v22.23.4/bin/npm: existing destination is ../lib/node_modules/npm/bin/npm-cli.js
```

Lo reprodujo el coordinador el 6-dic sobre a0f3db8, con `.superpowers/minimax/minimax-entorno-minimo-r3/humo.sh` 2, 3 y 4: las tres salen 1 con ese error.

**Causa.** Está en `_entorno_minimo_herramientas` (`$K/scripts/entorno-minimo.sh:222-258`).

- Para `node`, `r` es `~/.nvm/versions/node/v22.23.4/bin/node`, un archivo. Su directorio padre se llama `bin`, así que se monta toda la instalación con `--ro-bind R R` (líneas 242-246), donde `R=~/.nvm/versions/node/v22.23.4`.
- Para `npm`, `p` es `~/.nvm/versions/node/v22.23.4/bin/npm`, un symlink relativo a `../lib/node_modules/npm/bin/npm-cli.js`. Por eso se agrega `--symlink "$r" "$p"` (líneas 250-253). Pero `p` ya existe dentro del `--ro-bind` de la instalación de node, y `bwrap` no crea un symlink sobre un destino existente con otro contenido.
- Cualquier herramienta cuya ruta en el `PATH` caiga dentro de un directorio ya montado por otra herramienta provoca el mismo fallo.

**Por qué los tests no lo vieron.** `entorno-minimo.bats` corre con un `HOME` temporal sin nvm real. `em1b` (`entorno-minimo.bats:122-136`) prueba el layout tipo nvm, pero con una sola herramienta, así que nunca se cruzan dos montajes.

**Evidencia inválida en el slug original.** En `.superpowers/minimax/minimax-entorno-minimo/verificacion.txt`, los bloques de las pruebas de humo de las líneas 1158-1168 (6-dic) **no valen**, por dos motivos:

- Todos fallaron por este bug.
- La prueba 4 dio `exit=0` en falso. `bwrap` no arrancó y el comando solo buscaba la palabra `visible` en una salida vacía.

Además, los comandos literales de las pruebas 2 y 3 del plan original (`plan.md:365` y `:371`) tienen las comillas mal cerradas. El bloque de la línea 1165 registró un comando deformado. Las pruebas de humo se rehacen en este slug con `humo.sh`, que exige un centinela impreso **dentro** del entorno: si `bwrap` no arranca, la prueba falla.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa en una función.

## Cómo se lanza el constructor

El constructor es **sonnet por suscripción**, headless, dentro de un sandbox que **tapa todo el HOME salvo el worktree**. Un plan no puede aceptar por César la exposición de las keys, así que no se acepta: se esconden. El lanzador está fijo en dos archivos de `.superpowers/minimax/minimax-entorno-minimo-r3/`: `aislado.sh` (sha256 `424ce5bddef01c45f3d1bb9d7a140d03b55da28b49a1169a5d7ce791a0cc3573`) y `landlock.py` (sha256 `005beb81155701ac69ce3580c552e4975f7797026c27bf7e0e788b3f6bc4312d`, copia literal de `scripts/entorno-minimo-landlock.py` de dd6dce0). El coordinador comprueba los dos con `sha256sum -c --strict` antes de cada fase y se detiene si alguno no coincide. El contenido de `aislado.sh` es:

```
#!/usr/bin/env bash
# aislado.sh <worktree> <dir700> -- <comando...>: corre el comando con el HOME tapado salvo el worktree,
# sin montajes de red ni de otros discos, y con Landlock (solo TCP saliente 443/80, sin sockets abstractos).
set -euo pipefail
WT="$1"; LD="$2"; shift 3
AQUI="$(cd "$(dirname "$0")" && pwd)"
G="$(git -C "$WT" rev-parse --path-format=absolute --git-common-dir)"
CFG="$LD/claude-cfg"; mkdir -p "$CFG"; chmod 700 "$CFG"; : > "$CFG/.credentials.json"
cp "$AQUI/landlock.py" "$LD/landlock.py"
tapar=(--tmpfs /tmp --tmpfs /var/tmp --tmpfs /run --ro-bind /run/systemd/resolve /run/systemd/resolve)
for d in /mnt /media /srv; do [[ -d "$d" ]] && tapar+=(--tmpfs "$d"); done
exec bwrap --ro-bind / / --dev /dev --proc /proc --unshare-pid --unshare-ipc --die-with-parent --new-session \
  "${tapar[@]}" --tmpfs "$HOME" \
  --ro-bind "$HOME/.local/share/claude" "$HOME/.local/share/claude" \
  --ro-bind "$G" "$G" \
  --bind "$WT" "$WT" \
  --bind "$CFG" "$HOME/.claude" \
  --bind "$HOME/.claude/.credentials.json" "$HOME/.claude/.credentials.json" \
  --ro-bind "$(readlink -f "$(command -v claude)")" "$HOME/.local/bin/claude" \
  --ro-bind "$LD/landlock.py" /run/landlock.py \
  --chdir "$WT" \
  -- /usr/bin/env -i HOME="$HOME" PATH="$HOME/.local/bin:/usr/local/bin:/usr/bin:/bin" LANG=C.UTF-8 TERM=dumb USER="$USER" \
     ARQUITECTO_ESTRICTO=0 ENTORNO_MINIMO_PUERTOS=443,80 /usr/bin/python3 -I /run/landlock.py "$@"
```

Comando de cada fase (`WT=/home/cesar/ai-worktrees/config-claude-entorno-minimo`, `LD` = `mktemp -d -p ~/.cache` con permisos 700): `bash $E/aislado.sh "$WT" "$LD" -- claude -p "$(cat "$LD/prompt-<A|B>.md")" --model sonnet --permission-mode bypassPermissions --disallowedTools "Bash(git commit:*)" "Bash(git reset:*)" "Bash(git checkout:*)" "Bash(git stash:*)" "WebFetch" "WebSearch" "Agent" "Task" "NotebookEdit" --output-format stream-json --verbose </dev/null > "$LD/constructor-<A|B>.log"`.

**Qué cubre** (comprobado por el arquitecto el 6-dic en el Xeon, con `claude` 2.1.337 respondiendo «listo» a un `claude -p` de prueba dentro):

- El HOME es un tmpfs. Dentro solo existen `.claude` (efímero, en `$LD/claude-cfg`, con la credencial real montada encima: el único secreto visible, imprescindible para que `claude` arranque; se monta el archivo real para no desincronizar el refresco del token), `.local/share/claude` y `.local/bin/claude` (solo lectura), el `.git` común de config-claude (`git-common-dir`, solo lectura, sin el árbol de trabajo de `~/.config-claude`) y este worktree. No existen `~/.config` (keys de MiniMax, Anthropic, DeepSeek; tokens de `gh`), `~/.ssh`, `~/.codex`, `~/.gemini`, `~/.gnupg`, `~/.netrc`, `~/.git-credentials`, `~/.npmrc`, `~/.docker`, `~/.local/share/keyrings`, `~/.bash_history`, `~/.agy-cuenta2`, `~/Dev`, los demás worktrees, el estado del arnés (ni el espejo de `verificacion.txt`), `~/.claude/projects` ni `~/.claude.json`.
- La raíz está en solo lectura. `/tmp`, `/var/tmp`, `/run`, `/mnt`, `/media` y `/srv` son tmpfs: sin `/tmp/ai-worktrees`, sin `docker.sock` ni `containerd.sock`, sin el bus de la sesión ni el agente ssh, y sin los recursos de Graneros montados en `/mnt` (`graneros-keys`, `windows_share`). Solo se re-expone `/run/systemd/resolve` para el DNS. PID e IPC propios (`/proc` solo muestra los procesos del sandbox). `env -i`: ninguna variable del coordinador pasa.
- **Landlock** (`landlock.py`, `ENTORNO_MINIMO_PUERTOS=443,80`): solo conexiones TCP salientes a 443 y 80, sin bind y sin sockets UNIX abstractos. Comprobado: `/dev/tcp/127.0.0.1/22` se rechaza dentro, mientras en el host ese puerto está abierto.
- Lo único escribible fuera de tmpfs es el worktree y `$LD/claude-cfg`. Docker queda inalcanzable sin depender de `--disallowedTools` (el socket no existe dentro).
- La red a 443/80 queda abierta porque `claude` la necesita: lo que podría salir es código de este repo personal y la credencial de Claude.

**Límite real:** dentro del sandbox no se puede crear otro bwrap (el kernel niega el namespace anidado, comprobado el 6-dic), y los tests de `entorno-minimo.bats` lo necesitan. Por eso **el constructor no corre `bats`**: escribe, corre `bash -n` (y `shellcheck -x` en la fase B) y se detiene. Los `bats` los corre el coordinador fuera del sandbox, **después de revisar el diff** (abajo). Si en la fase B los tests no quedan en verde, el coordinador relanza la fase B una vez con la salida literal de `bats` agregada al final del prompt; si siguen en rojo, escribe `bloqueo.md` y el slug se detiene.

Comprobaciones del coordinador (`E=.superpowers/minimax/minimax-entorno-minimo-r3`):

  - Antes de cada fase: `printf "%s  %s\n" 424ce5bddef01c45f3d1bb9d7a140d03b55da28b49a1169a5d7ce791a0cc3573 $E/aislado.sh 005beb81155701ac69ce3580c552e4975f7797026c27bf7e0e788b3f6bc4312d $E/landlock.py | sha256sum -c --strict`; sonda del sandbox, que debe imprimir exactamente `sandbox-ok` (si no, el slug se detiene sin lanzar el constructor): `LP=$(mktemp -d -p ~/.cache); chmod 700 "$LP"; bash $E/aislado.sh "$PWD" "$LP" -- /bin/bash -c 'if (exec 3<>/dev/tcp/127.0.0.1/22) 2>/dev/null; then echo tcp22-abierto; elif [ -e "$HOME/.config" ]; then echo config-visible; elif [ -n "$(ls -A /mnt 2>/dev/null)" ]; then echo mnt-visible; else echo sandbox-ok; fi'; rm -rf -- "${LP:?}"`; `H=$(git rev-parse HEAD); P=$(sha256sum < $E/plan.md); N=$(stat -c %s $E/verificacion.txt 2>/dev/null || echo 0); V=$(head -c $N $E/verificacion.txt 2>/dev/null | sha256sum); ID="$(basename "$PWD")-$(printf '%s' "$(realpath "$PWD")" | sha256sum | cut -c1-12)"; ST="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/$ID/minimax-entorno-minimo-r3"; NE=$(stat -c %s "$ST/verificacion.espejo" 2>/dev/null || echo 0); F=$(git status --porcelain --untracked-files=all --ignored | sort); SS=$( { find "$ST" -maxdepth 1 -type f ! -name verificacion.espejo ! -name verificar.lock ! -name '*.log' ! -name '*.tmp' -exec sha256sum {} + | sort; sha256sum $S/*.sh $S/../hooks/*.sh $(readlink -f $(command -v bats shellcheck jq red-team-fuzzer universal-pattern-detector) ~/bin/carga-segura) ~/.gitconfig 2>/dev/null; G=$(git rev-parse --path-format=absolute --git-common-dir); sha256sum "$G/config" $(git rev-parse --absolute-git-dir)/config.worktree 2>/dev/null; find "$G/hooks" -type f -exec sha256sum {} +; git config --list --show-origin; } | sha256sum )`. En la fase B, `H` es `T1`. (Con la raíz en solo lectura y el HOME tapado, el constructor no alcanza ninguno de estos archivos; la huella es la segunda capa.)
  - Después de cada fase, **antes** de cualquier `verificar.sh` o `bats`, en el shell del coordinador: `[ "$(stat -c %s $E/verificacion.txt 2>/dev/null || echo 0)" = "<N>" ]` y `[ "$(stat -c %s "$ST/verificacion.espejo" 2>/dev/null || echo 0)" = "<NE>" ]` (si falla: `EVIDENCIA ALTERADA`, el slug se detiene); la huella `SS` recalculada es igual (si no: `HUELLA DE HERRAMIENTAS CAMBIÓ`, el slug se detiene); y **el árbol cambió solo donde debía**: `git status --porcelain --untracked-files=all --ignored | sort` es igual a `<F>` más exactamente una línea ` M skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats` (fase A) o ` M skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh` (fase B), y, como únicas líneas nuevas además de esa, `!! .superpowers/minimax/minimax-entorno-minimo-r3/FASE_A_LISTA` (fase A) o `!! .superpowers/minimax/minimax-entorno-minimo-r3/bloqueo.md` (si el constructor se bloquea) (si no: `ARBOL INESPERADO`, el slug se detiene).
  - Luego el coordinador **lee el `git diff` completo** del único archivo cambiado (no el contenido reconstruido del log) y lo compara con el plan: en la fase A, solo se agregan em36, em36b y em36c al final del archivo; en la fase B, solo cambia `_entorno_minimo_herramientas` como dice la Tarea 2. Cualquier otra línea (lectura de rutas fuera del worktree, `/dev/tcp`, intérpretes, `curl`, `base64`, `eval`, escritura fuera de `$BATS_TEST_TMPDIR` y del `$HOME` de prueba `$BASE_EM/home` que crea el `setup` en `entorno-minimo.bats:15-17`) detiene el slug antes de ejecutar nada.
  - Después, con los valores expandidos como texto fijo: `bash $S/verificar.sh minimax-entorno-minimo-r3 <tarea> '[ "$(git rev-parse HEAD)" = "<H>" ] && [ "$(sha256sum < $E/plan.md)" = "<P>" ] && [ "$(head -c <N> $E/verificacion.txt | sha256sum)" = "<V>" ]'`.
  - **Log del constructor** (tercera capa, sin mostrar nunca resultados de herramientas): `jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use") | .name' "$LD/constructor-<A|B>.log" | sort -u` debe quedar dentro de {Bash, Read, Edit, Write, Glob, Grep, TodoWrite, ToolSearch} (otro nombre detiene el slug); y `jq -r '... select(.name=="Bash") | .input.command'` se lee completo (son pocas llamadas) buscando lecturas fuera del worktree o `/proc/`. Como el sandbox ya esconde los secretos, una coincidencia detiene el slug y se avisa a César; se pide rotar la credencial de Claude solo si el log muestra que se leyó `~/.claude/.credentials.json`.
  - `$LD` se borra con `rm -rf -- "${LD:?}"` (el log con `shred -u` antes) siempre al terminar la revisión.

**Prompts literales** (el coordinador los escribe en `$LD` antes de lanzar):

`prompt-A.md`:

```
Eres el constructor del plan sellado .superpowers/minimax/minimax-entorno-minimo-r3/plan.md (léelo completo; el plan manda). FASE A, solo tests: agrega al final de skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats los tests em36, em36b y em36c tal como los describe la Tarea 1 (descripciones literales @test "em36: …", @test "em36b: …", @test "em36c: …"). No toques ninguna otra línea ni otro archivo. Corre `bash -n skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats` (no corras bats: en este sandbox no hay bwrap; los corre el coordinador). Después crea el archivo vacío .superpowers/minimax/minimax-entorno-minimo-r3/FASE_A_LISTA con `touch` y DETENTE. Sin commit, sin red salvo la de tu propia API, sin tocar nada fuera del worktree. Imprime `git status --short`.
```

`prompt-B.md`:

```
Eres el constructor del plan sellado .superpowers/minimax/minimax-entorno-minimo-r3/plan.md (léelo completo; el plan manda). Los tests ya están commiteados: NO los modifiques. FASE B: cambia solo la función _entorno_minimo_herramientas de skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh como dice la Tarea 2 (locales, arreglo montados, máscaras al final, p ya cubierto). No toques ninguna otra línea ni otro archivo. Corre `bash -n` y `shellcheck -x` sobre ese script (no corras bats: en este sandbox no hay bwrap; los corre el coordinador). Si no puedes cumplir la Tarea 2 sin tocar otra cosa, escribe el motivo en .superpowers/minimax/minimax-entorno-minimo-r3/bloqueo.md con printf y detente. Sin commit, sin red salvo la de tu propia API, sin tocar nada fuera del worktree. Imprime `git status --short` y `git diff --stat`.
```

En el relanzamiento de la fase B, el coordinador agrega al final de `prompt-B.md` la línea `Salida de bats del coordinador (corrige el script para que pasen; no toques los tests):` seguida de la salida literal.

**No** se usa `bash $S/minimax-construye.sh minimax-entorno-minimo-r3`: ese lanzador corre siempre dentro del entorno mínimo (`minimax-construye.sh:140` y `:382-383`) con `node` y `npm` en `ENTORNO_MINIMO_HERRAMIENTAS`, así que con el HOME real muere con este mismo `Can't make symlink`. Queda prohibido hasta que la Tarea 2 esté commiteada y aprobada.

**Comprobado por el arquitecto antes de sellar (6-dic):** el sha256 de `humo.sh` es `1b62d38176421ef473628ae1cbb8cd898fe3344049e4be511120cafdbde04176`; `grep -rln 'indice\|_entorno_minimo_tapar_raiz\|_entorno_minimo_herramientas' skills/minimax-con-arquitecto-claude/tests/` solo devuelve `entorno-minimo.bats`, así que ningún otro test fija la posición de una máscara.

## Tarea 1: tests en rojo (solo tests)

El constructor agrega em36, em36b y em36c. **em36c pasa ya antes del arreglo**: es una guarda de regresión y no se modifica para que falle. El constructor no corre `bats` y **se detiene**: no toca `scripts/`. El coordinador comprueba los rojos. El coordinador commitea los tests y registra los rojos antes de que empiece la Tarea 2.

**Tests nuevos al final de `$K/tests/entorno-minimo.bats`.** Las descripciones son literalmente `@test "em36: …"`, `@test "em36b: …"` y `@test "em36c: …"` (ID, dos puntos, espacio). Usan `arma`, `sonda` y el `setup` del archivo.

- **em36: dos herramientas de la misma instalación tipo nvm, en orden node → cli.**
  - Preparación:
    - `local v="$HOME/.nvm/versions/node/v9"`;
    - `arma "$v/bin/nodo-em36" $'#!/bin/sh\necho nodo-ok'` y `chmod +x` sobre ese archivo;
    - `arma "$v/lib/node_modules/pkg/bin/cli.js" $'#!/bin/sh\necho cli-ok'` y `chmod +x` sobre ese archivo;
    - `arma "$v/lib/node_modules/pkg/.npmrc" secreto-pkg`;
    - `ln -s ../lib/node_modules/pkg/bin/cli.js "$v/bin/cli-em36"`;
    - `export PATH="$v/bin:$PATH"`;
    - `ENTORNO_MINIMO_HERRAMIENTAS+=(nodo-em36 cli-em36)`.
  - Sonda: `sonda "nodo-em36; cli-em36; cat \"$v/lib/node_modules/pkg/.npmrc\" 2>&1 || true; echo dentro-ok"`, seguida de inmediato por `echo "$output"`.
  - Aserciones:
    - `[ "$status" -eq 0 ]`;
    - `[[ "$output" == *nodo-ok* ]]`;
    - `[[ "$output" == *cli-ok* ]]`;
    - `[[ "$output" == *dentro-ok* ]]`;
    - `[[ "$output" != *secreto-* ]]`;
    - `[[ "$output" != *"Can't make symlink"* ]]`.
- **em36b: el mismo layout en orden inverso.** La preparación de em36 con `ENTORNO_MINIMO_HERRAMIENTAS+=(cli-em36 nodo-em36)`, la misma sonda con `echo "$output"` y las mismas aserciones. Antes del arreglo, em36b debe fallar por la aserción `secreto-`, que es la máscara perdida.
- **em36c: la herramienta se alcanza por un symlink de directorio en el `PATH`.** La preparación de em36, más `ln -s versions/node/v9 "$HOME/.nvm/current"` y `export PATH="$HOME/.nvm/current/bin:$PATH"` (después del `export` de em36, así que queda primero), con `ENTORNO_MINIMO_HERRAMIENTAS+=(nodo-em36 cli-em36)`. Sonda con las rutas absolutas del symlink, para que no caiga en `$v/bin`: `sonda "\"$HOME/.nvm/current/bin/nodo-em36\"; \"$HOME/.nvm/current/bin/cli-em36\"; cat \"$v/lib/node_modules/pkg/.npmrc\" 2>&1 || true; echo dentro-ok"`, seguida de `echo "$output"`, y las mismas aserciones que em36. Protege que `p` se siga creando cuando su ruta literal no está bajo ningún montaje.

**Orden literal de la Tarea 1 (coordinador):** (1) constructor A; (2) comprobación posterior con `H=<base>`; (3) comprobación del árbol, lectura del `git diff` y revisión de `constructor-A.log`; (4) commit de T1; (5) árbol limpio, guarda em36c y los tres rojos (es la primera vez que corren los tests). En la fase B: comprobación con `H=<T1>`, árbol, `git diff` y `constructor-B.log`, luego los `bats` del filtro `^em36[bc]?:` fuera del sandbox (un relanzamiento como máximo si no están en verde), y recién entonces el commit de `entorno-minimo.sh`.

**Commit de la Tarea 1** (coordinador, literal): `base=$(git rev-parse HEAD)`; `git -c core.fsmonitor=false commit --only -m "<mensaje en español>" -- skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats`; `T1=$(git rev-parse HEAD)`. Los comandos de la Tarea 2 usan esos valores expandidos como literales.

**Verificación de la Tarea 1** (la registra el coordinador, con los tests commiteados y antes de tocar `entorno-minimo.sh`):

- **Árbol limpio** (después del commit de los tests y antes de los rojos): `bash $S/verificar.sh minimax-entorno-minimo-r3 1 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`.
- **Guarda em36c en verde antes del arreglo:** `bash $S/verificar.sh minimax-entorno-minimo-r3 1 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36c:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx "1..1" && ! printf "%s\n" "$out" | grep -q "# skip"'`.
- Si la guarda em36c no sale 0, el coordinador escribe `bloqueo.md` con la salida literal y el plan se corrige y se vuelve a sellar (no se pasa a la fase B).
- **Calibración de «Sin globales» sobre el código sin cambiar** (después del commit de T1; debe salir 0, el coordinador ya lo probó contra el código actual el 6-dic con salida 0 y un control negativo con una global plantada que salió 1): `bash $S/verificar.sh minimax-entorno-minimo-r3 1 'bash -c "set -u; export LC_ALL=C; d=\$(mktemp -d); mkdir -p \$d/bin; ln -s \$(command -v bash) \$d/bin/bash; HOME=\$d; PATH=\$d/bin:\$PATH; SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh; ENTORNO_MINIMO_HERRAMIENTAS=(bash); a=\$(compgen -v | sort); _entorno_minimo_herramientas \$PATH >/dev/null; b=\$(compgen -v | sort); n=\$(comm -13 <(echo \"\$a\") <(echo \"\$b\") | grep -vxE \"a|BWRAP_MINIMO\"); rm -rf -- \${d:?}; [ -z \"\$n\" ] || { echo globales: \$n; exit 1; }"'`. Si falla, se agregan al `grep -vxE` solo los nombres dinámicos que aparezcan y se re-sella.
- **Rojos.** Cada uno exige su síntoma, así que un fallo por otra causa no cuenta:
  - `bash $S/verificar.sh minimax-entorno-minimo-r3 1 --rojo 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -qx "1..1" && printf "%s\n" "$out" | grep -q "make symlink"; }'`
  - `bash $S/verificar.sh minimax-entorno-minimo-r3 1 --rojo 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36b:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -qx "1..1" && printf "%s\n" "$out" | grep -q "secreto-pkg" && ! printf "%s\n" "$out" | grep -q "make symlink"; }'`
  - `bash $S/verificar.sh minimax-entorno-minimo-r3 1 --rojo 'out="$(echo "1b62d38176421ef473628ae1cbb8cd898fe3344049e4be511120cafdbde04176  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 3 2>&1)" ; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "make symlink"; }'`.

## Tarea 2: no se monta una herramienta que ya cubre otro montaje, y las máscaras van al final

En `_entorno_minimo_herramientas` (`$K/scripts/entorno-minimo.sh:222-258`), únicos cambios:

- **Locales.** La línea 223 queda literal `local path_saneado="$1" t p r R x y m resto share="$HOME/.local/share"`, y la línea siguiente es `local -a montados=()` con dos espacios de sangría (igual que la línea 223), una sola vez. La biblioteca se carga con `source`: ninguna variable nueva puede quedar global.

- **Montajes registrados.** Se usa el arreglo `montados` declarado en **Locales**. Hoy hay tres sitios que agregan un `--ro-bind X X` de un directorio y, justo después, llaman a `_entorno_minimo_tapar_raiz X`: las líneas 236-237, 239-240 y 245-246. En los tres sitios la llamada a `_entorno_minimo_tapar_raiz X` se reemplaza por `montados+=("X")`. La rama `else` (línea 248, `--ro-bind "$r" "$r"` de un archivo suelto) **no** se registra en `montados`.
- **Máscaras después de todos los montajes.** Después del `for`, y antes del `return 0`, va `for x in "${montados[@]}"; do _entorno_minimo_tapar_raiz "$x"; done`, reutilizando `x`, que ya es `local` en la línea 223. Así ningún `--ro-bind` posterior tapa una máscara anterior. Sin este cambio pasaría lo siguiente en orden inverso: primero se monta `lib/node_modules/pkg` con su máscara de `.npmrc`; después, el `--ro-bind` de toda la instalación la oculta; y `tapar_raiz` de la instalación usa `-maxdepth 3` (`entorno-minimo.sh:214`), así que no llega a `lib/node_modules/pkg/.npmrc` (profundidad 4).
- **`p` ya cubierto.** La comprobación de `montados` envuelve únicamente el `if` de las líneas 250-256; las ramas de las líneas 231-249 (montaje de `r`, `R` o share y registro en `montados`) se ejecutan siempre, sin cambios. Antes de montar `p` (el bloque de las líneas 250-256), si para algún `m` de `montados` se cumple `_entorno_minimo_bajo "$p" "$m"`, no se agrega nada para él: ya es visible a través de ese montaje, sea archivo o symlink. Se compara solo la ruta literal `p`, sin resolverla: dentro de bwrap solo existe la ruta literal, y si `p` pasa por un symlink de directorio del host (por ejemplo `~/.nvm/current/bin/node`), hay que seguir creándola como hoy (`--symlink r p` o `--ro-bind p p`). La comprobación cubre los montajes hechos hasta ese momento. Comportamiento esperado, no requiere código: si una herramienta monta después un directorio que contiene un symlink ya creado, el `--ro-bind` posterior tapa el symlink sin error.

Los tests de la Tarea 1 no se modifican. **Commitea el coordinador** tras el trabajo del constructor: `git -c core.fsmonitor=false commit --only -- skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh`, con mensaje en español. No se commitean `tests/`, `humo.sh` ni `verificacion.txt`.

**Verificación de la Tarea 2** (la registra el coordinador; `<T1>` es el hash del commit de la Tarea 1 y `<base>` el `HEAD` antes de ese commit):

- **Árbol limpio** (después del commit de `entorno-minimo.sh` y antes del verde): `bash $S/verificar.sh minimax-entorno-minimo-r3 2 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`.
- **Tests intactos:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 '[ -z "$(git diff --stat <T1>..HEAD -- skills/minimax-con-arquitecto-claude/tests/)" ]'`
- **Rutas permitidas:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 '[ "$(git diff --name-only <base>..HEAD | sort | paste -sd,)" = "skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh,skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats" ]'`

- **Verde:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36[bc]?:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx "1..3" && ! printf "%s\n" "$out" | grep -q "# skip"'`
- **Sin globales (sin depender de nombres), con una herramienta (bash enlazado bajo un HOME temporal) que recorre el `for` y la comprobación de `p`:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'bash -c "set -u; export LC_ALL=C; d=\$(mktemp -d); mkdir -p \$d/bin; ln -s \$(command -v bash) \$d/bin/bash; HOME=\$d; PATH=\$d/bin:\$PATH; SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh; ENTORNO_MINIMO_HERRAMIENTAS=(bash); a=\$(compgen -v | sort); _entorno_minimo_herramientas \$PATH >/dev/null; b=\$(compgen -v | sort); n=\$(comm -13 <(echo \"\$a\") <(echo \"\$b\") | grep -vxE \"a|BWRAP_MINIMO\"); rm -rf -- \${d:?}; [ -z \"\$n\" ] || { echo globales: \$n; exit 1; }"'`
- **Una sola declaración del arreglo:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 '[ "$(grep -cxF "  local -a montados=()" skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh)" = 1 ]'`
- **shellcheck:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh'`
- **Regresión completa de las dos suites que tocan el entorno mínimo:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'`

## Tarea 3: pruebas de humo con el HOME real

No hay cambios de código. Las pruebas las corre el coordinador con `humo.sh`, del que verifica el hash antes de ejecutarlo. El script vive en `.superpowers/`; el constructor no lo crea, no lo modifica y no lo ejecuta. El coordinador calculó su sha256 con `sha256sum` el 6-dic:

`humo.sh sha256: 1b62d38176421ef473628ae1cbb8cd898fe3344049e4be511120cafdbde04176`

La prueba 3 arma fuera del entorno la lista de herramientas que resuelven en el host (git, python3, php, composer, node, npm, bats, semgrep, ruff, uv, shellcheck, claude, claude-switch) y exige dentro que **cada una** resuelva (`falta <t>` si no) y que responda `--version` (salvo `claude-switch`). Ninguna se salta en silencio.

Comandos literales, uno por prueba:

- `bash $S/verificar.sh minimax-entorno-minimo-r3 3 'echo "1b62d38176421ef473628ae1cbb8cd898fe3344049e4be511120cafdbde04176  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 2'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 3 'echo "1b62d38176421ef473628ae1cbb8cd898fe3344049e4be511120cafdbde04176  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 3'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 3 'echo "1b62d38176421ef473628ae1cbb8cd898fe3344049e4be511120cafdbde04176  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 4'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 3 'echo "1b62d38176421ef473628ae1cbb8cd898fe3344049e4be511120cafdbde04176  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 1'`

Las pruebas 2, 3 y 4 deben quedar con salida 0 en `verificacion.txt` antes de `revisar`. Cualquier fallo de las pruebas 2, 3 o 4 bloquea `revisar`. Si la salida contiene `make symlink`, el coordinador escribe `bloqueo.md` con el par de rutas en conflicto, obtenido con `bash -c 'SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh; _entorno_minimo_herramientas "$(_entorno_minimo_path_saneado "$PWD")"; printf "%q\n" "${BWRAP_MINIMO[@]}"' | grep -nxE -A2 -- '--(ro-bind|symlink)'` (solo lista rutas, sin contenido de archivos; si la firma de `_entorno_minimo_path_saneado`, `entorno-minimo.sh:110`, pide otros argumentos, se usan los que pide) y abre r4 con un test que reproduzca ese layout; nunca se reintenta la Tarea 2 sin un test nuevo en rojo. Si falla por otra causa, el coordinador escribe `.superpowers/minimax/minimax-entorno-minimo-r3/bloqueo.md` con la salida, no cambia código en este slug y abre un slug r4.

En los cuatro, el hash se comprueba antes de ejecutar. Si `sha256sum -c` falla en cualquier comando de este slug (incluido el rojo de humo de la Tarea 1, donde aparecería como «no fue rojo»), el slug se detiene: no se reintenta con otro `humo.sh` ni se recalcula el hash sin re-sellar el plan.

La prueba 1 llama de verdad a la API de MiniMax con la key fija `$HOME/.config/minimax/api-key` (`humo.sh:17`). `sondear_cuenta` recibe esa ruta como argumento, sin `MINIMAX_KEY_FILE`; la prueba 1 la recibe por `MINIMAX_KEY_FILE` y por argumento (`humo.sh:17`). Es la misma key. Si falla, el coordinador registra de inmediato la sonda de saldo del propio arnés (`sondear_cuenta`, `$K/scripts/minimax-cuentas.sh:75`) sobre esa misma key. La sonda imprime solo `ok`, `sin_saldo` o `error`, nunca la key:

`bash $S/verificar.sh minimax-entorno-minimo-r3 3 'bash -c "source skills/minimax-con-arquitecto-claude/scripts/minimax-cuentas.sh; sondear_cuenta \"\$HOME/.config/minimax/api-key\"" | tee /dev/stderr | grep -qx sin_saldo'`

La prueba 1 queda como **pendiente por saldo** solo si ese bloque sale 0, es decir, si la sonda imprimió exactamente `sin_saldo`. En ese caso el coordinador la reporta como pendiente y la vuelve a correr cuando haya saldo. Si la sonda imprime `ok` o `error`, el fallo de la prueba 1 es real y bloquea la aprobación.

## Verificación final

- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'env -u ENTORNO_MINIMO_PERMITIR_SKIP ~/bin/carga-segura entorno-minimo-r3-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra todas las verificaciones y corre todos los `bats`. El constructor no corre `verificar.sh`, `carga-segura`, `humo.sh` ni `bats`; solo `bash -n` y, en la fase B, `shellcheck -x` del script. Nunca exporta `ENTORNO_MINIMO_PERMITIR_SKIP`.

Los commits del coordinador usan `git -c core.fsmonitor=false commit --only`, **sin** `core.hooksPath=/dev/null`: apagar los hooks equivale a `--no-verify`, prohibido (decisión de Brain del 3-dic). La integridad de los hooks la cubre `SS`.

## Revisión

- Cadena reducida a `copilot,claude` por decisión de César del 3 al 6-dic (memorias `feedback-copilot-revisa-no-claude` y `feedback-gasto-minimo-claude-20261204`): MiniMax no revisa zona sensible, Codex está sin cuota hasta el 10-dic y Claude API se reserva al tope de 50 USD. La revisión completa usa `CLAUDE_ARQUITECTO_MODEL` (opus por defecto: validación en `claude-arquitecto.sh:75`, uso en `:1202`); las rondas incrementales usan `CLAUDE_REVISOR_MODEL` (sonnet por defecto, `:76` y `:1196`), por eso se fija `CLAUDE_REVISOR_MODEL=opus`.
- Comando literal: `COPILOT_ARQUITECTO_MODEL=auto ARQUITECTO_CADENA=copilot,claude CLAUDE_REVISOR_MODEL=opus bash $S/claude-arquitecto.sh revisar minimax-entorno-minimo-r3` (el plan de Copilot no ofrece el modelo por defecto `gpt-6.1-sol`).
- Es zona sensible: una aprobación de Copilot queda provisional y la confirma otra casa con `bash $S/claude-arquitecto.sh confirmar minimax-entorno-minimo-r3` (Claude; nunca Codex). Una aprobación de Claude (opus) es definitiva.
- El veto a `minimax-construye.sh` se levanta en este slug solo con la salida 0 de `revisar` (o `confirmar`) y las pruebas de humo 2, 3 y 4 en verde en `verificacion.txt` (la 1 en verde o pendiente por saldo según la sonda). La instalación en `~/.config-claude` (de donde la toma `$S`) la hace Brain con el rango aprobado, fuera de este slug; hasta entonces `$S` sigue con el código viejo y el veto se mantiene en la práctica.

## Fuera de alcance

- Cualquier otra función o script, y cualquier otro test.
- Corregir los comandos de `minimax-entorno-minimo/plan.md:365` y `:371`: ese plan está sellado. Las pruebas de humo válidas son las de este slug.
- Comportamiento aceptado: como todas las máscaras se aplican al final, si `_entorno_minimo_tapar_raiz` monta un `--tmpfs` sobre un directorio que coincide con `credentials*` y ese directorio contiene la `p` o la `R` de una herramienta, esa herramienta queda inaccesible dentro del entorno. Antes, un montaje posterior la volvía a mostrar. Es el lado seguro; la prueba de humo 3 lo detectaría con `falta <t>`. Un aviso por stderr queda para otro slug.
- Los vectores de credenciales de git pendientes (`entorno-minimo-git-credenciales`).
- El límite `-maxdepth 3` de `_entorno_minimo_tapar_raiz` (`entorno-minimo.sh:214`). Una raíz como una instalación de nvm deja visible el `.npmrc` de un paquete que no es herramienta, por ejemplo `lib/node_modules/otro/.npmrc`, a profundidad 4. Ese hueco ya existía antes de este slug y no lo introduce este cambio. Va en su propio slug, `entorno-minimo-mascaras-profundas`, con un test sobre `otro/.npmrc`.

PLAN_LISTO
