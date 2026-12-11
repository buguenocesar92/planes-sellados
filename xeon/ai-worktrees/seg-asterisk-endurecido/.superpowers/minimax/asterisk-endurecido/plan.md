# Plan asterisk-endurecido — imagen del laboratorio 1511 con Asterisk 20.22.0 compilado contra pjproject 2.18

Base: `wip/asterisk-endurecido-r3` (2f68eb98), que contiene `feature/telefonia-1511` (021f7d91).
Rama **solo local** `feature/telefonia-1511-asterisk-endurecido`, en el worktree `~/ai-worktrees/seg-asterisk-endurecido`.
No hay push ni PR: dev-8b la integra en el 3b desde el `.git` compartido.

Versión 2 del plan. Incorpora las 14 objeciones de la crítica de Opus (`critica-plan-opus.md`). Antigravity no pudo
criticar porque `agy` no tiene autenticación y el login interactivo expiró, así que criticó Opus como relevo.

## Diagnóstico

- `infra/asterisk/Dockerfile:3-10` instala Asterisk desde Alpine 3.22: `asterisk=20.11.1-r6`, con el pjproject que trae
  Alpine. Según `/home/cesar/ai-worktrees/_planes/avisos-asterisk-3b.md`, la 20.11.1 está afectada por estos avisos:
  - GHSA-g8q2-p36q-94f6 / CVE-2026-57187: use-after-free en PJSIP al cerrar TCP;
  - GHSA-wcvv-g26m-wx5c / CVE-2026-57200: ARI REST sobre WebSocket;
  - GHSA-8jw3-ccr9-xrmf / CVE-2026-57185 y GHSA-589g-qgf8-m6mx / CVE-2026-57191: parser MWI de PJSIP;
  - GHSA-3rhj-hhw7-m6fw / CVE-2026-57195: digest de AMI por HTTP;
  - GHSA-2grh-7mhv-fcfw / CVE-2025-47779: From de PJSIP;
  - GHSA-64qc-9x89-rx5j / CVE-2025-57767: Authorization de SIP.

  Todos están corregidos en 20.20.1 o antes, y 20.22.0 es la última 20.x.
- La 20.22.0 trae pjproject 2.17 incluido. Dos avisos de pjproject no los cubre la 2.17 y sí la 2.18:
  - **GHSA-q58m-rgfj-cfx4**: use-after-free al reiniciar ICE;
  - **GHSA-3wcq-2rmr-35gm**: falta verificar el hostname en `wss://`.

  La 2.17 ya corrige GHSA-j29p-pvh2-pvqp / CVE-2026-25994, GHSA-g88q-c2hm-q7p7 / CVE-2026-32942 y
  GHSA-pqww-jrxr-457f / CVE-2026-29068 (crítico).
- Fuentes fijadas, verificadas por el arquitecto el 1-dic:
  - `asterisk-20.22.0.tar.gz` sale de `https://downloads.asterisk.org/pub/telephony/asterisk/releases/`.
    - sha256 `ca4a5cbfa0e8b4fa683ae6aa8302769244b6208f1cc466e6025f89457df418e5`, copiado del `.sha256` oficial por HTTPS.
    - **No se verificó la firma `.asc`.** Queda anotado como residual en el README.
  - pjproject 2.18 sale de `https://github.com/pjsip/pjproject/archive/refs/tags/2.18.tar.gz`.
    - sha256 `3b5e875d6023e608b3230901cc50b08582d8483a647d0c11578ac29f39101634`.
    - El tag anotado `2.18` apunta al commit **bd4a7189d83d94237b6f42f3b8274664dbe6ff94**, el mismo que trae la cabecera
      pax `comment` del tarball.
    - El tag no está firmado.
- La **integridad descansa en el sha256 fijado.** La cabecera pax la escribe quien genera el tarball, así que
  comprobarla contra el commit solo detecta un tarball de otra versión: no es una prueba de integridad. GitHub genera el
  tarball al vuelo y ya cambió su formato una vez. Si la suma deja de coincidir, el build falla cerrado, y eso es lo
  correcto.
