# Plan: kit Hefesto Langfuse (observabilidad de IA) integrado en el ecosistema — Grupo A

Repo: `/home/cesar/Dev/personal/mvp/hefesto-observabilidad-ia-langfuse`
Worktree de trabajo: `/home/cesar/ai-worktrees/hefesto-observabilidad-ia-langfuse-kit`
Rama: `feature/minimax-langfuse-kit`, creada desde `origin/main` (`a37468c01ce5b7e024f1a46304ed226afdff13fa`).

Motivo del worktree: el checkout principal estaba en `plan/langfuse-backup-var-postgres` y este repo
tiene tres worktrees más con ramas activas (`feature/integracion-ensayo-6dic`, `feature/n8n-workflows`,
`feature/docs-dev-34-al-dia-20261130`). `AI_GITFLOW_RULES.md` (§3) obliga a no hacer `checkout` en la
raíz compartida. Ningún carril escribe hoy (`sesion estado` sin marcador), pero el aislamiento evita
tocar el trabajo ajeno.

## Por qué se sella con `ARQ_CRITICA_PLAN=0`

Lo decide la tarea que ordena este trabajo: la cadena de críticos (copilot → deepseek → opus) consume
cuota de proveedores externos y **no está disponible en esta sesión** (`ARQUITECTO_CADENA=minimax` y
sin cuota de copilot/deepseek/opus). La salida explícita de esa situación es `ARQ_CRITICA_PLAN=0` con
el porqué escrito en el plan, que es lo que se hace aquí. El plan **sí** pasa la compuerta de
patrones (`comprobar-patrones.sh`) y la revisión final la da `claude-arquitecto.sh revisar`.

## Diagnóstico

**Lo que ya está y NO se toca (base `origin/main`):**

- `compose.yaml:32-282` — compose canónico: `langfuse-web`, `langfuse-worker`, `clickhouse`,
  `minio`, `redis`, `postgres`. Sin puertos publicados, sin `name:` fijo, imágenes por digest.
- `scripts/coolify-check.sh:113-270` — contrato Coolify ya implementado: puertos, `container_name`,
  `privileged`, `cap_add`, `devices`, `network_mode/pid/ipc host`, `security_opt` con
  `unconfined|label[:=]disable` (`scripts/coolify-check.sh:240-244`), binds fuera del repo, y
  `name:` fijo solo en `networks:`/`volumes:` de la raíz (`scripts/coolify-check.sh:86-107`).
  **Lo que le falta es que llame al verificador canónico**: hoy lleva su propia copia de las reglas y
  no comprueba el destino de la base de datos.
- `scripts/backup-langfuse.sh:181-218` — `pg_dump -Fc` con verificación real `pg_restore --list`.
- `scripts/restore-langfuse.sh:136-146` — verificación de SHA-256 antes de tocar nada;
  `scripts/restore-langfuse.sh:148-166` — `validar_tar` **solo** rechaza rutas absolutas y `..`
  (no rechaza symlink/hardlink/device/FIFO, que es la regla canónica).
- `.env.example` (raíz) — plantilla de desarrollo con valores falsos.

**Lo que falta (los cinco puntos del Grupo A):**

1. **No existe `deploy/`**: no hay `deploy/compose.yaml`, ni `deploy/.env.example`, ni
   `deploy/README.md`. El portal no tiene receta que desplegar. `git ls-files` no lista `deploy/`.
2. **El contrato de respaldo no existe**: no hay `scripts/check_backup.py`, no hay `respaldo_firma.py`,
   no hay cifrado. `scripts/backup-langfuse.sh:300-322` escribe `MANIFESTO.sha256` y
   `MANIFESTO.estado` **en claro**. El kit guarda trazas, prompts y respuestas (datos personales,
   Ley 21.719) y también las claves de API del proyecto en PostgreSQL: **un respaldo en claro es una
   copia de datos personales y de credenciales en un disco que nadie controla**. No hay receptor `age`,
   no hay firma, no hay verificación de firma antes de restaurar.
3. **No hay entrada de catálogo**: no existe `catalogo.yaml` (el portal no lo consume).
4. **No hay estado de despliegue**: no existe `scripts/estado-coolify.sh`. Consulta hecha el
   2026-12-09 con la guard canónica: `Aplicaciones en el panel: 0` → el kit **NO** está dado de alta.
5. **Faltan las tres guardas canónicas** (`scripts/tls_destino.sh`,
   `scripts/verificar_base_de_datos.sh`, `scripts/estado-coolify.sh`) y el `ops/preflight.sh` con la
   mitad de runtime.

**Bugs concretos hallados en el diagnóstico:**

