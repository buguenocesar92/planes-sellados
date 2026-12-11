# Kit hefesto-facturacion-chile-libredte — receta única, contrato de respaldo, catálogo y estado de despliegue

Rama: `feature/minimax-libredte-kit` (desde `origin/main` = 22aebd1). Worktree: `~/ai-worktrees/hefesto-facturacion-chile-libredte-libredte-kit`.

## Diagnóstico

El repo es el kit de despliegue de **LibreDTE Slim** (aplicación Django de facturación electrónica chilena, AGPL, con
`libredte-lib-core-api` en PHP, PostgreSQL, Valkey y Caddy). En `origin/main` (22aebd1) el kit **no está desplegable**:
tres defectos lo impiden, y ninguno de los cinco puntos del Grupo A existe.

**Defecto 1 — los scripts del kit tienen finales de línea CRLF, así que no se ejecutan.**
`scripts/setup.sh`, `scripts/lib.sh`, `scripts/entrypoint.sh` y `scripts/backup.sh` están versionados con CRLF
(`file scripts/setup.sh` → "with CRLF line terminators"; comprobados los 11 ficheros con CRLF: `COPYING`, `compose.yaml`,
`config/caddy/Caddyfile`, `docs/10-LICENCIAS-Y-FUENTES.md`, `docs/UPSTREAM-README.md`, `overrides/local-dirs.yaml`,
`overrides/traefik.yaml` y los cuatro scripts). El `entrypoint` del compose es `["sh", "/usr/local/share/stack/scripts/entrypoint.sh"]`
(compose.yaml:32) y `setup` es `["sh", "/usr/local/share/stack/scripts/setup.sh"]` (compose.yaml:171). En un `sh` de
Debian, `set -eu\r` aborta con `Illegal option -`: verificado en el ensayo, `setup-1 exited with code 2` en la línea 9 de
`setup.sh`. Con los cuatro scripts en LF el mismo `setup` corre hasta el final.

**Defecto 2 — `FORWARDED_ALLOW_IPS` no es una IP, así que gunicorn no arranca.**
`compose.yaml:205` → `FORWARDED_ALLOW_IPS: ${FORWARDED_ALLOW_IPS:-caddy}`. gunicorn 26.2.0 resuelve esa lista con
`ipaddress.ip_network()`: un nombre de servicio no vale. Verificado: `web` entra en `Restarting (1)` con
`Error: 'caddy' does not appear to be an IPv4 or IPv6 network`. El commit 4029f94 (defaults mutables) quitó el `*`
correctamente pero puso un valor que gunicorn no admite. La app usa `SECURE_PROXY_SSL_HEADER` (`SITE_BEHIND_PROXY=1`,
settings.py:111-112), no el `wsgi.url_scheme` de gunicorn, así que con `127.0.0.1` la app funciona igual (verificado:
`web` healthy y `/health/` responde 200 a través de Caddy).

**Defecto 3 — `CORE_API_VERSION=latest` (`.env.example:125`) no funciona con la app `v0.1.0b1`.**
La app llama al Core API por `system/repository/catalog/findAll` (`/app/apps/libredte/services/repository_provider.py:30`,
verificado en la imagen `ghcr.io/libredte/libredte-app-slim:v0.1.0b1`). Con la imagen `latest` de
`ghcr.io/libredte/libredte-lib-core-api` la llamada responde `OperationNotFoundException: The operation findAll does not
exist in system.repository.catalog` y `setup` aborta en `manage.py seed` (verificado). Fijando el Core API al commit
`d296bfdf1be276217fbf10a813537aa84b475085` (2026-10-01, mensaje "agrega 2 nuevas operaciones") el `seed` carga
"11 tipos de DTE, 482 ítems de catálogos de emisión, 24 impuestos adicionales, 50 monedas" y `setup` sale con código 0.

