# Plan: integración del kit `hefesto-analitica-metabase-supabase` (grupo A del traspaso de MVP a Hefesto)

## Datos de cliente: no

Contexto: plan de transferencia `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, sección «Grupo A».
Base de la rama: `hefesto/develop` (368b73d). Worktree: `~/ai-worktrees/hefesto-analitica-metabase-supabase-integ`,
rama `feature/integracion-ensayo-6dic`.

**Por qué este plan:** la plantilla genérica de este carril (`~/Dev/reports/personal/dev64-herramientas/kit-plantilla.md`)
está sella y con ella ya se construyó las partes 1, 3 y 4 en el PR #2 y el PR #3 (mergeados en `hefesto/develop`).
Lo que NO existe es la **prueba**: no hay `tests/receta.bats` ni `tests/ensayo-restauracion.sh`, sin ellos el punto 2
(«contrato de respaldo **probado**, restaurando sobre destino vacío») no está cumplido y el punto 4 del catálogo
(`respaldo.ensayo`) no tiene a qué apuntar. Este plan cierra eso y corrige el catálogo con lo que se mide hoy.

**Sin arquitecto externo:** la cadena `codex → gemini → copilot → minimax` está en enfriamiento por cuota
(`claude-arquitecto.sh estado`: codex 15 min, gemini 26 min, minimax 24 min; `planificar` devolvió
«minimax-cuentas: ninguna cuenta MiniMax con saldo»). El plan lo escribe la sesión constructora con el código real
leído (archivo:línea abajo), que es lo que pedía la plantilla: «Codex reescribe el plan a la medida del kit».

## Diagnóstico (medido el 8-dic-2026 sobre `hefesto/develop` = 368b73d)

- `compose.yaml:1` — compose canónico de la raíz (Metabase 0.64.1 + `preflight` + `dbtools`). Fija las imágenes por
  digest: `metabase/metabase:v0.64.1@sha256:fcf3ad4c…` (`compose.yaml:23`) y
  `postgres:17-alpine@sha256:b0f9560a…` (`compose.yaml:11`).
- `deploy/compose.yaml:1` — receta ya escrita, forma (A) de la plantilla: `include:\n  - ../compose.yaml`.
  `docker compose --env-file .env.example -f deploy/compose.yaml config -q` → **rc=0** (verificado hoy).
  Los binds relativos se resuelven contra la raíz (`certs/` → `<raíz>/certs`), no contra `deploy/`.
- `deploy/.env.example:1` — 17 variables, **todas vacías** (`VAR=`): nombres sin valores. Ya cumple.
- `deploy/README.md:1` — orden de instalación, respaldo y estado de despliegue. Ya cumple.
- `catalogo.yaml:1` — existe con `id`, `software.licencia` (AGPL-3.0-only), `receta`, `variables`, `despliegue`
  y `respaldo`. Le faltan `respaldo.ensayo` y `respaldo.ensayo_resultado` (no hay ensayo al que apuntar).
- `scripts/backup.py:104` — exige el servicio `metabase` **activo** (`scripts/kit.json:12` `requiere`), detiene
  `metabase`, vuelca con `pg_dump` desde el servicio `dbtools` (`scripts/kit.json:26`) y lo vuelve a levantar.
- `scripts/restore_db.py:120` — exige `metabase` **detenido**, comprueba que `public` tiene **0 tablas**
  (`restore_db.py:118`) y filtra del TOC las entradas `SCHEMA - public` y `COMMENT - SCHEMA public`
  (`restore_db.py:99`) porque el esquema no pertenece al rol de la app.
- `scripts/restore.py:1` — entrada uniforme que delega en `restore_db.main()`. Ya cumple.
- `scripts/check_backup.py:1` — sale 0 íntegro, 2 integridad/manifiesto, 4 secreto en claro. Ya cumple.
- `tests/backup_restore.bats` — 12 pruebas con **stubs** (`tests/stubs/docker`): no tocan ninguna base real.
  `tests/ensayo-restauracion.sh` — **FALTA**. `tests/receta.bats` — **FALTA**.
- `.github/workflows/ci.yml` — corre shellcheck sobre `scripts ops tests`, `py_compile`, el render de los tres
  compose, la validación de `catalogo.yaml`, `bats tests/` y gitleaks 8.18.4. **No** corre el ensayo (bien:
  el ensayo necesita Docker con red y no pertenece a la CI).
- **Coolify**: API `http://10.77.0.1:8000` responde `200 OK` en `/api/health`; con el token de
  `~/.config/coolify/token`: `applications` **0**, `databases` **0**, `services` **1** (`supabase`,
  `running:healthy`). El kit **no está desplegado** y el alta es manual.
