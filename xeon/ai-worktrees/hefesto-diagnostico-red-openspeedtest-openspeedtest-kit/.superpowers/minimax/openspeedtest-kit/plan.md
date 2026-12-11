# Kit hefesto-diagnostico-red-openspeedtest — Grupo A (integración)

Repo: `/home/cesar/Dev/personal/mvp/hefesto-diagnostico-red-openspeedtest`
Rama: `feature/minimax-openspeedtest-kit` (desde `origin/main` = 54678c3)
Worktree: `/home/cesar/ai-worktrees/hefesto-diagnostico-red-openspeedtest-openspeedtest-kit`

**Por qué se sella con `ARQ_CRITICA_PLAN=0`**: esta sesión es la del constructor (MiniMax) y no tiene
una cadena de críticos de otra casa disponible con credenciales (copilot/deepseek/opus), así que la
crítica del plan no se puede ejecutar. El plan no se apoya en criterio propio: replica el contrato
de respaldo **ya cerrado y probado** de los kits del Grupo A (`hefesto-finanzas-actual-budget`,
`hefesto-boletines-listmonk-supabase`), copia los tres guards **byte a byte** con su sha256, y la
puerta de destinos se ha **verificado empíricamente** contra la imagen fijada de Caddy antes de
escribir el plan (tabla de resultados en «Diagnóstico»). La revisión posterior de la implementación
sigue siendo obligatoria (`ARQUITECTO_CADENA=minimax bash $S/claude-arquitecto.sh revisar
openspeedtest-kit`).

## Diagnóstico

Hoy el kit tiene el compose, la puerta Basic Auth y un contrato de respaldo **propio, sin firmar y con
el `.env` en claro**. Faltan la receta única (`deploy/`), el contrato común de respaldo, la entrada de
catálogo y el estado de despliegue; y falta, sobre todo, la **puerta de destinos medibles**: el cliente
de OpenSpeedTest deja elegir por URL el servidor contra el que se mide.

Ficheros y líneas (verificados en el worktree, base 54678c3):

- `compose.yaml:1-52` — Compose de la raíz. `app` (líneas 2-18) en la red `backend` `internal: true`
  (línea 50-52) → **el motor no tiene egreso**; `gateway` (líneas 19-49) hace de puerta con
  `basic_auth` y `reverse_proxy app:3000` (`ops/Caddyfile:6-11`, `ops/Caddyfile:19`). Sin `ports:`.
  No declara `DIAGNOSTICO_DESTINOS` ni monta ningún índice propio.
- `ops/Caddyfile:1-33` — `basic_auth` (líneas 7-9) y `reverse_proxy` (línea 19). **No hay ninguna
  comprobación del destino de la medición**: cualquier `?h=` o `?host=` pasa de largo.
- `ops/gateway-start.sh:1-5` — valida usuario y hash bcrypt y arranca Caddy. No valida destinos.
- `scripts/common.py:4` — `CONFIG=['.env','compose.yaml','compose.bootstrap.yaml','ops/Caddyfile','ops/gateway-start.sh']`:
  **el `.env` (con el hash bcrypt de la contraseña) entra en el respaldo en claro**.
- `scripts/backup.py:10` — escribe `manifest.json` con `{'product','version','status','sha256'}`:
  sin `software`/`database`, sin `backup_id`, **sin firma**: los sha256 viven en el mismo directorio
  escribible que los artefactos, así que no autentican nada. Tampoco escribe manifiesto `failed` si
  el respaldo se interrumpe.
- `scripts/common.py:6-13` — `verify()` no exige firma, no comprueba cobertura y no distingue
  «manifiesto inválido» (2) de «secreto en claro» (4).
- `scripts/restore_config.py:1-9` — restaura con `shutil.copy2` (no usa `O_EXCL|O_NOFOLLOW`, sí
  sobrescribe), **no exige `--confirmar`**, no valida la firma y no deja informe ni auditoría. Y
  `scripts/restore.py` no existe.
- `scripts/coolify-check.sh:1-10` — valida el contrato Coolify (puntos 1 y 2) pero **no llama a
  ningún verificador de destino por subproceso**.
- `.env.example:1-2` — `BASIC_AUTH_USER=hefesto` y un placeholder de hash: **trae valores**, y la
  receta exige solo nombres.
- `CATALOGO.md:1-6` — la entrada de catálogo es una tabla Markdown sin licencia SPDX, sin receta, sin
  variables, sin respaldo y sin estado de despliegue. No existe `catalogo.yaml`.
- `scripts/tls_destino.sh`, `scripts/verificar_base_de_datos.sh`, `scripts/estado-coolify.sh` — **no
  existen** en el repo.
- `README.md` «Estado» — dice literalmente que no se ejecutó Docker.

**El vector de seguridad (lo que este kit no puede saltarse).** El cliente de OpenSpeedTest v2.5.4
que trae la imagen fijada `openspeedtest/latest:v2.0.6@sha256:a6a7e3b3…` trae en su configuración
inline (extracto literal de `/usr/share/nginx/html/index.html` de la imagen, sha256
`0832c33bb08d49727db0ea1cbe6124d033424f9514ebc7e50422ec5aa1073064`):

- `var selectServer = true;` → el JS lee los parámetros `?h=` y `?host=` (el `index.html` del
  upstream baja **toda** la URL a minúsculas antes de parsear el query) y, si el valor encaja con
  `https?://…`, **reemplaza la lista de servidores**: la medición pasa a hacerse contra ese host.
- `var saveDataURL = "//yourDatabase.Server.com:4500/save?data=";` con `var saveData = false;` →
  si alguien activa `saveData`, el navegador **POSTea las mediciones a una URL libre**.
- `var stressTest = true;`, `var enableRun = true;`, `var setHTTPReq = true;` → parámetros de URL que
  dejan al cliente fijar duración y concurrencia de la prueba (consumo de recursos del servidor).

Es decir: el **cliente decide a qué host/URL se mide**. Este kit tiene que invertir eso: el conjunto
de destinos medibles es **fijo y declarado en la configuración/compose**, la UI no tiene campo libre
de destino y el servidor **rechaza** cualquier destino que no esté en la lista.

