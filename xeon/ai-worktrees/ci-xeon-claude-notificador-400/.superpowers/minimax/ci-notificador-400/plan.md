# ci-notificador-400 — el notificador deja de reintentar para siempre lo que Telegram rechaza

Repo: `buguenocesar92/ci-xeon` (personal). Rama `bugfix/claude-notificador-400` desde `origin/main`.
Alcance: SOLO `notificador-telegram.sh`, un script nuevo `comprobar-unidades.sh` y sus dos tests.
No se toca despachador, runners, `config.sh`, `CI_REPOS`, instaladores ni nada municipal.

## Diagnóstico

- `notificador-telegram.sh:35-40`: `enviar()` llama `curl -fsS … parse_mode=HTML` y solo distingue éxito/fallo.
  Con `-f`, un HTTP 400 imprime `curl: (22) The requested URL returned error: 400` y devuelve ≠0.
- `notificador-telegram.sh:45-48`: una alerta de `$ESTADO/alertas/alerta.*` solo se borra si `enviar` tuvo éxito.
  Si Telegram la rechaza por contenido (400), queda en el directorio y se reintenta cada minuto para siempre.
- Evidencia en vivo (29-nov): `~/.local/state/ci-xeon/alertas/alerta.9PaUBu` del 23-nov 02:47, 425 caracteres,
  una línea, contenía el texto literal `<redacted>` (dentro de una URL copiada de un log). Telegram no conoce esa
  etiqueta HTML y responde 400. El journal de `ci-xeon-notificador.service` registró ese error en cada corrida
  (97 en 2 h). El archivo ya se apartó a mano a `alertas-rechazadas/`; falta que el script lo haga solo.
- `notificador-telegram.sh:137`: el mismo defecto existe para las corridas: si el texto de una corrida recibe
  400, nunca entra a `notificados` y se reintenta sin fin.
- `notificador-telegram.sh:37`: el token va en la URL por argv (visible en `ps`). `alertas-enviar.sh:144-155`
  del mismo repo ya lo resuelve pasando la URL por la configuración de curl en stdin (`-K -`).
- `notificador-telegram.sh` no respeta `CURL_BIN`, así que hoy no se puede probar sin red.
- Unidades en /tmp: `ci-xeon-podador.service` tenía `ExecStart=/usr/bin/python3 /tmp/ai-worktrees/…/podador.py`
  (instalado desde un worktree en /tmp con `instalar-podador.sh`, que escribe su propia ruta). El reinicio del
  28-nov borró /tmp y la unidad falló cada hora sin aviso. No existe ninguna comprobación que lo detecte.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa en una función de 5 líneas y un script de comprobación de 30; no hay tres casos ni acoplamiento que justifiquen una abstracción.

## Tarea 1

Archivos: `notificador-telegram.sh` (modificar), `tests/test-notificador-400.bats` (crear, contenido exacto abajo).

Contrato de `enviar <texto-html>` (reemplaza la función actual):

- Binario: `CURL="${CURL_BIN:-curl}"` (definido junto a `CRED`/`ESTADO`).
- `TELEGRAM_SECO=1`: igual que hoy (imprime `---- (seco) ----` y el texto, devuelve 0, no llama a curl).
- Texto vacío o solo espacios/saltos: no llama a curl y devuelve 2.
- El texto se recorta a 4000 caracteres antes de mandarlo (el límite de Telegram es 4096).
- La URL (con el token) y el `chat_id` van a curl por configuración en stdin (`-K -`), nunca por argv, igual que
  `alertas-enviar.sh`. Por argv solo viajan `--data-urlencode "text=…"`, `parse_mode=HTML` y
  `disable_web_page_preview=true`. Forma de la llamada (sin `-f`, para leer el código):
  `printf 'url = "https://api.telegram.org/bot%s/sendMessage"\ndata-urlencode = "chat_id=%s"\n' "$TELEGRAM_BOT_TOKEN" "$TELEGRAM_CHAT_ID" | "$CURL" -sS -m 20 -o /dev/null -w '%{http_code}' -K - --data-urlencode "text=$texto" --data-urlencode "parse_mode=HTML" --data-urlencode "disable_web_page_preview=true"`
