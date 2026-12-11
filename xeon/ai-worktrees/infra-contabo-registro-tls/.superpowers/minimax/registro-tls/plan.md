# Plan registro-tls — TLS verify-full entre el portal y el registro (isla control)

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: infra-contabo (Hefesto, cuenta personal `buguenocesar92`). Rama `feature/registro-tls` desde
`origin/feature/hefesto-desplegar`, worktree `/home/cesar/ai-worktrees/infra-contabo-registro-tls`.
Decisión de César (2026-12-01): **opción a autorizada** — CA propia de la isla control, Postgres con TLS por TCP
interno, `pg_hba` `hostssl` y `verify-full` en el portal.

Reglas del constructor (no negociables):
- Nada contra Contabo, nada de `make apply`, nada de docker, nada de push. Solo archivos del repo y bats.
- Nunca leer `.env` ni descifrar el `group_vars/*/secretos.sops.yaml` real. Los tests usan `preparar_repo`
  (repo temporal con clave age de prueba, `tests/ayudante.bash`): ese es el único sops que se descifra.
- El constructor NO corre dentro de `carga-segura`: cada comando de test va envuelto una sola vez (`~/bin/carga-segura <slug>-t<N> -- …`), nunca uno dentro de otro (regla del coordinador, 2-dic). **Prohibido** exportar,
  subir o tocar cualquier `CARGA_MAX_*`.
- Ninguna clave privada en argv, en stdout/stderr, en un log ni en un commit.
- Commits con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Límites del constructor

- **Prohibido** `docker inspect`, `docker exec`, `docker logs` o inspeccionar de cualquier forma contenedores o
  procesos ajenos (`ps`/`/proc` de otros, `ss -p`, `nsenter`, etc.). Este carril no necesita contenedores; si alguno
  hiciera falta, solo efímeros del carril, con nombre propio (`registro-tls-<algo>`), claves por `--env-file` 0600
  y puertos publicados solo en `127.0.0.1`.
- **Prohibido** leer variables de entorno, `.env`, claves privadas o credenciales de otros (incluidos el
  `group_vars/*/secretos.sops.yaml` real, `~/.config/sops/age/*`, tokens de `gh`). Solo se descifra el repo temporal
  de prueba de `preparar_repo` con su clave age de prueba.
- **Prohibido** editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- Motor de pruebas fijo: **bats** (más `shellcheck` y `make islas-validar`). Nada de pytest, Pest ni otro runner.
- Si algo de lo anterior fuera imprescindible para terminar (o falta `cryptography`, `openssl` ≥ 3.4 con
  `-not_before/-not_after`, o `sops`), **no** se rodea: se escribe
  `.superpowers/minimax/registro-tls/bloqueo.md` con la causa y la evidencia, y se detiene esa tarea.

## Diagnóstico

1. El portal exige `verify-full` en producción y se niega a arrancar si no:
   `hefesto-portal/app/Support/Seguridad/ArranqueDeProduccion.php:68`
   (`database.connections.registry.sslmode !== 'verify-full'` → problema de arranque). El valor por omisión en
   producción ya es `verify-full` (`hefesto-portal/config/database.php:46`), pero **no hay `sslrootcert`** en esa
   conexión: libpq buscaría `~/.postgresql/root.crt` de www-data y fallaría igual.
2. El compose de producción del portal **pisa** el valor: `hefesto-portal/docker-compose.prod.yml:74`
   `REGISTRY_SSLMODE: prefer` (en `environment:`, que gana sobre `env_file`). Con eso el arranque falla (punto 1).
   Lo que infra-contabo ponga en `app.env` no sirve hasta que ese compose lea la variable (contrato con
   hefesto-portal, abajo).
3. `REGISTRY_HOST` **es una IP**, no un nombre: `docker-compose.prod.yml:72` del portal la toma de
   `ISLA_CONTROL_POSTGRES_IP`, que el rol islas escribe con `islas_ip_escucha`
   (`roles/islas/templates/app.env.j2:9-16`) = `172.31.251.1` (`roles/islas/defaults/main.yml:66`), puerto
   `islas/control.yml` `puertos.postgres` = 18004. Por lo tanto el certificado del servidor necesita
   **SAN `IP:172.31.251.1`** (libpq ≥ 14 compara SAN iPAddress cuando el host es una IP literal; la imagen del
   portal es `dunglas/frankenphp:1.12.7-php8.5-alpine` → libpq de Alpine, 17+).
4. El registro hoy no tiene TLS posible en ese camino: `hefesto-registro/isla-control/pgproxy/haproxy.cfg:16-33`
   (`mode tcp`, `server db /var/run/postgresql/.s.PGSQL.5432`) cuelga del **socket unix**, y Postgres **no negocia
   SSL por socket unix** (responde `N` al SSLRequest). Comentario explícito «Sin TLS a propósito» en
   `haproxy.cfg:6-8`. `isla-control/db/pg_hba.conf` deja entrar a `portal_reader` como `local ... scram-sha-256`.
5. Secretos como archivos ya existen y sirven tal cual: `secretos_archivos` (`roles/islas/defaults/main.yml:171-200`,
   `roles/islas/tasks/secretos-archivo.yml`): `/var/lib/islas-secretos/<slug>/<consumidor>/<archivo>`, 0400, dueño =
   uid del contenedor en el host; el `.env` lleva `ISLA_SECRETOS`; el compose monta con `secrets: file:` (patrón de
   `docs/plantillas/isla/cloudflared.compose.yml:39`). Restricción de nombres: archivo `^[a-z][a-z0-9_]{0,63}$`
   (sin puntos), VARIABLE `^[A-Z][A-Z0-9_]{0,63}$` (`roles/islas/tasks/validar.yml:529-531`), y cada VARIABLE tiene
   que existir y no estar vacía en `islas_secretos.<slug>` (`validar.yml:580-600`).
6. Escritura en sops sin exponer valores: patrón `printf … | sops set --value-stdin` de `scripts/isla-secretos.sh:139,155`;
   creación de reglas por servidor en `.sops.yaml` (una regla y una clave age por servidor); fixture de tests
   `tests/fixtures/sops.yaml` + `preparar_repo` (`tests/ayudante.bash:24-50`).
7. `community.crypto` 3.0.5 está en `requirements.yml:5` y su `x509_certificate_info` acepta `content:` y
   `valid_at:` → la validación del certificado en `validar.yml` no necesita shell ni openssl.
8. Uids de los consumidores: `control-db` corre `user: "70:70"` (postgres alpine,
   `hefesto-registro/isla-control/docker-compose.prod.yml` servicio `db`); el portal baja a `www-data` = 82:82
   (Alpine) con su-exec (`hefesto-portal/docker/docker-entrypoint.prod.sh:14,62,91`).

## Diseño elegido y por qué

**TLS termina en Postgres; HAProxy queda como passthrough TCP.**

- pgproxy deja el socket y pasa a `server db db:5432` por una red interna nueva (`pgtls`, `internal: true`, solo
  `db` y `pgproxy`). Postgres 17 con `ssl=on` negocia el SSLRequest estándar; HAProxy en `mode tcp` no lo toca. El
  tramo de red portal → 172.31.251.1:18004 → pgproxy → db va cifrado y verificado de punta a punta (verify-full lo
  hace libpq contra el certificado que presenta **Postgres**).
- Descartado: HAProxy terminando TLS. HAProxy no implementa el SSLRequest de Postgres; solo podría terminar TLS
  directo (`sslnegotiation=direct`, libpq ≥ 17 + ALPN `postgresql`), y Laravel `PostgresConnector` no pasa
  `sslnegotiation` al DSN. Exigiría un hack en el portal y dependería de la versión de libpq. Más piezas, no menos.
- Descartado: certificado autofirmado anclado. Rotar el certificado obligaría a cambiar portal y control a la vez
  (corte). Con CA propia, rotar el certificado del servidor no toca al portal.