**Estado de la puerta, verificado empíricamente antes de planificar** (contenedor efímero de la
imagen fijada `caddy:2-alpine@sha256:d8542f48…`, que trae `http.matchers.expression`):

| petición | resultado |
| --- | --- |
| `/` | 200 |
| `/?h=http://evil.example` | 400 |
| `/?host=http://evil.example` | 400 |
| `/?h=https://speed.ejemplo.cl` (en la lista) | 200 |
| `/?h=HTTPS://Speed.Ejemplo.CL` (en la lista, otra caja) | 200 |

O sea: el matcher `expression` (CEL) con `{http.request.uri.query.h}` y `.lowerAscii()` funciona en
la imagen fijada y distingue la lista de lo demás. La puerta se monta encima, sin reescribir el
cliente.

## Patrones de diseño (Refactoring Guru)

**No**. La solución es configuración y scripts de un kit autocontenido (compose + shell + Python), no
un problema de estructura de objetos: no hay jerarquía de clases que reorganizar ni responsabilidades
que repartir. El único patrón con nombre cercano (fachada sobre el `backup`/`restore`) es el contrato
de respaldo común **ya cerrado y copiado byte a byte** de los kits del Grupo A, que no es un patrón
de refactoring.guru sino un contrato normativo ya vigente. Forzar aquí un patrón de diseño añadiría
capas sin resolver nada.

## Datos de cliente: no

## Docker permitido

Alcance **EXACTO** (nada fuera de esta lista):

- `docker pull` de estas **dos** imágenes, fijadas por digest, y de ninguna otra:
  - `openspeedtest/latest:v2.0.6@sha256:a6a7e3b3e9e93cfe7b9b2eb49c60b2a93644149a0a600845d4df57148b193ff6`
  - `caddy:2-alpine@sha256:d8542f48d34a9cf4e4c11a478865229840e87e4c96ea3f439101f31a5d35f75f`
- `docker create` + `docker cp` + `docker rm` de la imagen de OpenSpeedTest **solo** para extraer
  `/usr/share/nginx/html/index.html` y compararlo con `ops/index.html`.
- `docker run --rm --network none` de la imagen de Caddy **solo** para `caddy validate` / `caddy adapt`
  sobre la configuración del kit.
- `docker compose -f compose.yaml -f compose.bootstrap.yaml up -d` y `down` con el proyecto local
  `hefesto-diagnostico-openspeedtest`, publicado **solo** en `127.0.0.1:8119` (loopback), para el
  ensayo real de la tarea 6.
- **Prohibido**: cualquier otra imagen, cualquier otro compose, `docker push`, `docker system prune`,
  montajes fuera del repo, publicar en la red pública, tocar proyectos ajenos o puertos ajenos.

## Tarea 1: Receta única de despliegue (`deploy/`)

**Ficheros a crear**: `deploy/compose.yaml`, `deploy/.env.example`, `deploy/README.md`,
`deploy/compose.bootstrap.yaml`, `tests/ayudante.bash`, `tests/receta.bats`.

**Qué cambiar**

1. `deploy/compose.yaml` — copia del `compose.yaml` de la raíz **con una sola diferencia**: los binds
   `./ops` pasan a `../ops` porque las rutas relativas se resuelven desde `deploy/`. Cuando la tarea 2
   añada `./ops/index.html` al servicio `app`, el bind pasa a `../ops/index.html`. **No hay copias de
   `ops/` dentro de `deploy/`**: la receta usa las de la raíz.
2. `deploy/.env.example` — **solo nombres, nunca valores**, y **todas** las variables que usa el
   compose:
   ```
   BASIC_AUTH_USER=
   BASIC_AUTH_HASH=
   DIAGNOSTICO_DESTINOS=
   ```
3. `deploy/README.md` — orden de instalación (1. variables; 2. hash bcrypt; 3. `docker compose
   config`; 4. alta en Coolify apuntando a `deploy/compose.yaml`; 5. dominio HTTPS al servicio
   `gateway` puerto 8080; 6. aceptación), **qué se respalda y cada cuánto** (configuración, a diario;
   el `.env` no viaja en claro), **qué pasos quedan manuales** (alta en Coolify, DNS, certificados) y
   **la nota de que este kit no tiene base de datos**: no se declaran `PGHOST`, `PGPORT`,
   `PGDATABASE`, `PGSSLMODE` ni `PGSSLROOTCERT` en ningún sitio (declararlos sería afirmar una base
   de datos que no existe, y el propio guard los rechazaría con `sin_dsn`).
4. `deploy/compose.bootstrap.yaml` — copia **byte a byte** del `compose.bootstrap.yaml` de la raíz.
5. `.env.example` de la raíz — pasa a **solo nombres** (quitan `BASIC_AUTH_USER=hefesto` y el
   placeholder del hash): `BASIC_AUTH_USER=`, `BASIC_AUTH_HASH=`, `DIAGNOSTICO_DESTINOS=`.

**Test (completo)** — `tests/ayudante.bash`:

```bash
# ayudante: kit de pruebas aislado para este repo.
# Nunca toca el .env real ni Docker real.
RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
export RAIZ
export HEFESTO_KIT_TEST=1

preparar_kit() {
  KIT="$BATS_TEST_TMPDIR/kit"
  mkdir -p "$KIT/scripts"
  cp "$RAIZ"/scripts/*.py "$KIT/scripts/"
  for extra in compose.yaml compose.bootstrap.yaml; do
    [ -f "$RAIZ/$extra" ] && cp "$RAIZ/$extra" "$KIT/$extra"
  done
  [ -d "$RAIZ/ops" ] && cp -R "$RAIZ/ops" "$KIT/ops"
  [ -d "$RAIZ/certs" ] && cp -R "$RAIZ/certs" "$KIT/certs"
  mkdir -p "$KIT/backups"
  HASH='$2a$12$'"$(printf 'a%.0s' $(seq 1 53))"
  printf 'BASIC_AUTH_USER=prueba\nBASIC_AUTH_HASH=%s\n' "$HASH" > "$KIT/.env"
  chmod 600 "$KIT/.env"
  export KIT
}
```