**Lo que falta del Grupo A:**
- No existe `deploy/` (ni `compose.yaml` de receta, ni `.env.example`, ni `README.md` de instalación).
- No existe contrato de respaldo de Hefesto: solo los scripts de upstream (`scripts/backup.sh`, `scripts/backup-hefesto.sh`),
  que **copian el `.env` en claro** al respaldo (`docs/05-RESPALDOS-Y-RESTAURACION.md`, sección 4: artefacto `<ts>-env`)
  y no cifran el volcado ni los volúmenes con `age`.
- No existe `catalogo.yaml` (el portal usa `hefesto-mvps-coolify/apps.tsv`, que ya tiene la fila `facturacion`).
- No existe `scripts/estado-coolify.sh` ni estado de despliegue verificado.
- El destino de la base de datos no está declarado: `DB_HOST: db` (compose.yaml:54) sin modo de TLS. El verificador de
  destino rechaza el compose tal como está: `FAIL: destino no admisible: web/environment/DB_HOST host='db' sslmode=''`
  → `ERROR: modo TLS desconocido '' para 'db'.` Declarando `DB_SSLMODE: "disable"` el verificador da 0 (verificado).
- El destino al SII no está declarado: `PLUGIN_APIGATEWAYCL_API_URL: ${PLUGIN_APIGATEWAYCL_API_URL:-}` (compose.yaml:69)
  queda vacío, así que no se sabe a qué host sale el stack. El default del propio vendor es
  `https://app.apigateway.cl` (settings.py:394-396 de la imagen).

**Lo que sí está y hay que respetar:** la app maneja RUT (`contribuyentes.rut`, `models.py:288`), razón social, direcciones y
documentos electronicos; los volúmenes `media` (PDF/XML de DTE) y `state` (`secrets.env` con `SECRET_KEY` y
`FIELD_ENCRYPTION_KEY`, que cifra los certificados digitales) son **datos personales y secretos** (Ley 21.719).

## Patrones de diseño (Refactoring Guru)

**No** — la solución no amerita un patrón de diseño: es una capa de integración (receta de despliegue, guardas de destino,
contrato de respaldo, catálogo y estado) sobre un compose y unos scripts que ya existen; no se reorganiza ninguna jerarquía
de clases ni ningún flujo de estados, y el código nuevo son scripts lineales con contratos explícitos. Razón: no hay
estructura que reorganizar, solo contratos que atar.

## Nota sobre la crítica del plan (`ARQ_CRITICA_PLAN=0`)

Se sella con `ARQ_CRITICA_PLAN=0` porque esta sesión es la del constructor y no hay otra casa con cuota para criticar el
plan; **el porqué queda escrito aquí**: el plan se armó con el código real verificado (compose.yaml, .env.example,
scripts/, la imagen de la app y la del Core API) y con tres ensayos reales sobre Docker (el arranque del stack con los
scripts en CRLF, el arranque con `FORWARDED_ALLOW_IPS=caddy`, y el `seed` con `CORE_API_VERSION=latest` frente al commit
fijado). Cada criterio de aceptación de cada tarea es un comando que falla o pasa, no una afirmación.

## Docker permitido

Alcance EXACTO, y nada más:
- `docker pull` de las imágenes que ya fija el compose: `postgres:18-alpine`, `ghcr.io/libredte/libredte-app-slim:v0.1.0b1`,
  `ghcr.io/libredte/libredte-lib-core-api:d296bfdf1be276217fbf10a813537aa84b475085`.
- `docker compose up/down/run/exec/ps/logs` **solo** con el compose del repo y con proyectos de ensayo con prefijo
  `libredte-ensayo-` (volúmenes y redes propios, creados y borrados por el propio ensayo).
- `docker network create --subnet <segmento libre>` y `docker network rm` **solo** para la red del ensayo.
- `docker volume rm` **solo** para volúmenes cuyo nombre empieza por `libredte-ensayo-`.
- Prohibido: `docker compose down -v`, `docker volume rm` de cualquier otro volumen, `docker system prune`, tocar redes o
  volúmenes ajenos, `docker rm` de contenedores que no sean del ensayo.

## Tarea 1: El stack tiene que arrancar (CRLF, `FORWARDED_ALLOW_IPS`, `CORE_API_VERSION`)

