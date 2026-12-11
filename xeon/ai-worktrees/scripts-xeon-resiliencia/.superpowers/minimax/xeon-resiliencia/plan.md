# Plan: resiliencia del Xeon (vigía externo, respaldo cifrado, recuperación tras reinicio)

Repo: `buguenocesar92/scripts`, rama `feat/xeon-resiliencia` (worktree `~/ai-worktrees/scripts-xeon-resiliencia`).
Todo lo nuevo vive en `xeon-resiliencia/` (mismo esquema que `minimax-nocturno/`: scripts, `systemd/`, `tests/`,
`README.md`). Español en comentarios y mensajes; identificadores en inglés o español como el resto del repo.

Objetivo aprobado por César: el Xeon es punto único de falla (CI de Graneros y Hefesto, sesiones de Claude, timers).
Tres piezas: (1) vigía EXTERNO que avise por Telegram si el Xeon deja de dar latido; (2) respaldo CIFRADO con age de
la configuración del Xeon sin secretos; (3) recuperación automática tras reinicio (`recuperar-xeon.service`).

## Diagnóstico

- `~/bin/reabrir-sesiones:6-9`: la lista de sesiones a reabrir está escrita a mano (`IDS=(...)`, 10 UUID del 28-nov).
  Tras el próximo reinicio esa lista ya no sirve; no hay ningún registro que se mantenga al día.
- `~/bin/reabrir-sesiones:10-14`: reabre todo en una única sesión tmux `reabiertas` y sin `--remote-control`; se
  pierde el nombre de la sesión tmux original y el Remote Control.
- `~/bin/sesion-rc:7` hace `exec tmux attach` y `:9-10` `exec tmux new-session` (con terminal): sirve para una
  persona, no para un servicio sin TTY. Su línea de comando (`claude --resume $id --remote-control $nombre; echo; ...;
  read`) es la que hay que reproducir, pero en modo `-d`.
- `~/.claude/sessions/<pid>.json` (lo escribe Claude Code por cada proceso): trae `pid`, `sessionId`, `cwd`, `kind`
  (`interactive`), `entrypoint` (`cli` = chat interactivo; `sdk-cli` = carril headless `claude -p`), `name` y `tmux`
  con formato `<sesión>:@<ventana>.%<panel>` (p. ej. `hefesto-obsidian:@6.%6`). Junto a cada `.json` hay un
  `<pid>.<hash>.key`: **nunca se abre** (el registro lee solo `*.json`). Tras un cuelgue quedan `.json` huérfanos: la
  vida se confirma con `/proc/<pid>/cmdline` conteniendo `claude`.
- `~/.config/systemd/user/claude-rc.service:3` usa `After=network-online.target`: en el administrador `--user` ese
  target no existe (las unidades de usuario no ordenan contra unidades de sistema), así que no espera red. La espera de
  red tiene que hacerse dentro del script (`ip -4 route show default`).
- Unidades `--user` esenciales que hoy se revisan a mano tras un reinicio: `disco-guardian.service`
  (`disco-guardian.service:5`), `reporte-proyectos.timer` (`reporte-proyectos.timer:5`, cada 30 min),
  `ci-xeon-despachador.service`, `ci-xeon-despachador-personal.service`, `claude-rc.service` (todas en
  `~/.config/systemd/user/default.target.wants/` salvo el timer). Linger del usuario: `Linger=yes` (las `--user`
  arrancan sin sesión gráfica).
- Un servicio `Type=oneshot` que crea el servidor tmux lo deja dentro de su cgroup: si el servicio se detiene, systemd
  mata a todas las sesiones. Por eso `recuperar-xeon` crea sesiones nuevas con `systemd-run --user --scope -- tmux ...`
  (el servidor queda en su propio scope) y la unidad lleva `KillMode=process` + `RemainAfterExit=yes`.
- `~/bin/carga-segura:12` lee `~/.config/carga-segura.max`; `~/.config/systemd/user/ci-xeon-despachador.service.d/`
  trae `slots.conf`, `zz-prioridad-slots.conf` y copias `slots.conf.bak-1345`, `slots.conf.bak-prestamo-20261123`:
  las copias `.bak*` se excluyen del respaldo (ruido; pueden traer valores viejos).
- `~/bin/reporte-proyectos:35` y `~/.local/bin/avisar-telegram:3-4`: el aviso se manda con
  `avisar-telegram "<texto>"` y la regla es **solo estados, nombres y conteos**. Todo aviso nuevo la respeta.
- **Ya existe un latido externo**: `/etc/systemd/system/xeon-heartbeat.timer:8` (`OnUnitActiveSec=5min`) dispara
  `/usr/local/sbin/xeon-heartbeat.sh:18` que hace `curl` a la URL de `/etc/xeon-heartbeat.url:12` (host
  `hc-ping.com`, healthchecks.io; el UUID de la URL es secreto y no se leyó). No sabemos si ese check avisa por
  Telegram. Este plan NO lo toca: el vigía nuevo es propio, firmado y convive con él (ver «Elección del vigía» y
  «Fuera de alcance»).
- Llaves age conocidas: `age1t0mjy0cv6dpyj72gmazaj35ahsgs2hmx5xvnyczw30tellzwveuq0ky9sa` es la de César para
  `secretos-graneros` (memoria `secretos_sops_ecosistema`), con la privada **en el propio Xeon**
  (`~/.config/sops/age/keys.txt`): un respaldo del Xeon cifrado solo a ella no se puede abrir si el Xeon muere.
  Por eso el destinatario es **parámetro** (`XR_DESTINATARIO` o `~/.config/xeon-resiliencia/destinatario`); el plan no
  fija ninguna llave. Sin destinatario válido el respaldo sale con 2 y no escribe nada.
- `/etc/apparmor.d/codex-bwrap` no pertenece a ningún paquete (`dpkg -S` falla): criterio para «perfiles propios» =
  archivos de primer nivel de `/etc/apparmor.d` que `dpkg -S` no reconoce.
- Unidades de sistema propias en `/etc/systemd/system`: `blindaje-xeon.service`, `ci-xeon-*.{service,timer}`,
  `ci-xeon-vm@.service.d/`, `xeon-heartbeat.{service,timer}`; drop-ins en `*.service.d/` (`ssh`, `docker`,
  `tailscaled`, `user@`, `user-1000.slice`...). Se respaldan `*xeon*` y los drop-ins `zz-*`.
- Patrón de tests del repo: `minimax-nocturno/tests/minimax-nocturno.bats:9-37` (HOME y estado en
  `$BATS_TEST_TMPDIR`, stubs en un `bin/` propio al frente de PATH, `STUB_LOG`). Se sigue igual.

### Elección del vigía (Cloudflare Worker, no el VPS municipal)

| | Worker en la cuenta personal de Cloudflare | cron en el VPS municipal (root@100.70.63.120) |
|---|---|---|
| Superficie nueva | 1 ruta HTTPS `POST /latido` con HMAC + ventana de 5 min + anti-replay; sin puertos ni llaves SSH nuevas | una llave del Xeon con acceso SSH al VPS (aunque sea `command=` forzado) o un puerto HTTP nuevo en el VPS |
| Entidades | todo en la cuenta personal de César (Hefesto); nada toca Graneros | el VPS es municipal y tendría que guardar el token del bot de Telegram personal: mezcla entidades |
| Independencia | no depende del Xeon, ni de Tailscale, ni de la VPN, ni del VPS (que también se cae: cPanel/Caddy, memoria `vps-municipal-parchado-y-reinicio`) | depende de Tailscale y del VPS |
| Costo | KV gratis: 1 escritura por latido (cada 2 min = 720/día) + transiciones, bajo el tope de 1.000 escrituras/día del plan gratis | ninguno |

Se elige el **Worker**: menor superficie, cero mezcla de entidades, sin acceso nuevo al VPS de producción municipal.
El Worker guarda solo `ultimo` (marca unix) y `estado` (`ok|caido`); no recibe ni guarda nada más del Xeon.

## Patrones de diseño (Refactoring Guru)

**No**. Son scripts cortos y procedimentales; lo único compartido (lista negra y empaquetado del respaldo) es una
librería de funciones con dos usuarios (`respaldo-config` y `respaldo-config-root`), sin la variación de ≥3 casos que
justificaría Strategy o Template Method.

## Reglas para el constructor

- TDD por tarea: escribir el test COMPLETO tal cual, registrar el rojo con `verificar.sh ... --rojo`, implementar,
  registrar el verde, commitear con `git commit --only -- <rutas>` (mensaje en español, sin atribución a IA).
- Los scripts se dejan ejecutables (`chmod +x`) y se agregan con el bit puesto.
- Prohibido tocar `.githooks/`, la skill del arquitecto, `~/bin`, `~/.config`, `/etc` o cualquier archivo fuera de
  `xeon-resiliencia/`. Nada de push, PR ni instalación (`systemctl enable`, `wrangler deploy`, `sudo`).
- Ningún test ni script lee `.env`, tokens ni llaves reales; los tests usan solo `$BATS_TEST_TMPDIR`.
- El pre-commit del repo rechaza cualquier archivo con una cabecera de llave privada PEM completa o una línea que
  empiece con la marca de llave secreta de age: en tests y código esos textos van partidos en dos literales, como ya
  están en este plan. No desactivar el hook.
- Variable `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Tarea 1: librería de respaldo + respaldo de usuario (timer diario)

Archivos:
- `xeon-resiliencia/lib/respaldo.sh` (nuevo, se carga con `source`, sin bit de ejecución)
- `xeon-resiliencia/respaldo-config` (nuevo, ejecutable)
- `xeon-resiliencia/systemd/xeon-respaldo.service`, `xeon-resiliencia/systemd/xeon-respaldo.timer` (nuevos)
- `xeon-resiliencia/tests/respaldo-config.bats` (nuevo)

Contrato de `lib/respaldo.sh` (implementación exacta):

```bash
# shellcheck shell=bash
# Funciones comunes del respaldo cifrado de la configuración del Xeon (respaldo-config y respaldo-config-root).
# Se cargan con `source`. Nunca imprimen el contenido de un archivo: solo rutas y conteos.

# excluido_por_nombre <ruta>: 0 si el nombre indica un secreto o una copia vieja (lista negra explícita).
excluido_por_nombre() {
  local b; b="$(basename -- "$1")"; b="${b,,}"
  case "$b" in
    .env|.env.*|*.env|*.key|*.pem|*.crt|*.p12|*.pfx|*.age|*.gpg|*.asc|*.kdbx|id_*|keys.txt|*token*|*secret*|*password*|*passwd*|*credential*|*.bak|*.bak-*|*.orig) return 0 ;;
  esac
  return 1
}

# tiene_secreto <archivo>: 0 si el contenido parece traer un secreto (asignación literal o formato de llave conocido).
# Una asignación cuyo valor empieza con $ (p. ej. GH_TOKEN="${tok}" o "$(gh auth token)") no cuenta: no es literal.
tiene_secreto() {
  grep -qaiE "(token|secret|secreto|password|passwd|api[_-]?key|private[_-]?key|client[_-]?secret)[a-z0-9_]*[[:space:]]*[=:][[:space:]]*[\"']?[^[:space:]\$\"'{(]" "$1" \
    || grep -qaE -- '-----BEGIN [A-Z ]*PRIVATE KEY-----|AGE-SECRET-KEY-1|ghp_[A-Za-z0-9]{20,}|github_pat_[A-Za-z0-9_]{20,}|xox[abp]-[A-Za-z0-9-]{10,}|sk-[A-Za-z0-9_-]{20,}|[0-9]{8,10}:[A-Za-z0-9_-]{35}' "$1"
}

# destinatario_valido <texto>: 0 si es una llave pública age (bech32, 62 caracteres).
destinatario_valido() { [[ "$1" =~ ^age1[02-9ac-hj-np-z]{58}$ ]]; }

# leer_destinatario <home>: imprime el destinatario de XR_DESTINATARIO o de <home>/.config/xeon-resiliencia/destinatario.
leer_destinatario() {
  local d="${XR_DESTINATARIO:-}"
  [[ -n "$d" ]] || d="$(head -n1 "$1/.config/xeon-resiliencia/destinatario" 2>/dev/null | tr -d '[:space:]')"
  if ! destinatario_valido "$d"; then
    echo "respaldo: falta un destinatario age válido (XR_DESTINATARIO o $1/.config/xeon-resiliencia/destinatario)" >&2
    return 2
  fi
  printf '%s\n' "$d"
}