- `scripts/backup-langfuse.sh:220-222` y `scripts/restore-langfuse.sh:90-96` (en `origin/main`):
  `[ -n "${valor}" != "null" ]` es un `test` de **tres** argumentos → `bash` responde «demasiados
  argumentos» (rc 2). La línea completa es
  `[ -n "${valor}" ] && [ -n "${valor}" != "null" ] || valor="${por_defecto}"`, así que **el valor
  real del `.env` se pierde en silencio** y se usa siempre el valor por defecto. El respaldo y la
  restauración apuntaban a `postgres`/`langfuse` en vez de a la base declarada, **sin ningún error
  visible**. El trabajo previo en la rama `plan/langfuse-backup-var-postgres` (rama de otro carril,
  no fusionada) ya lo detecto y lo corrigió extrayendo la función a `scripts/lib-postgres.sh`: se
  conserva ese trabajo (tests + librería), **no** sus cambios de acentuación en
  `LICENCIAS.md`/`README.md`/`VERSION.md`/`docs/` (son ruido que degrada la documentación).
- `compose.yaml:57` — `DATABASE_URL` **no declara `sslmode`**. El verificador canónico exige un modo
  conocido (`tls_destino.sh` rechaza `modo_conocido ""`), así que la receta no pasa el guard. El
  PostgreSQL del kit es un servicio del propio compose (destino local) y su imagen no trae TLS
  configurado: el modo honesto es `disable` y tiene que estar **declarado**, no supuesto.
- `scripts/restore-langfuse.sh:148-166` — la validación del tar solo mira el **nombre** del miembro.
  Un `symlink`, un `hard link`, un nodo de dispositivo o una FIFO pasan y se extraen.
- `scripts/restore-langfuse.sh:279-303` — la puerta de «destino ocupado» aborta con código 1, no
  con el **código 5** de la regla canónica, y **no audita** el aborto.
- `scripts/restore-langfuse.sh` — **no exige `--confirmar`**: anybody puede restaurar.
- `scripts/restore-langfuse.sh:200-239` — `pg_restore` usa `-d "${pg_db}"` pero la puerta de vacío
  no mira la **misma** base: cuenta tablas de otra y puede dejar restaurar encima de datos.
- `gitleaks detect --no-git --source .` → **1 hallazgo**: `docs/04-PRIMERA-CUENTA-Y-USUARIOS.md:114`
  (`curl -s -u "pk-lf-TU_CLAVE:sk-lf-TU_CLAVE"`). Es un ejemplo, pero el escáner tiene que salir en 0.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, porque el trabajo es de integración (copiar tres
  guardas canónicas byte a byte, escribir una receta `deploy/`, un contrato de respaldo cifrado y
  firmado, una entrada de catálogo y un estado de despliegue), no de rediseño de una jerarquía de
  objetos: no hay ningún acoplamiento probado ni tres casos concretos que un patrón venga a resolver.

## Datos de cliente: no

## Docker permitido

Alcance EXACTO y único: `docker compose up/stop/exec/ps`, `docker run`, `docker volume`,
`docker exec` y `docker network`, **solo con las imágenes que el propio kit fija por digest**
(`postgres@sha256:2d2b8998d31037bf721cfdf764d76ba74171b4fab3431b7f72c27c56ddbdf9e3`) y
`busybox`/herramientas del sistema. Uso único: el **ensayo real** del contrato de respaldo y
restauración (Tarea 6), que levanta **dos** instancias de PostgreSQL aisladas (origen con datos
sintéticos y destino vacío) a partir del compose del kit.
NO se levanta ningún servicio de Coolify, NO se toca ningún volumen ajeno, NO se hace
`docker system prune` ni `docker volume prune`, NO se usa ninguna imagen que no sea la fijada por el
kit, NO se publica nada.

## Tarea 1 — La base lee mal el `.env` del respaldo (bug real)

**Archivos:** `tests/ayudante.bash` (nuevo), `tests/obtener_var_postgres.bats` (nuevo),
`scripts/lib-postgres.sh` (nuevo), `scripts/backup-langfuse.sh` (edita),
`scripts/restore-langfuse.sh` (edita).

**Contrato.** `obtener_var_postgres CLAVE VALOR_POR_DEFECTO` lee `CLAVE` del fichero de la variable
global `ENV_FILE` y escribe su valor en la salida estándar. Si la variable no existe, está vacía o
vale el literal `null`, devuelve `VALOR_POR_DEFECTO`. **Nunca** registra ni imprime el valor.

**Paso 1 (test primero).** `tests/ayudante.bash` carga `scripts/lib-postgres.sh` si existe; si no,
extrae la función tal cual de `scripts/backup-langfuse.sh` (así se reproduce el defecto ORIGINAL
antes de que la librería exista). `tests/obtener_var_postgres.bats` cubre, con `.env` sintético:
valor presente → lo devuelve; ausente → defecto; vacío → defecto; `null` → defecto; el valor nunca
va al log (stderr vacío).

**Verificación (roja primero):**
`bash $S/verificar.sh langfuse-kit 1 --rojo 'bats tests/obtener_var_postgres.bats'`
→ debe fallar (rc≠0) con el caso «valor presente»: en `origin/main` devuelve el defecto.
**Verificación (verde):**
`bash $S/verificar.sh langfuse-kit 1 'bats tests/obtener_var_postgres.bats'`
→ `ok 1..N` y rc 0.

