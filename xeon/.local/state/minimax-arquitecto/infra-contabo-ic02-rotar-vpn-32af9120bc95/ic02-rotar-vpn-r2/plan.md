# Plan IC-02: rotar la PSK de WireGuard sin pasar por el VPS municipal

> **r2 (2-dic):** mismo plan, resellado con la verificación remota (regla de César del 2-dic, 02:30), y la
> evidencia se arma desde cero en este slug `ic02-rotar-vpn-r2`. La base es `156127026df537e4a29283e8d022dad4858de42d`, anterior al trabajo.
> - Las tareas YA implementadas en commits posteriores a la base no se reescriben. Para cada una:
>   1. rojo: deja en el árbol la versión de la base SOLO de los archivos de implementación de esa tarea
>      (`git checkout 156127026df5 -- <archivos de implementación>`), con los tests en HEAD;
>   2. corre el comando literal de la tarea con `--rojo`;
>   3. restaura con `git checkout HEAD -- <esos archivos>` y corre el verde con el mismo comando literal.
>   Nunca commitees el estado de la base. Al terminar cada tarea, `git status` limpio.
>   Si un test no da rojo así, anótalo en reporte.md con la causa.
> - Las tareas o correcciones de revisión que falten se construyen con TDD normal.
> - Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la
>   línea y PARA.


> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: infra-contabo (Hefesto, cuenta personal `buguenocesar92`). Worktree: `/home/cesar/ai-worktrees/infra-contabo-ic02-rotar-vpn`,
rama `fix/ic02-rotar-vpn-sin-muni` desde `origin/main` (3f3bf55). El remoto no tiene rama `develop`: base y PR van a `main`.
Origen: `~/Dev/reports/personal/auditoria-hefesto-infra-contabo-20261201.md`, hallazgo IC-02 (ALTA).

Restricciones para el constructor:
- No ejecutar NADA contra servidores (ni Contabo ni el VPS municipal): nada de `make apply`, `make rotar-psk` real,
  `make verificar`, `ssh`, `ansible`. Solo tests locales con stubs.
- No leer `.env`, no descifrar los `*.sops.yaml` reales del repo, no hacer push.
- Prohibido anidar `carga-segura` (solo el que ya envuelve cada comando de verificación del plan; nunca envolver `verificar.sh`) y prohibido subir `CARGA_MAX_*` (ni exportarlo ni pasarlo en línea).
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA ni `Co-Authored-By`.
- No tocar `scripts/cf-apex/restaurar-vpn.sh` (es IC-03, otro carril) ni los tests existentes.

## Diagnóstico

`scripts/cf-apex/rotar-vpn.sh` (último cambio 58856e4):
- `:2` y `:5` `REMOTE=cesar@100.70.63.120`: la IP de Tailscale del VPS municipal. Administra Hefesto a través de la
  infraestructura de otra entidad (regla de no mezclar entidades).
- `:7` `StrictHostKeyChecking=accept-new` y `:11`, `:21` `ssh … root@$VPS` desde el VPS municipal: presupone que ese
  servidor tiene una llave aceptada como root en Contabo (169.58.119.128). Si existe, comprometer el VPS municipal da
  root en Hefesto; si no existe, el script es código muerto que contradice `PermitRootLogin no`.
- `:19` `ssh … "cat > /tmp/contabo.psk" <<< "$PSK"`: la PSK queda en `/tmp` del VPS municipal sin `umask` (0644 con la
  umask por omisión), legible por otros usuarios y procesos de ese servidor.
- `:20`/`:22` `exit 1` antes de `:31` (`rm -f /tmp/contabo.psk`): si el paso 2 falla, la PSK queda ahí indefinidamente.
- `:26` deja además la PSK en claro en `/home/cesar/contabo.psk.new`.

Lo que ya existe y se reutiliza (no se inventa un flujo nuevo):
- `roles/wireguard/tasks/main.yml:10-19`: el servidor lee cada peer de `wireguard/peers/<nombre>.yml` y su PSK de
  `wireguard/peers/<nombre>.psk.sops.yaml` (sops); `:29-57` reescribe `wg0.conf` y aplica con `wg syncconf` sin cortar a
  los demás. O sea: rotar la PSK en el servidor = cambiar el `.psk.sops.yaml` + `make apply TAGS=wireguard VIA=vpn`.
- `scripts/wg-peer-add.sh:51-66`: patrón de PSK nueva (`wg genpsk`, `umask 077`, temporal + `trap`, cifrar con sops
  antes de mover). Su temporal cae en `mktemp` por omisión (`/tmp`): el script nuevo usa `XDG_RUNTIME_DIR`.
- `Makefile:132-146` (`peer`, `revocar`): encadenan script → `$(MAKE) apply TAGS=wireguard VIA=$(VIA)` → `verificar`.
- `docs/rotacion-secretos.md:15` hoy rota la PSK con `make revocar` + `make peer`, pero la IP retirada no se reasigna
  (`scripts/wg-peer-add.sh:39-44`): para el Xeon eso cambia la IP y rompe las reglas por IP. Falta una rotación que
  conserve claves e IP.
- La interfaz local del Xeon se llama `contabo` (`README.md:64`).

Mecanismo elegido: `scripts/wg-peer-rotar-psk.sh` con dos acciones (`generar`, `aplicar-local`) + target
`make rotar-psk`, que encadena generar → `make apply TAGS=wireguard VIA=$(VIA)` (rol existente) → aplicar-local →
`make verificar ROL=wireguard`. El orden servidor-antes-que-local es deliberado: si el apply falla, make se detiene y
la interfaz local sigue con la PSK que el servidor todavía tiene.

Comprobado por el arquitecto antes de escribir el plan: los tres archivos de test se corrieron en el worktree sin cambios
(rojo: fallan por las razones esperadas) y en una copia con la implementación de referencia de abajo (verde:
`separacion-entidades-hosts`, `wg-rotar-psk`, `rotar-psk-runbook`, `wg-scripts`, `separacion-entidades`,
`rotacion-doc`, `estructura` y `make shellcheck`, todos con código 0).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Son un script de shell con cuatro pasos lineales y un test de
candado. Introducir un *Template Method* o una *Strategy* para «rotar por VPN o por otro camino» abriría justo la
puerta que IC-02 cierra (una segunda ruta de administración). Se reutiliza el flujo existente del rol `wireguard`
(sops → `make apply TAGS=wireguard`), sin abstracciones nuevas.

