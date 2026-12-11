# Kit hefesto-s3-gateway-rclone-gdrive — guards de destino, firma del respaldo, scope mínima de Drive y catálogo

## Contexto: dónde vive el repositorio

La ruta que se indicó para este kit, `/home/cesar/Dev/personal/mvp/hefesto-s3-gateway-rclone-gdrive`,
**no es un repositorio git**: `git rev-parse --git-dir` falla y no hay `.git` en ningún directorio
padre (`~/Dev` tampoco lo es). Es la copia del kit de terceros tal como se recibió, con
`deploy/`, `scripts/`, `src/`, `docker-compose.yml`, `rclone.conf.example` y `catalogo.yaml`.
El repositorio git canónico de este kit es `Hefesto-spa/hefesto-s3-gateway-rclone-gdrive`, clonado
en `/home/cesar/Dev/ai-worktrees/integ-5dic/hefesto-s3-gateway-rclone-gdrive` (limpio, sin marcador
de sesión ajeno, `origin/main` = 1502037). **Todo el trabajo de este plan se hace ahí**, en la rama
`feature/guards-firma-rclone` creada desde `origin/main`. La copia de `personal/mvp/` no se toca.

El kit ya tiene la integración del 6-dic en `main` (receta `deploy/`, contrato `backup.py` /
`restore.py` / `check_backup.py` probado con `tests/contrato_respaldo.sh`, `catalogo.yaml` y CI).
Este plan cierra lo que **falta** para el estándar de Grupo A y para la puerta a almacenamiento de
terceros que este kit es.

## Diagnóstico

1. **Los guards de destino no están versionados.** `scripts/tls_destino.sh`,
   `scripts/verificar_base_de_datos.sh` y `scripts/estado-coolify.sh` no existen en el kit, y no hay
   un `coolify-check.sh` que llame al verificador por subproceso. Este kit **no tiene base de datos**
   (es una pasarela de ficheros): el guard de destino de base no aplica, así que **no se declara
   ninguna variable de base** que afirme una base inexistente; el guard queda versionado e invocado.
2. **El manifiesto del respaldo no está firmado.** `backup.py` escribe `manifest.json` con el
   SHA-256 del artefacto **dentro del mismo directorio escribible que el artefacto**: quien puede
   escribir en el respaldo cambia el artefacto y su digest en la misma operación. El cifrado age no
   lo arregla (el receptor descifra lo que le entregan). Falta la firma Ed25519 sobre una envoltura
   canónica, verificada con la clave pública fijada **antes** de restaurar.
3. **`restore.py` no es seguro al escribir.** Escribe con `output.open("wb")`: **sigue symlinks** y
   **sobrescribe**. Además, cuando el destino está ocupado sale con un `SystemExit` genérico (código 1)
   en vez del código 5 que audita el aborto.
4. **El artefacto del respaldo es un sobre de sops, no un fichero age.** `sops --encrypt --age
   --output-type binary` produce un sobre JSON (`{"data": "ENC[AES256_G..."}`), no un fichero
   `age-encryption.org/v1`. La decrypted necesita sops instalado. El contrato pide **cifrado con age**.
5. **El scope de Drive es el máximo, no el mínimo.** `rclone.conf.example` declara `scope = drive`
   (acceso a TODO el Drive del usuario, incluido lo de otras personas). El mínimo que la app
   necesita es `drive.file` (solo los ficheros que la app crea o abre). Además, el ejemplo trae
   valores con **forma de credencial** (`client_id` con forma de app de Google, `client_secret` con
   prefijo `GOCSPX-`, `token` con `ya29.`): no son reales, pero un archivo del repo no debe enseñar
   credenciales ni siquiera de ejemplo.
6. **El catálogo está incompleto y su estado de despliegue es viejo.** No tiene `id`, ni SPDX, ni la
   scope de Drive anotada, ni los guards, ni la firma, ni la mención de datos personales (Ley 21.719).
   El estado de despliegue estaba verificado el 6-dic.
7. **Lo que ya está bien y no se toca:** la receta única (`deploy/compose.yaml` es **byte a byte**
   igual al compose canónico de la raíz, atado con `cmp` en el CI), los nombres de variable sin
   valores en `.env.example`, el ensayo real de respaldo que ya pasa, y `gitleaks` limpio (rc=0).

