# Plan: asterisk-queue-log-privacidad — queue_log apagado (Ley 21.719) y comprobaciones negadas de humo.sh que fallan si el productor cae

Worktree `/home/cesar/ai-worktrees/asterisk-queue-log-privacidad`, rama `ci/asterisk-queue-log-privacidad`, creada desde `origin/ci/asterisk-endurecido-r2`
(`aa4e1650`, el commit aprobado de asterisk-endurecido-r6). Base para `revisar`: `aa4e1650`. `infra/asterisk` no
existe en `origin/develop`: vive solo en la rama de CI, por eso se parte de ella (misma base que
`~/ai-worktrees/asterisk-endurecido-r3`). **Zona sensible** (telefonía, CI, privacidad Ley 21.719). Entidad:
Municipalidad de Graneros. Sin build ni contenedores de Asterisk en local, sin push: el push y la CI los hace el
arquitecto; la PR a `develop` queda abierta sin merge.

## Datos de cliente: no

## Diagnóstico

Medido hoy (10-dic) sobre `aa4e1650` y el tarball oficial de Asterisk 20.22.0 (sha256 de `Dockerfile:30` verificado):

- **queue_log está activo.** `infra/asterisk/templates/logger.conf.tpl:1-4` deja `[general]` vacío (solo
  `[logfiles] console => notice,warning,error`), y `entrypoint.sh:68-70` lo renderiza sobre `/etc/asterisk/logger.conf`
  (pisa el de `make samples`, `Dockerfile:169`). Sin la clave, rige el valor por defecto de Asterisk:
  `main/logger.c:788` `logfiles.queue_log = 1;` (el propio `configs/samples/logger.conf.sample:30-32` dice «defaults to
  yes»). Al terminar el arranque, `logger_queue_start()` (`main/logger.c:2178-2190`) abre
  `$ASTLOGDIR/queue_log` en modo `a` (`logger.c:2156-2162`) y escribe `QUEUESTART`.
- **Evidencia en la CI:** el listado de diagnóstico de r6 (run `48643472558`, paso «Prueba de humo») muestra
  `-rw------- 1 asterisk asterisk 38 … queue_log` en `/var/log/asterisk`: 38 bytes = una línea
  `<epoch>|NONE|NONE|NONE|QUEUESTART|`. Hoy no guarda números porque no hay colas.
- **Qué escribiría:** `apps/app_queue.c:9119-9127`: el evento `ENTERQUEUE` registra
  `ast_channel_caller(chan)->id.number.str`, el número de quien llama, sin plazo ni rotación por antigüedad. Con
  `autoload=yes` (`templates/modules.conf.tpl:2`) `app_queue.so` se carga; `queues.conf` es el de `make samples`
  (`configs/samples/queues.conf.sample`): solo `[general]` con `persistentmembers = yes` (línea 10) y
  `monitor-type = MixMonitor` (línea 42), ninguna cola definida, y `templates/extensions.conf.tpl` no usa `Queue()`.
  Basta que alguien agregue una cola para que el archivo empiece a guardar números de origen: incumple la
  minimización de la Ley 21.719, igual que los CDR/CEL que `modules.conf.tpl:12-28` ya apaga.
- **Corrección por configuración:** `queue_log = no` en `[general]` (`logger.c:832-833` la lee). Con la clave en
  `no`, `logger_queue_init()` (`logger.c:2147-2149`) no abre el archivo y `ast_queue_log()` (`logger.c:996, 1044`)
  no escribe nada (sin backend realtime `queue_log`, que la imagen no configura). No se toca `queues.conf` ni
  `modules.conf`: el objetivo es el archivo, no la aplicación.
- **Comprobaciones negadas pendientes** (`humo.sh:119, 122, 137, 141`, declaradas fuera de alcance en r5 y r6): las
  cuatro son `<productor> | grep … >/dev/null && falla … || ok …` con `set -euo pipefail` (`humo.sh:5`). Si el
  productor (`rx` = `docker exec … asterisk -rx`, `humo.sh:102`, o `docker logs`) cae, la tubería sale distinto de 0
  y la comprobación imprime **ok**: falso verde. Además `asterisk -rx` sale 0 aunque el comando de CLI falle, así que
  el código de salida no basta: `main/pbx.c:4164` imprime `There is no existence of '%s' context` si el contexto no
  existe, `main/pbx.c:4178-4181` cierra `dialplan show` con `-= %d extensions (%d priorities) in %d contexts. =-`,
  `main/pbx.c:3939` abre cada contexto con `[ Context '%s' created by '%s' ]`, y `main/named_acl.c:439/446` imprime
  `Could not find ACL named '%s'` o `ACL: %s`. La corrección captura primero la salida del productor, exige su
  código 0 y su marca (cabecera del contexto, línea `ACL: acl-gtd`, resumen con N > 0), y solo entonces decide;
  si no, `falla "no se pudo leer …"`. Los mensajes y el orden de las ramas `&& falla … || ok …` no cambian, así que
  `humo-tuberias.bats` t5 sigue igual para estas cuatro.
