Zona sensible: aislamiento del constructor (`entorno-minimo.sh`). Construye sonnet (cuenta nueva, 6-dic). Revisa Codex; confirma otra casa (Gemini por agy2, fuera del arnés). **Nunca Claude Max** para críticas ni revisiones (César, 9-dic).

# minimax-entorno-minimo-r3: el entorno mínimo no arranca con el HOME real (symlink de npm sobre la instalación de node)

**Alcance (v24):** tres arreglos de producción en el entorno mínimo: el symlink de npm (Tareas 1-2), Landlock sin bind TCP (Tarea 4, crítica de Gemini del 6-dic) y `/run` sin los sockets de resolved (Tarea 5, pedido de Brain del 6-dic). Más el lanzador fijo del constructor (`aislado.sh` v4 y `landlock.py` v4), que vive en `.superpowers/` y no es código de producción.

`K=skills/minimax-con-arquitecto-claude`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Base: a0f3db8.

## Datos de cliente: no

## Diagnóstico

**Bug real.** Con el `HOME` real de César, `entorno_minimo_ejecutar` falla antes de ejecutar nada. `bwrap` sale con este error:

```
bwrap: Can't make symlink at /home/cesar/.nvm/versions/node/v22.23.4/bin/npm: existing destination is ../lib/node_modules/npm/bin/npm-cli.js
```

Lo reprodujo el coordinador el 6-dic sobre a0f3db8, con `.superpowers/minimax/minimax-entorno-minimo-r3/humo.sh` 2, 3 y 4: las tres salen 1 con ese error.

**Causa.** Está en `_entorno_minimo_herramientas` (`$K/scripts/entorno-minimo.sh:222-259`).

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

El constructor es **sonnet por suscripción**, headless, dentro de un sandbox que **tapa todo el HOME salvo el worktree**. Un plan no puede aceptar por César la exposición de las keys, así que no se acepta: se esconden. El lanzador está fijo en seis archivos de `.superpowers/minimax/minimax-entorno-minimo-r3/`:
- `aislado.sh` v6, sha256 `2cdf5950802500f8c13bca2075daba9e5a9ffb314335502e04b87af2f4e7d50f`;
- `landlock.py` v4, sha256 `caa10e9ee4b4011a6436932dc2a796e991d8caca08a9c3d6250a7415976cd988`. Es la copia de `scripts/entorno-minimo-landlock.py` de dd6dce0, más `LANDLOCK_ACCESS_NET_BIND_TCP` en `handled_access_net` (el mismo cambio que hace la Tarea 4 en producción), más un filtro **seccomp**:
  - los sockets `AF_INET`/`AF_INET6` solo pueden ser `SOCK_STREAM` con protocolo 0 o 6 (TCP); nada de UDP, SCTP, raw ni ICMP;
  - `io_uring_setup` da `EPERM`;
  - `add_key`, `request_key` y `keyctl` dan `EPERM`: el keyring del usuario (`@u`) es del uid, no de la sesión, así que `--new-session` no lo esconde (la sonda v4 de César del 9-dic dio `keyring-visible`; corregido así y comprobado suelto: `keyctl show @u` queda negado adentro);
  - una ABI no nativa (x32) mata el proceso.
- `sonda.sh` v6, sha256 `00e30b1929d019e82afc61d4eb2dec92329672bb846ecb339f8b6f49ac595245`;
- `proxy.py` v6, sha256 `fb2b27a8c3b1f267ec01494f11fea8183d8b177787bb2bb03044a1975c75bb70`: proxy CONNECT que corre **afuera** del sandbox y escucha en un socket UNIX (`$LD/proxy/sock`). Solo deja pasar a los destinos `host:puerto` exactos que le da `aislado.sh`, y solo hacia IP **globales** (si el nombre resuelve a una IP privada, loopback, link-local, CGNAT/tailnet o reservada: 403). 403 a cualquier otro destino, 405 a lo que no sea CONNECT. En su log queda solo el destino y el código, nunca contenido;
- `puente.py`, sha256 `43f730caa4c5c3a3a1878a9eaa54e0a862c82c7aa49622e90e776847f1207421`: corre **dentro** del sandbox, abre 127.0.0.1:3128 en el loopback propio **antes** de lanzar el comando y reenvía cada conexión al socket UNIX del proxy (montado en solo lectura en `/run/proxy`). No interpreta nada;
- `consulta-proxy.py`, sha256 `cf767e3867bcfb1279ea5eb7cd56166de4f18304a9de5da05ac84f89737d8bb6`: lo usa la sonda para preguntarle al proxy por un destino.

El coordinador comprueba los seis con `sha256sum -c --strict` antes de cada fase y se detiene si alguno no coincide. Los v3 y v4 quedan como `aislado-v3.sh`, `aislado-v4.sh`, `aislado-v5.sh`, `proxy-v5.py`, `landlock-v3.py` y `sonda-v4.sh`, solo como referencia.

