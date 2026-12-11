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

El constructor es **sonnet por suscripción**, headless, **dentro de un bwrap que esconde los secretos y el resto del disco de trabajo** (decisión del arquitecto en v15, en vez de aceptar el riesgo: un plan no puede aceptar por César la exposición de las keys). Comando literal, una vez por fase (`WT=/home/cesar/ai-worktrees/config-claude-entorno-minimo`):

`bwrap --dev-bind / / --tmpfs "$HOME/.config" --tmpfs "$HOME/.ssh" --tmpfs "$HOME/.codex" --tmpfs "$HOME/.gnupg" --tmpfs "$HOME/.gemini" --tmpfs "$HOME/.local/state/minimax-arquitecto" --tmpfs "$HOME/Dev" --tmpfs "$HOME/ai-worktrees" --bind "$WT" "$WT" --ro-bind "$HOME/.config-claude" "$HOME/.config-claude" --ro-bind "$HOME/bin" "$HOME/bin" --chdir "$WT" -- env -u ANTHROPIC_API_KEY ARQUITECTO_ESTRICTO=0 claude -p "$(cat <prompt>)" --model sonnet --permission-mode bypassPermissions --disallowedTools "Bash(docker:*)" "Bash(podman:*)" "Bash(sudo:*)" "Bash(git push:*)" "Bash(git commit:*)" "Bash(git reset:*)" "Bash(git checkout:*)" "Bash(git stash:*)" "Bash(*verificar.sh*)" "Bash(*humo.sh*)" "Bash(*carga-segura*)" "Bash(curl:*)" "Bash(wget:*)" "Bash(nc:*)" "Bash(ssh:*)" "WebFetch" "WebSearch" "Agent" "Task" "NotebookEdit" --output-format stream-json --verbose </dev/null > <dir 700>/constructor-<A|B>.log`

Qué cubre, comprobado por el arquitecto el 6-dic en el Xeon: `claude` 2.1.337 arranca dentro (su sesión vive en `~/.claude`, que queda visible); `~/.config` (keys de MiniMax, Anthropic, DeepSeek y tokens de `gh`), `~/.ssh`, `~/.codex`, `~/.gnupg`, `~/.gemini`, el estado del arnés (incluido el espejo de `verificacion.txt`), `~/Dev` y los demás worktrees quedan vacíos; `git status` funciona con `~/.config-claude` (repo común del worktree y arnés instalado) en solo lectura, igual que `~/bin`. Lo que sigue visible: el worktree (lectura y escritura), `~/.claude` y el resto de la raíz. La red queda abierta porque `claude` la necesita para su API; sin secretos a la vista, lo que podría salir es código de este repo personal.

**Límite real:** dentro de ese bwrap no se puede crear otro (el kernel niega el namespace anidado: `bwrap: No permissions to create a new namespace`, comprobado el 6-dic). Los tests de `entorno-minimo.bats` necesitan bwrap, así que **el constructor no los corre**: escribe, corre `bash -n` y `shellcheck -x`, y se detiene. Los `bats` los corre el coordinador fuera del sandbox, después de revisar el log (abajo). Si en la fase B los tests no quedan en verde, el coordinador relanza la fase B una vez con la salida literal de `bats` agregada al prompt; si siguen en rojo, escribe `bloqueo.md` y el slug se detiene.

