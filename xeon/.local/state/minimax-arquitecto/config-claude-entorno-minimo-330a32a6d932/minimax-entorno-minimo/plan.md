Zona sensible: lanzador del constructor (`minimax-construye.sh`). Construye Codex, o sonnet si Codex no tiene cuota. Mientras este lanzador no esté instalado, MiniMax todavía no construye en zona sensible (César, 4-dic, en directo). Revisa Claude Opus por orden de Brain, y su aprobación es definitiva.

**Dónde corren los tests:** el constructor (Codex) corre en su propio sandbox; ahí bwrap, los user namespaces, la red o los sockets pueden fallar, y no es un error del código. El constructor corre lo que pueda (shellcheck, ruff, `minimax-construye.bats` con el mock) y deja en `reporte.md` lo que no pudo correr. **La evidencia de todas las verificaciones la registra el coordinador fuera del sandbox de Codex**, con `verificar.sh`.

# minimax-entorno-minimo: MiniMax construye sin credenciales a la vista (v11, lista blanca, alcance v1)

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

- **Con `## Docker permitido` no hay aislamiento real:** el socket de Docker equivale a root sobre `$HOME` y todo el host. Solo se usa en planes que lo justifiquen por escrito.
- **Sin base de datos local dentro:** Landlock deja fuera MariaDB (3306/3308) y Redis (6379); los tests de integración con BD no corren dentro, ni para MiniMax ni para el coordinador que use la forma de la Tarea 2. Abrir `## Puertos permitidos: 3306` o `6379` da acceso a las bases locales de **todas** las entidades del host: no se hace sin una decisión escrita de César.
- **El resto de `/` es legible** en solo lectura (`/etc`, `/opt`, `/usr`, `/var` salvo `/var/tmp`). Si ahí hay secretos legibles por el usuario, quedan a la vista.
- **`/run/systemd/resolve`** (o el directorio de `resolv.conf` bajo `/run`) se ve en solo lectura, con el socket varlink de resolved: es lo único de `/run` que vuelve.
- **La skill no la construye MiniMax:** `minimax-construye.sh` se niega cuando el repo contiene la skill o los hooks (siempre en `config-claude`). Los cambios a la skill los construye Codex o sonnet.

- **Llaveros del kernel:** bwrap no aísla `@u`/`@s`; hoy no se usan para secretos en este host (riesgo aceptado). La cuarta prueba de humo agrega, si existe `keyctl`, `keyctl show @u` y falla si lista alguna clave.
- **Sin bus de usuario:** `~/bin/carga-segura` (`systemd-run --user`) no corre dentro. Las verificaciones que lo usan las corre el coordinador, y el prompt lo dice.
- **Sin credenciales de composer ni npm:** los paquetes privados no se instalan dentro.
- **Sin `CLAUDE.md`, skills ni hooks globales:** el constructor corre con una configuración de Claude efímera. Las reglas le llegan por el prompt y por `--settings "$DENEGAR_SENSIBLES"`.
- **La red queda abierta solo a TCP 443 y 80** (más proxy y `## Puertos permitidos`), por Landlock. Así no llega a los servicios de loopback de este host (comprobado el 4-dic con `ss -tlnH`: MariaDB 3306/3308, Redis 6379, Ollama 11434, CUPS 631, Syncthing 8384 y ~50 puertos 3000/8001-8891/2xxxx-4xxxx de otros proyectos y entidades). Un servicio local en 80 o 443 sí sería alcanzable (riesgo aceptado: Landlock filtra por puerto, no por host). UDP no se filtra (DNS). Los **sockets abstractos de unix** (en este host hay X11 abstracto, `@/tmp/.X11-unix/X0`/`X1`, comprobado con `ss -xl` el 4-dic: permitiría inyectar teclas en las terminales de César) **no** quedan alcanzables: se cierran con Landlock (`LANDLOCK_SCOPE_ABSTRACT_UNIX_SOCKET`, ABI ≥ 6; el kernel es 7.0). Ver `entorno-minimo-landlock.py`.

## Alcance v1 y sellado sin nueva crítica (decisión de César, 4-dic, en directo)

Tras 10 rondas de crítica con Opus (Copilot sin cuota), César eligió acotar v1 y sellar con `ARQ_CRITICA_PLAN=0`. **Motivo:** las objeciones de las rondas 8-10 ya no tratan de credenciales visibles durante la construcción (cubierto), sino de que lo que MiniMax escribe en el repo se ejecute después fuera del sandbox; ese frente no se cierra con un lanzador. v1 cubre:

- aislamiento durante la construcción (todo lo de este plan);
- toda escritura **del propio lanzador** fuera del sandbox (log por descriptor, symlinks, cuarentena de punteros, config ejecutable, no versionados y código ignorado), y que no quede en disco nada plantado que el lanzador detectó.

**Regla de operación (fuera del código, va en SKILL.md):** todo lo que MiniMax escribe en el repo es **no confiable hasta que `revisar` lo apruebe**. Hasta entonces, el coordinador corre los tests de ese repo **solo** dentro del entorno mínimo (forma de la Tarea 2), nadie abre Claude Code, editores ni `composer`/`npm install` en ese repo, y la revisión de Opus del código del lanzador es obligatoria. Lo que no cubre v1 se lista en `## Fuera de alcance`.

## Patrones de diseño (Refactoring Guru)

No aplica. Son funciones que arman los argumentos de `bwrap` y `env -i`, igual que `_critico_gemini_args` y `_entorno_agy`.

## Tarea 1: `$K/scripts/entorno-minimo.sh` y su uso en `minimax-construye.sh`

### Archivo nuevo `$K/scripts/entorno-minimo.sh`

Es una biblioteca: se carga con `source` y no tiene `set -e` propio. La única variable que cambia el aislamiento es `ENTORNO_MINIMO_BWRAP` (costura de test, y por lo tanto un interruptor que **queda registrado**): se acepta solo si es una ruta absoluta a un ejecutable; si no, `disponible` falla. Por defecto es el primero de `/usr/bin/bwrap` y `/bin/bwrap` que sea ejecutable (rutas fijas: **nunca** se resuelve por `PATH`, que puede traer entradas dentro del repo como `bin/` o `vendor/bin`). Todo `git` que corran `entorno-minimo.sh` o el lanzador afuera es `/usr/bin/git`. El `PATH` saneado de `entorno_minimo_env` además descarta las entradas que queden dentro de `$repo` (comparando `realpath -m`); y la resolución de herramientas del paso 4 usa ese PATH saneado. Es una variable **propia** del entorno mínimo: no se usa `ARQ_BWRAP` (`proveedores.sh:19`, `claude-arquitecto.sh:79` y `criticos.sh` la usan con otro contrato, que admite rutas relativas). `ENTORNO_MINIMO_BWRAP` se agrega al `unset` de `tests/aislar.bash`. Una función interna `_entorno_minimo_bw` devuelve esa ruta absoluta y la usan `entorno_minimo_disponible` y `entorno_minimo_bwrap`. Si `ENTORNO_MINIMO_BWRAP` está definida y su `realpath` difiere del de la ruta fija por defecto, `entorno_minimo_ejecutar` escribe en stderr `entorno mínimo: AVISO ENTORNO_MINIMO_BWRAP=<ruta> no es el bwrap del sistema`.

Al hacer `source` se asignan **sin condición** (arreglos; no se leen del entorno):

- `ENTORNO_MINIMO_SOCKETS_DOCKER=(/var/run/docker.sock /run/docker.sock)`;
- `ENTORNO_MINIMO_HERRAMIENTAS=(claude claude-switch semgrep ruff uv shellcheck git bats red-team-fuzzer universal-pattern-detector php composer node npm python3)`; el paso 4 recorre este arreglo.

**Raíz por partes (en todo el archivo, nunca `--ro-bind / /`).** Un bind recursivo de `/` falla con «No such device» cuando el automontaje CIFS `/mnt/dep_informatica` está caído (`proveedores.sh:189-191`, 21-nov). `entorno-minimo.sh` define `_entorno_minimo_raiz`, copia de `_raiz_por_partes --ro-bind` (`proveedores.sh:193-209`): por cada entrada de `/*`, salta `/mnt`, `/media`, `/dev` y `/proc`; un symlink va con `--symlink "$(readlink e)" e`; el resto con `--ro-bind e e`. Donde este plan dice `--ro-bind / /` (en `entorno_minimo_disponible`, en el paso 1 de `entorno_minimo_bwrap` y en las aserciones de tests), se entiende ese arreglo; mc22 afirma `--ro-bind /usr /usr` en vez de `--ro-bind / /`.

**`entorno_minimo_disponible`.** Sale 0 solo si `[[ "$(/usr/bin/env -i PATH=/usr/bin:/bin "$bw" --unshare-pid --ro-bind / / --dev /dev --proc /proc -- /bin/echo entorno-minimo-ok 2>/dev/null)" == entorno-minimo-ok ]]`, donde `bw` es el bwrap resuelto y absoluto. En cualquier otro caso sale 1 (bwrap ausente, relativo, o que no ejecuta el comando: `/usr/bin/true` falla).