- Lo que **no se puede tocar** de lo que está vivo:
  - `docker-compose.asterisk.yml:9` fija `image: seguridad-graneros/asterisk-1511:lab`, la imagen del contenedor vivo
    `asterisk-1511`.
  - `tests/humo.sh:109` hace `up -d --build`. Compilar con ese tag cambiaría la imagen que toma el contenedor vivo la
    próxima vez que se recree.
  - Sin `.env`, `humo.sh:18-19` llama a `certificado-lab.sh` y a `clave-anexo-web.py`. Esos scripts usan por omisión
    `~/.local/share/asterisk-lab-certs`, el directorio que monta `asterisk-1511` (compose:50). Podrían reinstalar o
    **borrar** su `montado/xeon.key` (`certificado-lab.sh:104`).
  - En el worktree no hay `.env`. Por eso la Tarea 3 aísla los certificados con `LAB_CERT_DIR`, `LAB_CERT_MONTADO` y
    `LAB_CERT_SIN_TAILSCALE=1`.
- `certificado-lab.sh:24-25` y `entrypoint.sh:86` (`-U asterisk -G asterisk`) esperan el uid **100** y el gid **101**.
- Línea base: `bats --tap infra/asterisk/tests/` da 137/137 sobre 2f68eb98. En `infra.bats` ya existen los tests
  `i1`–`i6`, incluido `i5`.
- `templates/modules.conf.tpl` usa `autoload=yes` con `noload` para un subconjunto. Compilar Asterisk entero cargaría
  módulos que el paquete de Alpine separaba en subpaquetes (ARI, stasis, phoneprov…). Por eso se desactivan en
  menuselect (Tarea 2).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es infraestructura de build: un script de verificación y un Dockerfile multi-etapa. No hay
jerarquía de objetos ni variación de comportamiento que justifique un patrón GoF.

## Tarea 1 — `verificar-fuente.sh`: sha256 fijado y versión del tarball

Archivo nuevo `infra/asterisk/build/verificar-fuente.sh`, fuera de `scripts/` para que no llegue a la imagen final:
- Uso: `verificar-fuente.sh <archivo> <sha256-esperado> [commit-esperado]`.
- Calcula el sha256 con `sha256sum`.
  - Si no coincide: `FALLA sha256 no coincide: <nombre-base>` en stderr, sin imprimir la suma obtenida, y sale con 1.
- Con `commit-esperado`: lee la cabecera pax global `comment` con
  `python3 -I -c 'import tarfile,sys; print(tarfile.open(sys.argv[1]).pax_headers.get("comment",""))'`.
  - Si no es igual: `FALLA commit del tarball no coincide` y sale con 1.
  - Un comentario en el script dice que esto comprueba la versión y no la integridad, que la da el sha256.
- Argumentos faltantes, un sha256 que no tenga 64 hex en minúscula o un commit que no tenga 40 hex: imprime `Uso:` y sale
  con 2.
- Si todo coincide, sale con 0 e imprime `ok   <nombre-base>`.
- `set -euo pipefail`. Solo verifica: no descomprime nada.

### Test (rojo primero): `infra/asterisk/tests/fuentes.bats`

Fixture en `setup()`:
- `git init` en `$BATS_TEST_TMPDIR/r` con un archivo;
- `git -c user.name=t -c user.email=t@example.invalid commit -qm x`;
- `git archive --format=tar.gz -o "$BATS_TEST_TMPDIR/fuente.tar.gz" HEAD`;
- se guardan el sha256 real y `git rev-parse HEAD`.

Casos:
- f1: con el sha256 correcto sale 0.
- f2: **sha256 adulterado.** Se usa una copia con un byte agregado (`printf '\x00' >> copia`). Sale ≠0, la salida contiene
  `sha256 no coincide` y no contiene ni la suma real ni la de la copia.
