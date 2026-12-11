# Plan: integración del kit `hefesto-academia-moodle-supabase` (grupo A del traspaso de MVP a Hefesto)

## Datos de cliente: no

Contexto: plan de transferencia `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, sección «Grupo A».
El kit despliega software de terceros sin modificarlo. Este plan lo deja en el estado de cierre del grupo A: receta única,
contrato de respaldo **probado**, secretos limpios, entrada de catálogo y CI. Base de la rama: `hefesto/develop`.

Crítica de la plantilla: Opus, 6-dic, sobre `integ-actas-hedgedoc-supabase` (10 objeciones incorporadas: forma de la receta,
variables del compose efectivo, catálogo sin reescribir, ensayo adaptado al kit con salida estricta, referencias por `git show`,
CI solo lo que falte, `VALIDACION.txt`, rutas absolutas). Sin otro crítico disponible el 6-dic: Copilot sin cuota, agy vetado
desde el arnés, DeepSeek 402, Codex hasta el 10-dic.

Referencias (léelas SOLO con `git -C <repo> show hefesto/main:<ruta>`, nunca con checkout ni editándolas):
- `/home/cesar/Dev/personal/mvp/hefesto-transferencias-gokapi-sqlite`: `tests/receta.bats`, `tests/ensayo-restauracion.sh`, `catalogo.yaml`.
- `/home/cesar/Dev/personal/mvp/hefesto-tiempo-kimai-mariadb`: ensayo con base MariaDB.
- `/home/cesar/Dev/personal/mvp/hefesto-boletines-listmonk-supabase`: ensayo con PostgreSQL (Supabase, TLS).
- Plantilla genérica del ensayo (archivo normal): `/home/cesar/Dev/ai-worktrees/_integracion-5dic/ensayo_restauracion.sh`.
Cada kit es distinto: lee primero `compose.yaml`, `scripts/common.py` (o equivalente), `scripts/backup.py` y `scripts/restore.py`
del propio kit y adapta el ensayo a lo que exigen (servicios que deben estar parados, TLS con CA, rol de base, certificados).
Las referencias muestran la forma; el código del kit manda.

## Diagnóstico (medido el 6-dic sobre `hefesto/develop`)

- compose en la raíz: `compose.yaml`
- `deploy/compose.yaml`: presente · `deploy/.env.example`: presente · `deploy/README.md`: presente
- primeras líneas útiles de `deploy/compose.yaml`: `include:   - ../compose.yaml `
- `catalogo.yaml`: presente · `VALIDACION.txt`: FALTA
- `scripts/backup.py`: presente · `scripts/restore.py`: presente · `scripts/check_backup.py`: presente
- `tests/receta.bats`: FALTA · `tests/ensayo-restauracion.sh`: FALTA
- workflows: `ci.yml ` · `.gitleaks.toml`: FALTA

Archivos versionados (sin .github, docs ni sql):
```
.dockerignore
.env.example
.gitignore
Dockerfile
LICENSE
README.md
SHA256SUMS
VALIDACION.md
branding/hefesto.scss
catalogo.yaml
certs/README.md
compose.yaml
deploy/.env.example
deploy/README.md
deploy/compose.yaml
docker/apache.conf
docker/config.php
docker/php.ini
scripts/backup.py
scripts/brand.php
scripts/check-env.py
scripts/check_backup.py
scripts/coolify-check.sh
scripts/cron.sh
scripts/entrypoint.sh
scripts/health-check.sh
scripts/install.php
scripts/install.sh
scripts/kit.json
scripts/preflight.php
scripts/restore.py
scripts/restore_db.py
scripts/restore_files.py
tests/ayudante.bash
tests/backup_restore.bats
tests/env_example.bats
tests/stubs/docker
```

Criterio de cierre por kit: `docker compose config` limpio · escáner de secretos limpio · contrato de respaldo probado
restaurando sobre destino vacío · entrada en el catálogo · estado de despliegue reportado. Lo que existe y funciona se
conserva: completar y corregir, no reescribir.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. El trabajo es configuración de despliegue, un script de ensayo lineal, tests bats y una entrada
YAML; no hay jerarquías ni variantes de comportamiento en código propio que un patrón ordene. Introducir uno sería
sobreingeniería sobre scripts de operación.

## Docker permitido

Solo para `tests/ensayo-restauracion.sh` (Tarea 2) y para `docker compose ... config`, siempre así:
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-academia-moodle-supabase -- bash tests/ensayo-restauracion.sh`;
- contenedores, redes y volúmenes propios y efímeros (nombre con `ensayo-` y `$$`), borrados en el `trap`; nunca
  `docker ps -a`/`rm`/`stop`/`prune` sobre recursos ajenos;