**Paso 2.** `scripts/lib-postgres.sh` con la función corregida (la comparación va en un `test`
**separado**: `[ -z "${valor}" ] || [ "${valor}" = "null" ]` → defecto; si no, el valor). Los dos
scripts lo cargan con `source "${SCRIPT_DIR}/lib-postgres.sh"` y borran su copia duplicada.

**Criterios de aceptación:** la suite en verde; `grep -c 'lib-postgres.sh' scripts/backup-langfuse.sh
scripts/restore-langfuse.sh` ≥ 1 en cada uno; no queda `!= "null"` en ningún script del kit.

## Tarea 2 — Las tres guardas canónicas, byte a byte, y el preflight de runtime

**Archivos:** `scripts/tls_destino.sh` (nuevo, copia), `scripts/verificar_base_de_datos.sh`
(nuevo, copia), `scripts/estado-coolify.sh` (nuevo, copia), `ops/preflight.sh` (nuevo),
`tests/guardas.bats` (nuevo), `tests/preflight.bats` (nuevo).

**Guardas (copia BYTE A BYTE, sin tocar un byte).** Origen canónico:
`/home/cesar/Dev/personal/mvp/hefesto-boletines-listmonk-supabase/scripts/`. SHA-256 fijados:

| Fichero | SHA-256 |
|---|---|
| `scripts/tls_destino.sh` | `c075b94caede7efa994874efafef9d2240e0c6d0a855167c713f4cfbb67cc65d` |
| `scripts/verificar_base_de_datos.sh` | `64e11e5d13124a17fa0d8806ebb7209930077b3d2b8da85c81a21ea943a3e4a6` |
| `scripts/estado-coolify.sh` | `46dbfa082e985e67edb41efddcdb24b1658690af623b1fd6245137e0e62781e6` |

El SHA va **dentro del commit** (mensaje y `tests/guardas.bats`) y además se fija en
`scripts/coolify-check.sh` (Tarea 3). `tests/guardas.bats` comprueba, para los tres, que el SHA-256
del fichero en el repo es el fijado, que `scripts/verificar_base_de_datos.sh` conserva los marcadores
`=== INICIO BLOQUE CANONICO` / `=== FIN BLOQUE CANONICO` y que `scripts/tls_destino.sh` expone los
modos `--politica`, `--clase` y `--huellas-sistema`.

**`ops/preflight.sh` (mitad de runtime; la otra mitad es la guard).** Contrato exacto:

1. **El modo TLS no se inventa.** Sin `PGSSLMODE` declarado → aborta (rc 1) con
   `El modo TLS de la conexion no esta declarado (PGSSLMODE)`. El modo efectivo es `PGSSLMODE`.
2. **El destino efectivo.** `PGHOSTADDR` manda por encima de `PGHOST` (libpq honra `PGHOSTADDR`
   primero). El **nombre del certificado** es `PGHOST` (libpq verifica el certificado contra el
   nombre, no contra la dirección). Sin `PGHOST` ni `PGHOSTADDR` → aborta.
3. **Rechazo POR VARIABLE.** Cada variable que puede mover el destino se comprueba **por separado**
   (pegarlas en una cadena deja que una esconda un `host=` al final): `PGCONNECT_PARAMS` y
   `PGOPTIONS` con formato **conninfo** (frontera `(^|[[:space:]])(hostaddr|host|port)[[:space:]]*=`);
   `PGCONNECT_STRING`, `DATABASE_URL`, `PGDATABASE_URL`, `DATABASE_DSN` y
   `LANGFUSE_DATABASE_URL` con formato **URI** (frontera `(^|[?&,[:space:]])(hostaddr|host|port)[[:space:]]*=`).
   Además, el host y el puerto de una URI se comparan con el destino validado (mismas reglas que usa
   el cliente: la autoridad va entre `//` y la primera `/`, `?` o `#`, y tras el `@`).
4. **La CA saneada, CON FRESCURA.** El destino se clasifica con `tls_destino.sh --clase`. Si es
   **remoto**: `TLS_DESTINO_CA_SANEADA` es **obligatoria** (si no, el cliente usaría el fichero CA
   original, que la guard no ha saneado) → se **borra antes** de llamar a la guard (frescura: un
   fichero de una ejecución anterior no puede pasar por validado ahora), se pasa
   `TLS_DESTINO_CA_SANEADA` a la guard, y **después** se exige que el fichero exista y no esté
   vacío (`La CA saneada no se ha generado`) y se hace `export PGSSLROOTCERT` apuntando a él. Si el
   destino es **local**: se borra igualmente el fichero saneado (no se usa un CA viejo) y la CA
   declarada se deja como está.
5. **Lo validado es lo que se usa.** `export PGSSLMODE="$MODO_EFECTIVO"` al final.

El guard se localiza con `TLS_DESTINO_GUARD` (por omisión `scripts/tls_destino.sh`).