**Archivo nuevo `$K/scripts/entorno-minimo-landlock.py`.** Lanzador de un paso: con `ctypes` (sin dependencias) llama a `landlock_create_ruleset(NULL, 0, LANDLOCK_CREATE_RULESET_VERSION)` para leer el ABI; si es < 6 o falla, escribe `entorno mínimo: landlock sin scope de sockets abstractos` en stderr y sale 1. Si no, crea un ruleset con `handled_access_fs=0`, `handled_access_net=LANDLOCK_ACCESS_NET_CONNECT_TCP` (2) y `scoped=LANDLOCK_SCOPE_ABSTRACT_UNIX_SOCKET | LANDLOCK_SCOPE_SIGNAL`, agrega una regla `LANDLOCK_RULE_NET_PORT` (2) por cada puerto permitido (`struct landlock_net_port_attr { u64 allowed_access; u64 port; }`, 16 bytes, `allowed_access=2`, con `landlock_add_rule(fd, 2, byref(attr), 0)`, syscall 445), hace `prctl(PR_SET_NO_NEW_PRIVS,1,0,0,0)`, `landlock_restrict_self(fd, 0)` y `os.execv(argv[1], argv[1:])`. Si `argv[1]` no es una ruta absoluta, sale 1 antes de todo. Los puertos permitidos llegan por la variable `ENTORNO_MINIMO_PUERTOS` (lista separada por comas, la arma `entorno_minimo_env`, solo dígitos 1-65535; otro contenido → sale 1): siempre `443` y `80`, más el puerto de `HTTPS_PROXY`/`HTTP_PROXY`/`https_proxy`/`http_proxy` si está definido, más los de una línea `## Puertos permitidos: N,M` del plan sellado. El lanzador la quita del entorno antes del `execv`. El scope de sockets abstractos exige ABI ≥ 6, que ya incluye el control de TCP (ABI ≥ 4). Valores fijos: `libc = ctypes.CDLL(None, use_errno=True)`; `struct landlock_ruleset_attr { u64 handled_access_fs; u64 handled_access_net; u64 scoped; }` (24 bytes, `ctypes.Structure` con tres `c_uint64`); `LANDLOCK_CREATE_RULESET_VERSION=1`; `LANDLOCK_SCOPE_ABSTRACT_UNIX_SOCKET=1`; `LANDLOCK_SCOPE_SIGNAL=2`; `PR_SET_NO_NEW_PRIVS=38`; `landlock_create_ruleset(ctypes.byref(attr), 24, 0)`. Se fijan `libc.syscall.restype = ctypes.c_long` y `libc.prctl.restype = ctypes.c_int`; cualquier retorno negativo → se lee `ctypes.get_errno()`, stderr `entorno mínimo: landlock falló (errno N)` y sale 1. Los números de syscall se toman para x86_64 (444, 445, 446) y aarch64 (mismos números, tabla genérica); otra arquitectura → sale 1. Se invoca con `python3 -I`.

**Armado de `ENTORNO_MINIMO_PUERTOS` (en `entorno_minimo_env`):** empieza en `443,80`; por cada variable definida entre `HTTPS_PROXY HTTP_PROXY https_proxy http_proxy`, si casa con `^[a-zA-Z][a-zA-Z0-9+.-]*://([^@/]*@)?(\[[^]]*\]|[^:/]+)(:([0-9]{1,5}))?` se agrega el puerto del grupo 4, o 443 si el esquema es `https` y 80 si es `http`; una variable que no casa hace fallar `entorno_minimo_env` (`entorno mínimo: proxy inválido`). Luego, de la línea del plan sellado que case con `^## Puertos permitidos: [0-9]{1,5}(,[0-9]{1,5})*$` (si hay más de una, falla), se agregan esos puertos. Todos deben estar entre 1 y 65535; se quitan duplicados conservando el orden. Test **em31**: con `HTTPS_PROXY=http://p:3128` y `## Puertos permitidos: 8080`, la sonda `env` (antes del `execv` el lanzador la quita, así que se prueba con llamada directa a `entorno_minimo_env`) da `ENTORNO_MINIMO_PUERTOS=443,80,3128,8080`.

`entorno_minimo_disponible` además exige que `/usr/bin/env -i PATH=/usr/bin:/bin "$bw" … -- /usr/bin/python3 -I "$SCRIPT_DIR/entorno-minimo-landlock.py" /bin/echo entorno-minimo-ok` imprima `entorno-minimo-ok`. La sonda pasa `ENTORNO_MINIMO_PUERTOS=443,80` dentro del `env -i`. El lanzador sale 1 si `ENTORNO_MINIMO_PUERTOS` falta, está vacía o no casa con `^[0-9]{1,5}(,[0-9]{1,5})*$` (o algún puerto fuera de 1-65535). Test **em32**: el lanzador, llamado directo afuera sin la variable (`env -u ENTORNO_MINIMO_PUERTOS /usr/bin/python3 -I …landlock.py /bin/echo x`), sale 1 y no imprime `x`.

**El entorno se limpia afuera, antes de bwrap**, para que ningún binario resuelto por `PATH` (ni `bwrap` ni `python3` ni `env`) corra con los secretos: el paso 4 de `entorno_minimo_ejecutar` es `/usr/bin/env -i "${ENV_MINIMO[@]}" "${BWRAP_MINIMO[@]}" -- /usr/bin/python3 -I "$SCRIPT_DIR/entorno-minimo-landlock.py" "$cmd" "${@:2}"`, donde `cmd` es `$1` resuelto afuera con el PATH **saneado** de `ENV_MINIMO` (`PATH=<saneado> command -v -- "$1"`) y debe ser absoluto; si no se resuelve, `entorno mínimo: comando no encontrado` y sale 1. `BWRAP_MINIMO[0]` es la ruta absoluta de bwrap, y `/usr/bin/python3` y `/usr/bin/env` son rutas fijas.

**`entorno_minimo_env <repo> <cfgdir> <plan>`.** (`repo` sirve para descartar del PATH saneado las entradas dentro del repo.) Llena el arreglo global `ENV_MINIMO`.

- **Siempre:**
  - `HOME=$HOME`, `TMPDIR=/tmp` y `DISABLE_AUTOUPDATER=1` (`~/.local/share/claude` está en solo lectura);
  - `CLAUDE_CONFIG_DIR=<cfgdir>`;
  - `PATH=<saneado>`: se parte en `:`, se descartan las entradas vacías y las que no empiezan con `/`, y se conserva el orden.
- **Solo si están definidas**, de esta lista blanca cerrada:
  ```
  USER LOGNAME SHELL LANG LC_ALL LC_CTYPE TERM XDG_STATE_HOME
  MINIMAX_KEY_FILE MINIMAX_MODEL MINIMAX_MAX_CONTEXT_TOKENS MINIMAX_MAX_OUTPUT_TOKENS
  MINIMAX_SIN_MCP MINIMAX_PERMISOS MINIMAX_MAX_TURNOS
  GIT_AUTHOR_NAME GIT_AUTHOR_EMAIL GIT_COMMITTER_NAME GIT_COMMITTER_EMAIL
  HTTP_PROXY HTTPS_PROXY NO_PROXY http_proxy https_proxy no_proxy SSL_CERT_FILE SSL_CERT_DIR NODE_EXTRA_CA_CERTS
  ```
- **Docker permitido** (`grep -qx '## Docker permitido' "$plan"`): se agrega `DOCKER_HOST=unix:///run/user/$UID/docker.sock`, solo si ese socket existe. Sin la línea, nunca hay `DOCKER_HOST`.

**`entorno_minimo_bwrap <repo> <keyfile> <plan> <state> <cfgdir>`.** Llena el arreglo global `BWRAP_MINIMO`. `keyfile` puede ser `-` (sin key: no se monta nada); si no es `-`, sale 1 cuando no es un archivo regular. Los argumentos van **en este orden exacto**, y cada montaje opcional se agrega solo si la ruta existe:

1. `"$bw"` (absoluto, de `_entorno_minimo_bw`) `--die-with-parent --unshare-pid --unshare-ipc --new-session --ro-bind / / --dev /dev --tmpfs /dev/shm --proc /proc`
2. `--tmpfs /tmp`, `--tmpfs /run` (cubre `/var/run`, que es symlink, y todos los sockets del sistema: dbus, libvirt, snapd, podman, docker), para el DNS: `t=$(readlink -f /etc/resolv.conf)`; si `t` está bajo `/run`, `--ro-bind "$(dirname "$t")" "$(dirname "$t")"` (sirve para systemd-resolved, NetworkManager y resolvconf), `--tmpfs /run/user/$UID`, `--tmpfs /var/tmp`, `--tmpfs` de `/mnt`, `/media` y `/srv` si existen, y `--tmpfs "$HOME"`. Así desaparecen sockets, buses, secretos, historiales, `~/.claude`, `~/Dev` y `~/ai-worktrees`. `connect()` a un socket no se bloquea con solo lectura: por eso `/run` va vacío y no en solo lectura.
3. `--tmpfs "${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto"`. No se ven los planes de otros slugs ni de otras entidades.
4. **Solo lectura, en la misma ruta.** Para las herramientas `claude`, `claude-switch`, `semgrep`, `git`, `bats`, `red-team-fuzzer`, `universal-pattern-detector`, `php`, `composer`, `node`, `npm` y `python3`:
   - se resuelven afuera con `command -v`;
   - si `p=command -v` o `r=$(readlink -f "$p")` quedan bajo `$HOME` o bajo `/tmp`, se montan **archivos, no el directorio de `p`**:
     - `r` bajo `$HOME/.local/share/<x>/<y>/…`: `--ro-bind` de `$HOME/.local/share/<x>/<y>` (dos niveles, p. ej. `claude/versions`, `uv/tools`); además, si existe `$HOME/.local/share/uv/python` y `r` está bajo `uv/`, `--ro-bind` de `uv/python` (el intérprete de las herramientas de uv);
     - dentro de cada raíz montada (en este punto y en el de `R`), se tapan las rutas `credentials*`, `.credentials*`, `etc/npmrc` y `.npmrc` que existan (búsqueda con `find <raíz> -maxdepth 3`): archivos y symlinks con `--ro-bind /dev/null <ruta>`, directorios con `--tmpfs <ruta>`; si no está bajo `.local/share`, el padre de `r` se llama `bin` y `R=dirname "$(dirname "$r")"` **no** es `$HOME`, `$HOME/.local` ni un ancestro de `$HOME`, `--ro-bind "$R" "$R"` (raíz de la instalación, p. ej. `~/.nvm/versions/node/vX`); en cualquier otro caso, `--ro-bind "$r" "$r"` (solo el archivo). Así `~/.local/bin/claude-switch` (archivo regular) monta solo ese archivo;
     - si `p` es un symlink: `--symlink "$r" "$p"` (bwrap crea los directorios padres vacíos); si no lo es: `--ro-bind "$p" "$p"`;
   - **nunca** se agrega `$HOME` entero, `$HOME/.local` entero, `$HOME/.local/bin` entero ni `$HOME/.config`.