# recolectar <raiz> <ruta-relativa> [patron]: imprime (separado por NUL, relativo a <raiz>) cada archivo o enlace bajo
# la ruta; si es directorio y hay patrón, solo los nombres de primer nivel que calzan. Ruta inexistente: nada.
recolectar() {
  local raiz="$1" rel="$2" patron="${3:-}"
  local p="$raiz/$rel"
  if [[ -d "$p" && ! -L "$p" ]]; then
    if [[ -n "$patron" ]]; then
      find "$p" -mindepth 1 -maxdepth 1 \( -type f -o -type l \) -name "$patron" -printf "$rel/%P\0"
    else
      find "$p" -mindepth 1 \( -type f -o -type l \) -printf "$rel/%P\0"
    fi
  elif [[ -e "$p" || -L "$p" ]]; then
    printf '%s\0' "$rel"
  fi
}

# empaquetar <raiz> <destinatario> <dir-destino> <prefijo>: lee rutas relativas a <raiz> (NUL) por stdin, aplica la
# lista negra (nombre siempre; contenido solo a archivos, no a enlaces), arma tar con MANIFIESTO (+ incluido,
# - excluido; solo rutas) y lo cifra con age. El tar en claro nunca toca el disco. Conserva los últimos
# XR_CONSERVAR (14) del prefijo. Imprime "respaldo: N incluidos, M excluidos -> <archivo>".
empaquetar() {
  local raiz="$1" dest="$2" dir="$3" prefijo="$4" rel tmp salida n=0 m=0
  local -a incluidos=()
  tmp="$(mktemp -d)"; chmod 700 "$tmp"
  : > "$tmp/MANIFIESTO"
  while IFS= read -r -d '' rel; do
    if excluido_por_nombre "$rel" || { [[ ! -L "$raiz/$rel" ]] && tiene_secreto "$raiz/$rel"; }; then
      printf -- '- /%s\n' "$rel" >> "$tmp/MANIFIESTO"; m=$((m + 1))
    else
      printf -- '+ /%s\n' "$rel" >> "$tmp/MANIFIESTO"; incluidos+=("$rel"); n=$((n + 1))
    fi
  done
  mkdir -p "$dir"; chmod 700 "$dir"
  salida="$dir/$prefijo-$(date +%Y%m%d-%H%M%S).tar.age"
  if ! { if ((n > 0)); then printf '%s\0' "${incluidos[@]}"; fi \
         | tar -cf - -C "$tmp" MANIFIESTO -C "$raiz" --null --no-recursion -T - \
         | "${XR_AGE:-age}" -r "$dest" -o "$salida.parcial"; }; then
    rm -rf -- "$tmp" "$salida.parcial"; echo "respaldo: falló tar o age" >&2; return 1
  fi
  rm -rf -- "$tmp"
  mv -- "$salida.parcial" "$salida"; chmod 600 "$salida"
  find "$dir" -maxdepth 1 -name "$prefijo-*.tar.age" -printf '%f\n' | sort | head -n "-${XR_CONSERVAR:-14}" \
    | while IFS= read -r viejo; do rm -f -- "${dir:?}/$viejo"; done
  echo "respaldo: $n incluidos, $m excluidos -> $salida"
}
```

Contrato de `respaldo-config` (implementación exacta):

```bash
#!/usr/bin/env bash
# respaldo-config: respaldo cifrado (age) de la configuración de USUARIO del Xeon, sin secretos. Lo corre
# xeon-respaldo.timer cada día. Fuentes: ~/.config/systemd/user (unidades, drop-ins y enlaces de habilitación),
# ~/.config/ci-xeon/*.conf, ~/.config/carga-segura.max, ~/.config/xeon-resiliencia/unidades.txt y los scripts de ~/bin
# carga-segura, disco-guardian, reporte-proyectos, sesion-rc y reabrir-sesiones.
# Destinatario: XR_DESTINATARIO o ~/.config/xeon-resiliencia/destinatario (llave pública age, obligatoria).
# Destino: XR_DESTINO o ~/respaldos/xeon-config (apuntarlo a una carpeta sincronizada fuera del Xeon).
set -euo pipefail
AQUI="$(cd "$(dirname "$(readlink -f "$0")")" && pwd)"
# shellcheck source=/dev/null
source "$AQUI/lib/respaldo.sh"
destinatario="$(leer_destinatario "$HOME")" || exit 2
h="${HOME#/}"
{
  recolectar / "$h/.config/systemd/user"
  recolectar / "$h/.config/ci-xeon" '*.conf'
  recolectar / "$h/.config/carga-segura.max"
  recolectar / "$h/.config/xeon-resiliencia" 'unidades.txt'
  for s in carga-segura disco-guardian reporte-proyectos sesion-rc reabrir-sesiones; do recolectar / "$h/bin/$s"; done
} | empaquetar / "$destinatario" "${XR_DESTINO:-$HOME/respaldos/xeon-config}" xeon-usuario
```

`systemd/xeon-respaldo.service` (exacto):

```ini
[Unit]
Description=Respaldo cifrado (age) de la configuración de usuario del Xeon, sin secretos

[Service]
Type=oneshot
Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=/home/cesar/Dev/scripts/xeon-resiliencia/respaldo-config
Nice=10
IOSchedulingClass=idle
TimeoutStartSec=15min
```

`systemd/xeon-respaldo.timer` (exacto):

```ini
[Unit]
Description=Respaldo diario de la configuración del Xeon

[Timer]
OnCalendar=daily
RandomizedDelaySec=30min
Persistent=true

[Install]
WantedBy=timers.target
```

Test COMPLETO primero, `xeon-resiliencia/tests/respaldo-config.bats`:

```bash
#!/usr/bin/env bats
# shellcheck disable=SC2154  # $output, $status y $stderr los asigna `run` de bats
# respaldo-config: qué entra, qué queda fuera (lista negra explícita), cifrado, retención y unidades.
bats_require_minimum_version 1.5.0

RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
SCRIPT="$RAIZ/respaldo-config"
DEST_OK="age1t0mjy0cv6dpyj72gmazaj35ahsgs2hmx5xvnyczw30tellzwveuq0ky9sa"
AGE_REAL="$(command -v age || true)"
AGE_KEYGEN_REAL="$(command -v age-keygen || true)"

setup() {
  export HOME="$BATS_TEST_TMPDIR/home"
  export XR_DESTINO="$BATS_TEST_TMPDIR/salida"
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"; : > "$STUB_LOG"
  unset XR_DESTINATARIO XR_AGE XR_CONSERVAR
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  # age falso: registra los argumentos y copia stdin a -o tal cual, para poder listar el tar en el test.
  cat > "$B/age" <<'EOF'
#!/usr/bin/env bash
echo "age $*" >> "$STUB_LOG"
out=""; while [[ $# -gt 0 ]]; do [[ "$1" == "-o" ]] && out="$2"; shift; done
cat > "$out"
EOF
  chmod +x "$B/age"; export PATH="$B:$PATH"
  U="$HOME/.config/systemd/user"
  mkdir -p "$U/ci-xeon-despachador.service.d" "$U/default.target.wants" "$HOME/bin" \
    "$HOME/.config/ci-xeon" "$HOME/.config/xeon-resiliencia"
  echo "[Service]" > "$U/disco-guardian.service"
  echo "[Service]" > "$U/ci-xeon-despachador.service.d/slots.conf"
  echo "[Service]" > "$U/ci-xeon-despachador.service.d/slots.conf.bak-1345"
  ln -s ../disco-guardian.service "$U/default.target.wants/disco-guardian.service"
  printf '[Service]\nEnvironment=GH_TOKEN=ghp_abcdefghijklmnopqrstuvwxyz0123\n' > "$U/con-token-literal.service"
  # shellcheck disable=SC2016
  printf 'MUNI="$(gh auth token --user x)"\nGH_TOKEN="${tok:-}"\n' > "$HOME/bin/reporte-proyectos"
  for s in carga-segura disco-guardian sesion-rc reabrir-sesiones; do echo '#!/usr/bin/env bash' > "$HOME/bin/$s"; done
  echo 'no-incluir' > "$HOME/bin/otro-script"
  echo 3 > "$HOME/.config/carga-segura.max"
  echo 'SLOTS=7' > "$HOME/.config/ci-xeon/slots.conf"
  printf 'BOT=123456789:%s\n' "$(printf 'A%.0s' {1..35})" > "$HOME/.config/ci-xeon/telegram.conf"
  echo 'x' > "$HOME/.config/ci-xeon/.env"
  echo 'x' > "$HOME/.config/ci-xeon/notas.txt"
  echo "$DEST_OK" > "$HOME/.config/xeon-resiliencia/destinatario"
  H="${HOME#/}"
}

ultimo() { find "$XR_DESTINO" -maxdepth 1 -name 'xeon-usuario-*.tar.age' | sort | tail -1; }
listado() { tar -tf "$(ultimo)"; }
manifiesto() { tar -xOf "$(ultimo)" MANIFIESTO; }

@test "incluye unidades, drop-ins, enlaces de habilitación, los scripts listados de ~/bin y los .conf" {
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == "respaldo: "*" incluidos, "*" excluidos -> $XR_DESTINO/xeon-usuario-"*".tar.age" ]]
  l="$(listado)"
  for r in .config/systemd/user/disco-guardian.service \
           .config/systemd/user/ci-xeon-despachador.service.d/slots.conf \
           .config/systemd/user/default.target.wants/disco-guardian.service \
           .config/carga-segura.max .config/ci-xeon/slots.conf \
           bin/carga-segura bin/disco-guardian bin/reporte-proyectos bin/sesion-rc bin/reabrir-sesiones; do
    grep -qxF "$H/$r" <<<"$l" || { echo "falta $r"; return 1; }
  done
  grep -qx MANIFIESTO <<<"$l"
}

@test "el enlace de habilitación se guarda como enlace, no como copia" {
  run "$SCRIPT"; [ "$status" -eq 0 ]
  tar -tvf "$(ultimo)" | grep -q "default.target.wants/disco-guardian.service -> ../disco-guardian.service"
}

@test "excluye por nombre: .env y copias .bak; por contenido: token literal de bot y de GitHub" {
  run "$SCRIPT"; [ "$status" -eq 0 ]
  l="$(listado)"; m="$(manifiesto)"
  ! grep -qF ".config/ci-xeon/.env" <<<"$l"   # .env ni siquiera se recolecta (solo *.conf)
  for r in .config/systemd/user/ci-xeon-despachador.service.d/slots.conf.bak-1345 \
           .config/ci-xeon/telegram.conf .config/systemd/user/con-token-literal.service; do
    ! grep -qxF "$H/$r" <<<"$l" || { echo "no debía entrar $r"; return 1; }
    grep -qxF -- "- /$H/$r" <<<"$m" || { echo "el MANIFIESTO no marca $r"; return 1; }
  done
}

@test "conserva el script que solo usa \$(gh auth token) o \${tok}: no es un secreto literal" {
  run "$SCRIPT"; [ "$status" -eq 0 ]
  grep -qxF "$H/bin/reporte-proyectos" <<<"$(listado)"
  grep -qxF -- "+ /$H/bin/reporte-proyectos" <<<"$(manifiesto)"
}

@test "no incluye scripts de ~/bin fuera de la lista ni archivos de ci-xeon que no son .conf" {
  run "$SCRIPT"; [ "$status" -eq 0 ]
  l="$(listado)"
  ! grep -qF "bin/otro-script" <<<"$l"
  ! grep -qF ".config/ci-xeon/notas.txt" <<<"$l"
}

@test "cifra con age al destinatario configurado y no deja tar en claro ni parciales" {
  run "$SCRIPT"; [ "$status" -eq 0 ]
  grep -qE "^age -r $DEST_OK -o $XR_DESTINO/xeon-usuario-[0-9]{8}-[0-9]{6}\.tar\.age\.parcial$" "$STUB_LOG"
  [ "$(find "$XR_DESTINO" -type f | wc -l)" -eq 1 ]
  [ "$(stat -c %a "$(ultimo)")" = 600 ]
  [ "$(stat -c %a "$XR_DESTINO")" = 700 ]
}

@test "XR_DESTINATARIO manda sobre el archivo" {
  otra="age1qmyrygg09z5uzyhpw5yhfnyd3kzfrq9442fj5lpvad68nfmzzgsqpefjfk"
  XR_DESTINATARIO="$otra" run "$SCRIPT"; [ "$status" -eq 0 ]
  grep -q "^age -r $otra " "$STUB_LOG"
}

@test "sin destinatario válido sale 2, no llama a age y no escribe nada" {
  rm "$HOME/.config/xeon-resiliencia/destinatario"
  XR_DESTINATARIO="age1malo" run --separate-stderr "$SCRIPT"
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"destinatario age válido"* ]]
  [ ! -s "$STUB_LOG" ]
  [ ! -e "$XR_DESTINO" ]
}

@test "si age falla sale distinto de 0 y no deja archivos" {
  printf '#!/usr/bin/env bash\nexit 1\n' > "$B/age"
  run "$SCRIPT"
  [ "$status" -ne 0 ]
  [ -z "$(find "$XR_DESTINO" -type f 2>/dev/null)" ]
}

