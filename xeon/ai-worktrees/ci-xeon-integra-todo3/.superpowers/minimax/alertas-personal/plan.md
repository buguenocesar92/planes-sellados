## Diagnóstico

Objetivo: que las alertas de la instancia **personal** del CI del Xeon lleguen a César por un canal de Telegram de Hefesto/personal, sin usar nunca el canal municipal y sin cambiar nada del comportamiento de la instancia municipal.

**Cómo salen hoy las alertas municipales**
- `despachador.sh:114-118` (`alerta()`): deja un archivo atómico `alerta.XXXXXX` (HTML de una línea) en `$ESTADO/alertas/`. Lo llaman `despachador.sh:324` (cola congelada por cuota de la API), `:666` (VM colgada), `:839` (runner perdido) y `:843` (VM viva tras terminar). `tren.sh:86-91` hace lo mismo.
- `notificador-telegram.sh:25-26` fija `CRED="${TELEGRAM_ENV:-$HOME/.config/ci-xeon/telegram.env}"` y `ESTADO="${NOTIF_ESTADO:-$HOME/.local/state/ci-xeon}"`: solo mira el estado municipal. En `:32` hace `source` de la credencial y en `:37` pone el token en la URL que va por **argv** de curl. En `:45-48` manda y borra cada `alerta.*`.
- Esa credencial (`~/.config/ci-xeon/telegram.env`, 0600, `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID`) es la del bot del CI municipal: la usan `notificador-telegram.sh`, `bot-telegram.py:1269` e `instalar-bot.sh:11`. Es el canal municipal.
- `avisar-telegram` (`~/.local/bin/avisar-telegram`, fuera del repo) usa **esa misma** credencial por defecto (`TELEGRAM_ENV` o `~/.config/ci-xeon/telegram.env`) y también pasa el token por argv.

**Qué pasa hoy con la instancia personal**
- `instalar-personal.sh:80-92` escribe `~/.config/ci-xeon/personal.env` con `CI_ESTADO=~/.local/state/ci-xeon-personal`; el despachador personal deja sus alertas en `~/.local/state/ci-xeon-personal/alertas/` y nadie las manda (`docs/cuenta-personal.md:23-24` y `:91-92` lo documentan como límite).
- `cuota-github.sh:114` (`avisar()`) llama a `${CUOTA_AVISAR:-avisar-telegram}`. La instancia personal no fija `CUOTA_AVISAR`, así que sus avisos (`:409`, `:419`, `:439`, `:467`) irían a `avisar-telegram`, es decir **al canal municipal**. Bajo systemd hoy fallan en silencio porque `~/.local/bin` no está en el `PATH` de las unidades de usuario, pero corrido a mano desde una terminal sí mezclaría entidades. Hay que cerrarlo.
- El despachador no avisa de un fallo de lanzamiento: `despachador.sh:595` (falla el JIT) y `:604` (falla `lanzar-vm`) solo escriben en el log.
- El despachador no avisa de la pausa: `despachador.sh:867` duerme en silencio si existe `$ESTADO/pausa` o `$ESTADO/pausa-nic`.

**Decisión**
- Un enviador nuevo y propio de la instancia, `alertas-enviar.sh`, que solo lee `CI_ESTADO` (obligatorio, sin valor por defecto) y una credencial indicada por ruta en `CI_ALERTAS_CRED` (archivo 0600 leído como datos). Sin canal configurado queda en silencio con un aviso en el log. Rechaza la credencial municipal aunque se la apunten.
- Los avisos del vigilante de cuota personal pasan por `alerta-dejar.sh` (vía `CUOTA_AVISAR`, sin tocar `cuota-github.sh`): quedan como archivo en las alertas de la instancia y los manda el mismo enviador, con reintento.
- La pausa la detecta el enviador (no el despachador). El fallo de lanzamiento lo avisa el despachador **solo** con `CI_ALERTAR_LANZAMIENTO=1`, que solo fija la instancia personal.
- `notificador-telegram.sh`, `bot-telegram.py`, `cuota-github.sh`, `tren.sh`, `config.sh` y `instalar-notificador.sh` no se tocan.

Línea base medida antes de sellar: `bats tests/` en `origin/main` (ee97000) y `shellcheck -x instalar-personal.sh cuota-github.sh despachador.sh` sale 0.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos scripts pequeños de una pasada y una función con guarda en el despachador; hay un solo canal y una sola instancia que lo usa, sin los tres casos concretos que justificarían una abstracción.

## Tarea 1: Enviador de alertas de la instancia (`alertas-enviar.sh`)

**Archivos:** crear `alertas-enviar.sh` (ejecutable) y `tests/test-alertas-enviar.bats`.

**Contrato de `alertas-enviar.sh`** (una pasada, sin argumentos; con cualquier argumento sale 2):
- Cabecera con qué hace, variables y códigos de salida. `set -uo pipefail`, `export LC_ALL=C`, `umask 077`. **No** hace `source` de `config.sh` ni de ningún archivo.
- Variables:
  - `CI_ESTADO`: obligatoria y ruta absoluta. Vacía o relativa → `alertas-enviar: falta CI_ESTADO` en stderr y salida 2. Nunca se usa `~/.local/state/ci-xeon` por defecto.
  - Etiqueta: `${CI_ALERTAS_ETIQUETA:-${CUOTA_ETIQUETA:-${CI_DUENO:-}}}`; debe cumplir `^[A-Za-z0-9_-]{1,40}$`, si no, salida 2.
  - `CI_ALERTAS_CRED`: ruta absoluta del archivo de credencial.
  - `CI_ALERTAS_CRED_PROHIBIDAS`: rutas separadas por espacios que nunca se aceptan; por defecto `$HOME/.config/ci-xeon/telegram.env`. Con `:-`: vacía no desactiva la protección.
  - `CURL_BIN` (por defecto `curl`), `ALERTAS_SECO=1` (imprime en stdout lo que mandaría, no llama a curl y no borra ni marca nada).