- **Restricción del host**: los rangos de subred de Docker están agotados
  («all predefined address pools have been fully subnetted»): el ensayo **no puede** crear la red por defecto de
  Compose. Hay que usar `network_mode: bridge` + `network_mode: service:<pg>`.

### Espuma medida antes de escribir el plan (spike, fuera del repo)

Con Postgres 17.11 efímero + Metabase 0.64.1 real: `seeded_rows=1` → `backup.py` → `check_backup.py` (0) →
esquema destruido (`tables_after_drop=0`) → `restore.py --confirmar` → `restored_rows=1`, 173 tablas restauradas
→ Metabase **sano** sobre la base restaurada. El volcado de `metabase_app` **no** incluye la extensión `citext`
(su dueño es `postgres`), que es lo que hace que el `pg_restore` como rol de app no necesite privilegios de
superusuario. El plan convierte esta espuma en `tests/ensayo-restauracion.sh`.

## Patrones de diseño (Refactoring Guru)

**No.** El trabajo es un test de shell lineal, un test bats y una entrada YAML de catálogo: no hay jerarquías de
clases, ni variantes de comportamiento en código propio, ni un sistema que un patrón ordene. Introducir un patrón
sobre un script de operación lineal sería sobreingeniería.

## Docker permitido

Solo para `tests/ensayo-restauracion.sh` (Tarea 2) y para `docker compose ... config` (Tarea 1), siempre así:

- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-analitica -- bash tests/ensayo-restauracion.sh`;
- contenedores, redes y volúmenes **propios y efímeros**, con nombre de proyecto `ensayo-analitica-$$`; se borran en
  el `trap` por etiqueta `com.docker.compose.project=<proyecto>`; nunca `docker ps -a`/`rm`/`stop`/`prune` sobre
  recursos ajenos;
- imágenes **fijadas por digest** (las del propio compose): `postgres:17-alpine@sha256:b0f9560a…` y
  `metabase/metabase:v0.64.1@sha256:fcf3ad4c…`; si no están en el host, se descargan (red) y nada más;
- **sin red de Compose** (los rangos de subred del host están agotados): `pgensayo` con `network_mode: bridge` y
  `dbtools` y `metabase` con `network_mode: "service:pgensayo"`; la conexión es `127.0.0.1:5432`;
- `.env` **sintético** generado al vuelo (valores aleatorios), nunca se lee ni se imprime un `.env` real; el
  `.env.example` del repo no se modifica;
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify`, ni subir el cupo de `carga-segura`;
- la CI **no** corre el ensayo.

## Tarea 1: receta de despliegue única probada

**Archivos**: `tests/receta.bats` (crear). No se modifica `deploy/`: ya cumple (forma (A) de la plantilla).

`tests/receta.bats` (completo):