@test "retención: conserva los últimos XR_CONSERVAR del prefijo" {
  mkdir -p "$XR_DESTINO"
  for d in 20200101-000000 20200102-000000 20200103-000000; do : > "$XR_DESTINO/xeon-usuario-$d.tar.age"; done
  : > "$XR_DESTINO/xeon-sistema-20200101-000000.tar.age"
  XR_CONSERVAR=2 run "$SCRIPT"; [ "$status" -eq 0 ]
  [ "$(find "$XR_DESTINO" -name 'xeon-usuario-*.tar.age' | wc -l)" -eq 2 ]
  [ -e "$XR_DESTINO/xeon-usuario-20200103-000000.tar.age" ]
  [ -e "$XR_DESTINO/xeon-sistema-20200101-000000.tar.age" ]
}

@test "lista negra explícita por nombre" {
  # shellcheck source=/dev/null
  source "$RAIZ/lib/respaldo.sh"
  for n in .env .env.production app.env x.key x.pem x.crt id_ed25519 keys.txt gh-token GITHUB_TOKEN.txt \
           client_secret.json secreto.txt db_password credentials.json backup.age x.gpg slots.conf.bak-1345 x.bak x.orig; do
    excluido_por_nombre "/a/b/$n" || { echo "no excluye $n"; return 1; }
  done
  for n in slots.conf disco-guardian.service carga-segura.max reporte-proyectos zz-prioridad-slots.conf; do
    ! excluido_por_nombre "/a/b/$n" || { echo "excluye de más $n"; return 1; }
  done
}

@test "lista negra por contenido: formatos de llave y asignaciones literales" {
  # shellcheck source=/dev/null
  source "$RAIZ/lib/respaldo.sh"
  f="$BATS_TEST_TMPDIR/c"
  # La cabecera de llave va partida en dos literales: el pre-commit del repo bloquea el texto entero.
  # El token de GitHub también: red-team-fuzzer lo toma por un secreto real (github_pat_ + 22+ caracteres).
  for s in "-----BEGIN OPENSSH PRIVATE"" KEY-----" 'AGE-SECRET-KEY-1QQQQQQ' 'password: hunter2' 'API_KEY="abc"' \
           'Environment=CLIENT_SECRET=xyz' 'github_pat_ABCDEFGHIJKLMNOPQRST''UVWX'; do
    printf '%s\n' "$s" > "$f"; tiene_secreto "$f" || { echo "no detecta: $s"; return 1; }
  done
  # shellcheck disable=SC2016
  for s in 'EnvironmentFile=%h/.config/x/token.env' 'GH_TOKEN="${tok:-}"' 'tok="$(gh auth token)"' '--token=$X' 'SLOTS=7'; do
    printf '%s\n' "$s" > "$f"; ! tiene_secreto "$f" || { echo "falso positivo: $s"; return 1; }
  done
}

@test "con age real el archivo no trae texto en claro y se descifra con la llave" {
  [ -n "$AGE_REAL" ] && [ -n "$AGE_KEYGEN_REAL" ] || skip "age no instalado"
  "$AGE_KEYGEN_REAL" -o "$BATS_TEST_TMPDIR/k.txt" 2>/dev/null
  pub="$("$AGE_KEYGEN_REAL" -y "$BATS_TEST_TMPDIR/k.txt")"
  XR_AGE="$AGE_REAL" XR_DESTINATARIO="$pub" run "$SCRIPT"; [ "$status" -eq 0 ]
  ! grep -qa "disco-guardian" "$(ultimo)"
  "$AGE_REAL" -d -i "$BATS_TEST_TMPDIR/k.txt" "$(ultimo)" | tar -tf - | grep -qxF "$H/.config/systemd/user/disco-guardian.service"
}

@test "unidades: servicio oneshot al script del repo y timer diario persistente" {
  s="$RAIZ/systemd/xeon-respaldo.service"; t="$RAIZ/systemd/xeon-respaldo.timer"
  grep -qx 'Type=oneshot' "$s"
  grep -qx 'ExecStart=/home/cesar/Dev/scripts/xeon-resiliencia/respaldo-config' "$s"
  grep -qx 'OnCalendar=daily' "$t"
  grep -qx 'Persistent=true' "$t"
  grep -qx 'WantedBy=timers.target' "$t"
}
```

Verificación (rojo antes del código, verde después):

```bash
bash $S/verificar.sh xeon-resiliencia 1 --rojo 'bats xeon-resiliencia/tests/respaldo-config.bats'
bash $S/verificar.sh xeon-resiliencia 1 'bats xeon-resiliencia/tests/respaldo-config.bats && shellcheck xeon-resiliencia/respaldo-config xeon-resiliencia/lib/respaldo.sh'
```

Salida esperada del verde: `14 tests, 0 failures` (o `1..14` y todos `ok`; el de age real puede salir `skip` si age no
está) y shellcheck sin salida, exit 0.

Criterios: el tar en claro no se escribe nunca a disco; el MANIFIESTO lista solo rutas; los `.bak*` y los archivos con
secreto literal quedan fuera y marcados con `-`; exit 2 sin destinatario.

Commit: `git commit --only -m "xeon-resiliencia: respaldo cifrado diario de la configuración de usuario sin secretos" -- xeon-resiliencia/lib/respaldo.sh xeon-resiliencia/respaldo-config xeon-resiliencia/systemd/xeon-respaldo.service xeon-resiliencia/systemd/xeon-respaldo.timer xeon-resiliencia/tests/respaldo-config.bats`

## Tarea 2: respaldo de sistema (script para correr con sudo)

Archivos:
- `xeon-resiliencia/respaldo-config-root` (nuevo, ejecutable)
- `xeon-resiliencia/tests/respaldo-config-root.bats` (nuevo)

Contrato (implementación exacta):

```bash
#!/usr/bin/env bash
# respaldo-config-root: respaldo cifrado (age) de la configuración de SISTEMA del Xeon, sin secretos. Correr con sudo:
#   sudo ~/Dev/scripts/xeon-resiliencia/respaldo-config-root
# Fuentes: /etc/ci-xeon, /etc/systemd/system/*xeon* (unidades y sus .d), drop-ins /etc/systemd/system/*.d/zz-*,
# /usr/local/sbin/*xeon* y los perfiles de primer nivel de /etc/apparmor.d que no pertenecen a ningún paquete
# (dpkg -S falla; p. ej. codex-bwrap). Aplica la misma lista negra que respaldo-config.
# Deja xeon-sistema-*.tar.age en ~<SUDO_USER>/respaldos/xeon-config (o XR_DESTINO) y se lo entrega a SUDO_USER.
# XR_RAIZ (solo tests) antepone una raíz falsa a todas las rutas de sistema y permite correr sin root.
set -euo pipefail
AQUI="$(cd "$(dirname "$(readlink -f "$0")")" && pwd)"
# shellcheck source=/dev/null
source "$AQUI/lib/respaldo.sh"
R="${XR_RAIZ:-}"
if [[ -z "$R" && $EUID -ne 0 ]]; then echo "respaldo-config-root: correr con sudo" >&2; exit 2; fi
usuario="${SUDO_USER:-${XR_USUARIO:-}}"
if [[ -z "$usuario" ]]; then echo "respaldo-config-root: no sé de quién es el respaldo (SUDO_USER vacío)" >&2; exit 2; fi
casa="${XR_CASA:-$(getent passwd "$usuario" | cut -d: -f6)}"
destinatario="$(leer_destinatario "$casa")" || exit 2
DESTINO="${XR_DESTINO:-$casa/respaldos/xeon-config}"
XR_AGE="${XR_AGE:-$(command -v age || echo "$casa/.local/bin/age")}"; export XR_AGE
raiz="${R:-/}"
{
  recolectar "$raiz" etc/ci-xeon
  for p in "$raiz"/etc/systemd/system/*xeon* "$raiz"/etc/systemd/system/*.d/zz-* "$raiz"/usr/local/sbin/*xeon*; do
    if [[ -e "$p" || -L "$p" ]]; then recolectar "$raiz" "${p#"$raiz"/}"; fi
  done
  for p in "$raiz"/etc/apparmor.d/*; do
    if [[ -f "$p" ]] && ! dpkg -S "/etc/apparmor.d/${p##*/}" >/dev/null 2>&1; then recolectar "$raiz" "${p#"$raiz"/}"; fi
  done
} | sort -zu | empaquetar "$raiz" "$destinatario" "$DESTINO" xeon-sistema
if [[ -z "$R" ]]; then chown -R "$usuario:" "$DESTINO"; fi
```

Nota: con `raiz=/` el glob da `//etc/...` y `${p#"$raiz"/}` lo deja en `etc/...`; con raíz falsa queda igual relativo.

Test COMPLETO primero, `xeon-resiliencia/tests/respaldo-config-root.bats`:

```bash
#!/usr/bin/env bats
# shellcheck disable=SC2154  # $output, $status y $stderr los asigna `run` de bats
# respaldo-config-root: fuentes de sistema, perfiles AppArmor propios, lista negra y guardas de root/usuario.
bats_require_minimum_version 1.5.0

RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
SCRIPT="$RAIZ/respaldo-config-root"
DEST_OK="age1t0mjy0cv6dpyj72gmazaj35ahsgs2hmx5xvnyczw30tellzwveuq0ky9sa"

setup() {
  export XR_RAIZ="$BATS_TEST_TMPDIR/raiz" XR_CASA="$BATS_TEST_TMPDIR/casa" XR_USUARIO="tester"
  export XR_DESTINO="$BATS_TEST_TMPDIR/salida" XR_DESTINATARIO="$DEST_OK"
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"; : > "$STUB_LOG"
  unset SUDO_USER XR_AGE
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  cat > "$B/age" <<'EOF'
#!/usr/bin/env bash
echo "age $*" >> "$STUB_LOG"
out=""; while [[ $# -gt 0 ]]; do [[ "$1" == "-o" ]] && out="$2"; shift; done
cat > "$out"
EOF
  # dpkg falso: solo firefox pertenece a un paquete.
  cat > "$B/dpkg" <<'EOF'
#!/usr/bin/env bash
echo "dpkg $*" >> "$STUB_LOG"
[[ "$1" == "-S" && "$2" == "/etc/apparmor.d/firefox" ]] && { echo "apparmor: $2"; exit 0; }
exit 1
EOF
  chmod +x "$B"/*; export PATH="$B:$PATH"
  E="$XR_RAIZ/etc"
  mkdir -p "$E/ci-xeon" "$E/systemd/system/ci-xeon-vm@.service.d" "$E/systemd/system/ssh.service.d" \
    "$E/apparmor.d/abstractions" "$XR_RAIZ/usr/local/sbin" "$XR_CASA"
  echo 'SLOTS=7' > "$E/ci-xeon/despachador.conf"
  echo 'x' > "$E/ci-xeon/github-app.pem"
  echo 'x' > "$E/ci-xeon/runner.env"
  echo 'x' > "$E/ci-xeon/token-muni"
  echo 'GITHUB_TOKEN=ghp_abcdefghijklmnopqrstuvwxyz0123' > "$E/ci-xeon/despachador-extra.conf"
  echo '[Unit]' > "$E/systemd/system/xeon-heartbeat.service"
  echo '[Timer]' > "$E/systemd/system/xeon-heartbeat.timer"
  echo '[Service]' > "$E/systemd/system/ci-xeon-vm@.service.d/zz-limites.conf"
  echo '[Service]' > "$E/systemd/system/ssh.service.d/zz-tailscale.conf"
  echo '[Service]' > "$E/systemd/system/ssh.service.d/override.conf"
  echo '[Unit]' > "$E/systemd/system/docker.service"
  echo 'profile codex-bwrap {}' > "$E/apparmor.d/codex-bwrap"
  echo 'profile firefox {}' > "$E/apparmor.d/firefox"
  echo '# base' > "$E/apparmor.d/abstractions/base"
  echo '#!/bin/bash' > "$XR_RAIZ/usr/local/sbin/xeon-heartbeat.sh"
}

ultimo() { find "$XR_DESTINO" -maxdepth 1 -name 'xeon-sistema-*.tar.age' | sort | tail -1; }

@test "incluye /etc/ci-xeon, unidades *xeon*, drop-ins zz-*, sbin *xeon* y perfiles AppArmor propios" {
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  l="$(tar -tf "$(ultimo)")"
  for r in etc/ci-xeon/despachador.conf etc/systemd/system/xeon-heartbeat.service \
           etc/systemd/system/xeon-heartbeat.timer etc/systemd/system/ci-xeon-vm@.service.d/zz-limites.conf \
           etc/systemd/system/ssh.service.d/zz-tailscale.conf etc/apparmor.d/codex-bwrap \
           usr/local/sbin/xeon-heartbeat.sh; do
    grep -qxF "$r" <<<"$l" || { echo "falta $r"; return 1; }
  done
}

@test "deja fuera secretos, drop-ins ajenos, unidades ajenas, perfiles de paquete y subcarpetas de AppArmor" {
  run "$SCRIPT"; [ "$status" -eq 0 ]
  l="$(tar -tf "$(ultimo)")"
  for r in etc/ci-xeon/github-app.pem etc/ci-xeon/runner.env etc/ci-xeon/token-muni \
           etc/ci-xeon/despachador-extra.conf etc/systemd/system/ssh.service.d/override.conf \
           etc/systemd/system/docker.service etc/apparmor.d/firefox etc/apparmor.d/abstractions/base; do
    ! grep -qxF "$r" <<<"$l" || { echo "no debía entrar $r"; return 1; }
  done
  m="$(tar -xOf "$(ultimo)" MANIFIESTO)"
  grep -qxF -- "- /etc/ci-xeon/github-app.pem" <<<"$m"
  grep -qxF -- "- /etc/ci-xeon/despachador-extra.conf" <<<"$m"
  # ci-xeon-vm@.service.d/zz-limites.conf calza dos patrones (*xeon* y *.d/zz-*): entra una sola vez.
  [ "$(grep -cxF 'etc/systemd/system/ci-xeon-vm@.service.d/zz-limites.conf' <<<"$l")" -eq 1 ]
}

@test "pregunta a dpkg por la ruta real (sin la raíz falsa)" {
  run "$SCRIPT"; [ "$status" -eq 0 ]
  grep -qx "dpkg -S /etc/apparmor.d/codex-bwrap" "$STUB_LOG"
  ! grep -qF "$XR_RAIZ" <(grep '^dpkg' "$STUB_LOG")
}

@test "cifra al destinatario con prefijo xeon-sistema" {
  run "$SCRIPT"; [ "$status" -eq 0 ]
  grep -qE "^age -r $DEST_OK -o $XR_DESTINO/xeon-sistema-[0-9]{8}-[0-9]{6}\.tar\.age\.parcial$" "$STUB_LOG"
  [ "$(stat -c %a "$(ultimo)")" = 600 ]
}

@test "sin XR_RAIZ y sin ser root sale 2 sin tocar nada" {
  [ "$(id -u)" -ne 0 ] || skip "el test corre como root"
  unset XR_RAIZ
  run --separate-stderr "$SCRIPT"
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"correr con sudo"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "sin SUDO_USER ni XR_USUARIO sale 2" {
  unset XR_USUARIO
  run --separate-stderr "$SCRIPT"
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"SUDO_USER"* ]]
}

@test "sin destinatario válido sale 2" {
  XR_DESTINATARIO="nada" run "$SCRIPT"
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}
```