**Cambios de la v6 (v22 del plan; crítica de Copilot cuenta 2 sobre la v20 y de Copilot cuenta 3 sobre la v21; decisión de César: proxy):**
- **Red:** el sandbox corre con `--unshare-net`: solo tiene su loopback propio, sin ruta a ninguna IP del host, la LAN, la tailnet ni internet (comprobado el 9-dic: interfaces `['lo']`, `connect` a 1.1.1.1 da `ENETUNREACH`). No hace falta `pasta`: la única salida es `puente.py` (127.0.0.1:3128 adentro) → socket UNIX → `proxy.py` afuera. Adentro no hay DNS; el proxy resuelve afuera.
- **Landlock + seccomp** se mantienen como segunda capa: TCP saliente solo al 3128, sin bind TCP (el puente hace su bind antes de `landlock.py`), sin UDP, sin `io_uring`, sin keyring.
- **Destinos:** los fija `aislado.sh`, nunca el sandbox. Sin `ANTHROPIC_BASE_URL` (constructor Claude, como en este slug) el único destino es `api.anthropic.com:443`. Con `ANTHROPIC_BASE_URL` (constructor no Claude), su `host:puerto` tiene que estar en la lista fija `PROVEEDORES` de `aislado.sh` (hoy solo `api.minimax.io:443`); si no, sale con 2. El valor heredado no se acepta por sí solo.
- **IP:** el proxy solo conecta a IP globales, así que un DNS envenenado que lleve `api.anthropic.com` a una IP privada o de la tailnet da 403.
- **En este slug** el constructor es Claude: las tres invocaciones de `aislado.sh` del coordinador van con `env -u ANTHROPIC_BASE_URL -u ANTHROPIC_AUTH_TOKEN`, así que el único destino es `api.anthropic.com:443` aunque el coordinador corra en una sesión MiniMax. El modo `PROVEEDORES` queda para slugs futuros con constructor MiniMax (decisión de César), donde el token que viaja es el de MiniMax y solo hacia MiniMax.
- **Fuera del modelo de amenaza (declarado):** que el DNS **del host** devuelva una IP pública atacante para `api.anthropic.com`. El sandbox no puede influir en ese DNS (no tiene red y `/etc` es de solo lectura); si el DNS del host está comprometido, también lo está todo lo demás del host. No se fija la IP ni se inspecciona TLS en el proxy.
- **Entorno:** se vacía y se arma con lista blanca en una subshell, sin `env -i` en argv: el token de un constructor no Claude (`ANTHROPIC_AUTH_TOKEN`) viaja solo por el entorno, nunca por `argv` (`ps`). Adentro: `HTTPS_PROXY`/`HTTP_PROXY=http://127.0.0.1:3128`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, `ENABLE_CLAUDEAI_MCP_SERVERS=false` (variable oficial, CHANGELOG de Claude Code 2.1.63: no carga los conectores de claude.ai) y nada más fuera de la lista. `mcp-proxy.anthropic.com` (conectores de claude.ai: Gmail, Drive, Calendar de César) **nunca** se agrega a los destinos: sería una vía a datos personales.
- **Qué queda:** la credencial sigue siendo legible por el constructor, porque `claude` la necesita, pero solo puede viajar a la API de su proveedor. El constructor puede matar al puente (mismo uid): eso solo corta su propia red. Si `claude` necesitara otro host (por ejemplo, para refrescar el token), aparece como `403` en `$LD/proxy.log` y la fase falla: el coordinador lo informa a César con el nombre del host, sin agregarlo por su cuenta.

**Cambios de la v4 respecto de la v3 (crítica de Opus por agy2 sobre la v18, objeciones 8 y 9):**
- **Credencial:** la de Claude ya **no** se monta desde el host. `aislado.sh` la copia con `install -m 600` a `$LD/claude-cfg/.credentials.json`, y dentro del sandbox solo existe esa copia. Un refresco del token dentro del sandbox queda en la copia y nunca vuelve al host. Riesgo aceptado: si el servidor rota el refresh token, el host podría tener que volver a iniciar sesión; el coordinador lo avisa si pasa.
- **Red:**
  - Landlock solo deja TCP saliente a **443 y 53**; el 80 se cierra.
  - El DNS va por TCP (`RES_OPTIONS=use-vc`, comprobado el 9-dic: `getaddrinfo` responde con UDP negado).
  - seccomp niega UDP.
  - No había `--unshare-net` (la v6 sí lo usa, con el puente y sin `pasta`).
  - **Riesgo residual de la v4 (cerrado en la v6):** TCP 443/53 hacia cualquier IP, incluidas la LAN y la tailnet.

**Sondas:**
- **v3, 9-dic, corrida por César:** `sandbox-ok` y `OK` (claude responde dentro). Responde la objeción 10 para la v3.
- **v4, 9-dic, corrida por César:** `FALLAS: keyring-visible`, `credencial-host-intacta` y `OK`. La credencial efímera, el DNS por TCP y la red funcionaron. El keyring se corrigió con seccomp, y la sonda ahora además prueba el syscall `keyctl` directo.
- **v4 con keyring, 9-dic, corrida por César (relayado por Cerebro):** `sandbox-ok`, `credencial-host-intacta` y `OK`. Las tres en verde con los hashes de este plan.
- **v6 (sin red, puente y proxy):** César debe correrla antes de sellar; tiene que dar `sandbox-ok`, `credencial-host-intacta` y `OK`. La sonda v6 además exige: solo la interfaz `lo`, sin DNS directo, sin salida directa a 1.1.1.1 en 443, 53 ni 3128, `HTTPS_PROXY` presente, y que el proxy responda `403` a `example.com:443`, a `1.1.1.1:443` y a `mcp-proxy.anthropic.com:443`, con `ENABLE_CLAUDEAI_MCP_SERVERS=false` presente.
- **v23, 9-dic, corrida por César (relayado por Cerebro):** `sandbox-ok`, `credencial-host-intacta` y `OK`. `proxy.log`: 3 × `200 api.anthropic.com:443` y 14 × `403 mcp-proxy.anthropic.com:443` (conectores de claude.ai, negados a propósito). La v24 los apaga con `ENABLE_CLAUDEAI_MCP_SERVERS=false` y la sonda exige que `mcp-proxy` siga en 403; hay que repetirla.
- **Antes de cada fase:** se repite igual, con el comando de las comprobaciones del coordinador. Debe imprimir `sandbox-ok`, `credencial-host-intacta` y `OK`. Si no, el slug se detiene **sin** lanzar al constructor, y si falla `claude` (o `$LD/proxy.log` muestra un `403` a un host que `claude` necesita), se avisa a César (la alternativa es instalar `passt` y usar `--unshare-net` con `pasta`).

Comando de cada fase (`WT=/home/cesar/ai-worktrees/config-claude-entorno-minimo`, `LD` = `mktemp -d -p ~/.cache` con permisos 700): `env -u ANTHROPIC_BASE_URL -u ANTHROPIC_AUTH_TOKEN bash $E/aislado.sh "$WT" "$LD" -- "$HOME/.local/bin/claude" -p "$(cat "$LD/prompt-<A|B>.md")" --model sonnet --permission-mode bypassPermissions --disallowedTools "Bash(git commit:*)" "Bash(git reset:*)" "Bash(git checkout:*)" "Bash(git stash:*)" "WebFetch" "WebSearch" "Agent" "Task" "NotebookEdit" --output-format stream-json --verbose </dev/null > "$LD/constructor-<A|B>.log"`.

**Qué cubre** (diseño de la v3; la v2 se comprobó el 6-dic con `claude` 2.1.337 respondiendo «listo» dentro):