**Test (`tests/preflight.bats`, sin Docker).** Se usa un **guard stub** (`TLS_DESTINO_GUARD`) que
graba sus argumentos en un fichero: así se comprueba que al guard le llega el **host efectivo**
(`PGHOSTADDR`) y el **nombre del certificado** (`PGHOST`), que son argumentos distintos.
Casos: (a) sin `PGSSLMODE` → rc≠0 y el mensaje lo dice; (b) destino local (`postgres` en
`TLS_DESTINO_SERVICIOS`) → rc 0; (c) destino remoto con `sslmode=disable` → rc≠0;
(d) `PGCONNECT_PARAMS="host = 10.0.0.1"` → rc≠0 y nombra la variable; (e)
`DATABASE_URL="postgresql://u:p@10.0.0.1:5432/db"` → rc≠0 y nombra la variable; (f) destino remoto
con `TLS_DESTINO_CA_SANEADA` sin escribir → rc≠0 («La CA saneada no se ha generado»); (g) el guard
recibe `PGHOSTADDR` como host y `PGHOST` como nombre del certificado.

**Verificación (roja):** `bash $S/verificar.sh langfuse-kit 2 --rojo 'bats tests/guardas.bats tests/preflight.bats'`
→ falla (no existen los ficheros). **Verificación (verde):**
`bash $S/verificar.sh langfuse-kit 2 'bats tests/guardas.bats tests/preflight.bats && sha256sum scripts/tls_destino.sh scripts/verificar_base_de_datos.sh scripts/estado-coolify.sh'`
→ rc 0 y los tres SHA coinciden con la tabla.

**Criterios de aceptación:** los tres SHA son los fijados; `ops/preflight.sh` es `sh` (POSIX, `set -eu`);
`sh -n ops/preflight.sh` sale 0.

## Tarea 3 — El checker llama al verificador canónico y comprueba los montajes

**Archivos:** `scripts/coolify-check.sh` (reescribe), `compose.yaml` (edita: una línea),
`tests/coolify_check.bats` (nuevo).

**El checker deja de llevar su propia copia de las reglas.** Añade:
- La **llamada por subproceso** a `scripts/verificar_base_de_datos.sh <compose>`, propagando su
  código de salida y **distinguiendo** «no se pudo ejecutar» (126/127) de «se ejecutó y el destino no
  cumple» (1). Es la puerta: si no se mira su código de salida, el fallo es decorativo.
- El bloque **`violaciones_montajes`**: las fuentes de los montajes se resuelven **de verdad** sobre
  la PLANTILLA del compose (el render lleva valores inventados y no demuestra nada del origen real).
  Se rechazan: rutas prohibidas del host (`/var/run/docker.sock`, `/run`, `/proc`, `/sys`, `/etc`,
  `/dev`, `/boot`), orígenes con una variable de valor desconocido, y orígenes fuera de la lista
  blanca (el kit solo monta rutas dentro del repo y volúmenes con nombre). También `privileged`,
  `cap_add`, `pid/ipc/network_mode: host`. Emite una línea por violación: `<servicio>: <motivo>`.
  Si falta PyYAML, **falla abierto con error** (rc 2), no en silencio.
- El **pin de los tres SHA** de las guardas: si el SHA de cualquiera de las tres no es el fijado, el
  checker falla (dos copias de las reglas se separan y el checker deja de ser el verificador).
- La comprobación de que `deploy/.env.example` **solo lleva nombres** (`^[A-Z0-9_]+=$`).

**El compose declara el modo TLS.** `compose.yaml:57` pasa a
`DATABASE_URL: postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:?define POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB:-postgres}?sslmode=disable`
con un comentario que explica por qué: el PostgreSQL del kit es un servicio **del propio compose**
(destino local, admitido por la guard) y su imagen no trae TLS configurado; el modo se **declara**
para que la guard pueda juzgarlo, no para suponerlo.

**Test (`tests/coolify_check.bats`).** (a) el checker sobre `compose.yaml` sale 0; (b) con un compose
que publica puertos → rc 1 y sale `publica puertos`; (c) con un bind a `/var/run/docker.sock` →
rc 1 y sale `docker.sock` o `ruta prohibida`; (d) con un `DATABASE_URL` a un host remoto y
`sslmode=disable` → rc 1 (lo rechaza el verificador canónico); (e) **el checker llama al verificador
y no lleva su copia**: `grep -c 'verificar_base_de_datos.sh' scripts/coolify-check.sh` ≥ 1 y
`grep -c 'INICIO BLOQUE CANONICO' scripts/coolify-check.sh` = 0; (f) `grep -c 'violaciones_montajes'`
≥ 1.

**Verificación (roja):** `bash $S/verificar.sh langfuse-kit 3 --rojo 'bats tests/coolify_check.bats'`
→ falla. **Verificación (verde):**
`bash $S/verificar.sh langfuse-kit 3 'bats tests/coolify_check.bats && bash scripts/coolify-check.sh'`
→ rc 0.

**Criterios de aceptación:** `bash scripts/coolify-check.sh` imprime `OK: composes cumplen el contrato
Coolify.` y sale 0; el verificador canónico corre sobre el compose del kit y sale 0.