`tests/receta.bats`:

```bash
#!/usr/bin/env bats
# Contrato de la receta de despliegue (deploy/).

# Unica diferencia admitida entre la receta y el compose de la raiz: las rutas
# relativas de los binds, que en deploy/ apuntan un nivel mas arriba.
AJUSTE_RUTAS='s#\[\./ops:#[../ops:#; s#\./ops/index\.html:#../ops/index.html:#'

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
}

@test "deploy/compose.yaml es el compose de la raiz (la receta no diverge de lo que valida la CI)" {
  if [ -n "$AJUSTE_RUTAS" ]; then
    diff <(sed -E "$AJUSTE_RUTAS" "$RAIZ/compose.yaml") "$RAIZ/deploy/compose.yaml"
  else
    cmp "$RAIZ/compose.yaml" "$RAIZ/deploy/compose.yaml"
  fi
}

@test "deploy/compose.bootstrap.yaml es copia exacta del de la raiz" {
  cmp "$RAIZ/compose.bootstrap.yaml" "$RAIZ/deploy/compose.bootstrap.yaml"
}

@test "deploy/.env.example solo declara nombres, nunca valores" {
  run grep -nE '^[[:space:]]*[A-Za-z_][A-Za-z0-9_]*=[^[:space:]]' "$RAIZ/deploy/.env.example"
  [ "$status" -eq 1 ]
}

@test "deploy/.env.example declara todas las variables que usa el compose" {
  faltan=""
  for var in $(grep -oE '\$\{[A-Za-z_][A-Za-z0-9_]*' "$RAIZ/compose.yaml" | cut -c3- | sort -u); do
    grep -qE "^${var}=" "$RAIZ/deploy/.env.example" || faltan="$faltan $var"
  done
  [ -z "$faltan" ] || { echo "faltan en deploy/.env.example:$faltan"; false; }
}

@test "el .env.example de la raiz solo declara nombres, nunca valores" {
  run grep -nE '^[[:space:]]*[A-Za-z_][A-Za-z0-9_]*=[^[:space:]]' "$RAIZ/.env.example"
  [ "$status" -eq 1 ]
}

@test "ningun compose declara variables de base de datos: este kit no tiene base" {
  run grep -nE 'PGHOST|PGPORT|PGDATABASE|PGSSLMODE|PGSSLROOTCERT|PGUSER|PGPASSWORD' \
      "$RAIZ/compose.yaml" "$RAIZ/deploy/compose.yaml"
  [ "$status" -eq 1 ]
}

@test "el README de la receta declara el orden de instalacion, el respaldo y los pasos manuales" {
  for clave in 'Orden de instalaci' 'Respaldo' 'manuales'; do
    grep -qiE "$clave" "$RAIZ/deploy/README.md" || { echo "falta $clave"; false; }
  done
}
```

**Comando de verificación**

```
bats tests/receta.bats
```

Salida esperada: `ok 1..6` y los seis tests en verde. El rojo de la Tarea 1 es el mismo comando con
`--rojo` (falla porque `deploy/` no existe).

**Criterios de aceptación**: `deploy/` existe con los cuatro ficheros; `deploy/compose.yaml` solo se
difiere del de la raíz en las rutas de los binds; `deploy/.env.example` y `.env.example` no tienen
ningún valor; `deploy/.env.example` cubre todas las `${VAR}` del compose; ningún compose declara
variables `PG*`; `deploy/README.md` tiene orden de instalación, respaldo y pasos manuales.

## Tarea 2: Destinos medibles fijos (la puerta que este kit no puede saltarse)

**Ficheros a crear**: `ops/index.html`, `ops/destinos.sh`, `ops/preflight.sh`, `tests/destinos.bats`.
**Ficheros a modificar**: `ops/Caddyfile`, `ops/gateway-start.sh`, `compose.yaml`.

**Qué cambiar**

1. `ops/index.html` — el `index.html` de la imagen fijada (`/usr/share/nginx/html/index.html`, sha256
   `0832c33bb08d49727db0ea1cbe6124d033424f9514ebc7e50422ec5aa1073064`, 167 líneas) **con solo estos
   cambios** en su bloque de configuración inline, y un comentario de cabecera que explique el
   endurecimiento y conserve la atribución MIT de OpenSpeedTest:
   - `var saveDataURL = "//yourDatabase.Server.com:4500/save?data=";` → `var saveDataURL = "";`
   - `var selectServer = true;` → `var selectServer = false;`
   - `var stressTest = true;` → `var stressTest = false;`
   - `var enableRun = true;` → `var enableRun = false;`
   - `var setHTTPReq = true;` → `var setHTTPReq = false;`
   - `var openSpeedTestServerList` **se deja como está** (rutas relativas `downloading`/`upload`: el
     destino es siempre el origen propio).
   Se **no** tocan `setPingSamples`, `setPingTimeout`, `enableClean` ni `selectTest`: son parámetros
   de medición del cliente, sin efecto en el servidor.
2. `ops/destinos.sh` — genera la puerta de destinos. POSIX `sh`, sin estado. Contrato:
   - **Uso**: `sh ops/destinos.sh RUTA_SNIPPET`; lee la lista de `DIAGNOSTICO_DESTINOS` (lista de
     orígenes exactos separados por comas).
   - **Valida** cada entrada contra `^https?://[a-z0-9]([a-z0-9.-]*[a-z0-9])?(:[0-9]{1,5})?$`: origen
     exacto, en minúsculas, **sin** credenciales, **sin** ruta y **sin** comodines. Cualquier otra
     cosa → mensaje a stderr y **exit 1** (falla cerrado).
   - **Escribe** en `RUTA_SNIPPET` un fragmento de Caddyfile:
     ```
     # Destinos medibles declarados (DIAGNOSTICO_DESTINOS).
     # Vacia: solo se mide contra el origen propio (el indice usa rutas relativas).
     # Un parametro de destino (h/H/host/Host) que no este en la lista se rechaza con 400.
     @destino_ajeno expression ({http.request.uri.query.h} != "") || ({http.request.uri.query.H} != "") || ({http.request.uri.query.host} != "") || ({http.request.uri.query.Host} != "")
     respond @destino_ajeno 400
     ```
     y, con lista no vacía, cada cláusula pasa a ser
     `({http.request.uri.query.CLAVE} != "" && {http.request.uri.query.CLAVE}.lowerAscii() != "ORIGEN")`
     para cada origen de la lista y cada una de las cuatro claves `h`, `H`, `host`, `Host`.
   - Sale 0 solo si la lista es admisible.