- Logs a stderr con el formato `fecha hora alertas-enviar: texto`.
- **Canal no configurado** → una línea de log que contiene literalmente `canal no configurado` seguida del motivo y de cuántas alertas quedan sin enviar y en qué directorio; salida 0; curl no se llama; no se borra ni se renombra nada. Motivos, en este orden:
  1. `CI_ALERTAS_CRED` vacía o no absoluta (motivo con `CI_ALERTAS_CRED`).
  2. La ruta resuelta con `realpath -m` coincide con una de las prohibidas (también resueltas con `realpath -m`): el motivo contiene `municipal`.
  3. No existe o no es un archivo regular legible (motivo con `no existe`).
  4. No es del usuario que corre el script o tiene algún bit de grupo/otros: `(( (8#$(stat -c %a "$f") & 8#077) == 0 ))`; el motivo contiene `permisos`.
  5. Contenido inválido: el motivo contiene `inválida` y **nunca** el valor.
- Lectura de la credencial **como datos** (`while IFS='=' read -r clave dato`), nunca con `source`: solo las claves `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID`; se ignoran líneas vacías, comentarios y otras claves; se quita un par de comillas simples o dobles que envuelva el valor. Validación anclada: token `^[0-9]{6,12}:[A-Za-z0-9_-]{30,64}$`, chat `^-?[0-9]{1,20}$`.
- Envío de un texto (función `enviar`):
  - El texto final es `[<etiqueta>] <texto>` y se escribe en un temporal propio (`mktemp -d "${TMPDIR:-/tmp}/alertas-enviar.XXXXXX"` con `trap … EXIT`).
  - El token y el chat **no van por argv ni por entorno**: van por stdin en un archivo de configuración de curl:
    `printf 'url = "https://api.telegram.org/bot%s/sendMessage"\ndata-urlencode = "chat_id=%s"\n' "$token" "$chat" | "$CURL" -fsS -m 20 -o /dev/null -K - --data-urlencode "text@$archivo_texto" --data-urlencode parse_mode=HTML --data-urlencode disable_web_page_preview=true`
  - La salida de error de curl se descarta (`2>/dev/null`): el log solo dice el código de salida de curl.
- Pasada:
  1. Alertas: cada `"$CI_ESTADO"/alertas/alerta.*` que sea archivo regular (los temporales `.alerta.*` no entran). Si `enviar` sale bien: log `alerta enviada: <nombre de archivo>` y se borra. Si falla: log con el nombre y el código; si el archivo tiene más de 86400 s (`stat -c %Y`) se renombra a `descartada.<sufijo>` en el mismo directorio y se registra; si no, se deja para la próxima pasada. La salida final es 1 si algún envío falló.
  2. Pausa: `en_pausa` si existe `"$CI_ESTADO/pausa"` o `"$CI_ESTADO/pausa-nic"`. Marcador `"$CI_ESTADO/alertas-pausa-avisada"`.
     - En pausa y sin marcador: envía `⏸️ <b>Despachador del CI en pausa</b> (<nombres de los archivos de pausa presentes>): no se arrancan VMs hasta que se quite.` y, solo si salió bien, crea el marcador.
     - Sin pausa y con marcador: envía `▶️ <b>Despachador del CI reanudado</b>: la pausa se quitó.` y, solo si salió bien, borra el marcador.
- Los mensajes llevan solo estado y nombres. El script nunca imprime el token, el chat ni el contenido de la credencial.

**Test completo, escrito primero:** `tests/test-alertas-enviar.bats`