**Por qué es la primera:** sin esto no hay ensayo real posible (el `setup` muere en la línea 9) ni estado de despliegue que
reportar. Es un arreglo del kit, no de la app.

Archivos a modificar:
- `scripts/setup.sh`, `scripts/lib.sh`, `scripts/entrypoint.sh`, `scripts/backup.sh`: convertir CRLF → LF **byte a byte**
  (solo el final de línea; el contenido no se toca).
- `config/caddy/Caddyfile`: convertir CRLF → LF (Caddy lo lee).
- `.gitattributes` (nuevo): `*.sh text eol=lf`, `compose.yaml text eol=lf`, `config/caddy/Caddyfile text eol=lf`,
  `overrides/*.yaml text eol=lf`, para que el CRLF no vuelva.
- `compose.yaml:205`: `FORWARDED_ALLOW_IPS: ${FORWARDED_ALLOW_IPS:-caddy}` → `${FORWARDED_ALLOW_IPS:-127.0.0.1}`, con
  comentario al lado: gunicorn solo admite IP o CIDR (un nombre de servicio lo hace fallar al arrancar); el default
  confia solo en loopback y quien quiera la IP real del cliente la fija a la CIDR de la red interna del compose.
- `.env.example:125`: `CORE_API_VERSION=latest` → `CORE_API_VERSION=d296bfdf1be276217fbf10a813537aa84b475085`, con
  comentario: commit del 2026-10-01 ("agrega 2 nuevas operaciones") que es el que trae `catalog.findAll`, la operación que
  la app usa para cargar los catálogos del SII; `latest` no la tiene y el `setup` aborta.
- `docs/03-VARIABLES-Y-COMO-OBTENERLAS.md:163`: la tabla dice `FORWARDED_ALLOW_IPS | * en web`; corregir a `127.0.0.1`
  (loopback) y explicar el motivo.

Test (nuevo) `tests/Dev/finales-de-linea.bats`:
```bash
#!/usr/bin/env bats
setup() { RAIZ="$BATS_TEST_DIRNAME/../.."; }
@test "ningun script del kit tiene CRLF" {
  run bash -c 'for f in "$1"/scripts/*.sh "$1"/config/caddy/Caddyfile; do grep -qU $'"'"'\r'"'"' "$f" && echo "$f"; done' _ "$RAIZ"
  [ "$status" -eq 0 ]; [ -z "$output" ]
}
@test "el compose no tiene CRLF" { run grep -qU $'\r' "$RAIZ/compose.yaml"; [ "$status" -eq 1 ]; }
@test "gitleaks ve el compose y las plantillas" { ... }
```
Test (nuevo) `tests/Dev/arranque-del-stack.bats`: comprobaciones estáticas (no Docker) de los tres arreglos:
- `compose.yaml` no contiene `FORWARDED_ALLOW_IPS:-caddy` y sí `FORWARDED_ALLOW_IPS:-127.0.0.1`.
- `.env.example` no contiene `CORE_API_VERSION=latest` y sí el commit `d296bfdf1be276217fbf10a813537aa84b475085`.
- `.gitattributes` fija `eol=lf` para `*.sh`.

Comando de verificación: `bats tests/Dev/finales-de-linea.bats tests/Dev/arranque-del-stack.bats`
Salida esperada: todos `ok` y `1..N` sin `not ok`.

Criterios de aceptación:
1. `grep -rU $'\r'` sobre `scripts/`, `config/caddy/Caddyfile` y `compose.yaml` no devuelve nada.
2. `docker compose ... up --no-deps setup` con `CORE_API_VERSION` fijado termina con código 0 y su log trae
   `==> Listo: LibreDTE Slim`.
3. `docker compose ... up -d web` deja el contenedor `healthy` (sin `Restarting`).

Commit: `fix(libredte): el stack no arrancaba por CRLF, por un proxy no-IP y por la Core API sin fijar`.

## Tarea 2: Receta única en `deploy/` y destino de la base declarado

Archivos a crear:
- `deploy/compose.yaml`: **copia byte a byte** de `compose.yaml` (se comprueba con `cmp` en el test; si `compose.yaml`
  cambia, la receta se regenera).