## Tarea 1: candado de separación de entidades y retiro de rotar-vpn.sh

Archivos: crear `tests/separacion-entidades-hosts.bats`; borrar `scripts/cf-apex/rotar-vpn.sh` (`git rm`).

1. Escribir el test (contenido completo abajo) y registrar el rojo:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic02-rotar-vpn-r2 1 --rojo '~/bin/carga-segura ic02-rotar-vpn-t1 -- bats tests/separacion-entidades-hosts.bats'`
2. `git rm scripts/cf-apex/rotar-vpn.sh`. No crear ningún reemplazo en `scripts/cf-apex/`.
3. Verde:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic02-rotar-vpn-r2 1 '~/bin/carga-segura ic02-rotar-vpn-t1 -- bats tests/separacion-entidades-hosts.bats'`
4. Commit: `git commit --only -- tests/separacion-entidades-hosts.bats scripts/cf-apex/rotar-vpn.sh`
   (ej.: «Retira rotar-vpn.sh: administraba Contabo a través del VPS municipal y dejaba la PSK en su /tmp (IC-02)»).

`tests/separacion-entidades-hosts.bats`:

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load ayudante

# IC-02 (auditoría 2026-12-01): la infraestructura de Hefesto no se administra a través de
# hosts municipales ni deja secretos en /tmp de otra máquina. Candado sobre todo lo que
# ejecuta algo contra un servidor. Rutas relativas: ayudante.bash ya hizo cd a la raíz, así
# el nombre de la carpeta del checkout nunca entra en la búsqueda.
#
# Las negaciones van con `if …; then return 1; fi` o con el código de salida de grep
# (bash no aplica set -e a un `! comando` suelto en medio de un test).

ZONAS=(roles scripts playbooks Makefile inventario group_vars wireguard tests/servidor)

# Host municipal: su IP de Tailscale, el nombre vps-graneros, el alias SSH github-graneros
# y el alias suelto «graneros» (ssh graneros, Host graneros, user@graneros). No calza con
# nombres de archivo que solo contienen la palabra (gh-muni-graneros.token,
# credenciales-graneros/), que el rol islas-hermes usa para BORRAR o DENEGAR.
PATRON_HOSTS='100\.70\.63\.120|vps-graneros|github-graneros|(^|[[:space:]@=])graneros([[:space:]:]|$)'
# Secreto en /tmp de otra máquina: cualquier ssh que nombre /tmp/, o una redirección a un
# /tmp/*.psk|key|token|pass.
PATRON_TMP_REMOTO='ssh[^#|]*/tmp/|>[[:space:]]*/tmp/[^[:space:]]*\.(psk|key|token|pass)'
# Entrar como root al VPS de Hefesto (variable VPS o su IP pública).
PATRON_ROOT='root@\$\{?VPS|root@169\.58\.119\.128'

@test "candado: roles, scripts, playbooks, Makefile, inventario, group_vars, wireguard y verificadores no nombran hosts municipales" {
  run grep -rnE "$PATRON_HOSTS" "${ZONAS[@]}"
  [ "$status" -eq 1 ] || { echo "status=$status; menciones de hosts municipales:" >&2; printf '%s\n' "$output" >&2; return 1; }
}

@test "candado: nada escribe ni lee secretos en /tmp de otra máquina" {
  run grep -rnE "$PATRON_TMP_REMOTO" "${ZONAS[@]}"
  [ "$status" -eq 1 ] || { echo "status=$status; secretos en /tmp remoto:" >&2; printf '%s\n' "$output" >&2; return 1; }
}

@test "candado: ningún script entra como root@ al VPS de Hefesto" {
  run grep -rnE "$PATRON_ROOT" "${ZONAS[@]}"
  [ "$status" -eq 1 ] || { echo "status=$status; root@ al VPS:" >&2; printf '%s\n' "$output" >&2; return 1; }
}

@test "el script que rotaba la PSK a través del VPS municipal ya no existe" {
  [ ! -e scripts/cf-apex/rotar-vpn.sh ]
}