```bash
#!/usr/bin/env bats
# alertas-enviar.sh: manda las alertas de UNA instancia (CI_ESTADO) por el canal de Telegram
# de esa instancia (CI_ALERTAS_CRED, archivo 0600). Sin canal queda en silencio con aviso en
# el log; nunca usa el canal municipal; el token no pasa por argv ni sale en la salida.
#   bats tests/test-alertas-enviar.bats
bats_require_minimum_version 1.5.0

TOKEN_PRUEBA="123456789:AAfalsoTOKENdePRUEBAxxxxxxxxxxxxxxxxxxxx"
TOKEN_MUNI="987654321:BBtokenMUNICIPALdePRUEBAyyyyyyyyyyyyyyy"
CHAT_PRUEBA="-1001234567890"

setup() {
  REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  SCRIPT="$REPO/alertas-enviar.sh"
  export HOME="$BATS_TEST_TMPDIR/home"
  export XDG_STATE_HOME="$HOME/.local/state"
  export CI_ESTADO="$BATS_TEST_TMPDIR/personal"
  export CI_ALERTAS_CRED="$BATS_TEST_TMPDIR/cred/telegram-personal.env"
  export CI_ALERTAS_ETIQUETA=personal
  export STUB_ARGV="$BATS_TEST_TMPDIR/curl.argv"
  export STUB_STDIN="$BATS_TEST_TMPDIR/curl.stdin"
  export STUB_TEXTO="$BATS_TEST_TMPDIR/curl.texto"
  export CURL_BIN="$BATS_TEST_TMPDIR/bin/curl"
  unset STUB_CURL_RC ALERTAS_SECO CI_ALERTAS_CRED_PROHIBIDAS CUOTA_ETIQUETA CI_DUENO TELEGRAM_ENV TELEGRAM_BOT_TOKEN TELEGRAM_CHAT_ID
  MUNI_CRED="$HOME/.config/ci-xeon/telegram.env"
  MUNI_ALERTAS="$XDG_STATE_HOME/ci-xeon/alertas"
  mkdir -p "$BATS_TEST_TMPDIR/bin" "$BATS_TEST_TMPDIR/cred" "$CI_ESTADO/alertas" "$HOME/.config/ci-xeon" "$MUNI_ALERTAS"
  : > "$STUB_ARGV"; : > "$STUB_STDIN"; : > "$STUB_TEXTO"
  cat > "$CURL_BIN" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$STUB_ARGV"
cat >> "$STUB_STDIN"
for a in "$@"; do
  case "$a" in text@*) cat "${a#text@}" >> "$STUB_TEXTO" ;; esac
done
exit "${STUB_CURL_RC:-0}"
EOF
  chmod +x "$CURL_BIN"
  printf 'TELEGRAM_BOT_TOKEN=%s\nTELEGRAM_CHAT_ID=%s\n' "$TOKEN_PRUEBA" "$CHAT_PRUEBA" > "$CI_ALERTAS_CRED"
  chmod 600 "$CI_ALERTAS_CRED"
  # La credencial y una alerta municipales existen siempre: ningún test debe tocarlas.
  printf 'TELEGRAM_BOT_TOKEN=%s\nTELEGRAM_CHAT_ID=42\n' "$TOKEN_MUNI" > "$MUNI_CRED"
  chmod 600 "$MUNI_CRED"
  echo "alerta municipal" > "$MUNI_ALERTAS/alerta.muni01"
  echo '🧊 <b>VM colgada en el Xeon</b> (slot 6, hefesto-portal)' > "$CI_ESTADO/alertas/alerta.abc123"
}

envios() { wc -l < "$STUB_ARGV"; }
sin_secretos() {
  run ! grep -qF "$TOKEN_PRUEBA" "$STUB_ARGV"
  run ! grep -qF "$TOKEN_MUNI" "$STUB_ARGV"
  run ! grep -qF "$TOKEN_MUNI" "$STUB_STDIN"
  [[ "$1" != *"$TOKEN_PRUEBA"* ]]
  [[ "$1" != *"$TOKEN_MUNI"* ]]
}
municipal_intacto() {
  [ "$(cat "$MUNI_ALERTAS/alerta.muni01")" = "alerta municipal" ]
  [ "$(ls -A "$MUNI_ALERTAS")" = "alerta.muni01" ]
}

@test "manda la alerta con la etiqueta de la instancia, la borra y el token va por stdin, no por argv" {
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(envios)" -eq 1 ]
  [ ! -e "$CI_ESTADO/alertas/alerta.abc123" ]
  grep -qF '[personal] ' "$STUB_TEXTO"
  grep -qF 'hefesto-portal' "$STUB_TEXTO"
  grep -qF "https://api.telegram.org/bot${TOKEN_PRUEBA}/sendMessage" "$STUB_STDIN"
  grep -qF "chat_id=${CHAT_PRUEBA}" "$STUB_STDIN"
  grep -qF 'parse_mode=HTML' "$STUB_ARGV"
  sin_secretos "$output"
  municipal_intacto
}

@test "sin CI_ALERTAS_CRED queda en silencio con aviso en el log y no usa el canal municipal" {
  unset CI_ALERTAS_CRED
  export TELEGRAM_BOT_TOKEN="$TOKEN_MUNI" TELEGRAM_CHAT_ID=42 TELEGRAM_ENV="$MUNI_CRED"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$output" == *"canal no configurado"* ]]
  [ "$(envios)" -eq 0 ]
  [ -f "$CI_ESTADO/alertas/alerta.abc123" ]
  sin_secretos "$output"
  municipal_intacto
}

@test "si el archivo de credencial no existe queda en silencio con aviso" {
  rm -f "$CI_ALERTAS_CRED"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$output" == *"canal no configurado"* ]]
  [[ "$output" == *"no existe"* ]]
  [ "$(envios)" -eq 0 ]
  [ -f "$CI_ESTADO/alertas/alerta.abc123" ]
}

@test "una credencial legible por otros (0644) se rechaza: silencio y aviso de permisos" {
  chmod 644 "$CI_ALERTAS_CRED"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$output" == *"canal no configurado"* ]]
  [[ "$output" == *"permisos"* ]]
  [ "$(envios)" -eq 0 ]
  sin_secretos "$output"
}

@test "apuntar a la credencial municipal se rechaza aunque sea valida" {
  export CI_ALERTAS_CRED="$MUNI_CRED"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$output" == *"canal no configurado"* ]]
  [[ "$output" == *"municipal"* ]]
  [ "$(envios)" -eq 0 ]
  [ -f "$CI_ESTADO/alertas/alerta.abc123" ]
}

@test "un enlace simbolico a la credencial municipal tambien se rechaza" {
  ln -s "$MUNI_CRED" "$BATS_TEST_TMPDIR/cred/enlace.env"
  export CI_ALERTAS_CRED="$BATS_TEST_TMPDIR/cred/enlace.env"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$output" == *"municipal"* ]]
  [ "$(envios)" -eq 0 ]
}

@test "CI_ALERTAS_CRED_PROHIBIDAS vacia no desactiva la proteccion municipal" {
  export CI_ALERTAS_CRED_PROHIBIDAS="" CI_ALERTAS_CRED="$MUNI_CRED"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$output" == *"municipal"* ]]
  [ "$(envios)" -eq 0 ]
}

@test "un token con forma invalida no llega a curl ni se imprime" {
  printf 'TELEGRAM_BOT_TOKEN=123456789:malo"\\nurl = "http://evil\nTELEGRAM_CHAT_ID=%s\n' "$CHAT_PRUEBA" > "$CI_ALERTAS_CRED"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$output" == *"canal no configurado"* ]]
  [[ "$output" == *"inválida"* ]]
  [[ "$output" != *"evil"* ]]
  [ "$(envios)" -eq 0 ]
}

@test "la credencial se lee como datos: una linea con codigo no se ejecuta" {
  printf 'touch %s\nTELEGRAM_BOT_TOKEN="%s"\nTELEGRAM_CHAT_ID=%s\n' "$BATS_TEST_TMPDIR/ejecutado" "$TOKEN_PRUEBA" "$CHAT_PRUEBA" > "$CI_ALERTAS_CRED"
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ ! -e "$BATS_TEST_TMPDIR/ejecutado" ]
  [ "$(envios)" -eq 1 ]
}

@test "si Telegram falla la alerta se conserva, sale 1 y no se filtra el token" {
  export STUB_CURL_RC=22
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [ -f "$CI_ESTADO/alertas/alerta.abc123" ]
  sin_secretos "$output"
  unset STUB_CURL_RC
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ ! -e "$CI_ESTADO/alertas/alerta.abc123" ]
}

@test "una alerta de mas de un dia que sigue fallando se aparta como descartada" {
  touch -d '2 days ago' "$CI_ESTADO/alertas/alerta.abc123"
  export STUB_CURL_RC=22
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  [ ! -e "$CI_ESTADO/alertas/alerta.abc123" ]
  [ -f "$CI_ESTADO/alertas/descartada.abc123" ]
}

@test "sin CI_ESTADO sale 2 y no toca el estado municipal" {
  unset CI_ESTADO
  run "$SCRIPT"
  [ "$status" -eq 2 ]
  [[ "$output" == *"falta CI_ESTADO"* ]]
  [ "$(envios)" -eq 0 ]
  municipal_intacto
}

@test "un temporal a medio escribir (.alerta.*) no se manda" {
  rm -f "$CI_ESTADO/alertas/alerta.abc123"
  echo "a medias" > "$CI_ESTADO/alertas/.alerta.tmp001"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ "$(envios)" -eq 0 ]
  [ -f "$CI_ESTADO/alertas/.alerta.tmp001" ]
}

@test "ALERTAS_SECO=1 muestra el texto, no llama a curl y no borra nada" {
  export ALERTAS_SECO=1
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [[ "$output" == *"[personal] "* ]]
  [[ "$output" == *"hefesto-portal"* ]]
  [ "$(envios)" -eq 0 ]
  [ -f "$CI_ESTADO/alertas/alerta.abc123" ]
  sin_secretos "$output"
}

@test "la pausa del despachador se avisa una sola vez y se avisa cuando se quita" {
  rm -f "$CI_ESTADO/alertas/alerta.abc123"
  touch "$CI_ESTADO/pausa"
  run "$SCRIPT"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(envios)" -eq 1 ]
  grep -qF 'en pausa' "$STUB_TEXTO"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ "$(envios)" -eq 1 ]
  rm -f "$CI_ESTADO/pausa"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ "$(envios)" -eq 2 ]
  grep -qF 'reanudado' "$STUB_TEXTO"
  run "$SCRIPT"
  [ "$(envios)" -eq 2 ]
}

@test "si el aviso de pausa falla se reintenta en la pasada siguiente" {
  rm -f "$CI_ESTADO/alertas/alerta.abc123"
  touch "$CI_ESTADO/pausa-nic"
  export STUB_CURL_RC=22
  run "$SCRIPT"
  [ "$status" -eq 1 ]
  unset STUB_CURL_RC
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ "$(envios)" -eq 2 ]
  grep -qF 'pausa-nic' "$STUB_TEXTO"
}

@test "sin canal configurado la pausa tampoco se marca como avisada" {
  rm -f "$CI_ALERTAS_CRED"
  touch "$CI_ESTADO/pausa"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ ! -e "$CI_ESTADO/alertas-pausa-avisada" ]
}

@test "sin alertas ni pausa no llama a curl" {
  rm -f "$CI_ESTADO/alertas/alerta.abc123"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  [ "$(envios)" -eq 0 ]
}

@test "una etiqueta con caracteres raros se rechaza con 2" {
  export CI_ALERTAS_ETIQUETA='per<b>sonal'
  run "$SCRIPT"
  [ "$status" -eq 2 ]
  [ "$(envios)" -eq 0 ]
}
```

