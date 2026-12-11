# Plan · kit hefesto-flujos-node-red (Grupo A, traspaso de MVP)

Slug: `node-red-kit` · Repo: `hefesto-flujos-node-red` · Base: `origin/main` (84e3510)
Rama: `feature/kit-grupo-a-node-red` (worktree `/home/cesar/ai-worktrees/hefesto-flujos-node-red-grupo-a`)

## Datos de cliente: no

## Por qué se sella con `ARQ_CRITICA_PLAN=0`

La cadena de críticos (`copilot → deepseek → opus`) está vetada en esta sesión por instrucción
explícita del encargo: **no se usan Claude, Copilot ni agy**. Quedarían `deepseek` (proveedor en
China: vetado por datos de cliente) y `opus` (Claude). Sin cadena de críticos disponible, el
camino que el propio script documenta es `ARQ_CRITICA_PLAN=0` con **el porqué escrito aquí**, que
es lo que este plan cumple. La revisión posterior (`ARQUITECTO_CADENA=minimax ... revisar`) sí se
corre y es la que da el veredicto.

## Objetivo

Dejar el kit en el estado verificable del Grupo A: receta única en `deploy/` atada al compose
canónico, contrato de respaldo cifrado y firmado **probado de verdad**, secretos solo por gestor,
entrada de catálogo completa y estado real de despliegue. Además, lo que el brief no puede saltarse
en este kit: los flujos guardan credenciales de los servicios a los que se conectan y el respaldo
no puede quedar en claro; el destino de salida de cada nodo queda acotado a una lista declarada en
el compose; el editor de flujos no es público.

## Diagnóstico (archivo:línea, base `origin/main`)

- `scripts/backup.py:9` — `shutil.copy2(root/'.env', p/'.env')`: **el respaldo copia el `.env` en
  claro** (NR_CREDENTIAL_SECRET, hashes de las cuentas) dentro de la carpeta de respaldo, y
  `scripts/backup.py:18` solo lo advierte por pantalla. El respaldo de un motor de flujos lleva
  además `flows_cred.json` y el contexto durable.
- `scripts/backup.py:1-19` — no usa `age`; sin receptor no aborta. El brief exige: cifrado con
  `age` y **abortar** sin receptor.
- `scripts/backup.py:9` — el `.env` y `ops/settings.js` viajan **sin cifrar** y sin firma.
- `scripts/restore.py:8-16` — no exige `--confirmar`, valida el hash del `files.tar.gz` **dentro
  del mismo directorio escribible** (el checksum no autentica nada), extrae con `tar -xzf` sin
  `O_EXCL|O_NOFOLLOW` y **no distingue el destino ocupado** (error genérico, sin código 5).
- `scripts/check_backup.py:1-56` — valida manifiesto y tar, pero **no** comprueba la firma Ed25519
  ni que no haya material sensible en claro.
- `scripts/coolify-check.sh:1-40` — valida el contrato Coolify del compose pero **no llama** a
  `scripts/verificar_base_de_datos.sh`: el checker no es el verificador.
- No existen `scripts/tls_destino.sh`, `scripts/verificar_base_de_datos.sh`,
  `scripts/estado-coolify.sh` ni `ops/preflight.sh`.
- `deploy/compose.yaml:1-51` — **existe pero no está atado** al compose canónico de la raíz
  (`compose.yaml:1-51`): son dos ficheros que pueden divergir y no hay ningún test `cmp`.
- `deploy/.env.example:3-6` — **lleva valores** (`NR_CREDENTIAL_SECRET=REEMPLAZAR_SECRETO_ALEATORIO`,
  `NR_ADMIN_HASH=REEMPLAZAR_HASH_BCRYPT`); el patrón del kit exige **solo nombres**.
- `.env.example:2-7` (raíz) — también lleva valores (`NR_CREDENTIAL_SECRET=GENERAR`).
- `catalogo.yaml:1-5` — esqueleto de cinco líneas: sin software, licencia, SPDX, variables,
  respaldo ni datos personales; `url: pendiente-de-url-coolify` no es un estado verificable.