3. `ops/preflight.sh` — **preflight del gateway** (se ejecuta antes de abrir el socket):
   - valida `BASIC_AUTH_USER` (`^[A-Za-z0-9_-]{3,40}$`) y `BASIC_AUTH_HASH`
     (`^\$2[aby]\$12\$[./A-Za-z0-9]{53}$`);
   - genera la puerta con `sh /ops/destinos.sh /tmp/destinos.caddy`; si esa llamada falla, **aborta**;
   - ejecuta `caddy validate --config /ops/Caddyfile --adapter caddyfile`; si no valida, **aborta**
     (falla cerrado);
   - `exec sh /ops/gateway-start.sh`.
4. `ops/gateway-start.sh` — se queda **solo** con el arranque (`exec caddy run --config /ops/Caddyfile
   --adapter caddyfile`): las validaciones viven en el preflight, no duplicadas en dos sitios.
5. `ops/Caddyfile` — añade, antes del `reverse_proxy`:
   ```
       # Destinos medibles: la lista la declara DIAGNOSTICO_DESTINOS y la escribe
       # ops/destinos.sh en /tmp/destinos.caddy. Un parametro de destino que no
       # este en la lista se rechaza con 400.
       import /tmp/destinos.caddy
   ```
6. `compose.yaml` (y `deploy/compose.yaml` en la tarea 1, que se regenera aquí):
   - `gateway.environment`: añade `DIAGNOSTICO_DESTINOS: ${DIAGNOSTICO_DESTINOS:-}`;
   - `gateway.entrypoint`: `sh /ops/preflight.sh` (en vez de `sh /ops/gateway-start.sh`);
   - `app.volumes`: añade `- ./ops/index.html:/usr/share/nginx/html/index.html:ro` (el índice
     endurecido tapa el de la imagen; el resto de assets sigue viniendo de la imagen fijada por
     digest).

**Test (completo)** — `tests/destinos.bats`:

```bash
#!/usr/bin/env bats
# El conjunto de destinos medibles es fijo y declarado; la UI no tiene campo
# libre de destino y el servidor rechaza lo que no este en la lista.

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  SNIPPET="$BATS_TEST_TMPDIR/destinos.caddy"
}

@test "el indice del kit no deja elegir el servidor de la medicion" {
  grep -q 'var selectServer = false;' "$RAIZ/ops/index.html"
  grep -q 'var saveData = false;' "$RAIZ/ops/index.html"
  grep -q 'var saveDataURL = "";' "$RAIZ/ops/index.html"
  grep -q 'var stressTest = false;' "$RAIZ/ops/index.html"
  grep -q 'var enableRun = false;' "$RAIZ/ops/index.html"
  grep -q 'var setHTTPReq = false;' "$RAIZ/ops/index.html"
}

@test "el indice del kit no conserva ninguna URL de destino libre" {
  run grep -nE 'yourDatabase\.Server\.com|selectServer = true|saveData = true|saveDataURL = "[^"]' \
      "$RAIZ/ops/index.html"
  [ "$status" -eq 1 ]
}

@test "el indice del kit mide contra su propio origen (rutas relativas)" {
  grep -q '"Download":"downloading"' "$RAIZ/ops/index.html"
  grep -q '"Upload":"upload"' "$RAIZ/ops/index.html"
}

@test "el compose declara el conjunto de destinos y monta el indice endurecido" {
  grep -q 'DIAGNOSTICO_DESTINOS' "$RAIZ/compose.yaml"
  grep -q './ops/index.html:/usr/share/nginx/html/index.html:ro' "$RAIZ/compose.yaml"
}

@test "el compose no publica ningun puerto y deja el motor sin egreso" {
  run grep -nE '^[[:space:]]+ports:' "$RAIZ/compose.yaml"
  [ "$status" -eq 1 ]
  grep -q 'internal: true' "$RAIZ/compose.yaml"
}

@test "la puerta se genera para una lista vacia: se rechaza cualquier parametro de destino" {
  DIAGNOSTICO_DESTINOS="" run sh "$RAIZ/ops/destinos.sh" "$SNIPPET"
  [ "$status" -eq 0 ]
  grep -q 'http.request.uri.query.h} != ""' "$SNIPPET"
  grep -q 'http.request.uri.query.Host} != ""' "$SNIPPET"
  grep -q 'respond @destino_ajeno 400' "$SNIPPET"
}

@test "la puerta acepta solo los destinos declarados" {
  DIAGNOSTICO_DESTINOS="https://speed.ejemplo.cl" run sh "$RAIZ/ops/destinos.sh" "$SNIPPET"
  [ "$status" -eq 0 ]
  grep -q 'lowerAscii() != "https://speed.ejemplo.cl"' "$SNIPPET"
  grep -q 'respond @destino_ajeno 400' "$SNIPPET"
}

@test "la puerta rechaza un destino que no es un origen exacto" {
  DIAGNOSTICO_DESTINOS="https://speed.ejemplo.cl/ruta" run sh "$RAIZ/ops/destinos.sh" "$SNIPPET"
  [ "$status" -ne 0 ]
  DIAGNOSTICO_DESTINOS="https://user:clave@speed.ejemplo.cl" run sh "$RAIZ/ops/destinos.sh" "$SNIPPET"
  [ "$status" -ne 0 ]
  DIAGNOSTICO_DESTINOS="*" run sh "$RAIZ/ops/destinos.sh" "$SNIPPET"
  [ "$status" -ne 0 ]
}

@test "la puerta cubre las cuatro variantes de la clave de destino" {
  DIAGNOSTICO_DESTINOS="" run sh "$RAIZ/ops/destinos.sh" "$SNIPPET"
  for clave in h H host Host; do
    grep -q "http.request.uri.query.$clave" "$SNIPPET" || { echo "falta la clave $clave"; false; }
  done
}

@test "el gateway arranca con el preflight y el Caddyfile importa la puerta" {
  grep -q '/ops/preflight.sh' "$RAIZ/compose.yaml"
  grep -q 'import /tmp/destinos.caddy' "$RAIZ/ops/Caddyfile"
}
```