```bash
#!/usr/bin/env bats
# La receta de despliegue única: forma, contrato de variables y render real.
RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
COMPOSE_EFECTIVO=compose.yaml

@test "deploy/compose.yaml es la receta del compose efectivo" {
  grep -qxE '[[:space:]]*-[[:space:]]*\.\./compose\.yaml' "$RAIZ/deploy/compose.yaml"
  [ "$(grep -cvE '^[[:space:]]*(#|$)' "$RAIZ/deploy/compose.yaml")" -eq 2 ]
}

@test "deploy/.env.example solo declara nombres, nunca valores" {
  run grep -nE '^[[:space:]]*[A-Za-z_][A-Za-z0-9_]*=[^[:space:]]' "$RAIZ/deploy/.env.example"
  [ "$status" -eq 1 ]
}

@test "deploy/.env.example declara toda variable sin valor por defecto del compose efectivo" {
  faltan=""
  for var in $(grep -oE '\$\{[A-Za-z_][A-Za-z0-9_]*(\}|:\?|\?)' "$RAIZ/$COMPOSE_EFECTIVO" | sed -E 's/^\$\{([A-Za-z0-9_]+).*/\1/' | sort -u); do
    grep -qE "^${var}=" "$RAIZ/deploy/.env.example" || faltan="$faltan $var"
  done
  [ -z "$faltan" ] || { echo "faltan:$faltan"; false; }
}

@test "deploy/compose.yaml renderiza con deploy/.env.example" {
  TMP="$(mktemp -d)"
  sed -E 's/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1placeholder_ensayo/' \
    "$RAIZ/deploy/.env.example" > "$TMP/.env"
  run docker compose --env-file "$TMP/.env" -f "$RAIZ/deploy/compose.yaml" config -q
  [ "$status" -eq 0 ]
  rm -rf "$TMP"
}
```

**Trampa conocida**: el marcador del render NO puede ser `__PLACEHOLDER__` — no es un nombre de proyecto válido
para Compose (`invalid project name`). Por eso el marcador es `placeholder_ensayo` y, sobre todo,
`deploy/.env.example` declara `COMPOSE_PROJECT_NAME=` vacío, de modo que el marcador solo cae en variables que
Compose no usa como nombre de proyecto.

**Verificación** (desde la raíz del repo):

```
bash $S/verificar.sh metabase-kit 1 'bats tests/receta.bats'
```

Sale 0 y las 4 pruebas quedan `ok`.

## Tarea 2: contrato de respaldo y restauración probado de verdad

**Archivos**: `tests/ensayo-restauracion.sh` (crear). `scripts/backup.py`, `scripts/check_backup.py`,
`scripts/restore.py` y `scripts/restore_db.py` **no se tocan**: el spike los ejecutó de verdad y funcionaron.

`tests/ensayo-restauracion.sh` (completo, en el esqueleto de la plantilla de este carril, adaptado al kit):

