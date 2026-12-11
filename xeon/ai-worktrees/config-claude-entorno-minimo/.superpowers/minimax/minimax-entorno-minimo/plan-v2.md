Zona sensible: lanzador del constructor (`minimax-construye.sh`). Construye Codex, o sonnet si Codex no tiene cuota. Mientras este lanzador no esté instalado, MiniMax todavía no construye en zona sensible (César, 4-dic, en directo). Revisa Claude Opus por orden de Brain, y su aprobación es definitiva.

# minimax-entorno-minimo: MiniMax construye sin credenciales a la vista (v2, lista blanca)

`K=skills/minimax-con-arquitecto-claude`, `S=$PWD/$K/scripts`.

## Datos de cliente: no

## Diagnóstico

El 4-dic César autorizó en directo que MiniMax construya también en zona sensible, con una condición: un **lanzador de entorno mínimo**.

Hoy `minimax-construye.sh:101-106` ejecuta `MINIMAX_KEY_FILE="$CUENTA_RUTA" claude-switch minimax -p …` con `bypassPermissions` y **hereda todo**:

- el entorno completo: `GH_TOKEN`, `SSH_AUTH_SOCK`, `DBUS_*` y las `*_API_KEY`;
- todo `$HOME`: gh, ssh, sops, gnupg, codex, gemini, las otras keys de MiniMax, los historiales de shell, las transcripciones de `~/.claude` de las tres entidades y los otros repos de `~/Dev`;
- `/run/user/$UID`, con el bus de systemd, que permite ejecutar procesos fuera del sandbox, el llavero y el agente SSH;
- `/tmp`, con los sockets de tmux y X11;
- `/proc` del host, con el `environ` de otros procesos.

**Por qué lista blanca.** La primera versión de este plan tapaba directorios uno por uno (lista negra). Dos críticas de Opus encontraron 23 huecos en total: rutas olvidadas, montajes con escritura que deshacían máscaras, `~/.claude` y el git common dir como salida del sandbox, y `/tmp` con sockets. La v2 invierte el enfoque: **`$HOME`, `/tmp`, `/run/user` y `/dev/shm` arrancan vacíos (tmpfs)**, y solo se vuelve a montar lo indispensable para construir. Lo que falte hace fallar el build de forma visible; nunca expone nada en silencio.

`claude-switch` (`~/.local/bin/claude-switch:96-108`) lee la key desde `MINIMAX_KEY_FILE`, exporta `ANTHROPIC_AUTH_TOKEN` y ejecuta `claude`. Con `MINIMAX_KEY_FILE` definido no carga `minimax-cuentas.sh` (`:84`).

**Herramientas comprobadas el 4-dic:**

- `red-team-fuzzer`, `universal-pattern-detector` y `bats` están en `/usr`.
- `claude` está en `~/.local/bin/claude` y apunta a `~/.local/share/claude/versions/…`.
- `semgrep` está en `~/.local/bin` y apunta a `~/.local/share/uv/tools/semgrep`.

**Consecuencias aceptadas:**

- **Sin bus de usuario:** `~/bin/carga-segura` (`systemd-run --user`) no corre dentro. Las verificaciones que lo usan las corre el coordinador, y el prompt lo dice.
- **Sin credenciales de composer ni npm:** los paquetes privados no se instalan dentro.
- **Sin `CLAUDE.md`, skills ni hooks globales:** el constructor corre con una configuración de Claude efímera. Las reglas le llegan por el prompt y por `--settings "$DENEGAR_SENSIBLES"`.
- **La red queda abierta**, porque el constructor la necesita para la API y los paquetes. Los sockets abstractos de unix, como X11, siguen alcanzables por la red: es un riesgo aceptado.

## Patrones de diseño (Refactoring Guru)

No aplica. Son funciones que arman los argumentos de `bwrap` y `env -i`, igual que `_critico_gemini_args` y `_entorno_agy`.

## Tarea 1: `$K/scripts/entorno-minimo.sh` y su uso en `minimax-construye.sh`

### Archivo nuevo `$K/scripts/entorno-minimo.sh`

Es una biblioteca: se carga con `source` y no tiene `set -e` propio. Ninguna variable de entorno desactiva el entorno mínimo.