**Comando de verificación**

```
bats tests/destinos.bats
```

Salida esperada: `ok 1..10` y los diez tests en verde. El rojo es el mismo comando con `--rojo`.

**Criterios de aceptación**: el índice del kit no deja elegir destino ni enviar resultados a una URL
libre; el compose declara `DIAGNOSTICO_DESTINOS` y monta el índice endurecido; el compose no publica
puertos y el motor queda en red `internal`; `ops/destinos.sh` genera una puerta que rechaza con 400
cualquier parámetro de destino fuera de la lista y aborta con lista mal formada; el gateway valida su
configuración antes de arrancar.

## Tarea 3: Contrato de respaldo, restauración y verificación (probado de verdad)

**Ficheros a crear**: `scripts/respaldo_contrato.py`, `scripts/respaldo_firma.py`,
`scripts/respaldo_firma_cli.py`, `certs/respaldo-firma.pub`, `docs/CONTRATO-RESPALDO.md`,
`tests/backup_restore.bats`.
**Ficheros a modificar**: `scripts/common.py`, `scripts/backup.py`, `scripts/check_backup.py`,
`docs/RESPALDOS.md`, `.gitignore`.
**Ficheros a retirar**: `scripts/restore_config.py` (lo sustituye `scripts/restore.py`; dos contratos
para lo mismo son una trampa).

**Qué cambiar**

1. `scripts/respaldo_contrato.py`, `scripts/respaldo_firma.py`, `scripts/respaldo_firma_cli.py` —
   **copiados byte a byte** del módulo común ya cerrado en los kits del Grupo A
   (`hefesto-finanzas-actual-budget/scripts/`). Aportan: manifiesto con las cinco claves
   (`software`, `version`, `database`, `sha256`, `status`), `.env` **nunca en claro** (solo `env.vars`
   con los nombres y, si hay receptor `age`, `env.age` cifrado), firma **Ed25519** de la envoltura
   canónica con la clave pública **fijada** en `certs/respaldo-firma.pub`, almacen de firma aparte
   (`RESPALDO_FIRMA_DIR`), escritura con `O_EXCL|O_NOFOLLOW`, y los códigos de salida
   0/1/2/3/4/5/6.
2. `scripts/common.py` — identidad del kit y lista de configuración:
   ```python
   SOFTWARE = "hefesto-diagnostico-red"
   VERSION = "2.0.6"
   DATABASE = "ninguna"      # este kit no tiene base de datos
   CONFIG = ["compose.yaml", "compose.bootstrap.yaml",
             "ops/Caddyfile", "ops/gateway-start.sh", "ops/preflight.sh",
             "ops/destinos.sh", "ops/index.html"]
   ```
   `verify()` delega en `respaldo_contrato.ejecutar_check`.
3. `scripts/backup.py` — respalda la **configuración** (sin `.env` en claro), escribe el manifiesto
   firmado y, si el respaldo se interrumpe, un manifiesto `status: failed` (no restaurable).
4. `scripts/check_backup.py` — verifica manifiesto, firma, sha256, cobertura y ausencia de material
   sensible en claro. Códigos: 0 íntegro, 1 uso, 2 integridad, 4 secreto en claro, 6 firma ausente o
   inválida.
5. `scripts/restore.py` — exige `--confirmar CONFIRMAR_RESTAURACION` (sin él, código 3), admite
   `--dry-run`, valida manifiesto + firma + sha256 **antes** de escribir, **exige destino nuevo**
   (`restaurado/`, si existe → código 5), escribe cada fichero con `O_EXCL|O_NOFOLLOW` y deja
   `restore-report.json` y `logs/restore.log`. No arranca ni modifica ningún servicio.
6. `certs/respaldo-firma.pub` — la **clave pública fijada**. Se versiona con las instrucciones de
   generación del par (la **privada** vive fuera del repo y fuera del almacenamiento de respaldo).
7. `docs/CONTRATO-RESPALDO.md` — el contrato: qué se respalda, cada cuánto, los códigos de salida,
   el flujo de firma, y que **este kit no tiene base de datos y no produce tar**: sus piezas son
   ficheros regulares y la cobertura del manifiesto se comprueba fichero a fichero.
8. `docs/RESPALDOS.md` — se reescribe para apuntar al contrato nuevo (el texto actual describe el
   `restore_config.py` retirado).
9. `.gitignore` — añade `logs/` y `restaurado/` (los backups siguen ignorados con `backups/`).

**Test (completo)** — `tests/backup_restore.bats` (añadir a `tests/ayudante.bash` el bloque
`generar_clave_firma`, tal cual el de `hefesto-finanzas-actual-budget/tests/ayudante.bash`):