Verificación:

```bash
bash $S/verificar.sh xeon-resiliencia 2 --rojo 'bats xeon-resiliencia/tests/respaldo-config-root.bats'
bash $S/verificar.sh xeon-resiliencia 2 'bats xeon-resiliencia/tests/respaldo-config-root.bats && shellcheck xeon-resiliencia/respaldo-config-root'
```

Salida esperada del verde: 7 tests `ok`, shellcheck sin salida, exit 0.

Commit: `git commit --only -m "xeon-resiliencia: respaldo cifrado de la configuración de sistema (sudo)" -- xeon-resiliencia/respaldo-config-root xeon-resiliencia/tests/respaldo-config-root.bats`

## Tarea 3: vigía externo (latido firmado del Xeon + Cloudflare Worker)

Archivos:
- `xeon-resiliencia/latido` (nuevo, ejecutable)
- `xeon-resiliencia/systemd/xeon-latido.service`, `xeon-resiliencia/systemd/xeon-latido.timer` (nuevos)
- `xeon-resiliencia/vigia/worker.mjs` (nuevo)
- `xeon-resiliencia/vigia/worker.test.mjs` (nuevo)
- `xeon-resiliencia/vigia/wrangler.toml.ejemplo` (nuevo, sin secretos)
- `xeon-resiliencia/vigia/.gitignore` (nuevo: `wrangler.toml` y `.wrangler/`)
- `xeon-resiliencia/tests/latido.bats` (nuevo)

Protocolo: cuerpo exacto `{"host":"xeon","ts":<unix>}` (sin salto de línea); cabecera
`X-Latido-Firma: <hex de HMAC-SHA256(clave, cuerpo)>`; la clave es el texto de 64 hex de
`~/.config/xeon-resiliencia/latido.clave` (600) usado como bytes ASCII en ambos lados. El Worker acepta solo si la
firma vale, `|ahora - ts| ≤ 300 s` y `ts` es mayor que el último guardado (anti-replay). La URL viene de
`~/.config/xeon-resiliencia/latido.url` y debe calzar `^https://[A-Za-z0-9.-]+(:[0-9]+)?/latido$`.

`latido` (implementación exacta):

```bash
#!/usr/bin/env bash
# latido: manda un latido firmado (HMAC-SHA256) al vigía externo del Xeon (Cloudflare Worker). Lo dispara
# xeon-latido.timer cada 2 min. Si el Worker deja de recibirlo por más de UMBRAL_S, avisa por Telegram.
# Configuración (XR_CONF o ~/.config/xeon-resiliencia): latido.url (https://<host>/latido) y latido.clave (64 hex,
# permisos 600). La clave nunca va en la línea de comandos: la lee python desde el archivo.
set -euo pipefail
CONF="${XR_CONF:-$HOME/.config/xeon-resiliencia}"
clave="$CONF/latido.clave"
url="$(head -n1 "$CONF/latido.url" 2>/dev/null | tr -d '[:space:]')" || true
if [[ ! "$url" =~ ^https://[A-Za-z0-9.-]+(:[0-9]+)?/latido$ ]]; then
  echo "latido: URL ausente o inválida en $CONF/latido.url (se espera https://<host>/latido)" >&2; exit 2
fi
if [[ ! -f "$clave" || -L "$clave" ]]; then echo "latido: falta $clave" >&2; exit 2; fi
if [[ "$(stat -c %a "$clave")" != 600 ]]; then echo "latido: $clave debe tener permisos 600" >&2; exit 2; fi
if ! grep -qxE '[0-9a-f]{64}' "$clave"; then echo "latido: $clave debe ser una sola línea de 64 hex" >&2; exit 2; fi
cuerpo="{\"host\":\"xeon\",\"ts\":$(date +%s)}"
firma="$(printf '%s' "$cuerpo" | python3 -I -c 'import hashlib, hmac, sys
k = open(sys.argv[1], "rb").read().strip()
print(hmac.new(k, sys.stdin.buffer.read(), hashlib.sha256).hexdigest())' "$clave")"
curl -fsS --max-time 10 --retry 2 --proto =https -X POST -H 'Content-Type: application/json' \
  -H "X-Latido-Firma: $firma" --data-binary "$cuerpo" "$url" \
  || { echo "latido: el envío falló" >&2; exit 1; }
```

`vigia/worker.mjs` (implementación exacta):

```js
// Vigía externo del Xeon (Cloudflare Worker). Recibe un latido firmado (HMAC-SHA256) en POST /latido cada 2 min y,
// con un cron cada 5 min, avisa por Telegram cuando el último latido tiene más de UMBRAL_S segundos y cuando vuelve.
// Guarda solo dos claves en KV (binding VIGIA): `ultimo` (marca unix del último latido válido) y `estado` (ok|caido).
// Secretos (wrangler secret put): LATIDO_SECRETO, TELEGRAM_TOKEN, TELEGRAM_CHAT. Nunca se registran ni se devuelven.
const MAX_CUERPO = 256;
const VENTANA_S = 300;
const codificador = new TextEncoder();
const vacia = (status) => new Response(null, { status });

function hexABytes(hex) {
  if (typeof hex !== 'string' || !/^[0-9a-f]{64}$/.test(hex)) return null;
  const bytes = new Uint8Array(32);
  for (let i = 0; i < 32; i++) bytes[i] = parseInt(hex.slice(2 * i, 2 * i + 2), 16);
  return bytes;
}

export async function verificarFirma(secreto, cuerpo, firmaHex) {
  const firma = hexABytes(firmaHex);
  if (!secreto || !firma) return false;
  const clave = await crypto.subtle.importKey(
    'raw', codificador.encode(secreto), { name: 'HMAC', hash: 'SHA-256' }, false, ['verify']);
  return crypto.subtle.verify('HMAC', clave, firma, codificador.encode(cuerpo));
}

export async function recibirLatido(request, env, ahora = Date.now()) {
  if (request.method !== 'POST') return vacia(405);
  if (!env.LATIDO_SECRETO) return vacia(503);
  if (Number(request.headers.get('content-length') ?? 0) > MAX_CUERPO) return vacia(413);
  const cuerpo = await request.text();
  if (codificador.encode(cuerpo).length > MAX_CUERPO) return vacia(413);
  if (!(await verificarFirma(env.LATIDO_SECRETO, cuerpo, request.headers.get('x-latido-firma')))) return vacia(401);
  let ts;
  try { ts = JSON.parse(cuerpo).ts; } catch { return vacia(400); }
  if (!Number.isInteger(ts) || Math.abs(Math.floor(ahora / 1000) - ts) > VENTANA_S) return vacia(401);
  if (ts <= Number((await env.VIGIA.get('ultimo')) ?? 0)) return vacia(409);
  await env.VIGIA.put('ultimo', String(ts));
  return vacia(204);
}

export async function enviarTelegram(env, texto, f = fetch) {
  const r = await f(`https://api.telegram.org/bot${env.TELEGRAM_TOKEN}/sendMessage`, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ chat_id: env.TELEGRAM_CHAT, text: texto }),
  });
  if (!r.ok) throw new Error(`telegram respondió ${r.status}`);
}

// El estado se marca DESPUÉS de avisar: si Telegram falla, el próximo cron vuelve a intentar.
export async function revisar(env, ahora = Date.now(), enviar = enviarTelegram) {
  const ultimo = Number((await env.VIGIA.get('ultimo')) ?? 0);
  if (!ultimo) return 'sin-datos';
  const umbral = Number(env.UMBRAL_S ?? 600);
  const caido = (await env.VIGIA.get('estado')) === 'caido';
  const edad = Math.floor(ahora / 1000) - ultimo;
  if (edad > umbral) {
    if (caido) return 'sigue-caido';
    await enviar(env, `⚠️ Xeon sin latido hace ${Math.floor(edad / 60)} min: CI, sesiones y timers pueden estar detenidos.`);
    await env.VIGIA.put('estado', 'caido');
    return 'caido';
  }
  if (!caido) return 'ok';
  await enviar(env, '✅ Xeon volvió a dar latido.');
  await env.VIGIA.put('estado', 'ok');
  return 'recuperado';
}

export default {
  async fetch(request, env) {
    return new URL(request.url).pathname === '/latido' ? recibirLatido(request, env) : vacia(404);
  },
  async scheduled(_evento, env, ctx) {
    ctx.waitUntil(revisar(env));
  },
};
```

`vigia/wrangler.toml.ejemplo` (exacto):

```toml
# Copiar a wrangler.toml (ignorado por git) y completar el id del namespace KV. Secretos, con `wrangler secret put`:
#   LATIDO_SECRETO (los mismos 64 hex de ~/.config/xeon-resiliencia/latido.clave), TELEGRAM_TOKEN, TELEGRAM_CHAT.
name = "vigia-xeon"
main = "worker.mjs"
compatibility_date = "2026-11-01"

[triggers]
crons = ["*/5 * * * *"]

[[kv_namespaces]]
binding = "VIGIA"
id = "COMPLETAR_ID_DEL_NAMESPACE"

[vars]
UMBRAL_S = "600"
```

`vigia/.gitignore` (exacto):

```
wrangler.toml
.wrangler/
```

`systemd/xeon-latido.service` (exacto):

```ini
[Unit]
Description=Latido firmado del Xeon hacia el vigía externo (Cloudflare Worker)

[Service]
Type=oneshot
Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=/home/cesar/Dev/scripts/xeon-resiliencia/latido
TimeoutStartSec=60
```

`systemd/xeon-latido.timer` (exacto):

```ini
[Unit]
Description=Latido del Xeon cada 2 minutos

[Timer]
OnCalendar=*:0/2
AccuracySec=10s

[Install]
WantedBy=timers.target
```

Test COMPLETO primero (1/2), `xeon-resiliencia/vigia/worker.test.mjs`:

```js
// Tests del vigía externo: firma, ventana, anti-replay, tamaño, rutas, alertas y Telegram. Sin red: KV y fetch falsos.
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { createHmac } from 'node:crypto';
import vigia, { recibirLatido, revisar, enviarTelegram } from './worker.mjs';

const SECRETO = 'a'.repeat(64);
const AHORA = 1_800_000_000_000;
const S = Math.floor(AHORA / 1000);