- Primer intento con `parse_mode=HTML`. Código `200` → devuelve 0.
- Código `400` → segundo intento SIN `parse_mode`, con el texto en plano: se quitan las etiquetas
  (`sed -E 's/<[^>]*>//g'`) y se deshacen `&lt;` `&gt;` `&amp;` (en ese orden, `&amp;` al final). `200` → devuelve 0
  y deja en el log `enviado como texto plano (Telegram rechazó el HTML)`. `400` otra vez → devuelve 2.
- Cualquier otro código, o curl con salida ≠0 (sin red, tiempo agotado) → devuelve 1 (transitorio). No se
  imprime nunca el token ni el cuerpo del mensaje en el log.

Llamadores:

- Alertas (`for f in "$ESTADO"/alertas/alerta.*`): rc 0 → log y `rm -f` como hoy. rc 2 → `mkdir -p "$ESTADO/alertas-rechazadas"`,
  `mv -f` del archivo allí y log `alerta rechazada por Telegram (400), apartada: <nombre de archivo>` (solo el
  nombre, nunca el contenido). rc 1 → no se toca (se reintenta en la próxima pasada).
- Corridas (línea ~137): rc 0 como hoy. rc 2 → `echo "$clave" >> "$VISTOS"` y log
  `rechazado por Telegram (400), no se reintenta: $r $id`. rc 1 → como hoy (`se reintenta en la próxima vuelta`).
- Los demás llamadores (`mantenimiento`, `lista para mergear`, `resumen de release`) no cambian su lógica: siguen
  usando `if enviar …` / `enviar … &&`.
- El script sigue con `set -uo pipefail` (sin `-e`) y termina con `exit 0`.

Test (crear `tests/test-notificador-400.bats` con exactamente este contenido; no modificarlo):