- `deploy/.env.example`: **solo nombres**. Se genera a partir de `.env.example`: por cada línea `NOMBRE=valor` se escribe
  `NOMBRE=` y se conserva el comentario de arriba. Ningún valor, ni de ejemplo.
- `deploy/README.md`: orden de instalación, qué se respalda y cada cuánto, qué pasos quedan manuales, egreso a Internet.

Archivos a modificar:
- `compose.yaml:54` (en `x-slim-env`) y `compose.yaml:364` y `compose.yaml:404` (servicios `backup` y `backup-hefesto`):
  añadir `DB_SSLMODE: "disable"` con comentario: la base interna del compose va por la red del compose, sin TLS; la
  declaración deja el destino explícito para el verificador y para el preflight.
- `compose.yaml:69`: `PLUGIN_APIGATEWAYCL_API_URL: ${PLUGIN_APIGATEWAYCL_API_URL:-}` → `${PLUGIN_APIGATEWAYCL_API_URL:-https://app.apigateway.cl}`
  con comentario: destino **declarado** del gateway de LibreDTE para las consultas al SII (el mismo default de la app,
  settings.py:394-396); lo declara el despliegue, no quien usa la aplicación; el token sigue siendo un secreto.
- `compose.yaml`: bloque de comentario en la cabecera con la **salida a Internet explícita**: de la red interna solo salen
  `setup`, `web`, `worker` y `worker-emision-masiva`, y solo hacia `https://app.apigateway.cl` (SII) y el host SMTP
  declarado; `db`, `valkey`, `libredte-lib-core-api` y `caddy` no salen.
- `compose.yaml`: servicio `setup` (líneas 180-184): añadir el bind de `./ops` en solo lectura, para que el preflight
  pueda correr dentro del contenedor.
- `scripts/setup.sh`: invocar el preflight antes de las migraciones (falla cerrado: si el destino no es el declarado, el
  `setup` sale con error y `web`/`worker` no arrancan, porque dependen de `setup: service_completed_successfully`).

Archivos a crear (guardas, copiadas byte a byte):
- `scripts/tls_destino.sh`: copia byte a byte de
  `/home/cesar/Dev/personal/mvp/hefesto-boveda-vaultwarden-sqlite/scripts/tls_destino.sh`
  (sha256 `07a15f5c870a6d2cdb5d6283444397eea186ec53550e3b9a23c64fec3d1ab1d5`). Es el **guard de destino**: local solo si es
  loopback explícito o el nombre **exacto** de un servicio del compose; remoto solo con `verify-full` y CA dedicada
  verificada; `verify-ca` se rechaza.
- `scripts/verificar_base_de_datos.sh`: copia byte a byte de
  `/home/cesar/Dev/personal/mvp/hefesto-boveda-vaultwarden-sqlite/scripts/verificar_base_de_datos.sh`
  (sha256 `c6ce70483afdbbdc351a89871c72ef067303f6979875aaf3e50b17fb1c328be2`). Es la **fuente única** de la validación del
  destino: el checker la llama, no lleva copia.

Archivos a modificar:
- `scripts/coolify-check.sh`: al final, **llamar por subproceso** al verificador (no reimplementar su lógica):
  `bash "$REPO_ROOT/scripts/verificar_base_de_datos.sh" "$REPO_ROOT/compose.yaml" "$REPO_ROOT/deploy/compose.yaml"`
  y fallar (código 1) si el verificador devuelve algo distinto de 0.