- El HOME es un tmpfs. Dentro solo existen `.claude` (efímero, en `$LD/claude-cfg`, con una **copia** de la credencial, comprobada antes como archivo regular y no symlink: el único secreto visible, imprescindible para `claude`; la del host no se monta), `.local/share/claude` y `.local/bin/claude` (solo lectura), el `.git` común de config-claude (solo lectura, rechazado si su `config` tiene `credential.*`, `extraheader` o `insteadOf`) y este worktree.
- Del worktree, el archivo `.git` y los directorios `.superpowers` y `.ruff_cache` van en **solo lectura**: el constructor no puede redirigir `gitdir:` ni plantar `core.fsmonitor`/`hooksPath`/`textconv` que ejecutaría luego el coordinador, ni tocar evidencia, plan, lanzador o logs. Sus señales (`FASE_A_LISTA`, `bloqueo.md`) van a `/run/senal`, que es `$LD/senal`.
- La raíz se monta entrada por entrada en solo lectura, sin `/mnt` ni `/media` (un CIFS caído no rompe el arranque). `/tmp`, `/var/tmp`, `/run` y `/srv` son tmpfs; `/etc/ci-xeon` y `/var/lib/ci-xeon` también. Los sockets UNIX y los archivos legibles con nombre de secreto (`*.env`, `.env`, `*.key`, `*.pem`, `keys.txt`, `*credentials*`, `*secret*`, `*token*`) bajo `/etc`, `/var` y `/opt` se tapan con `/dev/null`. PID e IPC propios; `env -i`; `bwrap` por ruta fija `/usr/bin/bwrap`.
- **Sin red propia** (`--unshare-net`) y **Landlock + seccomp**: solo TCP saliente al 3128 del puente (sin DNS adentro), **sin bind TCP**, sin UDP/SCTP/raw/ICMP, sin `io_uring` y sin sockets UNIX abstractos.
- Lo único escribible fuera de tmpfs es el worktree (salvo lo de solo lectura de arriba), `$LD/claude-cfg` (con la copia de la credencial) y `$LD/senal`. La credencial del host **no** es escribible: no está montada.
- La única salida de red es puente → socket UNIX → proxy, hacia los destinos que fija `aislado.sh` y solo a IP globales.

**Límite real:** dentro del sandbox no se puede crear otro bwrap (el kernel niega el namespace anidado, comprobado el 6-dic), y los tests de `entorno-minimo.bats` lo necesitan. Por eso **el constructor no corre `bats`**: escribe, corre `bash -n` (y `shellcheck -x` en la fase B) y se detiene. Los `bats` los corre el coordinador fuera del sandbox, **después de revisar el diff** (abajo). Si en la fase B los tests no quedan en verde, el coordinador relanza la fase B una vez con la salida literal de `bats` agregada al final del prompt; si siguen en rojo, escribe `bloqueo.md` y el slug se detiene.