## Patrones de diseño (Refactoring Guru)

**amerita: No.** Esto no es un arreglo de causa repetido ni un problema de estructura: es la
integración de un kit que ya tiene los patrones del ecosistema (receta única en `deploy/`, contrato
de respaldo en `scripts/`, guard de destino como **fuente única** que el checker invoca por
subproceso). La solución es **reutilizar los patrones existentes** —copiar los guards ya cerrados
del kit de referencia y su helper de firma `respaldo_firma.py` byte a byte— y no introducir
nuevos. Un patrón nuevo aquí sería duplicación, que es justo lo contrario de lo que se busca.

## Tarea 1 — Guards de destino y de Coolify versionados, con un checker que llama al verificador por subproceso

**Qué:**
- Copiar **byte a byte** de la fuente cerrada (`hefesto-boletines-listmonk-supabase/scripts/`) los tres
  guards, con su sha256 fijado:
  - `scripts/tls_destino.sh` → `07a15f5c870a6d2cdb5d6283444397eea186ec53550e3b9a23c64fec3d1ab1d5`
  - `scripts/verificar_base_de_datos.sh` → `c6ce70483afdbbdc351a89871c72ef067303f6979875aaf3e50b17fb1c328be2`
  - `scripts/estado-coolify.sh` → `aef98d291c36fc8420784d1e37072d4ddb9de9c2ad3b2cebeb4caac297e97c1a`
  El sha256 se **verifica dentro del commit**: el mensaje del commit lleva los tres sha y el test
  los comprueba byte a byte contra el fichero en disco. Si un byte difiere, el test falla.
- `scripts/coolify-check.sh` propio del kit: **llama a `verificar_base_de_datos.sh` por subproceso**
  (nunca lleva su propia copia del bloque de validación) y expone el modo `--base-datos`. Como este
  kit **no tiene base de datos**, el guard se invoca y su resultado se registra, pero no se declara
  ninguna variable de base.
- El checker exige, además, que el compose **no exponga nada a internet**: cada puerto publicado
  tiene que estar ligado a loopback (`127.0.0.1` o `::1`), y se rechazan `privileged`, `cap_add`,
  `devices`, `network_mode: host`, `pid: host`, `ipc: host`, `docker.sock` y `security_opt: unconfined`.
  El `container_name` y el `ports` de loopback del compose del kit son **excepciones declaradas**:
  el checker las nombra en su salida, no las oculta.

**Tests de aceptación** (`tests/guards.bats`):
- Los tres guards están versionados y su sha256 es exactamente el fijado arriba.
- `scripts/coolify-check.sh` invoca `verificar_base_de_datos.sh` por subproceso (se comprueba el
  punto de llamada en el fichero, no una copia).
- Si el verificador falla, el checker **falla**: con un verificador de mentira que sale 1 en un
  directorio temporal, el checker devuelve un código distinto de 0.
- El checker **rechaza** un compose que publica un puerto en `0.0.0.0` (el test prueba que el
  checker no es un sello de goma) y **acepta** el compose del kit.
- El compose y los `.env.example` del kit **no declaran** variables de base de datos
  (`POSTGRES_`, `DB_HOST`, `DB_NAME`, `DB_SSLMODE`, `DATABASE_URL`): este kit no tiene base.

**Verificación:** `bats tests/guards.bats`

## Tarea 2 — Scope mínima de Drive y credenciales solo por variable de entorno

**Qué:**
- `rclone.conf.example`: `scope = drive` → `scope = drive.file`, con el motivo escrito en el
  comentario. El acceso a todo el Drive de una persona no es lo que la app necesita.
- `rclone.conf.example`: los valores de `client_id`, `client_secret` y `token` pasan a marcadores
  inequívocos (`REEMPLAZAR_CON_...`). Un fichero del repo no enseña credenciales ni siquiera de ejemplo.
- `deploy/.env.example` y `.env.example`: **solo nombres** con valores de marcador; se documenta que
  el `rclone.conf` real (con el token OAuth y las claves crypt) vive **fuera del repositorio**, en el
  gestor de secretos o en el host con permisos 0600.