- `humo-tuberias.bats` amarra las cuatro líneas viejas en `t3` (líneas 26, 27, 31 y 32): se quitan esas cuatro y
  el comportamiento nuevo lo prueban t10-t13 con `rx`/`docker` falsos (funciones de bash). `t5` cambia solo por la
  c3 nueva de queue_log (dos líneas más). t8/t9 extraen el bloque c2 hasta `^modulos_cdr_cel=`: la c3 va **después**
  de la línea de `cdr show status` para no tocarlos.
- Prototipo del arquitecto sobre una copia en el scratchpad (sin tocar el repo): con solo los tests de la Tarea 1,
  q1-q4 y t5 fallan y t1-t4, t6-t9 pasan; con el cambio, 13/13. Con los tests de la Tarea 2, t10-t13 fallan y t1-t9
  pasan; con el cambio, 13/13 en `humo-tuberias.bats` y 4/4 en `privacidad.bats`, también con `PATH=/usr/bin:/bin`;
  `shellcheck -S error humo.sh` en 0. La suite completa `bats infra/asterisk/tests/` da 202/202 en `aa4e1650`.
- El workflow `.github/workflows/asterisk-imagen.yml` **no se toca**: `ci-imagen.bats` c12 exige los once pasos
  exactos; el paso «Correr los bats» corre `bats infra/asterisk/tests/` y recoge solo el archivo nuevo
  `privacidad.bats`; la c3 corre dentro del paso «Prueba de humo». c4 deja como único disparador
  `ci/asterisk-endurecido-r2`: la CI real la lanza el arquitecto llevando el mismo commit a esa rama por avance rápido.

## Decisiones sobre la crítica de la ronda 1

- **Objeción 1 (n2 con `docker logs` vacío) — no se acepta, con motivo.** Para n2 la marca de lectura es el código 0 de
  `docker logs`: un registro leído y vacío es una lectura real y significa que no hubo avisos de acl. El falso verde que
  este slug corrige es el del productor caído (código distinto de 0), y n2 ya falla ahí. Exigir salida no vacía haría
  depender la prueba de la verbosidad de consola de Asterisk (`logger.conf.tpl`: `console => notice,warning,error`, sin
  `verbose`): un arranque limpio sin NOTICE daría un rojo falso. n1, n3 y n4 sí exigen marca porque `asterisk -rx`
  sale 0 aunque el comando de CLI falle; `docker logs` no tiene ese problema.
- **Objeción 2** aceptada (`env -u` en `privacidad.bats`, sigue en 76 líneas). **Objeción 3** aceptada (escáner rojo →
  `bloqueo.md` y decide el arquitecto). **Objeción 5** aceptada (la Tarea 2 mide contra `aa4e1650`, cuentas acumuladas).
- **Objeción 4 (PR a `develop`) — se mantiene por instrucción de César (10-dic):** «la PR va a develop sin merge».
  `ci/asterisk-endurecido-r2` no tiene PR (comprobado con `gh pr list --head`, vacío), así que no se duplica nada: se abre
  una sola PR, en borrador, de `ci/asterisk-queue-log-privacidad` a `develop`, y su descripción dice que arrastra los
  commits de r2-r6 (`infra/asterisk` no está en `develop`) y que nunca se fusiona.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una clave de configuración y el criterio de cuatro comprobaciones
  de un script de prueba.

## Docker permitido

Solo lo que ya usa la suite `bats infra/asterisk/tests/` (renders `docker compose … config`, que no crean nada, y el
`docker run --rm` efímero de `webrtc.bats`), igual que en r4-r6. Nada de `docker build`, `docker compose up` ni
`docker run` de la imagen de Asterisk ni de recursos ajenos. q4 y t10-t13 usan un `docker`/`rx` **falso** (funciones
de bash), no Docker.

## Reglas para el constructor