Archivo a crear (preflight):
- `ops/preflight.sh` (POSIX `sh`, corre dentro del contenedor del `setup`):
  1. El destino efectivo lo manda `PGHOSTADDR` **por encima** de `PGHOST` (libpq honra `PGHOSTADDR` sobre `PGHOST`:
     validar el host y dejar el `hostaddr` sin mirar sería mirar un sitio y conectar a otro); si no hay `PGHOST`, se usa
     `DB_HOST`.
  2. Se **rechaza** cualquier variable que pueda cambiar el destino. La conninfo se mira **entera**, con fronteras:
     `PGCONNECT_PARAMS`, `PGOPTIONS` y cualquier `*_DATABASE_URL`/`*_DSN` se rechazan si contienen `host=`, `hostaddr=` o
     `port=` (con espacios alrededor del `=` y con coma como separador: `host = 10.0.0.1` y `sslmode=require,hostaddr=1.2.3.4`
     también se rechazan). Las URL se parsean y su host tiene que ser el host validado.
  3. El modo TLS **no se inventa**: sin `DB_SSLMODE` declarado el preflight aborta.
  4. Se llama a `tls_destino.sh` con el host efectivo, el modo, la CA y la lista de servicios locales (`db`): el destino
     tiene que ser admisible. Falla cerrado.
  5. No imprime ni el RUT ni valores de secretos.

Tests (nuevos) `tests/Dev/tls_destino.bats` y `tests/Dev/preflight.bats`:
- El guard acepta `db` con `disable` (servicio local declarado) y rechaza `verify-ca`, y rechaza un host remoto con `disable`.
- El preflight, con `DB_HOST=db` y `DB_SSLMODE=disable`, sale 0.
- Con `PGHOSTADDR=10.0.0.1` y `PGHOST=db`, el preflight **falla** (manda la dirección, no el host).
- Con `PGCONNECT_PARAMS="host=otro"`, `PGCONNECT_PARAMS="host = otro"` y `PGCONNECT_PARAMS="sslmode=require,hostaddr=10.0.0.1"`,
  el preflight **falla**.
- Con `DATABASE_URL="postgres://u:p@otro/base"`, el preflight **falla**.
- Sin `DB_SSLMODE`, el preflight **falla**.

Comando de verificación:
`bats tests/Dev/tls_destino.bats tests/Dev/preflight.bats tests/Dev/deploy.bats && bash scripts/verificar_base_de_datos.sh compose.yaml deploy/compose.yaml`
Salida esperada: `ok` en todos los tests y el verificador sin salida de error y código 0.

Criterios de aceptación:
1. `cmp -s compose.yaml deploy/compose.yaml` es verdadero.
2. `deploy/.env.example` no tiene ninguna línea con valor: toda línea no comentada y no vacía casa con `^[A-Z][A-Z0-9_]*=$`.
3. `bash scripts/verificar_base_de_datos.sh compose.yaml deploy/compose.yaml` sale 0.
4. `bash scripts/coolify-check.sh` llama al verificador (se comprueba con un `PATH` simulado que devuelve un código
   distinto de 0: el checker tiene que salir con el mismo código).
5. `deploy/README.md` tiene las secciones de orden de instalación, respaldo y frecuencia, pasos manuales y egreso.

Commit: `feat(libredte): receta unica en deploy/ con destino de base y del SII declarados`.

## Tarea 3: Contrato de respaldo y restauración (probado de verdad)

**Alcance del respaldo** (decidido con el doc de upstream, `docs/05-RESPALDOS-Y-RESTAURACION.md`):
- `public.dump`: volcado de la base PostgreSQL (`pg_dump --format=custom`) → **datos personales** (contribuyentes con RUT,
  DTE emitidos) → cifrado con `age`.
- `media.tar.gz`: volumen `media` (PDF/XML de los DTE) → **datos personales** → cifrado con `age`.
- `state.tar.gz`: volumen `state` (`secrets.env` con `SECRET_KEY` y `FIELD_ENCRYPTION_KEY`, que cifra los certificados
  digitales) → **secreto** → cifrado con `age`.
- NO entra: `emision_masiva` (regenerable, decisión de upstream), `static` (lo rehace `setup`), `valkey_data` (cola y
  caché), `caddy_data`/`caddy_config` (los certificados TLS se vuelven a pedir).
- El `.env` **nunca en claro**: solo sus nombres (`env.vars`) y, si hay receptor, cifrado (`env.age`).

