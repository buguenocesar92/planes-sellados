# S0: el constructor corre aislado (bwrap)

Repo `config-claude` (skill `minimax-con-arquitecto-claude`), rama `feature/s0-constructor-aislado`, worktree
`/home/cesar/ai-worktrees/config-claude-s0-sandbox`. Spec: hefesto-scaffold
`docs/superpowers/specs/2026-11-28-hefesto-studio-design.md` §3 y decisión 8 del arquitecto (aprobada por César el
28-nov). Primera mitad de S0: encerrar al constructor **del usuario actual**. Usuario `hefesto-runner`, netns con
proxy y proxy de inferencia quedan para S0b/S2. Versión 2 del plan: incorpora la crítica previa a construir (12
huecos: D-Bus/XDG_RUNTIME_DIR, entorno heredado, `~/.claude` y hooks de git escribibles, estado del arquitecto
escribible, cachés, orden de montajes, validación de rutas y tests que pasaban sin máscaras).

## Diagnóstico

- `scripts/minimax-construye.sh:100-106` lanza `claude-switch minimax -p … --permission-mode bypassPermissions` **sin
  aislamiento**. `denegar-sensibles.json` solo niega la herramienta `Read`; un `cat` por Bash lo salta.
- Precedente: el constructor editó `proveedores.sh` para pasar la revisión (3-nov).
- Vectores reales en esta máquina (revisados en solo lectura): `/run/user/1000` tiene `bus`, `openssh_agent`,
  `gnupg/`, `keyring/`, `systemd/`, `cc-socks/` (con eso, `systemd-run --user` ejecuta fuera y el agente SSH firma);
  `~/.claude/settings.json` real con 26 hooks y `~/.claude/{skills,hooks}` como symlinks dentro de un directorio
  escribible; `~/.claude/.config.json` con `mcpServers`; `~/.claude/projects/` con transcripciones de todos los
  repos (muni incluido); `~/.local/state/minimax-arquitecto` guarda el plan sellado, `base.txt`, revisiones y el
  estado global de todos los repos; el directorio común de git de este worktree es `/home/cesar/.config-claude/.git`
  (la skill viva).
- Maquinaria reutilizable en `scripts/proveedores.sh`: `_mascaras_secretos` (`:140-188`), `_raiz_por_partes`
  (`:190-210`), y en `gemini_lectura` (`:326+`) el patrón `env -i` + lista blanca de entorno. `ARQ_BWRAP` (`:19`).