- Solo se tocan `infra/asterisk/templates/logger.conf.tpl`, `infra/asterisk/tests/humo.sh`,
  `infra/asterisk/tests/humo-tuberias.bats` y el archivo nuevo `infra/asterisk/tests/privacidad.bats`. Nada más.
- TDD: tests en rojo con `verificar.sh … <N> --rojo`, después el cambio, commit, verde. Registra SIEMPRE con
  `env -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-queue-log-privacidad <N|final> [--rojo] '<comando>'`. Nunca edites ni trunques `verificacion.txt`. Si `verificar.sh` sale 65 o 75,
  escribe `bloqueo.md` y para.
- Commit con `git -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad commit --only -m "<mensaje>" -- <rutas>` (archivo nuevo: antes `git -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad add -- <esa ruta>`),
  hooks activos (nunca `--no-verify`, `core.hooksPath=/dev/null` ni `*_OMITIR`), sin atribución a una IA. Sin push.
- Copia los bloques de este plan **exactos** (espacios, comillas y acentos incluidos). Nada que ubique al servidor.
- Si `shellcheck` o `bats` no están, o un test contradice lo que ves: `bloqueo.md` con comando, salida y motivo, y
  para. No corras `claude-arquitecto.sh`. No edites este plan. Usa `git -C`/`env -C`; nunca `cd`.

## Tarea 1 — queue_log apagado en logger.conf, con test que falla si vuelve, y criterio c3 en humo.sh

**Pasos**

1. Crear `infra/asterisk/tests/privacidad.bats` con exactamente este contenido (termina en `}` y salto de línea):

```bash
#!/usr/bin/env bats
# privacidad.bats: Ley 21.719 (minimización). El queue_log de Asterisk viene ENCENDIDO por defecto
# (main/logger.c:788 de 20.22.0) y escribe /var/log/asterisk/queue_log desde el arranque (QUEUESTART);
# con una cola, el evento ENTERQUEUE guarda el número de quien llama (apps/app_queue.c:9119-9127).
# La plantilla de logger.conf lo apaga y la prueba de humo exige que no exista ningún queue_log*.

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  HUMO="$BATS_TEST_DIRNAME/humo.sh"
  CONF="$BATS_TEST_TMPDIR/conf"; mkdir -p "$CONF"
  TLS="$BATS_TEST_TMPDIR/tls"; mkdir -p "$TLS"
  printf 'certificado-de-prueba\n' > "$TLS/xeon.crt"
  printf 'llave-de-prueba\n' > "$TLS/xeon.key"
  CLAVE_ANEXO_101=prueba-101 CLAVE_ANEXO_102=prueba-102 CLAVE_ANEXO_999=prueba-999 \
  CLAVE_ANEXO_101_WEB=prueba-web TELEFONIA_HMAC_SECRETO=prueba-hmac \
  TLS_CERT_FILE="$TLS/xeon.crt" TLS_KEY_FILE="$TLS/xeon.key" \
  ASTERISK_PLANTILLAS="$RAIZ/templates" ASTERISK_CONF="$CONF" \
  env -u GTD_SBC_IP -u GTD_DID -u TRANSCRIBIR_LAB ASTERISK_SOLO_RENDERIZAR=1 bash "$RAIZ/entrypoint.sh"
  LOG="$CONF/logger.conf"
}

general() { awk '/^\[/{en=($0=="[general]")} en' "$LOG"; }

@test "q1: el logger.conf renderizado apaga queue_log dentro de [general]" {
  [ -s "$LOG" ]
  [ "$(general | grep -cxE 'queue_log *= *no')" -eq 1 ]
}

@test "q2: queue_log es la única clave queue_log* del logger.conf renderizado" {
  [ "$(grep -cE '^[[:space:]]*queue_log' "$LOG")" -eq 1 ]
}

@test "q3: la plantilla de logger.conf es exactamente la esperada" {
  esperado='[general]
; Ley 21.719: queue_log viene encendido por defecto y su evento ENTERQUEUE guarda el número de quien llama.
queue_log = no

[logfiles]
console => notice,warning,error'
  [ "$(cat "$RAIZ/templates/logger.conf.tpl")" = "$esperado" ]
}

@test "q4: la prueba de humo falla si existe un queue_log* o si no puede revisarlo, y nunca da ok en esos casos" {
  bloque="$(awk '/^# c3: queue_log apagado/{en=1} en{print} en && /^fi$/{exit}' "$HUMO")"
  [ -n "$bloque" ]
  d="$BATS_TEST_TMPDIR/asterisk-log"
  mkdir -p "$d/cdr-csv"
  : > "$d/messages"
  comprobar='set -euo pipefail
D="$1"
CONTENEDOR=prueba
ok()    { printf "ok %s\n" "$*"; }
falla() { printf "FALLA %s\n" "$*"; }
docker() { [ "$1" = exec ] && [ "$2" = prueba ] || return 97; shift 2; local a=() x; for x in "$@"; do a+=("${x//\/var\/log\/asterisk/$D}"); done; "${a[@]}"; }
eval "$2"'
  OK='ok sin queue_log en /var/log/asterisk tras las llamadas'
  MAL='FALLA hay queue_log en /var/log/asterisk'
  run bash -c "$comprobar" _ "$d" "$bloque"
  [ "$status" -eq 0 ]; [ "$output" = "$OK" ]
  for f in queue_log queue_log.1 sub/queue_log; do
    mkdir -p "$(dirname "$d/$f")"
    : > "$d/$f"
    run bash -c "$comprobar" _ "$d" "$bloque"
    [ "$status" -eq 0 ]
    [ "$output" = "$MAL" ] || { echo "no detectó $f: $output"; false; }
    rm -f "$d/$f"
  done
  run bash -c 'set -euo pipefail
CONTENEDOR=prueba
ok()    { printf "ok %s\n" "$*"; }
falla() { printf "FALLA %s\n" "$*"; }
docker() { return 1; }
eval "$1"' _ "$bloque"
  [ "$status" -eq 0 ]
  [ "$output" = "FALLA no se pudo revisar queue_log en /var/log/asterisk" ]
}
```