- No hay `docs/CONTRATO-RESPALDO.md` ni política de datos personales.
- No existe `tests/`: nada ata la receta, el contrato ni los guards. El repo no tiene suite.
- `compose.yaml:20-27` — el servicio `app` expone 1880 con `expose` (bien) y no publica puertos,
  pero **no hay ninguna lista de destinos de salida**: un flujo que el operador cargue puede
  llamar a cualquier host. `examples/flows.json` es inocuo, el flujo real no.
- `ops/settings.js:1-40` — el editor tiene autenticación propia y el paleta está cerrada
  (`palette.allowInstall: false`): la base del control del editor ya está, pero no está **atado**
  a ninguna verificación.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una integración de tercera persona con
  contratos ya cerrados (guard de destino, verificador de base de datos, verificador de Coolify y
  módulo de firma Ed25519 se **copian byte a byte** de los kits ya cerrados del ecosistema) y un
  envoltorio de respaldo que ya existe en el mismo patrón en quince kits. No hay un problema de
  estructura nuevo que un patrón de Refactoring Guru resuelva: lo que hay es **copiar lo cerrado y
  atarlo con tests**.

## Tarea 1 — Guard de destino, verificador y preflight (todo cerrado, byte a byte)

Archivos exactos:

- `scripts/tls_destino.sh` — copia byte a byte de
  `/home/cesar/Dev/personal/mvp/hefesto-boveda-vaultwarden-sqlite/scripts/tls_destino.sh`
  (sha256 `07a15f5c870a6d2cdb5d6283444397eea186ec53550e3b9a23c64fec3d1ab1d5`).
- `ops/tls_destino.sh` — el mismo fichero (mismo sha): `ops/preflight.sh` lo busca junto a sí.
- `scripts/verificar_base_de_datos.sh` — copia byte a byte de
  `/home/cesar/Dev/personal/mvp/hefesto-boveda-vaultwarden-sqlite/scripts/verificar_base_de_datos.sh`
  (sha256 `c6ce70483afdbbdc351a89871c72ef067303f6979875aaf3e50b17fb1c328be2`).
- `scripts/estado-coolify.sh` — copia byte a byte de
  `/home/cesar/Dev/personal/mvp/hefesto-boletines-listmonk-supabase/scripts/estado-coolify.sh`
  (sha256 `aef98d291c36fc8420784d1e37072d4ddb9de9c2ad3b2cebeb4caac297e97c1a`).
- `scripts/coolify-check.sh` — **modificado**: llama a `scripts/verificar_base_de_datos.sh` por
  **subproceso** (`bash "$SCRIPT_DIR/verificar_base_de_datos.sh" "$COMPOSE_FILE"`) y no lleva copia
  propia del bloque de validación. Acepta además `coolify-check.sh [ruta-del-compose]`.
- `ops/preflight.sh` — **nuevo**. Contrato exacto:
  1. **Destino efectivo**: si `PGHOSTADDR` está definida, **manda sobre `PGHOST`**; si no, el
     destino es `PGHOST`. `libpq` honra `PGHOSTADDR` por encima de `PGHOST`: validar uno y
     conectar al otro es mirar un sitio y hablar con otro.
  2. **Conninfo entera con fronteras**: se rechaza la conninfo completa si declara `host`,
     `port` u `hostaddr`, buscando con fronteras (`(^|[,[:space:]])(hostaddr|host|port)[[:space:]]*=`)
     y no palabra por palabra: casa con `host = 10.0.0.1` y con `,hostaddr=10.0.0.1`, y **no**
     casa con `ghost=1` ni con `myhost=1`.
  3. La conninfo se compone de `PGCONNECT_PARAMS`, `PGOPTIONS`, `PGCONNECT_STRING`, `DATABASE_URL`,
     `PGDATABASE_URL` y `DATABASE_DSN`.
  4. Si el entorno **no** declara ningún destino de base (este kit **no tiene base de datos** y no
     declara `PGHOST`, `PGHOSTADDR`, `PGSSLMODE`, `DB_*` ni ninguna otra), el guard no se ejecuta y
     el preflight sigue. Si el entorno **sí** declara uno, el guard corre y **aborta** el arranque
     si el destino no es admisible (`tls_destino.sh`).
  5. Contrato del motor de flujos: `NR_CREDENTIAL_SECRET` presente y con 64 hexadecimales;
     `NR_ADMIN_HASH` y `NR_HTTP_HASH` presentes con forma bcrypt (`$2[aby]$(0[89]|1[0-6])$…`);
     `NR_DESTINOS_PERMITIDOS` presente (puede ir vacía: sin destinos externos).
  6. El editor **no es público**: el compose no publica puertos del servicio `app` (solo `expose`)
     y el preflight aborta si `NR_EDITOR_PUBLICO=true` (bandera explícita de «abrir el editor a
     Internet», que el kit no pone).