@test "autoprueba: los patrones detectan lo que dicen y no las menciones legítimas" {
  # Sin esta prueba, un patrón mal escrito (que no calza con nada) dejaría los candados en verde.
  local d="$BATS_TEST_TMPDIR/falso"
  mkdir -p "$d"
  printf '%s\n' \
    'REMOTE=cesar@100.70.63.120' \
    '# Rota la PSK via vps-graneros' \
    'git remote add origin git@github-graneros:x/y.git' \
    'ssh graneros hostname' \
    'Host graneros' \
    'scp a cesar@graneros:/srv' > "$d/hosts.sh"
  printf '%s\n' \
    'ssh $OPTS "$REMOTE" "cat > /tmp/contabo.psk" <<< "$PSK"' \
    'ssh x rm -f /tmp/contabo.psk' \
    'echo "$K" > /tmp/clave.key' > "$d/tmp.sh"
  printf '%s\n' \
    'ssh $OPTS root@$VPS wg genpsk' \
    'ssh root@${VPS} true' \
    'ssh root@169.58.119.128 true' > "$d/root.sh"
  printf '%s\n' \
    '- name: Borrar /etc/hermes/gh-muni-graneros.token (separación de entidades)' \
    '  - "Read(//**/credenciales-graneros/**)"' \
    'plano=$(mktemp -p "$XDG_RUNTIME_DIR" psk.XXXXXX)' \
    'wg_endpoint: "169.58.119.128:51877"' \
    'ssh deploy@10.77.0.1 hostname' > "$d/legitimo.yml"

  [ "$(grep -cE "$PATRON_HOSTS" "$d/hosts.sh")" -eq 6 ]
  [ "$(grep -cE "$PATRON_TMP_REMOTO" "$d/tmp.sh")" -eq 3 ]
  [ "$(grep -cE "$PATRON_ROOT" "$d/root.sh")" -eq 3 ]
  run grep -nE "$PATRON_HOSTS|$PATRON_TMP_REMOTO|$PATRON_ROOT" "$d/legitimo.yml"
  [ "$status" -eq 1 ] || { echo "falso positivo: $output" >&2; return 1; }
}
```

## Tarea 2: rotación de la PSK desde este equipo por la VPN directa (sin argv, sin logs, sin /tmp)

Archivos: crear `scripts/wg-peer-rotar-psk.sh` (ejecutable, 0755), `tests/wg-rotar-psk.bats`,
`tests/stubs/rotar-psk-sudo`, `tests/stubs/rotar-psk-wg`, `tests/stubs/rotar-psk-wg-quick`, `tests/stubs/rotar-psk-ssh`
(los cuatro ejecutables); editar `Makefile` (target `rotar-psk` y `.PHONY`).

Los stubs van planos en `tests/stubs/` con prefijo `rotar-psk-` (NO en un subdirectorio: `SCRIPTS_SH` del Makefile
incluye `$(wildcard tests/stubs/*)` y shellcheck fallaría sobre un directorio). El test los expone con su nombre real
mediante enlaces en `$BATS_TEST_TMPDIR/bin`. El `tests/stubs/wg` existente NO se toca (lo usan `wg-scripts.bats` y el
`setup` de este test para dar de alta el peer).

Requisitos del script (los fija el test):
- `generar <nombre>`: valida nombre y que exista `<peers>/<nombre>.yml`; exige `XDG_RUNTIME_DIR` propio, no enlace y
  0700 (si no, falla nombrando `XDG_RUNTIME_DIR`; jamás cae a `/tmp`); `umask 077`; temporales con
  `mktemp -p "$XDG_RUNTIME_DIR"` borrados por `trap`; `wg genpsk` → archivo plano → `sops encrypt --filename-override`
  → `mv` sobre el `.psk.sops.yaml`; si sops falla, el archivo vigente queda intacto. No toca `.yml` del peer, no llama
  a `sudo` ni a `ssh`, no imprime la PSK.
- `aplicar-local <nombre> [interfaz]`: interfaz `contabo` por omisión, validada `^[A-Za-z0-9_=+.-]{1,15}$`; compara
  `sudo wg show <interfaz> public-key` con `clave_publica` del peer y se niega si no coinciden (aplicar la PSK de otro
  dispositivo cortaría este túnel); descifra con `sops decrypt --extract '["psk"]'` a una variable, se niega si sops
  falla o la PSK queda vacía (una PSK vacía en `wg set` la quitaría); la pasa con el builtin `printf` por tubería a
  `sudo wg set <interfaz> peer <wg_servidor_clave_publica> preshared-key /dev/stdin`; después `sudo wg-quick save <interfaz>`.
- Ninguna aparición de la cadena `/tmp` en el script (tampoco en comentarios). Shellcheck limpio.
- Los stubs registran argv con `printf '%s\0' <nombre> "$@"` en un archivo por llamada; la cadena `$*` no aparece en
  ningún stub (tampoco en comentarios).

Target del Makefile (después de `revocar`, antes de `wg-servidor`; agregar `rotar-psk` al `.PHONY` junto a `revocar`):

```make
# Rota la PSK del peer de ESTE equipo sin cambiarle claves ni IP (IC-02): todo por la VPN directa, nunca a través
# de otra máquina. Orden: PSK nueva cifrada en el repo → servidor (wg syncconf) → interfaz local → verificación.
INTERFAZ ?= contabo
rotar-psk:
	$(if $(PEER),,$(error falta PEER=<nombre del peer de este equipo>))
	scripts/wg-peer-rotar-psk.sh generar $(PEER)
	$(MAKE) apply TAGS=wireguard VIA=$(VIA)
	scripts/wg-peer-rotar-psk.sh aplicar-local $(PEER) $(INTERFAZ)
	$(MAKE) verificar ROL=wireguard VIA=$(VIA)
```

1. Escribir `tests/wg-rotar-psk.bats` y los cuatro stubs (contenido completo abajo); registrar el rojo:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic02-rotar-vpn-r2 2 --rojo '~/bin/carga-segura ic02-rotar-vpn-t2 -- bats tests/wg-rotar-psk.bats && shellcheck scripts/wg-peer-rotar-psk.sh'`
2. Implementar script y target (la implementación de referencia de abajo está ensayada en verde; se puede usar tal cual).
3. Verde:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic02-rotar-vpn-r2 2 '~/bin/carga-segura ic02-rotar-vpn-t2 -- bats tests/wg-rotar-psk.bats && shellcheck scripts/wg-peer-rotar-psk.sh'`
4. Commit: `git commit --only -- scripts/wg-peer-rotar-psk.sh tests/wg-rotar-psk.bats tests/stubs/rotar-psk-sudo tests/stubs/rotar-psk-wg tests/stubs/rotar-psk-wg-quick tests/stubs/rotar-psk-ssh Makefile`

`tests/wg-rotar-psk.bats`:

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load ayudante

# IC-02: rotación de la PSK de un peer sin cambiarle claves ni IP, sin ssh, sin /tmp y sin la PSK
# en argv. Los stubs (tests/stubs/rotar-psk-*) registran cada llamada en su propio archivo, con
# los argumentos separados por NUL: el test reconstruye el argv exacto, límites incluidos.

SCRIPT_REL=scripts/wg-peer-rotar-psk.sh

setup() {
  preparar_repo
  # El peer se da de alta con los stubs de siempre (tests/stubs/wg sabe genkey/pubkey).
  "$REPO/scripts/wg-peer-add.sh" cesar-xeon 10.77.0.10 >/dev/null
  PSK_SOPS="$REPO/wireguard/peers/cesar-xeon.psk.sops.yaml"
  PSK_VIEJA=$(psk_repo)
  WG_PUB_LOCAL=$(sed -nE 's/^clave_publica: "([^"]*)"$/\1/p' "$REPO/wireguard/peers/cesar-xeon.yml")
  export WG_PUB_LOCAL
  export REGISTRO_ARGV="$BATS_TEST_TMPDIR/argv"
  export WG_STDIN="$BATS_TEST_TMPDIR/wg-stdin"
  export XDG_RUNTIME_DIR="$BATS_TEST_TMPDIR/run"
  export TMPDIR="$BATS_TEST_TMPDIR/tmp-vigilado"
  mkdir -p "$REGISTRO_ARGV" "$TMPDIR"
  mkdir -m 700 "$XDG_RUNTIME_DIR"
  # Los stubs de esta prueba se exponen con su nombre real (sudo, wg, wg-quick, ssh) delante del PATH.
  BIN_STUBS="$BATS_TEST_TMPDIR/bin"
  mkdir -p "$BIN_STUBS"
  local s
  for s in sudo wg wg-quick ssh; do ln -s "$RAIZ/tests/stubs/rotar-psk-$s" "$BIN_STUBS/$s"; done
  export PATH="$BIN_STUBS:$PATH"
  ROTAR="$REPO/$SCRIPT_REL"
}

psk_repo() { (cd "$REPO" && sops decrypt --extract '["psk"]' wireguard/peers/cesar-xeon.psk.sops.yaml); }

# llamada_exacta <arg0> <arg1> …: hay un registro con EXACTAMENTE ese argv (mismo número de argumentos).
llamada_exacta() {
  local f i ok
  local -a args
  for f in "$REGISTRO_ARGV"/*; do
    [[ -e $f ]] || continue
    mapfile -d '' -t args < "$f"
    [[ ${#args[@]} -eq $# ]] || continue
    ok=1 i=0
    for a in "$@"; do
      [[ ${args[$i]} == "$a" ]] || { ok=0; break; }
      i=$((i + 1))
    done
    [[ $ok -eq 1 ]] && return 0
  done
  printf 'no hubo una llamada con argv:' >&2
  printf ' %q' "$@" >&2
  printf '\n' >&2
  return 1
}

sin_llamadas_de() { # sin_llamadas_de <comando>: ningún registro de ese comando
  if compgen -G "$REGISTRO_ARGV/*-$1" >/dev/null; then
    echo "se llamó a $1 y no debía" >&2
    return 1
  fi
}

# --- registro de argv (autoprueba) ------------------------------------------------

@test "registro: los stubs conservan los límites entre argumentos (NUL, nunca \$*)" {
  wg-quick save "con espacio" 'y;punto' ''
  llamada_exacta wg-quick save "con espacio" 'y;punto' ''
  # Un argumento con espacio NO es dos argumentos.
  run llamada_exacta wg-quick save con espacio 'y;punto' ''
  [ "$status" -ne 0 ]
  run grep -lF '$*' "$RAIZ"/tests/stubs/rotar-psk-*
  [ "$status" -eq 1 ]
}

# --- generar ----------------------------------------------------------------------

@test "generar: PSK nueva cifrada en el repo; clave pública e IP intactas" {
  antes_yml=$(sha256sum < "$REPO/wireguard/peers/cesar-xeon.yml")
  run "$ROTAR" generar cesar-xeon
  [ "$status" -eq 0 ] || { echo "$output" >&2; return 1; }
  nueva=$(psk_repo)
  [[ $nueva == PSK* ]]
  [ "$nueva" != "$PSK_VIEJA" ]
  [ "$(sha256sum < "$REPO/wireguard/peers/cesar-xeon.yml")" = "$antes_yml" ]
  sops_cifrado "$PSK_SOPS"
  [[ $output == *"make apply TAGS=wireguard VIA=vpn"* ]]
}

@test "generar: la PSK no aparece en argv, en la salida ni en claro en el repo; no usa /tmp ni deja temporales" {
  run "$ROTAR" generar cesar-xeon
  [ "$status" -eq 0 ] || { echo "$output" >&2; return 1; }
  salida=$output
  nueva=$(psk_repo)
  [[ $salida != *"$nueva"* ]]
  run grep -rlaF -- "$nueva" "$REGISTRO_ARGV"
  [ "$status" -eq 1 ]
  run grep -rlaF -- "$nueva" "$REPO"
  [ "$status" -eq 1 ]
  [ -z "$(ls -A "$XDG_RUNTIME_DIR")" ]
  [ -z "$(ls -A "$TMPDIR")" ]
  # Única llamada registrada: wg genpsk (sin sudo ni ssh).
  llamada_exacta wg genpsk
  [ "$(find "$REGISTRO_ARGV" -type f | wc -l)" -eq 1 ]
}

@test "generar: si sops falla, la PSK del repo no cambia y no quedan temporales" {
  roto="$BATS_TEST_TMPDIR/sops-roto"
  mkdir -p "$roto"
  printf '#!/bin/sh\nexit 3\n' > "$roto/sops"
  chmod +x "$roto/sops"
  antes=$(sha256sum < "$PSK_SOPS")
  run env PATH="$roto:$PATH" "$ROTAR" generar cesar-xeon
  [ "$status" -ne 0 ]
  [ "$(sha256sum < "$PSK_SOPS")" = "$antes" ]
  [ -z "$(ls -A "$XDG_RUNTIME_DIR")" ]
  [ -z "$(ls -A "$TMPDIR")" ]
}

@test "generar: se niega sin un XDG_RUNTIME_DIR propio y 0700 (no cae a /tmp)" {
  antes=$(sha256sum < "$PSK_SOPS")
  run env -u XDG_RUNTIME_DIR "$ROTAR" generar cesar-xeon
  [ "$status" -ne 0 ]
  [[ $output == *XDG_RUNTIME_DIR* ]]
  chmod 755 "$XDG_RUNTIME_DIR"
  run "$ROTAR" generar cesar-xeon
  [ "$status" -ne 0 ]
  [[ $output == *XDG_RUNTIME_DIR* ]]
  [ "$(sha256sum < "$PSK_SOPS")" = "$antes" ]
  sin_llamadas_de wg
}

@test "generar y aplicar-local: rechazan nombres inválidos, peers inexistentes y acciones desconocidas" {
  for malo in "Cesar" "con espacio" "-guion" "a/b" "../x" ""; do
    run "$ROTAR" generar "$malo"
    [ "$status" -ne 0 ]
    run "$ROTAR" aplicar-local "$malo"
    [ "$status" -ne 0 ]
  done
  run "$ROTAR" generar no-existe
  [ "$status" -ne 0 ]
  run "$ROTAR" borrar cesar-xeon
  [ "$status" -ne 0 ]
  run "$ROTAR"
  [ "$status" -ne 0 ]
  sin_llamadas_de wg
  sin_llamadas_de sudo
}

# --- aplicar-local ----------------------------------------------------------------

@test "aplicar-local: wg set por stdin con argv exacto, guarda con wg-quick y nunca usa ssh" {
  "$ROTAR" generar cesar-xeon >/dev/null
  nueva=$(psk_repo)
  rm -f "$REGISTRO_ARGV"/*
  run "$ROTAR" aplicar-local cesar-xeon
  [ "$status" -eq 0 ] || { echo "$output" >&2; return 1; }
  [ "$(cat "$WG_STDIN")" = "$nueva" ]
  llamada_exacta sudo wg show contabo public-key
  llamada_exacta sudo wg set contabo peer PUB-SERVIDOR preshared-key /dev/stdin
  llamada_exacta wg set contabo peer PUB-SERVIDOR preshared-key /dev/stdin
  llamada_exacta sudo wg-quick save contabo
  run grep -rlaF -- "$nueva" "$REGISTRO_ARGV"
  [ "$status" -eq 1 ]
  [[ $output != *"$nueva"* ]]
  sin_llamadas_de ssh
  [ -z "$(ls -A "$TMPDIR")" ]
}

@test "aplicar-local: respeta una interfaz explícita y rechaza interfaces inválidas" {
  run "$ROTAR" aplicar-local cesar-xeon wg-hefesto
  [ "$status" -eq 0 ] || { echo "$output" >&2; return 1; }
  llamada_exacta sudo wg set wg-hefesto peer PUB-SERVIDOR preshared-key /dev/stdin
  rm -f "$REGISTRO_ARGV"/*
  for mala in "con espacio" 'x;rm' 'a/b' 'demasiado-largo-para-wg' '$(id)'; do
    run "$ROTAR" aplicar-local cesar-xeon "$mala"
    [ "$status" -ne 0 ]
  done
  sin_llamadas_de wg
  sin_llamadas_de sudo
}

@test "aplicar-local: se niega si la interfaz local no es ese peer y no llama a wg set" {
  export WG_PUB_LOCAL="PUB-de-otro-equipo"
  run "$ROTAR" aplicar-local cesar-xeon
  [ "$status" -ne 0 ]
  [[ $output == *"no es el peer"* ]]
  run llamada_exacta sudo wg set contabo peer PUB-SERVIDOR preshared-key /dev/stdin
  [ "$status" -ne 0 ]
  [ ! -e "$WG_STDIN" ]
  sin_llamadas_de wg-quick
}

@test "aplicar-local: si sops no descifra, no llama a wg set (una PSK vacía la quitaría)" {
  roto="$BATS_TEST_TMPDIR/sops-roto"
  mkdir -p "$roto"
  printf '#!/bin/sh\nexit 3\n' > "$roto/sops"
  chmod +x "$roto/sops"
  run env PATH="$roto:$PATH" "$ROTAR" aplicar-local cesar-xeon
  [ "$status" -ne 0 ]
  [ ! -e "$WG_STDIN" ]
  run llamada_exacta wg set contabo peer PUB-SERVIDOR preshared-key /dev/stdin
  [ "$status" -ne 0 ]
  sin_llamadas_de wg-quick
}

# --- forma del script y del Makefile ----------------------------------------------

@test "script: sin /tmp, con umask 077, trap de borrado y shellcheck limpio" {
  s="$RAIZ/$SCRIPT_REL"
  [ -x "$s" ]
  run grep -n '/tmp' "$s"
  [ "$status" -eq 1 ]
  grep -qx 'umask 077' "$s"
  grep -qE "^[[:space:]]*trap 'rm -f " "$s"
  grep -qF 'preshared-key /dev/stdin' "$s"
  if ! command -v shellcheck >/dev/null 2>&1; then skip "shellcheck no está instalado"; fi
  shellcheck "$s" "$RAIZ"/tests/stubs/rotar-psk-*
}

@test "make rotar-psk: genera, aplica al servidor por la VPN, aplica en local y verifica, en ese orden" {
  run make -n rotar-psk PEER=cesar-xeon VIA=vpn
  [ "$status" -eq 0 ] || { echo "$output" >&2; return 1; }
  g=$(grep -nF 'scripts/wg-peer-rotar-psk.sh generar cesar-xeon' <<<"$output" | head -n1 | cut -d: -f1)
  a=$(grep -nF 'ansible-playbook playbooks/site.yml --tags wireguard -e ansible_host=10.77.0.1' <<<"$output" | head -n1 | cut -d: -f1)
  l=$(grep -nF 'scripts/wg-peer-rotar-psk.sh aplicar-local cesar-xeon contabo' <<<"$output" | head -n1 | cut -d: -f1)
  v=$(grep -nF 'tests/servidor/verificar-wireguard.sh' <<<"$output" | head -n1 | cut -d: -f1)
  [ -n "$g" ] && [ -n "$a" ] && [ -n "$l" ] && [ -n "$v" ] || { echo "$output" >&2; return 1; }
  [ "$g" -lt "$a" ] && [ "$a" -lt "$l" ] && [ "$l" -lt "$v" ]
  run make -n rotar-psk PEER=cesar-xeon VIA=vpn INTERFAZ=wg-hefesto
  [[ $output == *'scripts/wg-peer-rotar-psk.sh aplicar-local cesar-xeon wg-hefesto'* ]]
}

@test "make rotar-psk: exige PEER" {
  run make -n rotar-psk VIA=vpn
  [ "$status" -ne 0 ]
  [[ $output == *"falta PEER"* ]]
}
```

`tests/stubs/rotar-psk-sudo`:

```bash
#!/usr/bin/env bash
# Stub de sudo para wg-rotar-psk.bats: registra su argv y ejecuta el resto (que cae en los stubs).
# Registro: un archivo por llamada en $REGISTRO_ARGV, numerado en orden, con cada argumento
# terminado en NUL. Así se conservan los límites entre argumentos (nunca se juntan en una sola cadena).
set -euo pipefail
: "${REGISTRO_ARGV:?falta REGISTRO_ARGV}"
n=$(find "$REGISTRO_ARGV" -type f | wc -l)
printf '%s\0' sudo "$@" > "$REGISTRO_ARGV/$(printf '%03d' "$n")-sudo"
exec "$@"
```

`tests/stubs/rotar-psk-wg`:

```bash
#!/usr/bin/env bash
# Stub de wg para wg-rotar-psk.bats: registra su argv (un archivo por llamada, NUL entre argumentos)
# y simula genpsk, show <interfaz> public-key y set (guarda lo que llega por stdin en $WG_STDIN).
set -euo pipefail
: "${REGISTRO_ARGV:?falta REGISTRO_ARGV}"
n=$(find "$REGISTRO_ARGV" -type f | wc -l)
printf '%s\0' wg "$@" > "$REGISTRO_ARGV/$(printf '%03d' "$n")-wg"
aleatorio() { od -An -N6 -tx1 /dev/urandom | tr -d ' \n'; }
case "${1:-}" in
  genpsk) echo "PSK$(aleatorio)" ;;
  show)
    [[ ${3:-} == public-key ]] || { echo "stub wg: show sin public-key no soportado" >&2; exit 2; }
    printf '%s\n' "${WG_PUB_LOCAL:?falta WG_PUB_LOCAL}"
    ;;
  set) cat > "${WG_STDIN:?falta WG_STDIN}" ;;
  *) echo "stub wg: subcomando no soportado: ${1:-}" >&2; exit 2 ;;
esac
```

`tests/stubs/rotar-psk-wg-quick`:

```bash
#!/usr/bin/env bash
# Stub de wg-quick para wg-rotar-psk.bats: solo registra su argv (un archivo por llamada, NUL entre argumentos).
set -euo pipefail
: "${REGISTRO_ARGV:?falta REGISTRO_ARGV}"
n=$(find "$REGISTRO_ARGV" -type f | wc -l)
printf '%s\0' wg-quick "$@" > "$REGISTRO_ARGV/$(printf '%03d' "$n")-wg-quick"
```

`tests/stubs/rotar-psk-ssh`:

```bash
#!/usr/bin/env bash
# Stub de ssh para wg-rotar-psk.bats: la rotación NUNCA debe usar ssh. Registra el intento y falla.
set -euo pipefail
: "${REGISTRO_ARGV:?falta REGISTRO_ARGV}"
n=$(find "$REGISTRO_ARGV" -type f | wc -l)
printf '%s\0' ssh "$@" > "$REGISTRO_ARGV/$(printf '%03d' "$n")-ssh"
echo "stub ssh: la rotación de la PSK no debe usar ssh" >&2
exit 97
```

Implementación de referencia `scripts/wg-peer-rotar-psk.sh`:

```bash
#!/usr/bin/env bash
# Rota la PSK de un peer WireGuard sin cambiarle claves ni IP (reemplaza a scripts/cf-apex/rotar-vpn.sh, IC-02).
#   generar <nombre>                    PSK nueva → <peers>/<nombre>.psk.sops.yaml, cifrada. No toca ningún servidor.
#   aplicar-local <nombre> [interfaz]   Pasa la PSK del repo a la interfaz local (contabo por omisión) y la guarda.
# El servidor la recibe con `make apply TAGS=wireguard VIA=vpn` (rol wireguard, wg syncconf); `make rotar-psk`
# encadena los tres pasos. La PSK nunca va en argv, en logs ni en el temporal compartido: vive en una variable, en un archivo propio
# 0600 dentro de $XDG_RUNTIME_DIR (tmpfs del usuario) que el trap borra, y en una tubería hacia
# `wg set … preshared-key /dev/stdin`. Nada pasa por otra máquina: solo este equipo y el servidor por la VPN.
set -euo pipefail
umask 077

RAIZ="${INFRA_REPO:-$(cd "$(dirname "$0")/.." && pwd)}"
# SERVIDOR (contabo por omisión) → VARS, PEERS, PEERS_REL, SUFIJO_MAKE, leer_var.
# shellcheck source=scripts/servidor.sh
# La raíz puede venir de INFRA_REPO; ShellCheck no puede resolver esta ruta dinámica.
# shellcheck disable=SC1091
source "$RAIZ/scripts/servidor.sh"

error() { printf 'error: %s\n' "$*" >&2; exit 1; }
uso() { error "uso: $(basename "$0") generar <nombre> | aplicar-local <nombre> [interfaz]"; }

[[ $# -ge 2 ]] || uso
accion=$1
nombre=$2
[[ $nombre =~ ^[a-z0-9]([a-z0-9-]{0,30}[a-z0-9])?$ ]] || error "nombre inválido: '$nombre'"
[[ -e "$PEERS/$nombre.yml" ]] || error "no existe el peer '$nombre'"
psk_rel="$PEERS_REL/$nombre.psk.sops.yaml"

case $accion in
  generar)
    [[ $# -eq 2 ]] || uso
    for herramienta in wg sops; do
      command -v "$herramienta" >/dev/null || error "falta herramienta requerida: $herramienta"
    done
    privado="${XDG_RUNTIME_DIR:-}"
    [[ -n $privado && -d $privado && ! -L $privado && -O $privado ]] \
      || error "XDG_RUNTIME_DIR no es un directorio propio: la PSK no se escribe en un directorio compartido"
    [[ $(stat -c %a "$privado") == 700 ]] || error "XDG_RUNTIME_DIR debe tener permisos 0700"
    plano=$(mktemp -p "$privado" psk.XXXXXX)
    cifrado=$(mktemp -p "$privado" psk-cifrada.XXXXXX)
    trap 'rm -f "$plano" "$cifrado"' EXIT
    psk=$(wg genpsk)
    [[ -n $psk ]] || error "wg genpsk no devolvió nada"
    printf 'psk: "%s"\n' "$psk" > "$plano"
    unset psk
    # Primero se cifra: si sops falla, la PSK vigente del repo queda intacta.
    (cd "$RAIZ" && sops encrypt --filename-override "$psk_rel" \
      --input-type yaml --output-type yaml "$plano") > "$cifrado"
    mv "$cifrado" "$RAIZ/$psk_rel"
    echo "PSK nueva de '$nombre' cifrada en $psk_rel (no se imprime)."
    echo "Siguiente: make apply TAGS=wireguard VIA=vpn$SUFIJO_MAKE y, en el equipo de '$nombre':"
    echo "  $(basename "$0") aplicar-local $nombre [interfaz]"
    ;;
  aplicar-local)
    [[ $# -le 3 ]] || uso
    interfaz=${3:-contabo}
    [[ $interfaz =~ ^[A-Za-z0-9_=+.-]{1,15}$ ]] || error "interfaz inválida: '$interfaz'"
    pub_servidor=$(leer_var wg_servidor_clave_publica)
    [[ -n $pub_servidor ]] || error "falta wg_servidor_clave_publica en group_vars/$SERVIDOR/vars.yml"
    pub_peer=$(sed -nE 's/^clave_publica:[[:space:]]*"?([^"]*)"?[[:space:]]*$/\1/p' "$PEERS/$nombre.yml")
    pub_local=$(sudo wg show "$interfaz" public-key)
    # Aplicar la PSK de otro dispositivo a esta interfaz cortaría el túnel de este equipo.
    [[ -n $pub_peer && $pub_local == "$pub_peer" ]] \
      || error "la interfaz '$interfaz' no es el peer '$nombre' (su clave pública no coincide): no se toca"
    psk=$(cd "$RAIZ" && sops decrypt --extract '["psk"]' "$psk_rel") || error "sops no pudo descifrar $psk_rel"
    # Una PSK vacía en `wg set` la quitaría del peer: se corta antes.
    [[ -n $psk ]] || error "la PSK descifrada está vacía"
    # printf es interno de bash: la PSK viaja por la tubería, nunca como argumento de un proceso.
    printf '%s\n' "$psk" | sudo wg set "$interfaz" peer "$pub_servidor" preshared-key /dev/stdin
    unset psk
    sudo wg-quick save "$interfaz"
    echo "PSK de '$nombre' aplicada a la interfaz local '$interfaz' y guardada en su configuración."
    ;;
  *) uso ;;
esac
```

## Tarea 3: runbook de rotación y acción pendiente de César

Archivos: crear `tests/rotar-psk-runbook.bats`; editar `README.md` y `docs/rotacion-secretos.md`.

Cambios (texto de referencia abajo, ensayado en verde contra el test):
- `README.md`: nueva sección `## WireGuard: rotar la PSK de este equipo` justo antes de
  `## WireGuard: acceso por isla (rol \`vpn_acceso\`, apagado por omisión)`. No escribir en el README las cadenas
  `muni-graneros` ni `gh_lectura_muni` (las vigila `tests/separacion-entidades.bats`) ni `rotar-vpn.sh`.
- `docs/rotacion-secretos.md`:
  - Fila `| PSK de un peer WireGuard |` (línea 15): columna «Cómo» pasa a
    ``Peer de este equipo: `make rotar-psk PEER=<este equipo> VIA=vpn` (conserva claves e IP); otros dispositivos: `make revocar` + `make peer` (ver «Peers WireGuard»)``;
    la última columna sigue `sin registro`.
  - En el bloque de `### Peers WireGuard (PSK y clave privada del peer)`, primera línea del bloque bash:
    `make rotar-psk PEER=<este equipo> VIA=vpn   # solo la PSK del peer de este equipo: misma clave e IP (README)`.
  - Nueva subsección `### Pendiente de César: rastro de rotar-vpn.sh (IC-02)` justo antes de
    `### Clave del servidor WireGuard`. Es la única parte de la documentación que puede nombrar `rotar-vpn.sh`.

1. Escribir el test y registrar el rojo:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic02-rotar-vpn-r2 3 --rojo '~/bin/carga-segura ic02-rotar-vpn-t3 -- bats tests/rotar-psk-runbook.bats'`
2. Editar los dos documentos.
3. Verde:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic02-rotar-vpn-r2 3 '~/bin/carga-segura ic02-rotar-vpn-t3 -- bats tests/rotar-psk-runbook.bats'`
4. Commit: `git commit --only -- tests/rotar-psk-runbook.bats README.md docs/rotacion-secretos.md`

`tests/rotar-psk-runbook.bats`:

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load ayudante

# IC-02: runbook de la rotación de la PSK y acción pendiente de César por el script retirado.

DOC="docs/rotacion-secretos.md"
README_SECCION='^## WireGuard: rotar la PSK de este equipo'
PENDIENTE='^### Pendiente de César: rastro de rotar-vpn.sh (IC-02)'

@test "README: sección para rotar la PSK de este equipo con make rotar-psk" {
  grep -q "$README_SECCION" README.md
  s=$(sed -n "/$README_SECCION/,/^## /p" README.md | sed '$d')
  local t
  for t in 'make rotar-psk PEER=' 'VIA=vpn' 'wg show contabo latest-handshakes' 'ssh deploy@10.77.0.1 hostname' \
    'git commit --only -- wireguard' 'consola VNC' 'make revocar' 'XDG_RUNTIME_DIR' 'NO VERIFICADO'; do
    [[ $s == *"$t"* ]] || { echo "falta en la sección del README: $t" >&2; return 1; }
  done
}

@test "rotación: la fila de la PSK de un peer apunta a make rotar-psk y conserva 'sin registro'" {
  fila=$(grep -E '^\| PSK de un peer WireGuard \|' "$DOC")
  [[ $fila == *'make rotar-psk'* ]]
  [[ $fila == *'sin registro'* ]]
}

@test "rotación: la sección de comandos de peers documenta make rotar-psk" {
  s=$(sed -n '/^### Peers WireGuard/,/^### /p' "$DOC")
  [[ $s == *'make rotar-psk PEER=<este equipo> VIA=vpn'* ]]
}

@test "rotación: acción pendiente de César por el script retirado (IC-02)" {
  grep -q "$PENDIENTE" "$DOC"
  s=$(sed -n "/$PENDIENTE/,/^##/p" "$DOC")
  local t
  for t in '/tmp/contabo.psk' 'shred -u' 'authorized_keys' 'ssh-keygen -lf' 'ssh-keygen -R' 'known_hosts' \
    'make rotar-psk' 'César' 'VPS municipal'; do
    [[ $s == *"$t"* ]] || { echo "falta en la sección pendiente: $t" >&2; return 1; }
  done
}

@test "docs: ningún documento vigente ofrece rotar-vpn.sh como comando (solo la sección pendiente lo nombra)" {
  run grep -nF 'rotar-vpn.sh' README.md Makefile
  [ "$status" -eq 1 ] || { printf '%s\n' "$output" >&2; return 1; }
  fuera=$(sed "/$PENDIENTE/,/^##/d" "$DOC")
  if printf '%s\n' "$fuera" | grep -nF 'rotar-vpn.sh'; then
    echo "docs/rotacion-secretos.md nombra rotar-vpn.sh fuera de la sección pendiente" >&2
    return 1
  fi
}
```

Texto de referencia de la sección del README:

```markdown
## WireGuard: rotar la PSK de este equipo

Rota la PSK del peer de **este** equipo (Xeon o ThinkPad) sin cambiarle claves ni IP, todo por la VPN directa a
Contabo: ninguna otra máquina participa.

1. Con la VPN arriba: `make rotar-psk PEER=<nombre del peer de este equipo> VIA=vpn` (interfaz local `contabo` por
   omisión; otra con `INTERFAZ=<nombre>`). Encadena:
   - `scripts/wg-peer-rotar-psk.sh generar`: PSK nueva con `wg genpsk`, cifrada con sops en
     `wireguard/peers/<nombre>.psk.sops.yaml`. El texto plano solo existe en un archivo 0600 dentro de
     `XDG_RUNTIME_DIR` (tmpfs del usuario), que el trap borra; nunca en argv, en logs ni en el temporal compartido.
   - `make apply TAGS=wireguard VIA=vpn`: el rol reescribe `wg0.conf` y aplica con `wg syncconf`.
   - `scripts/wg-peer-rotar-psk.sh aplicar-local`: comprueba que la interfaz local es ese peer (misma clave pública),
     pasa la PSK por stdin a `sudo wg set <interfaz> peer <servidor> preshared-key /dev/stdin` y la guarda con
     `sudo wg-quick save <interfaz>` (reescribe el `.conf` local sin comentarios).
   - `make verificar ROL=wireguard VIA=vpn`.
2. Probar: `sudo wg show contabo latest-handshakes` (handshake de hace segundos) y `ssh deploy@10.77.0.1 hostname`.
3. Commit: `git commit --only -- wireguard/peers/<nombre>.psk.sops.yaml` (mensaje en español, el porqué).

Si algo falla a mitad de camino:
- Falla el `make apply`: el servidor sigue con la PSK anterior y la interfaz local no se tocó. Se descarta la nueva con
  `git checkout HEAD -- wireguard/peers/<nombre>.psk.sops.yaml` (aún no hay commit).
- El apply terminó pero el túnel no vuelve: `scripts/wg-peer-rotar-psk.sh aplicar-local <nombre>` es solo local (no
  necesita la VPN); se repite. Si tampoco basta, la entrada es la consola VNC del panel de Contabo.

NO VERIFICADO: que la sesión vigente del túnel aguante el `wg syncconf` del servidor hasta que termina el apply.
WireGuard conserva las claves de sesión ya negociadas hasta el siguiente handshake (unos 2 minutos); no se ensayó
contra el servidor real.

Otros dispositivos (teléfono, Windows): `make revocar` + `make peer` (README, «WireGuard: revocar un dispositivo»).
`rotar-psk` se niega a aplicar en esta interfaz la PSK de otro dispositivo.
```

Texto de referencia de la sección pendiente en `docs/rotacion-secretos.md`:

```markdown
### Pendiente de César: rastro de rotar-vpn.sh (IC-02)

Hasta 2026-12 existió `scripts/cf-apex/rotar-vpn.sh`, que administraba Contabo **a través del VPS municipal**:
entraba por SSH al VPS municipal, desde ahí como root a Contabo (`StrictHostKeyChecking=accept-new`) y dejaba la PSK
en `/tmp/contabo.psk` del VPS municipal, sin `umask` (0644) y sin borrarla si fallaba a mitad. Se retiró
(auditoría 2026-12-01, IC-02). Este repo no ejecuta nada contra el VPS municipal: lo revisa César, a mano y por su
acceso municipal, sin pasar credenciales ni llaves de Hefesto por ese servidor.

1. En el VPS municipal: `ls -l /tmp/contabo.psk`. Si existe: `shred -u /tmp/contabo.psk` y la PSK se da por expuesta
   (paso 4).
2. En el VPS municipal, las llaves del usuario que corría el script: `ssh-keygen -lf ~/.ssh/<llave>.pub` por cada
   llave, y `ssh-keygen -R 169.58.119.128` para quitar la entrada de Contabo de `known_hosts` (la dejó `accept-new`).
3. En Contabo (`ssh deploy@10.77.0.1`): `sudo ssh-keygen -lf /root/.ssh/authorized_keys` y comparar huellas con el
   paso 2. Si alguna coincide: quitar esa línea de `/root/.ssh/authorized_keys` (este repo no lo gestiona) y tratar la
   PSK como expuesta (paso 4). Con `PermitRootLogin no` la llave no debería entrar, pero no se deja ahí.
4. PSK expuesta, o el script llegó a correr: `make rotar-psk PEER=cesar-xeon VIA=vpn` desde el Xeon (README,
   «WireGuard: rotar la PSK de este equipo») y anotar la rotación en `docs/secretos-pruebas.md` sin el valor.
```

## Verificación final

Comprobación puntual y liviana (antes de los tres):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic02-rotar-vpn-r2 final '~/bin/carga-segura ic02-rotar-vpn-tfinal -- bats tests/separacion-entidades-hosts.bats tests/wg-rotar-psk.bats tests/rotar-psk-runbook.bats'
```

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic02-rotar-vpn-r2 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic02-rotar-vpn-r2 final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ic02-rotar-vpn-r2 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.

Lo que antes se corría en local y ahora comprueba el CI del PR (job Tests): `tests/wg-scripts.bats`, `tests/separacion-entidades.bats`, `tests/rotacion-doc.bats`, `tests/estructura.bats` y `make shellcheck`.

Además, sin gastar modelo: `git diff --stat origin/main...HEAD` debe tocar solo los archivos listados en las tres
tareas (ni `scripts/cf-apex/restaurar-vpn.sh`, ni `tests/stubs/wg`, ni nada bajo `~/.claude/skills`).

## Fuera de alcance

- Ejecutar la rotación real de la PSK (`make rotar-psk`, `make apply`, `make verificar`) y cualquier comando contra
  Contabo o el VPS municipal: lo decide y lo corre César siguiendo el runbook.
- La revisión del VPS municipal (`/tmp/contabo.psk`, llaves, `known_hosts`) y de `/root/.ssh/authorized_keys` en
  Contabo: queda documentada como acción pendiente de César, no se automatiza.
- IC-03 (`scripts/cf-apex/restaurar-vpn.sh` pasa la PSK por argv a `sudo python3`): otro carril.
- Rotación de PSK para dispositivos que no son este equipo (teléfono, Windows): sigue siendo `make revocar` + `make peer`.
- Gestionar `/root/.ssh/authorized_keys` de Contabo desde Ansible.
- Push, PR y merge.

PLAN_LISTO
