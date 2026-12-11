# reporte r5 (opción B)
ansible: ansible-playbook [core 2.21.6]

## Tarea 1 (r5, opción B)
diff --git a/tests/chequeo-externo.bats b/tests/chequeo-externo.bats
index 8d81df7..9607d9a 100644
--- a/tests/chequeo-externo.bats
+++ b/tests/chequeo-externo.bats
@@ -1,7 +1,7 @@
 #!/usr/bin/env bats
 # Chequeo externo desde el Xeon (scripts/chequeo-externo.sh): objetivos de Hefesto declarados en
 # scripts/chequeo-externo.objetivos, veto de «kraftdo», antirrebote, canales sin secretos en argv y latido de Kuma.
-# curl, openssl y notify-send simulados; argv del stub de curl leído con separador NUL.
+# curl, openssl, notify-send y el resolver (getent) simulados; argv del stub de curl leído con separador NUL.
 bats_require_minimum_version 1.5.0
 load ayudante
 
@@ -20,6 +20,11 @@ setup() {
   export CURL_BIN="$S/chequeo-curl"
   export OPENSSL_BIN="$S/chequeo-openssl"
   export NOTIFY_SEND_BIN="$S/chequeo-notify-send"
+  # Resolver simulado: ningún test consulta DNS real (tests/stubs/chequeo-getent; sin fila responde 1.1.1.1).
+  export GETENT_BIN="$S/chequeo-getent"
+  export STUB_DNS_TABLA="$BATS_TEST_TMPDIR/dns"
+  export STUB_DNS_LOG="$BATS_TEST_TMPDIR/dns.log"
+  : > "$STUB_DNS_TABLA"
   export CHEQUEO_ESTADO="$BATS_TEST_TMPDIR/estado"
   export CHEQUEO_LOG="$BATS_TEST_TMPDIR/chequeo.log"
   export CHEQUEO_NOTIFICAR_ARCHIVO="$BATS_TEST_TMPDIR/notificar.curl"
@@ -201,6 +206,8 @@ kuma https://hefesto-studio.cl/up 200 sitio|nombre_invalido
 portal https://hefesto-studio.cl/up 200 sitio uno dos|linea_invalida
 portal https://hefesto-studio.cl/up|linea_invalida
 portal https://hefesto-studio.cl/up 200 sitio a;b|palabra_invalida
+portal https://hefesto-studio.cl:8443/up 200 sitio|puerto_invalido
+portal https://hefesto-studio.cl:22/ 200 sitio|puerto_invalido
 CASOS
   printf '%s\n%s\n' "portal $P 200 sitio" "portal $K 200 islas" > "$CHEQUEO_OBJETIVOS"
   run "$C"
@@ -228,6 +235,82 @@ CASOS
   done
 }
 