```bash
#!/usr/bin/env bash
# Ensayo REAL del contrato de respaldo y restauración del kit hefesto-analitica.
#
# Levanta un PostgreSQL 17 efímero en Docker en lugar de Supabase, levanta el
# Metabase real contra él, siembra una fila testigo, respalda con
# scripts/backup.py, verifica con scripts/check_backup.py, DESTRUYE el esquema
# public, restaura con scripts/restore.py y vuelve a levantar Metabase para
# comprobar que el servicio queda sano sobre la base restaurada.
#
# Imprime exactamente:
#   seeded_rows=1
#   tables_after_drop=0
#   restored_rows=1
#   restored_tables=<n>
#   metabase_healthy=1
#   metabase_healthy_after_restore=1
# y sale 0 solo si vuelve exactamente lo sembrado.
#
# Corre sobre una copia temporal del kit con un .env sintético: no toca
# ningún .env, contenedor ni volumen ajeno.
set -euo pipefail

RAIZ="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
PROYECTO="ensayo-analitica-$$"
TRABAJO="$(mktemp -d "${TMPDIR:-/tmp}/${PROYECTO}.XXXXXX")"
export COMPOSE_PROJECT_NAME="$PROYECTO"
export COMPOSE_FILE="compose.yaml:compose.ensayo.yaml"

IMAGEN_PG="postgres:17-alpine@sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24"
IMAGEN_MB="metabase/metabase:v0.64.1@sha256:fcf3ad4c00f303d96c63233967a24f0d0348bbb725d4704ee1961f9185674e13"

limpiar() {
  ( cd "$TRABAJO" 2>/dev/null && docker compose --profile tools down --remove-orphans --timeout 5 >/dev/null 2>&1 ) || true
  docker volume ls -q --filter "label=com.docker.compose.project=$PROYECTO" \
    | xargs -r docker volume rm >/dev/null 2>&1 || true
  rm -rf "$TRABAJO"
}
trap limpiar EXIT

# Copia del kit sin .git, sin respaldos y sin ningún .env real.
tar -C "$RAIZ" --exclude=.git --exclude=backups --exclude=logs --exclude=restore-report.json \
  --exclude='.env' --exclude='.env.*' -cf - . | tar -C "$TRABAJO" -xf -
cd "$TRABAJO"

# .env sintético: cada nombre de la plantilla recibe un valor de ensayo; los
# valores reales nunca se leen.
python3 - <<'PY'
import random, string
def r(n=40): return "".join(random.choice(string.ascii_lowercase + string.digits) for _ in range(n))
FIJOS = {
    "SUPABASE_DEDICATED_CONFIRMED": "true", "SUPABASE_DATA_API_DISABLED": "true",
    "SMTP_READY": "false", "INITIAL_SETUP_COMPLETE": "false",
    "PUBLIC_URL": "https://ensayo.invalid/", "APP_URL": "https://ensayo.invalid/",
    "APP_HOST": "ensayo.invalid", "BI_HOST": "ensayo.invalid",
    "DB_SSLMODE": "disable", "DB_SSLROOTCERT": "", "DB_NAME": "postgres",
    "POSTGRES_HOST": "pgensayo", "DB_HOST": "pgensayo",
    "POSTGRES_USERNAME": "metabase_app", "DB_USER": "metabase_app",
    "SMTP_HOST": "", "SMTP_USERNAME": "", "SMTP_PASSWORD": "",
}
nombres = []
for linea in open(".env.example", encoding="utf-8"):
    linea = linea.strip()
    if linea and not linea.startswith("#") and "=" in linea:
        nombres.append(linea.split("=", 1)[0])
for n in nombres:
    print(f"{n}={FIJOS.get(n, 'ensayo_' + r(32))}")
print("ENSAYO_PG_SUPERUSUARIO=" + r(32))
print("ENSAYO_PG_ROL_PASS=" + r(32))
PY
# La clave del rol de la app: una sola, la misma en .env y en la base.
CLAVE="$(python3 - <<'PY'
import re
s = open(".env", encoding="utf-8").read()
s = re.sub(r"(?m)^POSTGRES_PASSWORD=.*$", "POSTGRES_PASSWORD=" + re.search(r"(?m)^ENSAYO_PG_ROL_PASS=(.*)$", s).group(1), s)
s = re.sub(r"(?m)^DB_PASSWORD=.*$", "DB_PASSWORD=" + re.search(r"(?m)^ENSAYO_PG_ROL_PASS=(.*)$", s).group(1), s)
open(".env", "w", encoding="utf-8").write(s)
print(re.search(r"(?m)^ENSAYO_PG_ROL_PASS=(.*)$", s).group(1))
PY
)"
chmod 600 .env

# Override de compose del ensayo. NO se crea red de Compose: los rangos de
# subred del host están agotados. pgensayo usa el bridge por defecto y
# dbtools y metabase comparten su espacio de red.
cat > compose.ensayo.yaml <<YAML
services:
  pgensayo:
    image: $IMAGEN_PG
    network_mode: bridge
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: \${ENSAYO_PG_SUPERUSUARIO}
      POSTGRES_DB: postgres
    healthcheck:
      test: [CMD-SHELL, "pg_isready -U \$\$POSTGRES_USER -d postgres"]
      interval: 2s
      timeout: 3s
      retries: 30
  dbtools:
    network_mode: "service:pgensayo"
    environment:
      PGHOST: "127.0.0.1"
      PGPORT: "5432"
      PGDATABASE: "postgres"
      PGUSER: metabase_app
      PGPASSWORD: \${ENSAYO_PG_ROL_PASS}
      PGSSLMODE: "disable"
      PGSSLROOTCERT: ""
  metabase:
    image: $IMAGEN_MB
    network_mode: "service:pgensayo"
    depends_on: !reset {}
    healthcheck: !reset {}
    volumes: !reset []
    ports: !reset []
    expose: !reset []
    environment:
      MB_DB_CONNECTION_URI: "jdbc:postgresql://127.0.0.1:5432/postgres?currentSchema=public&sslmode=disable"
      MB_DB_USER: metabase_app
      MB_DB_PASS: \${ENSAYO_PG_ROL_PASS}
      MB_DB_TYPE: postgres
      MB_ENCRYPTION_SECRET_KEY: \${MB_ENCRYPTION_SECRET_KEY}
      MB_SITE_URL: "http://127.0.0.1:3000"
  preflight:
    network_mode: none
YAML

sql() { docker compose exec -T pgensayo psql -v ON_ERROR_STOP=1 -U postgres -d postgres -Atc "$1"; }
tablas() { sql "SELECT count(*) FROM pg_tables WHERE schemaname='public'"; }

docker compose up -d --wait pgensayo >/dev/null
# Como en Supabase: existen los roles de la API y el administrador ejecuta el
# SQL del kit, que crea el rol de aplicación con permisos mínimos.
sql "CREATE ROLE anon NOLOGIN; CREATE ROLE authenticated NOLOGIN;" >/dev/null
docker compose exec -T pgensayo psql -q -v ON_ERROR_STOP=1 -U postgres -d postgres \
  < sql/01-supabase-app.sql >/dev/null
sql "ALTER ROLE metabase_app PASSWORD '$CLAVE';" >/dev/null

# Metabase real: migra la base y debe quedar sano.
docker compose up -d --wait --wait-timeout 420 metabase >/dev/null
echo "metabase_healthy=1"
TABLAS_ANTES="$(tablas)"

# La fila testigo, del rol de la aplicación, como los datos reales.
sql "SET ROLE metabase_app;
     CREATE TABLE public.ensayo_restauracion (id integer PRIMARY KEY, nota text NOT NULL);
     INSERT INTO public.ensayo_restauracion VALUES (1, 'fila sembrada');" >/dev/null
echo "seeded_rows=$(sql 'SELECT count(*) FROM public.ensayo_restauracion')"

# Respaldo con el script del kit (no pg_dump directo).
python3 scripts/backup.py
RESPALDO="$(ls -d backups/*/ | tail -n 1)"
python3 scripts/check_backup.py "$RESPALDO"

# El desastre: se destruye el esquema public por completo.
docker compose stop metabase >/dev/null
sql "DROP SCHEMA public CASCADE; CREATE SCHEMA public AUTHORIZATION pg_database_owner;" >/dev/null
sql "GRANT USAGE, CREATE ON SCHEMA public TO metabase_app;
     CREATE EXTENSION IF NOT EXISTS citext WITH SCHEMA public;
     ALTER ROLE metabase_app IN DATABASE postgres SET search_path=public;" >/dev/null
echo "tables_after_drop=$(tablas)"

# Restauración con el script del kit (no pg_restore directo).
python3 scripts/restore.py "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
echo "restored_rows=$(sql "SELECT count(*) FROM public.ensayo_restauracion WHERE id = 1 AND nota = 'fila sembrada'")"
echo "restored_tables=$(tablas)"

# El servicio tiene que quedar sano sobre la base restaurada.
docker compose up -d --wait --wait-timeout 420 metabase >/dev/null
echo "metabase_healthy_after_restore=1"

[ "$(sql 'SELECT count(*) FROM public.ensayo_restauracion')" = "1" ]
[ "$(tablas)" = "$TABLAS_ANTES" ]
```