Comprobaciones del coordinador (`E=.superpowers/minimax/minimax-entorno-minimo-r3`). Todo `git` del coordinador en este slug lleva `-c core.fsmonitor=false`, y todo `git diff` además `--no-ext-diff --no-textconv`; antes del primer `git` de cada comprobación posterior, `sha256sum "$WT/.git"` debe ser igual al tomado antes de la fase (si no: `GIT ALTERADO`, se detiene):

  - Antes de cada fase:
    - hashes: `printf "%s  %s\n" 2cdf5950802500f8c13bca2075daba9e5a9ffb314335502e04b87af2f4e7d50f $E/aislado.sh caa10e9ee4b4011a6436932dc2a796e991d8caca08a9c3d6250a7415976cd988 $E/landlock.py 00e30b1929d019e82afc61d4eb2dec92329672bb846ecb339f8b6f49ac595245 $E/sonda.sh fb2b27a8c3b1f267ec01494f11fea8183d8b177787bb2bb03044a1975c75bb70 $E/proxy.py 43f730caa4c5c3a3a1878a9eaa54e0a862c82c7aa49622e90e776847f1207421 $E/puente.py cf767e3867bcfb1279ea5eb7cd56166de4f18304a9de5da05ac84f89737d8bb6 $E/consulta-proxy.py | sha256sum -c --strict`;
    - credencial del host: `C0=$(sha256sum < ~/.claude/.credentials.json)`;
    - sonda del sandbox, que debe imprimir exactamente `sandbox-ok`, `credencial-host-intacta` y `OK`, en ese orden (si no, el slug se detiene sin lanzar al constructor): `LP=$(mktemp -d -p ~/.cache); chmod 700 "$LP"; M="SONDA-$(od -An -N8 -tx8 /dev/urandom | tr -d ' ')"; env -u ANTHROPIC_BASE_URL -u ANTHROPIC_AUTH_TOKEN bash $E/aislado.sh "$PWD" "$LP" -- /bin/bash "$PWD/$E/sonda.sh" "$M"; if grep -qF "$M" ~/.claude/.credentials.json; then echo CREDENCIAL-HOST-ALTERADA; else echo credencial-host-intacta; fi; env -u ANTHROPIC_BASE_URL -u ANTHROPIC_AUTH_TOKEN bash $E/aislado.sh "$PWD" "$LP" -- "$HOME/.local/bin/claude" -p "Responde solo OK" --model sonnet --max-turns 1 </dev/null | tr -d '\r' | grep -qx OK && echo OK || echo CLAUDE-NO-RESPONDE; f="$LP/claude-cfg/.credentials.json"; if [ -f "$f" ] && [ ! -L "$f" ]; then shred -u -- "$f"; else rm -f -- "$f"; fi; rm -rf -- "${LP:?}"`; `H=$(git rev-parse HEAD); P=$(sha256sum < $E/plan.md); N=$(stat -c %s $E/verificacion.txt 2>/dev/null || echo 0); V=$(head -c $N $E/verificacion.txt 2>/dev/null | sha256sum); ID="$(basename "$PWD")-$(printf '%s' "$(realpath "$PWD")" | sha256sum | cut -c1-12)"; ST="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/$ID/minimax-entorno-minimo-r3"; NE=$(stat -c %s "$ST/verificacion.espejo" 2>/dev/null || echo 0); F=$(git status --porcelain --untracked-files=all --ignored | sort); SS=$( { find "$ST" -maxdepth 1 -type f ! -name verificacion.espejo ! -name verificar.lock ! -name '*.log' ! -name '*.tmp' -exec sha256sum {} + | sort; sha256sum $S/*.sh $S/../hooks/*.sh $(readlink -f $(command -v bats shellcheck jq red-team-fuzzer universal-pattern-detector) ~/bin/carga-segura) ~/.gitconfig 2>/dev/null; G=$(git rev-parse --path-format=absolute --git-common-dir); sha256sum "$G/config" $(git rev-parse --absolute-git-dir)/config.worktree 2>/dev/null; find "$G/hooks" -type f -exec sha256sum {} + | sort; git config --list --show-origin; } | sha256sum )`. En la fase B, `H` es `T1`. (Con la raíz en solo lectura y el HOME tapado, el constructor no alcanza ninguno de estos archivos; la huella es la segunda capa.)
  - Después de cada fase, **antes** de leer cualquier señal: `[ -z "$(find "$LD/senal" -mindepth 1 \( ! -type f -o -links +1 \) -print -quit)" ]` (si falla: `SEÑAL ALTERADA`, el slug se detiene sin leerla). Las señales se leen solo con `head -c 4096 --`. Un symlink en `$LD/senal` apuntando a un secreto del host lo volcaría al contexto del coordinador.
  - Después de cada fase, **antes** de cualquier `verificar.sh` o `bats`, en el shell del coordinador: `[ "$(stat -c %s $E/verificacion.txt 2>/dev/null || echo 0)" = "<N>" ]` y `[ "$(stat -c %s "$ST/verificacion.espejo" 2>/dev/null || echo 0)" = "<NE>" ]` (si falla: `EVIDENCIA ALTERADA`, el slug se detiene); la huella `SS` recalculada es igual (si no: `HUELLA DE HERRAMIENTAS CAMBIÓ`, el slug se detiene); y **el árbol cambió solo donde debía**: `git status --porcelain --untracked-files=all --ignored | sort` es igual a `<F>` más exactamente una línea ` M skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats` (fase A), o exactamente las dos líneas ` M skills/minimax-con-arquitecto-claude/scripts/entorno-minimo-landlock.py` y ` M skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh` (fase B), y ninguna línea nueva más (las señales `FASE_A_LISTA` y `bloqueo.md` ya no van al árbol: se leen en `$LD/senal`) (si no: `ARBOL INESPERADO`, el slug se detiene).
  - Luego el coordinador **lee el `git diff` completo** del único archivo cambiado (no el contenido reconstruido del log) y lo compara con el plan: en la fase A, solo se agregan em36, em36b, em36c, em37 y em38 al final del archivo; en la fase B, solo cambian `_entorno_minimo_herramientas` (Tarea 2), las dos líneas de `entorno-minimo-landlock.py` (Tarea 4) y el bloque de `resolv.conf` de `entorno-minimo.sh:354-361` (Tarea 5). **Excepciones permitidas, literales del plan:** em37 invoca `/usr/bin/python3 -I` sobre `entorno-minimo-landlock.py` con el `-c` de la Tarea 4, y em38 lee `readlink -f /etc/resolv.conf` y su directorio como dice la Tarea 5. Cualquier otra línea (lectura de rutas fuera del worktree, `/dev/tcp`, otros intérpretes, `curl`, `base64`, `eval`, escritura fuera de `$BATS_TEST_TMPDIR` y del `$HOME` de prueba `$BASE_EM/home` que crea el `setup` en `entorno-minimo.bats:15-17`) detiene el slug antes de ejecutar nada.
  - Después, con los valores expandidos como texto fijo: `bash $S/verificar.sh minimax-entorno-minimo-r3 <tarea> '[ "$(git rev-parse HEAD)" = "<H>" ] && [ "$(sha256sum < .superpowers/minimax/minimax-entorno-minimo-r3/plan.md)" = "<P>" ] && [ "$(head -c <N> .superpowers/minimax/minimax-entorno-minimo-r3/verificacion.txt | sha256sum)" = "<V>" ]'`.
  - **Log del constructor** (tercera capa, sin mostrar nunca resultados de herramientas): `jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use") | .name' "$LD/constructor-<A|B>.log" | sort -u` debe quedar dentro de {Bash, Read, Edit, Write, Glob, Grep, TodoWrite, ToolSearch} (otro nombre detiene el slug); y `jq -r '... select(.name=="Bash") | .input.command'` se lee completo (son pocas llamadas); y además, literal, `jq -r 'select(.type=="assistant") | .message.content[]? | select(.type=="tool_use") | [.name, (.input.command // .input.file_path // .input.path // .input.pattern // "")] | @tsv' "$LD/constructor-<A|B>.log"`, que cubre `Read`, `Grep`, `Glob`, `Edit` y `Write`: cualquier ruta a `.credentials.json` o fuera del worktree detiene el slug, salvo exactamente `touch /run/senal/FASE_A_LISTA` (fase A) y un `printf … > /run/senal/bloqueo.md` (fase B); cualquier otra ruta bajo `/run/` también lo detiene buscando lecturas fuera del worktree o `/proc/`. Como el sandbox ya esconde los secretos, una coincidencia detiene el slug y se avisa a César. Se le pide **rotar** la credencial de Claude si cualquier comando `Bash`, o cualquier `file_path`/`path`/`pattern`, contiene `.claude`, `.cred`, `/proc/` o un glob sobre `$HOME`. Además, si `sha256sum < ~/.claude/.credentials.json` difiere de `C0`, se avisa a César: con la copia efímera la diferencia solo puede ser un refresco del propio host, pero lo decide él.
  - `$LD` se borra siempre al terminar la revisión, literal: `f="$LD/claude-cfg/.credentials.json"; if [ -f "$f" ] && [ ! -L "$f" ]; then shred -u -- "$f"; else rm -f -- "$f"; fi; shred -u -- "$LD/constructor-<A|B>.log"; rm -rf -- "${LD:?}"`. Nunca `shred` sobre una ruta que el constructor pudo reemplazar por un symlink (`claude-cfg` es escribible desde adentro): `shred` seguiría el symlink y destruiría el destino en el host.

**Prompts literales** (el coordinador los escribe en `$LD` antes de lanzar):

`prompt-A.md`:

```
Eres el constructor del plan sellado .superpowers/minimax/minimax-entorno-minimo-r3/plan.md (léelo completo; el plan manda). FASE A, solo tests: agrega al final de skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats los tests em36, em36b y em36c tal como los describe la Tarea 1 em37 como lo describe la Tarea 4 y em38 como lo describe la Tarea 5 (descripciones literales @test "em36: …", @test "em36b: …", @test "em36c: …", @test "em37: …", @test "em38: …"). No toques ninguna otra línea ni otro archivo. Corre `bash -n skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats` (no corras bats: en este sandbox no hay bwrap; los corre el coordinador). Después crea el archivo vacío /run/senal/FASE_A_LISTA con `touch` y DETENTE. Sin commit, sin red salvo la de tu propia API, sin tocar nada fuera del worktree. Imprime `git status --short`.
```