**Comando de verificación:** `bats tests/test-alertas-enviar.bats && shellcheck -x alertas-enviar.sh`
**Salida esperada:** 19 tests `ok`, ningún `not ok`, shellcheck sin salida, código 0. Antes de escribir el script, el mismo comando sale distinto de 0 (rojo).

**Criterios de aceptación:** los 19 tests pasan sin modificarlos; `alertas-enviar.sh` no contiene `source`, ni `telegram.env` fuera de la variable `CI_ALERTAS_CRED_PROHIBIDAS`, ni el token en ninguna línea de argumentos de curl.

## Tarea 2: Avisador del vigilante de cuota hacia las alertas de la instancia (`alerta-dejar.sh`)

**Archivos:** crear `alerta-dejar.sh` (ejecutable) y `tests/test-alerta-dejar.bats`; agregar un test al final de `tests/test-cuota-github-dueno.bats`. `cuota-github.sh` **no** se modifica.

**Contrato de `alerta-dejar.sh "texto"`:**
- `set -euo pipefail`, `umask 077`. Exactamente un argumento no vacío; si no, mensaje de uso en stderr y salida 2.
- `CI_ESTADO` obligatoria y absoluta; si no, `alerta-dejar: falta CI_ESTADO` en stderr y salida 2, sin crear nada. Nunca usa `~/.local/state/ci-xeon` por defecto.
- Deja el texto en `"$CI_ESTADO/alertas/alerta.XXXXXX"` igual que `despachador.sh:114-118`: `mktemp "$d/.alerta.XXXXXX"`, escribir y `mv -f` a `alerta.<sufijo>`.
- El texto se guarda en **una línea** (saltos de línea y tabuladores → espacio), recortado a 500 caracteres y con `&`, `<`, `>` escapados a HTML (`&amp;`, `&lt;`, `&gt;`), porque el enviador manda con `parse_mode=HTML`. El escape se hace con `sed` como `html()` en `despachador.sh:110` (en bash 5.2 `${texto//&/&amp;}` no sirve: el `&` del reemplazo se expande al texto coincidente).
- No llama a curl, no lee ninguna credencial y no imprime nada en stdout. Salida 0 si dejó el archivo, 1 si no pudo escribir.

**Test completo, escrito primero:** `tests/test-alerta-dejar.bats`