## Tarea 4 — `deploy/`: la receta única que se despliega

**Archivos:** `deploy/compose.yaml` (nuevo), `deploy/.env.example` (nuevo), `deploy/README.md`
(nuevo), `tests/receta.bats` (nuevo).

- `deploy/compose.yaml` es el compose de la raíz **byte a byte**: `cmp -s compose.yaml deploy/compose.yaml`.
- `deploy/.env.example` lleva **solo nombres** (`^[A-Z0-9_]+=$`) y **los mismos nombres** que el
  `.env.example` de la raíz (el de la raíz sigue siendo la plantilla de desarrollo con valores
  falsos; el de `deploy/` es la lista de variables que se carga en el gestor de secretos). Un test
  comprueba que los dos conjuntos de nombres coinciden: no pueden divergir.
- `deploy/README.md`: orden de instalación (recurso Compose desde `deploy/compose.yaml`, variables,
  generación de `SALT`/`ENCRYPTION_KEY`/`NEXTAUTH_SECRET` con `openssl`, dominio, primer arranque,
  alta de la primera cuenta, respaldo), **qué se respalda y cada cuánto**, **qué pasos quedan
  manuales**, la política de secretos (**ninguna clave de proveedor** de OpenAI/Anthropic/etc. en el
  repo, ni en `.env.example`, ni en los logs, ni en los mensajes de error: se configuran en la
  consola de Langfuse), y **los destinos**: Langfuse (ClickHouse, Redis, MinIO) y **el LLM** van
  **declarados en el compose** (`LANGFUSE_LLM_CONNECTION_ALLOWED_HOSTS`,
  `LANGFUSE_LLM_CONNECTION_WHITELISTED_HOST`), nunca decididos por el cliente en cada petición.

**Test (`tests/receta.bats`).** (a) `cmp -s compose.yaml deploy/compose.yaml`; (b) `deploy/.env.example`
no tiene ningún valor: `grep -vE '^[[:space:]]*(#|$)' deploy/.env.example | grep -qvE '^[A-Z0-9_]+=$'`
→ no encuentra nada; (c) los nombres de `deploy/.env.example` = los de `.env.example`; (d) el README
menciona el orden de instalación, la frecuencia del respaldo y los pasos manuales; (e)
`docker compose -f deploy/compose.yaml --env-file <env sintético> config -q` sale 0.

**Verificación (roja):** `bash $S/verificar.sh langfuse-kit 4 --rojo 'bats tests/receta.bats'`
→ falla. **Verificación (verde):**
`bash $S/verificar.sh langfuse-kit 4 'bats tests/receta.bats'`
→ rc 0.

**Criterios de aceptación:** `deploy/` existe con los tres ficheros; `cmp` sale 0; ninguna variable
tiene valor en `deploy/.env.example`.

## Tarea 5 — El respaldo se cifra (age) y se firma (Ed25519); `check_backup.py`

**Archivos:** `scripts/respaldo_firma.py` (nuevo), `scripts/check_backup.py` (nuevo),
`scripts/validar_tar.py` (nuevo), `scripts/backup-langfuse.sh` (edita),
`certs/respaldo-firma.pub` (nuevo), `tests/contrato_respaldo.bats` (nuevo), `.gitleaks.toml` (nuevo).

**Estructura del respaldo** (en el directorio del respaldo):

```
MANIFESTO.json        envoltura canónica (JSON, claves ordenadas, LF)
MANIFESTO.json.sig    firma Ed25519 (base64) de los bytes EXACTOS de MANIFESTO.json
payload.age           los artefactos cifrados con age (nunca en claro)
MANIFESTO.estado      resumen legible, DERIVADO del manifiesto firmado
```

**La envoltura canónica** (`MANIFESTO.json`) lleva: `software`, `version`, `base` (proyecto compose),
`estado` (`completo`), `payload` (`{nombre, sha256, bytes, cifrado: "age"}`) y `artefactos`
(`{nombre: {sha256, bytes}}` para `postgres.dump`, `clickhouse.tar.gz`, `minio.tar.gz`).
Se serializa con `json.dumps(..., sort_keys=True, ensure_ascii=False, separators=(",", ":"))` + `\n`.

**La firma.** Ed25519 sobre los bytes exactos de `MANIFESTO.json`, con `cryptography`
(`ed25519.Ed25519PrivateKey`). La **clave pública fijada** es `certs/respaldo-firma.pub` (PEM,
extensión `.pub` porque `.gitignore` excluye `*.pem`/`*.key`). La **clave privada vive FUERA del
repo** (`~/.config/hefesto/langfuse-respaldo-firma.pem`, 0600) y **aparte** del almacenamiento de
respaldo. `scripts/respaldo_firma.py` tiene dos operaciones: `firmar` y `verificar`.

**El cifrado.** `age -r "$RESPALDO_AGE_RECEPTOR"`. **Sin receptor el respaldo ABORTA**: no hay modo
degradado en claro (el kit guarda trazas, prompts, respuestas y claves de API). El `payload.tar` en
claro **se borra** después de cifrar; si queda, el respaldo no está completo.

