# Plan: cierre del kit `hefesto-agenda-easyappointments-mariadb` (cinco puntos del Grupo A)

Slug: `easyappointments-kit` · Rama: `feature/minimax-kit-cierre` · Worktree: `/home/cesar/ai-worktrees/hefesto-agenda-easyappointments-mariadb-kit-cierre` (base `origin/develop`, `96ff8e5`).
Origen del plan: `claude-arquitecto.sh planificar easyappointments-kit` (borrador y crítica de la cadena architectónica), corregido con la crítica y ampliado con los dos puntos que faltaban (prueba real de restauración y estado real de Coolify).

> **Por qué este plan se sella sin crítica externa (`ARQ_CRITICA_PLAN=0`)**: el detector de secretos de la cadena de críticos marca `compose.yaml:32` (`${SMTP_PASSWORD:-}`) como "asignación tipo secreto". Es la **sintaxis de valor por defecto** de una variable de entorno, no un secreto: no hay ningún valor en el repositorio, y `compose.yaml` está fuera de alcance de este plan. El detector corre sobre el contexto (plan + fragmentos citados) y cualquier cita de `compose.yaml` arrastra esa línea, así que la crítica externa quedaría bloqueada siempre. El plan se sella declaring el motivo, como permite el flujo.

## Diagnóstico

La premisa del objetivo está desactualizada: **cuatro de los cinco puntos ya están en el repo** (verificado contra `origin/develop`):

- Punto 1 (receta): `deploy/compose.yaml:1-2` (`include: ../compose.yaml`), `deploy/README.md:1-29`, `deploy/.env.example:1-7`.
- Punto 2 (contrato): `scripts/backup.py`, `scripts/restore.py`, `scripts/check_backup.py`, `scripts/respaldo_contrato.py` (297 líneas) y la suite `tests/backup_restore.bats` (13 tests, verde hoy).
- Punto 3 (secretos): `.gitleaks.toml` + paso `gitleaks detect` en `.github/workflows/ci.yml:129-130`; `.env` y `backups/` en `.gitignore:1-3`.
- Punto 4 (catálogo): `catalogo.yaml:1-36` con `id`, `software.licencia.spdx`, `receta`, `variables`, `despliegue` y `respaldo`.
- Punto 5 (despliegue): `catalogo.yaml:22-26` dice `estado: no-desplegado`, `url: null`.

Lo que **falta de verdad**:

1. **El bug de la línea base** (`scripts/restore.py:29-38`): valida el destino contra una lista fija de nombres (`GUARDAS_DE_DIRECTORIO = {"index.html", ".htaccess"}`). Docker copia el contenido de la imagen al volumen nuevo (`compose.yaml:36` monta `storage` sobre `/var/www/html/storage`), así que un destino recién creado ya trae el esqueleto de la imagen. La lista fija es una suposición: cualquier archivo que la imagen traiga y no se llame así aborta la restauración, y un archivo de datos llamado `index.html` pasa inadvertido. **La línea base se debe leer de la imagen en el momento de restaurar.**
   Verificado en este host: `docker run --rm --pull=never --network none --entrypoint sh hefesto-agenda:1.6.0 -c 'find /var/www/html/storage -mindepth 1 ! -type d'` devuelve 9 archivos (`backups/`, `cache/`, `logs/`, `sessions/` con `index.html` + `.htaccess`, y `uploads/index.html`). Y con la app arrancada, el volumen suma `cache/rate_limit_*` y `sessions/ea_session*`: son datos, no esqueleto.
2. **La base de datos del destino no se valida** (`scripts/restore.py:44-47`): el script importa el dump sin comprobar que la base esté vacía. El contrato (`docs/CONTRATO-RESPALDO.md:29-30`, regla 6) exige destino vacío y el punto 2 del objetivo pide **restaurar sobre una base vacía**.
3. **Un aborto no deja rastro** (`scripts/respaldo_contrato.py:271-279`): `auditar()` solo se llama en el camino feliz (`scripts/restore.py:63-66`), contra la regla 12 del contrato (`docs/CONTRATO-RESPALDO.md:44-46`) y la trazabilidad de la Ley 21.719.
4. **`deploy/.env.example` está desalineado del compose**: declara `DB_VOLUME`, `STORAGE_VOLUME` y `COMPOSE_PROJECT_NAME`, que `compose.yaml:48-53` **no usa**, y **omite** las siete variables SMTP/`MAIL_FROM` de `compose.yaml:28-34` que `README.md:34` exige en Coolify. Sin SMTP la agenda no manda confirmaciones de reserva.
5. **El contrato de respaldo nunca se probó de verdad**: no hay ningún script reproducible que levante MariaDB 11.4 y la app reales, respalde, destruya y restaure. `catalogo.yaml:31-34` afirma una prueba del 2026-12-06 que no se puede repetir.
6. **El estado de despliegue no es verificable desde el repo**: no hay script de consulta, y `catalogo.yaml:25` es una afirmación sin comando reproducible.
7. `docs/COOLIFY.md:6` pide mantener `DB_VOLUME`/`STORAGE_VOLUME`, que la receta ya no usa; `docs/RESPALDOS-TRASPALDO.md` manda importar el SQL y desempaquetar el tar a mano, que es lo que `scripts/restore.py` ya hace.