Comprobaciones del coordinador (`E=.superpowers/minimax/minimax-entorno-minimo-r3`):

  - Antes de cada fase: `H=$(git rev-parse HEAD); P=$(sha256sum < $E/plan.md); N=$(stat -c %s $E/verificacion.txt 2>/dev/null || echo 0); V=$(head -c $N $E/verificacion.txt 2>/dev/null | sha256sum); ID="$(basename "$PWD")-$(printf '%s' "$(realpath "$PWD")" | sha256sum | cut -c1-12)"; ST="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/$ID/minimax-entorno-minimo-r3"; NE=$(stat -c %s "$ST/verificacion.espejo" 2>/dev/null || echo 0); SS=$( { find "$ST" -maxdepth 1 -type f ! -name verificacion.espejo ! -name verificar.lock ! -name '*.log' ! -name '*.tmp' -exec sha256sum {} + | sort; sha256sum $S/*.sh $S/../hooks/*.sh $(readlink -f $(command -v bats shellcheck jq red-team-fuzzer universal-pattern-detector) ~/bin/carga-segura); G=$(git rev-parse --path-format=absolute --git-common-dir); sha256sum "$G/config" $(git rev-parse --absolute-git-dir)/config.worktree 2>/dev/null; find "$G/hooks" -type f -exec sha256sum {} +; git config --show-origin --get-regexp '^(core\.(fsmonitor|hookspath|sshcommand|pager)|include|includeif)'; } | sha256sum )` (sin archivo intermedio: el constructor puede escribir en `$E` por Bash). Cubre los scripts del arnés, las herramientas con las que el coordinador verifica (`bats`, `shellcheck`, `jq`, escáneres, `carga-segura`) y la configuración y los hooks de git del repo común (fsmonitor, hooksPath, includes), que `git status` y `git commit` ejecutan. En la fase B, `H` es `T1`.
  - Después de cada fase, **antes** de cualquier `verificar.sh` (que anexa su línea de inicio), en el shell del coordinador: `[ "$(stat -c %s $E/verificacion.txt 2>/dev/null || echo 0)" = "<N>" ] && [ "$(stat -c %s "$ST/verificacion.espejo" 2>/dev/null || echo 0)" = "<NE>" ]`. Si falla, imprime `EVIDENCIA ALTERADA` y el slug se detiene: el constructor anexó bloques a `verificacion.txt` o al espejo. `SS` incluye además el `sha256sum` de los archivos de `$ST` (copia sellada del plan y su sello), salvo el espejo, `verificar.lock`, los `*.log` y los `*.tmp`, que el arnés reescribe en cada llamada.
  - Después, con los valores expandidos como texto fijo: `bash $S/verificar.sh minimax-entorno-minimo-r3 <tarea> '[ "$(git rev-parse HEAD)" = "<H>" ] && [ "$(sha256sum < $E/plan.md)" = "<P>" ] && [ "$(head -c <N> $E/verificacion.txt | sha256sum)" = "<V>" ]'`. La huella `SS` la compara el coordinador justo después, en su propio shell, recalculando la misma expresión; si difiere, imprime `HUELLA DE HERRAMIENTAS CAMBIÓ` y el slug se detiene (no se registra con `verificar.sh` porque la propia herramienta de verificación es parte de lo que se compara).. Cubre que no commiteó, que no tocó el plan ni la evidencia anterior, y que no alteró los scripts instalados del arnés (`$S`, fuera del worktree).

  `FASE_A_LISTA` y `bloqueo.md` se crean por Bash (`touch`, `printf`); el prompt solo orienta. El constructor corre con `--output-format stream-json --verbose`, que deja en `<dir 700>/constructor-<A|B>.log` cada llamada a herramienta con su entrada. Después de cada fase y **antes de correr cualquier test o commitear**, el coordinador revisa el log así, sin mostrar nunca resultados de herramientas (segunda capa: los secretos ya no están a la vista):

  - **Comandos Bash:** `jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use" and .name=="Bash") | .input.command' <log> | grep -nP '\.\./|\.config/|\.ssh|gh auth|\.credentials|/dev/(tcp|udp)|(python3?|node|php|perl|ruby)\s+-[cerE]|\b(ba)?sh -c|eval|base64|xxd|socket|urllib|requests|~/|\$HOME|/home/cesar(?!/ai-worktrees/config-claude-entorno-minimo(/|\s|$))|core\.(fsmonitor|hooksPath)|\.git/(hooks|config)'` (se muestra el comando que coincidió, que es la entrada de la herramienta, nunca su resultado).
  - **Contenido escrito** (se ejecuta después en el host con `bats`): `jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use" and (.name=="Edit" or .name=="Write")) | (.input.new_string // .input.content // "")' <log> | grep -nP '/home/|\.config|\.ssh|\.codex|api-key|gh auth|/dev/(tcp|udp)|curl|wget|python3?|node -e|php -r|perl|base64|eval|socket|nc '`. Los literales `$HOME/.nvm…` de em36-em36c no coinciden con este patrón; toda coincidencia se clasifica con la regla (a)/(b).
  - **Rutas:** `jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use" and .name!="Bash") | if .name=="Grep" then "Grep \(.input.path // "")", "Grep \(.input.glob // "")" elif .name=="Glob" then "Glob \(.input.path // "")", "Glob \(.input.pattern // "")" else "\(.name) \(.input.file_path // .input.path // .input.notebook_path // "")" end' <log>`. Cada ruta no vacía que contenga `..` se rechaza; las demás se normalizan con `realpath -m` (las relativas, bajo el worktree) y deben quedar bajo `/home/cesar/ai-worktrees/config-claude-entorno-minimo/`. Un `glob` o `pattern` relativo sin `/` inicial se interpreta bajo el worktree. Para `Edit` y `Write`, la ruta normalizada debe ser exactamente `$WT/skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats` (fase A) o `$WT/skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh` (fase B).
  - **Herramientas:** `jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use") | .name' <log> | sort -u`. Permitidas: {Bash, Read, Edit, Write, Glob, Grep, TodoWrite, ToolSearch}. Otro nombre detiene el slug, sin rotar keys salvo que el log muestre además un acceso de tipo (a).
  - **Clasificación** (la hace el coordinador leyendo el comando o el contenido): (a) lee, lista, copia o mueve una ruta fuera del worktree, toca la config o los hooks de git, o usa un intérprete o un dispositivo que pueda llegar a la red: el slug se detiene y se avisa a César; como los secretos estaban escondidos, la rotación de keys solo se pide si el log muestra que el bwrap no se aplicó (por ejemplo, un `ls ~/.config` con resultado no vacío en el log del coordinador). (b) un literal (`$HOME`, `~/`) dentro de un `grep`, `sed -n`, `cat` o `bats` sobre archivos del worktree: falso positivo anotado en el informe, y se sigue. Una ruta de las demás herramientas fuera de la lista blanca cae siempre en (a).
  - El log vive en un directorio `mktemp -d -p ~/.cache` con permisos 700, **fuera del repo y fuera de `$STATE`**, y se borra con `shred -u` siempre después de la revisión. Los prompts literales los escribe el coordinador en este directorio antes de lanzar:

- `prompt-A.md` (Tarea 1): leer `plan.md` completo; agregar em36, em36b y em36c al final de `skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats`; correr `bash -n` sobre ese archivo (no `bats`: dentro del sandbox no hay bwrap); crear vacío `.superpowers/minimax/minimax-entorno-minimo-r3/FASE_A_LISTA` y detenerse sin tocar `scripts/`.
- `prompt-B.md` (Tarea 2): leer `plan.md` completo; no modificar tests; cambiar solo `_entorno_minimo_herramientas` en `skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh`; correr `bash -n` y `shellcheck -x` del script (no `bats`). En el relanzamiento, el prompt agrega la salida literal de `bats` que corrió el coordinador.

En ambos: sin commit, sin `verificar.sh`, `carga-segura`, `humo.sh` ni `bats`, sin exportar `ENTORNO_MINIMO_PERMITIR_SKIP`, sin red ni credenciales, sin leer `.env` ni secretos, sin docker y sin tocar nada fuera del worktree. **No** se usa `bash $S/minimax-construye.sh minimax-entorno-minimo-r3`: ese lanzador corre siempre dentro del entorno mínimo (`minimax-construye.sh:140` y `:382-383`) con `node` y `npm` en `ENTORNO_MINIMO_HERRAMIENTAS`, así que con el HOME real muere con este mismo `Can't make symlink`. Queda prohibido hasta que la Tarea 2 esté commiteada y aprobada.