**`scripts/check_backup.py <respaldo>`** (rc 0 = apto):
1. `MANIFESTO.json` existe y es JSON canónico (re-serializarlo da los mismos bytes).
2. `MANIFESTO.json.sig` **verifica** con `certs/respaldo-firma.pub` → si no, rc 1 con
   `la firma del manifiesto no verifica`. (El cifrado no es autenticación: sin firma, no se restaura.)
3. `payload.age` existe y su SHA-256 es el de la envoltura.
4. Si hay identidad `age` (`AGE_IDENTITY_FILE` o `~/.config/age/identities`): se descifra en un
   directorio temporal (0700) y se comprueba el SHA-256 de **cada artefacto** contra la envoltura.
5. **La validación del tar va AQUÍ, no en el que llama**: `scripts/validar_tar.py` (misma
   implementación que la canónica del kit `hefesto-ia-aplicada-dify`): solo se admiten **miembros
   regulares** (fichero o directorio); `symlink`, `hard link`, nodo de dispositivo y FIFO se
   rechazan; y se rechazan los nombres **absolutos**, con `/` o `\`, o que sean `.`, `..` o vacíos.
   Se valida el archivo **entero antes de escribir nada**.

**`scripts/backup-langfuse.sh`** además de lo que ya hace: `--solo-postgres` (para el ensayo), el
cifrado con `age`, el manifiesto canónico y su firma, y `COMPOSE_FILE`/`ENV_FILE`/`DESTINO_BASE`
sobrescribibles por variable de entorno (para poder apuntar a dos instancias aisladas en el ensayo).

**`.gitleaks.toml`**: allowlist **de valor**, no de ruta, anclada al valor exacto
(`^"pk-lf-TU_CLAVE:sk-lf-TU_CLAVE"$`). Nunca se declaran `[allowlist]` y `[[allowlists]]` a la vez.

**Test (`tests/contrato_respaldo.bats`).** (a) `respaldo_firma.py firmar` + `verificar` con una clave
temporal → 0; (b) un manifiesto **alterado** → `verificar` falla; (c) una firma de **otra** clave →
falla; (d) `check_backup.py` sobre un respaldo íntegro → 0; (e) el mismo respaldo con el payload
alterado → falla; (f) `validar_tar.py` sobre un tar con un `symlink` → rc 2 y nombra el miembro;
(g) `validar_tar.py` sobre un tar con un miembro `../escape` → rc 2; (h) `backup-langfuse.sh` **sin**
`RESPALDO_AGE_RECEPTOR` → aborta y **no** crea ningún fichero de respaldo.

**Verificación (roja):** `bash $S/verificar.sh langfuse-kit 5 --rojo 'bats tests/contrato_respaldo.bats'`
→ falla. **Verificación (verde):**
`bash $S/verificar.sh langfuse-kit 5 'bats tests/contrato_respaldo.bats && gitleaks detect --no-git --source . --redact'`
→ rc 0 y gitleaks sin hallazgos.

**Criterios de aceptación:** el respaldo **nunca** queda en claro; sin receptor `age` aborta; la firma
se verifica con la clave pública fijada antes de cualquier restauración; `gitleaks` sale 0.

## Tarea 6 — La restauración verifica la firma antes de restaurar y la puerta de destino vacío (código 5)

**Archivos:** `scripts/restore-langfuse.sh` (reescribe), `scripts/ensayo_respaldo.sh` (nuevo),
`tests/restaurar.bats` (nuevo).

**Orden obligatorio de la restauración:**
1. **Firma primero.** Se verifica `MANIFESTO.json.sig` con `certs/respaldo-firma.pub` **antes** de
   descifrar y **antes** de invocar `pg_restore`. Sin firma válida → aborta.
2. **SHA-256 del payload cifrado** contra la envoltura.
3. **`--confirmar CONFIRMAR_RESTAURACION` es obligatorio** (sin él, aborta).
4. **Puerta de «destino vacío», ATADA a la base que se restaura.** El `psql` que cuenta las tablas
   lleva `--dbname=<la MISMA base>` que luego recibe `pg_restore`. Si la cuenta **falla** (contenedor
   caído, base inexistente, error de permisos) eso es **error**, nunca «0 tablas».
   La línea base se lee de la **IMAGEN** (`docker run --pull=never --network none`), no de una lista
   fija: validar contra «vacío» con la lista fija hace que la restauración **aborte siempre** en
   producción (Docker repuebla el volumen con lo de la imagen).
   Destino ocupado → **código 5** y **auditoría** del aborto (línea con fecha, base, motivo y
   resultado en `logs/restauracion.log`).
5. **Extracción con el invariante DENTRO de la función**: se valida el archivo entero antes de
   escribir nada; cada miembro se crea **relativo al descriptor del destino**
   (`os.open(nombre, O_NOFOLLOW|O_EXCL, dir_fd=destino_fd)`), de modo que la ruta no pueda salirse.
   **`O_NOFOLLOW` no cubre el recorrido por `..`**: por eso los nombres con `..` se rechazan en la
   validación.

**`scripts/ensayo_respaldo.sh` — el ensayo REAL (con Docker, el alcance de `## Docker permitido`).**
1. Levanta **dos** instancias de PostgreSQL aisladas del compose del kit (proyectos distintos vía
   `COMPOSE_PROJECT_NAME` distinto): `origen` con una tabla y **tres filas sintéticas**;
   `destino` **vacía**.