`prompt-B.md`:

```
Eres el constructor del plan sellado .superpowers/minimax/minimax-entorno-minimo-r3/plan.md (léelo completo; el plan manda). Los tests ya están commiteados: NO los modifiques. FASE B: cambia solo la función _entorno_minimo_herramientas de skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh como dice la Tarea 2 (locales, arreglo montados, máscaras al final, p ya cubierto) las dos líneas de skills/minimax-con-arquitecto-claude/scripts/entorno-minimo-landlock.py que dice la Tarea 4 y el bloque de resolv.conf de entorno-minimo.sh que dice la Tarea 5. No toques ninguna otra línea ni otro archivo. Corre `bash -n` y `shellcheck -x` sobre entorno-minimo.sh y `python3 -I -c 'import ast,sys; ast.parse(open(sys.argv[1]).read())' skills/minimax-con-arquitecto-claude/scripts/entorno-minimo-landlock.py` (no uses py_compile: escribe __pycache__; no corras bats: en este sandbox no hay bwrap; los corre el coordinador). Si no puedes cumplir la Tarea 2 sin tocar otra cosa, escribe el motivo en /run/senal/bloqueo.md con printf y detente. Sin commit, sin red salvo la de tu propia API, sin tocar nada fuera del worktree. Imprime `git status --short` y `git diff --stat`.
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

**Orden literal de la Tarea 1 (coordinador):** (1) constructor A; (2) comprobaciones en el shell (tamaños `N`/`NE`, huella `SS`, `.git`, árbol `F`), lectura del `git diff` y revisión de `constructor-A.log`; (3) registro con `verificar.sh` de la comprobación posterior con `H=<base>`; (4) commit de T1; (5) árbol limpio, guarda em36c, calibración «Sin globales», los tres rojos de la Tarea 1, el rojo de em37 (Tarea 4) y el rojo de em38 (Tarea 5). En la fase B, el mismo orden con `H=<T1>`; luego los `bats` del filtro `^em3(6[bc]?|7|8):` fuera del sandbox (un relanzamiento como máximo si no están en verde; en el relanzamiento `F` es el tomado sobre el árbol limpio de `T1` antes del primer intento), y recién entonces el commit de `entorno-minimo.sh`.

**Commit de la Tarea 1** (coordinador, literal): `base=$(git rev-parse HEAD)`; `git -c core.fsmonitor=false commit --only -m "<mensaje en español>" -- skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats`; `T1=$(git rev-parse HEAD)`. Los comandos de la Tarea 2 usan esos valores expandidos como literales.

**Verificación de la Tarea 1** (la registra el coordinador, con los tests commiteados y antes de tocar `entorno-minimo.sh`):

- **Árbol limpio** (después del commit de los tests y antes de los rojos): `bash $S/verificar.sh minimax-entorno-minimo-r3 1 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`.
- **Guarda em36c en verde antes del arreglo:** `bash $S/verificar.sh minimax-entorno-minimo-r3 1 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36c:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx "1..1" && ! printf "%s\n" "$out" | grep -q "# skip"'`.
- Si la guarda em36c no sale 0, el coordinador escribe `bloqueo.md` con la salida literal y el plan se corrige y se vuelve a sellar (no se pasa a la fase B).
- **Calibración de «Sin globales» sobre el código sin cambiar** (después del commit de T1; debe salir 0, el coordinador ya lo probó contra el código actual el 6-dic con salida 0 y un control negativo con una global plantada que salió 1): `bash $S/verificar.sh minimax-entorno-minimo-r3 1 'bash -c "set -u; export LC_ALL=C; d=\$(mktemp -d); mkdir -p \$d/bin; ln -s \$(command -v bash) \$d/bin/bash; mkdir -p \$d/inst/bin; printf \"#!/bin/sh\\n\" > \$d/inst/bin/h; chmod +x \$d/inst/bin/h; HOME=\$d; PATH=\$d/inst/bin:\$d/bin:\$PATH; SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh; ENTORNO_MINIMO_HERRAMIENTAS=(h bash); a=\$(compgen -v | sort); _entorno_minimo_herramientas \$PATH >/dev/null; b=\$(compgen -v | sort); n=\$(comm -13 <(echo \"\$a\") <(echo \"\$b\") | grep -vxE \"a|BWRAP_MINIMO\"); rm -rf -- \${d:?}; [ -z \"\$n\" ] || { echo globales: \$n; exit 1; }"'`. Si falla, se agregan al `grep -vxE` solo los nombres dinámicos que aparezcan y se re-sella.
- **Rojos.** Cada uno exige su síntoma, así que un fallo por otra causa no cuenta:
  - `bash $S/verificar.sh minimax-entorno-minimo-r3 1 --rojo 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -qx "1..1" && printf "%s\n" "$out" | grep -q "make symlink"; }'`
  - `bash $S/verificar.sh minimax-entorno-minimo-r3 1 --rojo 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em36b:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -qx "1..1" && printf "%s\n" "$out" | grep -q "secreto-pkg" && ! printf "%s\n" "$out" | grep -q "make symlink"; }'`
  - `bash $S/verificar.sh minimax-entorno-minimo-r3 1 --rojo 'out="$(echo "1b62d38176421ef473628ae1cbb8cd898fe3344049e4be511120cafdbde04176  .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh" | sha256sum -c --strict && bash .superpowers/minimax/minimax-entorno-minimo-r3/humo.sh 3 2>&1)" ; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -q "make symlink"; }'`.

## Tarea 2: no se monta una herramienta que ya cubre otro montaje, y las máscaras van al final

Cualquier bandera auxiliar del bucle es `local` (o se usa `continue 2`): «Sin globales» ejercita las dos ramas, con `h` dentro de su propia raíz de instalación y `bash` fuera.

En `_entorno_minimo_herramientas` (`$K/scripts/entorno-minimo.sh:222-259`), únicos cambios:

- **Locales.** La línea 223 queda literal `local path_saneado="$1" t p r R x y m resto share="$HOME/.local/share"`, y la línea siguiente es `local -a montados=()` con dos espacios de sangría (igual que la línea 223), una sola vez. La biblioteca se carga con `source`: ninguna variable nueva puede quedar global.