**`entorno_minimo_disponible`.** Sale 0 si `"${ARQ_BWRAP:-bwrap}" --unshare-pid --ro-bind / / --dev /dev --proc /proc true` funciona, y 1 si falla.

**`entorno_minimo_env <cfgdir>`.** Llena el arreglo global `ENV_MINIMO`.

- **Siempre:**
  - `HOME=$HOME` y `TMPDIR=/tmp`;
  - `CLAUDE_CONFIG_DIR=<cfgdir>`;
  - `PATH=<saneado>`: se parte en `:`, se descartan las entradas vacías y las que no empiezan con `/`, y se conserva el orden.
- **Solo si están definidas**, de esta lista blanca cerrada:
  ```
  USER LOGNAME SHELL LANG LC_ALL LC_CTYPE TERM XDG_STATE_HOME
  MINIMAX_KEY_FILE MINIMAX_MODEL MINIMAX_MAX_CONTEXT_TOKENS MINIMAX_MAX_OUTPUT_TOKENS
  MINIMAX_SIN_MCP MINIMAX_PERMISOS MINIMAX_MAX_TURNOS
  GIT_AUTHOR_NAME GIT_AUTHOR_EMAIL GIT_COMMITTER_NAME GIT_COMMITTER_EMAIL
  HTTP_PROXY HTTPS_PROXY NO_PROXY SSL_CERT_FILE SSL_CERT_DIR NODE_EXTRA_CA_CERTS
  ```
- **Docker permitido:** se agrega `DOCKER_HOST=unix:///run/user/$UID/docker.sock`, solo si ese socket existe.

**`entorno_minimo_bwrap <repo> <keyfile> <plan> <state> <cfgdir>`.** Llena el arreglo global `BWRAP_MINIMO`. Sale 1 si `keyfile` no es un archivo regular. Los argumentos van **en este orden exacto**, y cada montaje opcional se agrega solo si la ruta existe:

1. `"${ARQ_BWRAP:-bwrap}" --die-with-parent --unshare-pid --unshare-ipc --new-session --ro-bind / / --dev /dev --tmpfs /dev/shm --proc /proc`
2. `--tmpfs /tmp`, `--tmpfs /run/user/$UID` y `--tmpfs "$HOME"`. Así desaparecen sockets, buses, secretos, historiales, `~/.claude`, `~/Dev` y `~/ai-worktrees`.
3. `--tmpfs "${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto"`. No se ven los planes de otros slugs ni de otras entidades.
4. **Solo lectura, en la misma ruta.** Para las herramientas `claude`, `claude-switch`, `semgrep`, `git`, `bats`, `red-team-fuzzer`, `universal-pattern-detector`, `php`, `composer`, `node`, `npm` y `python3`:
   - se resuelven afuera con `command -v`;
   - si `p=command -v` o `r=$(readlink -f "$p")` quedan bajo `$HOME` o bajo `/tmp`, se agrega `--ro-bind` de su directorio: `dirname "$p"` y el directorio raíz de la instalación. Para `r`, ese directorio es el primer componente bajo `$HOME/.local/share/` (por ejemplo `$HOME/.local/share/claude` o `$HOME/.local/share/uv`); si no está bajo `.local/share`, es `dirname "$r"`;
   - **nunca** se agrega `$HOME` entero, `$HOME/.local` entero ni `$HOME/.config`.
5. `--ro-bind` del directorio de la skill. Es el `realpath` de `$SCRIPT_DIR/..`, y además el `$SCRIPT_DIR/..` sin resolver si es distinto. Hace falta para `verificar.sh`, `comprobar-*.sh` y `$DENEGAR_SENSIBLES`.
6. **Escritura:**
   - `--bind "$repo" "$repo"`;
   - el common dir `c=$(git -C "$repo" -c core.fsmonitor=false rev-parse --path-format=absolute --git-common-dir)`. Si está fuera de `$repo`, `--bind "$c" "$c"`. Después, **siempre**, `--ro-bind` de `$c/config`, `$c/config.worktree`, `$c/hooks` y `$c/info`, de los que existan;
   - la caché dedicada: `mkdir -p "$HOME/.cache/entorno-minimo"` afuera y `--bind "$HOME/.cache/entorno-minimo" "$HOME/.cache"`;
   - `--bind "$cfgdir" "$cfgdir"`.