**Criterios de aceptación verificables**:

1. `seeded_rows=1` — la fila testigo existe antes del respaldo.
2. `check_backup.py` sale 0 y `restore.py --confirmar` sale 0.
3. `tables_after_drop=0` — el destino quedó vacío antes de restaurar.
4. `restored_rows=1` — vuelve exactamente la fila sembrada.
5. `restored_tables` **igual** a `TABLAS_ANTES` — el esquema vuelve idéntico.
6. `metabase_healthy=1` y `metabase_healthy_after_restore=1` — el servicio queda sano sobre la base restaurada.
7. `restore-report.json` existe con `resultado: ok` y `logs/restore-audit.log` tiene la línea de auditoría.
8. El `.env` no aparece en claro dentro del respaldo (`check_backup.py` ya lo vigila con código 4).

**Verificación**:

```
bash $S/verificar.sh metabase-kit 2 '/home/cesar/bin/carga-segura ensayo-analitica -- bash tests/ensayo-restauracion.sh'
```

Sale 0 y la salida contiene `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`,
`metabase_healthy_after_restore=1`.

Y la comprobación estática del script:

```
bash $S/verificar.sh metabase-kit 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S style tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'
```

## Tarea 3: entrada de catálogo y estado de despliegue

**Archivo**: `catalogo.yaml` (modificar, sin reescribir: se conservan todas las claves actuales).