```bash
#!/usr/bin/env bats
# alerta-dejar.sh: deja un aviso de texto plano como alerta atómica en el estado de SU
# instancia (CI_ESTADO). Es el avisador del vigilante de cuota personal (CUOTA_AVISAR):
# así sus avisos no pasan por avisar-telegram, que usa el canal municipal.
#   bats tests/test-alerta-dejar.bats
bats_require_minimum_version 1.5.0

setup() {
  REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  SCRIPT="$REPO/alerta-dejar.sh"
  export HOME="$BATS_TEST_TMPDIR/home"
  export XDG_STATE_HOME="$HOME/.local/state"
  export CI_ESTADO="$BATS_TEST_TMPDIR/personal"
  export CURL_LOG="$BATS_TEST_TMPDIR/curl.log"
  mkdir -p "$BATS_TEST_TMPDIR/bin" "$HOME"
  : > "$CURL_LOG"
  cat > "$BATS_TEST_TMPDIR/bin/curl" <<'EOF'
#!/usr/bin/env bash
echo "curl $*" >> "$CURL_LOG"
EOF
  chmod +x "$BATS_TEST_TMPDIR/bin/curl"
  export PATH="$BATS_TEST_TMPDIR/bin:$PATH"
}

@test "deja una sola alerta atomica con el texto, sin temporales y sin llamar a curl" {
  run "$SCRIPT" "CI personal: minutos gratis de GitHub agotados, CI pasa al Xeon hasta fin de mes (7 repos)"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ -z "$output" ]
  [ "$(ls -A "$CI_ESTADO/alertas" | wc -l)" -eq 1 ]
  [ "$(ls -A "$CI_ESTADO/alertas" | grep -c '^alerta\.')" -eq 1 ]
  grep -qx 'CI personal: minutos gratis de GitHub agotados, CI pasa al Xeon hasta fin de mes (7 repos)' "$CI_ESTADO"/alertas/alerta.*
  [ ! -s "$CURL_LOG" ]
}

@test "escapa el HTML y deja el texto en una sola linea" {
  run "$SCRIPT" $'a <b> & c\nsegunda'
  [ "$status" -eq 0 ]
  [ "$(wc -l < "$(ls "$CI_ESTADO"/alertas/alerta.*)")" -eq 1 ]
  grep -qx 'a &lt;b&gt; &amp; c segunda' "$CI_ESTADO"/alertas/alerta.*
}

@test "un texto largo se recorta a 500 caracteres" {
  largo="$(printf 'x%.0s' $(seq 1 900))"
  run "$SCRIPT" "$largo"
  [ "$status" -eq 0 ]
  [ "$(tr -d '\n' < "$(ls "$CI_ESTADO"/alertas/alerta.*)" | wc -c)" -eq 500 ]
}

@test "sin CI_ESTADO sale 2 y no crea nada en el estado municipal" {
  unset CI_ESTADO
  run "$SCRIPT" "hola"
  [ "$status" -eq 2 ]
  [[ "$output" == *"falta CI_ESTADO"* ]]
  [ ! -e "$XDG_STATE_HOME/ci-xeon" ]
}

@test "sin texto sale 2 y no deja ninguna alerta" {
  run "$SCRIPT"
  [ "$status" -eq 2 ]
  run "$SCRIPT" ""
  [ "$status" -eq 2 ]
  [ ! -e "$CI_ESTADO/alertas" ] || [ -z "$(ls -A "$CI_ESTADO/alertas")" ]
}
```

**Test que se agrega al final de `tests/test-cuota-github-dueno.bats`** (sin tocar los existentes):

```bash
@test "con alerta-dejar.sh como avisador el aviso queda en las alertas de la instancia" {
  export CUOTA_ETIQUETA=personal
  export CI_ESTADO="$BATS_TEST_TMPDIR/personal"
  export CUOTA_AVISAR="$(cd "$BATS_TEST_DIRNAME/.." && pwd)/alerta-dejar.sh"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  run grep -h 'CI personal: modo GitHub primero' "$CI_ESTADO"/alertas/alerta.*
  [ "$status" -eq 0 ]
  [ ! -s "$AVISOS" ]
}
```

**Comando de verificación:** `bats tests/test-alerta-dejar.bats tests/test-cuota-github-dueno.bats && shellcheck -x alerta-dejar.sh && git diff --quiet origin/main -- cuota-github.sh`
**Salida esperada:** todos los tests `ok` (5 nuevos de `test-alerta-dejar.bats` y los de `test-cuota-github-dueno.bats` con uno más), shellcheck sin salida, código 0.

**Criterios de aceptación:** los tests pasan sin modificarlos; `cuota-github.sh` queda idéntico a `origin/main`.

## Tarea 3: El despachador avisa de un fallo de lanzamiento solo si la instancia lo pide

**Archivos:** modificar `despachador.sh`; crear `tests/test-alerta-lanzamiento.bats`.

**Contrato:**
- Función nueva `alerta_lanzamiento <slot> <repo> <motivo>` definida junto a `alerta()` (`despachador.sh:114-118`):
  - Si `CI_ALERTAR_LANZAMIENTO` no es exactamente `1` → `return 0` sin escribir nada. Es el valor por defecto: la instancia municipal no cambia.
  - Freno: marcador `"$ESTADO/alerta-lanzamiento"`. Si existe y su `mtime` tiene menos de `CI_ALERTA_LANZAMIENTO_TTL_S` segundos (por defecto 3600, validado como entero; si no lo es, 3600) → `return 0`. Si no, `touch` del marcador y `alerta` con este texto (una línea):
    `🚫 <b>No arrancó la VM del CI</b> (slot <slot>, <repo en html>): <motivo en html>. El job sigue en cola y se reintenta en la próxima vuelta; si se repite, revisar el log del despachador.`
  - El motivo es un texto fijo que escribe el propio despachador; nunca la respuesta de la API ni el JIT.