class KV {
  constructor() { this.m = new Map(); }
  async get(k) { return this.m.has(k) ? this.m.get(k) : null; }
  async put(k, v) { this.m.set(k, String(v)); }
}
const entorno = (extra = {}) => ({
  LATIDO_SECRETO: SECRETO, TELEGRAM_TOKEN: 't0k3n', TELEGRAM_CHAT: '42', UMBRAL_S: '600', VIGIA: new KV(), ...extra,
});
const firmar = (cuerpo, secreto = SECRETO) => createHmac('sha256', secreto).update(cuerpo).digest('hex');
const cuerpoEn = (ts) => JSON.stringify({ host: 'xeon', ts });
const latido = (cuerpo, firma = firmar(cuerpo)) => new Request('https://vigia.example/latido', {
  method: 'POST', body: cuerpo, headers: firma ? { 'X-Latido-Firma': firma } : {},
});

test('latido bien firmado y reciente: 204 y guarda la marca', async () => {
  const env = entorno();
  const r = await recibirLatido(latido(cuerpoEn(S)), env, AHORA);
  assert.equal(r.status, 204);
  assert.equal(await env.VIGIA.get('ultimo'), String(S));
});

test('firma hecha con otro secreto: 401 y no guarda nada', async () => {
  const env = entorno();
  const c = cuerpoEn(S);
  const r = await recibirLatido(latido(c, firmar(c, 'b'.repeat(64))), env, AHORA);
  assert.equal(r.status, 401);
  assert.equal(await env.VIGIA.get('ultimo'), null);
});

test('sin cabecera de firma o con formato inválido: 401', async () => {
  const env = entorno();
  assert.equal((await recibirLatido(latido(cuerpoEn(S), ''), env, AHORA)).status, 401);
  assert.equal((await recibirLatido(latido(cuerpoEn(S), 'ZZ'), env, AHORA)).status, 401);
  assert.equal(await env.VIGIA.get('ultimo'), null);
});

test('marca fuera de la ventana de 5 min (pasado o futuro): 401', async () => {
  const env = entorno();
  assert.equal((await recibirLatido(latido(cuerpoEn(S - 301)), env, AHORA)).status, 401);
  assert.equal((await recibirLatido(latido(cuerpoEn(S + 301)), env, AHORA)).status, 401);
});

test('repetir el mismo latido (replay): 409', async () => {
  const env = entorno();
  const c = cuerpoEn(S);
  assert.equal((await recibirLatido(latido(c), env, AHORA)).status, 204);
  assert.equal((await recibirLatido(latido(c), env, AHORA)).status, 409);
});

test('cuerpo firmado pero no JSON: 400; ts no entero: 401', async () => {
  const env = entorno();
  assert.equal((await recibirLatido(latido('no-json'), env, AHORA)).status, 400);
  assert.equal((await recibirLatido(latido(JSON.stringify({ ts: '1' })), env, AHORA)).status, 401);
});

test('cuerpo mayor a 256 bytes: 413 aunque venga firmado', async () => {
  const c = JSON.stringify({ host: 'x'.repeat(300), ts: S });
  assert.equal((await recibirLatido(latido(c), entorno(), AHORA)).status, 413);
});

test('método distinto de POST: 405; otra ruta: 404; sin secreto configurado: 503', async () => {
  const env = entorno();
  assert.equal((await recibirLatido(new Request('https://vigia.example/latido'), env, AHORA)).status, 405);
  assert.equal((await vigia.fetch(new Request('https://vigia.example/otra', { method: 'POST' }), env)).status, 404);
  assert.equal((await recibirLatido(latido(cuerpoEn(S)), entorno({ LATIDO_SECRETO: '' }), AHORA)).status, 503);
});

test('revisar: sin latidos todavía no avisa', async () => {
  const enviados = [];
  assert.equal(await revisar(entorno(), AHORA, async (_e, t) => enviados.push(t)), 'sin-datos');
  assert.equal(enviados.length, 0);
});

test('revisar: latido viejo avisa una sola vez y marca caído', async () => {
  const env = entorno();
  await env.VIGIA.put('ultimo', S - 601);
  const enviados = [];
  const enviar = async (_e, t) => { enviados.push(t); };
  assert.equal(await revisar(env, AHORA, enviar), 'caido');
  assert.equal(enviados.length, 1);
  assert.match(enviados[0], /Xeon sin latido hace 10 min/);
  assert.equal(await env.VIGIA.get('estado'), 'caido');
  assert.equal(await revisar(env, AHORA + 60_000, enviar), 'sigue-caido');
  assert.equal(enviados.length, 1);
});

test('revisar: latido reciente sin caída previa no avisa', async () => {
  const env = entorno();
  await env.VIGIA.put('ultimo', S - 100);
  const enviados = [];
  assert.equal(await revisar(env, AHORA, async (_e, t) => enviados.push(t)), 'ok');
  assert.equal(enviados.length, 0);
});

test('revisar: vuelve el latido tras una caída y avisa la recuperación', async () => {
  const env = entorno();
  await env.VIGIA.put('ultimo', S);
  await env.VIGIA.put('estado', 'caido');
  const enviados = [];
  assert.equal(await revisar(env, AHORA, async (_e, t) => enviados.push(t)), 'recuperado');
  assert.match(enviados[0], /volvió/);
  assert.equal(await env.VIGIA.get('estado'), 'ok');
});

test('revisar: si Telegram falla no marca caído (el próximo cron reintenta)', async () => {
  const env = entorno();
  await env.VIGIA.put('ultimo', S - 900);
  await assert.rejects(revisar(env, AHORA, async () => { throw new Error('telegram respondió 500'); }));
  assert.equal(await env.VIGIA.get('estado'), null);
});

test('enviarTelegram: POST al chat configurado; el error no expone el token', async () => {
  const env = entorno();
  const llamadas = [];
  await enviarTelegram(env, 'hola', async (url, init) => { llamadas.push([url, init]); return new Response('{}'); });
  assert.equal(llamadas[0][0], 'https://api.telegram.org/bott0k3n/sendMessage');
  assert.equal(llamadas[0][1].method, 'POST');
  assert.deepEqual(JSON.parse(llamadas[0][1].body), { chat_id: '42', text: 'hola' });
  await assert.rejects(
    enviarTelegram(env, 'x', async () => new Response('', { status: 401 })),
    (e) => /401/.test(e.message) && !e.message.includes('t0k3n'),
  );
});

test('scheduled entrega revisar() a waitUntil', async () => {
  let p;
  await vigia.scheduled({}, entorno(), { waitUntil: (x) => { p = x; } });
  assert.equal(await p, 'sin-datos');
});
```

Test COMPLETO primero (2/2), `xeon-resiliencia/tests/latido.bats`:

```bash
#!/usr/bin/env bats
# shellcheck disable=SC2154  # $output, $status y $stderr los asigna `run` de bats
# latido: cuerpo, firma HMAC, validaciones de configuración, fallo de red e interoperabilidad con el Worker.
bats_require_minimum_version 1.5.0

RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
SCRIPT="$RAIZ/latido"
NODE_REAL="$(command -v node || true)"

setup() {
  export HOME="$BATS_TEST_TMPDIR/home"; C="$HOME/.config/xeon-resiliencia"; mkdir -p "$C"
  unset XR_CONF
  printf '%s\n' "$(printf 'ab%.0s' {1..32})" > "$C/latido.clave"; chmod 600 "$C/latido.clave"
  echo 'https://vigia-xeon.example.workers.dev/latido' > "$C/latido.url"
  export STUB_LOG="$BATS_TEST_TMPDIR/curl.args"; : > "$STUB_LOG"
  B="$BATS_TEST_TMPDIR/bin"; mkdir -p "$B"
  cat > "$B/curl" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$@" > "$STUB_LOG"
exit "${STUB_CURL_RC:-0}"
EOF
  chmod +x "$B/curl"; export PATH="$B:$PATH"
}

tras() { awk -v k="$1" 'f { print; exit } $0 == k { f = 1 }' "$STUB_LOG"; }
firma_enviada() { sed -n 's/^X-Latido-Firma: //p' "$STUB_LOG"; }