- f3: con el sha256 correcto y otro commit de 40 hex sale ≠0 y la salida contiene `commit del tarball no coincide`.
- f4: con el sha256 y el commit correctos sale 0.
- f5: sin argumentos, con un sha256 de 63 caracteres o con un commit de 39 sale 2 y la salida contiene `Uso:`.

### Verificación
```bash
bash $S/verificar.sh asterisk-endurecido 1 --rojo 'bats --tap infra/asterisk/tests/fuentes.bats'
bash $S/verificar.sh asterisk-endurecido 1 'bats --tap infra/asterisk/tests/fuentes.bats'
```
El rojo va antes de crear el script.

## Tarea 2 — Dockerfile multi-etapa: Asterisk 20.22.0 + pjproject 2.18, sin red al compilar y con módulos acotados

### Tests primero: casos nuevos en `infra/asterisk/tests/fuentes.bats`, sin docker

Todos operan sobre el Dockerfile con las líneas continuadas ya unidas. El helper `_dockerfile_unido` hace
`sed -e :a -e '/\\$/N; s/\\\n//; ta' infra/asterisk/Dockerfile`.
- d1: el Dockerfile contiene los `ARG` con estos literales exactos:
  - `ASTERISK_VERSION=20.22.0`
  - `ASTERISK_SHA256=ca4a5cbfa0e8b4fa683ae6aa8302769244b6208f1cc466e6025f89457df418e5`
  - `PJPROJECT_VERSION=2.18`
  - `PJPROJECT_SHA256=3b5e875d6023e608b3230901cc50b08582d8483a647d0c11578ac29f39101634`
  - `PJPROJECT_COMMIT=bd4a7189d83d94237b6f42f3b8274664dbe6ff94`
  - `MAKE_JOBS=8`
- d2: hay exactamente 2 líneas
  `FROM alpine:3.22@sha256:49340b346798875b5592e5d420241f2f9cfba5f47e62ebb1446a1b34734e898f` y ningún `FROM` sin
  `@sha256:`. Si hay una línea `# syntax=`, tiene que llevar `@sha256:`.
- d3: ninguna línea `apk add` (ya unida) instala el paquete `asterisk*` de Alpine. Se comprueba con
  `grep -E 'apk add' | grep -E '(^| )asterisk[=a-z-]*( |$)'`, que tiene que salir vacío.
- d4: en la etapa final, desde el último `FROM` hasta el final, las líneas `apk add` no contienen
  `(^| )[a-z0-9+.-]+-dev( |$)`, `build-base` ni `gcc`.
- d5: siguen presentes `USER asterisk`, `ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]` y
  `EXPOSE 5060/udp 10000-10050/udp 8089/tcp`.
- d6: la etapa final crea el usuario con `addgroup -S -g 101 asterisk` y con `adduser` con `-u 100` y `-G asterisk`.
- d7: las invocaciones del verificador
  (`grep -nE 'verificar-fuente\.sh +[^ ]+\.tar\.gz +[0-9a-f$]'` sobre el texto unido) son exactamente 2.
  - La de pjproject trae `PJPROJECT_COMMIT`.
  - En el texto unido, cada una aparece antes del primer `tar x` que extrae ese tarball.
- d8: el `RUN` que contiene `make` lleva `--network=none`. El `RUN` que descarga (`curl`) no contiene `make`.
- d9: las URLs usan `https://`, `curl` lleva `--proto '=https'` y no hay `| sh` ni `| bash`.
- d10: el Dockerfile contiene `--without-pjproject-bundled` y `--without-jansson-bundled`, y no contiene `opus`.
- d11: la línea de `menuselect` desactiva por nombre `chan_sip`, `res_ari`, `app_stasis`, `res_phoneprov`,
  `MENUSELECT_CORE_SOUNDS` y `MENUSELECT_MOH`.

### Rojo y verificación
```bash
bash $S/verificar.sh asterisk-endurecido 2 --rojo 'bats --tap infra/asterisk/tests/fuentes.bats'
bash $S/verificar.sh asterisk-endurecido 2 'bats --tap infra/asterisk/tests/fuentes.bats'
```
El rojo se registra con los casos d* escritos y el Dockerfile viejo.