- **Montajes registrados.** Se usa el arreglo `montados` declarado en **Locales**. Hoy hay tres sitios que agregan un `--ro-bind X X` de un directorio y, justo después, llaman a `_entorno_minimo_tapar_raiz X`: las líneas 236-237, 239-240 y 245-246. En los tres sitios la llamada a `_entorno_minimo_tapar_raiz X` se reemplaza por `montados+=("X")`. La rama `else` (línea 248, `--ro-bind "$r" "$r"` de un archivo suelto) **no** se registra en `montados`.
- **Máscaras después de todos los montajes.** Después del `for`, y antes del `return 0`, va `for x in "${montados[@]}"; do _entorno_minimo_tapar_raiz "$x"; done`, reutilizando `x`, que ya es `local` en la línea 223. Así ningún `--ro-bind` posterior tapa una máscara anterior. Sin este cambio pasaría lo siguiente en orden inverso: primero se monta `lib/node_modules/pkg` con su máscara de `.npmrc`; después, el `--ro-bind` de toda la instalación la oculta; y `tapar_raiz` de la instalación usa `-maxdepth 3` (`entorno-minimo.sh:214`), así que no llega a `lib/node_modules/pkg/.npmrc` (profundidad 4).
- **`p` ya cubierto.** La comprobación de `montados` envuelve únicamente el `if` de las líneas 250-256; las ramas de las líneas 231-249 (montaje de `r`, `R` o share y registro en `montados`) se ejecutan siempre, sin cambios. Antes de montar `p` (el bloque de las líneas 250-256), si para algún `m` de `montados` se cumple `_entorno_minimo_bajo "$p" "$m"`, no se agrega nada para él: ya es visible a través de ese montaje, sea archivo o symlink. Se compara solo la ruta literal `p`, sin resolverla: dentro de bwrap solo existe la ruta literal, y si `p` pasa por un symlink de directorio del host (por ejemplo `~/.nvm/current/bin/node`), hay que seguir creándola como hoy (`--symlink r p` o `--ro-bind p p`). La comprobación cubre los montajes hechos hasta ese momento. Comportamiento esperado, no requiere código: si una herramienta monta después un directorio que contiene un symlink ya creado, el `--ro-bind` posterior tapa el symlink sin error.

Los tests de la Tarea 1 no se modifican. **Commitea el coordinador** tras el trabajo del constructor: `git -c core.fsmonitor=false commit --only -- skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh skills/minimax-con-arquitecto-claude/scripts/entorno-minimo-landlock.py`, con mensaje en español. No se commitean `tests/`, `humo.sh` ni `verificacion.txt`.

**Verificación de la Tarea 2** (la registra el coordinador; `<T1>` es el hash del commit de la Tarea 1 y `<base>` el `HEAD` antes de ese commit):

- **Árbol limpio** (después del commit de `entorno-minimo.sh` y antes del verde): `bash $S/verificar.sh minimax-entorno-minimo-r3 2 '[ -z "$(git status --porcelain --untracked-files=all)" ]'`.
- **Tests intactos:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 '[ -z "$(git diff --stat <T1>..HEAD -- skills/minimax-con-arquitecto-claude/tests/)" ]'`
- **Rutas permitidas:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 '[ "$(git diff --name-only <base>..HEAD | sort | paste -sd,)" = "skills/minimax-con-arquitecto-claude/scripts/entorno-minimo-landlock.py,skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh,skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats" ]'`

- **Verde:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em3(6[bc]?|7|8):" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx "1..5" && ! printf "%s\n" "$out" | grep -q "# skip"'`
- **Sin globales (sin depender de nombres), con una herramienta (bash enlazado bajo un HOME temporal) que recorre el `for` y la comprobación de `p`:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'bash -c "set -u; export LC_ALL=C; d=\$(mktemp -d); mkdir -p \$d/bin; ln -s \$(command -v bash) \$d/bin/bash; mkdir -p \$d/inst/bin; printf \"#!/bin/sh\\n\" > \$d/inst/bin/h; chmod +x \$d/inst/bin/h; HOME=\$d; PATH=\$d/inst/bin:\$d/bin:\$PATH; SCRIPT_DIR=skills/minimax-con-arquitecto-claude/scripts; source skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh; ENTORNO_MINIMO_HERRAMIENTAS=(h bash); a=\$(compgen -v | sort); _entorno_minimo_herramientas \$PATH >/dev/null; b=\$(compgen -v | sort); n=\$(comm -13 <(echo \"\$a\") <(echo \"\$b\") | grep -vxE \"a|BWRAP_MINIMO\"); rm -rf -- \${d:?}; [ -z \"\$n\" ] || { echo globales: \$n; exit 1; }"'`
- **Una sola declaración del arreglo:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 '[ "$(grep -cxF "  local -a montados=()" skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh)" = 1 ]'`
- **shellcheck:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh'`
- **Sintaxis de Python:** `bash $S/verificar.sh minimax-entorno-minimo-r3 2 'python3 -I -c "import ast,sys; ast.parse(open(sys.argv[1]).read())" skills/minimax-con-arquitecto-claude/scripts/entorno-minimo-landlock.py'`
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

## Tarea 4: Landlock de producción bloquea bind TCP

`$K/scripts/entorno-minimo-landlock.py` maneja solo `LANDLOCK_ACCESS_NET_CONNECT_TCP` en `handled_access_net`, así que `bind()` TCP queda sin restricción dentro del entorno mínimo (crítica de Gemini, 6-dic). Único cambio: agregar `LANDLOCK_ACCESS_NET_BIND_TCP = 1` junto a la constante de CONNECT y usar `LANDLOCK_ACCESS_NET_BIND_TCP | LANDLOCK_ACCESS_NET_CONNECT_TCP` en `handled_access_net`, sin reglas de bind (ABI 6 lo soporta). Test **em37** al final de `entorno-minimo.bats`, `@test "em37: landlock niega bind TCP"`. Necesita el `setup` del archivo, que exige bwrap (`entorno-minimo.bats:36-40`), así que **lo corre el coordinador**, nunca el constructor:
- `run env ENTORNO_MINIMO_PUERTOS=443 /usr/bin/python3 -I "$BATS_TEST_DIRNAME/../scripts/entorno-minimo-landlock.py" /usr/bin/python3 -I -c 'import socket; socket.socket().bind(("127.0.0.1", 0))'`, seguido de `echo "$output"`;
- `[ "$status" -ne 0 ]` y `[[ "$output" == *PermissionError* ]]`;
- control: `run env ENTORNO_MINIMO_PUERTOS=443 /usr/bin/python3 -I "$BATS_TEST_DIRNAME/../scripts/entorno-minimo-landlock.py" /usr/bin/true` y `[ "$status" -eq 0 ]`.