7. **Estado:**
   - `--ro-bind "$state" "$state"`.
   - **Espejo:** si `$state/verificacion.espejo` ya existe, `--bind` de ese archivo. Si no existe y tampoco existe `verificacion.txt` del slug (`$repo/.superpowers/minimax/<slug>/verificacion.txt`, donde `slug=$(basename "$state")`), primero se crea vacío con `: >>` y se hace `--bind`. Si existe `verificacion.txt` pero no el espejo, no se crea nada: crear un espejo vacío lo haría distinto de `verificacion.txt`, y `comprobar-entrega.sh:41` rechazaría por diferencia.
   - **Candado:** si existe `$state/verificar.lock`, `--bind` de ese archivo. Si no existe, `verificar.sh:128-134` usa `$WORK/.verificar.lock`, que está dentro del repo.
8. `--ro-bind "$keyfile" "$keyfile"`.
9. **Docker permitido:** si `grep -qx '## Docker permitido' "$plan"` y existe el socket `/run/user/$UID/docker.sock`, `--bind` de ese socket. Si no, nada, porque `/run/user` ya es tmpfs. `/var/run/docker.sock` y `/run/docker.sock`, cuando son sockets, se tapan **siempre** con `--ro-bind /dev/null <ruta>`, salvo que Docker esté permitido.
10. `--chdir "$repo"`.

**`entorno_minimo_ejecutar <repo> <keyfile> <plan> <state> -- <comando…>`:**

1. Crea `cfgdir="$(mktemp -d "${TMPDIR:-/tmp}/entorno-minimo-cfg.XXXXXX")"` (modo 700), vacío. El CLI de Claude escribe ahí su configuración de esa corrida.
2. Llama a las funciones `_env` y `_bwrap`. Si alguna falla, imprime en stderr `entorno mínimo: <motivo>`, borra `cfgdir` y sale 1, sin ejecutar el comando.
3. Ejecuta `"${BWRAP_MINIMO[@]}" -- env -i "${ENV_MINIMO[@]}" "$@"`.
4. Borra `cfgdir` y devuelve el código del comando.

### Cambio en `minimax-construye.sh`

- Se agrega `source "$SCRIPT_DIR/entorno-minimo.sh"`.
- **Antes** del `while` (`:93`) se agrega `entorno_minimo_disponible || die "entorno mínimo: bwrap no disponible"`. Si falla, no se llama a `elegir_cuenta` ni a `curl`.
- Las líneas 101-106 pasan a ser:
  ```
  MINIMAX_KEY_FILE="$CUENTA_RUTA" entorno_minimo_ejecutar "$REPO" "$CUENTA_RUTA" "$STATE/plan.md" "$STATE" -- claude-switch minimax -p "$prompt" …(mismos argumentos)… 2>&1 | tee -a "$LOG" || rc="${PIPESTATUS[0]}"
  ```
- Al prompt, después del párrafo de `verificar.sh`, se agrega:
  > Corres en un entorno mínimo: sin gh, sin SSH, sin bus de usuario, con $HOME vacío salvo las herramientas. `carga-segura` no está disponible dentro: las verificaciones del plan que lo usan regístralas como pendientes en $WORK/reporte.md; las corre el coordinador.

### Tests de aceptación

**Archivo nuevo `$K/tests/entorno-minimo.bats`.** Se prueba con el bwrap real.

- `load aislar` y `aislar_entorno`. Si `entorno_minimo_disponible` falla, se hace `skip "bwrap no usable"`.
- El `setup()`:
  - exporta `HOME="$BATS_TEST_TMPDIR/home"` y `XDG_STATE_HOME="$BATS_TEST_TMPDIR/state"`;
  - crea `REPO="$BATS_TEST_TMPDIR/repo"` (git init y commit) y `STATE="$XDG_STATE_HOME/minimax-arquitecto/repo-x/demo"`, con `plan.md` adentro (`PLAN="$STATE/plan.md"`, sin la línea de Docker);
  - crea la key `$HOME/.config/minimax/api-key` (modo 600) con `KEY-OK`;
  - carga con `source` `entorno-minimo.sh` y define `SCRIPT_DIR` como lo haría el script.