2. En `infra/asterisk/tests/humo-tuberias.bats`, dentro de `t5`:
   - cambiar la línea
     `  # Secuencia generada el 10-dic desde ebd0e471 (sin git: el runner clona con profundidad 1).` por
     `  # Secuencia generada el 10-dic desde ebd0e471 (sin git: el runner clona con profundidad 1), más la c3 de queue_log.`
   - justo después de la línea `|| falla "cdr show status lista backends: $(grep -A10 'Registered Backends' <<< "`
     insertar exactamente estas dos líneas (sin sangría):

```
&& falla "hay queue_log en /var/log/asterisk"
|| ok "sin queue_log en /var/log/asterisk tras las llamadas"
```

3. Registrar el rojo (abajo): fallan q1, q2, q3, q4 y t5; t1-t4 y t6-t9 pasan.
4. Reemplazar `infra/asterisk/templates/logger.conf.tpl` entero por exactamente:

```
[general]
; Ley 21.719: queue_log viene encendido por defecto y su evento ENTERQUEUE guarda el número de quien llama.
queue_log = no

[logfiles]
console => notice,warning,error
```

5. En `infra/asterisk/tests/humo.sh`, justo **después** de la línea que empieza por
   `grep -q '(none)' <<< "$estado_cdr" && ok "sin backends CDR registrados"` (hoy la 169) y antes de la línea en blanco
   que precede a `# 4a.`, insertar exactamente:

```bash
# c3: queue_log apagado (Ley 21.719: el evento ENTERQUEUE de app_queue guarda el número de quien llama). La
# plantilla de logger.conf pone `queue_log = no`; tras las llamadas no puede existir ningún queue_log* (ni rotado).
if registros_cola="$(docker exec "$CONTENEDOR" find /var/log/asterisk -mindepth 1 -name 'queue_log*')"; then
  [[ -n "$registros_cola" ]] && falla "hay queue_log en /var/log/asterisk" || ok "sin queue_log en /var/log/asterisk tras las llamadas"
else
  falla "no se pudo revisar queue_log en /var/log/asterisk"
fi
```

6. Commit (mensaje abajo) y registrar el verde.

**Verificación**

Rojo (tras los pasos 1-2, antes del 4):

```bash
env -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-queue-log-privacidad 1 --rojo 'P=infra/asterisk/tests/privacidad.bats; H=infra/asterisk/tests/humo-tuberias.bats; bats --filter "^t([1-4]|[6-9]):" "$H" || exit 0; for t in q1 q2 q3 q4; do bats --filter "^$t:" "$P" >/dev/null && exit 0; done; bats --filter "^t5:" "$H" >/dev/null && exit 0; exit 1'
```