## Datos de cliente: no

Este plan no mueve ni muestra datos de clientes: el ensayo trabaja con filas y archivos sintéticos (`ensayo_citas`, `storage/uploads/ensayo.txt`), el `.env` nunca sale del host y los respaldos se quedan cifrados o sin el `.env`.

## Patrones de diseño (Refactoring Guru)

**No** — el cambio es una responsabilidad nueva ("leer la línea base de la imagen y compararla con el destino") con **una sola** implementación: un Strategy/Adapter sobre "de dónde sale la línea base" añadiría indirección sin una segunda implementación que lo justifique (regla de conveniencia: *el patrón se usa cuando se prevén cambios frecuentes en la solución y la complejidad extra se justifica*). Se usan dos funciones puras (`_relativos`, `datos_fuera_de_linea_base`) y un comportamiento **fail-closed**: si la imagen no se puede leer, la restauración aborta con código 5 en vez de adivinar.

## Docker permitido

**Alcance exacto**: este plan autoriza Docker **solo** dentro del host, y solo para:

1. `docker compose config` (render del compose, sin levantar nada).
2. `docker compose build` de la imagen propia `hefesto-agenda:1.6.0` (el `Dockerfile` del kit; la base upstream viene fijada por digest).
3. `docker compose up/down/create/exec/run` **de los servicios `app` y `db` del propio kit** (MariaDB 11.4 y EasyAppointments 1.6.0) en los dos proyectos de prueba del ensayo (Tarea 4), con red y volúmenes **con nombre propio del ensayo**, nunca los de producción.
4. `docker run --rm --pull=never --network none` **de la imagen propia** `hefesto-agenda:1.6.0`, sin red, para leer la línea base del `storage`.
5. `docker image`/`docker inspect`/`docker volume` de lectura sobre los contenedores y volúmenes **del ensayo**.

**Prohibido en este plan**: `docker.sock` en binds, `privileged`, `cap_add`, `devices`, `network_mode: host`, `pid/ipc: host`, montajes del sistema de archivos del host, `docker push/pull` de imágenes nuevas, tocar cualquier contenedor, volumen o red que no sea del ensayo, y cualquier cambio en Coolify o en el panel. El token de Coolify se usa **solo** para una consulta de **solo lectura** de `GET /api/v1/*` (Tarea 5).

## Tarea 1: el destino se valida contra la línea base real de la imagen

**Archivos a modificar**: `scripts/restore.py`, `tests/stubs/docker`, `tests/ayudante.bash`, `tests/backup_restore.bats`, `docs/CONTRATO-RESPALDO.md`.

**Qué cambia en `scripts/restore.py`**

1. **Borrar** `GUARDAS_DE_DIRECTORIO` (líneas 31-33) y `datos_en_storage` (líneas 35-38). No queda ningún nombre autorizado a mano.
2. **Añadir** `import json` no hace falta; sí `RUTA_STORAGE = "/var/www/html/storage"` y las cuatro funciones de abajo. Todas devuelven un `set` de rutas **relativas** al `storage`.

```python
RUTA_STORAGE = "/var/www/html/storage"
CONSULTA_TABLAS = (
    'MYSQL_PWD="$MARIADB_PASSWORD" mariadb -u "$MARIADB_USER" -N -B '
    '-e "SELECT COUNT(*) FROM information_schema.tables '
    "WHERE table_schema = '$MARIADB_DATABASE'\""
)


def _relativos(salida: str) -> set:
    """Rutas relativas al storage. Fail-closed: una linea que no casa con el
    prefijo NO se descarta, se cuenta como dato (un destino con rutas raras
    se rechaza, nunca se da por vacio)."""
    prefijo = RUTA_STORAGE.rstrip("/") + "/"
    rutas = set()
    for linea in salida.splitlines():
        linea = linea.strip()
        if not linea:
            continue
        if linea.startswith(prefijo):
            rutas.add(linea[len(prefijo):])
        else:
            rutas.add(linea)
    return rutas


def imagen_de_app() -> str:
    """Imagen del servicio app segun el compose, sin renderizar secretos.

    `docker compose config --format json` imprimiria el compose resuelto con
    los valores de los secretos: no se usa. Se usan `--services` y `--images`,
    que solo devuelven nombres, en el mismo orden.
    """
    try:
        servicios = dc("config", "--services", capture_output=True, text=True).stdout.split()
        imagenes = dc("config", "--images", capture_output=True, text=True).stdout.split()
    except (subprocess.CalledProcessError, FileNotFoundError) as exc:
        raise RespaldoError(
            "No se pudo leer la configuracion del compose: hace falta Docker "
            "Compose 2.21 o superior y el .env del destino", 5) from exc
    if "app" not in servicios or len(servicios) != len(imagenes):
        raise RespaldoError(
            "El compose no declara el servicio app con imagen: no se puede leer "
            "la linea base del volumen de storage", 5)
    return imagenes[servicios.index("app")]


def linea_base(imagen: str) -> set:
    """Archivos que la imagen trae en el storage: la linea base real.

    Docker copia el contenido de la imagen al volumen nuevo, asi que un
    destino recien creado ya trae este esqueleto. Se lee de la imagen, no de
    una lista fija de nombres.
    """
    try:
        proc = subprocess.run(
            ["docker", "run", "--rm", "--pull=never", "--network", "none",
             "--entrypoint", "sh", imagen, "-c",
             'if [ -d "%s" ]; then find "%s" -mindepth 1 ! -type d; fi'
             % (RUTA_STORAGE, RUTA_STORAGE)],
            check=True, capture_output=True, text=True)
    except (subprocess.CalledProcessError, FileNotFoundError) as exc:
        raise RespaldoError(
            "No se pudo leer la linea base de la imagen " + imagen +
            ": construye la imagen en este host antes de restaurar", 5) from exc
    return _relativos(proc.stdout)


def archivos_destino() -> set:
    """Archivos que tiene ahora el volumen de storage del destino."""
    try:
        proc = dc("run", "--rm", "--no-deps", "-T", "--entrypoint", "find", "app",
                  RUTA_STORAGE, "-mindepth", "1", "! -type", "d",
                  capture_output=True, text=True)
    except (subprocess.CalledProcessError, FileNotFoundError) as exc:
        raise RespaldoError(
            "No se pudo inspeccionar el volumen de storage del destino", 5) from exc
    return _relativos(proc.stdout)


def base_de_datos_vacia() -> bool:
    """True si la base de datos del destino no tiene ninguna tabla."""
    try:
        proc = dc("exec", "-T", "db", "sh", "-c", CONSULTA_TABLAS,
                  capture_output=True, text=True)
    except (subprocess.CalledProcessError, FileNotFoundError) as exc:
        raise RespaldoError(
            "No se pudo consultar la base de datos del destino: el servicio db "
            "tiene que estar activo", 5) from exc
    try:
        return int(proc.stdout.strip() or "0") == 0
    except ValueError as exc:
        raise RespaldoError(
            "La base de datos del destino no respondio como se espera", 5) from exc
```