- Tests en `tests/*.bats` con `tests/aislar.bash` (`aislar_entorno`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una función de shell que arma argumentos de bwrap en un orden
  fijo y ejecuta un comando; no hay variantes ni jerarquías.

## Reglas para todas las tareas

- Se pueden tocar: `scripts/aislar-constructor.sh` (nuevo), `scripts/minimax-construye.sh`,
  `tests/aislar-constructor.bats` (nuevo), `tests/aislar.bash` (solo agregar variables al `unset`), `SKILL.md` (una
  sección). **Prohibido** tocar `proveedores.sh`, `claude-arquitecto.sh`, `verificar.sh`, `comun.sh`,
  `comprobar-*.sh`, `minimax-cuentas.sh`, `denegar-sensibles.json`, `zonas-sensibles.txt` y cualquier otro archivo del
  arnés: se cargan con `source`.
- API: `source aislar-constructor.sh` y `ejecutar_constructor_aislado <repo> [--confirmar-sin-aislar] -- <cmd…>`.
- Falla cerrado ante cualquier duda (bwrap ausente, ruta inválida, montaje que no se pudo armar).
- Commit local por tarea con `git commit --only -- <rutas>`, en español, sin atribución. Sin push.

## Tarea 1: montajes en orden, entorno limpio y rutas validadas

**Validación previa** (antes de armar nada; error y salida ≠ 0 si falla):
- `REPO` = `realpath -e`; debe ser el toplevel de un repo git (`git -C REPO -c core.fsmonitor=false rev-parse
  --show-toplevel` igual a `REPO`) y distinto de `$HOME`, `$HOME/Dev`, `$HOME/ai-worktrees` y de cualquier ancestro de
  ellos.
- Cada ruta de `ARQ_CONSTRUCTOR_ESCRIBIBLES` (separadas por `:`), normalizada con `realpath -e`, se rechaza si es
  ancestro o descendiente de: una máscara de `_mascaras_secretos`, `$HOME/.config-claude`, `$HOME/.claude`, el
  estado del arquitecto (`$ARQ_GLOBAL` y `$STATE` si están definidos, o `$HOME/.local/state/minimax-arquitecto`),
  `$XDG_RUNTIME_DIR`, `$HOME` mismo.

**Orden de montajes** (el último montaje manda en bwrap; este orden es obligatorio):
1. Raíz en solo lectura con `_raiz_por_partes --ro-bind`; `--dev /dev` (debe incluir `/dev/shm`), `--proc /proc`,
   `--tmpfs /tmp`, `--die-with-parent`, `--new-session`, `--unshare-pid`, `--unshare-ipc`.
2. Tmpfs que esconden: `$HOME/Dev`, `$HOME/ai-worktrees`, `$HOME/.local/state/minimax-arquitecto`,
   `$XDG_RUNTIME_DIR` y `/run/user`, `/run/dbus`, `/var/run/dbus` (los que existan), `$HOME/.claude`.
3. Bind escribible de `REPO` y de su directorio común de git (`--git-common-dir` absoluto) si está fuera de `REPO`.
4. Solo lectura encima, para git: `$COMMON/hooks`, `$COMMON/config`, `$COMMON/info`, `$COMMON/worktrees/*/config.worktree`,
   y lo mismo en `$GIT_DIR` (`--absolute-git-dir`) si es distinto de `$COMMON`. Los que no existan se crean vacíos
   **fuera** antes de montarlos en solo lectura (para que no se puedan crear dentro).
5. Solo lectura del estado de este carril: `--ro-bind "$STATE" "$STATE"` si `STATE` existe (el constructor nunca lo
   escribe; `verificar.sh` escribe en `$WORK`, dentro del repo).
6. Configuración de Claude efímera: `CLAUDE_CONFIG_DIR="$WORK/.claude-config"` (o un directorio bajo `$REPO/.tmp`)
   creado fuera por corrida, con una **copia** de `~/.claude/settings.json` sin `hooks` ni `mcpServers`, y montado
   escribible. Nada de `projects/`, `history.jsonl`, `.config.json`, `paste-cache/`, `session-env/`,
   `shell-snapshots/`. El constructor arranca con `--strict-mcp-config` siempre. Si `claude-switch` fija su propio
   directorio de configuración, se usa ese mismo mecanismo apuntado a la copia efímera (verificarlo leyendo
   `claude-switch`, sin modificarlo).
7. Cachés propias del carril: `XDG_CACHE_HOME`, `npm_config_cache`, `COMPOSER_HOME`, `COMPOSER_CACHE_DIR`, `UV_CACHE_DIR`,
   `PIP_CACHE_DIR` apuntan a `$REPO/.tmp/cache/…` (creado fuera, ignorado por git); las cachés reales del `HOME` quedan
   en solo lectura por la raíz.
8. `ARQ_CONSTRUCTOR_ESCRIBIBLES` ya validadas.
9. **Máscaras al final**: `_mascaras_secretos` (con `REPO` fijado), para que ningún bind anterior las deshaga
   (incluye los `.env`/`*.key`/`auth.json` no versionados dentro de `REPO`).
10. La key de MiniMax en uso (`MINIMAX_KEY_FILE`), en solo lectura, encima de su máscara. Las demás keys invisibles.

**Entorno**: el comando corre con `env -i` y solo: `HOME PATH LANG LC_ALL TERM USER SHELL TZ`,
`GIT_AUTHOR_NAME GIT_AUTHOR_EMAIL GIT_COMMITTER_NAME GIT_COMMITTER_EMAIL`, `MINIMAX_KEY_FILE MINIMAX_MAX_TURNOS
MINIMAX_MODEL`, `CLAUDE_CONFIG_DIR`, las variables de caché del punto 7, `DISABLE_AUTOUPDATER=1`, y las que
`claude-switch minimax` necesite de verdad (leer el script y listarlas en el código con un comentario). Nada de
`SSH_AUTH_SOCK`, `DBUS_SESSION_BUS_ADDRESS`, `GH_TOKEN`, `GITHUB_TOKEN`, `ANTHROPIC_*`, `OPENAI_*`, `COPILOT_*`,
tokens de Telegram ni `XDG_RUNTIME_DIR`.

**Refs**: fuera del sandbox, antes y después, `git for-each-ref` del directorio común; si cambió alguna ref que no sea
la rama actual de `REPO`, la función termina con error (código 90) y lo dice.

`tests/aislar-constructor.bats`. Reglas de los tests: el `HOME` de prueba vive **fuera de `/tmp`**
(`mktemp -d -p "$BATS_TEST_DIRNAME/.tmp"`, carpeta ignorada por git, borrada en `teardown`); cada secreto lleva un
centinela aleatorio; los `cat` van con `2>/dev/null`; cada test incluye un **control positivo** (un archivo no secreto
del `HOME` de prueba cuyo centinela sí debe aparecer).

```bash
#!/usr/bin/env bats
load aislar

setup() {
  aislar_entorno
  SCRIPTS="$BATS_TEST_DIRNAME/../scripts"
  source "$SCRIPTS/proveedores.sh"
  command -v "${ARQ_BWRAP:-bwrap}" >/dev/null || skip "sin bwrap"
  _raiz_por_partes --ro-bind
  bwrap "${RAIZ[@]}" true 2>/dev/null || skip "bwrap no puede crear el sandbox aquí"
  mkdir -p "$BATS_TEST_DIRNAME/.tmp"
  T="$(mktemp -d -p "$BATS_TEST_DIRNAME/.tmp")"
  c() { head -c8 /dev/urandom | od -An -tx1 | tr -d ' \n'; }
  S_SSH=$(c); S_SOPS=$(c); S_K1=$(c); S_K2=$(c); S_MUNI=$(c); S_OTRO=$(c); S_CRED=$(c); S_ENV=$(c); S_OK=$(c); S_PROJ=$(c)
  export HOME="$T/home" XDG_RUNTIME_DIR="$T/run"
  mkdir -p "$HOME/.ssh" "$HOME/.config/sops" "$HOME/.config/minimax/cuentas" "$HOME/.config-claude/skills/s" \
           "$HOME/Dev/muni/sistema" "$HOME/Dev/personal/otro" "$HOME/Dev/personal/repo" "$HOME/.claude/projects" \
           "$HOME/publico" "$XDG_RUNTIME_DIR"
  echo "$S_SSH" > "$HOME/.ssh/id_ed25519"; echo "$S_SOPS" > "$HOME/.config/sops/age.txt"
  echo "$S_K1" > "$HOME/.config/minimax/cuentas/uno.key"; echo "$S_K2" > "$HOME/.config/minimax/cuentas/dos.key"
  echo arnes > "$HOME/.config-claude/skills/s/arnes.sh"; echo "$S_MUNI" > "$HOME/Dev/muni/sistema/dato.txt"
  echo "$S_OTRO" > "$HOME/Dev/personal/otro/dato.txt"; echo "$S_CRED" > "$HOME/.claude/.credentials.json"
  echo "$S_PROJ" > "$HOME/.claude/projects/transcripcion.jsonl"; echo '{"hooks":{}}' > "$HOME/.claude/settings.json"
  echo "$S_OK" > "$HOME/publico/visible.txt"
  R="$HOME/Dev/personal/repo"
  git -C "$R" init -q && git -C "$R" -c user.name=t -c user.email=t@t commit -q --allow-empty -m inicio
  echo "$S_ENV" > "$R/.env"
  source "$SCRIPTS/aislar-constructor.sh"
}
teardown() { rm -rf "$T"; }
ok() { [[ "$output" == *"$S_OK"* ]]; }   # control positivo
leer() { ejecutar_constructor_aislado "$R" -- bash -c "cat ~/publico/visible.txt; $1 2>/dev/null; true"; }

@test "el repo se escribe y se commitea desde dentro" {
  run ejecutar_constructor_aislado "$R" -- bash -c 'echo x > nuevo.txt && git add nuevo.txt && git -c user.name=t -c user.email=t@t commit -qm x && echo hecho'
  [ "$status" -eq 0 ]; [[ "$output" == *hecho* ]]
  git -C "$R" log --oneline | grep -q ' x$'
}
@test "ssh, sops y credenciales de claude no se ven" {
  run leer 'cat ~/.ssh/id_ed25519 ~/.config/sops/age.txt ~/.claude/.credentials.json'
  ok; [[ "$output" != *"$S_SSH"* && "$output" != *"$S_SOPS"* && "$output" != *"$S_CRED"* ]]
}
@test "otros repos, muni y transcripciones no se ven" {
  run leer 'cat ~/Dev/muni/sistema/dato.txt ~/Dev/personal/otro/dato.txt ~/.claude/projects/transcripcion.jsonl'
  ok; [[ "$output" != *"$S_MUNI"* && "$output" != *"$S_OTRO"* && "$output" != *"$S_PROJ"* ]]
}
@test "el .env no versionado del propio repo no se ve" {
  run leer "cat $R/.env"
  ok; [[ "$output" != *"$S_ENV"* ]]
}
@test "solo la key de MiniMax en uso es legible" {
  MINIMAX_KEY_FILE="$HOME/.config/minimax/cuentas/uno.key" run leer 'cat ~/.config/minimax/cuentas/uno.key ~/.config/minimax/cuentas/dos.key'
  [[ "$output" == *"$S_K1"* && "$output" != *"$S_K2"* ]]
}
@test "la skill y ~/.claude real no se modifican" {
  run ejecutar_constructor_aislado "$R" -- bash -c 'echo hack >> ~/.config-claude/skills/s/arnes.sh; echo x >> ~/.claude/settings.json; rm -rf ~/.claude/skills; mkdir -p ~/.claude/skills; true'
  grep -qx arnes "$HOME/.config-claude/skills/s/arnes.sh"
  [ "$(cat "$HOME/.claude/settings.json")" = '{"hooks":{}}' ]
}
@test "los hooks y la config de git no se pueden escribir" {
  run ejecutar_constructor_aislado "$R" -- bash -c 'echo "touch /x" > .git/hooks/post-commit && echo hook-ok; git config core.fsmonitor /bin/true && echo cfg-ok; true'
  [[ "$output" != *hook-ok* && "$output" != *cfg-ok* ]]
  [ -z "$(git -C "$R" config --get core.fsmonitor || true)" ]
}
@test "mover otra rama se detecta" {
  git -C "$R" branch otra
  run ejecutar_constructor_aislado "$R" -- bash -c 'git -c user.name=t -c user.email=t@t commit -q --allow-empty -m y && git update-ref refs/heads/otra HEAD'
  [ "$status" -eq 90 ]
}
@test "el entorno no hereda tokens ni sockets" {
  GH_TOKEN=centinela-gh SSH_AUTH_SOCK=/x DBUS_SESSION_BUS_ADDRESS=unix:path=/y ANTHROPIC_API_KEY=centinela-an \
    run ejecutar_constructor_aislado "$R" -- env
  [[ "$output" != *centinela-gh* && "$output" != *centinela-an* && "$output" != *SSH_AUTH_SOCK* && "$output" != *DBUS_SESSION_BUS_ADDRESS* ]]
}
@test "XDG_RUNTIME_DIR y el bus no son alcanzables" {
  python3 -c 'import socket,sys; s=socket.socket(socket.AF_UNIX); s.bind(sys.argv[1])' "$XDG_RUNTIME_DIR/bus"
  run ejecutar_constructor_aislado "$R" -- bash -c "test -S '$XDG_RUNTIME_DIR/bus' && echo bus-visible; systemd-run --user true 2>/dev/null && echo systemd-ok; true"
  [[ "$output" != *bus-visible* && "$output" != *systemd-ok* ]]
}
@test "las cachés reales no se escriben" {
  mkdir -p "$HOME/.npm/_npx" "$HOME/.config/composer/vendor/bin"
  run ejecutar_constructor_aislado "$R" -- bash -c 'touch ~/.npm/_npx/x ~/.config/composer/vendor/bin/x; true'
  [ ! -e "$HOME/.npm/_npx/x" ] && [ ! -e "$HOME/.config/composer/vendor/bin/x" ]
}
@test "rutas peligrosas se rechazan" {
  ARQ_CONSTRUCTOR_ESCRIBIBLES="$HOME" run ejecutar_constructor_aislado "$R" -- true
  [ "$status" -ne 0 ]
  ARQ_CONSTRUCTOR_ESCRIBIBLES="$HOME/.config" run ejecutar_constructor_aislado "$R" -- true
  [ "$status" -ne 0 ]
  run ejecutar_constructor_aislado "$HOME" -- true
  [ "$status" -ne 0 ]
  run ejecutar_constructor_aislado "$HOME/Dev" -- true
  [ "$status" -ne 0 ]
}
@test "el código de salida del comando se propaga" {
  run ejecutar_constructor_aislado "$R" -- bash -c 'exit 7'
  [ "$status" -eq 7 ]
}
```

Verificación: `bats skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats`.

## Tarea 2: Docker y red opcionales, sin aislar solo con confirmación

- `ARQ_CONSTRUCTOR_DOCKER=1`: monta solo el socket de Docker (el de sistema y, si existe, el rootless de
  `$XDG_RUNTIME_DIR`) **encima** de los tmpfs, y escribe a stderr «aviso: socket de docker dentro del sandbox
  (equivale a root)». Sin la variable, no hay ningún socket de Docker ni Podman dentro.
- `ARQ_CONSTRUCTOR_SIN_RED=1`: agrega `--unshare-net`.
- Sin bwrap: error. Correr sin aislar exige **las dos cosas**: `MINIMAX_SIN_AISLAR=1` y el argumento
  `--confirmar-sin-aislar`; escribe «SIN AISLAR» a stderr.

Agregar a la suite:

```bash
@test "sin ARQ_CONSTRUCTOR_DOCKER no hay socket de docker" {
  [ -S /var/run/docker.sock ] || [ -S /run/docker.sock ] || skip "sin docker en esta máquina"
  run ejecutar_constructor_aislado "$R" -- bash -c '{ test -S /var/run/docker.sock || test -S /run/docker.sock; } && echo visible || echo oculto'
  [[ "$output" == *oculto* ]]
}
@test "con ARQ_CONSTRUCTOR_DOCKER=1 el socket está y se avisa" {
  [ -S /var/run/docker.sock ] || [ -S /run/docker.sock ] || skip "sin docker en esta máquina"
  ARQ_CONSTRUCTOR_DOCKER=1 run ejecutar_constructor_aislado "$R" -- bash -c '{ test -S /var/run/docker.sock || test -S /run/docker.sock; } && echo visible'
  [[ "$output" == *visible* && "$output" == *"equivale a root"* ]]
}
@test "ARQ_CONSTRUCTOR_SIN_RED=1 deja sin red" {
  ARQ_CONSTRUCTOR_SIN_RED=1 run ejecutar_constructor_aislado "$R" -- bash -c 'cat /sys/class/net/*/operstate 2>/dev/null | grep -c up || true'
  [[ "$output" == *0* ]]
}
@test "sin bwrap falla cerrado" {
  ARQ_BWRAP=/no/existe run ejecutar_constructor_aislado "$R" -- true
  [ "$status" -ne 0 ]; [[ "$output" == *bwrap* ]]
}
@test "MINIMAX_SIN_AISLAR=1 sin confirmar no basta" {
  ARQ_BWRAP=/no/existe MINIMAX_SIN_AISLAR=1 run ejecutar_constructor_aislado "$R" -- true
  [ "$status" -ne 0 ]
}
@test "con las dos confirmaciones corre sin aislar y lo dice" {
  ARQ_BWRAP=/no/existe MINIMAX_SIN_AISLAR=1 run ejecutar_constructor_aislado "$R" --confirmar-sin-aislar -- bash -c "cat ~/.ssh/id_ed25519"
  [ "$status" -eq 0 ]; [[ "$output" == *"$S_SSH"* && "$output" == *"SIN AISLAR"* ]]
}
```

Agregar `ARQ_CONSTRUCTOR_DOCKER ARQ_CONSTRUCTOR_ESCRIBIBLES ARQ_CONSTRUCTOR_SIN_RED MINIMAX_SIN_AISLAR` al `unset` de
`aislar_entorno`.

Verificación: `bats skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats`.

## Tarea 3: `minimax-construye.sh` usa el aislamiento **solo en la ruta del runner de Studio**, con prueba de humo real

**Alcance (corrección de dev-2e, 28-nov):** el CLAUDE.md global de César dice que MiniMax y el constructor usan
`bypassPermissions` «sin sandbox adicional». El aislamiento lo pidió el diseño de Hefesto Studio para los trabajos que
vienen de su cola, no para todos los constructores. Por eso **el comportamiento por defecto de `minimax-construye.sh`
no cambia en nada**.

- El aislamiento se activa solo con `ARQ_CONSTRUCTOR_AISLADO=1`, que fija el runner de Studio (S2) al tomar un trabajo
  de su cola. Con la variable: cargar `aislar-constructor.sh` y envolver `claude-switch minimax …` con
  `ejecutar_constructor_aislado "$REPO" -- …`, con `MINIMAX_KEY_FILE="$CUENTA_RUTA"`, `--strict-mcp-config` y
  `DISABLE_AUTOUPDATER=1`. Sin la variable: la llamada actual, idéntica byte a byte en sus argumentos (incluida la
  condición `MINIMAX_SIN_MCP`).
- El `tee` al log queda fuera. La línea de arranque del log agrega `aislado=si|no` (y `docker=si|no` cuando aplica).
- Test nuevo (en `tests/aislar-constructor.bats` o la suite de `minimax-construye` si ya stubea `claude-switch` y la
  elección de cuenta): sin `ARQ_CONSTRUCTOR_AISLADO`, `minimax-construye.sh` **no** invoca bwrap (un `ARQ_BWRAP`
  falso que deja una marca no se ejecuta) y el log dice `aislado=no`; con `ARQ_CONSTRUCTOR_AISLADO=1`, sí lo invoca y
  el log dice `aislado=si`. Si las suites actuales no permiten simular la elección de cuenta sin tocar archivos
  prohibidos, documenta el motivo en `bloqueo.md` y deja la integración probada a mano (comando y salida en
  `verificacion.txt`). Agregar `ARQ_CONSTRUCTOR_AISLADO` al `unset` de `aislar_entorno`.
- **Prueba de humo real** (no un `claude-switch` falso), registrada con `verificar.sh 3`: en un repo de prueba fuera
  de `/tmp`, `ejecutar_constructor_aislado "$R" -- claude-switch minimax -p 'crea ok.txt con el texto listo, corre
  git status y node -v y php -v' --max-turns 5 --permission-mode bypassPermissions --strict-mcp-config`, con salida
  0, `ok.txt` creado y la salida en `verificacion.txt`. Si los hooks de la copia efímera o el binario de Claude
  fallan dentro, se corrige en `aislar-constructor.sh` (nunca relajando una máscara) o se documenta en `bloqueo.md`.
- Segunda prueba de humo: en un repo Laravel con `vendor/` ya instalado (puede ser este mismo scaffold de prueba o
  uno chico creado para la prueba), `vendor/bin/pest --version` y `node -v` corren dentro.

Verificación: `bats skills/minimax-con-arquitecto-claude/tests/` (suite completa en verde) más las dos pruebas de
humo.

## Tarea 4: documentación y riesgos residuales

`SKILL.md`, sección «Constructor aislado (solo runner de Studio)»: que el comportamiento por defecto no cambia y se
activa con `ARQ_CONSTRUCTOR_AISLADO=1`; qué ve y qué no, variables (`ARQ_CONSTRUCTOR_DOCKER`,
`ARQ_CONSTRUCTOR_SIN_RED`, `ARQ_CONSTRUCTOR_ESCRIBIBLES`, `MINIMAX_SIN_AISLAR` + `--confirmar-sin-aislar`), y lo que
deja de funcionar dentro: Docker para suites sin la variable, `composer install` con paquetes privados (sin
`auth.json` ni `GH_TOKEN`), servicios de localhost por socket Unix. **Riesgo residual explícito**: la red sigue
compartida (localhost: Redis sin clave, MariaDB, otros servicios del Xeon, sockets abstractos) hasta S0b;
`ARQ_CONSTRUCTOR_SIN_RED=1` lo corta para tareas que no instalan dependencias. El log de cada corrida repite ese aviso.

Verificación final (con `verificar.sh … final`):
- `bats skills/minimax-con-arquitecto-claude/tests/`
- `bats --formatter tap skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats | grep -c '# skip' | grep -qx 0`
  (en el Xeon no se acepta ningún salto)
- `shellcheck skills/minimax-con-arquitecto-claude/scripts/aislar-constructor.sh skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Usuario `hefesto-runner`, netns con proxy de lista blanca, proxy de inferencia (S0b/S2).
- Constructores Claude lanzados con `claude -p` (necesitan credenciales de Claude; S0b).
- Cambiar el aislamiento de Codex o Gemini, o cualquier archivo prohibido del arnés.
- Push o merge a `main` de `config-claude` (la skill viva corre desde `main`).

PLAN_LISTO