- En `lanzar()`:
  - rama de fallo del JIT (`despachador.sh:595`): además del `log` existente, `alerta_lanzamiento "$slot" "$r" "GitHub no entregó el runner JIT"` antes del `return 1`.
  - rama de fallo de `lanzar-vm` (`despachador.sh:603-605`): además del `log` y del `DELETE` existentes, `alerta_lanzamiento "$slot" "$r" "lanzar-vm no arrancó la VM"`.
- Nada más cambia en `despachador.sh` (ni logs, ni orden, ni `alerta()`).

**Test completo, escrito primero:** `tests/test-alerta-lanzamiento.bats`

```bash
#!/usr/bin/env bats
# Fallo de lanzamiento de una VM: el despachador deja una alerta SOLO si la instancia lo pide
# (CI_ALERTAR_LANZAMIENTO=1, la personal). Sin la variable se comporta como siempre (municipal).
#   bats tests/test-alerta-lanzamiento.bats
bats_require_minimum_version 1.5.0

setup() {
  export PATH="$BATS_TEST_TMPDIR/bin:$PATH"
  export XDG_STATE_HOME="$BATS_TEST_TMPDIR/state"
  export CI_ESTADO="$BATS_TEST_TMPDIR/personal"
  export CI_DUENO=dueno-prueba
  export TOKEN="token-falso"
  export FAKE_GH_LOG="$BATS_TEST_TMPDIR/gh.log"
  export CI_ETC="$BATS_TEST_TMPDIR/etc"
  unset CI_SECO CI_ALERTAR_LANZAMIENTO CI_ALERTA_LANZAMIENTO_TTL_S FAKE_JIT_FALLA FAKE_SUDO_RC
  mkdir -p "$BATS_TEST_TMPDIR/bin" "$XDG_STATE_HOME" "$CI_ETC"
  : > "$FAKE_GH_LOG"
  printf 'CI_SLOTS=7\n' > "$CI_ETC/config.env"
  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'GH'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$FAKE_GH_LOG"
[[ "${1:-}" == auth ]] && { echo token-falso; exit 0; }
case "$*" in
  *generate-jitconfig*)
    cat >/dev/null
    [[ -n "${FAKE_JIT_FALLA:-}" ]] && { echo "HTTP 403 encoded_jit_config SECRETOAPI"; exit 1; }
    echo '{"runner":{"id":77},"encoded_jit_config":"JITFALSO"}' ;;
  *) echo '{}' ;;
esac
exit 0
GH
  cat > "$BATS_TEST_TMPDIR/bin/sudo" <<'SUDO'
#!/usr/bin/env bash
cat >/dev/null
exit "${FAKE_SUDO_RC:-1}"
SUDO
  cat > "$BATS_TEST_TMPDIR/bin/systemctl" <<'SC'
#!/usr/bin/env bash
[[ "${1:-}" == is-active ]] && exit 3
exit 0
SC
  chmod +x "$BATS_TEST_TMPDIR/bin/gh" "$BATS_TEST_TMPDIR/bin/sudo" "$BATS_TEST_TMPDIR/bin/systemctl"
  DESPACHADOR="$(cd "$BATS_TEST_DIRNAME/.." && pwd)/despachador.sh"
  # shellcheck source=../despachador.sh
  source "$DESPACHADOR"
  run_reservado() { echo 4242; }
}

n_alertas() { find "$ESTADO/alertas" -maxdepth 1 -name 'alerta.*' 2>/dev/null | wc -l; }

@test "sin CI_ALERTAR_LANZAMIENTO un lanzamiento fallido no deja alerta (como la municipal)" {
  lanzar hefesto-portal 6 2>/dev/null || true
  [ "$(n_alertas)" -eq 0 ]
  [ ! -e "$ESTADO/alerta-lanzamiento" ]
}

@test "con CI_ALERTAR_LANZAMIENTO=1 el fallo de lanzar-vm deja una alerta con slot y repo, sin el JIT" {
  export CI_ALERTAR_LANZAMIENTO=1
  lanzar hefesto-portal 6 2>/dev/null || true
  [ "$(n_alertas)" -eq 1 ]
  grep -qF 'No arrancó la VM del CI' "$ESTADO"/alertas/alerta.*
  grep -qF 'slot 6, hefesto-portal' "$ESTADO"/alertas/alerta.*
  run ! grep -qF 'JITFALSO' "$ESTADO"/alertas/alerta.*
  [ ! -e "$ESTADO/slot-6" ]
}

@test "con CI_ALERTAR_LANZAMIENTO=1 el fallo al pedir el JIT deja una alerta sin la respuesta de la API" {
  export CI_ALERTAR_LANZAMIENTO=1 FAKE_JIT_FALLA=1
  lanzar hefesto-portal 6 2>/dev/null || true
  [ "$(n_alertas)" -eq 1 ]
  grep -qF 'runner JIT' "$ESTADO"/alertas/alerta.*
  run ! grep -qF 'SECRETOAPI' "$ESTADO"/alertas/alerta.*
}

@test "un lanzamiento que sale bien no deja alerta" {
  export CI_ALERTAR_LANZAMIENTO=1 FAKE_SUDO_RC=0
  lanzar hefesto-portal 6 2>/dev/null
  [ "$(n_alertas)" -eq 0 ]
  [ -f "$ESTADO/slot-6" ]
}

@test "fallos repetidos dentro de la hora dejan una sola alerta; pasada la hora, otra" {
  export CI_ALERTAR_LANZAMIENTO=1
  alerta_lanzamiento 6 hefesto-portal "lanzar-vm no arrancó la VM"
  alerta_lanzamiento 6 hefesto-portal "lanzar-vm no arrancó la VM"
  [ "$(n_alertas)" -eq 1 ]
  touch -d '2 hours ago' "$ESTADO/alerta-lanzamiento"
  alerta_lanzamiento 6 calify-fit "lanzar-vm no arrancó la VM"
  [ "$(n_alertas)" -eq 2 ]
}

@test "el nombre del repo va escapado en la alerta" {
  export CI_ALERTAR_LANZAMIENTO=1
  alerta_lanzamiento 6 'repo<x>' "lanzar-vm no arrancó la VM"
  grep -qF 'repo&lt;x&gt;' "$ESTADO"/alertas/alerta.*
}
```