```bash
#!/usr/bin/env bats
# notificador-telegram.sh: un mensaje que Telegram rechaza con HTTP 400 no puede reintentarse
# para siempre. Incidente 23→29-nov-2026: una alerta del despachador traía un «<redacted>»
# literal, Telegram respondía 400 (etiqueta HTML desconocida) y el notificador la reenviaba
# cada minuto durante seis días, dejando «curl: (22) ... error: 400» en cada corrida.
#   bats tests/test-notificador-400.bats
bats_require_minimum_version 1.5.0

TOKEN_PRUEBA="123456789:AAfalsoTOKENdePRUEBAxxxxxxxxxxxxxxxxxxxx"
CHAT_PRUEBA="-1001234567890"

setup() {
  REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  SCRIPT="$REPO/notificador-telegram.sh"
  export HOME="$BATS_TEST_TMPDIR/home"
  export XDG_STATE_HOME="$HOME/.local/state"
  export NOTIF_ESTADO="$BATS_TEST_TMPDIR/estado"
  export TELEGRAM_ENV="$BATS_TEST_TMPDIR/cred/telegram.env"
  export MANT_RESULTADO="$BATS_TEST_TMPDIR/no-existe"
  export CI_DUENO=dueno-prueba CI_REPOS=repo-prueba
  export STUB_ARGV="$BATS_TEST_TMPDIR/curl.argv"
  export STUB_STDIN="$BATS_TEST_TMPDIR/curl.stdin"
  export CURL_BIN="$BATS_TEST_TMPDIR/bin/curl"
  unset TELEGRAM_SECO TELEGRAM_BOT_TOKEN TELEGRAM_CHAT_ID STUB_HTTP STUB_HTTP_HTML STUB_CURL_RC STUB_GH_RUNS
  mkdir -p "$HOME" "$BATS_TEST_TMPDIR/bin" "$BATS_TEST_TMPDIR/cred" "$NOTIF_ESTADO/alertas"
  : > "$STUB_ARGV"; : > "$STUB_STDIN"
  # curl de mentira: una línea de argv por llamada, stdin aparte y el código HTTP por stdout
  # (el script lo pide con -w '%{http_code}'). STUB_HTTP_HTML manda solo cuando la llamada
  # lleva parse_mode=HTML; STUB_HTTP en las demás.
  cat > "$CURL_BIN" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" | tr '\n' ' ' >> "$STUB_ARGV"; printf '\n' >> "$STUB_ARGV"
cat >> "$STUB_STDIN"
codigo="${STUB_HTTP:-200}"
case " $* " in *"parse_mode=HTML"*) codigo="${STUB_HTTP_HTML:-$codigo}" ;; esac
printf '%s' "$codigo"
exit "${STUB_CURL_RC:-0}"
EOF
  # gh de mentira: sin STUB_GH_RUNS no hay token (el script termina tras las alertas); con
  # STUB_GH_RUNS=1 devuelve una corrida fallida en main cuyo título lleva < y >.
  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'EOF'
#!/usr/bin/env bash
if [[ "$1 $2" == "auth token" ]]; then
  [[ "${STUB_GH_RUNS:-0}" == 1 ]] || exit 1
  echo gho_falso; exit 0
fi
[[ "$1" == api ]] || exit 0
case "$2" in
  */actions/runs\?*)
    [[ "$2" == repos/dueno-prueba/repo-prueba/* ]] || exit 0
    printf '111\t1\tfailure\tpush\tmain\tCI\thttps://example.invalid/r/111\t2026-11-29T10:05:00Z\t2026-11-29T10:00:00Z\t-\tarregla <cosa>\n' ;;
  */jobs\?*) echo '{"jobs":[]}' ;;
esac
exit 0
EOF
  chmod +x "$BATS_TEST_TMPDIR/bin/"*
  export PATH="$BATS_TEST_TMPDIR/bin:$PATH"
  printf 'TELEGRAM_BOT_TOKEN=%s\nTELEGRAM_CHAT_ID=%s\n' "$TOKEN_PRUEBA" "$CHAT_PRUEBA" > "$TELEGRAM_ENV"
  chmod 600 "$TELEGRAM_ENV"
}

envios() { wc -l < "$STUB_ARGV"; }
alerta_mala() { printf '%s\n' '🧊 <b>VM colgada</b> ver https://accounts.example.invalid/<redacted> ahora' > "$NOTIF_ESTADO/alertas/alerta.mala01"; }
alerta_buena() { printf '%s\n' '🧊 <b>VM colgada en el Xeon</b> (slot 6)' > "$NOTIF_ESTADO/alertas/alerta.buena1"; }
preparar_corridas() {
  export STUB_GH_RUNS=1
  : > "$NOTIF_ESTADO/notificados"
  echo '2000-01-01T00:00:00Z' > "$NOTIF_ESTADO/notificador-desde"
}

@test "una alerta bien formada se manda una vez, se borra y el token no pasa por argv" {
  alerta_buena
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(envios)" -eq 1 ]
  [ ! -e "$NOTIF_ESTADO/alertas/alerta.buena1" ]
  grep -qF 'parse_mode=HTML' "$STUB_ARGV"
  run ! grep -qF "$TOKEN_PRUEBA" "$STUB_ARGV"
  grep -qF "bot${TOKEN_PRUEBA}/sendMessage" "$STUB_STDIN"
  [[ "$output" != *"$TOKEN_PRUEBA"* ]]
}

@test "400 con HTML: se reintenta como texto plano sin etiquetas, y si pasa la alerta se borra" {
  alerta_mala
  STUB_HTTP_HTML=400 STUB_HTTP=200 run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(envios)" -eq 2 ]
  sed -n 1p "$STUB_ARGV" | grep -qF 'parse_mode=HTML'
  run ! bash -c 'sed -n 2p "$STUB_ARGV" | grep -qF "parse_mode"'
  # El segundo intento va sin etiquetas: ni <b> ni el <redacted> que rompía el HTML.
  run ! bash -c 'sed -n 2p "$STUB_ARGV" | grep -qE "<b>|</b>|<redacted>"'
  sed -n 2p "$STUB_ARGV" | grep -qF 'VM colgada'
  [ ! -e "$NOTIF_ESTADO/alertas/alerta.mala01" ]
  [ ! -e "$NOTIF_ESTADO/alertas-rechazadas/alerta.mala01" ]
}

@test "400 también en texto plano: la alerta se aparta a alertas-rechazadas y no se reintenta" {
  alerta_mala
  STUB_HTTP=400 run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(envios)" -eq 2 ]
  [ ! -e "$NOTIF_ESTADO/alertas/alerta.mala01" ]
  [ -f "$NOTIF_ESTADO/alertas-rechazadas/alerta.mala01" ]
  [[ "$output" == *"alerta.mala01"* ]]
  # El log nombra el archivo, no copia su contenido.
  [[ "$output" != *"accounts.example.invalid"* ]]
  # Segunda pasada: ya no hay nada que mandar (era el bucle de cada minuto).
  : > "$STUB_ARGV"
  STUB_HTTP=400 run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ "$(envios)" -eq 0 ]
}

@test "fallo transitorio (500): la alerta queda en su sitio para la próxima pasada" {
  alerta_buena
  STUB_HTTP=500 run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(envios)" -eq 1 ]
  [ -f "$NOTIF_ESTADO/alertas/alerta.buena1" ]
  [ ! -e "$NOTIF_ESTADO/alertas-rechazadas" ] || [ -z "$(ls -A "$NOTIF_ESTADO/alertas-rechazadas")" ]
}

@test "curl sin respuesta (rc 28): tampoco se aparta, se reintenta" {
  alerta_buena
  STUB_HTTP=000 STUB_CURL_RC=28 run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ -f "$NOTIF_ESTADO/alertas/alerta.buena1" ]
}

@test "una alerta vacía no llama a curl y se aparta" {
  : > "$NOTIF_ESTADO/alertas/alerta.vacia1"
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(envios)" -eq 0 ]
  [ -f "$NOTIF_ESTADO/alertas-rechazadas/alerta.vacia1" ]
}

@test "una alerta de más de 4096 caracteres se recorta antes de mandarla" {
  { printf '<b>larga</b> '; head -c 6000 /dev/zero | tr '\0' 'x'; echo; } > "$NOTIF_ESTADO/alertas/alerta.larga1"
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(envios)" -eq 1 ]
  [ "$(wc -c < "$STUB_ARGV")" -lt 4600 ]
  [ ! -e "$NOTIF_ESTADO/alertas/alerta.larga1" ]
}

@test "corrida rechazada con 400 en ambos intentos: queda como vista y no se repite" {
  preparar_corridas
  STUB_HTTP=400 run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(envios)" -eq 2 ]
  grep -qx '111 1' "$NOTIF_ESTADO/notificados"
  [[ "$output" == *"rechaz"* ]]
  : > "$STUB_ARGV"
  STUB_HTTP=400 run "$SCRIPT"
  [ "$(envios)" -eq 0 ]
}

@test "corrida con fallo transitorio (500): no queda como vista y se reintenta" {
  preparar_corridas
  STUB_HTTP=500 run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(envios)" -eq 1 ]
  run ! grep -qx '111 1' "$NOTIF_ESTADO/notificados"
  : > "$STUB_ARGV"
  STUB_HTTP=200 run "$SCRIPT"
  [ "$(envios)" -eq 1 ]
  grep -qx '111 1' "$NOTIF_ESTADO/notificados"
}

@test "TELEGRAM_SECO=1 sigue sin llamar a curl" {
  alerta_buena
  TELEGRAM_SECO=1 run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(envios)" -eq 0 ]
  [[ "$output" == *"(seco)"* ]]
}
```