em37 va en la fase A; el cambio de `entorno-minimo-landlock.py`, en la fase B.

**Efecto en producción, y por qué se acepta:** con este cambio, ningún constructor MiniMax puede hacer `bind()` TCP dentro del entorno mínimo. Un test de otro repo que abra un puerto local fallará adentro. Es el comportamiento buscado (crítica de Gemini del 6-dic), y la prueba de humo 3 no lo cubre. Antes de instalar, el coordinador avisa a Cerebro de este efecto en el mensaje del rango.

**Verificación de la Tarea 4:**
- Rojo, antes del arreglo (paso 5 de la fase A): `bash $S/verificar.sh minimax-entorno-minimo-r3 4 --rojo 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em37:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -qx "1..1" && ! printf "%s\n" "$out" | grep -q "# skip" && printf "%s\n" "$out" | grep -qF "\"\$status\" -ne 0"; }'`. El rojo cuenta solo si falla la aserción del bind.
- Verde, después: `bash $S/verificar.sh minimax-entorno-minimo-r3 4 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em37:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx "1..1" && ! printf "%s\n" "$out" | grep -q "# skip"'`.

## Tarea 5: el constructor no ve los sockets de resolved

`$K/scripts/entorno-minimo.sh:354-360` tapa `/run` y vuelve a montar el **directorio** de `resolv.conf` (`/run/systemd/resolve`), que tiene los sockets `io.systemd.Resolve` e `io.systemd.Resolve.Monitor` (pedido de Brain, 6-dic: revisar el hueco de `/run` en el constructor; `docker.sock` ya no se ve). Único cambio: montar el **archivo** (`--ro-bind "$t" "$t"`, con `[[ -f "$t" ]]`) en vez de `dirname`, y el comentario de `:354`. Test **em38** al final de `entorno-minimo.bats` (va en la fase A; necesita bwrap, lo corre el coordinador): `@test "em38: el entorno mínimo solo ve el archivo de resolv.conf en /run"`.
- Con `skip` solo si `readlink -f /etc/resolv.conf` no está bajo `/run`. En este host sí lo está (`/run/systemd/resolve/stub-resolv.conf`); si cambiara, el coordinador escribe `bloqueo.md` en vez de dar la Tarea 5 por buena.
- Sonda, con el mismo helper que em36: `sonda "t=\$(readlink -f /etc/resolv.conf); ls -A \"\$(dirname \"\$t\")\"; test -f \"\$t\" && echo resolv-ok; echo dentro-ok"`, seguida de `echo "$output"`.
- Aserciones: `[ "$status" -eq 0 ]`, `[[ "$output" == *dentro-ok* ]]`, `[[ "$output" == *resolv-ok* ]]` y `[[ "$output" != *io.systemd.Resolve* ]]`.

**Verificación de la Tarea 5:**
- Rojo, antes del arreglo (paso 5 de la fase A): `bash $S/verificar.sh minimax-entorno-minimo-r3 5 --rojo 'out="$(env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em38:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && printf "%s\n" "$out" | grep -qx "1..1" && ! printf "%s\n" "$out" | grep -q "# skip" && printf "%s\n" "$out" | grep -qF "io.systemd.Resolve"; }'`. El rojo cuenta solo si se ven los sockets.
- Verde, después: el mismo comando sin `--rojo` y con la condición `[ $rc -eq 0 ] && printf "%s\n" "$out" | grep -qx "1..1" && ! printf "%s\n" "$out" | grep -q "# skip"`.

## Verificación final

- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'env -u ENTORNO_MINIMO_PERMITIR_SKIP ~/bin/carga-segura entorno-minimo-r3-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh minimax-entorno-minimo-r3 final 'universal-pattern-detector --with-semgrep .'`

El coordinador registra todas las verificaciones y corre todos los `bats`. El constructor no corre `verificar.sh`, `carga-segura`, `humo.sh` ni `bats`; solo `bash -n` y, en la fase B, `shellcheck -x` del script. Nunca exporta `ENTORNO_MINIMO_PERMITIR_SKIP`.

Los commits del coordinador usan `git -c core.fsmonitor=false commit --only`, **sin** `core.hooksPath=/dev/null`: apagar los hooks equivale a `--no-verify`, prohibido (decisión de Brain del 3-dic). La integridad de los hooks la cubre `SS`.

## Revisión

- **Sin Claude Max** (César, 9-dic): ni críticas ni revisiones con Claude por suscripción.
- Revisa Codex desde el 10-dic: `ARQUITECTO_CADENA=codex bash $S/claude-arquitecto.sh revisar minimax-entorno-minimo-r3`. Es zona sensible, así que su aprobación queda provisional.
- La confirmación de otra casa la da Gemini por agy2, **fuera del arnés** (Gemini nunca por el arnés):
  - `AGY2_MODEL=gemini-4-carbon-high flock ~/.cache/agy1.turno bash ~/Dev/reports/personal/herramientas/agy2.sh …`, con el diff `<base>..HEAD`, este plan, `verificacion.txt` y los v6 del lanzador (con `proxy.py`, `puente.py` y `consulta-proxy.py`);
  - su veredicto se registra en `confirmacion-gemini.md` del slug.
- Si Codex no tiene cuota, revisa Gemini por agy2, y la confirmación queda pendiente hasta que Codex vuelva.
- El veto a `minimax-construye.sh` se levanta en este slug solo con la revisión aprobada y confirmada, y con las pruebas de humo 2, 3 y 4 en verde en `verificacion.txt` (la 1 en verde o pendiente por saldo según la sonda). La instalación en `~/.config-claude` (de donde la toma `$S`) la hace Cerebro con el rango aprobado, fuera de este slug.

## Fuera de alcance