**Comando de verificación:** `bats tests/test-alerta-lanzamiento.bats tests/test-dueno-despachador.bats tests/test-cuota.bats && shellcheck -x despachador.sh`
**Salida esperada:** todos `ok` (6 nuevos), shellcheck sin salida, código 0.

**Criterios de aceptación:** los 6 tests pasan sin modificarlos; el diff de `despachador.sh` solo agrega la función y sus dos llamadas (más la línea de cabecera que documenta `CI_ALERTAR_LANZAMIENTO`).

## Tarea 4: Instalador de la instancia personal y documentación

**Archivos:** modificar `instalar-personal.sh`, `tests/test-instalar-personal.bats` y `docs/cuenta-personal.md`.

**Contrato de `instalar-personal.sh`:**
- Variable nueva `PERSONAL_ALERTAS_CRED` (por defecto `$HOME/.config/ci-xeon/telegram-personal.env`). Validación en todos los modos, junto a las otras: debe cumplir `^/[A-Za-z0-9._/-]+$` (si no, `falla "PERSONAL_ALERTAS_CRED inválido…" 2`) y su `realpath -m` no puede ser el de `$HOME/.config/ci-xeon/telegram.env` (si lo es, `falla "… es la credencial del canal municipal: no se mezcla con la instancia personal" 2`).
- `contenido_env` agrega, después de `CUOTA_ETIQUETA=personal`, exactamente estas líneas (sin secretos: solo la ruta):
  ```
  CUOTA_AVISAR=${AQUI}/alerta-dejar.sh
  CI_ALERTAS_CRED=<ruta validada>
  CI_ALERTAS_ETIQUETA=personal
  CI_ALERTAR_LANZAMIENTO=1
  ```
- Dos unidades nuevas, escritas igual que las demás (`$U`, `umask 077`):
  - `ci-xeon-alertas-personal.service`: `Description=CI del Xeon (cuenta personal): manda sus alertas por el canal de Telegram de Hefesto`, `Type=oneshot`, `TimeoutStartSec=120`, `EnvironmentFile=${ENVF}`, `ExecStart=${AQUI}/alertas-enviar.sh`.
  - `ci-xeon-alertas-personal.timer`: `OnBootSec=2min`, `OnUnitActiveSec=1min`, `AccuracySec=10s`, `WantedBy=timers.target`.
- `--seco` imprime ahora los **seis** archivos (los cuatro de antes y los dos nuevos, con su ruta en la línea `# …`).
- `--activar`: `systemctl --user enable --now ci-xeon-despachador-personal.service ci-xeon-cuota-personal.timer ci-xeon-alertas-personal.timer` (una sola llamada, en ese orden).
- El instalador **no** crea, lee ni comprueba el archivo de credencial, y sigue sin tocar `telegram.env` ni ninguna unidad municipal. La cabecera del script se actualiza (qué instala, variables).

**Cambios en `tests/test-instalar-personal.bats`:**
- En el test `--activar enciende solo la instancia personal y nunca toca la municipal`, la línea esperada pasa a ser:
  `grep -qx -- '--user enable --now ci-xeon-despachador-personal.service ci-xeon-cuota-personal.timer ci-xeon-alertas-personal.timer' "$SYSCTL_LOG"`
- En `setup`, agregar `PERSONAL_ALERTAS_CRED` a la lista del `unset`.
- Agregar al final estos tests completos:

```bash
@test "personal.env lleva el canal de alertas propio por RUTA y el avisador de la instancia, sin secretos" {
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  grep -qx "CI_ALERTAS_CRED=$HOME/.config/ci-xeon/telegram-personal.env" "$ENVF"
  grep -qx 'CI_ALERTAS_ETIQUETA=personal' "$ENVF"
  grep -qx 'CI_ALERTAR_LANZAMIENTO=1' "$ENVF"
  grep -qx "CUOTA_AVISAR=$REPO/alerta-dejar.sh" "$ENVF"
  [ "$(grep -ciE 'TOKEN|CHAT_ID' "$ENVF" || true)" -eq 0 ]
  [ ! -e "$HOME/.config/ci-xeon/telegram-personal.env" ]
}

@test "escribe la unidad y el timer del enviador de alertas personales" {
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  grep -qx "ExecStart=$REPO/alertas-enviar.sh" "$UD/ci-xeon-alertas-personal.service"
  grep -qx "EnvironmentFile=$ENVF" "$UD/ci-xeon-alertas-personal.service"
  grep -qx 'Type=oneshot' "$UD/ci-xeon-alertas-personal.service"
  grep -qx 'OnUnitActiveSec=1min' "$UD/ci-xeon-alertas-personal.timer"
  [ "$(grep -c 'telegram.env' "$UD/ci-xeon-alertas-personal.service" || true)" -eq 0 ]
  [ ! -e "$UD/ci-xeon-notificador.service" ]
}

@test "--seco muestra tambien el enviador de alertas y no escribe nada" {
  run "$SCRIPT" --seco
  [ "$status" -eq 0 ]
  [[ "$output" == *"ci-xeon-alertas-personal.service"* ]]
  [[ "$output" == *"ci-xeon-alertas-personal.timer"* ]]
  [[ "$output" == *"ExecStart=$REPO/alertas-enviar.sh"* ]]
  [[ "$output" == *"CI_ALERTAS_CRED=$HOME/.config/ci-xeon/telegram-personal.env"* ]]
  [ ! -e "$UD/ci-xeon-alertas-personal.service" ]
  [ ! -s "$SYSCTL_LOG" ]
}

@test "PERSONAL_ALERTAS_CRED cambia la ruta de la credencial" {
  export PERSONAL_ALERTAS_CRED="$HOME/.config/hefesto/telegram-ci.env"
  run "$SCRIPT"
  [ "$status" -eq 0 ]
  grep -qx "CI_ALERTAS_CRED=$HOME/.config/hefesto/telegram-ci.env" "$ENVF"
}

@test "se niega a usar la credencial del canal municipal para las alertas personales" {
  export PERSONAL_ALERTAS_CRED="$HOME/.config/ci-xeon/telegram.env"
  run "$SCRIPT" --seco
  [ "$status" -eq 2 ]
  [[ "$output" == *"no se mezcla"* ]]
  [ ! -e "$ENVF" ]
}

@test "se niega a una ruta de credencial con metacaracteres" {
  export PERSONAL_ALERTAS_CRED='/tmp/x; rm -rf y'
  run "$SCRIPT" --seco
  [ "$status" -eq 2 ]
  [[ "$output" == *"PERSONAL_ALERTAS_CRED"* ]]
}
```