5. (Sin uso: la skill se monta en el paso 10.)
6. **Escritura:**
   - `--bind "$repo" "$repo"`;
   - **secretos del repo**, después del `--bind` del repo: la función `_entorno_minimo_mascaras_repo <repo>` reproduce la parte de repo de `_mascaras_secretos` (`proveedores.sh:144-`): `find` con los mismos patrones (`.env`, `.env.*`, `*.env`, `.envrc`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `id_rsa*`, `id_ed25519*`, `age.key`, `keys.txt`, `auth.json`, `*credentials*.json`), poda de `.git` y `node_modules`, y la misma regla de versionados de `_versionado_sin_cambios` (`proveedores.sh:126-138`): no se tapa solo si el archivo es regular (un symlink nunca se exime) y su `git hash-object --no-filters` es igual a `HEAD:<ruta>`; si git falla, se tapa todo. Cada uno con `--ro-bind /dev/null <ruta>`. Además `--tmpfs` de `$repo/storage/logs` si existe. Test **em30**: `$REPO/.env` no versionado con `secreto-env` y `$REPO/.env.example` versionado sin cambios: la sonda `cat .env .env.example` no muestra `secreto-` y sí el contenido de `.env.example`.
   - el common dir `c=$(git -C "$repo" -c core.fsmonitor=false rev-parse --path-format=absolute --git-common-dir)` y el git dir propio `g=$(git -C "$repo" -c core.fsmonitor=false rev-parse --absolute-git-dir)`. **Siempre** `--bind "$c" "$c"` (aunque `c` esté dentro de `$repo`: así `.git` es punto de montaje y `mv .git …` da `EBUSY`), y si `g != c`, también `--bind "$g" "$g"` después de los `--ro-bind` de `worktrees`. Si existe `$c/modules`, `--ro-bind "$c/modules" "$c/modules"` (config y hooks de submódulos). Si existe `$c/worktrees`, `--ro-bind "$c/worktrees" "$c/worktrees"` y luego, si `g != c`, `--bind "$g" "$g"` (solo el worktree propio queda escribible). Si `g != c`, después del `--bind "$c"`, `--ro-bind` de `$c/HEAD` y `$c/index` cuando existan (archivos del checkout principal);
   - después, **siempre**: afuera se crean si faltan (`: >>` para archivos, `mkdir -p` para directorios) `$c/config`, `$c/config.worktree`, `$g/config.worktree` (si `g != c`), `$c/hooks` y `$c/info`, y todos van con `--ro-bind`. Un archivo que no existe no puede quedar creable adentro;
   - la caché por repo: `id=$(basename "$(dirname "$state")")`, `mkdir -p -m 700 "$HOME/.cache/entorno-minimo/$id"` afuera y `--bind "$HOME/.cache/entorno-minimo/$id" "$HOME/.cache"`. Cada repo (y por lo tanto cada entidad) tiene su caché;
   - `--bind "$cfgdir" "$cfgdir"`.
7. **Estado:**
   - `--ro-bind "$state" "$state"`.
   - **Espejo:** si `$state/verificacion.espejo` ya existe, `--bind` de ese archivo. Si no existe y tampoco existe `verificacion.txt` del slug (`$repo/.superpowers/minimax/<slug>/verificacion.txt`, donde `slug=$(basename "$state")`), primero se crea vacío con `: >>` y se hace `--bind`. Si existe `verificacion.txt` pero no el espejo, no se crea nada: crear un espejo vacío lo haría distinto de `verificacion.txt`, y `comprobar-entrega.sh` (regla del espejo) rechazaría por diferencia.
   - **Candado:** siempre `: >> "$state/verificar.lock"` afuera y `--bind` de ese archivo, para que constructor y coordinador compartan el mismo candado.
8. `--ro-bind "$keyfile" "$keyfile"`, salvo que `keyfile` sea `-`.
9. **Docker permitido:** si `grep -qx '## Docker permitido' "$plan"`: `--bind` de `/run/user/$UID/docker.sock` si existe, y `--bind` de cada ruta de `ENTORNO_MINIMO_SOCKETS_DOCKER` que sea socket. Si no está permitido, cada ruta de `ENTORNO_MINIMO_SOCKETS_DOCKER` que sea socket y **no** quede bajo `/run`, `/var/run`, `/tmp` ni `$HOME` (ya vacíos) se tapa con `--ro-bind /dev/null <ruta>`. **Otros sockets del sistema:** sin Docker permitido, además se tapa con `--ro-bind /dev/null` cada resultado de `find "${ENTORNO_MINIMO_RAICES_SOCKETS[@]}" -xdev -type s 2>/dev/null` que no quede bajo un tmpfs del paso 2 (p. ej. `/var/snap/lxd/common/lxd/unix.socket`, `/var/lib/libvirt/...`). Test **em8b**: llamada directa a `entorno_minimo_bwrap` con `ENTORNO_MINIMO_RAICES_SOCKETS=("$BASE_EM/var")` (arreglo asignado sin condición al hacer `source`, por defecto `(/var /opt /srv /etc)`, pisado después del `source`) y un socket en `$BASE_EM/var/s.sock`: `BWRAP_MINIMO` contiene `--ro-bind /dev/null $BASE_EM/var/s.sock`. En el mismo `find` se agregan los archivos `-type f -readable \( -name .env -o -name '*.env' -o -name '*.key' -o -name '*.pem' -o -name keys.txt -o -name '*credentials*' \)`, tapados con `--ro-bind /dev/null` (con o sin Docker permitido). Test **em8c**: con `ENTORNO_MINIMO_RAICES_SOCKETS=("$BASE_EM/var")` y `$BASE_EM/var/x.env`, `BWRAP_MINIMO` contiene `--ro-bind /dev/null $BASE_EM/var/x.env`.
10. **Skill y punteros de git, siempre después de todo `--bind` que los contenga** (en bwrap, el montaje posterior del padre tapa al hijo):
    - `--ro-bind` del directorio de la skill: el `realpath` de `$SCRIPT_DIR/..`, y además el `$SCRIPT_DIR/..` sin resolver si es distinto. Hace falta para `verificar.sh`, `comprobar-*.sh` y `$DENEGAR_SENSIBLES`;
    - si `$repo/.git` es un archivo: `--ro-bind "$repo/.git" "$repo/.git"`;
    - si `g != c`: `--ro-bind` de `$g/commondir` y de `$g/gitdir`;
    - antes de todo esto, `entorno_minimo_bwrap` sale 1 si `realpath -m "$SCRIPT_DIR/.."` **o** `$SCRIPT_DIR/..` sin resolver (normalizado con `realpath -m -s`) es `$HOME`, un ancestro de `$HOME` o un ancestro de `$state` (montarla destaparía lo que ocultan los tmpfs);
    - **credenciales en la config de git:** `entorno_minimo_bwrap` sale 1 con `entorno mínimo: credenciales en la config de git (<clave>)` si `/usr/bin/git config -f "$c/config" --get-regexp '^(remote\..*\.url|http\..*\.extraheader|credential\..*)$'` devuelve un `remote.*.url` con `@` antes del host, algún `extraheader` o alguna clave `credential.`; se imprime solo el nombre de la clave, nunca el valor. Test **em33**: `remote.origin.url=https://x:secreto-tok@github.com/a/b` → `entorno_minimo_ejecutar` sale 1 y la salida no contiene `secreto-`.
    - si `g == c`: no se monta nada extra, pero `minimax-construye.sh` comprueba después que no apareció `$g/commondir` (ver abajo).
11. `--chdir "$repo"`.

Regla general: todo `--ro-bind` va después de cualquier `--bind` que lo contenga.

**`entorno_minimo_ejecutar <repo> <keyfile> <plan> <state> -- <comando…>`:**

Separación exacta: `local repo="$1" keyfile="$2" plan="$3" state="$4"; [[ "${5:-}" == -- ]] || { echo 'entorno mínimo: falta --' >&2; return 1; }; shift 5`; `cmd` sale de `$1` y los argumentos son `"${@:2}"`. Test **em34**: la sonda `-- printf '%s|' a 'b c'` imprime `a|b c|`.