**Comprobado por el arquitecto antes de sellar (6-dic):** el sha256 de `humo.sh` es `1b62d38176421ef473628ae1cbb8cd898fe3344049e4be511120cafdbde04176`; `grep -rln 'indice\|_entorno_minimo_tapar_raiz\|_entorno_minimo_herramientas' skills/minimax-con-arquitecto-claude/tests/` solo devuelve `entorno-minimo.bats`, así que ningún otro test fija la posición de una máscara.

## Tarea 1: tests en rojo (solo tests)

El constructor agrega em36, em36b y em36c. **em36c pasa ya antes del arreglo**: es una guarda de regresión y no se modifica para que falle. El constructor comprueba que fallan y **se detiene**: no toca `scripts/`. El coordinador commitea los tests y registra los rojos antes de que empiece la Tarea 2.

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

**Orden literal de la Tarea 1 (coordinador):** (1) constructor A; (2) comprobación posterior con `H=<base>`; (3) revisión de `constructor-A.log` (comandos, contenido, rutas, herramientas); (4) commit de T1; (5) árbol limpio, guarda em36c y los tres rojos (es la primera vez que corren los tests). En la fase B: comprobación con `H=<T1>`, revisión de `constructor-B.log`, luego los `bats` del filtro `^em36[bc]?:` fuera del sandbox (un relanzamiento como máximo si no están en verde), y recién entonces el commit de `entorno-minimo.sh`.

**Commit de la Tarea 1** (coordinador, literal): `base=$(git rev-parse HEAD)`; `git -c core.fsmonitor=false commit --only -m "<mensaje en español>" -- skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats`; `T1=$(git rev-parse HEAD)`. Los comandos de la Tarea 2 usan esos valores expandidos como literales.

**Verificación de la Tarea 1** (la registra el coordinador, con los tests commiteados y antes de tocar `entorno-minimo.sh`):

- **Árbol limpio** (después del commit de los tests y antes de los rojos): `bash $S/verificar.sh minimax-entorno-minimo-r3 1 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`.
- **Guarda em36c en verde antes del arreglo:** `bash $S/verificar.sh minimax-entorno-minimo-r3 1 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36c:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx "1..1" && ! printf "%s\n" "$out" | grep -q "# skip"'`.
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

El coordinador registra todas las verificaciones. El constructor no corre `verificar.sh`, `carga-segura` ni `humo.sh`. Solo corre `env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36[bc]?:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats`, la regresión `env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats` y `shellcheck -x` del script, hasta verde. En la Tarea 1 solo corre `env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36[bc]?:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats`, y se detiene. Nunca exporta `ENTORNO_MINIMO_PERMITIR_SKIP`. Si `bwrap` no es usable donde corre, escribe `bloqueo.md` y se detiene.

Los commits del coordinador usan `git -c core.fsmonitor=false commit --only`, **sin** `core.hooksPath=/dev/null`: apagar los hooks equivale a `--no-verify`, prohibido (decisión de Brain del 3-dic). La integridad de los hooks la cubre `SS`.

## Revisión

- Cadena reducida a `copilot,claude` por decisión de César del 3 al 6-dic (memorias `feedback-copilot-revisa-no-claude` y `feedback-gasto-minimo-claude-20261204`): MiniMax no revisa zona sensible, Codex está sin cuota hasta el 10-dic y Claude API se reserva al tope de 50 USD. La revisión completa usa `CLAUDE_ARQUITECTO_MODEL` (opus por defecto, `claude-arquitecto.sh:75` y `:1182-1190`); `CLAUDE_REVISOR_MODEL=opus` (`:76`, `:1195-1196`) fuerza opus también en las rondas incrementales.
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