@test "manda POST https con cuerpo {host,ts} y firma HMAC-SHA256 válida" {
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  cuerpo="$(tras --data-binary)"
  [[ "$cuerpo" =~ ^\{\"host\":\"xeon\",\"ts\":[0-9]{10}\}$ ]]
  esperado="$(printf '%s' "$cuerpo" | openssl dgst -sha256 -hmac "$(cat "$C/latido.clave")" -r | cut -d' ' -f1)"
  [ "$(firma_enviada)" = "$esperado" ]
  [ "$(tail -1 "$STUB_LOG")" = "https://vigia-xeon.example.workers.dev/latido" ]
  [ "$(tras --proto)" = "=https" ]
  [ "$(tras -X)" = "POST" ]
}

@test "la clave nunca aparece en los argumentos de curl" {
  run "$SCRIPT"; [ "$status" -eq 0 ]
  ! grep -qF "$(cat "$C/latido.clave")" "$STUB_LOG"
}

@test "URL http, con otra ruta o ausente: sale 2 sin llamar a curl" {
  for u in 'http://vigia.example/latido' 'https://vigia.example/otra' 'https://vigia.example/latido?x=1'; do
    echo "$u" > "$C/latido.url"
    run --separate-stderr "$SCRIPT"
    [ "$status" -eq 2 ] || { echo "aceptó $u"; return 1; }
    [[ "$stderr" == *"URL ausente o inválida"* ]]
  done
  rm "$C/latido.url"
  run "$SCRIPT"; [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}

@test "clave ausente, con permisos 644, enlace o formato inválido: sale 2 sin llamar a curl" {
  chmod 644 "$C/latido.clave"
  run --separate-stderr "$SCRIPT"; [ "$status" -eq 2 ]; [[ "$stderr" == *"permisos 600"* ]]
  printf 'corta\n' > "$C/latido.clave"; chmod 600 "$C/latido.clave"
  run --separate-stderr "$SCRIPT"; [ "$status" -eq 2 ]; [[ "$stderr" == *"64 hex"* ]]
  rm "$C/latido.clave"; ln -s /etc/hostname "$C/latido.clave"
  run --separate-stderr "$SCRIPT"; [ "$status" -eq 2 ]; [[ "$stderr" == *"falta"* ]]
  rm "$C/latido.clave"
  run "$SCRIPT"; [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}

@test "si curl falla sale 1 y lo dice" {
  STUB_CURL_RC=7 run --separate-stderr "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"el envío falló"* ]]
}

@test "XR_CONF cambia la carpeta de configuración" {
  mv "$C" "$BATS_TEST_TMPDIR/otra"
  XR_CONF="$BATS_TEST_TMPDIR/otra" run "$SCRIPT"
  [ "$status" -eq 0 ]
}

@test "el Worker acepta la firma que produce el latido (bash ↔ Worker)" {
  [ -n "$NODE_REAL" ] || skip "node no instalado"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  MOD="$RAIZ/vigia/worker.mjs" CLAVE="$(cat "$C/latido.clave")" CUERPO="$(tras --data-binary)" FIRMA="$(firma_enviada)" \
    "$NODE_REAL" --input-type=module -e '
      const { pathToFileURL } = await import("node:url");
      const { verificarFirma } = await import(pathToFileURL(process.env.MOD).href);
      process.exit((await verificarFirma(process.env.CLAVE, process.env.CUERPO, process.env.FIRMA)) ? 0 : 1);'
}

@test "wrangler.toml.ejemplo no trae secretos y wrangler.toml real queda ignorado" {
  ! grep -qE '^[[:space:]]*(LATIDO_SECRETO|TELEGRAM_TOKEN|TELEGRAM_CHAT)[[:space:]]*=' "$RAIZ/vigia/wrangler.toml.ejemplo"
  grep -qx 'crons = \["\*/5 \* \* \* \*"\]' "$RAIZ/vigia/wrangler.toml.ejemplo"
  grep -qx 'wrangler.toml' "$RAIZ/vigia/.gitignore"
}

@test "unidades: servicio oneshot al script del repo y timer cada 2 minutos" {
  grep -qx 'ExecStart=/home/cesar/Dev/scripts/xeon-resiliencia/latido' "$RAIZ/systemd/xeon-latido.service"
  grep -qx 'Type=oneshot' "$RAIZ/systemd/xeon-latido.service"
  grep -qx 'OnCalendar=\*:0/2' "$RAIZ/systemd/xeon-latido.timer"
  grep -qx 'WantedBy=timers.target' "$RAIZ/systemd/xeon-latido.timer"
}
```

Verificación (`node --test` con el archivo nombrado explícito: un comodín que no encuentra nada sale 0):

```bash
bash $S/verificar.sh xeon-resiliencia 3 --rojo 'node --test xeon-resiliencia/vigia/worker.test.mjs && bats xeon-resiliencia/tests/latido.bats'
bash $S/verificar.sh xeon-resiliencia 3 'node --test xeon-resiliencia/vigia/worker.test.mjs && bats xeon-resiliencia/tests/latido.bats && shellcheck xeon-resiliencia/latido'
```

Salida esperada del verde: `# pass 15` `# fail 0` de node, 9 tests `ok` de bats, shellcheck sin salida, exit 0.

Criterios: la firma de bash la verifica el Worker; la clave nunca va en argv; el Worker no devuelve cuerpos ni detalles
de error; los mensajes de Telegram solo traen estado y minutos.

Commit: `git commit --only -m "xeon-resiliencia: vigía externo con latido firmado y Worker que avisa por Telegram" -- xeon-resiliencia/latido xeon-resiliencia/systemd/xeon-latido.service xeon-resiliencia/systemd/xeon-latido.timer xeon-resiliencia/vigia/worker.mjs xeon-resiliencia/vigia/worker.test.mjs xeon-resiliencia/vigia/wrangler.toml.ejemplo xeon-resiliencia/vigia/.gitignore xeon-resiliencia/tests/latido.bats`

## Tarea 4: registro de sesiones vivas (cada 10 min)

Archivos:
- `xeon-resiliencia/registrar-sesiones` (nuevo, ejecutable)
- `xeon-resiliencia/systemd/registrar-sesiones.service`, `xeon-resiliencia/systemd/registrar-sesiones.timer` (nuevos)
- `xeon-resiliencia/tests/registrar-sesiones.bats` (nuevo)

Formato de `~/.local/state/xeon-resiliencia/sesiones-vivas.tsv` (600, ordenado, sin cabecera):
`tipo<TAB>sesion_tmux<TAB>nombre<TAB>session_id<TAB>cwd`, con `tipo` = `interactiva` (entrypoint `cli`) o `carril`
(entrypoint `sdk-cli`). Validaciones: `session_id` UUID en minúsculas; `sesion_tmux` y `nombre`
`[A-Za-z0-9._-]{1,64}` (nombre inválido → primeros 8 caracteres del id; sesión tmux vacía → se omite la fila; sesión tmux
con caracteres inválidos → se usa el nombre); `cwd` `^/[A-Za-z0-9._/-]{0,255}$`.

`registrar-sesiones` (implementación exacta):

```bash
#!/usr/bin/env bash
# registrar-sesiones [--ids]: foto de las sesiones de Claude vivas dentro de tmux, para que recuperar-xeon las reabra
# tras un reinicio. Lee SOLO ~/.claude/sessions/*.json (nunca los .key) y confirma que el proceso vive
# (/proc/<pid>/cmdline con "claude"). Escribe ~/.local/state/xeon-resiliencia/sesiones-vivas.tsv:
#   tipo<TAB>sesion_tmux<TAB>nombre<TAB>session_id<TAB>cwd   (tipo: interactiva = cli, carril = sdk-cli)
# Sin sesiones vivas conserva la foto anterior: justo después de un reinicio no hay ninguna y la lista hace falta.
# --ids: imprime solo el session_id de cada sesión viva y no escribe nada (lo usa recuperar-xeon para no duplicar).
# XR_SESIONES_DIR, XR_PROC y XR_ESTADO existen para los tests.
set -euo pipefail
EST="${XR_ESTADO:-$HOME/.local/state/xeon-resiliencia}"
modo="${1:-}"
filas="$(python3 -I - "${XR_SESIONES_DIR:-$HOME/.claude/sessions}" "${XR_PROC:-/proc}" "$modo" <<'PY'
import glob, json, os, re, sys
UUID = re.compile(r'[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}')
NOMBRE = re.compile(r'[A-Za-z0-9._-]{1,64}')
RUTA = re.compile(r'/[A-Za-z0-9._/-]{0,255}')
TIPO = {'cli': 'interactiva', 'sdk-cli': 'carril'}
carpeta, proc, modo = sys.argv[1], sys.argv[2], sys.argv[3]
filas = set()
for f in glob.glob(os.path.join(carpeta, '*.json')):
    try:
        with open(f, encoding='utf-8') as fh:
            d = json.load(fh)
        with open(os.path.join(proc, str(int(d['pid'])), 'cmdline'), 'rb') as fh:
            if b'claude' not in fh.read():
                continue
    except (OSError, ValueError, KeyError, TypeError):
        continue
    sid, tipo = str(d.get('sessionId') or ''), TIPO.get(d.get('entrypoint'))
    if d.get('kind') != 'interactive' or not tipo or not UUID.fullmatch(sid):
        continue
    if modo == '--ids':
        filas.add(sid)
        continue
    nombre = str(d.get('name') or '')
    if not NOMBRE.fullmatch(nombre):
        nombre = sid[:8]
    tmux = str(d.get('tmux') or '').split(':', 1)[0]
    if not tmux:
        continue
    if not NOMBRE.fullmatch(tmux):
        tmux = nombre
    cwd = str(d.get('cwd') or '')
    if not RUTA.fullmatch(cwd):
        continue
    filas.add('\t'.join((tipo, tmux, nombre, sid, cwd)))
print('\n'.join(sorted(filas)))
PY
)"
if [[ "$modo" == "--ids" ]]; then
  if [[ -n "$filas" ]]; then printf '%s\n' "$filas"; fi
  exit 0
fi
mkdir -p "$EST"
if [[ -z "$filas" ]]; then echo "registrar-sesiones: sin sesiones vivas; se conserva la foto anterior"; exit 0; fi
tmp="$(mktemp "$EST/.sesiones.XXXXXX")"
printf '%s\n' "$filas" > "$tmp"; chmod 600 "$tmp"; mv -f -- "$tmp" "$EST/sesiones-vivas.tsv"
echo "registrar-sesiones: $(wc -l < "$EST/sesiones-vivas.tsv") sesiones"
```

`systemd/registrar-sesiones.service` (exacto):

```ini
[Unit]
Description=Foto de las sesiones de Claude vivas en tmux (para recuperar-xeon tras un reinicio)

[Service]
Type=oneshot
ExecStart=/home/cesar/Dev/scripts/xeon-resiliencia/registrar-sesiones
TimeoutStartSec=60
```

`systemd/registrar-sesiones.timer` (exacto; `OnBootSec=15min` para no fotografiar el arranque antes de que
`recuperar-xeon` reabra las sesiones):

```ini
[Unit]
Description=Registrar las sesiones de Claude vivas cada 10 minutos

[Timer]
OnBootSec=15min
OnUnitActiveSec=10min

[Install]
WantedBy=timers.target
```

Test COMPLETO primero, `xeon-resiliencia/tests/registrar-sesiones.bats`:

```bash
#!/usr/bin/env bats
# shellcheck disable=SC2154  # $output, $status y $stderr los asigna `run` de bats
# registrar-sesiones: qué sesiones entran a la foto, validaciones, conservación de la foto y modo --ids.
bats_require_minimum_version 1.5.0

RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
SCRIPT="$RAIZ/registrar-sesiones"
ID1=11111111-1111-4111-8111-111111111111
ID2=22222222-2222-4222-8222-222222222222
ID3=33333333-3333-4333-8333-333333333333

setup() {
  export XR_SESIONES_DIR="$BATS_TEST_TMPDIR/sessions" XR_PROC="$BATS_TEST_TMPDIR/proc" XR_ESTADO="$BATS_TEST_TMPDIR/estado"
  mkdir -p "$XR_SESIONES_DIR" "$XR_PROC"
  FOTO="$XR_ESTADO/sesiones-vivas.tsv"
}

# sesion <pid> <entrypoint> <tmux> <nombre> <id> <cwd> [cmdline] [kind]
sesion() {
  mkdir -p "$XR_PROC/$1"; printf '%s' "${7:-/home/cesar/.local/bin/claude}" > "$XR_PROC/$1/cmdline"
  printf '{"pid":%s,"sessionId":"%s","cwd":"%s","kind":"%s","entrypoint":"%s","tmux":"%s","name":"%s"}' \
    "$1" "$5" "$6" "${8:-interactive}" "$2" "$3" "$4" > "$XR_SESIONES_DIR/$1.json"
}

@test "registra interactivas y carriles vivos con su sesión tmux, ordenados" {
  sesion 184898 cli 'hefesto-obsidian:@6.%6' dev-8d "$ID1" /home/cesar/Dev
  sesion 1604563 sdk-cli 'seguridad-graneros-dev49:@19.%19' seg-sello-motivo-7d "$ID2" /home/cesar/ai-worktrees/seg-sello-motivo
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$output" = "registrar-sesiones: 2 sesiones" ]
  esperado="$(printf 'carril\tseguridad-graneros-dev49\tseg-sello-motivo-7d\t%s\t/home/cesar/ai-worktrees/seg-sello-motivo\ninteractiva\thefesto-obsidian\tdev-8d\t%s\t/home/cesar/Dev' "$ID2" "$ID1")"
  [ "$(cat "$FOTO")" = "$esperado" ]
}

@test "ignora procesos muertos, pids reutilizados por otro programa y .json corruptos" {
  sesion 100 cli 'a:@1.%1' viva "$ID1" /home/cesar/Dev
  sesion 200 cli 'b:@1.%1' muerta "$ID2" /home/cesar/Dev; rm -r "${XR_PROC:?}/200"
  sesion 300 cli 'c:@1.%1' reutilizado "$ID3" /home/cesar/Dev /usr/bin/vim
  echo '{roto' > "$XR_SESIONES_DIR/400.json"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  [ "$(cut -f3 "$FOTO")" = "viva" ]
}

@test "ignora fuera de tmux, kind no interactivo, entrypoint desconocido, id inválido y cwd raro" {
  sesion 100 cli '' sin-tmux "$ID1" /home/cesar/Dev
  sesion 101 cli 'a:@1.%1' fondo "$ID2" /home/cesar/Dev '' background
  sesion 102 vscode 'a:@1.%1' otro "$ID3" /home/cesar/Dev
  sesion 103 cli 'a:@1.%1' malo '../../etc/passwd' /home/cesar/Dev
  sesion 104 cli 'a:@1.%1' cwd-raro 44444444-4444-4444-8444-444444444444 'relativo/dir'
  sesion 105 cli 'a:@1.%1' cwd-shell 55555555-5555-4555-8555-555555555555 '/home/x;rm -rf ~'
  run "$SCRIPT"; [ "$status" -eq 0 ]
  [[ "$output" == *"se conserva la foto anterior"* ]]
  [ ! -e "$FOTO" ]
}

@test "nombre o sesión tmux con caracteres raros: cae al prefijo del id / al nombre" {
  sesion 100 cli 'a:@1.%1' 'dev 2e;rm' "$ID1" /home/cesar/Dev
  sesion 101 cli 'tmux raro:@1.%1' bueno "$ID2" /home/cesar/Dev
  run "$SCRIPT"; [ "$status" -eq 0 ]
  grep -qxF "$(printf 'interactiva\ta\t11111111\t%s\t/home/cesar/Dev' "$ID1")" "$FOTO"
  grep -qxF "$(printf 'interactiva\tbueno\tbueno\t%s\t/home/cesar/Dev' "$ID2")" "$FOTO"
}

@test "sin sesiones vivas conserva la foto anterior" {
  mkdir -p "$XR_ESTADO"; echo "foto vieja" > "$FOTO"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  [[ "$output" == *"se conserva la foto anterior"* ]]
  [ "$(cat "$FOTO")" = "foto vieja" ]
}

@test "una foto nueva reemplaza a la anterior, con permisos 600 y sin temporales" {
  mkdir -p "$XR_ESTADO"; echo "foto vieja" > "$FOTO"
  sesion 100 cli 'a:@1.%1' dev-1 "$ID1" /home/cesar/Dev
  run "$SCRIPT"; [ "$status" -eq 0 ]
  [ "$(cut -f4 "$FOTO")" = "$ID1" ]
  [ "$(stat -c %a "$FOTO")" = 600 ]
  [ -z "$(find "$XR_ESTADO" -name '.sesiones.*')" ]
}

@test "solo lee *.json: un .key con JSON válido no se registra" {
  mkdir -p "$XR_PROC/100"; printf 'claude' > "$XR_PROC/100/cmdline"
  printf '{"pid":100,"sessionId":"%s","cwd":"/home/cesar/Dev","kind":"interactive","entrypoint":"cli","tmux":"a:@1.%%1","name":"x"}' \
    "$ID1" > "$XR_SESIONES_DIR/100.abc.key"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  [ ! -e "$FOTO" ]
}

@test "--ids imprime los ids vivos (también sin tmux) y no escribe la foto" {
  sesion 100 cli 'a:@1.%1' dev-1 "$ID2" /home/cesar/Dev
  sesion 101 cli '' sin-tmux "$ID1" /home/cesar/Dev
  run "$SCRIPT" --ids; [ "$status" -eq 0 ]
  [ "$output" = "$(printf '%s\n%s' "$ID1" "$ID2")" ]
  [ ! -e "$FOTO" ]
}

@test "unidades: servicio oneshot y timer cada 10 min que espera 15 min tras el arranque" {
  grep -qx 'ExecStart=/home/cesar/Dev/scripts/xeon-resiliencia/registrar-sesiones' "$RAIZ/systemd/registrar-sesiones.service"
  grep -qx 'OnBootSec=15min' "$RAIZ/systemd/registrar-sesiones.timer"
  grep -qx 'OnUnitActiveSec=10min' "$RAIZ/systemd/registrar-sesiones.timer"
  grep -qx 'WantedBy=timers.target' "$RAIZ/systemd/registrar-sesiones.timer"
}
```

Verificación:

```bash
bash $S/verificar.sh xeon-resiliencia 4 --rojo 'bats xeon-resiliencia/tests/registrar-sesiones.bats'
bash $S/verificar.sh xeon-resiliencia 4 'bats xeon-resiliencia/tests/registrar-sesiones.bats && shellcheck xeon-resiliencia/registrar-sesiones'
```

Salida esperada del verde: 9 tests `ok`, shellcheck sin salida, exit 0.

Commit: `git commit --only -m "xeon-resiliencia: registro cada 10 min de las sesiones de Claude vivas en tmux" -- xeon-resiliencia/registrar-sesiones xeon-resiliencia/systemd/registrar-sesiones.service xeon-resiliencia/systemd/registrar-sesiones.timer xeon-resiliencia/tests/registrar-sesiones.bats`

## Tarea 5: recuperación automática tras reinicio + README de instalación

Archivos:
- `xeon-resiliencia/recuperar-xeon` (nuevo, ejecutable)
- `xeon-resiliencia/systemd/recuperar-xeon.service` (nuevo)
- `xeon-resiliencia/tests/recuperar-xeon.bats` (nuevo)
- `xeon-resiliencia/README.md` (nuevo)

`recuperar-xeon` (implementación exacta):

```bash
#!/usr/bin/env bash
# recuperar-xeon [--forzar]: recuperación automática del Xeon tras un reinicio (la corre recuperar-xeon.service al
# arrancar). Idempotente: una sola vez por arranque (sello con boot_id) salvo --forzar.
#  1. Espera la red (ruta por defecto) hasta XR_ESPERA_RED_S (180 s).
#  2. Unidades --user esenciales (~/.config/xeon-resiliencia/unidades.txt, una por línea; sin archivo, la lista por
#     defecto): si no están activas, las arranca y vuelve a comprobar.
#  3. Reabre en su sesión tmux original, escalonadas cada XR_ESPERA_S (20 s), las sesiones interactivas de la última
#     foto de registrar-sesiones que no sigan vivas, con --resume y --remote-control. Los carriles (claude -p) NO se
#     relanzan solos (podrían repetir commits): se avisan para relanzar a mano.
#  4. Avisa por Telegram solo nombres y conteos. Sale 1 si alguna sesión o unidad no se pudo recuperar.
set -uo pipefail
AQUI="$(cd "$(dirname "$(readlink -f "$0")")" && pwd)"
EST="${XR_ESTADO:-$HOME/.local/state/xeon-resiliencia}"; mkdir -p "$EST"
FOTO="$EST/sesiones-vivas.tsv"
ESPERA="${XR_ESPERA_S:-20}"; ESPERA_RED="${XR_ESPERA_RED_S:-180}"
AVISAR="${XR_AVISAR_BIN:-avisar-telegram}"
UNIDADES="${XR_UNIDADES:-$HOME/.config/xeon-resiliencia/unidades.txt}"
UNIDADES_DEF="disco-guardian.service reporte-proyectos.timer ci-xeon-despachador.service ci-xeon-despachador-personal.service claude-rc.service xeon-latido.timer registrar-sesiones.timer xeon-respaldo.timer"
CLAUDE_BIN="${XR_CLAUDE_BIN:-$(command -v claude || echo "$HOME/.local/bin/claude")}"
UUID_RE='^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'
NOM_RE='^[A-Za-z0-9._-]{1,64}$'
RUTA_RE='^/[A-Za-z0-9._/-]+$'

arranque="$(cat "${XR_BOOT_ID:-/proc/sys/kernel/random/boot_id}")"
if [[ "${1:-}" != "--forzar" && "$(cat "$EST/recuperado" 2>/dev/null)" == "$arranque" ]]; then
  echo "recuperar-xeon: ya se recuperó en este arranque (--forzar para repetir)"; exit 0
fi
if [[ ! "$CLAUDE_BIN" =~ $RUTA_RE ]]; then echo "recuperar-xeon: ruta de claude inválida" >&2; exit 2; fi

for ((i = 0; i < ESPERA_RED; i += 5)); do
  if ip -4 route show default 2>/dev/null | grep -q .; then break; fi
  sleep 5
done

# 2. Unidades esenciales.
if [[ -f "$UNIDADES" ]]; then
  mapfile -t unidades < <(grep -vE '^[[:space:]]*(#|$)' "$UNIDADES")
else
  read -ra unidades <<<"$UNIDADES_DEF"
fi
uni_ok=0; uni_total=0; uni_caidas=()
for u in "${unidades[@]}"; do
  [[ "$u" =~ ^[A-Za-z0-9@._-]+\.(service|timer|path|socket)$ ]] || continue
  uni_total=$((uni_total + 1))
  if systemctl --user is-active --quiet "$u" \
     || { systemctl --user start "$u" 2>/dev/null; systemctl --user is-active --quiet "$u"; }; then
    uni_ok=$((uni_ok + 1))
  else
    uni_caidas+=("$u")
  fi
done

# 3. Sesiones de la última foto.
vivas="$("$AQUI/registrar-sesiones" --ids 2>/dev/null || true)"
ses_ok=0; ses_total=0; ses_fallas=(); carriles=()
if [[ -f "$FOTO" ]]; then
  while IFS=$'\t' read -r tipo ses nombre id cwd; do
    [[ "$id" =~ $UUID_RE && "$ses" =~ $NOM_RE && "$nombre" =~ $NOM_RE && "$cwd" =~ $RUTA_RE ]] || continue
    if grep -qxF "$id" <<<"$vivas"; then continue; fi
    if [[ "$tipo" == carril ]]; then carriles+=("$nombre"); continue; fi
    [[ "$tipo" == interactiva ]] || continue
    ses_total=$((ses_total + 1))
    if [[ ! -d "$cwd" ]]; then ses_fallas+=("$nombre"); continue; fi
    cmd="$CLAUDE_BIN --resume $id --remote-control $nombre; echo; echo 'Claude terminó. Enter para cerrar.'; read"
    if tmux has-session -t "=$ses" 2>/dev/null; then
      tmux new-window -d -t "$ses:" -n "$nombre" -c "$cwd" "$cmd"; rc=$?
    else
      # El servidor tmux nace en su propio scope: si recuperar-xeon.service se detiene, las sesiones siguen vivas.
      systemd-run --user --scope --quiet --collect -- tmux new-session -d -s "$ses" -n "$nombre" -c "$cwd" "$cmd"; rc=$?
    fi
    if ((rc == 0)); then ses_ok=$((ses_ok + 1)); else ses_fallas+=("$nombre"); fi
    sleep "$ESPERA"
  done < "$FOTO"
fi

echo "$arranque" > "$EST/recuperado"
msg="🔁 Xeon tras reinicio: sesiones reabiertas ${ses_ok}/${ses_total}"
if ((${#ses_fallas[@]})); then msg+=" (fallaron: ${ses_fallas[*]})"; fi
msg+=" · unidades activas ${uni_ok}/${uni_total}"
if ((${#uni_caidas[@]})); then msg+=" (caídas: ${uni_caidas[*]})"; fi
if ((${#carriles[@]})); then msg+=" · carriles caídos, relanzar a mano: ${carriles[*]}"; fi
"$AVISAR" "$msg" || echo "recuperar-xeon: no se pudo avisar por Telegram" >&2
echo "$msg"
((${#ses_fallas[@]} + ${#uni_caidas[@]} == 0))
```

`systemd/recuperar-xeon.service` (exacto; sin `After=default.target`, que con `WantedBy=default.target` crea un
ciclo; sin `network-online.target`, que no existe en el administrador `--user`):

```ini
[Unit]
Description=Recuperación del Xeon tras reinicio: unidades esenciales, sesiones de Claude en tmux y aviso por Telegram
After=claude-rc.service cswap-auto.service

[Service]
Type=oneshot
RemainAfterExit=yes
KillMode=process
Environment=PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=/home/cesar/Dev/scripts/xeon-resiliencia/recuperar-xeon
TimeoutStartSec=30min

[Install]
WantedBy=default.target
```

`README.md`: secciones «Qué hace» (las tres piezas en 3 párrafos cortos), «Instalar en el Xeon» y «Instalar el vigía
en Cloudflare», con este contenido mínimo (comandos exactos):

```bash
# Xeon (usuario)
mkdir -p ~/.config/xeon-resiliencia && chmod 700 ~/.config/xeon-resiliencia
echo 'age1...' > ~/.config/xeon-resiliencia/destinatario          # llave pública cuya privada NO vive en el Xeon
(umask 077; openssl rand -hex 32 > ~/.config/xeon-resiliencia/latido.clave)
echo 'https://vigia-xeon.<subdominio>.workers.dev/latido' > ~/.config/xeon-resiliencia/latido.url
cp ~/Dev/scripts/xeon-resiliencia/systemd/*.{service,timer} ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now xeon-respaldo.timer xeon-latido.timer registrar-sesiones.timer
systemctl --user enable recuperar-xeon.service
~/Dev/scripts/xeon-resiliencia/registrar-sesiones                # primera foto
# Xeon (sistema, a mano o mensual)
sudo ~/Dev/scripts/xeon-resiliencia/respaldo-config-root
# Cloudflare (cuenta personal), desde xeon-resiliencia/vigia
cp wrangler.toml.ejemplo wrangler.toml
npx wrangler kv namespace create VIGIA                            # copiar el id a wrangler.toml
npx wrangler secret put LATIDO_SECRETO < ~/.config/xeon-resiliencia/latido.clave
npx wrangler secret put TELEGRAM_TOKEN
npx wrangler secret put TELEGRAM_CHAT
npx wrangler deploy
```

Más una línea sobre `XR_DESTINO` apuntando a una carpeta sincronizada fuera del Xeon (Syncthing ya corre como
`syncthing.service`) y otra sobre restaurar: `age -d -i <llave> xeon-usuario-*.tar.age | tar -tvf -` para mirar y
`tar -xf - -C /` para restaurar.

Test COMPLETO primero, `xeon-resiliencia/tests/recuperar-xeon.bats`:

```bash
#!/usr/bin/env bats
# shellcheck disable=SC2154  # $output, $status y $stderr los asigna `run` de bats
# recuperar-xeon: reabre sesiones, no duplica, no relanza carriles, rechaza filas manipuladas, unidades, idempotencia.
bats_require_minimum_version 1.5.0

RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
SCRIPT="$RAIZ/recuperar-xeon"
ID1=11111111-1111-4111-8111-111111111111
ID2=22222222-2222-4222-8222-222222222222
ID3=33333333-3333-4333-8333-333333333333

setup() {
  T="$BATS_TEST_TMPDIR"
  export HOME="$T/home"; mkdir -p "$HOME"
  export XR_ESTADO="$T/estado" XR_BOOT_ID="$T/boot_id" XR_ESPERA_S=0 XR_ESPERA_RED_S=0
  export XR_CLAUDE_BIN=/opt/claude/bin/claude XR_SESIONES_DIR="$T/sessions" XR_PROC="$T/proc"
  export XR_UNIDADES="$T/unidades.txt" XR_AVISAR_BIN="$T/bin/avisar"
  export STUB_LOG="$T/llamadas.log" STUB_ARRANCADAS="$T/arrancadas"; : > "$STUB_LOG"
  export STUB_ACTIVAS="disco-guardian.service reporte-proyectos.timer"
  unset STUB_TMUX_SESIONES STUB_NO_ARRANCA STUB_AVISAR_RC STUB_TMUX_FALLA
  mkdir -p "$XR_ESTADO" "$XR_SESIONES_DIR" "$XR_PROC" "$T/dev" "$T/wt"
  echo arranque-1 > "$XR_BOOT_ID"
  printf 'disco-guardian.service\n# comentario\n\nreporte-proyectos.timer\n' > "$XR_UNIDADES"
  FOTO="$XR_ESTADO/sesiones-vivas.tsv"
  B="$T/bin"; mkdir -p "$B"
  cat > "$B/tmux" <<'EOF'
#!/usr/bin/env bash
printf 'tmux %s\n' "$*" >> "$STUB_LOG"
if [[ "$1" == has-session ]]; then s="${3#=}"; [[ " ${STUB_TMUX_SESIONES:-} " == *" $s "* ]]; exit; fi
if [[ -n "${STUB_TMUX_FALLA:-}" && "$*" == *"$STUB_TMUX_FALLA"* ]]; then exit 1; fi
exit 0
EOF
  cat > "$B/systemd-run" <<'EOF'
#!/usr/bin/env bash
printf 'systemd-run %s\n' "$*" >> "$STUB_LOG"
while [[ $# -gt 0 && "$1" != "--" ]]; do shift; done; shift
exec "$@"
EOF
  cat > "$B/systemctl" <<'EOF'
#!/usr/bin/env bash
printf 'systemctl %s\n' "$*" >> "$STUB_LOG"
[[ "$1" == --user ]] && shift
case "$1" in
  is-active) u="${!#}"; [[ " ${STUB_ACTIVAS:-} " == *" $u "* ]] || grep -qxF "$u" "$STUB_ARRANCADAS" 2>/dev/null ;;
  start) [[ " ${STUB_NO_ARRANCA:-} " == *" $2 "* ]] && exit 1; echo "$2" >> "$STUB_ARRANCADAS" ;;
esac
EOF
  cat > "$B/avisar" <<'EOF'
#!/usr/bin/env bash
printf 'avisar %s\n' "$1" >> "$STUB_LOG"
exit "${STUB_AVISAR_RC:-0}"
EOF
  printf '#!/usr/bin/env bash\necho "default via 10.0.0.1 dev eno1"\n' > "$B/ip"
  chmod +x "$B"/*; export PATH="$B:$PATH"
}

fila() { printf '%s\t%s\t%s\t%s\t%s\n' "$@" >> "$FOTO"; }
aviso() { sed -n 's/^avisar //p' "$STUB_LOG"; }

@test "reabre las interactivas caídas en su sesión tmux con --resume y --remote-control, y avisa" {
  fila interactiva hefesto-obsidian dev-8d "$ID1" "$T/dev"
  fila interactiva muni-ui-deps dev-48 "$ID2" "$T/wt"
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; cat "$STUB_LOG"; return 1; }
  grep -qF "systemd-run --user --scope --quiet --collect -- tmux new-session -d -s hefesto-obsidian -n dev-8d -c $T/dev /opt/claude/bin/claude --resume $ID1 --remote-control dev-8d; echo;" "$STUB_LOG"
  grep -qF "tmux new-session -d -s muni-ui-deps -n dev-48 -c $T/wt /opt/claude/bin/claude --resume $ID2 --remote-control dev-48;" "$STUB_LOG"
  [[ "$(aviso)" == *"sesiones reabiertas 2/2"* ]]
  [[ "$(aviso)" == *"unidades activas 2/2"* ]]
}

@test "si la sesión tmux ya existe agrega una ventana en vez de crear otra sesión" {
  export STUB_TMUX_SESIONES="inventario-graneros"
  fila interactiva inventario-graneros sca-47 "$ID1" "$T/dev"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  grep -qF "tmux new-window -d -t inventario-graneros: -n sca-47 -c $T/dev /opt/claude/bin/claude --resume $ID1" "$STUB_LOG"
  ! grep -q "new-session" "$STUB_LOG"
}

@test "no duplica sesiones que siguen vivas" {
  fila interactiva a dev-1 "$ID1" "$T/dev"
  fila interactiva b dev-2 "$ID2" "$T/dev"
  mkdir -p "$XR_PROC/500"; printf 'claude' > "$XR_PROC/500/cmdline"
  printf '{"pid":500,"sessionId":"%s","cwd":"/home/cesar/Dev","kind":"interactive","entrypoint":"cli","tmux":"a:@1.%%1","name":"dev-1"}' \
    "$ID1" > "$XR_SESIONES_DIR/500.json"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  ! grep -qF -- "--resume $ID1" "$STUB_LOG"
  grep -qF -- "--resume $ID2" "$STUB_LOG"
  [[ "$(aviso)" == *"sesiones reabiertas 1/1"* ]]
}

@test "los carriles no se relanzan: se avisan para relanzar a mano" {
  fila carril seguridad-graneros-dev49 seg-sello-motivo-7d "$ID3" "$T/wt"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  ! grep -qF -- "--resume $ID3" "$STUB_LOG"
  [[ "$(aviso)" == *"carriles caídos, relanzar a mano: seg-sello-motivo-7d"* ]]
}

@test "rechaza filas manipuladas sin ejecutar nada" {
  fila interactiva a dev-1 "x; touch $T/pwned" "$T/dev"
  fila interactiva a 'dev$(touch pwned)' "$ID1" "$T/dev"
  fila interactiva 'a;b' dev-2 "$ID2" "$T/dev"
  fila interactiva a dev-3 "$ID3" 'relativo'
  fila desconocido a dev-4 44444444-4444-4444-8444-444444444444 "$T/dev"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  ! grep -qE "new-session|new-window" "$STUB_LOG"
  [ ! -e "$T/pwned" ]
  [[ "$(aviso)" == *"sesiones reabiertas 0/0"* ]]
}

@test "carpeta de trabajo que ya no existe cuenta como falla y sale 1" {
  fila interactiva a dev-8d "$ID1" "$T/no-existe"
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$(aviso)" == *"sesiones reabiertas 0/1 (fallaron: dev-8d)"* ]]
}

@test "si tmux falla al crear la sesión cuenta como falla" {
  export STUB_TMUX_FALLA="new-session"
  fila interactiva a dev-8d "$ID1" "$T/dev"
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [[ "$(aviso)" == *"(fallaron: dev-8d)"* ]]
}

@test "arranca unidades caídas y reporta las que no arrancan" {
  export STUB_ACTIVAS="" STUB_NO_ARRANCA="reporte-proyectos.timer"
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  grep -qx "systemctl --user start disco-guardian.service" "$STUB_LOG"
  [[ "$(aviso)" == *"unidades activas 1/2 (caídas: reporte-proyectos.timer)"* ]]
}

@test "sin archivo de unidades usa la lista por defecto" {
  rm "$XR_UNIDADES"
  export STUB_ACTIVAS="disco-guardian.service reporte-proyectos.timer ci-xeon-despachador.service ci-xeon-despachador-personal.service claude-rc.service xeon-latido.timer registrar-sesiones.timer xeon-respaldo.timer"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  grep -qx "systemctl --user is-active --quiet claude-rc.service" "$STUB_LOG"
  grep -qx "systemctl --user is-active --quiet ci-xeon-despachador.service" "$STUB_LOG"
  [[ "$(aviso)" == *"unidades activas 8/8"* ]]
}

@test "idempotente: la segunda corrida del mismo arranque no hace nada; --forzar repite" {
  fila interactiva a dev-1 "$ID1" "$T/dev"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  : > "$STUB_LOG"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  [[ "$output" == *"ya se recuperó en este arranque"* ]]
  [ ! -s "$STUB_LOG" ]
  run "$SCRIPT" --forzar; [ "$status" -eq 0 ]
  [[ "$(aviso)" == *"sesiones reabiertas"* ]]
}

@test "un arranque nuevo (otro boot_id) vuelve a recuperar" {
  run "$SCRIPT"; [ "$status" -eq 0 ]
  : > "$STUB_LOG"; echo arranque-2 > "$XR_BOOT_ID"
  run "$SCRIPT"; [ "$status" -eq 0 ]
  [ -n "$(aviso)" ]
}

@test "si Telegram falla la recuperación no se rompe" {
  export STUB_AVISAR_RC=1
  fila interactiva a dev-1 "$ID1" "$T/dev"
  run --separate-stderr "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$stderr" == *"no se pudo avisar por Telegram"* ]]
  grep -qF -- "--resume $ID1" "$STUB_LOG"
}

@test "sin foto de sesiones solo revisa unidades y avisa 0/0" {
  run "$SCRIPT"; [ "$status" -eq 0 ]
  [[ "$(aviso)" == *"sesiones reabiertas 0/0"* ]]
}

@test "unidad: oneshot persistente, KillMode=process, en default.target y sin ciclo con default.target" {
  u="$RAIZ/systemd/recuperar-xeon.service"
  grep -qx 'Type=oneshot' "$u"
  grep -qx 'RemainAfterExit=yes' "$u"
  grep -qx 'KillMode=process' "$u"
  grep -qx 'WantedBy=default.target' "$u"
  grep -qx 'ExecStart=/home/cesar/Dev/scripts/xeon-resiliencia/recuperar-xeon' "$u"
  ! grep -qE '^After=.*(default|network-online)\.target' "$u"
}

@test "README documenta la instalación del Xeon y del Worker" {
  r="$RAIZ/README.md"
  grep -qF 'systemctl --user enable recuperar-xeon.service' "$r"
  grep -qF 'sudo ~/Dev/scripts/xeon-resiliencia/respaldo-config-root' "$r"
  grep -qF 'npx wrangler secret put LATIDO_SECRETO' "$r"
  grep -qF 'npx wrangler deploy' "$r"
}
```

Verificación:

```bash
bash $S/verificar.sh xeon-resiliencia 5 --rojo 'bats xeon-resiliencia/tests/recuperar-xeon.bats'
bash $S/verificar.sh xeon-resiliencia 5 'bats xeon-resiliencia/tests/recuperar-xeon.bats && shellcheck xeon-resiliencia/recuperar-xeon'
```

Salida esperada del verde: 15 tests `ok`, shellcheck sin salida, exit 0.

Criterios: nunca ejecuta un valor de la foto sin validar (UUID, nombres `[A-Za-z0-9._-]`, ruta absoluta sin
metacaracteres); no duplica sesiones vivas; no relanza carriles; un solo aviso por arranque.

Commit: `git commit --only -m "xeon-resiliencia: recuperación automática tras reinicio (sesiones, unidades y aviso)" -- xeon-resiliencia/recuperar-xeon xeon-resiliencia/systemd/recuperar-xeon.service xeon-resiliencia/tests/recuperar-xeon.bats xeon-resiliencia/README.md`

## Verificación final

> **Corrección del arquitecto (29-nov):** el dato de prueba del PAT de GitHub en el test «lista negra por contenido»
> de la Tarea 1 iba como un solo literal y `red-team-fuzzer .` lo marcaba ALTO en este mismo `plan.md`, de modo que
> el plan no podía pasar su propia verificación final. Ahora va partido en dos literales contiguos (igual que la
> cabecera de llave): la cadena que recibe `tiene_secreto` en ejecución es idéntica y el test exige lo mismo. No se
> excluye ningún archivo del escáner ni se relaja ninguna regla. Coincide con lo ya commiteado por el constructor
> en `e599e84`; este cambio no pide código nuevo.

```bash
bash $S/verificar.sh xeon-resiliencia final "/home/cesar/bin/carga-segura plan-xeon -- bash -c 'bats xeon-resiliencia/tests && node --test xeon-resiliencia/vigia/worker.test.mjs && shellcheck xeon-resiliencia/respaldo-config xeon-resiliencia/respaldo-config-root xeon-resiliencia/lib/respaldo.sh xeon-resiliencia/latido xeon-resiliencia/registrar-sesiones xeon-resiliencia/recuperar-xeon'"
bash $S/verificar.sh xeon-resiliencia final 'red-team-fuzzer .'
bash $S/verificar.sh xeon-resiliencia final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh xeon-resiliencia final 'test -z "$(git diff --name-only origin/main...HEAD | grep -vE "^(xeon-resiliencia/|\.superpowers/minimax/xeon-resiliencia/plan\.md$)")"'
```

Esperado: todas con exit 0 (bats: 54 tests, 0 failures; node: 15 pass). El último comprueba que el diff contra
`origin/main` se limita a `xeon-resiliencia/` y al plan.

## Fuera de alcance

- Instalar nada: ni copiar unidades a `~/.config/systemd/user`, ni `systemctl enable`, ni `sudo`, ni
  `wrangler deploy`, ni crear el namespace KV, ni cargar secretos en Cloudflare. Lo hace el arquitecto con aviso a
  César siguiendo el README.
- El VPS municipal: no se usa ni se toca (ver «Elección del vigía»).
- El latido existente a healthchecks.io (`/etc/systemd/system/xeon-heartbeat.*`, `/usr/local/sbin/xeon-heartbeat.sh`,
  `/etc/xeon-heartbeat.url`): no se modifica ni se apaga; decidir si se retira es de César.
- Modificar `~/bin/reabrir-sesiones`, `~/bin/sesion-rc`, `~/bin/carga-segura`, `claude-rc.service` ni ninguna unidad
  existente (incluido el `After=network-online.target` inútil de `claude-rc.service`).
- Relanzar carriles headless (`sdk-cli`) automáticamente: solo se avisan.
- Elegir la llave age destinataria y crear la carpeta sincronizada fuera del Xeon para `XR_DESTINO`.
- Timer de sistema para `respaldo-config-root` y respaldo de `/etc/apparmor.d/local/*`.
- Re-aviso periódico mientras el Xeon siga caído (hoy: un aviso al caer y otro al volver).
- `.githooks/`, la skill del arquitecto y cualquier archivo fuera de `xeon-resiliencia/`.

PLAN_LISTO