Sale distinto de 0 **solo** con el rojo exacto. Si `--rojo` lo rechaza, `bloqueo.md` y parar.

Verde (tras los pasos 4-5 y el commit):

```bash
env -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-queue-log-privacidad 1 'command -v shellcheck >/dev/null && shellcheck -S error infra/asterisk/tests/humo.sh infra/asterisk/tests/humo-transcripcion.sh && bats infra/asterisk/tests/privacidad.bats infra/asterisk/tests/humo-tuberias.bats && bats infra/asterisk/tests/ && PATH=/usr/bin:/bin bats infra/asterisk/tests/privacidad.bats infra/asterisk/tests/humo-tuberias.bats && test -z "$(git diff --name-only aa4e1650 HEAD | grep -vxE "infra/asterisk/(templates/logger\.conf\.tpl|tests/(humo\.sh|humo-tuberias\.bats|privacidad\.bats))")" && test "$(git diff --numstat aa4e1650 HEAD -- infra/asterisk/templates/logger.conf.tpl | cut -f1,2)" = "$(printf "2\t0")" && test "$(git diff --numstat aa4e1650 HEAD -- infra/asterisk/tests/humo.sh | cut -f1,2)" = "$(printf "7\t0")" && test "$(git diff --numstat aa4e1650 HEAD -- infra/asterisk/tests/humo-tuberias.bats | cut -f1,2)" = "$(printf "3\t1")" && test "$(git show HEAD:infra/asterisk/tests/privacidad.bats | wc -l)" -eq 76'
```

Salida esperada: `exit=0`. Se admiten solo los `skip` de tests que exigen Docker si Docker no está accesible y el
de c10 sin `actionlint`; cada uno se copia con su motivo en `reporte.md`.

**Commit:** `git -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad commit --only -m "asterisk: queue_log apagado en logger.conf (Ley 21.719: ENTERQUEUE guarda el número de quien llama); test que falla si vuelve y la prueba de humo exige que no exista" -- infra/asterisk/templates/logger.conf.tpl infra/asterisk/tests/humo.sh infra/asterisk/tests/humo-tuberias.bats infra/asterisk/tests/privacidad.bats`

## Tarea 2 — Las comprobaciones negadas de humo.sh (119, 122, 137, 141) fallan si el productor cae

**Pasos**

1. En `infra/asterisk/tests/humo-tuberias.bats`, dentro de `t3`, borrar **solo** estas cuatro líneas (las que
   contienen, respectivamente, `dialplan show from-lab`, `(WARNING|ERROR).*acl`, `acl show acl-gtd` y
   `rx '"'"'dialplan show'"'"' |`; hoy las 26, 27, 31 y 32). El resto de `t3` queda igual.
2. Al final de `infra/asterisk/tests/humo-tuberias.bats` (después de la `}` de `t9`), agregar exactamente esto (empieza
   con una línea en blanco y termina en `}` y salto de línea):