- `.env` sintético generado al vuelo y clave age desechable; nunca se lee ni se imprime un `.env` real;
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify` ni subir el cupo de carga-segura.

## Tarea 1: Receta de despliegue única y su contrato

Archivos: `deploy/compose.yaml`, `deploy/.env.example`, `deploy/README.md` (completar, no reescribir), `tests/receta.bats` (crear).
Formas válidas de `deploy/compose.yaml`; se conserva la que ya tenga el kit:
(A) solo `include: - ../compose.yaml` (dos líneas útiles); (B) copia del compose de la raíz con los binds relativos un nivel
más arriba; (C) si la raíz no tiene compose, `deploy/compose.yaml` es el único compose.
`deploy/.env.example` declara solo nombres (`VAR=` vacío) y TODAS las variables sin valor por defecto del compose efectivo
(las `${VAR}` y `${VAR:?...}`; las `${VAR:-x}` pueden omitirse). `deploy/README.md`: orden de instalación, qué se respalda,
cada cuánto y cómo se restaura.

Test `tests/receta.bats` (completo). `COMPOSE_EFECTIVO` = `compose.yaml` en (A)/(B), `deploy/compose.yaml` en (C). En (B) el
primer test es `diff <(sed -E 's|- \./([A-Za-z0-9_.-]+):|- ../\1:|' "$RAIZ/compose.yaml") "$RAIZ/deploy/compose.yaml"`;
en (C) el primer test es `[ -f "$RAIZ/deploy/compose.yaml" ] && [ ! -f "$RAIZ/compose.yaml" ]`.
```bash
#!/usr/bin/env bats
COMPOSE_EFECTIVO=compose.yaml
setup() { RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"; }
@test "deploy/compose.yaml es la receta del compose efectivo" {
  grep -qxE '[[:space:]]*-[[:space:]]*\.\./compose\.yaml' "$RAIZ/deploy/compose.yaml"
  [ "$(grep -cvE '^[[:space:]]*(#|$)' "$RAIZ/deploy/compose.yaml")" -eq 2 ]
}
@test "deploy/.env.example solo declara nombres, nunca valores" {
  run grep -nE '^[[:space:]]*[A-Za-z_][A-Za-z0-9_]*=[^[:space:]]' "$RAIZ/deploy/.env.example"
  [ "$status" -eq 1 ]
}
@test "deploy/.env.example declara toda variable sin valor por defecto del compose efectivo" {
  [ -n "$(grep -oE '\$\{[A-Za-z_]' "$RAIZ/$COMPOSE_EFECTIVO")" ]
  faltan=""
  for var in $(grep -oE '\$\{[A-Za-z_][A-Za-z0-9_]*(\}|:\?|\?)' "$RAIZ/$COMPOSE_EFECTIVO" | sed -E 's/^\$\{([A-Za-z0-9_]+).*/\1/' | sort -u); do
    grep -qE "^${var}=" "$RAIZ/deploy/.env.example" || faltan="$faltan $var"
  done
  [ -z "$faltan" ] || { echo "faltan:$faltan"; false; }
}
```
Si el compose efectivo no usa ninguna variable, sustituye la primera línea del tercer test por un comentario que lo diga.
Verificación, desde la raíz del repo, con `TMP_ENV` = `deploy/.env.example` con los vacíos cambiados a `__PLACEHOLDER__`
(`sed -E 's/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/'`), borrado al terminar:
`bash $S/verificar.sh integ-academia-moodle-supabase 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
Si el compose usa `env_file: .env`, renderiza en un directorio temporal con la plantilla como `.env`, como la CI del kit.

## Tarea 2: Contrato de respaldo probado de verdad

Archivos: `tests/ensayo-restauracion.sh` (crear); `scripts/backup.py`, `scripts/check_backup.py`, `scripts/restore.py` solo si
un defecto real impide el contrato (no reescribirlos); `VALIDACION.txt` si existe (actualizar con fecha, comando y las líneas
reales del ensayo).
Contrato común (si algo falta, corrección mínima): el `.env` nunca sale en claro; `manifest.json` con software, versión, base,
sha256 y status; `check_backup.py` sale 0 íntegro, 1 uso, 2 integridad, 4 secreto en claro; `restore.py` exige
`--confirmar CONFIRMAR_RESTAURACION`, valida sha256 antes de escribir, exige destino vacío y deja `restore-report.json`.
El ensayo:
- trabaja en una copia temporal del kit (sin `.git` ni `.env` reales), con `.env` sintético y, si el kit usa age, clave desechable;
- base efímera en contenedor propio (`ensayo-...-$$`) borrado en el `trap`; si el kit exige TLS con CA (`verify-full`), genera
  CA y certificado de servidor desechables con `openssl` (SAN con el host/IP que use) y arranca la base con TLS; usa el rol que
  fija el compose del kit;
- antes de `backup.py` deja en marcha solo los servicios que el kit exige; antes de `restore.py`, ninguno si así lo exige;
- llama a `python3 scripts/backup.py`, `scripts/check_backup.py` y `scripts/restore.py` del kit (nunca `pg_dump`/`mysqldump`/
  `pg_restore` directos para la prueba);
- siembra exactamente 1 fila testigo y 1 archivo por volumen respaldado, borra la tabla y vacía los volúmenes, restaura, e
  imprime exactamente: `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`, `restored_files=<n> (<volúmenes>)`; sale 0
  solo si vuelve exactamente lo sembrado. Si la app no crea su base sin asistente web, la base es sintética y la cabecera del
  script lo declara como límite.
Verificación:
`bash $S/verificar.sh integ-academia-moodle-supabase 2 '/home/cesar/bin/carga-segura ensayo-hefesto-academia-moodle-supabase -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-academia-moodle-supabase 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

## Tarea 3: Entrada de catálogo (completar, no reescribir)

Archivo: `catalogo.yaml` en la raíz. Si existe, conserva su estructura y claves (la CI del kit puede validarlas) y solo añade lo
que falte: bajo `respaldo`, `ensayo: tests/ensayo-restauracion.sh` y `ensayo_resultado: "<líneas reales de la Tarea 2>, 2026-12-06"`;
el digest de la imagen si el compose lo fija; la licencia real del upstream y sus componentes (si ya está en otra clave, no la
dupliques); `despliegue` con `estado: no-desplegado`, `url: null` y
`verificado: "2026-12-06: proyecto hefesto en Coolify sin aplicaciones; alta manual pendiente"`. Si no existe, créalo con la
forma de gokapi. No inventes versiones ni licencias: si no puedes verificar una, escribe `NO VERIFICADO`.
Añade a `tests/receta.bats`:
```bash
@test "catalogo.yaml declara software, licencia, receta, respaldo con ensayo y despliegue" {
  for clave in '^software:' 'licencia' '^receta:' '^respaldo:' 'ensayo_resultado:' '^despliegue:' 'estado:' 'url:'; do
    grep -qE "$clave" "$RAIZ/catalogo.yaml" || { echo "falta $clave"; false; }
  done
}
```
Verificación: `bash $S/verificar.sh integ-academia-moodle-supabase 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-academia-moodle-supabase 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-academia-moodle-supabase final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-academia-moodle-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-academia-moodle-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni se excluye
ningún archivo para pasar.

## Fuera de alcance

- No modificar el software de terceros ni sus versiones de imagen.
- No tocar el repositorio del portal ni el bundle del catálogo; no tocar otros kits ni los checkouts de `~/Dev/personal/mvp`.
- No desplegar en Coolify ni llamar a su API. No push, no PR, no `gh`, no red salvo la descarga de imágenes del ensayo.
- No leer, crear ni imprimir `.env` reales; no tocar `.githooks` ni la configuración de hooks.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía verificar.sh).
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, sin atribución a IA.