- `catalogo.yaml`: se anota la scope mínima de Drive y que las credenciales de OAuth/Google llegan
  por variable de entorno o gestor.

**Tests de aceptación** (`tests/scope_y_secretos.bats`):
- `rclone.conf.example` declara `scope = drive.file` y **no** declara `scope = drive` (acceso total).
- `rclone.conf.example` no contiene ninguna forma de credencial (`GOCSPX-`, `ya29.`, `1//`,
  `apps.googleusercontent.com`).
- Los dos `.env.example` solo llevan nombres: ningún valor se parece a un secreto (ni `GOCSPX-`,
  ni `ya29.`, ni una clave `age1` de 58 caracteres, ni un `access_key` real).
- `catalogo.yaml` anota la scope mínima de Drive.

**Verificación:** `bats tests/scope_y_secretos.bats`

## Tarea 3 — Contrato de respaldo firmado: Ed25519, escritura exclusiva y código 5

**Qué:**
- `scripts/respaldo_firma.py`: helper de firma **copiado byte a byte** del kit cerrado
  (`hefesto-transferencias-gokapi-sqlite/scripts/respaldo_firma.py`): envoltura canónica (software,
  versión, base, estado, artefactos y sha256 de cada uno), firma Ed25519 con `openssl pkeyutl
  -rawin`, clave pública fijada y almacén de firma **aparte** del directorio de respaldo.
- `scripts/backup.py`:
  - el artefacto se cifra con **`age`** directamente (`age -r`), no con un sobre de sops: el fichero
    resultante es `age-encryption.org/v1` y se descifra sin sops. El receptor viene de `AGE_RECIPIENT`
    (o `SOPS_AGE_RECIPIENT`, por compatibilidad) y **sin receptor aborta con código 5**.
  - el manifiesto pasa a `sha256` como **mapa** de artefactos y lleva la envoltura canónica.
  - firma la envoltura y la deja en el almacén de firma (fuera del directorio de respaldo). Sin clave
    de firma o sin clave pública fijada, **aborta con código 5**: un respaldo sin firma no vale.
- `scripts/check_backup.py`: **verifica la firma antes de aceptar nada**. Sin firma verificada no hay
  modo degradado: sale con código 6. El SHA-256 de confianza es el de la envoltura firmada, no el del
  manifiesto de dentro.
- `scripts/restore.py`: verifica la firma **antes** de descifrar, valida el sha256 del artefacto
  firmado, escribe con `O_EXCL|O_NOFOLLOW` (no sigue symlinks, no sobrescribe) y **rechaza el
  destino ocupado con código 5**, auditando el aborto.
- `certs/README.md`: la clave pública se instala en `certs/respaldo-firma.pub` (o por
  `RESPALDO_FIRMA_CLAVE_PUBLICA`); la **privada vive fuera del repo** y aparte del almacenamiento de
  respaldo. No se versiona ninguna clave.

**Tests de aceptación** (`tests/contrato_respaldo.sh`, ensayo real con `age` de verdad):
- El artefacto del respaldo es un fichero **age** (cabecera `age-encryption.org/v1`) y **no** contiene
  la configuración en claro.
- Sin receptor, `backup.py` **aborta con código 5** y no deja nada en disco.
- Ciclo real: respaldo → comprobación → borrado del original → **restauración idéntica** (sha256).
- Un respaldo **alterado** se rechaza (código de firma y digest).
- Un respaldo **sin firma** se rechaza (no hay modo degradado).
- El **destino ocupado** se rechaza con **código 5**.
- Un **symlink** en el destino no se sigue (la escritura va con `O_NOFOLLOW`).

**Verificación:** `bash tests/contrato_respaldo.sh`

## Tarea 4 — Catálogo del portal y estado real de despliegue

**Qué:**
- `catalogo.yaml` completo con la forma del portal: `id`, `nombre`, `categoria`, `software`
  (nombre, versión, imagen, upstream, **licencia y SPDX**), `licencia_nota`, `estado`, `url`,
  `recipe`/`receta` (compose, instrucciones, variables de ejemplo), `variables` (secretos y
  configuración), `respaldo` (frecuencia, scripts, **firma**, ensayo y su resultado, qué cubre,
  advertencia), `despliegue` (plataforma, estado, url, **verificado**) y `datos_personales`
  (Ley 21.719: los ficheros que mueve son de vecinos).