- CA por servidor (`pki/<servidor>/registro-tls-ca.sops.yaml`), EC P-256, 10 años, `CA:TRUE,pathlen:0`. Su clave
  vive **solo** en ese archivo sops, fuera de `group_vars/` → el plugin de vars de sops nunca la carga en Ansible y
  ningún apply la ve («offline» respecto del despliegue). Certificado de servidor EC P-256, 365 días (máx. 397),
  SAN `IP:<islas_ip_escucha>`, `extendedKeyUsage=serverAuth`, `CA:FALSE`.
- Entrega: certificado y clave del servidor → `islas_secretos.control.REGISTRO_TLS_CERT` / `REGISTRO_TLS_CLAVE`
  → `secretos_archivos.db` (uid 70) → `/run/secrets/registro_tls_cert` y `/run/secrets/registro_tls_clave` en
  `control-db`. CA pública → `islas_secretos.portal.REGISTRO_TLS_CA` → `secretos_archivos.app` (uid 82) →
  `/run/secrets/registro_ca` en app, worker y scheduler del portal; `REGISTRY_SSLROOTCERT=/run/secrets/registro_ca`
  y `REGISTRY_SSLMODE=verify-full` en `islas/portal.yml` `env`.
- 0400 en el host (lo pone el rol; Postgres acepta ≤ 0600 si el dueño es su uid). Los temporales de generación,
  0600 en un directorio 0700 en tmpfs (`/dev/shm`), borrados al salir (trap).
- Fail-closed en cada apply: `validar.yml` comprueba SAN = `islas_ip_escucha`, vigencia, firma de la CA (AKI = SKI)
  y que todo lector del puerto `postgres` de control traiga CA + verify-full; avisa (sin fallar) a ≤ 30 días.
- Rotación: `make registro-tls-emitir REEMPLAZAR=1` + apply + **recrear** `control-db` (los `secrets: file:` son
  bind mounts de archivo: el rol reemplaza el archivo con rename y el contenedor seguiría viendo el inodo viejo).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Es un script de shell con tres subcomandos y unas aserciones de Ansible; un `case` y
funciones bastan, igual que `scripts/isla-secretos.sh`. Cualquier patrón GoF sería ceremonia.

## Tarea 1 — `registro-tls.sh ca`: CA propia, clave solo en sops fuera de group_vars

Archivos:
- Nuevo `scripts/registro-tls.sh` (ejecutable, `set -euo pipefail`, `RAIZ="${INFRA_REPO:-…}"`, `source
  "$RAIZ/scripts/servidor.sh"`, `umask 077`). Subcomandos: `ca [--reemplazar]`, `emitir [--reemplazar] [--ip IPv4]
  [--dias N]`, `revisar [--archivo PEM] [--ip IPv4]` (esta tarea implementa `ca` y el esqueleto; las otras salen con
  «error: subcomando no implementado» hasta su tarea).
- Directorio temporal: `tmp=$(mktemp -d "${REGISTRO_TLS_TMP:-/dev/shm}/registro-tls.XXXXXX")`, `trap 'rm -rf -- "$tmp"' EXIT`.
- `ca`:
  - Destino `PKI_REL="pki/$SERVIDOR/registro-tls-ca.sops.yaml"`. Si existe y no hay `--reemplazar`: imprime
    `CA del registro ($SERVIDOR): ya existe en $PKI_REL; no se cambió nada (--reemplazar para rotarla).` y sale 0.
  - `openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$tmp/ca.key"`
  - `openssl req -x509 -new -key "$tmp/ca.key" -sha256 -days 3650 -subj "/O=Hefesto/CN=Hefesto registro CA $SERVIDOR"
    -addext "basicConstraints=critical,CA:TRUE,pathlen:0" -addext "keyUsage=critical,keyCertSign,cRLSign"
    -addext "subjectKeyIdentifier=hash" -out "$tmp/ca.crt"`
  - `jq -n --rawfile clave "$tmp/ca.key" --rawfile cert "$tmp/ca.crt" '{registro_tls_ca:{clave:$clave,cert:$cert}}'
    > "$tmp/ca.json"`; `mkdir -p "$RAIZ/pki/$SERVIDOR"`; `(cd "$RAIZ" && sops encrypt --filename-override "$PKI_REL"
    --input-type json --output-type yaml "$tmp/ca.json") > "$RAIZ/$PKI_REL.nuevo"` y `mv` (nunca deja un archivo a
    medias).
  - CA pública al portal: `jq -Rs . < "$tmp/ca.crt" | (cd "$RAIZ" && sops set --value-stdin "$SECRETOS_REL"
    '["islas_secretos"]["portal"]["REGISTRO_TLS_CA"]')`.
  - Mensaje final fijo: `CA del registro ($SERVIDOR): creada en $PKI_REL (cifrada; la clave no se muestra). CA pública
    cargada en islas_secretos.portal.REGISTRO_TLS_CA. Siguiente: make registro-tls-emitir.` Con `--reemplazar`
    agrega: `La CA cambió: emitir de nuevo el certificado (make registro-tls-emitir REEMPLAZAR=1) antes del apply.`
- `.sops.yaml`: la regla de contabo suma `|pki/contabo/[^/]+\.sops\.yaml` y la de ensayo `|pki/ensayo/[^/]+\.sops\.yaml`
  dentro del mismo grupo de `path_regex` (misma clave age por servidor). Igual en `tests/fixtures/sops.yaml`.
- `Makefile`: `registro-tls-ca`, `registro-tls-emitir`, `registro-tls-revisar` (agregar a `.PHONY` línea 50):
  `scripts/registro-tls.sh ca $(if $(filter 1,$(REEMPLAZAR)),--reemplazar )`, ídem `emitir`, y `revisar`.
  `SERVIDOR` se hereda del entorno como en el resto.

Test nuevo `tests/registro-tls-ayudante.bash` (lo cargan los tres bats de las tareas 1–3):

```bash
# Ayudante de los tests de registro-tls: repo temporal con sops real (clave age de prueba, preparar_repo) y openssl y
# sops envueltos para registrar su argv separado por NUL (un registro termina en NUL NUL).
preparar_registro_tls() {
  preparar_repo
  mkdir -p "$REPO/roles/islas/defaults"
  cp "$RAIZ/roles/islas/defaults/main.yml" "$REPO/roles/islas/defaults/main.yml"
  ENVOLTURAS="$BATS_TEST_TMPDIR/envolturas"
  ARGV_LOG="$BATS_TEST_TMPDIR/argv.log"
  MODOS_LOG="$BATS_TEST_TMPDIR/modos.log"
  mkdir -p "$ENVOLTURAS" "$BATS_TEST_TMPDIR/shm"
  : > "$ARGV_LOG"
  : > "$MODOS_LOG"
  local cmd real
  for cmd in openssl sops; do
    real=$(command -v "$cmd")
    cat > "$ENVOLTURAS/$cmd" <<EOF
#!/usr/bin/env bash
{ printf '%s\0' "$cmd" "\$@"; printf '\0'; } >> "$ARGV_LOG"
"$real" "\$@"
rc=\$?
prev=""
for a in "\$@"; do
  if [[ \$prev == -out || \$prev == -keyout ]] && [[ -f \$a ]]; then
    printf '%s %s\n' "\$(stat -c %a "\$a")" "\$a" >> "$MODOS_LOG"
  fi
  prev=\$a
done
exit \$rc
EOF
    chmod +x "$ENVOLTURAS/$cmd"
  done
  export PATH="$ENVOLTURAS:$PATH"
  export REGISTRO_TLS_TMP="$BATS_TEST_TMPDIR/shm"
  IP_ESCUCHA=$(python3 -I -c 'import sys,yaml; print(yaml.safe_load(open(sys.argv[1]))["islas_ip_escucha"])' \
    "$RAIZ/roles/islas/defaults/main.yml")
  export IP_ESCUCHA
}

# descifrar <archivo relativo a REPO> <ruta sops>: valor en claro (SOLO el repo temporal de prueba).
descifrar() {
  (cd "$REPO" && sops decrypt --extract "$2" "$1")
}

# sin_claves_expuestas <salida>: ni el argv registrado ni la salida traen material de clave privada.
sin_claves_expuestas() {
  ! grep -aq 'PRIVATE KEY' "$ARGV_LOG"
  ! grep -aqE 'MH[cQ]CA|MIG[HE]AgEA' "$ARGV_LOG"   # cuerpo DER/base64 típico de una clave EC
  ! grep -q 'PRIVATE KEY' <<<"$1"
  ! grep -qE 'MH[cQ]CA|MIG[HE]AgEA' <<<"$1"
}

# temporales_0600: todo archivo que openssl escribió tenía 0600 y el directorio temporal ya no existe.
temporales_0600() {
  [ -s "$MODOS_LOG" ]
  ! grep -qv '^600 ' "$MODOS_LOG"
  [ -z "$(ls -A "$REGISTRO_TLS_TMP")" ]
}
```