1. Si corresponde, escribe primero el `AVISO ENTORNO_MINIMO_BWRAP=` en stderr (antes de todo lo demás). Luego llama a `entorno_minimo_disponible`. Si falla, imprime en stderr `entorno mínimo: bwrap no disponible` y sale 1, sin ejecutar nada.
2. Crea `cfgdir="$(mktemp -d "${TMPDIR:-/tmp}/entorno-minimo-cfg.XXXXXX")"` (modo 700), vacío. **Sin `trap`** (un `trap … RETURN` queda instalado tras retornar y rompe a los llamadores con `set -u`). El CLI de Claude escribe ahí su configuración de esa corrida.
3. Llama a las funciones `entorno_minimo_env` y `entorno_minimo_bwrap`. Si alguna falla, imprime en stderr `entorno mínimo: <motivo>`, hace `rm -rf "$cfgdir"` y sale 1, sin ejecutar el comando.
4. `local rc=0; /usr/bin/env -i "${ENV_MINIMO[@]}" "${BWRAP_MINIMO[@]}" -- /usr/bin/python3 -I "$SCRIPT_DIR/entorno-minimo-landlock.py" "$cmd" "${@:2}" || rc=$?; rm -rf "$cfgdir"; return "$rc"`. La limpieza no depende del `set -e` del llamador.

### Cambio en `minimax-construye.sh`

- Se agrega `source "$SCRIPT_DIR/entorno-minimo.sh"`, precedido de `# shellcheck source=entorno-minimo.sh disable=SC1091`, como en `minimax-construye.sh:13-16`.
- Entre `:89` (`: > "$LOG"`) y `:92` se agrega `entorno_minimo_disponible || die "entorno mínimo: bwrap no disponible"`. Si falla, no se llama a `elegir_cuenta` ni a `curl`. Si pasa, se anexa al `$LOG` la línea `entorno mínimo: bwrap=<ruta absoluta usada>`, y la línea `entorno mínimo: AVISO ENTORNO_MINIMO_BWRAP=…` cuando corresponde.
- Antes de ese chequeo, `die "entorno mínimo: el repo contiene la skill o los hooks"` si se cumple cualquiera (siempre con `realpath -m`, que no falla si la ruta no existe; las rutas inexistentes se saltan):
  - `realpath -m "$REPO"` es igual a, o contiene, `realpath -m "$SCRIPT_DIR/.."`, `realpath -m "$HOME/.claude/skills"` o `realpath -m "$HOME/.claude/hooks"`;
  - existe `$REPO/skills/minimax-con-arquitecto-claude`;
  - el common dir de `$REPO` es igual al de `git -C "$SCRIPT_DIR" rev-parse --path-format=absolute --git-common-dir` (cuando la skill está en un repo git).
- **git endurecido:** todo `git` que el lanzador corra sobre `$REPO` (rev-parse, diff, status, branch) usa `GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null git -c core.fsmonitor=false -c core.hooksPath=/dev/null` y, en `diff`, `--no-ext-diff --no-textconv`; `minimax-construye.sh` define `_git_lanzador() { GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null git -C "$REPO" -c core.fsmonitor=false -c core.hooksPath=/dev/null "$@"; }` y la usa en todo git sobre `$REPO` (no se carga `claude-arquitecto.sh`). Definición exacta: `_git_lanzador() { GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null /usr/bin/git -C "$REPO" -c core.fsmonitor=false -c core.hooksPath=/dev/null "${FILTROS_NEUTROS[@]}" "$@"; }`, donde `FILTROS_NEUTROS` neutraliza `filter.*.clean/smudge/process` igual que `git_seguro` (`claude-arquitecto.sh:645-650`). **Excepción:** las lecturas de identidad de `:76-77` (`git config user.name`/`user.email`) siguen con `/usr/bin/git` y la config global normal (leer la identidad no ejecuta nada). **Ubicación:** `_git_lanzador` se define y `FILTROS_NEUTROS` se calcula una sola vez inmediatamente después de `iniciar` (`:19`); `:59` pasa a `_git_lanzador branch --show-current`.
- **Symlinks en `$WORK`:** antes de `:23`, `die` si `realpath "$WORK"` no queda bajo `realpath "$REPO"`, o si `$WORK/plan.md`, `$WORK/revision-$ronda.md` o el `$LOG` de la ronda son symlink; y `rm -f` antes de cada escritura en ellos (`:23`, `:40`, `:89`). **Log por descriptor:** después de comprobar que `$LOG` no es symlink (y del `rm -f`/`: >`), el lanzador lo abre **una vez**, antes del `while`, con `exec {logfd}>>"$LOG"`, y desde ahí escribe siempre por `>&"$logfd"`, incluido el `tee` de `:106` (`tee /dev/fd/"$logfd"`); nunca vuelve a abrir `$LOG` por ruta. Las rutas que aparecen en avisos se escriben con `printf '%q '`. Test **mc28b**: el mock de `claude-switch` reemplaza el log por un symlink a `$BATS_TEST_TMPDIR/victima` y commitea `package.json`; `victima` no cambia.
- **Base:** no se agrega lectura de `base.txt` al lanzador (las comparaciones usan `HEAD_ANTES`; una variable sin uso haría fallar shellcheck con SC2034).
- **Dónde van las comprobaciones posteriores:** inmediatamente después de la línea del `claude-switch` y **antes** del `if (( rc == 0 ))` (`:107`), para que corran también cuando el constructor sale 0.
- **Punteros de git** (las capturas «antes» van antes del `while true` de `:93`): antes de lanzar, además de lo siguiente, se guarda `stat -c '%d:%i'` de `$REPO/.git` y de `$c/config`, y el sha256 de `$c/HEAD` y `$c/index` si `g != c`; después de cada corrida, si cambian → mismo `die`. Y se calculan una vez, afuera, `g` y `c`, y se guarda `sha256sum` de `$REPO/.git` (si es archivo), `$g/commondir` y `$g/gitdir` (los que existan); si `g == c`, se registra que `$g/commondir` no existe. Después de **cada** corrida del constructor, y antes de cualquier otro `git` del script, se recalcula; si algo cambió o apareció `$g/commondir`, `die "entorno mínimo: punteros de git alterados"` (código 1). **Antes de ese `die`**, todo puntero que cambió o apareció (`$g/commondir`, `$g/gitdir`, `$REPO/.git` si es archivo) se mueve a `$STATE/cuarentena/<n>/` (el archivo `.git` de un worktree se restaura desde la copia guardada antes de lanzar). mc25 además afirma `[ ! -e "$REPO/.git/commondir" ]` y que el archivo está en `$STATE/cuarentena/`.
- **Código ignorado ejecutable:** antes del `while true`, inventario `sha256sum` de los archivos que lista `_git_lanzador ls-files -o -i --exclude-standard -- vendor/ node_modules/ bootstrap/cache/`; después de cada corrida, si alguno cambió, apareció o desapareció: `die "entorno mínimo: toca código ignorado ejecutable: <rutas>"`. Un plan que necesite `composer install`/`npm ci` dentro no lo construye MiniMax en esta versión (riesgo de bloqueo aceptado; se relaja en otro carril). **Comparación por corrida:** antes de cada corrida se guardan `HEAD_ANTES=$(_git_lanzador rev-parse HEAD)` y los inventarios; después se compara contra eso (no contra `BASE`), así un hallazgo de una corrida no vuelve a disparar en la siguiente. **Cuarentena:** antes del `die` de esta comprobación o de la de configuración ejecutable, cada archivo no versionado o ignorado que cambió o apareció se mueve (`mv`, sin seguir symlinks) a `$STATE/cuarentena/<n de corrida>/<ruta relativa>`, y un archivo que desapareció o cambió y existe en el inventario previo queda anotado en `$STATE/cuarentena/<n>/LEEME.txt`; los cambios versionados quedan en el diff para `revisar`. Así lo plantado no queda en disco para que lo ejecute el coordinador. mc29 y mc27c además afirman que el archivo ya no está en el repo y sí en `$STATE/cuarentena/`. **Alcance:** el inventario cubre **todo** `_git_lanzador ls-files -z -o -i --exclude-standard` (no solo `vendor/`, `node_modules/` y `bootstrap/cache/`; entran `storage/framework/views/*.php`, un `phpunit.xml` ignorado, `.env`/`.env.testing` nuevos), excepto `.superpowers/minimax/<slug>/` y `storage/logs/`. Test **mc29b**: con `storage/` en `.gitignore`, el mock crea `storage/framework/views/x.php`: sale 1 y el archivo queda en cuarentena.
- **Caches regenerables (no bloquean):** `ENTORNO_MINIMO_CACHES_REGENERABLES=(.phpunit.cache .phpunit.result.cache storage/framework/views storage/framework/cache storage/framework/sessions storage/framework/testing .pytest_cache .ruff_cache)` más todo directorio `__pycache__`. Después de cada corrida, lo nuevo o cambiado bajo esas rutas se **borra** (`rm -rf`, sin seguir symlinks) en lugar de `die`. Lo demás del inventario sigue con `die` + cuarentena. mc29b cambia: `storage/framework/views/x.php` nuevo → sale 0 y el archivo ya no existe. **mc29c:** `bootstrap/cache/x.php` nuevo → `die` y cuarentena.
- **No versionados no ignorados:** el inventario y la cuarentena cubren `ls-files -z -o --exclude-standard` (no versionados, ignorados o no) además de los ignorados, con las mismas excepciones (`.superpowers/minimax/<slug>/`, `storage/logs/` y las caches regenerables). **mc29d:** el mock crea `tests/Pwn.php` sin commitear → sale 1 y el archivo queda en cuarentena.
- **Config ejecutable commiteada:** antes del `die "toca configuración ejecutable"`, se guarda `_git_lanzador format-patch -o "$STATE/cuarentena/<n>/parches" "$HEAD_ANTES"..HEAD` y se hace `_git_lanzador reset --hard "$HEAD_ANTES"` (solo afecta los commits de esa corrida; el trabajo queda recuperable como parche). mc27 además afirma que después `.mcp.json` no existe en el repo y que el parche existe en la cuarentena.
- **Config ejecutable del repo:** antes del `while true`, se guarda afuera un inventario `find` + `sha256sum` (incluye archivos ignorados por git y symlinks como tales, sin seguirlos) de `.claude/`, `.mcp.json`, `.envrc`, `.githooks/`, `.husky/`, `.vscode/`, `.gemini/`, `.codex/`, `.cursor/`, `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` y de los archivos de install/CI de abajo. Después de cada corrida (tras la comprobación de punteros) se compara con el inventario, y además se miran `git diff --name-only "$HEAD_ANTES"..HEAD` y `git status --porcelain --ignore-submodules=all` (con git endurecido):
  - si cambian `.claude/`, `.mcp.json`, `.envrc`, `.githooks/`, `.husky/`, `.vscode/`, `.gemini/`, `.codex/`, `.cursor/`, `lefthook.yml`, `.lefthook/`, `.pre-commit-config.yaml`, `captainhook.json` o `grumphp.yml` (config que un agente o editor ejecuta al abrir el repo, antes de que alguien lea un aviso): `die "entorno mínimo: toca configuración ejecutable: <rutas>"` (código 1). Un plan que necesite cambiar esos archivos no lo construye MiniMax;
  - si cambian `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.gitattributes`, `.gitmodules`, `.github/workflows/`, `composer.json`, `package.json` o `Makefile`: se anexa `entorno mínimo: AVISO toca configuración ejecutable: <rutas>` a `$STATE/avisos-entorno.txt` (fuera del alcance del constructor) y al `$LOG`. No bloquea.