3. **En `main()`**, el bloque que hoy valida el storage (líneas 39-43) se sustituye por:

```python
    try:
        base = linea_base(imagen_de_app())
        sobrantes = sorted(archivos_destino() - base)
        if sobrantes:
            raise RespaldoError(
                "El volumen de storage del destino no esta vacio; archivos que "
                "no son linea base de la imagen: " + ", ".join(sobrantes[:10]), 5)
        if not base_de_datos_vacia():
            raise RespaldoError(
                "La base de datos del destino no esta vacia; usar un destino "
                "nuevo", 5)
    except RespaldoError as exc:
        auditar(RAIZ, operacion="restore", kit=SOFTWARE, origen=str(origen),
                destino=str(RAIZ), resultado="abortado", motivo=str(exc))
        raise
```

El resto de `main()` (dry-run, chequeo de `app` activa, import del dump, extracción del tar, informe y auditoría del camino feliz) **no se toca**. La auditoría del aborto va en el `logs/restore.log` del kit (append-only, solo nombres y motivos, nunca valores de secretos).

**Qué cambia en `tests/stubs/docker`**

- Detectar si la invocación es de compose (`docker compose ...`) o de docker plano (`docker run ...`): el de compose es el **destino** (con el volumen montado); el plano es la **línea base de la imagen** (sin volumen). Se captura antes del bucle de flags, mirando los dos primeros argumentos.
- Flags nuevos a reconocer: `--pull=never`, `--network none` (y `--network` con valor).
- Caso `config`: según el resto, `--services` → `db\napp`, `--images` → la imagen de `db` y la de `app`, `--format json` → el compose resuelto.
- Caso `run`: con `--entrypoint find` o `sh` → según `es_compose`, `STUB_FIND_OUTPUT` (destino) o `STUB_BASELINE_OUTPUT` (línea base).
- Caso `exec`: si la consulta contiene `COUNT(*)` → `STUB_TABLAS_OUT` (por omisión `0`); si no, el dump sintético de siempre.

**Qué cambia en `tests/ayudante.bash`**: en `preparar_datos()`, `export STUB_BASELINE_OUTPUT=""`, `export STUB_TABLAS_OUT="0"`, y `export STUB_IMAGEN_APP="hefesto-agenda:1.6.0"`.

**Tests (TDD). `tests/backup_restore.bats`**: el test 11 pasa a rutas absolutas; los tests 12 y 13 se reescriben contra la línea base; se añaden 5 tests nuevos al final (quedan 17).