```bash

# t10-t13: las cuatro comprobaciones negadas (from-lab, avisos de acl, acl-gtd, dialplan completo) leen primero lo
# que producen rx/docker y fallan si el productor cae o no trae su marca; nunca dan ok sin haber leído.
bloque_n() { awk -v m="^# $1:" '$0 ~ m {en=1} en {print} en && /^fi$/ {exit}' "$HUMO"; }
correr_n() { # <bloque> <salida falsa del productor> <código del productor>
  run env SALIDA="$2" CODIGO="$3" bash -c 'set -euo pipefail
CONTENEDOR=prueba
ok()    { printf "ok %s\n" "$*"; }
falla() { printf "FALLA %s\n" "$*"; }
rx()    { printf "%s\n" "$SALIDA"; return "$CODIGO"; }
docker() { [ "$1" = logs ] && [ "$2" = prueba ] || return 97; printf "%s\n" "$SALIDA"; return "$CODIGO"; }
eval "$1"' _ "$1"
  [ "$status" -eq 0 ]
}

@test "t10: from-lab: con rx caído o sin el contexto falla; con comodines falla; limpio da ok" {
  b="$(bloque_n n1)"; [ -n "$b" ]
  NO='FALLA no se pudo leer el contexto from-lab'
  CAB="[ Context 'from-lab' created by 'pbx_config' ]"
  RES='-= 1 extension (1 priority) in 1 context. =-'
  correr_n "$b" "" 1; [ "$output" = "$NO" ]
  correr_n "$b" "$CAB"$'\n'"  '1511' => 1. Gosub(sub-procesar-1511,s,1)"$'\n'"$RES" 1; [ "$output" = "$NO" ]
  correr_n "$b" "There is no existence of 'from-lab' context" 0; [ "$output" = "$NO" ]
  correr_n "$b" "$CAB"$'\n'"  '1511' => 1. Gosub(sub-procesar-1511,s,1)"$'\n'"$RES" 0; [ "$output" = 'ok from-lab sin comodines' ]
  correr_n "$b" "$CAB"$'\n'"  '_00X.' => 1. Dial(PJSIP/\${EXTEN}@gtd-trunk)"$'\n'"$RES" 0; [ "$output" = 'FALLA from-lab con comodines de salida' ]
  [ "$(grep -cF "rx 'dialplan show from-lab' |" "$HUMO")" -eq 0 ]
}

@test "t11: avisos de acl: con docker logs caído falla; con un aviso de acl falla; sin avisos da ok" {
  b="$(bloque_n n2)"; [ -n "$b" ]
  correr_n "$b" "" 1; [ "$output" = 'FALLA no se pudo leer el registro del contenedor' ]
  correr_n "$b" 'Asterisk Ready.' 0; [ "$output" = 'ok sin avisos de acl en el arranque' ]
  correr_n "$b" '[Dec 10 12:00:00] WARNING[1]: named_acl.c:200 algo con la acl' 0; [ "$output" = 'FALLA el arranque avisa de un problema con acl' ]
  [ "$(grep -cF 'docker logs "$CONTENEDOR" 2>&1 | grep -iE' "$HUMO")" -eq 0 ]
}

@test "t12: acl-gtd: con rx caído o sin la ACL falla; con la red Tailscale falla; sin ella da ok" {
  b="$(bloque_n n3)"; [ -n "$b" ]
  NO='FALLA no se pudo leer acl-gtd'
  ACL=$'\nACL: acl-gtd\n---------------------------------------------\n  0: deny - 0.0.0.0/0.0.0.0'
  correr_n "$b" "" 1; [ "$output" = "$NO" ]
  correr_n "$b" "$ACL" 1; [ "$output" = "$NO" ]
  correr_n "$b" $'\nCould not find ACL named \'acl-gtd\'' 0; [ "$output" = "$NO" ]
  correr_n "$b" "$ACL" 0; [ "$output" = 'ok acl-gtd sin la red Tailscale' ]
  correr_n "$b" "$ACL"$'\n  1: allow - 100.64.0.0/255.192.0.0' 0; [ "$output" = 'FALLA acl-gtd permite la red Tailscale' ]
  [ "$(grep -cF "rx 'acl show acl-gtd' 2>/dev/null |" "$HUMO")" -eq 0 ]
}

@test "t13: dialplan completo: con rx caído o sin resumen falla; con un patrón falla; el UUID de transcripción no cuenta" {
  b="$(bloque_n n4)"; [ -n "$b" ]
  NO='FALLA no se pudo leer el dialplan completo'
  OK='ok dialplan completo sin patrones _ (salvo el del UUID de transcripción)'
  CAB="[ Context 'from-lab' created by 'pbx_config' ]"$'\n'"  '1511' => 1. Gosub(sub-procesar-1511,s,1)"
  RES='-= 3 extensions (5 priorities) in 2 contexts. =-'
  correr_n "$b" "" 1; [ "$output" = "$NO" ]
  correr_n "$b" "$CAB"$'\n'"$RES" 1; [ "$output" = "$NO" ]
  correr_n "$b" "$CAB" 0; [ "$output" = "$NO" ]
  correr_n "$b" '-= 0 extensions (0 priorities) in 0 contexts. =-' 0; [ "$output" = "$NO" ]
  correr_n "$b" "$CAB"$'\n'"$RES" 0; [ "$output" = "$OK" ]
  correr_n "$b" "$CAB"$'\n'"  '_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX' => 1. Answer()"$'\n'"$RES" 0; [ "$output" = "$OK" ]
  correr_n "$b" "$CAB"$'\n'"  '_X.' => 1. Dial(PJSIP/\${EXTEN})"$'\n'"$RES" 0; [ "$output" = 'FALLA el dialplan en ejecución tiene extensiones con patrón' ]
  [ "$(grep -cF "rx 'dialplan show' |" "$HUMO")" -eq 0 ]
}
```