Verificación (rojo antes del código, verde después):

```
bash $S/verificar.sh ci-notificador-400 1 --rojo 'bats tests/test-notificador-400.bats'   # antes de tocar el script
bash $S/verificar.sh ci-notificador-400 1 'bats tests/test-notificador-400.bats && shellcheck -x notificador-telegram.sh'
```

Salida esperada: `1..10` con 10 `ok`; shellcheck sin hallazgos nuevos (los `disable` existentes se conservan).

Criterios de aceptación: los 10 tests pasan; `TELEGRAM_SECO=1` se comporta igual que antes; el token no aparece
en argv ni en la salida; ningún otro archivo del repo cambia en esta tarea.

## Tarea 2

Archivos: `comprobar-unidades.sh` (crear, ejecutable 0755), `tests/test-comprobar-unidades.bats` (crear, contenido exacto abajo).

Contrato de `comprobar-unidades.sh [directorio]`:

- Cabecera con qué hace y por qué (incidente del podador, 28-nov-2026). `set -euo pipefail`.
- Directorio a revisar: primer argumento, o `UNIDADES_DIR`, o `${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user`.
  Si no existe o no es directorio: mensaje a stderr y `exit 2`.
- Revisa solo los archivos `*.service` de ese directorio (no recursivo; un enlace simbólico a un archivo cuenta).
- En cada uno mira únicamente las líneas cuya clave sea `ExecStart`, `ExecStartPre`, `ExecStartPost`, `ExecStop`,
  `ExecStopPost`, `ExecReload`, `ExecCondition`, `WorkingDirectory` o `EnvironmentFile` (las líneas que empiezan
  con `#` o `;` se ignoran). Hay hallazgo si el valor contiene una ruta bajo `/tmp/` o `/var/tmp/` como ruta
  absoluta: ERE `(^|[^[:alnum:]_./-])-?(/var)?/tmp/` aplicado al valor (lo que sigue al primer `=`), de modo que
  `/home/cesar/tmp/x`, `/home/x/tmp/y` y `/opt/tmpfiles/x` NO son hallazgo y `-/tmp/x.env` SÍ.