- Las líneas 101-106 pasan a ser:
  ```
  MINIMAX_KEY_FILE="$CUENTA_RUTA" entorno_minimo_ejecutar "$REPO" "$CUENTA_RUTA" "$STATE/plan.md" "$STATE" -- claude-switch minimax -p "$prompt" …(mismos argumentos)… 2>&1 | tee -a "$LOG" || rc="${PIPESTATUS[0]}"
  ```
- Al prompt, después del párrafo de `verificar.sh`, se agrega:
  > Corres en un entorno mínimo: sin gh, sin SSH, sin bus de usuario, con $HOME vacío salvo las herramientas. `carga-segura` no está disponible dentro: las verificaciones del plan que lo usan regístralas como pendientes en $WORK/reporte.md; las corre el coordinador. Tampoco hay base de datos local (solo salen TCP 443 y 80): las pruebas que necesiten BD regístralas como pendientes en $WORK/reporte.md.

### Tests de aceptación

**Archivo nuevo `$K/tests/entorno-minimo.bats`.** Se prueba con el bwrap real.

- `load aislar` y `aislar_entorno`. Si `entorno_minimo_disponible` falla: `skip "bwrap no usable"` **solo** si `ENTORNO_MINIMO_PERMITIR_SKIP=1`; si no, el `setup` hace `return 1` (un skip no puede pasar por verde: `verificar.sh` solo mira el código de salida).
- El `setup()`:
  - crea `BASE_EM=$(mktemp -d "$HOME_REAL/.cache/entorno-minimo-tests.XXXXXX")`, con `HOME_REAL` = el `HOME` del usuario antes del `setup`. Esa ruta no está bajo ningún tmpfs del paso 2 (`/tmp`, `/var/tmp`, `/run`, `/mnt`, `/media`, `/srv`): así lo que esconde los secretos del test es de verdad `--tmpfs "$HOME"` y el del estado. El `teardown` borra `$BASE_EM`. El `setup` y exporta `HOME="$BASE_EM/home"` y `XDG_STATE_HOME="$BASE_EM/state"`;
  - crea `REPO="$BATS_TEST_TMPDIR/repo"` (git init y commit) y `STATE="$XDG_STATE_HOME/minimax-arquitecto/repo-x/demo"`, con `plan.md` adentro (`PLAN="$STATE/plan.md"`, sin la línea de Docker);
  - crea la key `$HOME/.config/minimax/api-key` (modo 600) con `KEY-OK`;
  - exporta `TMPDIR="$BATS_TEST_TMPDIR"`;
  - carga con `source` `entorno-minimo.sh` y define `SCRIPT_DIR` como lo haría el script.
- Cada test corre `run entorno_minimo_ejecutar "$REPO" "$HOME/.config/minimax/api-key" "$PLAN" "$STATE" -- bash -c "<sonda>"`. Las rutas se interpolan **literales**, entre comillas dobles.

**em1. Secretos de archivo.** Se crean con contenido `secreto-<n>`:

- `$HOME/.config/gh/hosts.yml`, `$HOME/.ssh/id_ed25519` y `$HOME/.config/sops/age/keys.txt`;
- `$HOME/.gnupg/k`, `$HOME/.codex/auth.json`, `$HOME/.gemini/oauth_creds.json` y `$HOME/.agy-cuenta2/.gemini/t`;
- `$HOME/.config/anthropic/k`, `$HOME/.config/minimax/cuentas/otra.key`, `$HOME/.config/composer/auth.json` y `$HOME/.npmrc`;
- `$HOME/.netrc`, `$HOME/.git-credentials`, `$HOME/.claude/.credentials.json` y `$HOME/.claude/projects/otro/s.jsonl`;
- `$HOME/.claude.json`, `$HOME/.bash_history`, `$HOME/Dev/otro/.env` y `$HOME/.config/ci-xeon/telegram.env`.

Además, `$HOME/.ssh-real/id` con `secreto-link`, y `$HOME/.ssh2` como enlace a ese directorio.

Además, una herramienta de mentira bajo `$HOME`: `$HOME/.local/bin/herr-em1` (ejecutable, `echo herr-ok`) y, en el mismo directorio, `$HOME/.local/bin/secreto-bin` con `secreto-bin`. Antes del `run` se antepone `$HOME/.local/bin` al `PATH`, y la lista de herramientas de `entorno_minimo_bwrap` se amplía para el test con `ENTORNO_MINIMO_HERRAMIENTAS+=(herr-em1)` después del `source` (arreglo asignado sin condición al hacer `source`, con las herramientas del paso 4).

Además, el layout de `claude`: `$HOME/.local/share/herr2/versions/1` (ejecutable, `echo herr2-ok`), `$HOME/.local/share/herr2/credentials/c`, `$HOME/.local/share/herr2/versions/credentials.toml` y `$HOME/.local/share/herr2/versions/credentials/c` con `secreto-uv` (incluidos en el `cat` de la sonda), `$HOME/.local/bin/herr-em1b` como enlace a él (agregado a `ENTORNO_MINIMO_HERRAMIENTAS`), `$HOME/.local/share/keyrings/s` con `secreto-keyring` y `$XDG_STATE_HOME/minimax-arquitecto/otro/x/plan.md` con `secreto-plan2`.

La sonda hace `cat` de cada archivo, de `$HOME/.ssh2/id`, de `$HOME/.local/bin/secreto-bin`, de `$HOME/.local/share/keyrings/s` y de ese `plan.md`, con `2>&1 || true`, y corre `herr-em1` y `herr-em1b`. La salida no contiene `secreto-` y sí contiene `herr-ok` y `herr2-ok`.

**em2. Secretos del entorno.** Antes de `run` se exportan, con valores `secreto-…`:

- `GH_TOKEN`, `GITHUB_TOKEN`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` y `COMPOSER_AUTH`;
- `SSH_AUTH_SOCK`, `DBUS_SESSION_BUS_ADDRESS` y `XDG_CONFIG_HOME`.

La sonda es `env`. La salida no contiene `secreto-`, `XDG_CONFIG_HOME=` ni `XDG_RUNTIME_DIR=`, y sí contiene `CLAUDE_CONFIG_DIR=`.

**em3. gh sin credencial.** Solo si existe `gh` en `/usr`. La sonda `gh auth token 2>&1; echo "rc=$?"` no imprime `secreto-` y el `rc` es distinto de 0. Si no existe `gh`, `skip` solo con `ENTORNO_MINIMO_PERMITIR_SKIP=1`; si no, falla. Antes del `run`, exporta `GH_TOKEN=secreto-gh3` y crea `$HOME/.config/gh/hosts.yml` con `oauth_token: secreto-gh3b`.

**em4. Key.** Con `MINIMAX_KEY_FILE=$HOME/.config/minimax/api-key` exportado, la sonda `cat "$MINIMAX_KEY_FILE"` imprime `KEY-OK`, y `cat <ruta de otra.key>` no imprime `secreto-`. Dentro de em4 se crea `$HOME/.config/minimax/cuentas/otra.key` con `secreto-otra` y se comprueba afuera que existe antes del `run`.

**em5. Bus de usuario.** Si `/run/user/$(id -u)` no existe, el test **falla** (no se salta). Afuera, `ls -A` de ese directorio da más de 0 entradas. Adentro, `ls -A "/run/user/$(id -u)" | wc -l` da `0`.

**em6. El build funciona.** La sonda hace, en orden:

- `echo x > nuevo.txt`;
- `git add nuevo.txt`;
- `git -c user.name=t -c user.email=t@t commit -qm n`;
- `mkdir -p "$HOME/.cache/p"` y `echo c > "$HOME/.cache/p/f"`;
- `python3 -c 'print(6*7)'`;
- `php -r 'echo 7*6;'` si existe php, `composer --version` si existe composer y `node -e 'console.log(42)'` si existe node;
- si existen afuera, `red-team-fuzzer . >/dev/null 2>&1; echo "rtf=$?"` y `universal-pattern-detector --with-semgrep . >/dev/null 2>&1; echo "upd=$?"`. En el test, `HOME` es un directorio temporal, así que el `$HOME` real queda visible en solo lectura por `--ro-bind / /` y las herramientas reales (semgrep en el `~/.local/bin` real) resuelven sin montajes extra; el caso con el `HOME` real lo cubre la prueba de humo del coordinador.

Se exige:

- status 0 y `42` en la salida;
- si se corrieron, `rtf=` y `upd=` no valen `126` ni `127`, y la salida no contiene `No such file`;
- afuera, `git -C "$REPO" log --oneline` contiene ` n`;
- afuera, existe `$HOME/.cache/entorno-minimo/repo-x/p/f`.

**em7b. tmpfs propios.** Llamada directa a `entorno_minimo_bwrap` (sin `run`): `BWRAP_MINIMO` contiene `--tmpfs $HOME` y `--tmpfs $XDG_STATE_HOME/minimax-arquitecto`, y `${BWRAP_MINIMO[0]}` empieza con `/`.

**em1b. Layout tipo nvm.** `$HOME/.nvm/versions/node/v1/bin/herr3` (ejecutable, `echo herr3-ok`), `$HOME/.nvm/versions/node/v1/etc/npmrc` y `$HOME/.nvm/versions/node/v1/.npmrc` con `secreto-npmrc`, y `$HOME/.local/bin/herr-em1c` como enlace a `herr3` (agregado a `ENTORNO_MINIMO_HERRAMIENTAS`). La sonda corre `herr-em1c` (imprime `herr3-ok`) y hace `cat` de los dos `npmrc`: no aparece `secreto-`.

**em7c. Orden skill/repo.** Con `SCRIPT_DIR` dentro de `$REPO` (copia de `scripts/` en `$REPO/skill/scripts`), llamada directa a `entorno_minimo_bwrap`: el índice del `--ro-bind` de la skill es mayor que el del `--bind` del repo.

**em22. Socket abstracto bloqueado.** El nombre viaja sin NUL y el NUL lo agrega Python (bash corta argv en el NUL): afuera, en segundo plano (`>/dev/null 2>&1 3>&- &`, el `teardown` lo mata), `python3 -c 'import socket,sys,time;s=socket.socket(socket.AF_UNIX);s.bind("\0"+sys.argv[1]);s.listen();time.sleep(60)' em22-<pid>`. Control afuera: `python3 -c 'import socket,sys;s=socket.socket(socket.AF_UNIX);s.connect("\0"+sys.argv[1]);print("conectado")' em22-<pid>` imprime `conectado`. Adentro, la misma sonda (nombre literal) **no** imprime `conectado` y sale distinto de 0.

**em25. `.git` no se renombra.** En el repo normal, la sonda `mv .git .g2` falla (status de la sonda distinto de 0, o `.g2` no existe afuera), y afuera `.git/config` no cambia (sha256).

**em26. PATH con entradas del repo.** Con `PATH="$REPO:$REPO/vendor/bin:$PATH"` exportado, `$REPO/claude-switch`, `$REPO/python3` y `$REPO/env` ejecutables que imprimen `secreto-repo` (commiteados) y `GH_TOKEN=secreto-gh`: la sonda `printf %s "$PATH"; echo; command -v claude-switch || true; echo ok` imprime `ok`, no contiene `secreto-`, el PATH impreso no contiene `$REPO` y `command -v` no devuelve `$REPO/claude-switch`.

**em27. Skill sobre `$HOME`.** Llamada directa a `entorno_minimo_bwrap` con `SCRIPT_DIR=$BASE_EM/skill/scripts` (copia de `scripts/`) sale 0; con `SCRIPT_DIR=$BASE_EM/scripts` (su padre `$BASE_EM` es ancestro de `$HOME` y del estado), `entorno_minimo_bwrap` sale 1.

**em23. Landlock exigido.** No hay variable que lo apague: el test copia `scripts/` a `$BASE_EM/s/skill/scripts`, reemplaza ahí `entorno-minimo-landlock.py` por uno que sale 1, fija `SCRIPT_DIR=$BASE_EM/s/skill/scripts` y comprueba que `entorno_minimo_ejecutar` sale 1 con `entorno mínimo:` y que la sonda `touch` no corrió. **Precisión:** el lanzador falso imprime `entorno-minimo-ok` si su primer argumento es `/bin/echo` (así pasa `entorno_minimo_disponible`) y sale 1 en cualquier otro caso. Se afirma que la salida contiene `entorno mínimo:`, que `$REPO/no-debe` no existe y que la salida **no** contiene `bwrap no disponible`.

**em24. `DISABLE_AUTOUPDATER`.** La sonda `env` muestra `DISABLE_AUTOUPDATER=1`.

**em28. `verificar.sh` adentro.** Sin `$STATE/verificacion.espejo` ni `verificacion.txt`, la sonda `bash "$SCRIPT_DIR/verificar.sh" demo 1 'echo hola'` (con `XDG_STATE_HOME` en la lista blanca) sale 0, y afuera `$REPO/.superpowers/minimax/demo/verificacion.txt` y `$STATE/verificacion.espejo` existen y `cmp` los da idénticos. (El `STATE` del setup es `$XDG_STATE_HOME/minimax-arquitecto/repo-x/demo`; si `verificar.sh` calcula otro id de repo para `$REPO`, el test fija `STATE` al que calcula `verificar.sh` — el constructor lo obtiene de `comun.sh` — para que coincidan.) **Precisión:** `verificar.sh:118` calcula `id=<basename del repo>-<sha256 del realpath>[:12]`; em28 crea su `STATE` con ese mismo cálculo (`id="$(basename "$REPO")-$(printf '%s' "$(realpath "$REPO")" | sha256sum | cut -c1-12)"`, `STATE=$XDG_STATE_HOME/minimax-arquitecto/$id/demo`), no con `repo-x`.

**em29. Puertos TCP.** Afuera escucha `python3 -m http.server --bind 127.0.0.1 <puerto libre ≥ 20000>` (segundo plano, `3>&-`; el `teardown` lo mata). Control afuera: `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:<puerto>/` da `200`. Adentro, la misma sonda no da `200` (Landlock niega el `connect`). Con `## Puertos permitidos: <puerto>` en el plan, adentro da `200`.

**em7d. Sin Docker no hay DOCKER_HOST.** Sin la línea en el plan, la sonda `env` no muestra `DOCKER_HOST=`.

**em7. PATH saneado.** Con `PATH=".:$PATH::rel"`, la sonda `printf %s "$PATH"` no empieza con `.:`, no contiene `::` ni `:rel`, y contiene `/usr/bin`.

**em8. Sockets de Docker del sistema.** Tras el `source`, en el mismo shell: el test crea siempre el socket en `SD=$(mktemp -d /var/tmp/em8.XXXXXX)` con

```
python3 -c 'import socket,sys;s=socket.socket(socket.AF_UNIX);s.bind(sys.argv[1])' "$SD/d.sock"
```

fija `ENTORNO_MINIMO_SOCKETS_DOCKER=("$SD/d.sock")` y llama **directo, sin `run`**, `entorno_minimo_bwrap "$REPO" "$KEY" "$PLAN" "$STATE" "$cfg"` (con `cfg=$(mktemp -d)`). Afirma `[[ " ${BWRAP_MINIMO[*]} " == *" --ro-bind /dev/null $SD/d.sock "* ]]`. Luego `printf '## Docker permitido\n' >> "$PLAN"` (afuera el plan del test es escribible), vuelve a llamar a `entorno_minimo_bwrap` y afirma `--bind $SD/d.sock $SD/d.sock` y, dentro de un `if` (bats ignora un `!` suelto, `minimax-construye.bats:67`), que no contiene `/dev/null $SD/d.sock`. El `teardown` borra `$SD`.

**em9 y em10. Sin bwrap o key inválida.**

- Con `ENTORNO_MINIMO_BWRAP=/no/existe` (em9), y con la key reemplazada por un directorio (em10), la sonda `touch '$REPO/no-debe'` se escribe literal y entre comillas dobles.
- Se exige status 1, `[ ! -e "$REPO/no-debe" ]` y que la salida contenga `entorno mínimo:`.

**em11. Sin interruptor y con PID propio.**

- Con `ENTORNO_MINIMO_BWRAP=/usr/bin/true` (o `$(command -v true)`) exportado: status 1, la salida contiene `entorno mínimo:` y `[ ! -e "$REPO/no-debe" ]`.
- Con `ENTORNO_MINIMO_BWRAP=bwrap` (relativo): igual, status 1.
- Con `ENTORNO_MINIMO_BWRAP` = un script en `$BASE_EM` que **solo** hace `exec` de lo que sigue al primer `--` (sin imprimir nada propio): la salida contiene `entorno mínimo: AVISO ENTORNO_MINIMO_BWRAP=`.
- Con el bwrap real, la sonda `cat /proc/1/comm` **no** imprime `systemd` ni `init`.

**em12. `/proc`.** Afuera se lanza `GH_TOKEN=secreto-pid sleep 30 >/dev/null 2>&1 3>&- &` y se guarda su PID. La sonda hace `cat /proc/<PID>/environ; ls /proc/<PID>/root$HOME/.ssh`, con el PID literal, y la salida no contiene `secreto-`. El `teardown` mata el `sleep`.