- `tests/guards.bats` — **nuevo**.

Criterios de aceptación (test completo en `tests/guards.bats`):

1. `sha256sum` de los cuatro ficheros copiados coincide **byte a byte** con los sha de arriba
   (`scripts/tls_destino.sh`, `ops/tls_destino.sh`, `scripts/verificar_base_de_datos.sh`,
   `scripts/estado-coolify.sh`).
2. `scripts/coolify-check.sh` **llama** al verificador: con un compose que declara un destino de
   base remoto con `sslmode=disable` el checker **falla** (código distinto de 0) y el mensaje
   viene del verificador (contiene `destino no admisible`), no del checker.
3. `scripts/coolify-check.sh` sobre el compose del kit **pasa** (código 0): el kit no tiene base
   de datos, así que el verificador no encuentra destino que juzgar y no inventa ninguno.
4. `ops/preflight.sh` con `PGHOSTADDR=10.0.0.5` y `PGHOST=db.interno` **juzga `10.0.0.5`**: con
   `PGSSLMODE=disable` aborta (destino remoto sin verificar).
5. `ops/preflight.sh` con conninfo `PGCONNECT_PARAMS='host=10.0.0.1'` **aborta** con el motivo del
   destino declarado en runtime.
6. `ops/preflight.sh` con conninfo `PGCONNECT_PARAMS='ghost=1'` **no** aborta por conninfo (las
   fronteras no casan con un sufijo).
7. `ops/preflight.sh` sin ninguna variable de base **pasa** (el kit no declara base de datos).

Comando de verificación:
`bash $S/verificar.sh node-red-kit 1 'bats tests/guards.bats'` — salida esperada: todos los
tests en verde y `bats` con código 0.

Fuera de esta tarea: el destino de salida de los flujos (tarea 2) y el contrato de respaldo
(tarea 3).

## Tarea 2 — Receta única en `deploy/` y destinos de salida acotados

Archivos exactos:

- `deploy/compose.yaml` — **copia byte a byte** de `compose.yaml` (el canónico de la raíz). El
  `cmp` del test lo ata: si cambia uno, cambia el otro.
- `compose.yaml` — **modificado**: se le añade el servicio `preflight` (una sola vez, imagen
  `node-red/node-red:5.0.8@sha256:b5adb6c9dd29ab80c852d82bc87daed84e729dcff9b00ca1bf958e6de470f2c1`,
  la misma que ya usa el kit) y la variable `NR_DESTINOS_PERMITIDOS`. Contenido del servicio:

  ```yaml
  preflight:
    image: nodered/node-red:5.0.8@sha256:b5adb6c9dd29ab80c852d82bc87daed84e729dcff9b00ca1bf958e6de470f2c1
    restart: "no"
    entrypoint: [sh, /opt/hefesto/preflight.sh]
    environment:
      NR_CREDENTIAL_SECRET: ${NR_CREDENTIAL_SECRET:?Generar secreto}
      NR_ADMIN_HASH: ${NR_ADMIN_HASH:?Configurar hash bcrypt}
      NR_HTTP_HASH: ${NR_HTTP_HASH:?Configurar hash bcrypt}
      NR_DESTINOS_PERMITIDOS: ${NR_DESTINOS_PERMITIDOS:-}
      NR_FLOWS: /data/flows.json
    volumes:
      - type: volume
        source: data
        target: /data
        volume:
          nocopy: true
      - ./ops:/opt/hefesto:ro
  ```

  y `app` pasa a depender de `preflight` (`service_completed_successfully`) además de `initialize`.
  El volumen `data` se declara con `nocopy: true`: Docker **no** lo repuebla desde la imagen, así
  que «volumen vacío» es vacío de verdad (si no, la puerta de «destino vacío» de la restauración
  abortaría siempre en producción).