```bash
#!/usr/bin/env bats
load 'ayudante'

setup() {
  preparar_kit
  if ! generar_clave_firma; then skip "openssl no disponible: la firma no se puede verificar"; fi
}

teardown() {
  rm -rf "$BATS_TEST_TMPDIR/kit"
}

@test "el respaldo genera manifest.json con las cinco claves del contrato" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  [ -f "$RESPALDO/manifest.json" ]
  run python3 -c "import json,sys; m=json.load(open(sys.argv[1])); falta=[k for k in ('software','version','database','sha256','status') if k not in m]; assert not falta, falta; assert m['status']=='completed', m['status']; assert m['software']=='hefesto-diagnostico-red', m['software']; assert m['database']=='ninguna', m['database']" "$RESPALDO/manifest.json"
  [ "$status" -eq 0 ]
}

@test "el .env no queda en claro en el respaldo" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  [ ! -f "$RESPALDO/.env" ]
  [ -f "$RESPALDO/env.vars" ]
  run grep -R -F "\$2a\$12\$" "$RESPALDO"
  [ "$status" -ne 0 ]
}

@test "check_backup acepta el respaldo integro" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  run python3 "$KIT/scripts/check_backup.py" "$RESPALDO"
  [ "$status" -eq 0 ]
}

@test "check_backup rechaza un artefacto alterado" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  printf 'alterado\n' >> "$RESPALDO/ops/Caddyfile"
  run python3 "$KIT/scripts/check_backup.py" "$RESPALDO"
  [ "$status" -eq 2 ]
}

@test "check_backup rechaza un .env en claro dentro del respaldo" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  cp "$KIT/.env" "$RESPALDO/.env"
  run python3 "$KIT/scripts/check_backup.py" "$RESPALDO"
  [ "$status" -eq 4 ]
}

@test "check_backup rechaza un respaldo no completado" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  python3 -c "import json,sys; p=sys.argv[1]; m=json.load(open(p)); m['status']='failed'; json.dump(m, open(p,'w'))" "$RESPALDO/manifest.json"
  run python3 "$KIT/scripts/check_backup.py" "$RESPALDO"
  [ "$status" -eq 2 ]
}

@test "un manifiesto sin firma no se acepta" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  rm -f "$RESPALDO_FIRMA_DIR"/*.envol.json
  run python3 "$KIT/scripts/check_backup.py" "$RESPALDO"
  [ "$status" -eq 6 ]
}

@test "restore en dry-run no escribe nada" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --dry-run
  [ "$status" -eq 0 ]
  [ ! -f "$RESPALDO/restore-report.json" ]
  [ ! -d "$KIT/restaurado" ]
}

@test "restore sin --confirmar no restaura" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO"
  [ "$status" -eq 3 ]
  [ ! -d "$KIT/restaurado" ]
}

@test "restore con --confirmar restaura y deja informe y auditoria" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 0 ]
  [ -f "$RESPALDO/restore-report.json" ]
  [ -f "$KIT/logs/restore.log" ]
  [ -f "$KIT/restaurado/ops/Caddyfile" ]
  run grep -F "restore" "$KIT/logs/restore.log"
  [ "$status" -eq 0 ]
}

@test "restore aborta si el destino ya existe" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  mkdir -p "$KIT/restaurado"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 5 ]
  [ ! -f "$RESPALDO/restore-report.json" ]
}

@test "la restauracion no escribe a traves de un enlace simbolico" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  printf 'no tocar\n' > "$BATS_TEST_TMPDIR/fuera.json"
  mkdir -p "$KIT/restaurado/ops"
  ln -s "$BATS_TEST_TMPDIR/fuera.json" "$KIT/restaurado/ops/Caddyfile"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -ne 0 ]
  [ -L "$KIT/restaurado/ops/Caddyfile" ]
  run cat "$BATS_TEST_TMPDIR/fuera.json"
  [ "$output" = "no tocar" ]
}
```

**Comando de verificación**

```
bats tests/backup_restore.bats
```

Salida esperada: `ok 1..12` y los doce tests en verde. El rojo es el mismo comando con `--rojo`.

**Criterios de aceptación**: el manifiesto lleva las cinco claves y `database: ninguna`; el `.env` no
viaja en claro (ni siquiera el hash bcrypt); `check_backup` acepta el respaldo íntegro y rechaza
artefacto alterado (2), `.env` en claro (4), estado distinto de `completed` (2) y firma ausente (6);
`restore` no escribe sin `--confirmar` (3), no escribe en `--dry-run`, restaura y deja informe y
auditoría con `--confirmar`, aborta con 5 si el destino existe, y no escribe a través de un enlace
simbólico.

## Tarea 4: Guards canónicos (byte a byte) y checker que los llama

**Ficheros a crear**: `scripts/tls_destino.sh`, `scripts/verificar_base_de_datos.sh`,
`scripts/estado-coolify.sh`, `tests/guards.bats`.
**Ficheros a modificar**: `scripts/coolify-check.sh`.

**Qué cambiar**

1. Los tres guards se **copian byte a byte**, sin escribir una línea:
   - `scripts/tls_destino.sh` ← `hefesto-boveda-vaultwarden-sqlite/scripts/tls_destino.sh`
     (sha256 `07a15f5c870a6d2cdb5d6283444397eea186ec53550e3b9a23c64fec3d1ab1d5`);
   - `scripts/verificar_base_de_datos.sh` ← `hefesto-boveda-vaultwarden-sqlite/scripts/verificar_base_de_datos.sh`
     (sha256 `c6ce70483afdbbdc351a89871c72ef067303f6979875aaf3e50b17fb1c328be2`);
   - `scripts/estado-coolify.sh` ← `hefesto-boletines-listmonk-supabase/scripts/estado-coolify.sh`
     (sha256 `aef98d291c36fc8420784d1e37072d4ddb9de9c2ad3b2cebeb4caac297e97c1a`).
   El sha256 de cada uno queda **verificado dentro del commit** (el test de la tarea lo comprueba).
2. `scripts/coolify-check.sh` — llama al verificador **por subproceso** y mira **su código de
   salida**, distinguiendo «no se pudo ejecutar» (126/127) de «se ejecutó y el destino no cumple»:
   ```bash
   VERIFICADOR_BASE="$SCRIPT_DIR/verificar_base_de_datos.sh"
   if [ ! -f "$VERIFICADOR_BASE" ]; then
       fail "falta el verificador del destino: $VERIFICADOR_BASE"
   fi
   verificar_destino() {
       local compose="$1" salida rc
       if salida="$(bash "$VERIFICADOR_BASE" "$compose" 2>&1)"; then rc=0; else rc=$?; fi
       if [ "$rc" -ne 0 ]; then
           [ -n "$salida" ] && printf '%s\n' "$salida" >&2
           case "$rc" in
               126|127) echo "FAIL: el verificador no se pudo ejecutar (codigo $rc)" >&2 ;;
               *)       echo "FAIL: el destino no cumple la politica: $compose" >&2 ;;
           esac
           return 1
       fi
       return 0
   }
   ```
   y lo invoca sobre el compose que se está comprobando. **Este kit no tiene base de datos**: el
   verificador no encuentra destino de base y sale 0; el checker **no declara ni exige** variables
   `PG*` (declararlas sería afirmar una base inexistente).