## Correcciones obligatorias de la crítica del plan (Opus, 6-dic)

La crítica de este plan (sha256 `6ea9253d7e5b12d0c06cbf9478166d26c5b8c1b481678cab1195c9341ff94448`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Revisé el plan contra el código real del worktree. HEAD = `hefesto/develop` = `e578a2b`. El plan tiene un fallo de fondo: tal como está, el ensayo de la Tarea 2 puede salir verde aunque el respaldo no guarde ni una tabla de Moodle. Hay además varias instrucciones que chocan con lo que de verdad hay en el repo.

## Objeciones

**1. Bloqueante: el respaldo vuelca el esquema equivocado y el ensayo no lo detectaría**
- **Qué pasa:** Moodle guarda sus tablas en el esquema `moodle` (`docker/config.php:26-27`: `'dbschema' => 'moodle'`; `sql/01-supabase.sql:16,19`: el esquema se crea y queda como `search_path` del rol). Pero el respaldo solo vuelca `public` (`scripts/kit.json:30-41`: `pg_dump ... --schema=public`). Y la restauración solo comprueba que `public` esté vacío y filtra la línea `SCHEMA - public` (`scripts/restore_db.py:107-116`).
- **Por qué el plan no lo detecta:** permite una «base sintética» (línea 151-152) sin decir en qué esquema va la fila testigo. Si la siembra en `public`, el ensayo da `restored_rows=1` aunque en producción los datos de Moodle nunca se respalden.
- **Corrección. Añadir a la Tarea 2:**
  - El ensayo aplica el equivalente de `sql/01-supabase.sql`: crea los roles `anon` y `authenticated` si no existen, porque `postgres:17` no los trae, y usa una contraseña desechable de 32 caracteres o más.
  - Siembra la fila testigo como `moodle_app` en `moodle.mdl_ensayo_testigo`.
  - Comprueba con `SELECT count(*) FROM pg_tables WHERE schemaname='moodle'`.
  - Corrección mínima obligatoria: en `kit.json`, `--schema=moodle`. En `restore_db.py:108` y `:116`, cambiar `public` por `moodle`. El esquema `moodle` lo crea antes el script SQL, así que se filtra su línea `SCHEMA`.
  - Test bats nuevo en `tests/backup_restore.bats` que compruebe que el comando de `public.dump`/`kit.json` contiene `--schema=moodle`. Renombrar la pieza a `moodle.dump` es opcional; si se hace, actualizar `piezas`, `pasos` y `restore_db.py:101`.

**2. La base de destino está fija en el código**
- **Qué pasa:** `scripts/restore_db.py:126` usa `--dbname=postgres` y pisa el `PGDATABASE=${DB_NAME}` de `dbtools`. Si `DB_NAME≠postgres`, el respaldo se toma de una base y se restaura en otra.
- **Corrección:** quitar `--dbname=postgres`, porque libpq ya toma `PGDATABASE`. El ensayo usa un `DB_NAME` distinto de `postgres`, por ejemplo `ensayo_moodle`, para que el defecto aparezca. Si se decide mantener `postgres`, el plan debe decirlo y cambiar el ensayo a `DB_NAME=postgres` de forma explícita.

**3. La restauración de archivos está en otro script que el plan no nombra**
- **Qué pasa:** `scripts/restore.py:3` solo importa `restore_db.main`. La restauración de `moodledata` está en `scripts/restore_files.py`, que el plan no menciona. Con el texto actual, el implementador llama a `restore.py` y nunca restaura los archivos, o termina restaurándolos con `tar`/`docker cp` directos, lo que el propio plan prohíbe.
- **Corrección:** el ensayo llama, en este orden, a `backup.py`, `check_backup.py`, `restore.py --confirmar CONFIRMAR_RESTAURACION` y `restore_files.py --confirmar CONFIRMAR_RESTAURACION`. Antes de restaurar hace `docker compose stop web` y vacía el volumen; `restore_files.py:76` lo exige vacío. La verificación de la línea 156 pasa a `grep -cE "scripts/(backup|check_backup|restore|restore_files)\.py" ... -ge 4`, contando solo líneas que no sean comentario: `grep -vE '^\s*#' | grep -cE ...`.

**4. Faltan las condiciones de ejecución que exigen los scripts del kit**
- **Qué exigen los scripts:**
  - `backup.py:66-70` exige un `.env` en la raíz de la copia.
  - `backup.py:73-78` exige `web` en ejecución (`kit.json:9-11`).
  - `web` usa `build: .`, y el `Dockerfile:8-12` descarga `moodle-5.3.tgz` de download.moodle.org. Eso choca con «no red salvo la descarga de imágenes» (línea 199).
  - La imagen tiene una etiqueta global fija, `hefesto-academia-moodle:5.3` (`compose.yaml:3`).
  - `dbtools` y la base deben compartir red y escuchar en 5432 (`compose.yaml:8,51`).
- **Corrección, a escribir en la Tarea 2:**
  - Se permite el build de la imagen con la descarga verificada por sha256 del `Dockerfile`.
  - `COMPOSE_PROJECT_NAME=ensayo-academia-$$`.
  - Un `compose.override.yaml` en la copia temporal conecta `web` y `dbtools` a la red externa `ensayo-net-$$`, donde corre el PostgreSQL efímero con alias `ensayo-db`. `backup.py` y `restore_*.py` llaman a `docker compose` sin `-f`, así que el override se toma solo.
  - `DB_HOST=ensayo-db`.
  - El `trap` hace `docker compose down -v --remove-orphans`, `docker rm -f` del contenedor de base y `docker network rm`.
  - Se decide si la imagen `hefesto-academia-moodle:5.3` se conserva o se borra.

**5. TLS sin fijar**
- **Qué pasa:** `dbtools` usa `PGSSLMODE=${DB_SSLMODE:-require}` (`compose.yaml:55`), y `postgres:17-alpine` arranca sin SSL, así que `require` falla. El plan solo habla de TLS para `verify-full`.
- **Corrección:** el ensayo arranca PostgreSQL con `ssl=on` y un certificado de servidor desechable (`openssl`, SAN `DNS:ensayo-db`) y usa `DB_SSLMODE=require`. Si prefiere `verify-full`, deja la CA en `certs/supabase-ca.crt` de la copia temporal. Nunca usar `disable`.

**6. La verificación de la Tarea 2 no comprueba la salida**
- **Qué pasa:** `verificar.sh` guarda el código de salida, no el contenido. «La salida contiene…» (línea 155) queda sin comprobar, y `restored_files` no se comprueba nunca.
- **Corrección:** comando único:
  ```
  out=$(/home/cesar/bin/carga-segura ensayo-hefesto-academia-moodle-supabase -- bash tests/ensayo-restauracion.sh) || exit 1; printf '%s\n' "$out"; for l in seeded_rows=1 tables_after_drop=0 restored_rows=1; do grep -qx "$l" <<<"$out" || exit 1; done; grep -qE '^restored_files=[1-9][0-9]* \(moodledata\)$' <<<"$out"
  ```

**7. Shellcheck: la CI es más estricta que la verificación**
- **Qué pasa:** la CI corre `shellcheck -S style -x` sobre `tests` (`.github/workflows/ci.yml:19-20`). La Tarea 2 verifica con `-S warning`, así que el ensayo puede pasar en local y romper la CI.
- **Corrección:** la Tarea 2 usa `shellcheck -S style -x tests/ensayo-restauracion.sh`.

**8. Tres archivos empiezan con un `+` sobrante, y el diagnóstico no lo menciona**
- **Dónde:** `deploy/.env.example:1` (`+MOODLE_URL=`), `deploy/README.md:1` (`+# Receta…`) y `catalogo.yaml:1` (`+id:`, lo que crea la clave `+id` en vez de `id`).
- **Consecuencia:** el tercer test de `receta.bats` y el `config -q` con `TMP_ENV` fallarán por `MOODLE_URL`, y el implementador no sabrá si puede «reescribir».
- **Corrección:** añadir al diagnóstico y a la Tarea 1 y la Tarea 3: «quitar el `+` inicial de esos tres archivos». Añadir un test en `receta.bats`: `! grep -qE '^\+' "$RAIZ/catalogo.yaml" "$RAIZ/deploy/.env.example" "$RAIZ/deploy/README.md"`.

**9. `$TMP_ENV` no está definido en el comando que se registra**
- **Qué pasa:** el comando de la Tarea 1 (línea 130) va entre comillas simples, y nada garantiza que `verificar.sh` herede `TMP_ENV` ni que el archivo se borre.
- **Corrección:** comando autocontenido:
  ```
  T=$(mktemp) && sed -E 's/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/' deploy/.env.example >"$T" && bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q; rc=$?; rm -f "$T"; exit $rc
  ```
  Ojo: con `__PLACEHOLDER__` no hay `https://`, pero `config` no valida eso, así que vale.

**10. El test del catálogo contradice «conserva sus claves»**
- **Qué pasa:** el `catalogo.yaml` real usa `recipe:` (línea 5), `nombre:`, y `estado:`/`url:` de primer nivel. No tiene `software:` ni `despliegue:`. El test exige `^receta:` y `^software:`, y sus `grep` de `estado:`/`url:`/`licencia` ya pasan con las claves existentes o con un comentario. El resultado es un test débil y una instrucción ambigua: ¿duplicar o renombrar?
- **Corrección:** decidirlo en el plan:
  - Renombrar `recipe` a `receta`, o hacer que el test acepte `^(receta|recipe):`.
  - Añadir `software:` con `nombre`, `version: "5.3"` y `licencia: GPL-3.0-or-later` (verificable en el `LICENSE` del kit/upstream; si no se verifica, `NO VERIFICADO`).
  - Eliminar el `estado: pendiente-verificacion-coolify` y el `url: null` de primer nivel en favor de `despliegue.estado`/`despliegue.url`, para que no haya dos estados contradictorios.
  - Validar con un parser en vez de `grep`:
    ```
    python3 -c "import yaml,sys;d=yaml.safe_load(open('catalogo.yaml'));assert d['id']=='hefesto-academia-moodle-supabase';assert d['despliegue']['estado'] and 'url' in d['despliegue'];assert d['respaldo']['ensayo_resultado'];assert d['software']['licencia']"
    ```
    (comprobar antes que PyYAML está disponible).

**11. `VALIDACION.txt` no existe; el kit tiene `VALIDACION.md`**
- **Qué pasa:** «si existe» (línea 136) deja el resultado del ensayo sin registrar.
- **Corrección:** «añadir a `VALIDACION.md` una sección `## Ensayo de restauración 2026-12-06` con el comando y las cuatro líneas reales; no crear `VALIDACION.txt`».

**12. La Tarea 4 describe un workflow que no existe**
- **No hay job `trivy`** (`ci.yml` tiene un solo job, `pruebas`).
- **El YAML está roto:** en `ci.yml:22-23`, `run: |` va seguido de una línea con la misma indentación que la clave, así que el workflow no parsea. La regla «el ÚNICO cambio permitido es añadir» impide arreglarlo.
- **Gitleaks ya existe** en 8.21.2 (`ci.yml:28`). El plan pide 8.18.4 y, con su redacción, el implementador añadiría un segundo paso.
- **El render actual usa la raíz:** `--env-file .env.example -f compose.yaml`, no `deploy/`.
- **Corrección:**
  - Permitir explícitamente indentar la línea 23.
  - Añadir un paso que renderice `deploy/compose.yaml` con el `.env.example` de `deploy/` y los placeholders.
  - Conservar gitleaks 8.21.2 y añadir `with: fetch-depth: 0` al checkout, para que escanee el historial (lo exige la regla 9 de `docs/CONTRATO-RESPALDO.md`).
  - Añadir `bash -n tests/*.sh`.
  - Borrar la mención a `trivy`.
  - Verificación: `python3 -c "import yaml;yaml.safe_load(open('.github/workflows/ci.yml'))"`.

**13. El contrato pide rechazar un destino no vacío y ningún test lo prueba**
- **Qué pasa:** la regla 7 del contrato y la línea 140 del plan lo exigen, pero `tests/backup_restore.bats` no lo comprueba.
- **Corrección:** en la Tarea 2, el ensayo intenta restaurar sobre un destino ya restaurado, verifica que `restore.py` y `restore_files.py` salen distinto de 0, e imprime `nonempty_rejected=1`, que se añade al `grep` de la objeción 6.

**14. Contradicciones menores**
- `deploy/README.md:13` manda ejecutar `config` con `-f compose.yaml` desde `deploy/`, lo que en realidad renderiza la receta. Corregir a `-f deploy/compose.yaml --env-file deploy/.env.example` desde la raíz del repo.
- `python3 -m py_compile scripts/*.py` deja `scripts/__pycache__`. Confirmar que está en `.gitignore`, o usar `PYTHONDONTWRITEBYTECODE=1 python3 -c "import py_compile,glob;[py_compile.compile(f,doraise=True) for f in glob.glob('scripts/*.py')]"`.

PLAN_LISTO