- `ops/validar_destinos.js` — **nuevo**. Node sin dependencias. Lee `NR_FLOWS` (por omisión
  `/data/flows.json`); si no existe, sale 0 (primer arranque: todavía no hay flujos). Si existe:
  lo parsea como JSON, recorre **todos** los nodos y extrae destinos candidatos:
  - cualquier valor cadena que case `^[a-z][a-z0-9+.-]*://` → se toma el **host** de la URL;
  - las propiedades de nodo `broker`, `host`, `server`, `endpoint`, `address`, `url` que sean
    cadenas → se toman como host.
  Reglas:
  - un host con `{{...}}` (destino dinámico) **se rechaza**: es exactamente el caso en que el
    cliente decide a qué host se conecta;
  - un host tiene que estar en la lista `NR_DESTINOS_PERMITIDOS` (comparación exacta, sin
    comodines), o ser loopback, o ser un nombre de servicio del compose;
  - si no está, **aborta con código 1** diciendo **solo el host** (nunca la URL completa: puede
    llevar credenciales en el userinfo).
  Lista vacía = **ningún** destino externo permitido (por omisión, falla cerrado).
- `ops/preflight.sh` — **modificado** (tarea 1): invoca `node /opt/hefesto/validar_destinos.js`
  si hay flujos, y su fallo detiene el arranque.
- `deploy/.env.example` — **reescrito**: **solo nombres**, ningún valor. Variables:
  `VOLUME_PREFIX`, `NR_CREDENTIAL_SECRET`, `NR_ADMIN_USER`, `NR_ADMIN_HASH`, `NR_HTTP_USER`,
  `NR_HTTP_HASH`, `NR_DESTINOS_PERMITIDOS`. Todas con `=` y nada detrás.
- `.env.example` (raíz) — **reescrito** con los mismos nombres y sin valores.
- `scripts/configure.py` — **modificado**: genera el `.env` a partir de `.env.example` con valores
  sintéticos válidos (secreto de 64 hex, hashes bcrypt de prueba) en vez de copiar
  `NR_CREDENTIAL_SECRET=GENERAR`; escribe con `O_CREAT|O_EXCL` en 0600 y **no** imprime secretos.
- `deploy/README.md` — **reescrito**: orden de instalación en Coolify (base_dir `/`, compose
  `deploy/compose.yaml`), qué se respalda y cada cuánto, qué pasos quedan manuales, **el editor no
  es público** (el proxy lo restringe por VPN o IP) y **la lista de destinos de salida** con su
  sintaxis y su ejemplo.
- `tests/receta.bats` — **nuevo**.
- `tests/destinos.bats` — **nuevo**.

Criterios de aceptación:

1. `cmp compose.yaml deploy/compose.yaml` → idénticos (test `cmp`, no render).
2. `deploy/.env.example` y `.env.example` (raíz) **no contienen ningún valor**: ninguna línea
   `NOMBRE=valor` con algo detrás de `=` (solo `NOMBRE=`), y ninguna línea con un valor de ejemplo.
3. Las dos plantillas declaran **las mismas variables** y **todas** las variables que interpola el
   compose están declaradas.
4. `docker compose --project-directory <raíz> -f deploy/compose.yaml --env-file <env de ejemplo>
   config --quiet` → código 0 (el compose renderiza).
5. `docker compose ... config --format json` del compose de la raíz y el de `deploy/` → **idénticos**
   en `services`, `volumes` y `networks`.
6. `scripts/coolify-check.sh` sobre el compose del kit → código 0.
7. `ops/validar_destinos.js` con un flujo que llama a `https://api.declarado.example/x` y la lista
   `api.declarado.example` → **sale 0**.
8. El mismo script con la lista vacía → **sale 1** y el mensaje nombra el host, **no** la URL.
9. El mismo script con un flujo cuyo host trae `{{...}}` → **sale 1**.
10. `ops/preflight.sh` con un `flows.json` de ejemplo y la lista vacía → **aborta** (código distinto
    de 0) antes de dejar arrancar el editor.

Comando de verificación:
`bash $S/verificar.sh node-red-kit 2 'bats tests/receta.bats tests/destinos.bats'` — salida
esperada: todo en verde, `bats` con código 0.

## Tarea 3 — Contrato de respaldo cifrado con age y firmado con Ed25519 (probado de verdad)