**Cambios en `docs/cuenta-personal.md`:**
- Tabla de «Qué es»: fila nueva `| alertas a Telegram | canal municipal (`notificador-telegram.sh`) | canal propio de Hefesto (`ci-xeon-alertas-personal.timer`) |`.
- Reemplazar el párrafo de las líneas 23-24 («…**no** van a Telegram…») y el primer punto de «Límites conocidos» (líneas 91-92) por la realidad nueva.
- Sección nueva `## Alertas por Telegram (canal de Hefesto)` con:
  - Qué llega: cambios de modo del vigilante de cuota (pasa al Xeon, vuelve a GitHub, runs relanzados), cola congelada por cuota de la API, VM colgada / runner perdido, fallo de lanzamiento de una VM (como mucho una por hora) y despachador en pausa / reanudado. Solo estado y nombres de repos.
  - Cómo funciona: los scripts dejan archivos en `~/.local/state/ci-xeon-personal/alertas/`; `alertas-enviar.sh` (timer cada minuto) los manda y borra; si Telegram falla se reintenta; tras un día fallando se aparta como `descartada.*`.
  - **Qué debe configurar César** (pasos numerados): (1) crear o elegir un bot de Hefesto/personal con @BotFather, **distinto del bot del CI municipal**; (2) escribirle al bot y obtener el chat id; (3) crear `~/.config/ci-xeon/telegram-personal.env` con permisos 0600 y dos líneas `TELEGRAM_BOT_TOKEN=…` y `TELEGRAM_CHAT_ID=…` (el ejemplo usa marcadores, nunca valores reales; indicar `install -m 600 /dev/null <ruta>` y editar con un editor, sin poner el token en la línea de comandos); (4) no hace falta reiniciar nada: se lee en cada pasada; (5) probar sin mandar: `(set -a; . ~/.config/ci-xeon/personal.env; set +a; ALERTAS_SECO=1 ~/Dev/scripts/ci-xeon/alertas-enviar.sh)`; (6) ver el log: `journalctl --user -u ci-xeon-alertas-personal -n 20`.
  - Sin ese archivo: silencio; cada pasada deja en el log `canal no configurado` y las alertas se quedan en el directorio. Nunca se usa `~/.config/ci-xeon/telegram.env` (canal municipal): el enviador y el instalador lo rechazan aunque se lo apunten.
  - Para otra ruta: `PERSONAL_ALERTAS_CRED=/ruta/absoluta ~/Dev/scripts/ci-xeon/instalar-personal.sh`.
  - Aviso: `avisar-telegram` a mano usa el canal municipal; no usarlo para cosas de Hefesto hasta que tenga canal propio.
- «Activación»: en el paso 3, «los cuatro archivos» pasa a seis donde se mencione; nota de que una instancia ya activada debe volver a correr `instalar-personal.sh --activar` para recibir las unidades nuevas y las líneas nuevas de `personal.env`, y reiniciar `ci-xeon-despachador-personal.service` para que tome `CI_ALERTAR_LANZAMIENTO`.
- «Vuelta atrás»: agregar `ci-xeon-alertas-personal.timer` al `disable --now` y las dos unidades nuevas al `rm -f`.
- «Límites conocidos»: `estado.sh` y `bot-telegram.py` siguen mostrando solo la municipal; el mantenimiento de la imagen (`actualizar-imagen.sh`) solo pausa la municipal.

**Comando de verificación:** `bats tests/test-instalar-personal.bats && shellcheck -x instalar-personal.sh && grep -q 'telegram-personal.env' docs/cuenta-personal.md`
**Salida esperada:** todos `ok` (los existentes más 6 nuevos), shellcheck sin salida, código 0.

**Criterios de aceptación:** los tests pasan; el instalador sigue sin tocar unidades municipales (los tests existentes lo cubren y no se debilitan); la documentación no contiene tokens ni chat id reales.

## Verificación final

- `bats tests/` → ningún `not ok` nuevo respecto de la línea base de `origin/main`.
- `shellcheck -x alertas-enviar.sh alerta-dejar.sh instalar-personal.sh despachador.sh` → sin salida, código 0.
- `git diff --stat origin/main -- notificador-telegram.sh bot-telegram.py cuota-github.sh tren.sh config.sh instalar-notificador.sh` → vacío.

## Fuera de alcance

- Cambiar `notificador-telegram.sh`, `bot-telegram.py`, `cuota-github.sh`, `tren.sh`, `config.sh`, `instalar-notificador.sh`, `instalar-bot.sh` o cualquier comportamiento de la instancia municipal.
- Cambiar `~/.local/bin/avisar-telegram` (fuera del repo).
- Crear el bot, el archivo de credencial o cualquier secreto; enviar mensajes reales de Telegram.
- Instalar, activar, reiniciar o detener unidades systemd reales; ejecutar nada con `sudo`.
- Avisos de runs rojos, PR listas o resumen de release para la cuenta personal (eso es el notificador, no las alertas).
- Soporte multi-instancia en `estado.sh` y `bot-telegram.py`.
- Las ramas `feature/claude-vm-yq` y `feature/claude-aislamiento-inestable`.
- Push, PR, merge o despliegue.

PLAN_LISTO