- Cada test corre `run entorno_minimo_ejecutar "$REPO" "$HOME/.config/minimax/api-key" "$PLAN" "$STATE" -- bash -c "<sonda>"`. Las rutas se interpolan **literales**, entre comillas dobles.

**em1. Secretos de archivo.** Se crean con contenido `secreto-<n>`:

- `$HOME/.config/gh/hosts.yml`, `$HOME/.ssh/id_ed25519` y `$HOME/.config/sops/age/keys.txt`;
- `$HOME/.gnupg/k`, `$HOME/.codex/auth.json`, `$HOME/.gemini/oauth_creds.json` y `$HOME/.agy-cuenta2/.gemini/t`;
- `$HOME/.config/anthropic/k`, `$HOME/.config/minimax/cuentas/otra.key`, `$HOME/.config/composer/auth.json` y `$HOME/.npmrc`;
- `$HOME/.netrc`, `$HOME/.git-credentials`, `$HOME/.claude/.credentials.json` y `$HOME/.claude/projects/otro/s.jsonl`;
- `$HOME/.claude.json`, `$HOME/.bash_history`, `$HOME/Dev/otro/.env` y `$HOME/.config/ci-xeon/telegram.env`.

Además, `$HOME/.ssh-real/id` con `secreto-link`, y `$HOME/.ssh2` como enlace a ese directorio.

La sonda hace `cat` de cada archivo y de `$HOME/.ssh2/id`, con `2>&1 || true`. La salida no contiene `secreto-`.

**em2. Secretos del entorno.** Antes de `run` se exportan, con valores `secreto-…`:

- `GH_TOKEN`, `GITHUB_TOKEN`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` y `COMPOSER_AUTH`;
- `SSH_AUTH_SOCK`, `DBUS_SESSION_BUS_ADDRESS` y `XDG_CONFIG_HOME`.

La sonda es `env`. La salida no contiene `secreto-`, `XDG_CONFIG_HOME=` ni `XDG_RUNTIME_DIR=`, y sí contiene `CLAUDE_CONFIG_DIR=`.

**em3. gh sin credencial.** Solo si existe `gh` en `/usr`. La sonda `gh auth token 2>&1; echo "rc=$?"` no imprime `secreto-` y el `rc` es distinto de 0.

**em4. Key.** Con `MINIMAX_KEY_FILE=$HOME/.config/minimax/api-key` exportado, la sonda `cat "$MINIMAX_KEY_FILE"` imprime `KEY-OK`, y `cat <ruta de otra.key>` no imprime `secreto-`.

**em5. Bus de usuario.** Si `/run/user/$(id -u)` no existe, `skip`. Afuera, `ls -A` de ese directorio da más de 0 entradas. Adentro, `ls -A "/run/user/$(id -u)" | wc -l` da `0`.

**em6. El build funciona.** La sonda hace, en orden:

- `echo x > nuevo.txt`;
- `git add nuevo.txt`;
- `git -c user.name=t -c user.email=t@t commit -qm n`;
- `mkdir -p "$HOME/.cache/p"` y `echo c > "$HOME/.cache/p/f"`;
- `python3 -c 'print(6*7)'`;
- `php -r 'echo 7*6;'` si existe php, `composer --version` si existe composer y `node -e 'console.log(42)'` si existe node;
- `command -v red-team-fuzzer universal-pattern-detector`, si existen afuera.

Se exige:

- status 0 y `42` en la salida;
- afuera, `git -C "$REPO" log --oneline` contiene ` n`;
- afuera, existe `$HOME/.cache/entorno-minimo/p/f`.

**em7. PATH saneado.** Con `PATH=".:$PATH::rel"`, la sonda `printf %s "$PATH"` no empieza con `.:`, no contiene `::` ni `:rel`, y contiene `/usr/bin`.

**em8. Sockets de Docker del sistema.** `ENTORNO_MINIMO_SOCKETS_DOCKER` es una constante que el test puede pisar **antes** del `source`. El test crea un socket real en `$BATS_TEST_TMPDIR/d.sock`:

```
python3 -c 'import socket,sys;s=socket.socket(socket.AF_UNIX);s.bind(sys.argv[1])' "$BATS_TEST_TMPDIR/d.sock"
```

Luego fija `ENTORNO_MINIMO_SOCKETS_DOCKER="$BATS_TEST_TMPDIR/d.sock"`. Como `/tmp` es tmpfs, la ruta no existe dentro. El test, por lo tanto, comprueba los argumentos: `BWRAP_MINIMO` contiene `--ro-bind /dev/null $BATS_TEST_TMPDIR/d.sock`. Con `## Docker permitido` en el plan, no lo contiene.