Archivos a crear (en `scripts/`):
- `respaldo_contrato.py`: contrato común (copia normalizada del kit hermano
  `hefesto-notas-memos-supabase/scripts/respaldo_contrato.py`, que es a su vez la copia normalizada de los demás kits:
  la misma implementación en todos es lo que hace comparables sus respaldos). Aporta: `RespaldoError` con código de
  salida, `sha256_archivo`, `receptor_age`, `exportar_env` (nombres + cifrado, **sin modo degradado en claro**),
  `cifrar_con_age`/`descifrar_con_age` (el claro va del productor al cifrador por un pipe: nunca se escribe en disco),
  `escribir_manifiesto`/`leer_manifiesto`/`verificar_checksums`/`verificar_cobertura`, `detectar_secreto_en_claro`,
  `ejecutar_check`, `opciones_restore` (`--confirmar CONFIRMAR_RESTAURACION`), `auditar` (log append-only),
  `escribir_informe` (`restore-report.json`), `verificar_miembros_tar` y `extraer_tar_seguro`
  (**solo miembros regulares**: se rechazan symlink, hard link, nodo de dispositivo y FIFO; nombres absolutos, con `/`,
  con `\`, o `.`/`..`; se valida el tar **entero** antes de escribir nada; cada miembro se crea con
  `os.open(m.name, O_WRONLY|O_CREAT|O_EXCL|O_NOFOLLOW, dir_fd=destino_fd)`, para que `O_NOFOLLOW` no baste: no basta
  porque no cubre el recorrido por `..`).
- `respaldo_firma.py`: firma **Ed25519** de la envoltura canónica (software, versión, base, estado, artefactos y todos los
  sha256) con `openssl pkeyutl -sign -rawin`; la clave pública **fijada** en `certs/respaldo-firma.pub` y la privada
  **fuera del repo** y aparte del almacenamiento de respaldo (en `~/.config/hefesto/respaldo-firma-llave.pem`, 0600).
  La envoltura firmada se guarda en un almacén de solo escritura (`RESPALDO_FIRMA_DIR`, por omisión
  `~/.local/state/hefesto-respaldo-firma`), **aparte** del directorio de respaldo. Antes de restaurar se verifica la firma
  con la clave pública fijada; si falla, no se restaura nada (código 6). Razón: el manifiesto y los sha256 viven dentro
  del respaldo, que es escribible por quien tenga el volumen; el cifrado `age` autentica al receptor, no al contenido.
- `kit_entorno.py`: piezas específicas del kit: raíz, compose, proyecto, `.env`, servicios, y `guardar_destino_tls()`
  (falla cerrado si el destino no es admisible, con el `tls_destino.sh` antes de abrir el socket).
- `kit.json`: identidad del kit (`software`, `version`, `database`), piezas, comandos de compose y variables requeridas.
- `backup.py`: para cada pieza, ejecuta el comando de compose y **cifra la salida con age**; sin receptor `age`
  configurado **no hay respaldo** (código 5, sin modo degradado); para el volcado y los volúmenes, el claro va por pipe.
  Detiene `web`, `worker` y `worker-emision-masiva` mientras vuelca y los vuelve a levantar **exactamente** los que estaban
  arriba. Escribe `data.tar.gz` (con las piezas cifradas dentro), `SHA256SUMS`, `env.vars`, `env.age`, `COMPLETED`,
  `manifest.json` y la firma.
- `restore.py`: sin `--confirmar CONFIRMAR_RESTAURACION` no escribe nada (`--dry-run` simula). Valida el manifiesto, los
  sha256, la marca `COMPLETED` y **la firma** antes de tocar el destino. **Destino ocupado → código 5**: se cuenta las
  tablas de `public` **con `--dbname` de la misma base** que luego recibe el `pg_restore`, y se compara con la **línea base
  leída de la imagen** (un PostgreSQL recién creado no trae tablas sembradas: leerla de una lista fija hace que la
  restauración aborte siempre en producción); si el conteo falla, es **error**, nunca "0 tablas". Extrae con
  `O_EXCL|O_NOFOLLOW` y `dir_fd`. Deja `restore-report.json` y `logs/restore-audit.log` **sin valores de secretos y sin RUT**
  (solo rutas del respaldo, sha256, identidad del kit y resultado).
- `check_backup.py`: verifica el respaldo (manifiesto, cobertura, sha256, `COMPLETED`, `SHA256SUMS`, firma y ausencia de
  material sensible en claro). Las piezas personales en claro **no pueden existir** dentro del respaldo: código 4.
- `docs/CONTRATO-RESPALDO.md`: el contrato por escrito (qué entra, qué no, cada cuánto, cómo se verifica, cómo se
  restaura, códigos de salida).
- `certs/respaldo-firma.pub`: clave pública Ed25519 fijada (la privada NO se versiona).

Tests (nuevo) `tests/Dev/backup_restore.bats` (sin Docker, sobre un respaldo sintético):
- Sin receptor `age` → `backup.py` sale 5 y **no** escribe piezas en claro.
- Con receptor → el respaldo existe, `manifest.json` trae las cinco claves y `status: completed`.
- `check_backup.py` sale 0 sobre el respaldo recién hecho.
- Si se cambia un byte de una pieza → `check_backup.py` sale 2.
- Si se introduce un `.env` en claro → `check_backup.py` sale 4.
- Si se rompe la firma → `check_backup.py` sale 6.
- `restore.py` sin `--confirmar` sale 3 y no escribe nada.
- `restore.py --dry-run` valida y no escribe.
- La auditoría y el `restore-report.json` **no contienen** el RUT de prueba (se comprueba con `grep -F`).

Comando de verificación: `bats tests/Dev/backup_restore.bats && python3 -m py_compile scripts/backup.py scripts/restore.py scripts/check_backup.py scripts/respaldo_contrato.py scripts/respaldo_firma.py scripts/kit_entorno.py`
Salida esperada: todos `ok`; `py_compile` sin salida.

Criterios de aceptación:
1. Ninguna pieza personal existe en claro dentro del respaldo (verificado por `check_backup.py` y por un `grep` del tar).
2. La firma se verifica antes de escribir en el destino; con la firma rota no se restaura (código 6).
3. `restore.py` sobre un destino con tablas sale 5 y no borra nada.

Commit: `feat(libredte): contrato de respaldo cifrado con age y firmado con Ed25519`.

## Tarea 4: Catálogo del portal y datos personales

Archivos a crear:
- `catalogo.yaml`: la entrada del kit (id, software + licencia + SPDX, imagen y digest, fuentes, base de datos, estado,
  URL, receta, variables, documentación, despliegue, respaldo, secretos, datos personales). Referencia de forma:
  `hefesto-notas-memos-supabase/catalogo.yaml`. Lo que **no** se pueda determinar se deja como hueco documentado, no se
  inventa.
- `docs/DATOS-PERSONALES.md`: qué datos personales maneja el kit (RUT, razón social, dirección, emails, documentos
  electrónicos emitidos, y los certificados digitales del contribuyente), con qué base legal y con qué control de acceso, y
  **por qué** el RUT es dato personal y por qué el respaldo lo cifra. El RUT **no** va a los logs ni al
  `restore-report.json`.

Tests (nuevo) `tests/Dev/catalogo.bats`:
- `catalogo.yaml` existe y es YAML válido (se parsea con `python3 -c "import yaml,sys; yaml.safe_load(open(...))"`; si
  `yaml` no está, se comprueba con un parser mínimo de claves).
- Tiene las claves `id`, `software`, `licencia.spdx`, `receta`, `variables`, `documentacion`, `despliegue`, `respaldo`,
  `secretos` y `datos_personales`.
- `receta` y `variables` apuntan a ficheros que **existen** (`deploy/compose.yaml`, `deploy/.env.example`).
- `id` es `hefesto-facturacion-chile-libredte`.
- La sección de despliegue dice el estado real (verificado en la tarea 5) y la fecha.

Comando de verificación: `bats tests/Dev/catalogo.bats`
Salida esperada: todos `ok`.

Criterios de aceptación:
1. `catalogo.yaml` es válido y todas las rutas que declara existen.
2. `docs/DATOS-PERSONALES.md` nombra el RUT, el motivo por el que es dato personal y el control de acceso.

Commit: `feat(libredte): entrada de catalogo y politica de datos personales`.

## Tarea 5: Estado de despliegue verificado y ensayo real del respaldo

Archivos a crear:
- `scripts/estado-coolify.sh`: copia byte a byte de
  `/home/cesar/Dev/personal/mvp/hefesto-traducciones-libretranslate/scripts/estado-coolify.sh`
  (sha256 `aef98d291c36fc8420784d1e37072d4ddb9de9c2ad3b2cebeb4caac297e97c1a`): consulta de **solo lectura** a la API del
  panel, token en fichero 0600 y **nunca en argv**, `curl -q` como primer argumento, URL parseada, loopback exacto, sin
  seguir redirecciones, y en modo SSH la URL no se interpola en el shell remoto.
- `tests/Dev/estado_coolify.bats`: el script no imprime el token, rechaza una URL con usuario/contraseña, rechaza
  `http://` a un host que no es loopback ni el peer declarado, y no sigue redirecciones.
- `tests/compose.ensayo.yaml` (nuevo): override **solo del ensayo**: todos los servicios a una red externa que crea el
  script (el pool de direcciones de Docker de este host está agotado).
- `tests/ensayo-restauracion.sh` (nuevo): el **ensayo real**, con Docker:
  1. Red con segmento libre (10.216.100-250, el que no esté en `docker network inspect` ni en `ip route`).
  2. Proyecto origen: `db`, `valkey` y `libredte-lib-core-api` arriba; `setup` completa migraciones y catálogos; se meten
     **datos sintéticos** (un contribuyente con RUT y un DTE) por `psql`; se pone un fichero en `media` y un secreto en
     `state`.
  3. `backup.py` con receptor `age` → respaldo en un directorio **fuera del repo** (`~/.cache/hefesto-libredte-ensayos`).
  4. `check_backup.py` → 0.
  5. Proyecto **destino NUEVO** (otro `-p`): `db` recién creado desde la imagen (sin tablas) y volúmenes vacíos.
  6. `restore.py --confirmar` → restaura la base y los volúmenes; se comprueba que **vuelve** el contribuyente con su RUT
     y el fichero de `media`, y que la fila se cuenta en la base correcta.
  7. `restore.py` otra vez sobre el destino ya ocupado → **código 5** y nada sobrescrito.
  8. Se limpian **solo** los contenedores, la red y los volúmenes del ensayo.

Comandos de verificación:
`bash tests/ensayo-restauracion.sh` y `bats tests/Dev/estado_coolify.bats`
Salida esperada: el ensayo imprime `[ensayo] OK` y sale 0; los tests `ok`.

Criterios de aceptación:
1. El ensayo se ejecutó de verdad (contenedores levantados, datos metidos, datos vueltos) y su salida está en
   `verificacion.txt`.
2. El estado de Coolify está **consultado** (o, si el panel no responde, la razón exacta queda escrita) y el mismo estado
   está en `catalogo.yaml`.

Commit: `feat(libredte): estado de despliegue verificado y ensayo real del respaldo`.

## Fuera de alcance

- No tocar la app de LibreDTE ni el Core API (son de terceros): el `seed` que falla con `CORE_API_VERSION=latest` se
  resuelve **fijando el commit**, no parcheando la app.
- No cambiar el esquema de la base ni los catálogos del SII.
- No publicar nada: **nada de push, PR, merge, release ni despliegue**. Solo commits locales en la rama.
- No tocar `hefesto-mvps-coolify/apps.tsv` (la fila `facturacion` ya existe y coincide) ni el portal.
- No tocar los volúmenes, redes o contenedores que no sean del ensayo.
- No incluir en el `.env` de ejemplo ningún valor, ni de ejemplo: los certificados del SII, los tokens del gateway y el
  `FIELD_ENCRYPTION_KEY` van **siempre** por variable de entorno o gestor, nunca en el repo, ni en las plantillas, ni en
  los logs, ni en los mensajes de error.
- No tocar `COPYING` ni los dos documentos con CRLF: no los ejecuta nadie y convertirlos es ruido en el diff.

PLAN_LISTO