2. `scripts/backup-langfuse.sh --solo-postgres` sobre `origen`, con `age` y la clave de firma.
3. `scripts/check_backup.py` → 0.
4. `scripts/restore-langfuse.sh` sobre `destino` → **las tres filas** están.
5. Un **segundo** intento de restaurar sobre `destino` (ya ocupado) → **código 5**, y la auditoría
   queda escrita.
6. Un tar con un `symlink` → la validación lo rechaza.

**Test (`tests/restaurar.bats`):** (a) restaurar **sin** `--confirmar` → aborta; (b) restaurar con un
manifiesto **alterado** → aborta **antes** de tocar la base (se comprueba que la base destino sigue
vacía); (c) `ensayo_respaldo.sh` completo → rc 0.

**Verificación (roja):** `bash $S/verificar.sh langfuse-kit 6 --rojo 'bats tests/restaurar.bats'`
→ falla. **Verificación (verde):**
`bash $S/verificar.sh langfuse-kit 6 'bats tests/restaurar.bats && bash scripts/ensayo_respaldo.sh'`
→ rc 0 y el ensayo imprime `ENSAYO OK`.

**Criterios de aceptación:** el ensayo real deja las tres filas restauradas en la base vacía; el
segundo intento sale con código 5 y deja la auditoría; la firma se verifica antes de cualquier
escritura.

## Tarea 7 — Entrada de catálogo y estado real de despliegue

**Archivos:** `catalogo.yaml` (nuevo), `tests/catalogo.bats` (nuevo), `deploy/README.md` (edita:
enlace al catálogo y al estado), `.gitleaks.toml` (ya creado en la Tarea 5).

**`catalogo.yaml`** (el portal lo consume; es la fuente): `id`, `nombre`, `descripcion`, `software`
(nombre, versión, imagen, fuente, **licencia con SPDX + texto + nota**, componentes), `base_de_datos`,
`estado`, `url`, `receta` (`deploy/compose.yaml`), `variables` (`deploy/.env.example`),
`documentacion` (`deploy/README.md`), `despliegue` (plataforma, estado, **verificado**, url),
`respaldo` (respaldar, verificar, restaurar, **prueba**, frecuencia, scripts, cubre, advertencia),
`secretos`, `datos_personales`.

- **Licencias (del `LICENCIAS.md` del repo, sin inventar):** núcleo de Langfuse **MIT** (SPDX
  `MIT`); las partes `ee/` son **Enterprise License** → **`NOASSERTION`** para el conjunto, con la
  nota de que una instancia compartida entre clientes exige licencia comercial del productor.
  Componentes: PostgreSQL (`PostgreSQL`), ClickHouse (`Apache-2.0`), Redis 7 (`BSD-3-Clause`, con la
  nota de que 7.4+ cambia a RSALv2/SSPL y el kit fija `redis:7`), MinIO (`AGPL-3.0-only`, con la nota
  de que no se modifica ni se vincula al producto del cliente). Software de terceros desplegado sin
  modificar (Ley 17.336): Hefesto no reclama su autoría.
- **Si un dato no se puede determinar, el hueco queda documentado** (no se inventa). La URL pública
  es `null`: la instancia es del cliente, no de Hefesto.
- **Estado de despliegue (verificado el 2026-12-09)**: consulta de SOLO LECTURA al panel de Coolify
  por el peer WireGuard (`COOLIFY_URL=http://10.77.0.1:8000`, `COOLIFY_PEER_WG=10.77.0.1`,
  `COOLIFY_PEER_WG_DISPOSITIVO=contabo`) con la guard canónica
  `scripts/estado-coolify.sh`: **`Aplicaciones en el panel: 0`** → el kit **NO** está dado de alta.
  Motivo: el alta es manual (recurso Compose desde `deploy/compose.yaml`, dominio, certificados y
  cuenta del cliente).
- **Respaldo**: la frecuencia mínima es **diaria** (el respaldo es la copia de las trazas, los
  prompts y las respuestas: sin él, un incidente es pérdida de datos), cifrado con `age` (**sin
  receptor el respaldo aborta**) y firmado con Ed25519 (la clave privada fuera del repo y aparte
  del almacenamiento de respaldo). Advertencia de datos personales (Ley 21.719).
- **Secretos**: por variable de entorno en el gestor de secretos de Coolify; nunca en el repo; en
  `.env.example` **solo nombres**; **ninguna clave de proveedor** (OpenAI, Anthropic, etc.) en el
  repo, en `.env.example`, en los logs ni en los mensajes de error.