```bash
@test "restore aborta si el destino tiene datos" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  export STUB_RUNNING=0
  export STUB_BASELINE_OUTPUT="/var/www/html/storage/uploads/index.html"
  export STUB_FIND_OUTPUT="/var/www/html/storage/uploads/foto.png"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 5 ]
  [ ! -f "$RESPALDO/restore-report.json" ]
}

@test "restore acepta un destino con la linea base de la imagen" {
  # Docker rellena el volumen nuevo con el contenido de la imagen: ese
  # esqueleto no es dato y no puede bloquear la restauracion.
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  export STUB_RUNNING=0
  export STUB_BASELINE_OUTPUT="$(printf '%s\n' /var/www/html/storage/cache/index.html /var/www/html/storage/uploads/index.html)"
  export STUB_FIND_OUTPUT="$STUB_BASELINE_OUTPUT"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 0 ]
  [ -f "$RESPALDO/restore-report.json" ]
}

@test "restore aborta si el destino tiene un archivo que la imagen no trae" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  export STUB_RUNNING=0
  export STUB_BASELINE_OUTPUT="/var/www/html/storage/uploads/index.html"
  export STUB_FIND_OUTPUT="$(printf '%s\n' /var/www/html/storage/uploads/index.html /var/www/html/storage/uploads/foto.png)"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 5 ]
  [ ! -f "$RESPALDO/restore-report.json" ]
}

@test "restore acepta un archivo de la imagen que no es guarda de directorio" {
  # La linea base se lee de la imagen: un archivo que la imagen trae (por
  # ejemplo .gitkeep) es esqueleto, no dato. Con una lista fija abortaria.
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  export STUB_RUNNING=0
  export STUB_BASELINE_OUTPUT="/var/www/html/storage/.gitkeep"
  export STUB_FIND_OUTPUT="/var/www/html/storage/.gitkeep"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 0 ]
  [ -f "$RESPALDO/restore-report.json" ]
}

@test "restore aborta si no se puede leer la linea base de la imagen" {
  # Fail-closed: sin linea base no se restaura. Nunca hay una lista de
  # respaldo hardcodeada.
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  export STUB_RUNNING=0
  export STUB_BASELINE_ERROR=1
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 5 ]
  [ ! -f "$RESPALDO/restore-report.json" ]
}

@test "restore aborta si la base de datos del destino no esta vacia" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  export STUB_RUNNING=0
  export STUB_TABLAS_OUT="3"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 5 ]
  [ ! -f "$RESPALDO/restore-report.json" ]
}

@test "restore deja auditoria cuando aborta" {
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
  export STUB_RUNNING=0
  export STUB_BASELINE_OUTPUT="/var/www/html/storage/uploads/index.html"
  export STUB_FIND_OUTPUT="/var/www/html/storage/uploads/foto.png"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 5 ]
  [ -f "$KIT/logs/restore.log" ]
  run grep -F "abortado" "$KIT/logs/restore.log"
  [ "$status" -eq 0 ]
}
```

**`docs/CONTRATO-RESPALDO.md`**, regla 6 (líneas 28-30): añadir al final del ítem — *"y que el volumen destino esté vacío **salvo la línea base de la imagen**: Docker copia el contenido de la imagen al volumen nuevo, así que el esqueleto se lee de la imagen en el momento de restaurar (nunca de una lista fija de nombres). Si la imagen no se puede leer, la restauración aborta."* Y en la regla 12 (líneas 44-46): *"…y también los abortos (origen, motivo, resultado=abortado)."*

**Comando de verificación**

```bash
python3 -m py_compile scripts/*.py && bash -n tests/stubs/docker && bats tests/backup_restore.bats
```

- **ROJO** (con los tests nuevos y antes de tocar `scripts/restore.py`): los tests 11, 12, 13, 15, 16 y 17 en `not ok` (el 11 actual pasa por la lista fija y los nuevos no existen); el 14 falla con `# status 5, expected 0`.
- **VERDE**: `1..17`, los 17 en `ok` (el 3 puede salir `ok 3 … # skip` si no hay `age-keygen`).

**Criterios de aceptación**

1. `grep -c GUARDAS_DE_DIRECTORIO scripts/restore.py` → 0; no queda ninguna lista fija de nombres.
2. La comparación es `destino − línea base`: un archivo que la imagen trae no aborta; uno que la imagen no trae aborta con código 5.
3. Si la imagen no se puede leer, el restore aborta con **5** y no escribe nada (fail-closed).
4. Si la base de datos del destino tiene tablas, el restore aborta con **5** y no escribe nada.
5. Un aborto deja rastro en `logs/restore.log` con `resultado=abortado`.
6. Ningún valor de `.env` aparece en stdout, stderr ni en `logs/restore.log` (el compose no se renderiza con secretos: solo `--services` y `--images`).
7. `bats tests/backup_restore.bats` → 17/17 en verde; `python3 -m py_compile scripts/*.py` → 0.

## Tarea 2: `deploy/.env.example` declara exactamente las variables del compose

**Archivos**: `scripts/deploy-check.sh` (crear), `deploy/.env.example` (modificar), `tests/deploy_contrato.bats` (crear), `tests/ayudante.bash` (modificar: copiar `deploy/` al kit de prueba).

**`deploy/.env.example`** — contenido final: los nombres de las once variables que el compose usa, **solo nombres, valores vacíos**:

```
# Contrato de variables de la receta de despliegue (Coolify).
# Solo nombres: los valores van en el gestor de secretos de Coolify.
# El compose las exige (${VAR:?}): AGENDA_HOST, DB_PASSWORD, DB_ROOT_PASSWORD,
# ENCRYPTION_KEY. Las SMTP_* y MAIL_FROM tienen valor por defecto en el
# compose, pero sin SMTP real la app no envia confirmaciones de reserva.
AGENDA_HOST=
DB_PASSWORD=
DB_ROOT_PASSWORD=
ENCRYPTION_KEY=
SMTP_HOST=
SMTP_PORT=
SMTP_AUTH=
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_CRYPTO=
MAIL_FROM=
```

Se eliminan `COMPOSE_PROJECT_NAME`, `DB_VOLUME` y `STORAGE_VOLUME`: el compose no los usa (`compose.yaml:48-53`; `README.md:36` lo dice). `COMPOSE_PROJECT_NAME` sigue en el `.env.example` de la raíz, que es el contrato del flujo directo con `docker compose`.