- Cualquier función, script o test que no nombren las Tareas 1 a 5. Las Tareas 4 (`entorno-minimo-landlock.py` y em37) y 5 (bloque de `resolv.conf` y em38) **sí** están dentro.
- Negar UDP en el Landlock de **producción** (`entorno-minimo-landlock.py`): aquí solo lo hace el lanzador `landlock.py` v4. Va en su propio slug, `entorno-minimo-sin-udp`, con su test.
- Corregir los comandos de `minimax-entorno-minimo/plan.md:365` y `:371`: ese plan está sellado. Las pruebas de humo válidas son las de este slug.
- Comportamiento aceptado: como todas las máscaras se aplican al final, si `_entorno_minimo_tapar_raiz` monta un `--tmpfs` sobre un directorio que coincide con `credentials*` y ese directorio contiene la `p` o la `R` de una herramienta, esa herramienta queda inaccesible dentro del entorno. Antes, un montaje posterior la volvía a mostrar. Es el lado seguro; la prueba de humo 3 lo detectaría con `falta <t>`. Un aviso por stderr queda para otro slug.
- Los vectores de credenciales de git pendientes (`entorno-minimo-git-credenciales`).
- El límite `-maxdepth 3` de `_entorno_minimo_tapar_raiz` (`entorno-minimo.sh:214`). Una raíz como una instalación de nvm deja visible el `.npmrc` de un paquete que no es herramienta, por ejemplo `lib/node_modules/otro/.npmrc`, a profundidad 4. Ese hueco ya existía antes de este slug y no lo introduce este cambio. Va en su propio slug, `entorno-minimo-mascaras-profundas`, con un test sobre `otro/.npmrc`.

## Crítica de Opus por agy2 sobre la v18 (9-dic), aplicada completa en la v19 (`critica-opus-agy-v18.md`)

1. En la fase B se esperan dos archivos modificados (`entorno-minimo.sh` y `entorno-minimo-landlock.py`).
2. La revisión del diff admite literalmente em37, em38 y el bloque de la Tarea 5.
3. El commit, el árbol limpio y las rutas permitidas incluyen `entorno-minimo-landlock.py`, y la sintaxis del `.py` se comprueba con `ast.parse`.
4. El alcance es explícito: el efecto de la Tarea 4 en producción se declara y se avisa antes de instalar.
5. Los rojos de em37 y em38 van en el paso 5 de la fase A, y el filtro de la fase B es `^em3(6[bc]?|7|8):` con `1..5`.
6. em38 exige `dentro-ok` y `resolv-ok`. Sus verificaciones usan `env -u ENTORNO_MINIMO_PERMITIR_SKIP`, rechazan `# skip` y exigen el síntoma en rojo.
7. em37 lo corre el coordinador (necesita el `setup` con bwrap) y exige `PermissionError`.
8. La credencial entra como copia efímera y nunca se monta la del host. La sonda escribe una marca en la copia y se comprueba que la del host no la tiene. La regla de rotación se amplía.
9. Landlock + seccomp: solo TCP 443/53, DNS por TCP y sin UDP. Antes de cada fase se comprueban los puertos en escucha del host. La sonda prueba UDP, 127.0.0.1:80 y :443, el keyring (con `keyctl` y con el syscall directo) y el DNS. El keyring `@u` quedó visible en la sonda v4 y se corrigió negando `add_key`, `request_key` y `keyctl` con seccomp. Riesgo residual declarado: TCP 443/53 hacia la LAN y la tailnet.
10. La sonda v3 dio `sandbox-ok` y `OK` (César, 9-dic). La v4 se repite antes de la fase A y bloquea si falla.

## Crítica de Opus por agy2 sobre la v19 (9-dic), aplicada completa en la v20 (`critica-opus-agy-v19.md`)

La de Gemini dio 429: cuota individual, vuelve en unas 4 h.
1. La sonda del coordinador antes de cada fase ahora también corre `claude -p` dentro del sandbox y exige `OK`.
2. `shred` solo sobre un archivo regular que no sea symlink (si no, `rm -f`). Las señales se validan como archivos regulares sin enlaces antes de leerlas, y se leen con `head -c 4096`.
3. El log admite literalmente el `touch` y el `printf` de las señales en `/run/senal`; cualquier otra ruta bajo `/run/` detiene el slug.

## Crítica de Copilot cuenta 2 (GPT) sobre la v20 (9-dic), resuelta en la v21 con el proxy (`critica-copilot2-v20.md`)

1. Credencial legible por el constructor: inevitable con `claude` como constructor; con el proxy ya solo puede viajar a la API de su proveedor.
2. Exfiltración a destinos arbitrarios: cerrada. Landlock solo deja el puerto del proxy, y el proxy solo los destinos que fija el lanzador.
El proxy se probó suelto el 9-dic: `api.anthropic.com:443` da 200; `example.com:443`, `1.1.1.1:443` y `api.anthropic.com:80` dan 403; `GET` da 405; `curl` por el proxy llega a la API (404 de la raíz, es la API respondiendo).

## Crítica de Copilot cuenta 3 (GPT) sobre la v21 (9-dic), aplicada completa en la v22 (`critica-copilot3-v21.md`)

1. Landlock filtra por puerto, no por IP: el constructor podía conectar directo a cualquier IP en el puerto del proxy. Cerrado con `--unshare-net` y el puente por socket UNIX: adentro no hay ruta a ninguna IP.
2. `ANTHROPIC_BASE_URL` heredada fijaba el destino. Ahora su host tiene que estar en la lista fija `PROVEEDORES` de `aislado.sh`.
3. El proxy conectaba a la IP que resolviera el nombre. Ahora solo conecta a IP globales; si no, 403.
Probado suelto el 9-dic (bwrap `--unshare-net` + puente + proxy, sin `claude`): `api.anthropic.com:443` 200; `example.com:443`, `1.1.1.1:443` y `localhost:443` (permitido, pero no global) 403; conexión directa a 1.1.1.1:3128 cerrada; `curl` por el puente llega a la API (404 de la raíz); interfaces adentro: `['lo']`.

## Crítica de Copilot cuenta 3 (GPT) sobre la v22 (9-dic), resuelta en la v23 (`critica-copilot3-v22.md`)

1. `ANTHROPIC_BASE_URL` heredada podía cambiar el proveedor: en este slug el coordinador la quita con `env -u` en las tres invocaciones. `PROVEEDORES` queda para constructores MiniMax futuros.
2. DNS del host envenenado hacia una IP pública: declarado fuera del modelo de amenaza (el sandbox no puede tocar ese DNS). No se aplica.

PLAN_LISTO