3. Registrar el rojo (abajo): fallan t10, t11, t12 y t13; t1-t9 y q1-q4 pasan.
4. En `infra/asterisk/tests/humo.sh`, reemplazar cada una de las cuatro líneas viejas por su bloque (las líneas de
   comentario que las rodean quedan igual):

   a. La línea 119, `rx 'dialplan show from-lab' | grep -E '_(00|\+|X\.)' >/dev/null && falla "from-lab con comodines de salida" || ok "from-lab sin comodines"`, por:

```bash
# n1: from-lab sin comodines de salida. Si el contexto no se puede leer (rx caído o sin la cabecera del contexto), falla.
if dialplan_lab="$(rx 'dialplan show from-lab')" && grep -F "[ Context 'from-lab' created by" <<< "$dialplan_lab" >/dev/null; then
  grep -E '_(00|\+|X\.)' <<< "$dialplan_lab" >/dev/null && falla "from-lab con comodines de salida" || ok "from-lab sin comodines"
else
  falla "no se pudo leer el contexto from-lab"
fi
```

   b. La línea 122, `docker logs "$CONTENEDOR" 2>&1 | grep -iE '(WARNING|ERROR).*acl' | grep . >/dev/null && falla "el arranque avisa de un problema con acl" || ok "sin avisos de acl en el arranque"`, por:

```bash
# n2: si el registro del contenedor no se puede leer, falla (nunca «sin avisos» con docker caído).
if registro_arranque="$(docker logs "$CONTENEDOR" 2>&1)"; then
  grep -iE '(WARNING|ERROR).*acl' <<< "$registro_arranque" >/dev/null && falla "el arranque avisa de un problema con acl" || ok "sin avisos de acl en el arranque"
else
  falla "no se pudo leer el registro del contenedor"
fi
```

   c. La línea 137, `rx 'acl show acl-gtd' 2>/dev/null | grep '100.64.0.0' >/dev/null && falla "acl-gtd permite la red Tailscale" || ok "acl-gtd sin la red Tailscale"`, por:

```bash
# n3: acl-gtd sin la red Tailscale. Si la ACL no se puede leer (rx caído o sin la línea «ACL: acl-gtd»), falla.
if acl_gtd="$(rx 'acl show acl-gtd' 2>/dev/null)" && grep -xF 'ACL: acl-gtd' <<< "$acl_gtd" >/dev/null; then
  grep '100.64.0.0' <<< "$acl_gtd" >/dev/null && falla "acl-gtd permite la red Tailscale" || ok "acl-gtd sin la red Tailscale"
else
  falla "no se pudo leer acl-gtd"
fi
```

   d. La línea 141, `rx 'dialplan show' | grep -E "^ *'?_" | grep -vE "^ *'_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX'" | grep . >/dev/null && falla "el dialplan en ejecución tiene extensiones con patrón" || ok "dialplan completo sin patrones _ (salvo el del UUID de transcripción)"`, por:

```bash
# n4: si el dialplan completo no se puede leer (rx caído o sin el resumen «-= N extensions (…» con N > 0), falla.
if dialplan_todo="$(rx 'dialplan show')" && grep -E '^-= [1-9][0-9]* extensions? \(' <<< "$dialplan_todo" >/dev/null; then
  grep -E "^ *'?_" <<< "$dialplan_todo" | grep -vE "^ *'_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX'" | grep . >/dev/null && falla "el dialplan en ejecución tiene extensiones con patrón" || ok "dialplan completo sin patrones _ (salvo el del UUID de transcripción)"
else
  falla "no se pudo leer el dialplan completo"
fi
```

5. Commit (mensaje abajo) y registrar el verde.

**Verificación**

Rojo (tras los pasos 1-2, antes del 4):

```bash
env -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-queue-log-privacidad 2 --rojo 'H=infra/asterisk/tests/humo-tuberias.bats; bats --filter "^t[1-9]:" "$H" || exit 0; bats infra/asterisk/tests/privacidad.bats || exit 0; for t in t10 t11 t12 t13; do bats --filter "^$t:" "$H" >/dev/null && exit 0; done; exit 1'
```

Verde (tras el paso 4 y el commit):