+# --- SSRF (revisión de r4): solo destinos públicos, resueltos antes de contactar nada y fijados en curl y openssl ---
+@test "SSRF: un host que resuelve a una direccion no publica sale con 2, lo dice y no contacta ningun objetivo" {
+  local d
+  while IFS= read -r d; do
+    printf 'interno.hefesto-studio.cl %s\n' "$d" > "$STUB_DNS_TABLA"
+    printf '%s\n%s\n' "portal $P 200 sitio" "interno https://interno.hefesto-studio.cl/up 200 islas" > "$CHEQUEO_OBJETIVOS"
+    : > "$STUB_LOG"
+    : > "$STUB_DNS_LOG"
+    run "$C"
+    [ "$status" -eq 2 ] || { echo "no salió con 2: $d"; return 1; }
+    [[ $output == *"destino_no_publico interno host=interno.hefesto-studio.cl"* ]] || { echo "sin motivo ($d): $output"; return 1; }
+    [ ! -s "$STUB_LOG" ] || { echo "contactó algo con $d:"; cat "$STUB_LOG"; return 1; }
+    grep -q 'ahosts interno.hefesto-studio.cl' "$STUB_DNS_LOG" || { echo "no consultó el resolver: $d"; return 1; }
+  done <<'DIRECCIONES'
+127.0.0.1
+10.0.0.5
+172.16.4.4
+192.168.1.10
+169.254.169.254
+100.64.0.1
+100.100.100.100
+0.0.0.0
+224.0.0.1
+::1
+fc00::1
+fd7a:115c:a1e0::1
+fe80::1
+::ffff:127.0.0.1
+::ffff:10.0.0.5
+104.16.1.1 10.0.0.5
+DIRECCIONES
+}
+
+@test "SSRF: localhost o una IP interna escrita en la URL salen con 2 sin contactar nada" {
+  local u
+  printf 'localhost 127.0.0.1 ::1\n' > "$STUB_DNS_TABLA"
+  for u in https://localhost/up https://127.0.0.1/up https://10.77.0.1/; do
+    printf '%s\n' "interno $u 200 islas" > "$CHEQUEO_OBJETIVOS"
+    : > "$STUB_LOG"
+    run "$C"
+    [ "$status" -eq 2 ] || { echo "no salió con 2: $u"; return 1; }
+    [[ $output == *destino_no_publico* ]] || { echo "sin motivo ($u): $output"; return 1; }
+    [ ! -s "$STUB_LOG" ] || { echo "contactó algo con $u:"; cat "$STUB_LOG"; return 1; }
+  done
+}
+
+@test "SSRF: HTTP y TLS usan la direccion ya resuelta (curl --resolve, openssl -connect), IPv4 primero e IPv6 entre corchetes" {
+  printf '%s\n' "portal https://hefesto-studio.cl:443/up 200 sitio" > "$CHEQUEO_OBJETIVOS"
+  printf 'hefesto-studio.cl 2606:4700::6810:1 104.16.1.1\n' > "$STUB_DNS_TABLA"
+  run "$C"
+  [ "$status" -eq 0 ]
+  run argv_curl
+  [[ $output == *'"--resolve", "hefesto-studio.cl:443:104.16.1.1", "https://hefesto-studio.cl:443/up"'* ]] || { echo "$output"; return 1; }
+  grep -q '^openssl s_client -connect 104.16.1.1:443 -servername hefesto-studio.cl$' "$STUB_LOG"
+  printf 'hefesto-studio.cl 2606:4700::6810:1\n' > "$STUB_DNS_TABLA"
+  : > "$STUB_LOG"
+  rm -rf "$STUB_ARGV_DIR"
+  run "$C"
+  [ "$status" -eq 0 ]
+  run argv_curl
+  [[ $output == *'"--resolve", "hefesto-studio.cl:443:[2606:4700::6810:1]"'* ]] || { echo "$output"; return 1; }
+  grep -q '^openssl s_client -connect \[2606:4700::6810:1\]:443 -servername hefesto-studio.cl$' "$STUB_LOG"
+}
+
+@test "SSRF: un host que no resuelve no se contacta; es FALLO dns_sin_respuesta, avisa tras dos pasadas y sale 0" {
+  printf '%s\n' "portal $P 200 sitio" > "$CHEQUEO_OBJETIVOS"
+  printf 'hefesto-studio.cl -\n' > "$STUB_DNS_TABLA"
+  run "$C"
+  [ "$status" -eq 0 ]
+  "$C"
+  grep -q 'FALLO portal n=1 dns_sin_respuesta host=hefesto-studio.cl' "$CHEQUEO_LOG"
+  grep -q 'CAIDO portal' "$CHEQUEO_LOG"
+  grep -q 'CAIDO tls_portal' "$CHEQUEO_LOG"
+  run ! grep -qE "^curl .*$P|^openssl s_client" "$STUB_LOG"
+}
+
 @test "objetivos versionados: validos, sin kraftdo y con cada isla de islas/*.yml que tiene dominio" {
   CHEQUEO_OBJETIVOS="$OBJ_REPO" run "$C"
   [ "$status" -eq 0 ]
not ok 1 configuracion invalida: sale con 2, dice el motivo y no llama a curl
# no salió con 2: portal https://hefesto-studio.cl:8443/up 200 sitio
not ok 2 SSRF: un host que resuelve a una direccion no publica sale con 2, lo dice y no contacta ningun objetivo
# no salió con 2: 127.0.0.1
not ok 3 SSRF: localhost o una IP interna escrita en la URL salen con 2 sin contactar nada
# no salió con 2: https://localhost/up
not ok 4 SSRF: HTTP y TLS usan la direccion ya resuelta (curl --resolve, openssl -connect), IPv4 primero e IPv6 entre corchetes
not ok 5 SSRF: un host que no resuelve no se contacta; es FALLO dns_sin_respuesta, avisa tras dos pasadas y sale 0
diff --git a/scripts/chequeo-externo.sh b/scripts/chequeo-externo.sh
index bc599e2..886df0a 100755
--- a/scripts/chequeo-externo.sh
+++ b/scripts/chequeo-externo.sh
@@ -10,6 +10,11 @@
 #   tls_<nombre>  el certificado no vence en menos de CHEQUEO_TLS_DIAS (14) días
 #   kuma          (opcional) el latido más reciente de un status page de Kuma es "up" y de hace < CHEQUEO_KUMA_MAX_MIN
 # Un objetivo que nombre al cliente que salió de Contabo (el nombre vetado) hace salir con 2: no se vigila lo que ya no es nuestro.
+# Destinos (SSRF): solo https al puerto 443. ANTES de contactar nada se resuelve cada host (GETENT_BIN, por omisión
+# `getent ahosts`); si alguna de sus direcciones no es pública (loopback, RFC1918, enlace local, CGNAT/Tailscale
+# 100.64.0.0/10, fc00::/7, fe80::/10, ::ffff: mapeada, 0.0.0.0, multicast…) sale con 2 sin conectar a ningún objetivo.
+# curl (--resolve) y openssl (-connect <ip>) usan la dirección ya comprobada: el DNS no puede cambiarla entre la
+# comprobación y el uso. Un host que no resuelve es un FALLO dns_sin_respuesta de ese objetivo (se avisa), no config.
 #
 # Avisos: solo al CAMBIAR de estado y tras CHEQUEO_UMBRAL (2) fallos seguidos, así que un parpadeo no avisa y una
 # caída larga manda UN aviso (más uno al recuperarse), nunca una tormenta. Canales, todos sin secretos en el repo:
@@ -27,6 +32,7 @@ set -uo pipefail
 
 CURL="${CURL_BIN:-curl}"
 OPENSSL="${OPENSSL_BIN:-openssl}"
+GETENT="${GETENT_BIN:-getent}"
 NOTIFY_SEND="${NOTIFY_SEND_BIN:-notify-send}"
 ESTADO="${CHEQUEO_ESTADO:-${XDG_STATE_HOME:-$HOME/.local/state}/chequeo-externo}"
 LOG="${CHEQUEO_LOG:-$ESTADO/chequeo.log}"
@@ -50,8 +56,8 @@ done
 # Nombre vetado (partido a propósito para que ningún texto del chequeo lo contenga entero).
 VETO="kraft""do"
 cargar_objetivos() {
-  local linea nombre url codigo componente palabra extra nombres=" "
-  O_NOMBRE=() O_URL=() O_CODIGO=() O_PALABRA=() O_COMPONENTE=()
+  local linea nombre url codigo componente palabra extra host nombres=" "
+  O_NOMBRE=() O_URL=() O_CODIGO=() O_PALABRA=() O_COMPONENTE=() O_HOST=()
   [[ -r $OBJETIVOS ]] || { echo "chequeo-externo: objetivos ilegibles" >&2; exit 2; }
   while IFS= read -r linea || [[ -n $linea ]]; do
     [[ -z ${linea//[[:space:]]/} || $linea =~ ^[[:space:]]*# ]] && continue
@@ -65,18 +71,75 @@ cargar_objetivos() {
     if [[ ! $nombre =~ ^[a-z][a-z0-9_]{1,30}$ || $nombre == kuma || $nombres == *" $nombre "* ]]; then
       echo "chequeo-externo: objetivos nombre_invalido" >&2; exit 2
     fi
-    [[ $url =~ ^https://[A-Za-z0-9.-]+(:[0-9]+)?(/[A-Za-z0-9._~/-]*)?$ ]] || { echo "chequeo-externo: objetivos url_invalida" >&2; exit 2; }
+    # Solo el puerto 443 (los objetivos son https públicos): cualquier otro puerto es configuración inválida.
+    if [[ $url =~ ^https://[^/]*:([0-9]*)(/|$) ]] && [[ ${BASH_REMATCH[1]} != 443 ]]; then
+      echo "chequeo-externo: objetivos puerto_invalido (solo 443)" >&2; exit 2
+    fi
+    [[ $url =~ ^https://[A-Za-z0-9.-]+(:443)?(/[A-Za-z0-9._~/-]*)?$ ]] || { echo "chequeo-externo: objetivos url_invalida" >&2; exit 2; }
     [[ $codigo =~ ^[1-5][0-9]{2}$ ]] || { echo "chequeo-externo: objetivos codigo_invalido" >&2; exit 2; }
     [[ $componente =~ ^(sitio|ingreso|islas|central)$ ]] || { echo "chequeo-externo: objetivos componente_invalido" >&2; exit 2; }
     if [[ -n $palabra && ! $palabra =~ ^[A-Za-z0-9._-]{1,40}$ ]]; then
       echo "chequeo-externo: objetivos palabra_invalida" >&2; exit 2
     fi
     nombres+="$nombre "
+    host=${url#https://}
+    host=${host%%/*}
+    host=${host%%:*}
     O_NOMBRE+=("$nombre") O_URL+=("$url") O_CODIGO+=("$codigo") O_PALABRA+=("$palabra") O_COMPONENTE+=("$componente")
+    O_HOST+=("$host")
   done < "$OBJETIVOS"
   ((${#O_NOMBRE[@]} > 0)) || { echo "chequeo-externo: objetivos vacios" >&2; exit 2; }
 }
+# publicas: lee direcciones IP (separadas por blancos) y sale 0 si TODAS son públicas; 1 si alguna no lo es
+# (loopback, RFC1918, enlace local, CGNAT/Tailscale 100.64.0.0/10, fc00::/7, fe80::/10, sin especificar, multicast o
+# reservada, también la IPv4 dentro de ::ffff:, 6to4 o NAT64) y 2 si una no se puede leer.
+publicas() {
+  python3 -I -c '
+import ipaddress, sys
+nat64 = ipaddress.ip_network("64:ff9b::/96")
+for s in sys.stdin.read().split():
+    try:
+        ip = ipaddress.ip_address(s.split("%")[0])
+    except ValueError:
+        sys.exit(2)
+    vistas = [ip]
+    if ip.version == 6:
+        vistas += [v for v in (ip.ipv4_mapped, ip.sixtofour) if v is not None]
+        if ip in nat64:
+            vistas.append(ipaddress.IPv4Address(int(ip) & 0xFFFFFFFF))
+    for v in vistas:
+        if not v.is_global or v.is_multicast or v.is_reserved or v.is_unspecified:
+            sys.exit(1)
+'
+}
+
+# resolver_objetivos: ANTES de contactar ningún objetivo, resuelve cada host y exige que TODAS sus direcciones sean
+# públicas; si una no lo es, sale con 2 sin conectar a nada. O_IP queda con la dirección que usan curl (--resolve) y
+# openssl (-connect): la primera IPv4 o, si no hay, la primera. Un host que no resuelve deja O_IP vacía.
+resolver_objetivos() {
+  local i dirs rc
+  O_IP=()
+  for i in "${!O_NOMBRE[@]}"; do
+    O_IP[i]=""
+    dirs=$("$GETENT" ahosts "${O_HOST[$i]}" 2> /dev/null | awk '!visto[$1]++ {print $1}')
+    [[ -n $dirs ]] || continue
+    printf '%s\n' "$dirs" | publicas
+    rc=$?
+    if ((rc == 1)); then
+      echo "chequeo-externo: objetivos destino_no_publico ${O_NOMBRE[$i]} host=${O_HOST[$i]}" >&2; exit 2
+    elif ((rc != 0)); then
+      echo "chequeo-externo: objetivos destino_ilegible ${O_NOMBRE[$i]} host=${O_HOST[$i]}" >&2; exit 2
+    fi
+    O_IP[i]=$(printf '%s\n' "$dirs" | awk 'index($0, ":") == 0 {print; exit}')
+    [[ -n ${O_IP[i]} ]] || O_IP[i]=${dirs%%$'\n'*}
+  done
+}
+
+# con_corchetes <ip>: una IPv6 va entre corchetes (así la piden curl --resolve y openssl -connect).
+con_corchetes() { if [[ $1 == *:* ]]; then printf '[%s]' "$1"; else printf '%s' "$1"; fi; }
+
 cargar_objetivos
+resolver_objetivos
 mkdir -p "$ESTADO" "$(dirname "$LOG")"
 
 log() { printf '%s %s\n' "$(date -Is)" "$*" >> "$LOG"; }
@@ -132,13 +195,15 @@ registrar() {
   fi
 }
 
-http() { # http <nombre> <url> <código esperado> [palabra]
-  local code detalle cuerpo=""
+http() { # http <nombre> <url> <código esperado> <palabra o vacío> <host> <dirección resuelta>
+  local code detalle cuerpo="" fijo
+  # La conexión va a la dirección ya comprobada por resolver_objetivos, nunca a otra que el DNS dé después.
+  fijo="$5:443:$(con_corchetes "$6")"
   if [[ -n ${4:-} ]]; then
     cuerpo=$(mktemp "$ESTADO/.cuerpo.XXXXXX")
-    code=$("$CURL" -sS -m 15 -o "$cuerpo" -w '%{http_code}' "$2" 2> /dev/null) || code=000
+    code=$("$CURL" -sS -m 15 -o "$cuerpo" -w '%{http_code}' --resolve "$fijo" "$2" 2> /dev/null) || code=000
   else
-    code=$("$CURL" -sS -m 15 -o /dev/null -w '%{http_code}' "$2" 2> /dev/null) || code=000
+    code=$("$CURL" -sS -m 15 -o /dev/null -w '%{http_code}' --resolve "$fijo" "$2" 2> /dev/null) || code=000
   fi
   if [[ $code != "$3" ]]; then
     detalle="http=$code esperado=$3"
@@ -153,12 +218,9 @@ http() { # http <nombre> <url> <código esperado> [palabra]
   fi
 }
 
-tls() { # tls <nombre> <url>
-  local host cert
-  host=${2#https://}
-  host=${host%%/*}
-  host=${host%%:*}
-  if ! cert=$("$OPENSSL" s_client -connect "$host:443" -servername "$host" < /dev/null 2> /dev/null); then
+tls() { # tls <nombre> <host> <dirección resuelta>
+  local host=$2 cert
+  if ! cert=$("$OPENSSL" s_client -connect "$(con_corchetes "$3"):443" -servername "$host" < /dev/null 2> /dev/null); then
     registrar "$1" 0 "tls_sin_conexion host=$host"
   elif printf '%s\n' "$cert" | "$OPENSSL" x509 -noout -checkend $((TLS_DIAS * 86400)) > /dev/null 2>&1; then
     registrar "$1" 1 "host=$host"
@@ -219,8 +281,13 @@ vigilante() {
 }
 
 for i in "${!O_NOMBRE[@]}"; do
-  http "${O_NOMBRE[$i]}" "${O_URL[$i]}" "${O_CODIGO[$i]}" "${O_PALABRA[$i]}"
-  tls "tls_${O_NOMBRE[$i]}" "${O_URL[$i]}"
+  if [[ -z ${O_IP[$i]} ]]; then
+    registrar "${O_NOMBRE[$i]}" 0 "dns_sin_respuesta host=${O_HOST[$i]}"
+    registrar "tls_${O_NOMBRE[$i]}" 0 "dns_sin_respuesta host=${O_HOST[$i]}"
+    continue
+  fi
+  http "${O_NOMBRE[$i]}" "${O_URL[$i]}" "${O_CODIGO[$i]}" "${O_PALABRA[$i]}" "${O_HOST[$i]}" "${O_IP[$i]}"
+  tls "tls_${O_NOMBRE[$i]}" "${O_HOST[$i]}" "${O_IP[$i]}"
 done
 [[ -z $KUMA_ARCHIVO ]] || kuma
 [[ -z $VIGILANTE_ARCHIVO ]] || vigilante

## Tarea 2 (r5, opción B)
diff --git a/tests/vigia.bats b/tests/vigia.bats
index 1d536df..471856d 100644
--- a/tests/vigia.bats
+++ b/tests/vigia.bats
@@ -37,6 +37,26 @@ PY
   grep -qF '{port: 443, proto: tcp}' "$E"
 }
 
+@test "ejemplo de vars: el digest de Kuma verificado va comentado con su instruccion y la copia solo pasa validar al descomentarlo" {
+  local R="$RAIZ/roles/monitoreo" copia="$BATS_TEST_TMPDIR/vigia-vars.yml" caddy
+  # Comentada, nunca activa: el repo no da por verificado un digest que nadie comprobó.
+  grep -qx '# monitoreo_digest_verificado: true' "$E"
+  run ! grep -qE '^monitoreo_digest_verificado:' "$E"
+  grep -qF 'docker buildx imagetools inspect' "$E"
+  grep -qF 'monitoreo_digest_verificado' "$D"
+  # La copia como la deja César: dominio de estado y digest de Caddy reales (aquí, de prueba).
+  caddy="sha256:$(printf 'a%.0s' {1..64})"
+  sed 's/<dominio-estado>/estado.ejemplo.net/' "$E" > "$copia"
+  run ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/validar.yml" -e "@$R/defaults/main.yml" \
+    -e "@$copia" -e wg_servidor_ip=10.79.1.1 -e "monitoreo_caddy_digest=$caddy" < /dev/null
+  [ "$status" -ne 0 ]
+  [[ $output == *monitoreo_digest_verificado* ]]
+  sed -i 's/^# monitoreo_digest_verificado: true$/monitoreo_digest_verificado: true/' "$copia"
+  run ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/validar.yml" -e "@$R/defaults/main.yml" \
+    -e "@$copia" -e wg_servidor_ip=10.79.1.1 -e "monitoreo_caddy_digest=$caddy" < /dev/null
+  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
+}
+
 @test "DNS fuera de Cloudflare: ninguna config del repo pone el dominio de estado en hefesto-studio.cl ni en nameservers de Cloudflare" {
   run ! grep -rEn '^[[:space:]]*monitoreo_(publico_dominio|receptor_externo):[[:space:]]*"?[A-Za-z0-9.-]*hefesto-studio\.cl' \
     "$RAIZ/group_vars" "$RAIZ/inventario" "$RAIZ/docs/plantillas" "$RAIZ/playbooks"
not ok 1 ejemplo de vars: el digest de Kuma verificado va comentado con su instruccion y la copia solo pasa validar al descomentarlo
#   `grep -qx '# monitoreo_digest_verificado: true' "$E"' failed
diff --git a/docs/plantillas/vigia/vars.yml.ejemplo b/docs/plantillas/vigia/vars.yml.ejemplo
index ff54a3b..9d0b925 100644
--- a/docs/plantillas/vigia/vars.yml.ejemplo
+++ b/docs/plantillas/vigia/vars.yml.ejemplo
@@ -4,6 +4,10 @@
 
 # Kuma del vigía, panel solo por la VPN del vigía; la página de estado sale por Caddy en el dominio de abajo.
 monitoreo_activo: true
+# El rol rechaza monitoreo_activo sin el digest de Kuma verificado (roles/monitoreo/tasks/validar.yml): comprobar
+# monitoreo_digest (roles/monitoreo/defaults/main.yml) con `docker buildx imagetools inspect` (README, «Comprobar
+# el digest») y recién entonces descomentar la línea de abajo. Sin descomentar, `make vigia-apply` falla al validar.
+# monitoreo_digest_verificado: true
 # <dominio-estado>: un dominio propio con DNS FUERA de Cloudflare (docs/vigia.md, «Contratar VPS y DNS»).
 monitoreo_publico_dominio: <dominio-estado>
 monitoreo_publico_slug: hefesto
diff --git a/docs/vigia.md b/docs/vigia.md
index b5f09c3..fc72b38 100644
--- a/docs/vigia.md
+++ b/docs/vigia.md
@@ -46,7 +46,9 @@ Todo esto lo hace César; el repo solo deja la plantilla (`docs/plantillas/vigia
    copia offline (nunca la de Contabo).
 4. Sumar a `group_vars/vigia/vars.yml` lo de `docs/plantillas/vigia/vars.yml.ejemplo` (con el `<dominio-estado>`
    real y el digest de Caddy comprobado con `docker buildx imagetools inspect`; el default es un marcador que el
-   rol rechaza). El rol `monitoreo` exige Docker con el plugin compose ya instalado en el VPS.
+   rol rechaza). La plantilla trae `# monitoreo_digest_verificado: true` comentado: se descomenta solo después de
+   comprobar también el digest de Kuma (README, «Comprobar el digest»); sin eso el rol se niega a encender Kuma.
+   El rol `monitoreo` exige Docker con el plugin compose ya instalado en el VPS.
 5. `make vigia-apply SERVIDOR=vigia` (usa `playbooks/vigia.yml`, no `site.yml`; `make apply` no se usa en el vigía)
    y `make confirmar SERVIDOR=vigia` antes de 10 minutos si el firewall cambió algo.
 
 docs/plantillas/vigia/vars.yml.ejemplo |  4 ++
 docs/vigia.md                          |  4 +-
 scripts/chequeo-externo.sh             | 97 ++++++++++++++++++++++++++++------
 tests/chequeo-externo.bats             | 85 ++++++++++++++++++++++++++++-
 tests/stubs/chequeo-getent             | 22 ++++++++
 tests/vigia.bats                       | 20 +++++++
 6 files changed, 215 insertions(+), 17 deletions(-)