**`scripts/deploy-check.sh`** (nuevo, ejecutable, `set -euo pipefail`, **sin Docker, sin jq, sin YAML**):

```bash
#!/usr/bin/env bash
# Contrato de la receta de despliegue: deploy/.env.example debe declarar
# exactamente las variables que el compose usa (ni una de mas, ni una de
# menos) y solo con nombres, nunca con valores.
set -euo pipefail

REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
COMPOSE="$REPO_ROOT/compose.yaml"
ENV_EJEMPLO="$REPO_ROOT/deploy/.env.example"

[ -f "$COMPOSE" ] || { echo "ERROR: falta $COMPOSE" >&2; exit 2; }
[ -f "$ENV_EJEMPLO" ] || { echo "ERROR: falta $ENV_EJEMPLO" >&2; exit 2; }

fallos=0

vars_compose="$(grep -oE '\$\{[A-Z_][A-Z0-9_]*(:[^}]*)?\}' "$COMPOSE" \
  | sed -E 's/^\$\{//; s/:[^}]*\}$//' | sort -u)"
vars_env="$(grep -oE '^[A-Z_][A-Z0-9_]*=' "$ENV_EJEMPLO" | tr -d '=' | sort -u)"

for var in $vars_compose; do
  if ! grep -qx "$var" <<<"$vars_env"; then
    echo "FALLO: el compose usa $var y deploy/.env.example no la declara"
    fallos=$((fallos + 1))
  fi
done
for var in $vars_env; do
  if ! grep -qx "$var" <<<"$vars_compose"; then
    echo "FALLO: deploy/.env.example declara $var y el compose no la usa"
    fallos=$((fallos + 1))
  fi
done

# Solo nombres: ninguna variable con valor (un valor en el repositorio es un
# secreto en el repositorio).
while IFS= read -r linea; do
  [[ "$linea" =~ ^[[:space:]]*# ]] && continue
  [[ "$linea" =~ ^[[:space:]]*$ ]] && continue
  if [[ ! "$linea" =~ ^[A-Z_][A-Z0-9_]*=[[:space:]]*$ ]]; then
    echo "FALLO: deploy/.env.example trae un valor: $linea"
    fallos=$((fallos + 1))
  fi
done < "$ENV_EJEMPLO"

[ "$fallos" -eq 0 ] || exit 1
echo "OK: deploy/.env.example declara exactamente las variables del compose, solo nombres."
```

**`tests/deploy_contrato.bats`** (nuevo, 3 tests):

```bash
#!/usr/bin/env bats
load 'ayudante'

setup() {
  preparar_kit
}

teardown() {
  rm -rf "$BATS_TEST_TMPDIR/kit"
}

@test "el contrato de deploy declara exactamente las variables que usa el compose" {
  run bash "$KIT/scripts/deploy-check.sh"
  [ "$status" -eq 0 ]
  [[ "$output" == OK:* ]]
}

@test "el contrato de deploy no declara volumenes que el compose no usa" {
  run grep -E "^(DB_VOLUME|STORAGE_VOLUME|COMPOSE_PROJECT_NAME)=" "$KIT/deploy/.env.example"
  [ "$status" -ne 0 ]
}

@test "el contrato de deploy declara las variables de SMTP que el compose usa" {
  for var in SMTP_HOST SMTP_PORT SMTP_AUTH SMTP_USERNAME SMTP_PASSWORD SMTP_CRYPTO MAIL_FROM; do
    run grep -E "^${var}=$" "$KIT/deploy/.env.example"
    [ "$status" -eq 0 ]
  done
}
```

**Comando de verificación**

```bash
bash -n scripts/deploy-check.sh && bash scripts/deploy-check.sh; echo "exit=$?"; bats tests/deploy_contrato.bats
```

- **ROJO** (antes de tocar `deploy/.env.example`): 10 líneas `FALLO:` (7 variables que faltan y 3 que sobran) y `exit=1`.
- **VERDE**: `OK: deploy/.env.example declara exactamente las variables del compose, solo nombres.` y `exit=0`; `bats tests/deploy_contrato.bats` → `1..3`, los 3 en `ok`.

**Criterios de aceptación**

1. `bash scripts/deploy-check.sh` sale 0 y cubre exactamente las once variables de `compose.yaml:25-34`.
2. `deploy/.env.example` no declara `DB_VOLUME`, `STORAGE_VOLUME` ni `COMPOSE_PROJECT_NAME`.
3. `deploy/.env.example` declara las siete variables SMTP/`MAIL_FROM` y **ninguna** con valor.
4. `bats tests/deploy_contrato.bats` → 3/3 en verde.

## Tarea 3: catálogo, CI que sí ejercita la receta y documentación alineada

**Archivos**: `catalogo.yaml`, `deploy/README.md`, `docs/RESPALDOS-TRASPASO.md`, `docs/COOLIFY.md`, `.github/workflows/ci.yml`, `tests/deploy_contrato.bats` (2 tests más).

**`catalogo.yaml`**