Archivos exactos:

- `scripts/respaldo_contrato.py` — **nuevo**, adaptado del módulo ya cerrado de los kits del
  ecosistema (`hefesto-tareas`/`hefesto-notas`): `RespaldoError` con código, `escribir_texto_seguro`
  (rechaza enlaces simbólicos), `escribir_json`, `artefactos_presentes`, `hash_arbol`,
  `receptor_age`, `nombres_env` (solo nombres, descarta continuaciones de valor multilínea),
  `exportar_env` (`.env` → `env.vars` + `env.age`), `cifrar_con_age` (el productor alimenta el
  cifrador por un pipe: **el texto plano nunca toca el disco**), `descifrar_con_age`,
  `marcar_fallido`, `escribir_manifiesto`, `leer_manifiesto`, `verificar_checksums`,
  `verificar_cobertura`, `detectar_secreto_en_claro`, `ejecutar_check`, `opciones_restore`
  (`--dry-run` / `--confirmar CONFIRMAR_RESTAURACION`), `auditar` (registro *append-only* con
  `O_NOFOLLOW|O_APPEND`), `escribir_informe`, `validar_tar` y **`extraer_tar_estricto`** (nuevo,
  con los invariantes de la sección siguiente).
- `scripts/respaldo_firma.py` — **copia byte a byte** de
  `/home/cesar/Dev/personal/mvp/hefesto-actas-hedgedoc-supabase/scripts/respaldo_firma.py`
  (sha256 `a6a838ab1e29b035b202e31ad2c2decfecfe6425ed2c5d7f24e223202694bae6`).
- `certs/respaldo-firma.pub` — **copia byte a byte** de
  `/home/cesar/Dev/personal/mvp/hefesto-actas-hedgedoc-supabase/certs/respaldo-firma.pub`
  (sha256 `188510090ec84a01c8d747496f623e46f35efc76ca2acaff29ca5def004d86c0`): es la
  **instrucción** de qué clave pública fija la confianza; la clave real la instala el operador.
- `scripts/backup.py` — **reescrito**. Reglas:
  - exige `AGE_RECIPIENT` (o `SOPS_AGE_RECIPIENT`): **sin receptor no hay respaldo** (código 5);
  - el volumen `data` completo (flujos, `flows_cred.json`, contexto durable) viaja **cifrado con
    age** en `data.tar.gz.age` (el tar del producer va por pipe al cifrador);
  - el `.env` **nunca** en claro: `env.vars` (solo nombres) y `env.age` (cifrado);
  - el manifiesto lleva `software`, `version`, `database`, `status`, `sha256` de **todos** los
    artefactos, `backup_id` y la **envoltura canónica**; la firma Ed25519 va al almacén de solo
    escritura `RESPALDO_FIRMA_DIR` (la clave privada vive fuera del repo y fuera del respaldo);
  - copia el compose canónico; **nunca** imprime valores de secretos.
- `scripts/check_backup.py` — **reescrito**: `ejecutar_check` (firma verificada con la clave
  pública fijada **antes** de nada, checksums de todos los artefactos, cobertura exacta,
  **material sensible en claro → código 4**) y salida 0 con el resumen.