- Estado de despliegue **verificado hoy, en real**: el panel de Coolify se consulta en solo lectura
  con `scripts/estado-coolify.sh` por el peer WireGuard declarado
  (`COOLIFY_URL=http://10.77.0.1:8000`, `COOLIFY_PEER_WG=10.77.0.1`, `COOLIFY_PEER_WG_DISPOSITIVO=contabo`,
  token en el fichero 0600). Resultado de la consulta: la API responde, **0 aplicaciones** en el panel
  y **el kit NO está dado de alta** (el guard sale con código 3). Eso es lo que se anota: no está
  desplegado, y por qué.
- `deploy/README.md`: el orden de instalación actualizado (instalar la clave pública de firma, el
  receptor age, el `rclone.conf` fuera del repo) y qué queda manual.

**Tests de aceptación** (`tests/catalogo.bats`):
- El catálogo tiene los campos del portal, con SPDX y con la scope mínima de Drive anotada.
- Declara la **firma Ed25519** del respaldo y el ensayo del contrato.
- **No declara despliegue** (la URL es nula y el estado es «no desplegado»): el catálogo no afirma
  lo que la consulta real no demuestra.
- Menciona los datos personales y la Ley 21.719.

**Verificación:** `bats tests/catalogo.bats`

## Verificación final

- `cmp docker-compose.yml deploy/compose.yaml` (la receta no diverge del compose canónico).
- `bats tests/guards.bats tests/scope_y_secretos.bats tests/catalogo.bats`.
- `bash tests/contrato_respaldo.sh` (ensayo real).
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` en 0.
- `gitleaks detect --source . --no-banner --redact` en 0.
- `python3 -m py_compile scripts/*.py` y `shellcheck -S warning -x` sobre los scripts.
- Todo commiteado, en local. **Nada de push, PR, merge, release ni despliegue.**

## Docker permitido

Alcance EXACTO y único: `docker compose config` sobre `deploy/compose.yaml` y `docker-compose.yml`
del propio kit, para el render y el render de prueba que usa `scripts/coolify-check.sh`. No se
tira ninguna imagen, no se crea ningún contenedor, no se abre ningún volumen, no se usa la red de
Docker y no se toca ningún contenedor ajeno. El resto del trabajo (age, sops, openssl, bats,
shellcheck, gitleaks y los escáneres) no necesita Docker.

## Fuera de alcance

- Desplegar el kit en Coolify o en el VPS de Contabo, y dar de alta la aplicación. El estado se
  **verifica y se reporta**, no se despliega.
- Rotar las claves crypt del commit 88713033 si_resultado eran reales: es una decisión del titular
  del vault, no de este plan. Queda anotado en el catálogo.
- Fijar la imagen de `rclone/rclone:latest` por versión o digest: requiere elegir la versión de
  rclone que se despliega y ese dato no está decided en este kit.
- Tocar `src/s3Client.ts` (el cliente que consume el gateway) y `scripts/init-buckets.sh`,
  `scripts/pack-monthly-logs.sh`, `scripts/configurar-y-desplegar-contabo.sh`: no hay tarea que los
  cambie y no son el contrato de este plan.
- Cambiar el `container_name` o el `ports` de loopback del compose canónico: el compose de la raíz
  es la fuente y el checker declara esas excepciones en su salida.
- Reescribir el historial del repo para tapar los hallazgos históricos de gitleaks: no se reescribe
  historial; el `.gitleaksignore` los documenta.
- Migrar el kit a la plantilla `dev64-herramientas/kit-plantilla.md`: es una ola posterior del plan
  general de traspaso.

## Por qué se sella con ARQ_CRITICA_PLAN=0

La cadena de críticos no tiene ninguna casa con cuota disponible en esta corrida y la tarea prohíbe
usar Claude, Copilot y agy. El plan se sella explícitamente con `ARQ_CRITICA_PLAN=0` y este párrafo
deja escrito el porqué, como manda el protocolo. La revisión final sí corre, con
`ARQUITECTO_CADENA=minimax`, y por tocar `deploy/`, `.env.example` y `scripts/` su aprobación queda
**provisional** (salida 5): la confirma otra casa.

PLAN_LISTO