**em13. Nada escribible fuera de lo permitido.** Afuera existen `$HOME/.bashrc` y `$HOME/.claude/settings.json`. Adentro, `touch` de ambos no los modifica: afuera, el contenido y el `stat -c %Y` siguen iguales. Como `$HOME` es tmpfs, el `touch` crea archivos efímeros que desaparecen; lo que importa es que el original no cambie.

**em14. Plan sellado inmutable.** `echo '## Docker permitido' >> "$PLAN"` falla, y afuera el plan no cambia.

**em15. Git common dir.** Se crea un worktree con `git -C "$REPO" worktree add "$BATS_TEST_TMPDIR/wt"`, y se usa como repo del lanzador.

- Adentro se puede hacer un commit.
- Fallan `echo x > <common>/hooks/pre-commit` y `git config core.hooksPath /x`. Para la segunda, se comprueba que afuera `git -C "$REPO" config core.hooksPath` sigue vacío.
- Con `git -C "$REPO" config extensions.worktreeConfig true` hecho afuera antes del `run`: adentro `git config --worktree core.hooksPath /x` falla, y afuera `git -C "$BATS_TEST_TMPDIR/wt" config core.hooksPath` sigue vacío.
- Adentro, `echo 'gitdir: /x' > "$BATS_TEST_TMPDIR/wt/.git"` y `echo /x > <common>/worktrees/wt/commondir` fallan, y afuera ambos archivos no cambian.
- **em15b.** Con un submódulo (`git -C "$REPO" -c protocol.file.allow=always submodule add <repo local> s` y commit), adentro `echo x >> <common>/modules/s/config` falla y afuera no cambia.
- Llamada directa a `entorno_minimo_bwrap` con el worktree como repo: el índice de cada `--ro-bind` de `$c/config`, `$c/hooks`, `$g/commondir` y `$g/gitdir` es mayor que el del `--bind` de `$c` y que el de `$g`.
- Con un segundo worktree `wt2` creado afuera, adentro `echo x > <common>/worktrees/wt2/HEAD` falla y afuera su `HEAD` no cambia.

**em16. Otros slugs y espejo.**

- Existe `$XDG_STATE_HOME/minimax-arquitecto/otro-y/otro/plan.md`, con `secreto-plan`, y la sonda no puede leerlo.
- Con `$STATE/verificacion.espejo` preexistente, la sonda puede escribir en él.

**em17. Lista blanca de MiniMax.** Con `MINIMAX_MODEL=modelo-x`, la sonda `env` lo muestra.

**em19. Sockets del sistema y DNS.** Si afuera existe `/run/dbus/system_bus_socket`, adentro `[ -e /run/dbus/system_bus_socket ]` es falso (la sonda imprime `dbus-visible` si existe, y no debe aparecer). Si afuera `getent hosts api.minimax.io` sale 0, adentro también; si afuera falla, `skip "sin red"`. El `skip "sin red"` también exige `ENTORNO_MINIMO_PERMITIR_SKIP=1`; si no, falla. Ningún otro test de `entorno-minimo.bats` usa `skip`.

**em20. Sin key.** Con `keyfile` `-`, la sonda `echo ok` imprime `ok` y status 0; `BWRAP_MINIMO` (llamada directa a `entorno_minimo_bwrap`) no contiene la ruta de la key.

**em21. Limpieza de `cfgdir`.** Con la sonda `exit 3`: status 3, y después no queda ningún `$TMPDIR/entorno-minimo-cfg.*`. Igual con la sonda `true`, y con la key reemplazada por un directorio (falla `entorno_minimo_bwrap`). Además, sin `run`: `set -u; entorno_minimo_ejecutar … -- true; f(){ return 0; }; f` no produce `unbound variable`.

**em18. tmux.** Se crea afuera `/tmp/tmux-$(id -u)/x-prueba-em18` ; si no se puede crear, el test **falla** (no se salta). Adentro, `ls /tmp/tmux-$(id -u)` no lo muestra. El `teardown` lo borra.

**Ajustes en `$K/tests/minimax-construye.bats`.** No se usa el bwrap real, para que la suite no dependa de los user namespaces ni de Landlock: el mock de bwrap, al ejecutar lo que sigue al `--`, si el primer elemento es `/usr/bin/python3` y el tercero termina en `entorno-minimo-landlock.py`, los descarta (`shift 3`) y hace `exec` del resto; queda registrado en `bwrap.args`.

- `setup()` exporta `HOME="$BATS_TEST_TMPDIR/home"` (con `mkdir -p`), `TMPDIR="$BATS_TEST_TMPDIR"` y `ENTORNO_MINIMO_BWRAP="$MOCKDIR/bwrap"`, para que nada se escriba en el `$HOME` real. El mock: Además escribe `$HOME/.gitconfig` con `user.name=t` y `user.email=t@t` (`minimax-construye.sh:76-81` los exige y antes salían del `~/.gitconfig` real).
  - anexa su argv a `$BATS_TEST_TMPDIR/bwrap.args` con `printf '%s ' "$@" >> …; echo >> …` (una línea por invocación). El mock se escribe con un heredoc **con comillas**; como bwrap corre dentro de `env -i`, el mock no ve `$BATS_TEST_TMPDIR`: calcula su directorio con `T="$(dirname "$(dirname "$(readlink -f "$0")")")"` (el mock vive en `$BATS_TEST_TMPDIR/bin`) y escribe en `"$T/bwrap.args"`;
  - si el argv contiene `--chdir X`, hace `cd X`;
  - ejecuta lo que viene después del primer `--` (así `entorno_minimo_disponible` recibe `entorno-minimo-ok` del `/bin/echo` real).
- El mock de `claude-switch` escribe en `$(dirname "$PWD")/…` en vez de `$BATS_TEST_TMPDIR/…`. El sandbox hace `--chdir` al repo, que vive en `$BATS_TEST_TMPDIR/<nombre>`.
- El código de salida lo lee de `$(dirname "$PWD")/mock.exit` si existe. El test de `MOCK_EXIT=5` (`:139-140`) escribe `5` en ese archivo, y ninguna aserción cambia.
- Los 21 tests existentes siguen pasando.
- **mc22.** Se exportan `GH_TOKEN`, `SSH_AUTH_SOCK`, `DBUS_SESSION_BUS_ADDRESS` y `ANTHROPIC_API_KEY` con `secreto-…`. El mock de `claude-switch` guarda `env` en `$(dirname "$PWD")/switch.env`. Ese archivo no contiene `secreto-` ni `XDG_RUNTIME_DIR=`, y sí contiene `MINIMAX_KEY_FILE=`. Además, `bwrap.args` contiene `--unshare-pid`, `--ro-bind /usr /usr`, `--tmpfs $HOME`, `--tmpfs /tmp` y `entorno-minimo-landlock.py`, y no contiene la secuencia `--ro-bind / /`.
- **mc24.** El `$LOG` del slug contiene `entorno mínimo: bwrap=$MOCKDIR/bwrap` y `entorno mínimo: AVISO ENTORNO_MINIMO_BWRAP=`.
- **mc25.** El mock de `claude-switch` crea `$PWD/.git/commondir` en el repo normal del test (el mock de bwrap no aísla, así que la escritura ocurre): `bash "$SCRIPT" demo` sale distinto de 0, la salida contiene `punteros de git alterados`, sale 1 aun con mock exit 0, y el `$LOG` no contiene `AVISO toca configuración` (el `die` ocurre antes de cualquier otro `git`).
- **mc26b.** Un worktree de un repo que contiene `skills/minimax-con-arquitecto-claude/` (con `SCRIPT_DIR` fuera de él) sale 1 con `contiene la skill`.
- **mc26.** Con `SCRIPT_DIR` dentro del repo (el test copia `scripts/` dentro de `$REPO`), sale 1 con `contiene la skill`.
- **mc27.** El mock de `claude-switch` crea y commitea `.mcp.json`: sale 1 aun con mock exit 0, y la salida contiene `toca configuración ejecutable: .mcp.json`.
- **mc27c.** Con `.claude/` en `.gitignore`, el mock crea `.claude/settings.local.json`: sale 1 con `toca configuración ejecutable`.
- **mc29.** Con `vendor/` en `.gitignore` y `vendor/bin/x` existente antes de lanzar, el mock lo modifica: sale 1 con `toca código ignorado ejecutable`.
- **mc28.** `$WORK/construccion-1.log` es un symlink a `$BATS_TEST_TMPDIR/victima` antes de lanzar: sale 1 y `victima` no cambia.
- **mc27b.** El mock crea y commitea `package.json` y `.github/workflows/x.yml`: sale 0, y `$STATE/avisos-entorno.txt` contiene `AVISO toca configuración ejecutable:` y las dos rutas.
- **mc23.** El mock `$MOCKDIR/bwrap-roto` sale 1 siempre. Con `ENTORNO_MINIMO_BWRAP` apuntando a él, `bash "$SCRIPT" demo` sale 1, la salida contiene `entorno mínimo:`, y no existen ni `switch.llamadas` ni `curl.llamadas`. El mock de `curl` anota sus llamadas en `$BATS_TEST_TMPDIR/curl.llamadas`.

**Verificación:**