### Implementación

Las dos etapas parten de `alpine:3.22@sha256:49340b34…898f`. No se agrega `# syntax=` sin digest: `RUN --network=none`
funciona con el frontend por omisión de BuildKit.

**Referencia obligatoria**: los APKBUILD de `main/asterisk` y `main/pjproject` de aports en la rama `3.22-stable`. Se
leen por HTTPS desde `https://gitlab.alpinelinux.org/alpine/aports/-/raw/3.22-stable/main/<pkg>/APKBUILD`. De ahí salen:
- las dependencias de compilación;
- las opciones de `configure`;
- los parches de musl que haga falta aplicar.

Cada parche de aports que se use:
- se copia a `infra/asterisk/build/patches/`;
- se anota su sha512, tal como lo publica el APKBUILD;
- se verifica en el build con `sha512sum -c` antes de aplicarlo.

`nota-constructor.md` lista qué parches se usaron y por qué.

Etapa `compilacion`:
1. Los `ARG` de d1.
2. `apk add --no-cache` con:
   - build-base, linux-headers, bsd-compat-headers, python3, curl, patch, bash, perl;
   - las `-dev` que pida el APKBUILD: libedit, jansson, libxml2, sqlite, util-linux (uuid), openssl, libsrtp, ncurses y las
     que falten. **Sin opus.**
3. **Un `RUN` con red** que solo descarga y verifica:
   - `curl -fsSL --proto '=https' --tlsv1.2` de los dos tarballs;
   - `verificar-fuente.sh` sobre cada uno: Asterisk con sha256, pjproject con sha256 y commit;
   - `sha512sum -c` de los parches.
4. **Un `RUN --network=none`** con todo lo demás:
   - Extracción.
   - pjproject:
     - se copian `third-party/pjproject/patches/config_site.h` y, si existe, `user.mak` del árbol de Asterisk;
     - los `*.patch` de esa carpeta se aplican con `patch -p1 -N`; los que ya estén en la 2.18 se detectan con
       `--dry-run -R` y se saltan, con una nota;
     - un parche que no aplique ni esté ya aplicado es un **bloqueo**;
     - `configure --prefix=/usr --disable-shared --enable-static` con `CFLAGS=-fPIC`, más las opciones de
       `third-party/pjproject/Makefile.rules`: sin video, sin sonido y sin resample;
     - `--with-external-srtp`, para que no choque con el libsrtp de `res_srtp`;
     - `make -j"$MAKE_JOBS"`, luego `make install` en un prefijo de staging que solo ve Asterisk.
   - Asterisk:
     - `configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var --libdir=/usr/lib --without-pjproject-bundled
       --without-jansson-bundled` (y `--without-libjwt-bundled` si la opción existe), con `PKG_CONFIG_PATH` apuntando al
       staging de pjproject.
   - `menuselect/menuselect`:
     - `--enable`: chan_pjsip, res_pjsip y sus dependencias, `res_pjsip_transport_websocket`, `res_http_websocket`,
       `res_srtp` y `res_rtp_asterisk`;
     - `--disable` **obligatorio**: `chan_sip`, `chan_iax2`, `chan_unistim`, `pbx_dundi`, `pbx_ael`, `pbx_lua`, `res_ari`
       y todos los `res_ari_*`, `app_stasis`, todos los `res_stasis*`, `res_phoneprov`, `res_pjsip_phoneprov_provider`,
       `res_pjsip_history`, y todos los `cdr_*` y `cel_*` salvo los que exija el dialplan;
     - `--disable-category`: `MENUSELECT_CORE_SOUNDS`, `MENUSELECT_MOH` y `MENUSELECT_EXTRA_SOUNDS`.
   - `make -j"$MAKE_JOBS"`, y `make install samples DESTDIR=/staging`.
   - Si un módulo que exige el dialplan no aparece después de esto, es un bloqueo, no un `--enable` a ciegas.