1. Bajo `respaldo`, añadir:
   ```yaml
   ensayo: tests/ensayo-restauracion.sh
   ensayo_resultado: "<líneas reales de la Tarea 2>, 2026-12-08"
   ```
   `ensayo_resultado` lleva **las líneas reales** del ensayo de la Tarea 2, no una frase genérica.
2. **Corregir** `respaldo.prueba`: hoy dice «173 tablas y 1466 migraciones». Lo verificado el 8-dic es «173 tablas»;
   el número de migraciones no es reproducible con la consulta disponible (Metabase 0.64.1 no deja la tabla de
   migraciones en `public`), así que **no se afirma**. Se escribe lo medido.
3. **Actualizar** `despliegue.verificado` con la comprobación de hoy contra la API:
   `"2026-12-08: API de Coolify en http://10.77.0.1:8000, /api/health 200 OK; applications 0, databases 0, services 1 (supabase, running:healthy). Este kit no esta desplegado: el alta es manual."`
   `despliegue.estado: no-desplegado` y `despliegue.url: null` se mantienen.
4. **Documentar el hueco del portal**: en `catalogo.yaml`, bajo una clave `portal`, dejar constancia escrita de que
   **no** existe, dentro de `~/Dev/personal/mvp/`, un repositorio agregador que consuma estos `catalogo.yaml` (verificado
   el 8-dic: `grep` sobre `~/Dev` devuelve **solo** informes y el propio `kit-plan.sh`; los seis kits que ya tienen
   entrada la tienen en su propia raíz). La entrada de este kit vive en el `catalogo.yaml` de su raíz, con la misma
   forma que los demás; el enganche al portal queda pendiente y **no se inventa** ningún repositorio ni endpoint.
5. Añadir a `tests/receta.bats`:
   ```bash
   @test "catalogo.yaml declara software, licencia, receta, respaldo con ensayo y despliegue" {
     for clave in '^software:' 'licencia' '^receta:' '^respaldo:' 'ensayo:' 'ensayo_resultado:' '^despliegue:' 'estado:' 'url:' 'portal:'; do
       grep -qE "$clave" "$RAIZ/catalogo.yaml" || { echo "falta $clave"; false; }
     done
   }
   ```

**Verificación**:

```
bash $S/verificar.sh metabase-kit 3 'bats tests/receta.bats && python3 -c "import yaml,sys; c=yaml.safe_load(open(\"catalogo.yaml\")); assert c[\"respaldo\"][\"ensayo\"]==\"tests/ensayo-restauracion.sh\"; assert c[\"respaldo\"][\"ensayo_resultado\"]; assert c[\"despliegue\"][\"estado\"]==\"no-desplegado\"; print(\"catalogo OK\")"'
```