- `scripts/restore.py` — **reescrito**:
  - `--dry-run` o `--confirmar CONFIRMAR_RESTAURACION` (sin uno de los dos, no restaura);
  - **verifica la firma antes de descifrar** (código 6 si falta o no valida);
  - valida los sha256 **de la envoltura firmada** (los de confianza), no los del manifiesto de
    dentro;
  - **destino ocupado → código 5**, con el aborto auditado;
  - extracción con invariantes estrictos: se rechaza todo miembro que no sea fichero o directorio
    regular, con nombre absoluto, con `/` o `\`, o que sea `.`, `..` o vacío; se valida el archivo
    **entero antes de escribir nada**; cada miembro se crea **relativo al descriptor del destino**
    (`os.open(m.name, …, dir_fd=destino_fd)`) con `O_CREAT|O_EXCL|O_NOFOLLOW`;
  - deja `restore-report.json` y el rastro en `logs/restore-audit.log`.
- `docs/CONTRATO-RESPALDO.md` — **nuevo**: qué entra, qué no, cifrado, firma, procedimiento de
  restauración y de traspaso, códigos de salida.
- `tests/respaldo.bats` — **nuevo**.
- `tests/ensayo_restauracion.sh` — **nuevo**: el **ensayo real** con Docker (respaldo → destino
  vacío → restauración → comprobación), fuera del repo y fuera de `/tmp`.

Criterios de aceptación:

1. `python3 scripts/backup.py` **sin** `AGE_RECIPIENT` → **código 5** y **no** escribe ningún
   artefacto en claro (no hay `data.tar.gz` ni `.env` en la carpeta).
2. Con receptor age, el respaldo contiene `data.tar.gz.age`, `env.vars`, `env.age`,
   `manifest.json` y `compose.yaml`, y **ningún** `.env` en claro; el manifiesto declara el sha256
   de todos ellos.
3. `python3 scripts/check_backup.py <respaldo>` → 0; si se cambia un byte del artefacto cifrado →
   **código 2**; si se añade un `.env` en claro → **código 4**.
4. `python3 scripts/restore.py <respaldo>` sin `--confirmar` ni `--dry-run` → **no** escribe nada.
5. `python3 scripts/restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION` sobre un volumen
   **ocupado** → **código 5**.
6. Sobre un volumen **vacío** → restaura y el flujo vuelve (verificado en el ensayo real).
7. Un tar con un miembro `../escape` o un symlink → **rechazado** (código 5), y **no** se escribe
   nada fuera del destino.
8. Sin firma válida → **código 6**: **no** se restaura.
9. `tests/ensayo_restauracion.sh` (Docker) deja constancia: `restaurado=1`, `flujo_presente=1`,
   `destino_ocupado=5`.

Comando de verificación:
`bash $S/verificar.sh node-red-kit 3 'bats tests/respaldo.bats'` — salida esperada: todo en
verde, `bats` con código 0.

## Tarea 4 — Catálogo, política de datos personales y estado real de despliegue

Archivos exactos:

- `catalogo.yaml` — **reescrito** con el esquema del portal: `id`, `nombre`, `descripcion`,
  `software` (nombre, versión, imagen con digest, `fuente`, `licencia.spdx` **Apache-2.0**, texto
  de la licencia en `LICENSE-Node-RED.txt` y la nota de Ley 17.336), `base_de_datos` (**no hay**:
  el estado vive en el volumen `data`; se dice con esas palabras), `estado`, `url`, `receta`,
  `variables`, `documentacion`, `despliegue` (plataforma, proyecto, servicio, puerto, estado,
  `verificado` fechado, `url`), `respaldo` (respaldar/verificar/restaurar, contrato, alcance,
  prueba, frecuencia) y `secretos` y `datos_personales`.
- `docs/POLITICA-DATOS-PERSONALES.md` — **nuevo**: inventario (flujos, credenciales cifradas de
  los nodos, contexto durable, logs), control de acceso, minimización, retención, supresión,
  acceso al respaldo y tránsito, y **qué NO decide el kit** (Ley 21.719).
- `docs/estado-despliegue.md` — **nuevo**: el resultado **real** de `scripts/estado-coolify.sh`
  (consulta de solo lectura), con fecha, y el motivo por el que el kit no está dado de alta.
- `tests/catalogo.bats` — **nuevo**.

Criterios de aceptación:

1. `catalogo.yaml` trae `id`, `nombre`, `software`, `receta`, `variables`, `despliegue`,
   `respaldo`, `secretos`, `datos_personales`, y dentro de `software` `licencia`, `licencia_url`,
   `upstream`, `version`, `imagen`; dentro de `despliegue` `estado`, `url`, `verificado`; dentro de
   `respaldo` `backup`, `restore`, `check_backup`.
2. `catalogo.yaml` **lista todas** las variables de `deploy/.env.example`.
3. `catalogo.yaml` **no** afirma un despliegue sin URL: si el estado empieza por `desplegado`, la
   URL no es `null`.
4. `catalogo.yaml` fecha el estado de despliegue (`verificado: "AAAA-MM-DD…`).
5. Todos los `scripts/…` citados por el catálogo **existen**.
6. `scripts/estado-coolify.sh` **se ejecuta de verdad** contra el panel (solo lectura) y su
   resultado queda escrito en `catalogo.yaml` y en `docs/estado-despliegue.md`.