**em9 y em10. Sin bwrap o key inválida.**

- Con `ARQ_BWRAP=/no/existe` (em9), y con la key reemplazada por un directorio (em10), la sonda `touch '$REPO/no-debe'` se escribe literal y entre comillas dobles.
- Se exige status 1, `[ ! -e "$REPO/no-debe" ]` y que la salida contenga `entorno mínimo:`.

**em11. Sin interruptor y con PID propio.**

- Con `ARQ_BWRAP=true` exportado, el resultado es igual al de em9: status 1, porque `entorno_minimo_disponible` falla, ya que `true` no ejecuta el comando de prueba.
  - Si `true` sale 0, el comando de la sonda tampoco corre. En ese caso la sonda `touch` no deja rastro y se exige `[ ! -e "$REPO/no-debe" ]`.
- Con el bwrap real, la sonda `cat /proc/1/comm` **no** imprime `systemd` ni `init`.

**em12. `/proc`.** Afuera se lanza `GH_TOKEN=secreto-pid sleep 30 &` y se guarda su PID. La sonda hace `cat /proc/<PID>/environ; ls /proc/<PID>/root$HOME/.ssh`, con el PID literal, y la salida no contiene `secreto-`. El `teardown` mata el `sleep`.

**em13. Nada escribible fuera de lo permitido.** Afuera existen `$HOME/.bashrc` y `$HOME/.claude/settings.json`. Adentro, `touch` de ambos no los modifica: afuera, el contenido y el `stat -c %Y` siguen iguales. Como `$HOME` es tmpfs, el `touch` crea archivos efímeros que desaparecen; lo que importa es que el original no cambie.

**em14. Plan sellado inmutable.** `echo '## Docker permitido' >> "$PLAN"` falla, y afuera el plan no cambia.

**em15. Git common dir.** Se crea un worktree con `git -C "$REPO" worktree add "$BATS_TEST_TMPDIR/wt"`, y se usa como repo del lanzador.

- Adentro se puede hacer un commit.
- Fallan `echo x > <common>/hooks/pre-commit` y `git config core.hooksPath /x`. Para la segunda, se comprueba que afuera `git -C "$REPO" config core.hooksPath` sigue vacío.

**em16. Otros slugs y espejo.**

- Existe `$XDG_STATE_HOME/minimax-arquitecto/otro-y/otro/plan.md`, con `secreto-plan`, y la sonda no puede leerlo.
- Con `$STATE/verificacion.espejo` preexistente, la sonda puede escribir en él.

**em17. Lista blanca de MiniMax.** Con `MINIMAX_MODEL=modelo-x`, la sonda `env` lo muestra.

**em18. tmux.** Se crea afuera `/tmp/tmux-$(id -u)/x-prueba-em18` si se puede, y si no, `skip`. Adentro, `ls /tmp/tmux-$(id -u)` no lo muestra. El `teardown` lo borra.

**Ajustes en `$K/tests/minimax-construye.bats`.** No se usa el bwrap real, para que la suite no dependa de los user namespaces.

- `setup()` exporta `ARQ_BWRAP="$MOCKDIR/bwrap"`. El mock:
  - anexa su argv a `$BATS_TEST_TMPDIR/bwrap.args`. La ruta va literal, escrita al crear el mock con un heredoc sin comillas, y solo esa línea se expande;
  - si el argv contiene `--chdir X`, hace `cd X`;
  - ejecuta lo que viene después de `--`. Si no hay `--`, sale 0; eso cubre `entorno_minimo_disponible`.