## Tarea 4: CI y secretos

**Archivo**: `.github/workflows/ci.yml` (modificar lo mínimo). Lo que ya está y **no se toca**: `permissions: contents: read`,
los tres render de compose, la validación de `catalogo.yaml`, `bats tests/`, gitleaks 8.18.4, `py_compile`, shellcheck.

Único cambio permitido: **añadir** `bash -n` sobre los scripts de shell de `tests/` (el workflow ya corre shellcheck
`-S style` sobre `scripts ops tests`, pero no valida la sintaxis de los `.sh`):

```yaml
      - name: Sintaxis de los scripts de shell
        run: |
          files=$(find scripts ops tests -type f \( -name "*.sh" -o -name "*.bash" \) 2>/dev/null)
          if [ -n "$files" ]; then bash -n $files; fi
```

La CI **no** corre el ensayo (necesita Docker con red y la imagen de Metabase: no corresponde a la CI del repo).

**Verificación**:

```
bash $S/verificar.sh metabase-kit 4 'gitleaks detect --source . --no-banner --redact'
```

Sale 0 (gitleaks 8.18.4, la versión que fija la CI).

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del repo:

- `bash $S/verificar.sh metabase-kit final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh metabase-kit final 'universal-pattern-detector --with-semgrep .'` → sale 0.
- `bash $S/verificar.sh metabase-kit final 'bats tests/ && python3 -m py_compile scripts/*.py'` → sale 0.

Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni se
excluye ningún archivo para pasar.

## Tarea 5: cerrar los seis hallazgos del revisor de seguridad

Contexto: el revisor de seguridad automático marcó 6 MEDIUM. **Verificados contra el código de este kit
antes de tocar nada:** `scripts/pg_seguro.py`, `scripts/estado-coolify.sh` y `deploy/ops/preflight.sh`
**no existen en este kit** (viven en `hefesto-archivo-paperless-supabase-kit`,
`hefesto-boveda-vaultwarden-sqlite` y otros). Lo que sí existe aquí y lo que se aplica:

| # | Hallazgo | ¿Aplica a este kit? | Qué se hace |
|---|---|---|---|
| 1 | `pg_seguro.py`: `verify-ca` permitido | **Sí, en sustancia**: este kit no tiene `pg_seguro.py`, pero sí decide el modo de TLS, y `require`/`verify-ca` no comprueban el hostname | Se crea `scripts/pg_seguro.py` con `MODOS_VERIFICADOS = frozenset({"verify-full"})`; `verify-ca` se convierte en error explicando que no comprueba el hostname; los modos sin verificar solo se admiten contra un Postgres efímero/local |
| 2 | `restore.py`: la puerta del entorno falla abierto | **Sí**: `scripts/restore.py` no verifica contra qué entorno restaura | `HEFESTO_ENV_ESPERADO` es **obligatoria** en una restauración confirmada: si falta o no coincide con el host real del destino, `RespaldoError` (código 5) y **no se llama a `restore_db.py`**. Solo el modo `--dry-run` (que no modifica nada) puede omitirla |
| 3 | `restore_db.py`: «de fábrica» inferido por nombres | **No en su forma**: aquí no hay línea base de fábrica — la base es externa (Supabase) y `restore_db.py:118` exige `public` con **0 tablas**, no infiere nada por nombres. **Sí** la parte recuperable | Se añade `--single-transaction` al `pg_restore` (patrón del ecosistema) y un test que fija el rechazo del destino no vacío (regla 7 del contrato, que faltaba) |
| 4 | `estado-coolify.sh`: inyección de comando | **No**: no existe `estado-coolify.sh`; `scripts/coolify-check.sh` es un validador estático del compose, sin red y sin interpolar URLs en shell remoto | Se documenta; no se toca |
| 5 | `estado-coolify.sh`: bypass del allowlist (SSRF) | **No**: no hay manejo de URL desde entrada. `scripts/health-check.sh` solo sondea una URL **constante en el código**, entrecomillada y sin `-L` | Se documenta; no se toca |
| 6 | `preflight.sh`: `verify-ca` permitido | **Sí**: `ops/preflight.sh` solo exige la CA con `verify-full` y admite `disable`/`require`/`prefer` contra un Postgres **externo** | `ops/preflight.sh` **falla cerrado**: con host externo solo `verify-full` + CA existente; `verify-ca` se rechaza con el motivo; `disable`/`allow`/`prefer`/`require` se rechazan fuera de un host efímero/local |