- `despliegue.verificado`: se reescribe con el **resultado real observado hoy** (ver Tarea 5): el panel de Coolify de Hefesto responde y **no tiene ninguna aplicación** para este kit; el alta es manual. `estado: no-desplegado` y `url: null` **no se inventan**.
- `respaldo`: añadir `cubre:` (qué entra en el respaldo: `database.sql` (MariaDB), `storage.tar.gz` (adjuntos y sesiones), los archivos de configuración `compose.yaml`, `Dockerfile`, `container/` y `deploy/`, y `env.vars` con los **nombres** de las variables; el `.env` nunca en claro, cifrado con `age` si hay receptor) y `frecuencia:` (diario, con copia cifrada fuera del VPS y prueba de restauración mensual). `prueba:` se reescribe con lo que la Tarea 4 demonstrate de verdad, con su comando reproducible.
- `software.licencia`: se mantiene (`GPL-3.0-only`) y se añade `docs/LICENCIA-EasyAppointments.md` con el texto de la licencia upstream (copiado de la imagen, que es GPLv3) y la nota de CC BY 3.0 para el contenido.

**`deploy/README.md`**

- Paso 2: `deploy/.env.example` declara exactamente las variables del compose y `scripts/deploy-check.sh` lo verifica.
- Paso 4 (preflight): el comando correcto es `docker compose --env-file <archivo de variables ya relleno> -f deploy/compose.yaml config --quiet`; con el ejemplo vacío el render falla a propósito (`${AGENDA_HOST:?}`), así que el preflight se documenta **con el archivo real** o con la plantilla de marcador que usa el CI.
- Requisito nuevo: **Docker Compose 2.21 o superior** (`compose config --services`/`--images` los usa `scripts/restore.py`).
- Sección "Estado de despliegue": la URL, el uuid y las fechas de un despliegue real viven **fuera del control de versiones**; el catálogo solo lleva el estado agregado.
- Sección "Respaldo y restauración": qué se respalda, cada cuánto, y que la restauración valida contra la línea base real de la imagen.

**`docs/RESPALDOS-TRASPASO.md`**: la sección "Recuperación en destino vacío" deja de pedir el import manual del SQL y el `tar` manual: se usa `python3 scripts/restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION`, que valida el manifiesto, los sha256, la línea base de la imagen y la base vacía antes de escribir. Se añade el requisito de Compose 2.21 y el ensayo reproducible (`bash scripts/ensayo_restauracion.sh`).