- Por cada hallazgo imprime `<nombre-de-unidad>: <línea>` en stdout. Con hallazgos: línea final a stderr
  `comprobar-unidades: N línea(s) apuntan a /tmp: un reinicio las rompe` y `exit 1`. Sin hallazgos: `exit 0`.
- Solo lee; no modifica ni recarga nada, no llama a `systemctl`.

Test (crear `tests/test-comprobar-unidades.bats` con exactamente este contenido; no modificarlo):

```bash
#!/usr/bin/env bats
# comprobar-unidades.sh: ninguna unidad systemd --user instalada puede ejecutar algo que vive
# en /tmp o /var/tmp. Incidente 28-nov-2026: ci-xeon-podador.service apuntaba a
# /tmp/ai-worktrees/…/podador.py, el reinicio borró /tmp y la unidad falló cada hora en silencio.
#   bats tests/test-comprobar-unidades.bats
#   COMPROBAR_UNIDADES_VIVO=1 bats tests/test-comprobar-unidades.bats   (además, las instaladas)
bats_require_minimum_version 1.5.0

setup() {
  REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  SCRIPT="$REPO/comprobar-unidades.sh"
  U="$BATS_TEST_TMPDIR/unidades"; mkdir -p "$U"
  unset UNIDADES_DIR
}

unidad() { # nombre, líneas de [Service]
  local n="$1"; shift
  { echo '[Unit]'; echo "Description=prueba $n"; echo '[Service]'; printf '%s\n' "$@"; } > "$U/$n"
}

@test "la unidad del incidente (ExecStart con script en /tmp) sale 1 y la nombra" {
  unidad podador.service 'Type=oneshot' 'ExecStart=/usr/bin/python3 /tmp/ai-worktrees/ci-xeon-antigravity-podador-1793958900/podador.py'
  unidad sana.service 'ExecStart=/home/cesar/Dev/scripts/ci-xeon/notificador-telegram.sh'
  run "$SCRIPT" "$U"
  [ "$status" -eq 1 ]
  [[ "$output" == *"podador.service"* ]]
  [[ "$output" == *"/tmp/ai-worktrees/"* ]]
  [[ "$output" != *"sana.service"* ]]
}

@test "unidades con rutas estables salen 0" {
  unidad sana.service 'ExecStart=/home/cesar/Dev/scripts/ci-xeon/notificador-telegram.sh'
  unidad otra.service 'ExecStart=/usr/bin/python3 /home/cesar/.local/share/ci-xeon/podador/podador.py'
  run "$SCRIPT" "$U"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "también /var/tmp, el prefijo «-» y las demás claves que ejecutan o cargan archivos" {
  unidad a.service 'ExecStart=-/var/tmp/x/correr.sh'
  unidad b.service 'ExecStart=/usr/bin/true' 'ExecStartPre=/tmp/prep.sh'
  unidad c.service 'ExecStart=/usr/bin/true' 'WorkingDirectory=/tmp/ai-worktrees/algo'
  unidad d.service 'ExecStart=/usr/bin/true' 'EnvironmentFile=-/tmp/x.env'
  unidad e.service 'ExecStart=/usr/bin/true' 'ExecStop=/bin/sh -c "exec /tmp/parar.sh"'
  run "$SCRIPT" "$U"
  [ "$status" -eq 1 ]
  for n in a b c d e; do [[ "$output" == *"$n.service"* ]] || { echo "falta $n: $output"; return 1; }; done
}

@test "no hay falsos positivos: comentarios, Environment=TMPDIR, PrivateTmp y rutas que solo se parecen" {
  unidad f.service '# antes vivía en /tmp/ai-worktrees/x' 'Environment=TMPDIR=/tmp' 'PrivateTmp=yes' \
    'ExecStart=/home/cesar/tmp/correr.sh --salida /home/cesar/x/tmp/y' 'ExecStartPre=/opt/tmpfiles/x.sh'
  run "$SCRIPT" "$U"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "los .timer y otros archivos no se revisan; un enlace simbólico a una unidad sí" {
  unidad real.service 'ExecStart=/tmp/x.sh'
  mv "$U/real.service" "$BATS_TEST_TMPDIR/real.service"
  ln -s "$BATS_TEST_TMPDIR/real.service" "$U/enlazada.service"
  printf '[Timer]\nOnCalendar=hourly\n# /tmp/x\n' > "$U/x.timer"
  printf 'ExecStart=/tmp/x.sh\n' > "$U/notas.txt"
  run "$SCRIPT" "$U"
  [ "$status" -eq 1 ]
  [[ "$output" == *"enlazada.service"* ]]
  [[ "$output" != *"notas.txt"* ]]
}

@test "UNIDADES_DIR hace lo mismo que el argumento; un directorio inexistente sale 2" {
  unidad sana.service 'ExecStart=/usr/bin/true'
  UNIDADES_DIR="$U" run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run "$SCRIPT" "$BATS_TEST_TMPDIR/no-existe"
  [ "$status" -eq 2 ]
}

@test "en vivo: ninguna unidad instalada del usuario apunta a /tmp" {
  [[ "${COMPROBAR_UNIDADES_VIVO:-0}" == 1 ]] || skip "solo con COMPROBAR_UNIDADES_VIVO=1"
  run "$SCRIPT" "${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}
```