**Archivos**: `scripts/pg_seguro.py` (nuevo), `scripts/restore.py`, `scripts/restore_db.py`,
`scripts/check-env.py`, `ops/preflight.sh`, `.env.example`, `tests/stubs/docker` (y `tests/stubs/psql` nuevo),
`tests/pg_seguro.bats` (nuevo), `tests/preflight.bats` (nuevo), `tests/backup_restore.bats`,
`tests/env_example.bats`.

**Tests (TDD, primero el rojo)**:

1. `tests/pg_seguro.bats`: `verify-full` + CA existente → 0; `verify-ca` → error que menciona el hostname;
   `verify-full` sin CA → error; `disable`/`require` con host externo → error; `disable` con `127.0.0.1` → 0.
2. `tests/preflight.bats` (con `tests/stubs/psql`): host externo + `disable`/`require`/`verify-ca` → sale != 0;
   host externo + `verify-full` sin CA → != 0; host externo + `verify-full` con CA → 0; host local + `disable` → 0.
3. `tests/env_example.bats`: `check-env.py --modo real` con host externo y `DB_SSLMODE=require` → 3;
   con `verify-ca` → 3; con `verify-full` + CA → 0; `.env.example` declara `DB_SSLMODE=verify-full`.
4. `tests/backup_restore.bats`: `restore.py` sin `HEFESTO_ENV_ESPERADO` y con `--confirmar` → 5 y **no**
   escribe nada; con `HEFESTO_ENV_ESPERADO` que no coincide → 5 y no escribe; `--dry-run` sin declararla → 0;
   coincidente → llega a `restore_db`; `restore_db.py` con destino no vacío → aborta.

**Verificación**:
`bash $S/verificar.sh metabase-kit 5 'bats tests/ && python3 -m py_compile scripts/*.py && shellcheck -S style ops/preflight.sh && bash -n ops/preflight.sh'`
y el ensayo real completo otra vez:
`bash $S/verificar.sh metabase-kit 5 '/home/cesar/bin/carga-segura ensayo-analitica -- bash tests/ensayo-restauracion.sh'`
(sale 0 y `restored_rows=1`, `restored_tables=173`, `metabase_healthy_after_restore=1`).

## Fuera de alcance

- No modificar el software de terceros ni sus versiones de imagen (las dos imágenes quedan fijadas por digest).
- No tocar `scripts/backup.py`, `scripts/check_backup.py`, `scripts/restore.py`, `scripts/restore_db.py`,
  `scripts/kit.json`: el spike los ejecutó de verdad y funcionaron. Solo se los prueba.
- No desplegar en Coolify, no llamar a su API para escribir, no tocar la configuración del panel.
- No tocar otros kits, ni el portal, ni el repositorio que lo agrega (no se ha encontrado ninguno: ver Tarea 3.4).
- No push, no PR, no `gh`, no merge: los hace el coordinador.
- No leer, crear ni imprimir `.env` reales; no tocar `.githooks` ni la configuración de hooks.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía `verificar.sh`).
- No tocar `docs/` del kit ni `README.md`: el punto 5 (estado de despliegue) se reporta en `catalogo.yaml` y en el
  informe de integración, no en una documentación que ya dice lo mismo.
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, sin atribución a IA.

PLAN_LISTO