Comando de verificación:
`bash $S/verificar.sh node-red-kit 4 'bats tests/catalogo.bats'` — salida esperada: todo en
verde, `bats` con código 0.

## Tarea 5 — Cierre: documentación, suite completa y escáneres

Archivos exactos:

- `README.md` — **modificado**: apunta a `deploy/README.md`, `catalogo.yaml`,
  `docs/CONTRATO-RESPALDO.md`, `docs/POLITICA-DATOS-PERSONALES.md` y `docs/estado-despliegue.md`,
  y dice **qué se verificó de verdad** (con Docker) y qué no.
- `docs/ACCEPTANCE.md` — **modificado**: separa lo verificado en este entorno de lo que sigue
  pendiente en un entorno real.
- `docs/RESTORE.md` — **modificado**: el procedimiento nuevo (firma, `age`, `--confirmar`).
- `.gitleaks.toml` — **comprobado**: `useDefault = true` y **sin** allowlist (no hay allowlist que
  prueba no son secretos y no hay allowlist que pueda dejar pasar un secreto real).
- `tests/ayudante.bash` — **nuevo**: utilidades comunes de la suite.

Verificación final (toda con salida real):

- `bash $S/verificar.sh node-red-kit final 'bats tests'` — la suite completa en verde.
- `bash $S/verificar.sh node-red-kit final 'shellcheck -x scripts/coolify-check.sh scripts/estado-coolify.sh ops/preflight.sh ops/initialize.sh'` — sin avisos.
- `bash $S/verificar.sh node-red-kit final 'python3 -m py_compile scripts/*.py'` — sin error.
- `bash $S/verificar.sh node-red-kit final 'node --check ops/validar_destinos.js'` — sin error.
- `bash $S/verificar.sh node-red-kit final 'red-team-fuzzer . ; test $? -eq 0'` — salida 0.
- `bash $S/verificar.sh node-red-kit final 'universal-pattern-detector --with-semgrep . ; test $? -eq 0'` — salida 0.
- `bash $S/verificar.sh node-red-kit final 'gitleaks detect --config .gitleaks.toml --no-banner --redact . ; test $? -eq 0'` — salida 0.

## Fuera de alcance

- **Push, PR, merge, release y despliegue**: el encargo los prohíbe. La rama queda local.
- **Alta en Coolify** del kit: es manual y necesita dominio y volumen; lo que sí se hace es
  **consultar el estado real** y documentarlo.
- **Publicar el dominio** del editor de flujos: no se publica nada.
- **Migrar los flujos existentes** de otra instancia: no hay ninguna.
- **Cambiar la imagen o la versión de Node-RED**: el kit sigue en 5.0.8 con su digest.
- **Base de datos**: este kit **no tiene** base de datos y no declara ninguna variable de conexión.
  El guard de destino y el verificador de base de datos se copian cerrados y quedan disponibles,
  pero el kit **no declara** `PGHOST`, `PGHOSTADDR`, `PGSSLMODE` ni `DB_*`.
- **CI de GitHub**: el repo no la tiene y el Grupo A no la pide (es del Grupo B).
- **Panel de la consola / Inertia**: el editor de Node-RED es de la aplicación de terceros; no se
  construye una consola propia.

## Docker permitido

Alcance **exacto**, y nada fuera de él:

- Levantar **la imagen que el propio compose declara**
  (`nodered/node-red:5.0.8@sha256:b5adb6c9…` y `alpine:3.22`) para el ensayo de respaldo y
  restauración (`tests/ensayo_restauracion.sh`).
- Crear, listar y borrar **el volumen Docker del kit** (`hefesto-flujos-*-data` y los volúmenes
  de prueba con prefijo `hefesto-prueba-`), y los contenedores one-shot que lanza el compose.
- `docker compose config` (render) del compose del kit.
- **No** se toca ningún otro contenedor, volumen, red o imagen del host; **no** se ejecutan
  `docker compose down -v` sobre proyectos ajenos; **no** se usa `docker system prune`.

Si Docker no estuviera disponible, se haría la prueba más fuerte posible sin él (suite en claro,
con age de prueba y extracción sobre un directorio temporal) y se dejaría escrito en
`verificacion.txt` **qué no se pudo probar**.

PLAN_LISTO