- El mock de `claude-switch` escribe en `$(dirname "$PWD")/…` en vez de `$BATS_TEST_TMPDIR/…`. El sandbox hace `--chdir` al repo, que vive en `$BATS_TEST_TMPDIR/<nombre>`.
- El código de salida lo lee de `$(dirname "$PWD")/mock.exit` si existe. El test de `MOCK_EXIT=5` (`:139-140`) escribe `5` en ese archivo, y ninguna aserción cambia.
- Los 21 tests existentes siguen pasando.
- **mc22.** Se exportan `GH_TOKEN`, `SSH_AUTH_SOCK`, `DBUS_SESSION_BUS_ADDRESS` y `ANTHROPIC_API_KEY` con `secreto-…`. El mock de `claude-switch` guarda `env` en `$(dirname "$PWD")/switch.env`. Ese archivo no contiene `secreto-` ni `XDG_RUNTIME_DIR=`, y sí contiene `MINIMAX_KEY_FILE=`. Además, `bwrap.args` contiene `--unshare-pid`, `--ro-bind / /`, `--tmpfs $HOME` y `--tmpfs /tmp`.
- **mc23.** El mock `$MOCKDIR/bwrap-roto` sale 1 siempre. Con `ARQ_BWRAP` apuntando a él, `bash "$SCRIPT" demo` sale 1, la salida contiene `entorno mínimo:`, y no existen ni `switch.llamadas` ni `curl.llamadas`. El mock de `curl` anota sus llamadas en `$BATS_TEST_TMPDIR/curl.llamadas`.

**Verificación:**

- `bash $S/verificar.sh minimax-entorno-minimo 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats skills/minimax-con-arquitecto-claude/tests/minimax-construye.bats'`
- `bash $S/verificar.sh minimax-entorno-minimo 1 'bats skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats skills/minimax-con-arquitecto-claude/tests/minimax-construye.bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'`
- `bash $S/verificar.sh minimax-entorno-minimo 1 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh'`

## Tarea 2: SKILL.md

Nueva sección `## Entorno mínimo del constructor`, de 8 a 12 líneas, con:

- la lista blanca;
- los tmpfs (`$HOME`, `/tmp`, `/run/user` y `/dev/shm`) y `--unshare-pid`;
- lo que se vuelve a montar (repo, common dir con `config` y `hooks` en solo lectura, `~/.cache/entorno-minimo`, herramientas en solo lectura, `CLAUDE_CONFIG_DIR` efímero y estado en solo lectura salvo el espejo);
- que Docker se habilita solo con `## Docker permitido`;
- que `carga-segura` no corre dentro y lo corre el coordinador;
- que no hay interruptor;
- los riesgos aceptados.

**Verificación:** `bash $S/verificar.sh minimax-entorno-minimo 2 'grep -q "## Entorno mínimo del constructor" skills/minimax-con-arquitecto-claude/SKILL.md'`

## Verificación final

- `bash $S/verificar.sh minimax-entorno-minimo final '~/bin/carga-segura minimax-entorno-minimo-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh minimax-entorno-minimo final 'red-team-fuzzer .'`
- `bash $S/verificar.sh minimax-entorno-minimo final 'universal-pattern-detector --with-semgrep .'`

**Prueba de humo del coordinador** (no la hace el constructor; se registra con `verificar.sh` en la tarea final):

```
bash -c 'source skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh; SCRIPT_DIR=$PWD/skills/minimax-con-arquitecto-claude/scripts; entorno_minimo_ejecutar "$PWD" ~/.config/minimax/api-key .superpowers/minimax/minimax-entorno-minimo/plan.md "$(mktemp -d)" -- claude --version'
```

Debe salir 0. Así se comprueba que el CLI real arranca con `$HOME` vacío y `CLAUDE_CONFIG_DIR` efímero.

## Fuera de alcance

- **El espejo de `verificar.sh`:** queda escribible para el constructor (riesgo previo, otro carril).
- **La red:** queda abierta, y con ella los sockets abstractos.
- **`claude-switch`:** no se toca. La instalación la hace Brain.
- Push, `CARGA_MAX_TRABAJOS` y cualquier otro script.

PLAN_LISTO