Test nuevo `tests/registro-tls-ca.bats`:

```bash
#!/usr/bin/env bats
# make registro-tls-ca (plan registro-tls, tarea 1): CA propia del registro con la clave SOLO en
# pki/<servidor>/registro-tls-ca.sops.yaml (fuera de group_vars: ningún apply la carga) y la CA pública en
# islas_secretos.portal.REGISTRO_TLS_CA. Ninguna clave privada en argv ni en la salida; temporales 0600.
bats_require_minimum_version 1.5.0
load ayudante
load registro-tls-ayudante

setup() {
  preparar_registro_tls
}

@test "ca crea la CA cifrada en pki/contabo y no expone la clave" {
  run "$REPO/scripts/registro-tls.sh" ca
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *"CA del registro (contabo): creada en pki/contabo/registro-tls-ca.sops.yaml"* ]]
  [ -f "$REPO/pki/contabo/registro-tls-ca.sops.yaml" ]
  ! grep -q 'PRIVATE KEY' "$REPO/pki/contabo/registro-tls-ca.sops.yaml"
  grep -q 'ENC\[AES256_GCM' "$REPO/pki/contabo/registro-tls-ca.sops.yaml"
  sin_claves_expuestas "$output"
  temporales_0600
}

@test "la clave y el certificado de la CA se recuperan con sops y son una CA EC P-256 de 10 años" {
  "$REPO/scripts/registro-tls.sh" ca
  descifrar pki/contabo/registro-tls-ca.sops.yaml '["registro_tls_ca"]["clave"]' > "$BATS_TEST_TMPDIR/ca.key"
  descifrar pki/contabo/registro-tls-ca.sops.yaml '["registro_tls_ca"]["cert"]' > "$BATS_TEST_TMPDIR/ca.crt"
  grep -q 'BEGIN PRIVATE KEY' "$BATS_TEST_TMPDIR/ca.key"
  run openssl x509 -in "$BATS_TEST_TMPDIR/ca.crt" -noout -text
  [[ "$output" == *"CA:TRUE, pathlen:0"* ]]
  [[ "$output" == *"Certificate Sign, CRL Sign"* ]]
  [[ "$output" == *"prime256v1"* || "$output" == *"P-256"* ]]
  openssl x509 -in "$BATS_TEST_TMPDIR/ca.crt" -noout -checkend $((3640 * 86400))
  # La clave corresponde al certificado.
  [ "$(openssl pkey -in "$BATS_TEST_TMPDIR/ca.key" -pubout)" = "$(openssl x509 -in "$BATS_TEST_TMPDIR/ca.crt" -noout -pubkey)" ]
}

@test "la CA pública queda en islas_secretos.portal.REGISTRO_TLS_CA y es el mismo certificado" {
  "$REPO/scripts/registro-tls.sh" ca
  descifrar group_vars/contabo/secretos.sops.yaml '["islas_secretos"]["portal"]["REGISTRO_TLS_CA"]' \
    > "$BATS_TEST_TMPDIR/portal-ca.crt"
  descifrar pki/contabo/registro-tls-ca.sops.yaml '["registro_tls_ca"]["cert"]' > "$BATS_TEST_TMPDIR/ca.crt"
  cmp "$BATS_TEST_TMPDIR/portal-ca.crt" "$BATS_TEST_TMPDIR/ca.crt"
  ! grep -q 'PRIVATE KEY' "$BATS_TEST_TMPDIR/portal-ca.crt"
}

@test "ca es idempotente: la segunda vez no cambia nada" {
  "$REPO/scripts/registro-tls.sh" ca
  local antes
  antes=$(sha256sum "$REPO/pki/contabo/registro-tls-ca.sops.yaml")
  run "$REPO/scripts/registro-tls.sh" ca
  [ "$status" -eq 0 ]
  [[ "$output" == *"ya existe"*"no se cambió nada"* ]]
  [ "$(sha256sum "$REPO/pki/contabo/registro-tls-ca.sops.yaml")" = "$antes" ]
}

@test "ca --reemplazar rota la CA y pide reemitir el certificado" {
  "$REPO/scripts/registro-tls.sh" ca
  descifrar pki/contabo/registro-tls-ca.sops.yaml '["registro_tls_ca"]["cert"]' > "$BATS_TEST_TMPDIR/vieja.crt"
  run "$REPO/scripts/registro-tls.sh" ca --reemplazar
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *"make registro-tls-emitir REEMPLAZAR=1"* ]]
  descifrar pki/contabo/registro-tls-ca.sops.yaml '["registro_tls_ca"]["cert"]' > "$BATS_TEST_TMPDIR/nueva.crt"
  ! cmp -s "$BATS_TEST_TMPDIR/vieja.crt" "$BATS_TEST_TMPDIR/nueva.crt"
  sin_claves_expuestas "$output"
}

@test "sops recibe los valores por stdin: --value-stdin en argv y ningún PEM" {
  "$REPO/scripts/registro-tls.sh" ca
  tr '\0' '\n' < "$ARGV_LOG" | grep -qx -- '--value-stdin'
  ! grep -aq 'BEGIN' "$ARGV_LOG"
}

@test "la clave de la CA no la carga ningún playbook, rol ni group_vars" {
  run grep -rnE 'registro-tls-ca|registro_tls_ca' "$RAIZ/roles" "$RAIZ/playbooks" "$RAIZ/group_vars" \
    "$RAIZ/ansible.cfg" "$RAIZ/inventario"
  [ "$status" -eq 1 ]
}

@test ".sops.yaml cifra pki/<servidor>/ con la clave de ese servidor y con ninguna otra" {
  grep -E '^[[:space:]]*- path_regex:' "$RAIZ/.sops.yaml" | grep 'group_vars/contabo/secretos' | grep -qF 'pki/contabo/'
  grep -E '^[[:space:]]*- path_regex:' "$RAIZ/.sops.yaml" | grep 'group_vars/ensayo/secretos' | grep -qF 'pki/ensayo/'
  ! grep -E '^[[:space:]]*- path_regex:' "$RAIZ/.sops.yaml" | grep 'group_vars/contabo/secretos' | grep -qF 'pki/ensayo/'
}

@test "make registro-tls-ca llama al script y pasa REEMPLAZAR=1 como --reemplazar" {
  run make -n registro-tls-ca
  [ "$status" -eq 0 ]
  [[ "$output" == *"scripts/registro-tls.sh ca"* ]]
  run make -n registro-tls-ca REEMPLAZAR=1
  [[ "$output" == *"scripts/registro-tls.sh ca --reemplazar"* ]]
}
```