Etapa final:
- Bibliotecas de ejecución, sin compilador ni `-dev`: libedit, jansson, libxml2, sqlite-libs, libuuid, openssl, libsrtp,
  ncurses-libs y las que pida `ldd`.
- Se mantienen curl, jq, openssl, gettext, tzdata y bash.
- `COPY --from=compilacion /staging/ /`.
- `addgroup -S -g 101 asterisk && adduser -S -D -H -u 100 -G asterisk -h /var/lib/asterisk -s /sbin/nologin asterisk`.
- Los mismos `rm`, zona horaria, `mkdir`, `ln` y `chown -R asterisk:asterisk` de hoy.
- Los mismos `COPY` de templates, scripts, entrypoint y softphone.
- `USER asterisk`, el mismo `EXPOSE` y el mismo `ENTRYPOINT`.
- Comentario de cabecera con el porqué, los GHSA y que las sumas están fijadas.

## Tarea 3 — Compilar con otro tag y pasar el humo en una instancia propia, sin tocar lo vivo

### Compose y test

- `infra/asterisk/docker-compose.asterisk.yml`: `image: ${ASTERISK_IMAGEN:-seguridad-graneros/asterisk-1511:lab}`.
- Test nuevo **i8** en `infra/asterisk/tests/infra.bats`, «la imagen se parametriza con :lab por omisión»:
  - la línea existe tal cual;
  - el render sin variables, como hace i4b, da `services["asterisk-1511"].image == "seguridad-graneros/asterisk-1511:lab"`.
- `.env.example` documenta `ASTERISK_IMAGEN` comentada.

### Instancia propia

Se exportan **antes** del humo, en el mismo comando:
- `ASTERISK_IMAGEN=seguridad-graneros/asterisk-1511:endurecido`
- `ASTERISK_CONTENEDOR=asterisk-endurecido`
- `COMPOSE_PROJECT_NAME=asterisk-endurecido`
- `LAB_SUBNET=172.29.17.0/24`
- `ASTERISK_LAB_IP=172.29.17.2`
- `ASTERISK_PUERTO_SIP=25060`
- `ASTERISK_PUERTO_RTP=13000-13050`
- `ASTERISK_PUERTO_WSS=28089`
- `LAB_CERT_DIR=/tmp/claude-1000/asterisk-endurecido-certs`
- `LAB_CERT_MONTADO=/tmp/claude-1000/asterisk-endurecido-certs/montado`
- `LAB_CERT_SIN_TAILSCALE=1`

Sin `ASTERISK_TAILNET`, porque queda solo en loopback, y sin `TRANSCRIBIR_LAB`.

**Prohibido**:
- tocar `~/.local/share/asterisk-lab-certs`;
- cualquier `docker compose` sin `-p asterisk-endurecido`;
- cualquier comando que modifique `asterisk-1511` o `asterisk-f5`, sus redes o la imagen `:lab`;
- compilar con el tag `:lab`.

### Verificación