3. `ops/preflight.sh` — **no** declara variables `PG*` ni Connection URI: no hay base de datos que
   validar. Queda escrito en el propio script y en `deploy/README.md`.

**Test (completo)** — `tests/guards.bats`:

```bash
#!/usr/bin/env bats
# Los guards canónicos están versionados byte a byte: su sha256 es la prueba.

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
}

@test "el guard de destino TLS es el canonico, byte a byte" {
  run sha256sum "$RAIZ/scripts/tls_destino.sh"
  [ "$status" -eq 0 ]
  [[ "$output" == "07a15f5c870a6d2cdb5d6283444397eea186ec53550e3b9a23c64fec3d1ab1d5  "* ]]
}

@test "el verificador del destino de la base es el canonico, byte a byte" {
  run sha256sum "$RAIZ/scripts/verificar_base_de_datos.sh"
  [ "$status" -eq 0 ]
  [[ "$output" == "c6ce70483afdbbdc351a89871c72ef067303f6979875aaf3e50b17fb1c328be2  "* ]]
}

@test "el estado de Coolify es el canonico, byte a byte" {
  run sha256sum "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 0 ]
  [[ "$output" == "aef98d291c36fc8420784d1e37072d4ddb9de9c2ad3b2cebeb4caac297e97c1a  "* ]]
}

@test "los tres guards estan versionados" {
  for f in tls_destino.sh verificar_base_de_datos.sh estado-coolify.sh; do
    run git -C "$RAIZ" ls-files --error-unmatch "scripts/$f"
    [ "$status" -eq 0 ]
  done
}

@test "el checker llama al verificador por subproceso y mira su codigo de salida" {
  grep -q 'verificar_base_de_datos.sh' "$RAIZ/scripts/coolify-check.sh"
  grep -q 'bash "$VERIFICADOR_BASE"' "$RAIZ/scripts/coolify-check.sh"
  grep -q 'rc=\$?' "$RAIZ/scripts/coolify-check.sh"
}

@test "el verificador no encuentra destino de base: este kit no tiene base de datos" {
  run bash "$RAIZ/scripts/verificar_base_de_datos.sh" "$RAIZ/compose.yaml"
  [ "$status" -eq 0 ]
}
```

**Comando de verificación**

```
bats tests/guards.bats
```

Salida esperada: `ok 1..6` y los seis tests en verde. El rojo es el mismo comando con `--rojo`.

**Criterios de aceptación**: los tres guards están en el repo con el sha256 exacto del canónico y
versionados; el checker los invoca por subproceso y usa su código de salida; el verificador pasa sobre
el compose de este kit porque no hay destino de base de datos.

## Tarea 5: Entrada de catálogo y estado real de despliegue

**Ficheros a crear**: `catalogo.yaml`, `docs/COOLIFY.md`, `tests/catalogo.bats`.
**Ficheros a modificar**: `CATALOGO.md`, `VALIDACION.txt`.

**Qué cambiar**

1. `catalogo.yaml` — entrada del portal, con `id`, `nombre`, `categoria`, `software` (OpenSpeedTest
   2.0.6, imagen **con digest**, upstream, licencia **MIT** con SPDX, componentes: Nginx nativo de la
   imagen y Caddy 2 con su licencia), `estado`, `url: null`, `recipe: deploy/compose.yaml`, `receta`
   (compose, instrucciones, variables de ejemplo), `variables` (secretos y configuración), `respaldo`
   (frecuencia, contrato, scripts, ensayo y su resultado, qué cubre, advertencia), `despliegue`
   (plataforma, estado, `url`, fecha y comando de verificación) y `datos_personales` (el kit **no**
   guarda datos personales: las mediciones las declara el operador y se guardan fuera, con control de
   acceso y política de respaldo propias).
   Lo que **no** se pueda determinar queda **documentado como hueco**, nunca inventado.
2. `CATALOGO.md` — pasa a un puntero breve a `catalogo.yaml` (fuente de verdad) y conserva la
   atribución MIT de OpenSpeedTest.
3. `docs/COOLIFY.md` — el alta manual: proyecto, recurso Docker Compose con ruta `deploy/compose.yaml`,
   dominio HTTPS al servicio `gateway` puerto 8080, variables desde `deploy/.env.example` (el hash
   bcrypt con los `$` escapados como `$$`), y por qué **no** se publica `app:3000` ni `app:3001`
   (omitirían la Basic Auth).
4. `VALIDACION.txt` — se reescribe con lo verificado en esta integración, incluida la consulta real a
   Coolify y su código de salida.

**Estado real de despliegue (consulta de SOLO LECTURA, hecha con el guard canónico)**

```
COOLIFY_PEER_WG=10.77.0.1 COOLIFY_PEER_WG_DISPOSITIVO=contabo COOLIFY_URL=http://10.77.0.1:8000 \
  bash scripts/estado-coolify.sh
```

Salida real obtenida antes de planificar (2026-12-09):

```
API de Coolify: http://10.77.0.1:8000
Aplicaciones en el panel: 0
Aplicaciones que coinciden con '': ninguna
Estado: el kit NO esta dado de alta en Coolify.
```

con **código de salida 3** (el kit no está dado de alta). La URL va por el peer WireGuard declarado
(`10.77.0.1` por la interfaz `contabo`), el token sale de `~/.config/coolify/token` (0600) y **no
viaja nunca en el argv**; no se siguen redirecciones. **El kit no está desplegado** y por eso
`url: null` y `estado: pendiente-verificacion` en el catálogo.

**Test (completo)** — `tests/catalogo.bats`:

```bash
#!/usr/bin/env bats
# La entrada de catalogo declara lo que el portal necesita, sin inventar nada.

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
}

@test "el catalogo declara id, software, licencia, receta, respaldo y despliegue" {
  for clave in '^id:' '^software:' 'licencia:' '^receta:' '^respaldo:' '^despliegue:' '^estado:' '^url:'; do
    grep -qE "$clave" "$RAIZ/catalogo.yaml" || { echo "falta $clave"; false; }
  done
}

@test "el catalogo declara la licencia SPDX del software y de sus componentes" {
  grep -q 'licencia: MIT' "$RAIZ/catalogo.yaml"
  grep -q 'licencia: Apache-2.0' "$RAIZ/catalogo.yaml"
}

@test "el catalogo declara la imagen con digest" {
  grep -q 'sha256:a6a7e3b3e9e93cfe7b9b2eb49c60b2a93644149a0a600845d4df57148b193ff6' "$RAIZ/catalogo.yaml"
}

@test "el catalogo apunta a la receta de deploy/ y a sus tres ficheros" {
  grep -q 'recipe: deploy/compose.yaml' "$RAIZ/catalogo.yaml"
  grep -q 'deploy/.env.example' "$RAIZ/catalogo.yaml"
  grep -q 'deploy/README.md' "$RAIZ/catalogo.yaml"
}

@test "el catalogo declara el contrato de respaldo con sus scripts y el ensayo" {
  grep -q 'scripts/backup.py' "$RAIZ/catalogo.yaml"
  grep -q 'scripts/check_backup.py' "$RAIZ/catalogo.yaml"
  grep -q 'scripts/restore.py' "$RAIZ/catalogo.yaml"
  grep -q 'ensayo' "$RAIZ/catalogo.yaml"
}

@test "el catalogo declara el despliegue verificado con su fecha" {
  grep -q 'plataforma: coolify' "$RAIZ/catalogo.yaml"
  grep -q '2026-12-09' "$RAIZ/catalogo.yaml"
}

@test "el catalogo dice que el kit no guarda datos personales" {
  grep -qi 'datos_personales' "$RAIZ/catalogo.yaml"
}
```

**Comando de verificación**

```
bats tests/catalogo.bats
```

Salida esperada: `ok 1..7` y los siete tests en verde. El rojo es el mismo comando con `--rojo`.

**Criterios de aceptación**: `catalogo.yaml` es válido y declara software, licencias SPDX, imagen con
digest, receta, variables, respaldo (con el resultado del ensayo) y despliegue con la fecha de la
consulta real; `url` queda `null` porque el kit no está desplegado; el estado de despliegue está
verificado con el guard canónico y su código de salida 3.

## Tarea 6: Ensayo real (Docker) y cierre de la documentación

**Ficheros a crear**: `tests/ensayo.sh`, `docs/VALIDACION.md`.
**Ficheros a modificar**: `README.md`, `docs/RESPALDOS.md`, `docs/ACEPTACION.md`.

**Qué hacer (el ensayo)**

`tests/ensayo.sh` (con el alcance de Docker de este plan, y solo este):

1. `docker compose --project-directory . -f compose.yaml -f compose.bootstrap.yaml -p
   hefesto-diagnostico-openspeedtest up -d` y esperar a que los healthchecks estén en verde.
2. **Sin credenciales**, `GET http://127.0.0.1:8119/` → **401** (la puerta Basic Auth está antes de
   la de destinos).
3. **Con credenciales**, `GET http://127.0.0.1:8119/` → **200**, y el HTML servido contiene
   `var selectServer = false;` (el índice endurecido es el que se sirve) y **no** contiene
   `yourDatabase.Server.com`.
4. `GET http://127.0.0.1:8119/?h=http://evil.example` y `?host=http://evil.example` → **400**.
5. `GET http://127.0.0.1:8119/?h=https://speed.ejemplo.cl` con `DIAGNOSTICO_DESTINOS` declarado →
   **200** (destino de la lista admitido); con la lista vacía → **400**.
6. El contenedor `app` está en una red `internal: true` → **sin egreso**.
7. El `index.html` del repo **coincide con el de la imagen fijada salvo en las líneas endurecidas**
   (se extrae con `docker create` + `docker cp` y se compara con `diff`; el diff solo puede mostrar
   las cinco líneas del plan y el comentario de cabecera).
8. `docker compose … down` (sin `-v`).

**Documentación**: `docs/VALIDACION.md` recoge, línea a línea, lo verificado y lo que **no** se pudo
probar (p. ej. que una medición real depende del enlace del cliente, que aquí no se mide). `README.md`
«Estado» deja de decir que no se ejecutó Docker. `docs/ACEPTACION.md` se actualiza con las
comprobaciones ya hechas y con las que siguen siendo manuales en el servidor del cliente.

**Comando de verificación**

```
bash tests/ensayo.sh
```

Salida esperada: el script imprime `ENSAYO: OK` y sale 0; cada comprobación imprime su resultado.

**Criterios de aceptación**: 401 sin credenciales; 200 con credenciales y con el índice endurecido
servido; 400 con un destino ajeno; 200 con un destino de la lista; la red del motor es `internal`; el
índice del repo solo difiere del de la imagen en las líneas endurecidas; el stack se para al final.

## Fuera de alcance

- **No** se modifica el código de OpenSpeedTest: el endurecimiento es un `index.html` propio montado
  sobre la imagen fijada por digest. No se parchea `assets/js/app-2.5.4.min.js`.
- **No** se publica nada: nada de push, PR, merge, release ni despliegue. El estado de Coolify se
  consulta **en solo lectura**.
- **No** se da de alta el kit en Coolify ni se crean dominios, DNS ni certificados.
- **No** se implementa un portal de mediciones, multi-cliente, cuentas, cuotas ni informes automáticos:
  el informe se sigue generando con `scripts/informe.py` a partir de datos declarados por el operador.
- **No** se toca `scripts/informe.py`, `scripts/configure.py` ni `ejemplos/`: no son el objeto de esta
  integración (salvo documentar el nuevo `.env.example`).
- **No** se implementa la firma Ed25519 desde cero: se copia el módulo común ya cerrado.
- **No** se replica en la nube: `deploy/` es la receta única y el catálogo la describe; el respaldo
  fuera del VPS y su retención los define Hefesto (queda documentado como pendiente).
- **No** se declara ninguna base de datos ni variables `PG*` en ningún fichero de este kit.
- **No** se toca la CI del repositorio ni se añade `.github/workflows/`.

PLAN_LISTO