```bash
env -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-queue-log-privacidad 2 'command -v shellcheck >/dev/null && shellcheck -S error infra/asterisk/tests/humo.sh infra/asterisk/tests/humo-transcripcion.sh && bats infra/asterisk/tests/privacidad.bats infra/asterisk/tests/humo-tuberias.bats && bats infra/asterisk/tests/ && PATH=/usr/bin:/bin bats infra/asterisk/tests/privacidad.bats infra/asterisk/tests/humo-tuberias.bats && test -z "$(git diff --name-only aa4e1650 HEAD | grep -vxE "infra/asterisk/(templates/logger\.conf\.tpl|tests/(humo\.sh|humo-tuberias\.bats|privacidad\.bats))")" && test "$(git diff --numstat aa4e1650 HEAD -- infra/asterisk/templates/logger.conf.tpl | cut -f1,2)" = "$(printf "2\t0")" && test "$(git diff --numstat aa4e1650 HEAD -- infra/asterisk/tests/humo.sh | cut -f1,2)" = "$(printf "31\t4")" && test "$(git diff --numstat aa4e1650 HEAD -- infra/asterisk/tests/humo-tuberias.bats | cut -f1,2)" = "$(printf "66\t5")" && test "$(git show HEAD:infra/asterisk/tests/privacidad.bats | wc -l)" -eq 76 && ! git show HEAD:infra/asterisk/tests/humo.sh | grep -E "^(rx .dialplan show from-lab. \||rx .acl show acl-gtd. 2>/dev/null \||rx .dialplan show. \||docker logs .[$]CONTENEDOR. 2>&1 \|)"'
```

Salida esperada: `exit=0` (mismos `skip` admitidos que en la Tarea 1).

**Commit:** `git -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad commit --only -m "ci(asterisk): las comprobaciones negadas de la prueba de humo leen primero la salida de rx/docker y fallan si el productor cae o no trae su marca; nunca un ok sin haber leído" -- infra/asterisk/tests/humo.sh infra/asterisk/tests/humo-tuberias.bats`

## Tarea final — Escáneres, estado limpio y reporte

**Pasos**

1. Comprobar que no queda nada sin commitear fuera de `.superpowers/`.
2. Correr los dos escáneres.
3. Escribir `.superpowers/minimax/asterisk-queue-log-privacidad/reporte.md` (commits, salidas, desvíos). No se commitea.

**Verificación**

```bash
env -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-queue-log-privacidad final 'test -z "$(git status --porcelain -- . ":!.superpowers")"'
env -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-queue-log-privacidad final 'red-team-fuzzer .'
env -C /home/cesar/ai-worktrees/asterisk-queue-log-privacidad bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-queue-log-privacidad final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: `exit=0` en los tres. Si un escáner sale distinto de 0 (sea el hallazgo de los archivos de este
plan o heredado de r2-r6), el constructor escribe `bloqueo.md` con la salida literal y **para**; no corrige nada fuera
de los cuatro archivos ni repite el comando. El arquitecto decide: si es heredado y ajeno, lo deja documentado con una
nota `RETIRADO` (motivo y salida) antes de `revisar`; si cae en los archivos del plan, abre un `-r2`.

**Después del constructor (lo hace el arquitecto):** push de `ci/asterisk-queue-log-privacidad` y avance rápido (sin
force) del mismo commit a `ci/asterisk-endurecido-r2`, único disparador del workflow (c4). Luego
`verificar.sh asterisk-queue-log-privacidad final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/seguridad-graneros --sha <HEAD empujado>'`
con `GH_TOKEN` de `muni-graneros`, esperando su fin. Con `exit=0` registra del log del paso «Prueba de humo» las
líneas `ok   sin queue_log en /var/log/asterisk tras las llamadas`, las cuatro `ok` de n1-n4 y `HUMO OK`, y que el
listado `diagnóstico /var/log/asterisk` ya no tiene `queue_log`. Si sale distinto de 0: `bloqueo.md` y un `-r2`.
PR a `develop` sin merge (zona sensible; la rama es de CI).

## Fuera de alcance

- `humo-transcripcion.sh:138` (otra comprobación negada, solo con `TRANSCRIBIR_LAB=1`): otro slug.
- `queues.conf`, `modules.conf` (`noload app_queue.so`), el Dockerfile, el workflow y los demás tests.
- Borrar un `queue_log` ya existente en un laboratorio vivo: `/var/log/asterisk` no es volumen
  (`docker-compose.asterisk.yml:43-50`), se recrea con el contenedor; si un laboratorio viejo lo tiene, la c3 lo
  marcará en rojo, que es lo correcto.
- Correr la prueba de humo en local o en el laboratorio (prohibido cargar ese servidor, 2-dic).
- Fusionar: rama solo de CI; la PR a `develop` queda abierta.

PLAN_LISTO