La primera y la última línea son la prueba de que no se tocó lo vivo.
```bash
bash $S/verificar.sh asterisk-endurecido 3 'docker image inspect seguridad-graneros/asterisk-1511:lab --format "{{.Id}}" | tee /tmp/claude-1000/asterisk-endurecido-lab-antes.txt; docker inspect -f "{{.Id}} {{.State.StartedAt}}" asterisk-1511 asterisk-f5 | tee -a /tmp/claude-1000/asterisk-endurecido-lab-antes.txt'
bash $S/verificar.sh asterisk-endurecido 3 'bats --tap infra/asterisk/tests/infra.bats'
bash $S/verificar.sh asterisk-endurecido 3 '$HOME/bin/carga-segura asterisk-endurecido -- docker build -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk'
bash $S/verificar.sh asterisk-endurecido 3 'test "$(docker run --rm --entrypoint asterisk seguridad-graneros/asterisk-1511:endurecido -V)" = "Asterisk 20.22.0"'
bash $S/verificar.sh asterisk-endurecido 3 'test "$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -u asterisk):$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -g asterisk)" = "100:101"'
bash $S/verificar.sh asterisk-endurecido 3 'test -z "$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c "for f in /usr/lib/asterisk/modules/*.so /usr/sbin/asterisk; do ldd \$f 2>&1 | grep -q \"Error loading shared library\" && echo \$f; done")"'
bash $S/verificar.sh asterisk-endurecido 3 'ASTERISK_IMAGEN=seguridad-graneros/asterisk-1511:endurecido ASTERISK_CONTENEDOR=asterisk-endurecido COMPOSE_PROJECT_NAME=asterisk-endurecido LAB_SUBNET=172.29.17.0/24 ASTERISK_LAB_IP=172.29.17.2 ASTERISK_PUERTO_SIP=25060 ASTERISK_PUERTO_RTP=13000-13050 ASTERISK_PUERTO_WSS=28089 LAB_CERT_DIR=/tmp/claude-1000/asterisk-endurecido-certs LAB_CERT_MONTADO=/tmp/claude-1000/asterisk-endurecido-certs/montado LAB_CERT_SIN_TAILSCALE=1 $HOME/bin/carga-segura asterisk-endurecido -- bash infra/asterisk/tests/humo.sh'
bash $S/verificar.sh asterisk-endurecido 3 'docker exec asterisk-endurecido asterisk -rx "pjsip show version" | grep -qE "against: 2\.18$"'
bash $S/verificar.sh asterisk-endurecido 3 'for m in chan_pjsip res_pjsip_transport_websocket res_http_websocket res_srtp res_rtp_asterisk; do docker exec asterisk-endurecido asterisk -rx "module show like $m" | grep -q Running || { echo "falta $m"; exit 1; }; done'
bash $S/verificar.sh asterisk-endurecido 3 'docker exec asterisk-endurecido asterisk -rx "module show like res_ari" | grep -q "0 modules loaded" && docker exec asterisk-endurecido asterisk -rx "module show like chan_sip.so" | grep -q "0 modules loaded"'
bash $S/verificar.sh asterisk-endurecido 3 'docker ps --format "{{.Names}}" | grep -qx asterisk-endurecido && test -z "$(docker port asterisk-endurecido | grep -v " -> 127\.0\.0\.1:")"'
bash $S/verificar.sh asterisk-endurecido 3 'test "$(docker image inspect seguridad-graneros/asterisk-1511:lab --format "{{.Id}}"; docker inspect -f "{{.Id}} {{.State.StartedAt}}" asterisk-1511 asterisk-f5)" = "$(cat /tmp/claude-1000/asterisk-endurecido-lab-antes.txt)"'
```
- `carga-segura` ya espera a que la máquina esté tranquila. No se agrega otra compuerta de carga.
- Si el humo falla, se corrige la causa y se vuelve a correr completo. Nunca un `up` a mano.
- Si `pjsip show version` no imprime `against: 2.18`, es un **bloqueo**: no hay plan B.
- Al terminar, en este orden:
  1. `docker compose -p asterisk-endurecido down -v`;
  2. `rm -f infra/asterisk/.env`;
  3. `rm -rf /tmp/claude-1000/asterisk-endurecido-certs`;
  4. `docker image rm seguridad-graneros/asterisk-1511:endurecido`.
- Después se registra:
```bash
bash $S/verificar.sh asterisk-endurecido 3 'test -z "$(git status --porcelain --ignored infra/asterisk | grep -F .env)" && ! docker ps -a --format "{{.Names}}" | grep -qx asterisk-endurecido'
```

## Tarea 4 — README

`infra/asterisk/README.md` explica:
- qué se compila y por qué no el paquete de Alpine, con los GHSA del Diagnóstico;
- cómo se verifican las fuentes;
- que la integridad la da el sha256 fijado y que la cabecera pax solo confirma la versión;
- el residual: la firma `.asc` de Asterisk no se verifica todavía;
- cómo se sube de versión: cambiar los `ARG` y recalcular las sumas en origen;
- qué módulos se excluyen y por qué;
- cómo probar con `ASTERISK_IMAGEN` y con certificados aislados.