Verificación:

```
bash $S/verificar.sh ci-notificador-400 2 --rojo 'bats tests/test-comprobar-unidades.bats'   # antes de crear el script
bash $S/verificar.sh ci-notificador-400 2 'bats tests/test-comprobar-unidades.bats && shellcheck -x comprobar-unidades.sh'
```

Salida esperada: `1..7`, 6 `ok` y 1 `ok … # skip`; shellcheck limpio.

Verificación final (tarea `final`):

```
bash $S/verificar.sh ci-notificador-400 final 'bats tests/test-notificador-400.bats tests/test-comprobar-unidades.bats tests/test-alertas-enviar.bats'
bash $S/verificar.sh ci-notificador-400 final 'shellcheck -x notificador-telegram.sh comprobar-unidades.sh'
bash $S/verificar.sh ci-notificador-400 final 'red-team-fuzzer .'
bash $S/verificar.sh ci-notificador-400 final 'universal-pattern-detector --with-semgrep .'
```

Commits: uno por tarea, `git commit --only -- <rutas>`, mensaje Conventional Commits en español con el porqué
(`fix(notificador): …`, `feat(ci): …`), sin atribución a IA ni Co-Authored-By. Sin push.

## Fuera de alcance

- `despachador.sh` y `alerta-dejar.sh` (el origen del `<redacted>` sin escapar en el texto de la alerta): se reporta, no se toca.
- `alertas-enviar.sh`, `config.sh`, `CI_REPOS`, instaladores, unidades systemd instaladas, `podador.py`.
- Cualquier `systemctl`, reinicio de servicios o cambio en `~/.config`, `~/.local/state` reales.
- Push, PR y merge (los hace el arquitecto).

PLAN_LISTO