Verificación:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls 1 '~/bin/carga-segura registro-tls-t1 -- bats tests/registro-tls-ca.bats tests/sops-estructura.bats tests/multi-servidor.bats && shellcheck scripts/registro-tls.sh'`

## Tarea 2 — `registro-tls.sh emitir`: certificado del servidor con SAN = islas_ip_escucha

- IP: `--ip` si viene (validar `^([0-9]{1,3}\.){3}[0-9]{1,3}$` y cada octeto ≤ 255); si no, `islas_ip_escucha` de
  `group_vars/$SERVIDOR/*.yml` si alguno la define, si no de `roles/islas/defaults/main.yml` (leída con
  `python3 -I` + yaml). Sin IP válida → `error: islas_ip_escucha no encontrada o inválida` y sale 1.
- `--dias` por omisión 365; fuera de 1..397 → error.
- Sin CA (`pki/$SERVIDOR/registro-tls-ca.sops.yaml` ausente) → `error: falta la CA del registro: make registro-tls-ca`
  y sale 1 sin tocar sops.
- Si `islas_secretos.control.REGISTRO_TLS_CERT` ya existe y no hay `--reemplazar` → mensaje «ya existe; no se cambió
  nada (--reemplazar para rotarlo)» y sale 0 (nombres de claves con `sops decrypt --extract … --output-type json |
  jq -r 'keys[]'`, como `isla-secretos.sh:121`; nunca valores).
- CA a temporales: `(cd "$RAIZ" && sops decrypt --extract '["registro_tls_ca"]["clave"]' "$PKI_REL") > "$tmp/ca.key"`
  (umask 077 → 0600), ídem `cert` a `$tmp/ca.crt`.
- `openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$tmp/servidor.key"`
- `openssl req -new -key "$tmp/servidor.key" -subj "/O=Hefesto/CN=registro control $SERVIDOR" -out "$tmp/servidor.csr"`
- Extensiones en archivo `$tmp/ext.cnf`: `basicConstraints=critical,CA:FALSE`,
  `keyUsage=critical,digitalSignature`, `extendedKeyUsage=serverAuth`, `subjectAltName=IP:$ip`,
  `authorityKeyIdentifier=keyid`, `subjectKeyIdentifier=hash`.
- `openssl x509 -req -in "$tmp/servidor.csr" -CA "$tmp/ca.crt" -CAkey "$tmp/ca.key" -CAcreateserial
  -CAserial "$tmp/ca.srl" -days "$dias" -sha256 -extfile "$tmp/ext.cnf" -out "$tmp/servidor.crt"`
- `openssl verify -CAfile "$tmp/ca.crt" "$tmp/servidor.crt"` tiene que salir 0 antes de escribir sops.
- `jq -Rs . < "$tmp/servidor.crt" | sops set --value-stdin "$SECRETOS_REL" '["islas_secretos"]["control"]["REGISTRO_TLS_CERT"]'`
  y `jq -Rs . < "$tmp/servidor.key" | … ["REGISTRO_TLS_CLAVE"]`.
- Mensaje: `Certificado del registro ($SERVIDOR): emitido para IP $ip, vence <notAfter>. Cargado en
  islas_secretos.control.REGISTRO_TLS_CERT y REGISTRO_TLS_CLAVE (cifrados; la clave no se muestra). Siguiente: make
  apply y recrear control-db.`

Test nuevo `tests/registro-tls-emitir.bats`:

```bash
#!/usr/bin/env bats
# make registro-tls-emitir (plan registro-tls, tarea 2): certificado del servidor de la isla control firmado por la CA
# del registro, SAN = IP de escucha de las islas (REGISTRY_HOST del portal), clave y certificado a sops por stdin.
bats_require_minimum_version 1.5.0
load ayudante
load registro-tls-ayudante

setup() {
  preparar_registro_tls
  "$REPO/scripts/registro-tls.sh" ca > /dev/null
  : > "$ARGV_LOG"
  : > "$MODOS_LOG"
}

servidor() {
  descifrar group_vars/contabo/secretos.sops.yaml '["islas_secretos"]["control"]["REGISTRO_TLS_CERT"]' \
    > "$BATS_TEST_TMPDIR/servidor.crt"
  descifrar group_vars/contabo/secretos.sops.yaml '["islas_secretos"]["control"]["REGISTRO_TLS_CLAVE"]' \
    > "$BATS_TEST_TMPDIR/servidor.key"
  descifrar pki/contabo/registro-tls-ca.sops.yaml '["registro_tls_ca"]["cert"]' > "$BATS_TEST_TMPDIR/ca.crt"
}

@test "emitir carga certificado y clave en islas_secretos.control sin exponer la clave" {
  run "$REPO/scripts/registro-tls.sh" emitir
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *"emitido para IP $IP_ESCUCHA"* ]]
  sin_claves_expuestas "$output"
  temporales_0600
  servidor
  grep -q 'BEGIN PRIVATE KEY' "$BATS_TEST_TMPDIR/servidor.key"
  [ "$(openssl pkey -in "$BATS_TEST_TMPDIR/servidor.key" -pubout)" = \
    "$(openssl x509 -in "$BATS_TEST_TMPDIR/servidor.crt" -noout -pubkey)" ]
}

@test "el SAN es exactamente la IP de escucha de las islas (172.31.251.1) y nada más" {
  [ "$IP_ESCUCHA" = "172.31.251.1" ]
  "$REPO/scripts/registro-tls.sh" emitir
  servidor
  openssl x509 -in "$BATS_TEST_TMPDIR/servidor.crt" -noout -checkip "$IP_ESCUCHA" | grep -q 'does match'
  run openssl x509 -in "$BATS_TEST_TMPDIR/servidor.crt" -noout -ext subjectAltName
  [ "$(grep -c 'IP Address' <<<"$output")" -eq 1 ]
  ! grep -q 'DNS:' <<<"$output"
  openssl x509 -in "$BATS_TEST_TMPDIR/servidor.crt" -noout -checkip 10.0.0.1 | grep -q 'does NOT match'
}

@test "lo firma la CA del registro, es de servidor y no es CA" {
  "$REPO/scripts/registro-tls.sh" emitir
  servidor
  openssl verify -CAfile "$BATS_TEST_TMPDIR/ca.crt" "$BATS_TEST_TMPDIR/servidor.crt"
  run openssl x509 -in "$BATS_TEST_TMPDIR/servidor.crt" -noout -text
  [[ "$output" == *"CA:FALSE"* ]]
  [[ "$output" == *"TLS Web Server Authentication"* ]]
}

@test "vence en 365 días por omisión y --dias fuera de 1..397 se rechaza" {
  "$REPO/scripts/registro-tls.sh" emitir
  servidor
  openssl x509 -in "$BATS_TEST_TMPDIR/servidor.crt" -noout -checkend $((364 * 86400))
  ! openssl x509 -in "$BATS_TEST_TMPDIR/servidor.crt" -noout -checkend $((366 * 86400))
  run "$REPO/scripts/registro-tls.sh" emitir --reemplazar --dias 398
  [ "$status" -ne 0 ]
  run "$REPO/scripts/registro-tls.sh" emitir --reemplazar --dias 0
  [ "$status" -ne 0 ]
}

@test "--ip cambia el SAN y una IP inválida se rechaza sin tocar sops" {
  run "$REPO/scripts/registro-tls.sh" emitir --ip 10.77.0.9
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  servidor
  openssl x509 -in "$BATS_TEST_TMPDIR/servidor.crt" -noout -checkip 10.77.0.9 | grep -q 'does match'
  local antes
  antes=$(sha256sum "$REPO/group_vars/contabo/secretos.sops.yaml")
  run "$REPO/scripts/registro-tls.sh" emitir --reemplazar --ip 300.1.1.1
  [ "$status" -ne 0 ]
  [ "$(sha256sum "$REPO/group_vars/contabo/secretos.sops.yaml")" = "$antes" ]
}

@test "sin CA falla con instrucción y no escribe nada" {
  rm "$REPO/pki/contabo/registro-tls-ca.sops.yaml"
  local antes
  antes=$(sha256sum "$REPO/group_vars/contabo/secretos.sops.yaml")
  run "$REPO/scripts/registro-tls.sh" emitir
  [ "$status" -eq 1 ]
  [[ "$output" == *"make registro-tls-ca"* ]]
  [ "$(sha256sum "$REPO/group_vars/contabo/secretos.sops.yaml")" = "$antes" ]
}

@test "es idempotente y --reemplazar rota la clave" {
  "$REPO/scripts/registro-tls.sh" emitir
  servidor
  cp "$BATS_TEST_TMPDIR/servidor.key" "$BATS_TEST_TMPDIR/vieja.key"
  run "$REPO/scripts/registro-tls.sh" emitir
  [[ "$output" == *"no se cambió nada"* ]]
  run "$REPO/scripts/registro-tls.sh" emitir --reemplazar
  [ "$status" -eq 0 ]
  servidor
  ! cmp -s "$BATS_TEST_TMPDIR/vieja.key" "$BATS_TEST_TMPDIR/servidor.key"
  sin_claves_expuestas "$output"
}

@test "make registro-tls-emitir llama al script" {
  run make -n registro-tls-emitir REEMPLAZAR=1
  [ "$status" -eq 0 ]
  [[ "$output" == *"scripts/registro-tls.sh emitir --reemplazar"* ]]
}
```

Verificación:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls 2 '~/bin/carga-segura registro-tls-t2 -- bats tests/registro-tls-ca.bats tests/registro-tls-emitir.bats && shellcheck scripts/registro-tls.sh'`

## Tarea 3 — `registro-tls.sh revisar`: vigencia, SAN, firma y aviso a 30 días

- Fuente: `--archivo PEM` o, sin él, `islas_secretos.control.REGISTRO_TLS_CERT` de sops (es público; igual va a un
  temporal 0600). CA: `registro_tls_ca.cert` del archivo pki; si no existe, `islas_secretos.portal.REGISTRO_TLS_CA`.
  Con `--archivo`, CA opcional `--ca PEM`.
- IP: igual que `emitir`.
- Salidas (texto fijo, una línea):
  - 0 `OK: certificado del registro válido hasta <notAfter>, SAN IP <ip>, firmado por la CA del registro.`
  - 3 `AVISO: el certificado del registro vence el <notAfter> (en 30 días o menos): rotarlo con make registro-tls-emitir REEMPLAZAR=1.`
  - 1 `ERROR: el certificado del registro está vencido (<notAfter>).` / `ERROR: el SAN no cubre <ip>.` /
    `ERROR: el certificado no lo firmó la CA del registro.` / `ERROR: falta el certificado del registro.`
  - Orden de chequeo: falta → firma → SAN → vencido → aviso (`-checkend 0`, luego `-checkend 2592000`).

Test nuevo `tests/registro-tls-revisar.bats`:

```bash
#!/usr/bin/env bats
# make registro-tls-revisar (plan registro-tls, tarea 3): el certificado del registro sirve para verify-full desde el
# portal (SAN = IP de escucha, firmado por la CA) y avisa a 30 días del vencimiento.
bats_require_minimum_version 1.5.0
load ayudante
load registro-tls-ayudante

setup() {
  preparar_registro_tls
  D="$BATS_TEST_TMPDIR/pki"
  mkdir -p "$D"
  openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$D/ca.key" 2>/dev/null
  openssl req -x509 -new -key "$D/ca.key" -days 3650 -subj /CN=ca-prueba -out "$D/ca.crt" \
    -addext "basicConstraints=critical,CA:TRUE" 2>/dev/null
  openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$D/otra.key" 2>/dev/null
  openssl req -x509 -new -key "$D/otra.key" -days 3650 -subj /CN=otra-ca -out "$D/otra.crt" \
    -addext "basicConstraints=critical,CA:TRUE" 2>/dev/null
}

# cert <nombre> <ip> <not_before> <not_after> [clave CA] [cert CA]
cert() {
  openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$D/$1.key" 2>/dev/null
  openssl req -new -key "$D/$1.key" -subj /CN=registro -out "$D/$1.csr" 2>/dev/null
  printf 'subjectAltName=IP:%s\nextendedKeyUsage=serverAuth\n' "$2" > "$D/$1.ext"
  openssl x509 -req -in "$D/$1.csr" -CA "${6:-$D/ca.crt}" -CAkey "${5:-$D/ca.key}" -CAcreateserial \
    -not_before "$3" -not_after "$4" -extfile "$D/$1.ext" -out "$D/$1.crt" 2>/dev/null
}

fecha() { date -u -d "$1" +%Y%m%d%H%M%SZ; }

@test "vigente por más de 30 días, SAN correcto y firmado: OK y sale 0" {
  cert bueno "$IP_ESCUCHA" "$(fecha '-1 day')" "$(fecha '+200 days')"
  run "$REPO/scripts/registro-tls.sh" revisar --archivo "$D/bueno.crt" --ca "$D/ca.crt"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == OK:*"SAN IP $IP_ESCUCHA"* ]]
}

@test "vence en 10 días: AVISO con la instrucción de rotar y sale 3" {
  cert pronto "$IP_ESCUCHA" "$(fecha '-300 days')" "$(fecha '+10 days')"
  run "$REPO/scripts/registro-tls.sh" revisar --archivo "$D/pronto.crt" --ca "$D/ca.crt"
  [ "$status" -eq 3 ]
  [[ "$output" == AVISO:*"make registro-tls-emitir REEMPLAZAR=1"* ]]
}

@test "vence en 31 días: todavía OK" {
  cert justo "$IP_ESCUCHA" "$(fecha '-300 days')" "$(fecha '+31 days')"
  run "$REPO/scripts/registro-tls.sh" revisar --archivo "$D/justo.crt" --ca "$D/ca.crt"
  [ "$status" -eq 0 ]
}

@test "vencido: ERROR y sale 1" {
  cert vencido "$IP_ESCUCHA" 20250101000000Z 20250201000000Z
  run "$REPO/scripts/registro-tls.sh" revisar --archivo "$D/vencido.crt" --ca "$D/ca.crt"
  [ "$status" -eq 1 ]
  [[ "$output" == "ERROR: el certificado del registro está vencido"* ]]
}

@test "SAN de otra IP: ERROR y sale 1" {
  cert otra_ip 10.1.2.3 "$(fecha '-1 day')" "$(fecha '+200 days')"
  run "$REPO/scripts/registro-tls.sh" revisar --archivo "$D/otra_ip.crt" --ca "$D/ca.crt"
  [ "$status" -eq 1 ]
  [[ "$output" == "ERROR: el SAN no cubre $IP_ESCUCHA"* ]]
}

@test "firmado por otra CA: ERROR y sale 1" {
  cert ajeno "$IP_ESCUCHA" "$(fecha '-1 day')" "$(fecha '+200 days')" "$D/otra.key" "$D/otra.crt"
  run "$REPO/scripts/registro-tls.sh" revisar --archivo "$D/ajeno.crt" --ca "$D/ca.crt"
  [ "$status" -eq 1 ]
  [[ "$output" == "ERROR: el certificado no lo firmó la CA del registro"* ]]
}

@test "sin argumentos revisa lo que quedó en sops tras ca + emitir" {
  "$REPO/scripts/registro-tls.sh" ca > /dev/null
  "$REPO/scripts/registro-tls.sh" emitir > /dev/null
  : > "$ARGV_LOG"
  run "$REPO/scripts/registro-tls.sh" revisar
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == OK:* ]]
  sin_claves_expuestas "$output"
}

@test "sin certificado en sops: ERROR y sale 1" {
  run "$REPO/scripts/registro-tls.sh" revisar
  [ "$status" -eq 1 ]
  [[ "$output" == "ERROR: falta el certificado del registro"* ]]
}

@test "make registro-tls-revisar llama al script" {
  run make -n registro-tls-revisar
  [ "$status" -eq 0 ]
  [[ "$output" == *"scripts/registro-tls.sh revisar"* ]]
}
```

Verificación:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls 3 '~/bin/carga-segura registro-tls-t3 -- bats tests/registro-tls-ca.bats tests/registro-tls-emitir.bats tests/registro-tls-revisar.bats && shellcheck scripts/registro-tls.sh'`

## Tarea 4 — Entrega a control y portal, env del portal y validación fail-closed en cada apply

Archivos:
- `islas/control.yml`: agregar
  ```yaml
  # TLS del registro (plan registro-tls): Postgres termina TLS y el portal verifica (verify-full) contra la CA del
  # registro. Certificado y clave salen de sops (make registro-tls-emitir) y llegan como archivos del uid 70 (postgres).
  secretos_archivos:
    db: {uid: 70, gid: 70, archivos: {tls_cert: REGISTRO_TLS_CERT, tls_clave: REGISTRO_TLS_CLAVE}}
  ```
  y corregir el comentario de cabecera (pgproxy ya no va al socket: TCP interno hacia `db` con TLS).
- `islas/portal.yml`: en `env` agregar `REGISTRY_SSLMODE: verify-full` y `REGISTRY_SSLROOTCERT: /run/secrets/registro_ca`
  (con comentario: el compose del portal los toma de acá, contrato con hefesto-portal); y
  ```yaml
  secretos_archivos:
    app: {uid: 82, gid: 82, archivos: {registro_ca: REGISTRO_TLS_CA}}
  ```
- `roles/islas/tasks/validar.yml`, al final, tres tareas nuevas (nombres exactos):
  1. `Exigir TLS verificable a los lectores del registro`: para cada isla `d` cuyo `secretos_archivos` nombra
     `REGISTRO_TLS_CERT`, cada isla `o` en `d.acceso` con `postgres` en su lista tiene que traer
     `o.env.REGISTRY_SSLMODE == 'verify-full'`, `o.env.REGISTRY_SSLROOTCERT == '/run/secrets/registro_ca'` y
     `o.secretos_archivos.app.archivos.registro_ca == 'REGISTRO_TLS_CA'`. Mensaje fijo:
     `Isla <o>: lee el registro de <d> (acceso postgres) y le falta REGISTRY_SSLMODE=verify-full,
     REGISTRY_SSLROOTCERT=/run/secrets/registro_ca o secretos_archivos.app.registro_ca: REGISTRO_TLS_CA.`
     A la inversa: si `d` no declara `REGISTRO_TLS_CERT`, no exige nada (islas sin registro siguen igual).
  2. `Revisar el certificado del registro (SAN, vigencia, CA)`: `community.crypto.x509_certificate_info` con
     `content: "{{ islas_secretos[d.slug].REGISTRO_TLS_CERT }}"`, `valid_at: {ahora: '+0s', aviso: '+30d'}`, y otra
     llamada igual para la CA (`islas_secretos[o.slug].REGISTRO_TLS_CA` del primer lector). `delegate_to: localhost`,
     `become: false`, `run_once: true`. Después `ansible.builtin.assert` (quiet) con:
     `'IP:' ~ islas_ip_escucha in cert.subject_alt_name`, `cert.valid_at.ahora`,
     `cert.authority_key_identifier == ca.subject_key_identifier`, `ca.basic_constraints` contiene `CA:TRUE`,
     `ca.valid_at.ahora`. Mensajes fijos (solo nombres y fechas, nunca contenido):
     `Registro (isla <d>): el certificado no cubre IP:<ip> (REGISTRY_HOST del portal): make registro-tls-emitir REEMPLAZAR=1.`
     / `… está vencido (<not_after>) …` / `… no lo firmó la CA que recibe el portal (REGISTRO_TLS_CA) …`.
  3. `Avisar si el certificado del registro vence en 30 días`: `ansible.builtin.debug` con
     `msg: "AVISO: el certificado del registro vence el <not_after>: make registro-tls-emitir REEMPLAZAR=1."` cuando
     `not cert.valid_at.aviso` (no falla el apply).
- `README.md`: sección «Registro: TLS verify-full (plan registro-tls)» con el orden de despliegue (ver «Lo que corre
  César» abajo), la rotación (emitir + apply + `docker compose up -d --force-recreate db pgproxy` en control porque
  los secretos de archivo son bind mounts del inodo viejo) y la rotación de CA (ca --reemplazar → emitir
  --reemplazar → apply → recrear control-db **y** los tres servicios del portal).

Test nuevo `tests/registro-tls-islas.bats`:

```bash
#!/usr/bin/env bats
# Entrega del TLS del registro (plan registro-tls, tarea 4): control recibe certificado y clave (uid 70, 0400), el
# portal recibe la CA (uid 82) y verify-full + SSLROOTCERT en su .env; validar.yml falla cerrado si el SAN no cubre la
# IP de escucha, si el certificado venció o no lo firmó la CA, y avisa a 30 días.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/islas"
RELLENO=$(printf 'x%.0s' {1..24})

setup() {
  D="$BATS_TEST_TMPDIR/pki"
  mkdir -p "$D"
  IP=$(python3 -I -c 'import sys,yaml; print(yaml.safe_load(open(sys.argv[1]))["islas_ip_escucha"])' "$R/defaults/main.yml")
  ca ca
  ca otra
  CONTROL=$(python3 -I -c 'import json,sys,yaml; print(json.dumps(yaml.safe_load(open(sys.argv[1]))))' "$RAIZ/islas/control.yml")
  PORTAL=$(python3 -I -c 'import json,sys,yaml; print(json.dumps(yaml.safe_load(open(sys.argv[1]))))' "$RAIZ/islas/portal.yml")
}

ca() {
  openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$D/$1.key" 2>/dev/null
  openssl req -x509 -new -key "$D/$1.key" -days 3650 -subj "/CN=$1" -out "$D/$1.crt" \
    -addext "basicConstraints=critical,CA:TRUE,pathlen:0" -addext "subjectKeyIdentifier=hash" 2>/dev/null
}

# servidor <nombre> <ip> <not_before> <not_after> [ca]
servidor() {
  local c=${5:-ca}
  openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$D/$1.key" 2>/dev/null
  openssl req -new -key "$D/$1.key" -subj /CN=registro -out "$D/$1.csr" 2>/dev/null
  printf 'subjectAltName=IP:%s\nauthorityKeyIdentifier=keyid\nbasicConstraints=critical,CA:FALSE\n' "$2" > "$D/$1.ext"
  openssl x509 -req -in "$D/$1.csr" -CA "$D/$c.crt" -CAkey "$D/$c.key" -CAcreateserial \
    -not_before "$3" -not_after "$4" -extfile "$D/$1.ext" -out "$D/$1.crt" 2>/dev/null
}

fecha() { date -u -d "$1" +%Y%m%d%H%M%SZ; }

# secretos <cert del servidor>: islas_secretos de relleno para control y portal con el TLS real de prueba.
secretos() {
  python3 -I - "$R/defaults/main.yml" "$CONTROL" "$PORTAL" "$D/$1.crt" "$D/$1.key" "$D/ca.crt" <<'PY'
import json, sys, yaml
req = yaml.safe_load(open(sys.argv[1]))['islas_secretos_requeridos']
r = {}
for i in (json.loads(sys.argv[2]), json.loads(sys.argv[3])):
    n = set(i.get('secretos_requeridos', req))
    for d in i.get('secretos_archivos', {}).values():
        n |= set(d['archivos'].values())
    r[i['slug']] = {k: 'relleno' + 'x' * 24 for k in sorted(n)}
r['control']['REGISTRO_TLS_CERT'] = open(sys.argv[4]).read()
r['control']['REGISTRO_TLS_CLAVE'] = open(sys.argv[5]).read()
r['portal']['REGISTRO_TLS_CA'] = open(sys.argv[6]).read()
comp = {n: 'relleno' + 'y' * 24 for i in (json.loads(sys.argv[2]), json.loads(sys.argv[3]))
        for n in i.get('compartidos', {}).values()}
print(json.dumps({'islas_secretos': r, 'islas_secretos_compartidos': comp}))
PY
}

validar() {
  local control=$1 portal=$2 sec=$3
  ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/validar.yml" \
    -e "@$R/defaults/main.yml" -e islas_activo=true -e "{\"islas_lista\": [$control, $portal]}" \
    -e "$sec" </dev/null 2>&1
}

@test "islas/control.yml entrega certificado y clave a db (uid 70)" {
  [ "$(jq -c '.secretos_archivos.db' <<<"$CONTROL")" = \
    '{"uid":70,"gid":70,"archivos":{"tls_cert":"REGISTRO_TLS_CERT","tls_clave":"REGISTRO_TLS_CLAVE"}}' ]
}

@test "islas/portal.yml recibe la CA (uid 82), verify-full y SSLROOTCERT" {
  [ "$(jq -c '.secretos_archivos.app' <<<"$PORTAL")" = '{"uid":82,"gid":82,"archivos":{"registro_ca":"REGISTRO_TLS_CA"}}' ]
  [ "$(jq -r '.env.REGISTRY_SSLMODE' <<<"$PORTAL")" = verify-full ]
  [ "$(jq -r '.env.REGISTRY_SSLROOTCERT' <<<"$PORTAL")" = /run/secrets/registro_ca ]
}

@test "derivado: archivos 0400 con el uid del contenedor en el host" {
  printf '{{ islas_secretos_archivos_todos | to_json }}' > "$BATS_TEST_TMPDIR/derivado.j2"
  renderizar "$BATS_TEST_TMPDIR/derivado.j2" "$BATS_TEST_TMPDIR/derivado.json" \
    -e "@$R/defaults/main.yml" -e "{\"islas_lista\":[$CONTROL,$PORTAL]}" -i localhost,
  local base_c base_p
  base_c=$(python3 -I -c 'import sys,yaml; d=yaml.safe_load(open(sys.argv[1])); print(int(d["islas_subid_base"]) + (2102 - int(d["islas_uid_rango"][0])) * 65536)' "$R/defaults/main.yml")
  base_p=$(python3 -I -c 'import sys,yaml; d=yaml.safe_load(open(sys.argv[1])); print(int(d["islas_subid_base"]) + (2101 - int(d["islas_uid_rango"][0])) * 65536)' "$R/defaults/main.yml")
  [ "$(jq -c '[.[] | select(.slug=="control" and .consumidor=="db") | [.archivo,.variable,.uid,.modo]]' "$BATS_TEST_TMPDIR/derivado.json")" = \
    "[[\"tls_cert\",\"REGISTRO_TLS_CERT\",$((base_c + 69)),\"0400\"],[\"tls_clave\",\"REGISTRO_TLS_CLAVE\",$((base_c + 69)),\"0400\"]]" ]
  [ "$(jq -c '[.[] | select(.slug=="portal" and .consumidor=="app") | [.archivo,.variable,.uid,.modo]]' "$BATS_TEST_TMPDIR/derivado.json")" = \
    "[[\"registro_ca\",\"REGISTRO_TLS_CA\",$((base_p + 81)),\"0400\"]]" ]
}

@test "certificado vigente, SAN correcto y firmado por la CA: validar pasa sin aviso" {
  servidor bueno "$IP" "$(fecha '-1 day')" "$(fecha '+200 days')"
  run validar "$CONTROL" "$PORTAL" "$(secretos bueno)"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" != *"AVISO: el certificado del registro"* ]]
  ! grep -q 'PRIVATE KEY' <<<"$output"
}

@test "vence en 10 días: validar pasa con AVISO" {
  servidor pronto "$IP" "$(fecha '-300 days')" "$(fecha '+10 days')"
  run validar "$CONTROL" "$PORTAL" "$(secretos pronto)"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *"AVISO: el certificado del registro vence el"*"make registro-tls-emitir REEMPLAZAR=1"* ]]
}

@test "vencido: validar falla" {
  servidor vencido "$IP" 20250101000000Z 20250201000000Z
  run validar "$CONTROL" "$PORTAL" "$(secretos vencido)"
  [ "$status" -ne 0 ]
  [[ "$output" == *"está vencido"* ]]
  ! grep -q 'PRIVATE KEY' <<<"$output"
}

@test "SAN de otra IP: validar falla nombrando la IP" {
  servidor otra_ip 10.9.9.9 "$(fecha '-1 day')" "$(fecha '+200 days')"
  run validar "$CONTROL" "$PORTAL" "$(secretos otra_ip)"
  [ "$status" -ne 0 ]
  [[ "$output" == *"no cubre IP:$IP"* ]]
}

@test "firmado por otra CA: validar falla" {
  servidor ajeno "$IP" "$(fecha '-1 day')" "$(fecha '+200 days')" otra
  run validar "$CONTROL" "$PORTAL" "$(secretos ajeno)"
  [ "$status" -ne 0 ]
  [[ "$output" == *"no lo firmó la CA que recibe el portal"* ]]
}

@test "portal sin verify-full, sin SSLROOTCERT o sin la CA: validar falla" {
  servidor bueno "$IP" "$(fecha '-1 day')" "$(fecha '+200 days')"
  local mod p
  for mod in '.env.REGISTRY_SSLMODE = "prefer"' 'del(.env.REGISTRY_SSLROOTCERT)' 'del(.secretos_archivos.app)'; do
    p=$(jq -c "$mod" <<<"$PORTAL")
    run validar "$CONTROL" "$p" "$(secretos bueno)"
    [ "$status" -ne 0 ] || { echo "no falló con: $mod"; false; }
    [[ "$output" == *"Isla portal: lee el registro de control"* ]] || { echo "$mod: $output"; false; }
  done
}

@test "control sin REGISTRO_TLS_CERT no exige nada al portal" {
  local c p sec
  c=$(jq -c 'del(.secretos_archivos)' <<<"$CONTROL")
  p=$(jq -c 'del(.secretos_archivos) | del(.env.REGISTRY_SSLMODE) | del(.env.REGISTRY_SSLROOTCERT)' <<<"$PORTAL")
  servidor bueno "$IP" "$(fecha '-1 day')" "$(fecha '+200 days')"
  sec=$(secretos bueno)
  run validar "$c" "$p" "$sec"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "app.env: el portal lleva verify-full, SSLROOTCERT e ISLA_SECRETOS y ningún PEM" {
  servidor bueno "$IP" "$(fecha '-1 day')" "$(fecha '+200 days')"
  local sec
  sec=$(secretos bueno)
  renderizar "$R/templates/app.env.j2" "$BATS_TEST_TMPDIR/portal.env" -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" \
    -e "{\"isla\": $PORTAL, \"islas_lista\": [$CONTROL, $PORTAL]}" -e "$sec" \
    -e islas_home=/srv/islas/portal -e islas_octeto=1 -i localhost,
  grep -qx "REGISTRY_SSLMODE='verify-full'" "$BATS_TEST_TMPDIR/portal.env"
  grep -qx "REGISTRY_SSLROOTCERT='/run/secrets/registro_ca'" "$BATS_TEST_TMPDIR/portal.env"
  grep -qx "ISLA_SECRETOS='/var/lib/islas-secretos/portal'" "$BATS_TEST_TMPDIR/portal.env"
  ! grep -q 'REGISTRO_TLS_CA\|BEGIN CERTIFICATE' "$BATS_TEST_TMPDIR/portal.env"
  renderizar "$R/templates/app.env.j2" "$BATS_TEST_TMPDIR/control.env" -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" \
    -e "{\"isla\": $CONTROL, \"islas_lista\": [$CONTROL, $PORTAL]}" -e "$sec" \
    -e islas_home=/srv/islas/control -e islas_octeto=2 -i localhost,
  ! grep -q 'REGISTRO_TLS_CLAVE\|REGISTRO_TLS_CERT\|PRIVATE KEY\|BEGIN CERTIFICATE' "$BATS_TEST_TMPDIR/control.env"
  grep -qx "ISLA_SECRETOS='/var/lib/islas-secretos/control'" "$BATS_TEST_TMPDIR/control.env"
}
```

Notas para el constructor: si `python3 -c 'import cryptography'` falla en el Xeon, el módulo
`x509_certificate_info` no corre: **no** cambiar a shell, reportarlo como bloqueo. Si algún test existente que lee
`islas/portal.yml` o `islas/control.yml` (p. ej. `tests/isla-portal-tunel.bats`, `tests/hefesto-esquemas.bats`)
rompe por los campos nuevos, corregir el test solo si el cambio es la consecuencia directa de este plan y decirlo
en el commit; nunca quitar aserciones.

Verificación:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls 4 '~/bin/carga-segura registro-tls-t4 -- bats tests/registro-tls-islas.bats tests/isla-portal-tunel.bats tests/islas-tunel-previo.bats tests/islas-secretos-archivo.bats tests/hefesto-esquemas.bats'`
El criterio `make islas-validar` (validación de las islas del repo entero) lo comprueba el CI del PR (job Tests).

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.
- La suite completa de bats, `shellcheck`, `make islas-validar` y `tests/gitleaks.bats` del repo entero los corre el CI del PR (job Tests); no se corren en local.

## Contrato con hefesto-registro

Responsable: dev-64. Rama de `hefesto-registro` que lleva la isla control (hoy `feat/isla-control` /
`feature/panel-reader`). Ruta: `isla-control/`.

Lo que infra-contabo entrega (tras `make apply`):
- En el `.env` de la isla control: `ISLA_SECRETOS='/var/lib/islas-secretos/control'` (además de lo de hoy).
- Archivos: `${ISLA_SECRETOS}/db/tls_cert` (certificado del servidor, PEM) y `${ISLA_SECRETOS}/db/tls_clave` (clave
  EC P-256, PEM), 0400, dueño = uid 70 dentro del contenedor.
- SAN del certificado: `IP:172.31.251.1` (= `ISLA_BIND_IP` = `islas_ip_escucha`). Ningún DNS.

`docker-compose.prod.yml`:
```yaml
secrets:
  registro_tls_cert:
    file: ${ISLA_SECRETOS:?ISLA_SECRETOS sin definir (secretos_archivos.db del rol islas)}/db/tls_cert
  registro_tls_clave:
    file: ${ISLA_SECRETOS:?ISLA_SECRETOS sin definir (secretos_archivos.db del rol islas)}/db/tls_clave
networks:
  pgtls:
    internal: true        # sin subnet fija: la reparte el dockerd de la isla
```
- `db`: `secrets: [registro_tls_cert, registro_tls_clave]` (quedan en `/run/secrets/registro_tls_cert` y
  `/run/secrets/registro_tls_clave`); `networks: [datos, pgtls]`; `command`:
  `["postgres", "-c", "hba_file=/etc/postgresql/pg_hba.conf", "-c", "ssl=on",
  "-c", "ssl_cert_file=/run/secrets/registro_tls_cert", "-c", "ssl_key_file=/run/secrets/registro_tls_clave",
  "-c", "ssl_min_protocol_version=TLSv1.3"]`.
- `pgproxy`: `networks: [pg, pgtls]`; **quitar** el volumen `pgsocket` (ya no usa el socket); el resto igual.
- `init` sigue por el socket (sin cambios).

`pgproxy/haproxy.cfg` (passthrough TCP; el TLS lo negocia Postgres, HAProxy no lo toca):
```
resolvers docker
	nameserver dns 127.0.0.11:53
	hold valid 10s

backend registro
	server db db:5432 check inter 10s resolvers docker init-addr libc,none
```
y reescribir el comentario «Sin TLS a propósito» (TLS de punta a punta, verify-full desde el portal).

`db/pg_hba.conf` (orden exacto; primera coincidencia gana):
```
# TYPE    DATABASE          USER                               ADDRESS  METHOD
local     all               postgres                                    peer
local     all               all                                         reject
hostssl   hefesto_registry  portal_reader,portal_panel_reader  samenet  scram-sha-256
host      all               portal_reader,portal_panel_reader  all      reject
host      all               all                                all      scram-sha-256
```
- Se va la línea `local hefesto_registry portal_reader scram-sha-256` (pgproxy ya no entra por el socket).
- `samenet` cubre `pgtls` (y `datos`); sin subnet fija no hay rango más estrecho. Los lectores solo entran con TLS
  y solo a `hefesto_registry`; sin TLS, `reject`. n8n sigue por la última línea (TCP en `datos`, sin cambio).
- `portal_panel_reader` lo crea la migración 0022 (panel); la línea de pg_hba puede ir antes de la migración: un rol
  inexistente no rompe pg_hba.

Aceptación (pruebas propias de hefesto-registro, con una CA y certificado de prueba generados en el test):
- `psql "host=<ip> port=<puerto> sslmode=verify-full sslrootcert=ca.crt user=portal_reader dbname=hefesto_registry"` conecta.
- Lo mismo con `sslmode=disable` → rechazado por pg_hba (`no pg_hba.conf entry … no encryption`).
- `sslrootcert` de otra CA → falla la verificación del certificado.
- `portal_reader` a la base `n8n` con TLS → rechazado.
- `SHOW ssl` = `on` en `control-db`.

Rotación: un cambio de `tls_cert`/`tls_clave` exige `docker compose up -d --force-recreate db` (bind mount de
archivo: el contenedor ve el inodo viejo hasta recrearse).

## Contrato con hefesto-portal (sin dueño asignado: avisar al coordinador)

Sin esto el portal sigue sin arrancar aunque infra y registro estén listos (`docker-compose.prod.yml:74` pisa el
`app.env`).
- `docker-compose.prod.yml`, `x-app.environment`: reemplazar `REGISTRY_SSLMODE: prefer` por
  `REGISTRY_SSLMODE: ${REGISTRY_SSLMODE:?REGISTRY_SSLMODE sin definir (islas/portal.yml env)}` y sumar
  `REGISTRY_SSLROOTCERT: ${REGISTRY_SSLROOTCERT:?REGISTRY_SSLROOTCERT sin definir (islas/portal.yml env)}`;
  `x-app.secrets: [registro_ca]` y a nivel raíz
  `secrets: {registro_ca: {file: "${ISLA_SECRETOS:?…}/app/registro_ca"}}` (queda en `/run/secrets/registro_ca`,
  dueño uid 82 = www-data). Corregir el comentario «sslmode prefer».
- `config/database.php`: `'sslrootcert' => env('REGISTRY_SSLROOTCERT')` en `registry` y en `registry_panel`
  (Laravel `PostgresConnector` lo pasa al DSN).
- `ArranqueDeProduccion`: en producción exigir `sslrootcert` no vacío y legible (`is_readable`), además de verify-full.

## Lo que corre César (sops y producción; el agente no puede)

1. `make registro-tls-ca` (una vez; crea `pki/contabo/registro-tls-ca.sops.yaml` y carga `REGISTRO_TLS_CA`).
2. `make registro-tls-emitir` y `make registro-tls-revisar` (debe decir OK).
3. Commit de `pki/contabo/registro-tls-ca.sops.yaml` y `group_vars/contabo/secretos.sops.yaml` (cifrados).
4. `make apply` (entrega archivos y env; valida SAN/CA/vigencia).
5. Desplegar hefesto-registro con el contrato (recrea `db` y `pgproxy`), luego hefesto-portal.
6. Rotación anual: `make registro-tls-emitir REEMPLAZAR=1` → `make apply` → recrear `control-db`.

## Fuera de alcance

- Cambios en hefesto-registro y hefesto-portal (contratos arriba; los hacen sus dueños).
- mTLS (certificado de cliente del portal): SCRAM + red por `acceso` alcanzan; se evalúa aparte.
- Aviso diario automático (timer/Telegram) del vencimiento: hoy avisa `make registro-tls-revisar` y cada apply.
- Rotación de CA sin corte (bundle de dos CA en `registro_ca`).
- TLS para n8n → Postgres (red `datos` interna) y para `N8N_INTERNAL_URL`.
- Cualquier `make apply`, docker o acción contra Contabo; descifrar los sops reales.

PLAN_LISTO