En los ejemplos de IP se usa `100.64.0.10`, y no se agrega ninguna IP real nueva.

### Verificación
```bash
bash $S/verificar.sh asterisk-endurecido 4 'grep -q "20.22.0" infra/asterisk/README.md && grep -q "2.18" infra/asterisk/README.md && grep -q "GHSA-q58m-rgfj-cfx4" infra/asterisk/README.md && grep -q "asc" infra/asterisk/README.md'
```

## Verificación final
```bash
bash $S/verificar.sh asterisk-endurecido final 'bats --tap infra/asterisk/tests/'
bash $S/verificar.sh asterisk-endurecido final 'test -z "$(git status --porcelain --untracked-files=no)"'
bash $S/verificar.sh asterisk-endurecido final 'test -z "$(git diff 2f68eb98 -- app resources infra/asterisk/templates/extensions.conf.tpl)"'
bash $S/verificar.sh asterisk-endurecido final 'red-team-fuzzer --base 2f68eb98 .'
bash $S/verificar.sh asterisk-endurecido final 'universal-pattern-detector --base 2f68eb98 --with-semgrep .'
```

## Reglas para el constructor

- TDD. Un commit por tarea con `git commit --only -m '<español, con el porqué>' -- <rutas>`, sin atribución a IA.
- Prohibido:
  - variables `CARGA_*`;
  - leer, imprimir o commitear un `.env`;
  - tocar `app/`, `resources/`, `templates/extensions*.conf.tpl` o el dialplan;
  - tocar los contenedores, la imagen `:lab`, las redes o los certificados de `asterisk-1511` y `asterisk-f5`;
  - push, merge, stash o cambiar de rama;
  - editar el plan o la skill.
- Ninguna IP real nueva en archivos. Como ejemplo, `100.64.0.10`.
- Nunca se baja de versión. Si Asterisk 20.22.0 no compila o no arranca contra pjproject 2.18, se escribe `bloqueo.md` con
  el error (las últimas 60 líneas del build) y se para. No se pasa por cuenta propia al pjproject 2.17 incluido.

## Docker permitido

Solo para la Tarea 3 y la verificación final, y siempre envuelto en `$HOME/bin/carga-segura`:
- construir y borrar la etiqueta `seguridad-graneros/asterisk-1511:endurecido`;
- `docker run --rm` sobre esa etiqueta;
- `docker compose` con `COMPOSE_PROJECT_NAME=asterisk-endurecido` y `docker exec`/`docker port` sobre el contenedor `asterisk-endurecido`;
- `docker image inspect`/`docker inspect` de solo lectura sobre `:lab`, `asterisk-1511` y `asterisk-f5`, para la foto antes/después.

Nada más: ningún `docker build` fuera de `carga-segura`, y ninguna acción sobre otros contenedores, imágenes, redes o volúmenes.
El rango RTP es 13000-13050 porque `asterisk-f5` ya publica 127.0.0.1:12000 (corrección del 1-dic, ronda 2).
`id` se compara por `-u`/`-g` porque busybox repite el grupo primario en `groups=`; `ldd` busca librerías que faltan (`Error loading shared library`), no los símbolos de los módulos, que con musl aparecen como «symbol not found» porque los resuelve el binario `asterisk` al cargarlos.

## Fuera de alcance

- El dialplan, `extensions*.conf.tpl` y los modos de laboratorio, que son del carril seg-tel-lab-r1.
- Recrear o tocar los contenedores vivos: el cambio a la imagen nueva lo hace dev-8b al integrar el 3b.
- Publicar imágenes o ramas.
- Verificar la firma `.asc` en el build: queda como residual documentado.
- Las imágenes del transcriptor y del puente.

PLAN_LISTO