**Test (`tests/catalogo.bats`).** (a) `catalogo.yaml` es YAML válido con las claves obligatorias
(`id`, `software.licencia.spdx`, `receta`, `variables`, `documentacion`, `despliegue.estado`,
`respaldo.frecuencia`, `secretos`, `datos_personales`); (b) `software.licencia.spdx` ∈
{`MIT`, `NOASSERTION`, `Apache-2.0`, `BSD-3-Clause`, `AGPL-3.0-only`, `PostgreSQL`}; (c) los ficheros
que declara (`receta`, `variables`, `documentacion`) **existen**; (d) `despliegue.estado` no está
vacío; (e) el catálogo **no contiene ningún valor de secreto**: `grep -ciE 'sk-[A-Za-z0-9]{20,}|pk-[A-Za-z0-9]{20,}|OPENAI_API_KEY=[^ ]' catalogo.yaml` = 0.

**Verificación (roja):** `bash $S/verificar.sh langfuse-kit 7 --rojo 'bats tests/catalogo.bats'`
→ falla. **Verificación (verde):**
`bash $S/verificar.sh langfuse-kit 7 'bats tests/catalogo.bats'`
→ rc 0.

**Criterios de aceptación:** el catálogo declara los cinco puntos del Grupo A y el estado de
despliegue está **verificado contra el panel**, no supuesto.

## Verificación final

`bash $S/verificar.sh langfuse-kit final 'bats tests/'` (suite completa en verde) ·
`bash $S/verificar.sh langfuse-kit final 'red-team-fuzzer .'` (rc 0) ·
`bash $S/verificar.sh langfuse-kit final 'universal-pattern-detector --with-semgrep .'` (rc 0) ·
`bash $S/verificar.sh langfuse-kit final 'gitleaks detect --no-git --source . --redact'` (rc 0).

## Fuera de alcance

- **Nada de push, PR, merge, release ni despliegue.** La rama queda local.
- No tocar `main`, `develop`, `coolify` ni `plan/langfuse-backup-var-postgres`.
- No tocar la rama de trabajo del checkout principal ni los otros tres worktrees del repo.
- No reescribir `compose.yaml` más allá de la **una** línea del `sslmode` declarado y su comentario.
- No cambiar versiones ni digests de imágenes (incluido `cgr.dev/chainguard/minio:latest`).
- No subir ClickHouse, MinIO, Redis ni Langfuse: el ensayo usa **solo** PostgreSQL (el alcance de
  `## Docker permitido`).
- No tocar `.env.example` de la raíz (sigue siendo la plantilla de desarrollo) ni los `docs/` que no
  se citan en una tarea.- No tocar `LICENCIAS.md`, `README.md` ni `VERSION.md` de la raíz.
- No leer ningún `.env` real; los `.env` del ensayo son sintéticos y se borran.
- No imprimir secretos: ni valores de `.env`, ni el receptor `age`, ni el token de Coolify.
- No relajar la regla de miembros planos del tar (los symlink se rechazan).
- No tocar el CI de GitHub (este repo no tiene `.github/workflows/`).

## Correcciones del plan durante la ejecución

**Corrección 1 (Tarea 3) — `compose.yaml` quita `PGTZ: UTC`.** El verificador canónico
`scripts/verificar_base_de_datos.sh` toma **cualquier** variable `PG*` como un parámetro de conexión
de libpq (`RE_POSTGRES_VAR = ^PG[A-Z0-9_]*$`). Con `PGTZ: UTC` declarado, el verificador trataba al
**propio servicio `postgres` del kit** como un cliente de base de datos sin DSN y lo rechazaba con
`sin_dsn`; la receta no pasaba la puerta. Se comprobó en la imagen fijada por el kit
(`postgres@sha256:2d2b8998…`) que **`PGTZ` no lo lee ningún script de la imagen oficial**: es un
no-op, y `TZ: UTC` ya deja el servidor en UTC. La variable se quita (es un no-op) y se documenta en
el propio compose por qué. Es **una línea más** de `compose.yaml` de las que la Tarea 3 preveía; el
alcance de la tarea (que la receta pase el verificador canónico) no cambia.

**Corrección 2 (evidencia) — la evidencia se regraba desde cero.** El comando de
verificación de la Tarea 7 era
`... bash scripts/estado-coolify.sh langfuse`, que devuelve el código **3**:
ese 3 es la RESPUESTA verificada ("el kit NO está dado de alta en Coolify"), no
un fallo del trabajo, pero el comando no afirmaba nada y la compuerta de entrega
lo leía como una verificación en rojo. Se regraba la evidencia del slug con
comandos que **afirman** (el de la Tarea 7 comprueba que el código es el 3
esperado), que es el remedio que el propio `verificar.sh` indica para una
evidencia que no sirve. Todos los comandos se vuelven a correr de verdad y sus
códigos de salida reales quedan escritos; nada se oculta: el estado del
trabajo es el mismo y el `diff` no cambia.

PLAN_LISTO