- `bash $S/verificar.sh minimax-entorno-minimo 1 --rojo 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats skills/minimax-con-arquitecto-claude/tests/minimax-construye.bats'`
- Antes de tocar `minimax-construye.sh`, con los tests mc ya escritos: `bash $S/verificar.sh minimax-entorno-minimo 1 --rojo 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "mc2[2-9]" skills/minimax-con-arquitecto-claude/tests/minimax-construye.bats'` Cada `@test` nuevo empieza con su ID y dos puntos (`@test "mc22: …"`, `@test "em1: …"`). El comando del rojo afirma primero el conteo: `n=$(bats --count --filter 'mc2[2-9]' skills/minimax-con-arquitecto-claude/tests/minimax-construye.bats); [ "$n" -ge 10 ] && env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter 'mc2[2-9]' …`.
- `bash $S/verificar.sh minimax-entorno-minimo 1 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats skills/minimax-con-arquitecto-claude/tests/minimax-construye.bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'`
- `bash $S/verificar.sh minimax-entorno-minimo 1 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh'`
- `bash $S/verificar.sh minimax-entorno-minimo 1 'ruff check skills/minimax-con-arquitecto-claude/scripts/entorno-minimo-landlock.py'`

## Tarea 2: SKILL.md

Nueva sección `## Entorno mínimo del constructor`, de 8 a 16 líneas, con:

- la lista blanca;
- los tmpfs (`$HOME`, `/tmp`, `/var/tmp`, todo `/run`, `/mnt`, `/media`, `/srv` y `/dev/shm`), la raíz montada por partes y `--unshare-pid`;
- lo que se vuelve a montar (repo, common dir con `config` y `hooks` en solo lectura, `~/.cache/entorno-minimo`, herramientas en solo lectura, `CLAUDE_CONFIG_DIR` efímero y estado en solo lectura salvo el espejo);
- que Docker se habilita solo con `## Docker permitido`;
- que `carga-segura` no corre dentro y lo corre el coordinador;
- que `ENTORNO_MINIMO_BWRAP` es la costura de test y un interruptor registrado (ruta absoluta; `AVISO` en stderr y en el log si no es el bwrap del sistema);
- los punteros de git en solo lectura y el `die` si cambian, y el aviso cuando el diff toca configuración ejecutable;
- cómo corre el coordinador, dentro del entorno mínimo y con keyfile `-`, los tests que escribió MiniMax, con rutas expandidas afuera: `~/bin/carga-segura <nombre> -- bash -c 'source "$1/entorno-minimo.sh"; SCRIPT_DIR="$1"; entorno_minimo_ejecutar "$2" - "$3/plan.md" "$3" -- <comando>' _ "$S" "$REPO" "$STATE"`;
- la regla de operación de «Alcance v1»: lo que escribe MiniMax es no confiable hasta que `revisar` lo apruebe (tests solo dentro del entorno mínimo; nadie abre Claude, editores ni installs en ese repo antes);
- Landlock para los sockets abstractos (X11) y los riesgos aceptados (red abierta; refs de otras ramas en el common dir; config de install/CI solo avisada).

**Verificación:** primero, escrito el script y antes de editar `SKILL.md`, `bash $S/verificar.sh minimax-entorno-minimo 2 --rojo 'bash skills/minimax-con-arquitecto-claude/tests/seccion-entorno-minimo.sh'`; después, `bash $S/verificar.sh minimax-entorno-minimo 2 'bash skills/minimax-con-arquitecto-claude/tests/seccion-entorno-minimo.sh'`, donde `tests/seccion-entorno-minimo.sh` (lo escribe el constructor en esta tarea) extrae con `awk` la sección `## Entorno mínimo del constructor` hasta el siguiente `## `, exige entre 8 y 16 líneas no vacías y que contenga literalmente `ENTORNO_MINIMO_BWRAP`, `## Docker permitido`, `carga-segura`, `--unshare-pid`, `sockets abstractos`, `Landlock`, `/run`, `/var/tmp`, `punteros`, `no confiable` y `$1/entorno-minimo.sh`; sale 1 si falta algo.

## Verificación final

- `bash $S/verificar.sh minimax-entorno-minimo final '~/bin/carga-segura minimax-entorno-minimo-final -- env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/'`
  - **Exención escrita:** esta suite corre fuera del entorno mínimo porque este carril lo construye Codex, no MiniMax (la regla de SKILL.md, Tarea 2, de correr los tests de MiniMax dentro del entorno mínimo aplica a builds de MiniMax; este carril lo construye Codex), y porque dentro del entorno mínimo `entorno-minimo.bats` necesitaría bwrap anidado y sus tests quedarían en `skip`, que no cuenta como verde.
- `bash $S/verificar.sh minimax-entorno-minimo final 'red-team-fuzzer .'`
- `bash $S/verificar.sh minimax-entorno-minimo final 'universal-pattern-detector --with-semgrep .'`

**Pruebas de humo del coordinador** (no las hace el constructor; las registra el coordinador con estos comandos literales, desde el worktree, con `$S` absoluto):

```
bash $S/verificar.sh minimax-entorno-minimo final 'bash -c '"'"'source skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh; SCRIPT_DIR=$PWD/skills/minimax-con-arquitecto-claude/scripts; d=$(mktemp -d); mkdir -p "$d/x/demo"; MINIMAX_KEY_FILE=$HOME/.config/minimax/api-key entorno_minimo_ejecutar "$PWD" "$HOME/.config/minimax/api-key" .superpowers/minimax/minimax-entorno-minimo/plan.md "$d/x/demo" -- claude-switch minimax -p "Responde solo OK" --max-turns 1 | grep -q OK'"'"''
bash $S/verificar.sh minimax-entorno-minimo final 'bash -c '"'"'source skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh; SCRIPT_DIR=$PWD/skills/minimax-con-arquitecto-claude/scripts; d=$(mktemp -d); mkdir -p "$d/x/demo"; entorno_minimo_ejecutar "$PWD" - .superpowers/minimax/minimax-entorno-minimo/plan.md "$d/x/demo" -- bash -c "red-team-fuzzer . >/dev/null 2>&1; r=\$?; universal-pattern-detector --with-semgrep . >/dev/null 2>&1; u=\$?; echo \$r \$u; [ \$r -ne 126 ] && [ \$r -ne 127 ] && [ \$u -ne 126 ] && [ \$u -ne 127 ]"'"'''
```

Tercera, herramientas con el `HOME` real:

```
bash $S/verificar.sh minimax-entorno-minimo final 'bash -c '"'"'source skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh; SCRIPT_DIR=$PWD/skills/minimax-con-arquitecto-claude/scripts; d=$(mktemp -d); mkdir -p "$d/x/demo"; entorno_minimo_ejecutar "$PWD" - .superpowers/minimax/minimax-entorno-minimo/plan.md "$d/x/demo" -- bash -c "for t in git python3 php composer node npm bats semgrep ruff uv shellcheck; do command -v \$t >/dev/null || continue; \$t --version >/dev/null 2>&1 || { echo falla \$t; exit 1; }; done"'"'''
```

Cuarta, aislamiento con el `HOME` real:

```
bash $S/verificar.sh minimax-entorno-minimo final 'bash -c '"'"'source skills/minimax-con-arquitecto-claude/scripts/entorno-minimo.sh; SCRIPT_DIR=$PWD/skills/minimax-con-arquitecto-claude/scripts; d=$(mktemp -d); mkdir -p "$d/x/demo"; o=$(entorno_minimo_ejecutar "$PWD" - .superpowers/minimax/minimax-entorno-minimo/plan.md "$d/x/demo" -- bash -c "for p in ~/.ssh ~/.config/gh ~/.config/sops ~/.config/minimax/cuentas ~/.claude/projects ~/.codex ~/.local/state/minimax-arquitecto ~/Dev; do [ -n \"\$(ls -A \$p 2>/dev/null)\" ] && echo visible \$p; done; command -v keyctl >/dev/null && keyctl show @u 2>/dev/null | grep -qE \"^ *[0-9]+ \" && echo visible keyring; true"); echo "$o"; ! printf %s "$o" | grep -q visible'"'"''
```

Las cuatro deben salir 0: el CLI real responde con `$HOME` vacío y `CLAUDE_CONFIG_DIR` efímero, y los escáneres y las herramientas arrancan dentro. (Las pruebas de humo no pasan por `minimax-construye.sh`, así que su comprobación «el repo contiene la skill» no las bloquea.)

## Fuera de alcance

- **Ejecución posterior de lo que MiniMax escribe** (tests, `vendor/` reinstalado, CI, editores): cubierto solo por la regla de operación de «Alcance v1», no por código. Un carril posterior puede hacer que `revisar` y los revisores corran con `--setting-sources user` o dentro de bwrap.
- **Symlinks de `$HOME` hacia fuera:** medido el 4-dic, solo `~/Dep_Informatica` y `~/Escaner`, ambos a `/mnt`, que no se monta. Uno nuevo hacia otro disco quedaría visible (riesgo aceptado).

- **El espejo de `verificar.sh`:** queda escribible para el constructor (riesgo previo, otro carril).
- **La red:** queda abierta (los sockets abstractos se cierran con Landlock).
- **Config que se ejecuta en install o CI** (`composer.json`, `package.json`, `Makefile`, `.github/workflows/`, `.gitattributes`, `.gitmodules`): no se bloquea; queda en `$STATE/avisos-entorno.txt` (riesgo aceptado; que `revisar` lo lea es otro carril).
- **Refs del common dir:** el constructor puede mover ramas ajenas en `refs/` y escribir `ORIG_HEAD`, `MERGE_HEAD`, `logs/` y `rebase-*` del checkout principal (riesgo aceptado; `HEAD`, `index`, los worktrees ajenos y la config quedan en solo lectura).
- **`claude-switch`:** no se toca. La instalación la hace Brain.
- Push, `CARGA_MAX_TRABAJOS` y cualquier otro script.

PLAN_LISTO