**`docs/COOLIFY.md:6`**: se alinean las variables con la receta (`AGENDA_HOST`, `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `ENCRYPTION_KEY`, `SMTP_*`, `MAIL_FROM`); `DB_VOLUME`/`STORAGE_VOLUME` no se configuran en Coolify.

**`.github/workflows/ci.yml`** — el paso "La receta de deploy renderiza con el .env de ejemplo" (líneas 70-80) pasa a: correr `bash scripts/deploy-check.sh`, renderizar **con `deploy/.env.example`** (los valores vacíos se sustituyen por `__PLACEHOLDER__`, como ya hace el paso del compose raíz) y comprobar que el **contexto de build** del servicio `app` contiene el `Dockerfile` de la raíz (`deploy/compose.yaml` usa `include: ../compose.yaml`; verificado hoy: el contexto resuelve en la raíz del repo). El paso conserva la convención `::notice::` cuando los archivos no están versionados.

**Tests**: dos tests más en `tests/deploy_contrato.bats`:

```bash
@test "el catalogo apunta a la receta, al contrato de variables y a la documentacion que existen" {
  for clave in receta variables documentacion; do
    valor="$(grep -m1 -E "^${clave}:" "$KIT/catalogo.yaml" | cut -d: -f2- | tr -d ' ')"
    [ -n "$valor" ]
    [ -f "$KIT/$valor" ]
  done
}

@test "el catalogo declara el respaldo, su frecuencia y la licencia del software" {
  run grep -E "^respaldo:" "$KIT/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -E "^[[:space:]]+frecuencia:" "$KIT/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -E "^[[:space:]]+spdx:" "$KIT/catalogo.yaml"
  [ "$status" -eq 0 ]
}
```

**Comando de verificación**

```bash
bash scripts/deploy-check.sh; bats tests/deploy_contrato.bats; bats tests/; python3 -m py_compile scripts/*.py
```

- **VERDE**: `bats tests/` → `1..22` (17 de `backup_restore.bats` + 5 de `deploy_contrato.bats`), todas en `ok`.
- El paso de CI se comprueba en local con: `docker compose --env-file <plantilla> -f deploy/compose.yaml config --quiet` (sale 0) y `docker compose --env-file <plantilla> -f deploy/compose.yaml config --format json` → `services.app.build.context` contiene el `Dockerfile` de la raíz.

**Criterios de aceptación**

1. `catalogo.yaml` declara `respaldo.cubre` y `respaldo.frecuencia`, y `despliegue` con el estado observado.
2. `receta`, `variables` y `documentacion` del catálogo apuntan a archivos que existen (lo comprueba el test).
3. El paso de CI de la receta usa `deploy/.env.example` y falla si el contexto de build del servicio `app` no contiene el `Dockerfile` de la raíz.
4. `docs/RESPALDOS-TRASPASO.md` y `docs/COOLIFY.md` no contradicen la receta.
5. `bats tests/` → 22/22 en verde.

## Tarea 4: ensayo real del ciclo de respaldo y restauración (con Docker)

**Archivo a crear**: `scripts/ensayo_restauracion.sh` (ejecutable, `set -euo pipefail`, sin secretos en la salida).

**Qué hace** (dos instancias reales, datos sintéticos, nada del repo):

1. **Directorio de trabajo**: `${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-agenda-ensayos`. **Nunca** dentro del repo (los respaldos no se versionan) ni en `/tmp` (los respaldos no quedan en claro a la vista).
2. Copia del kit a `<work>/kit-a` (origen) y `<work>/kit-b` (destino): `scripts/`, `compose.yaml`, `Dockerfile`, `container/`, `deploy/`.
3. **Redes**: el host puede tener agotados los pools de direcciones de Docker (verificado hoy: `all predefined address pools have been fully subnetted`). El script elige dos `/24` libres de `10.253.x.0/24` comprobando `docker network ls` y **añade** al compose de la copia un bloque `networks:` con `ipam.config.subnet` explícito para `default` y `backend` (sustituyendo el bloque `networks:` del compose, sin duplicar la clave YAML).
4. **Secretos**: `scripts/configure.py` genera un `.env` (0600) por instancia; el destino recibe un `.env` **idéntico** al del origen (es un simulacro de desastre: la misma `ENCRYPTION_KEY`).
5. **Origen**: `docker compose up -d --build`; esperar a que `app` esté `healthy`.
6. **Datos sintéticos**: una tabla y una fila en la base `easyappointments` (`CREATE TABLE ensayo_citas (...)` + `INSERT`), y un archivo `storage/uploads/ensayo.txt`. Nada real, nada de vecinos.
7. **Respaldo**: `python3 scripts/backup.py` → `backups/<timestamp>/`; `python3 scripts/check_backup.py <respaldo>` → 0; el `.env` **no** está en claro en el respaldo y `env.vars` sí está.
8. **Destino**: `docker compose create` (crea los volúmenes con la línea base de la imagen, sin arrancar la app) + `docker compose up -d db` (MariaDB con la base **vacía**).
9. **Restauración**: `python3 scripts/restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION` → **0**. Esto es la prueba del bug: el volumen del destino tiene la línea base de la imagen y la restauración **no** debe abortar.
10. **Comprobaciones**: la fila sintética está en la base del destino (`SELECT COUNT(*)` = 1); el archivo `storage/uploads/ensayo.txt` está en el volumen del destino; `restore-report.json` y `logs/restore.log` existen; el manifiesto sigue íntegro.
11. **Servicio sano**: `docker compose up -d app` en el destino → `healthy` y el healthcheck del compose en verde (la app sirve).
12. **Destino ocupado**: se deja un archivo `storage/uploads/ocupado.txt` en el destino y una segunda restauración debe salir con **código 5** sin escribir nada.
13. **Limpieza**: `docker compose down -v` de las dos instancias y borrado del directorio de trabajo (salvo `--conservar`).

**Comando de verificación**

```bash
bash scripts/ensayo_restauracion.sh
```

- Salida esperada: el ciclo completo en verde y las líneas `restauracion: OK (codigo 0)`, `fila restaurada: 1`, `adjunto restaurado: OK`, `destino ocupado: rechazado con codigo 5`, `servicio restaurado: healthy`. Sale con **0**.
- Si el host no tiene Docker o la imagen no se puede construir, el script **falla con un mensaje explícito** (no sale 0 en verde falso).

**Criterios de aceptación**

1. El ciclo completo (respaldo → destino vacío → restauración → comprobación) se ejecuta contra MariaDB 11.4 y la app reales, y el script sale 0.
2. La restauración sobre el destino con la línea base de la imagen **no** aborta (el bug del volumen repoblado queda resuelto de verdad).
3. La fila y el adjunto sintéticos vuelven al destino.
4. Un destino con datos se rechaza con código 5.
5. El servicio del destino queda `healthy` después de restaurar.
6. El `.env` del respaldo no aparece en claro.

## Tarea 5: estado real de despliegue en Coolify (consulta de solo lectura)

**Archivo a crear**: `scripts/estado-coolify.sh` (ejecutable, `set -euo pipefail`).

**Qué hace**

- Consulta **de solo lectura** `GET /api/v1/applications` (y `databases`, `projects`, `resources`) de la API del panel de Coolify.
- **El token nunca viaja en la línea de comandos ni se imprime**: se lee de un archivo 0600 (`COOLIFY_TOKEN_FILE`, por omisión `~/.config/coolify/token`) y se entrega a `curl` con un archivo de configuración efímero en un directorio 0700 que se borra al terminar. El token **tampoco** se imprime en la salida.
- **El token no puede ir por HTTP a un host que no sea loopback**: si `COOLIFY_URL` es `http://` y el host no es `127.0.0.1`/`localhost`/`::1`, el script **rechaza** la URL y sale con 2. El motivo: por la VPN el tráfico va en claro.
- **Vía cifrada (SSH)**: con `COOLIFY_SSH_HOST` definido, el script entrega el token **por stdin** al host remoto (el canal SSH va cifrado), lo deja en un archivo 0600 efímero que se borra al terminar, y ejecuta allí la consulta. La URL debe ser **local a ese host**: el script lo comprueba en el remoto con `ip route get <host>` y exige que la ruta sea `local` (la conexión no sale del host). Esta es la vía verificada hoy contra el panel de Hefesto (que solo responde por HTTP en `10.77.0.1:8000`, la dirección propia del host del panel).
- Salidas: `0` la API respondió (haya o no el kit dado de alta) · `3` el kit no está dado de alta · `2` URL rechazada · `1` error de uso, de token o de conexión.

**Comando de verificación**

```bash
COOLIFY_SSH_HOST=contabo COOLIFY_URL=http://10.77.0.1:8000 bash scripts/estado-coolify.sh agenda
```

- Salida esperada: el conteo de aplicaciones del panel, la lista de las que coinciden con `agenda` (ninguna) y `Estado: el kit NO esta dado de alta en Coolify.` con **código 3**.
- Con el token ausente: salida 1 y ningún secreto en pantalla.

**Criterios de aceptación**

1. El script es de **solo lectura** y no imprime el token en ningún caso.
2. Rechaza `http://` a un host que no sea loopback (código 2).
3. La vía SSH entrega el token por stdin y borra el archivo efímero.
4. La consulta devuelve el estado real del panel y ese estado queda escrito en `catalogo.yaml` (`despliegue.verificado`), con la fecha y el comando reproducible.

## Tarea 6: el destino de la base tiene que ser local o efímero, o TLS verificado

*Tarea añadida por indicación del coordinador (misma regla que el kit de paperless, para MariaDB).*

**Archivos**: `scripts/db_seguro.py` (crear), `scripts/restore.py` (modificar), `tests/db_seguro.bats` (crear), `tests/stubs/docker` (modificar: `STUB_SERVICES` y `STUB_IMAGENES`).

**Regla**: el destino de la base tiene que ser **local o efímero** (loopback o el servicio `db` del propio compose); cualquier otro destino exige **TLS verificado** (`verify-full`/`verify-ca` con CA). Sin TLS verificado no se escribe en la base.

**`scripts/db_seguro.py`**: módulo que decide y falla cerrado, con la misma forma que `pg_seguro.py` del kit de paperless: `HOSTS_EFIMEROS` (loopback + `db` + `mariadb`), `MODOS_SIN_VERIFICAR` (`disable`, `allow`, `prefer`, `require`), `MODOS_VERIFICADOS` (`verify-ca`, `verify-full`), `comprobar(host, modo, ca)` que lanza `ConexionInsegura`, y una CLI `--host/--modo/--ca` (salidas 0 y 2).

**`scripts/restore.py`**: antes de importar el dump, `destino_base()` lee `compose config --services`: si el compose declara su servicio `db`, el destino es local (`("db", "disable")`); si no, devuelve un host vacío y `comprobar` falla cerrada. El error sale como `RespaldoError` con código **5**.

**Tests** (`tests/db_seguro.bats`, 6 tests): destino local o efímero sin TLS → 0 · host no local con `disable`/`allow`/`prefer`/`require` → 2 · host no local con `verify-full` sin CA → 2 · host no local con `verify-full` y CA → 0 · modo desconocido → 2 · **restore sin servicio `db` local → 5**.

**Comando de verificación**: `python3 -m py_compile scripts/*.py && bats tests/db_seguro.bats` (6/6 en verde; el test 6 se comprobó en rojo quitando la guarda: `not ok 6`).

**Criterios de aceptación**

1. La regla queda en un módulo único que decide y falla cerrado.
2. El restore aborta con **5** si el compose no declara su servicio `db` local.
3. El módulo tiene su propia suite con los cuatro casos (local, no local sin verificar, no local con TLS verificado sin CA, no local con TLS verificado y CA).

## Fuera de alcance

- **Push, PR y merge**: no se hacen. Quedan commits locales por tarea (`git commit --only -- <rutas>`, mensajes en español, sin atribución a IA).
- **Producción**: no se despliega nada en Coolify, no se da de alta la aplicación, no se publica el dominio. El estado que se registra es el **observado**.
- **Esquema de la aplicación**: el instalador de Easy!Appointments es un asistente web con CSRF; el ensayo **no** lo automatiza ni lo necesita: prueba el ciclo de respaldo y restauración sobre la base y el volumen reales, con datos sintéticos. Lo que el ensayo **no** prueba queda escrito en `catalogo.yaml`.
- **Validación de rutas del `tar`** (regla 6 del contrato: nada absoluto, nada con `..`): **no** se implementa en este plan y queda **pendiente y escrito** en `docs/CONTRATO-RESPALDO.md` y en el informe final. El `sha256` del manifiesto ya cubre la alteración del respaldo.
- **`compose.yaml`, `Dockerfile`, `container/`**: no se tocan (el contenido del `storage` que trae la imagen se descubre en runtime, no se fija en el repo). La etiqueta local `hefesto-agenda:1.6.0` es mutable: el destino debe construirse con la misma imagen (queda documentado).
- **Regla 10 del contrato** (imagen por digest): la imagen **upstream** sí viene fijada por digest (`Dockerfile:1`); la capa propia se construye localmente con etiqueta, y eso queda documentado como deuda.
- **Rotación de respaldos, cifrado remoto, cron, copia fuera del VPS**: no se implementan.
- **El `.env.example` de la raíz**: no se toca (sigue siendo el contrato del flujo directo con `docker compose`).

PLAN_LISTO
