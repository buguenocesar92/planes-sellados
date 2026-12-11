# Plan: integración del kit `hefesto-atencion-chatwoot-supabase` (grupo A del traspaso de MVP a Hefesto)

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
- workflows: `ci.yml ` · `.gitleaks.toml`: presente

Archivos versionados (sin .github, docs ni sql):
```
.env.example
.gitignore
.gitleaks.toml
README.md
catalogo.yaml
certs/README.md
compose.bootstrap.yaml
compose.yaml
deploy/.env.example
deploy/README.md
deploy/compose.yaml
ops/health.rb
ops/preflight.rb
ops/prepare.sh
ops/start.sh
scripts/backup.py
scripts/check-env.py
scripts/check_backup.py
scripts/configure.py
scripts/coolify-check.sh
scripts/health-check.sh
scripts/kit.json
scripts/restore.py
scripts/restore_db.py
templates/levantamiento.md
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-atencion-chatwoot-supabase -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-atencion-chatwoot-supabase 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-atencion-chatwoot-supabase 2 '/home/cesar/bin/carga-segura ensayo-hefesto-atencion-chatwoot-supabase -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-atencion-chatwoot-supabase 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-atencion-chatwoot-supabase 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-atencion-chatwoot-supabase 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-atencion-chatwoot-supabase final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-atencion-chatwoot-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-atencion-chatwoot-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `63761665d11056243c175619ad378fa4f570d17bc496001415ed14bce01729ba`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Lo crítico: tal como está escrita, la Tarea 2 no se puede ejecutar contra este kit. Además, la Tarea 3 choca con el `catalogo.yaml` actual y la Tarea 4 permite cambiar la versión de gitleaks que ya usa la CI. Hay 12 objeciones.

1. **El ensayo de la Tarea 2 no puede funcionar sin una decisión que el plan no toma.** `scripts/kit.json:10-19` hace que `backup.py` exija `web`, `worker` y `redis` en marcha (`scripts/backup.py:73-78`). `web` y `worker` arrancan con `ops/start.sh:3`, que corre `preflight.rb --ready`. Ese preflight exige varias cosas:
   - `SUPABASE_DEDICATED_CONFIRMED=true` y `SUPABASE_DATA_API_DISABLED=true` (`ops/preflight.rb:2-3`).
   - El rol `chatwoot_app` (`:17`).
   - Las extensiones `pg_stat_statements pg_trgm pgcrypto plpgsql vector` (`:18-20`). La imagen `postgres:17-alpine` no trae `vector`.
   - Las tablas de Chatwoot ya migradas (`:31`), es decir, correr antes `prepare` → `db:chatwoot_prepare` (`ops/prepare.sh:4`).

   La frase «deja en marcha solo los servicios que el kit exige» deja al implementador sin criterio.
   **Corrección:** elegir y escribir una de estas dos opciones.
   - (a) **Ensayo real.** Imagen `pgvector/pgvector:pg17` fijada por digest. Inicialización que cree el rol `chatwoot_app` con contraseña sintética, las cinco extensiones y `GRANT USAGE, CREATE ON SCHEMA public`. `.env` sintético con `SUPABASE_*=true`. Luego `docker compose --profile setup run --rm prepare` y `up -d redis web worker`, esperando `healthy` (`start_period 180s`, `compose.yaml:73`). Hay que confirmar antes que cabe en el cupo de `carga-segura`.
   - (b) **Ensayo parcial.** Un `compose.override.yaml` solo dentro de la copia temporal, que cambie el `entrypoint` de `web` y `worker` a `sleep infinity` conservando imagen y volúmenes. La cabecera del script debe declararlo como límite: «no prueba el arranque de Chatwoot».

   En los dos casos hay que nombrar los archivos y comandos exactos.

2. **La red y el TLS de la base efímera no están definidos.** `dbtools` solo está en la red `default` (`compose.yaml:102`) y `web` en `default` y `backend`. El TLS es `verify-full` con la CA montada desde `./certs` (`compose.yaml:41,99,101`). Si la base corre en un «contenedor propio» suelto, no se alcanza por nombre y el SAN no coincide.
   **Corrección:** declarar la base como servicio `ensayo-db` en el override de la copia temporal, en la red `default`. Fijar `POSTGRES_HOST=ensayo-db` y generar el certificado de servidor con `subjectAltName=DNS:ensayo-db`. Escribir `ca.crt` en `certs/ca.crt` de la copia. La clave del servidor va fuera de `certs/` o con permisos `0600` y propietario `postgres`, porque si no Postgres no arranca con `ssl=on`.

3. **Los recursos no saldrían con el prefijo `ensayo-`.** `backup.py`, `restore.py` y `restore_db.py` invocan `docker compose` sin `-p` (`scripts/backup.py:34`, `scripts/restore.py:17`, `scripts/restore_db.py:33`). El nombre del proyecto saldría del directorio temporal, no de `ensayo-…-$$`, y los volúmenes `storage` y `redis` tomarían otro nombre.
   **Corrección:** exigir `export COMPOSE_PROJECT_NAME="ensayo-chatwoot-$$"` antes de cualquier llamada, y en el `trap`: `docker compose down -v --remove-orphans` sobre ese proyecto, más `rm -rf` de la copia temporal.

4. **«Borra la tabla» no basta: `restore_db.py` rechazaría la restauración.** El script exige que haya 0 tablas en `public` (`scripts/restore_db.py:108-112`). Con Chatwoot migrado hay cientos de tablas. Además omite el `SCHEMA public` del dump (`:116-118`), así que el esquema tiene que existir y ser escribible por `chatwoot_app`.
   **Corrección:**
   - Con la opción 1a: `DROP SCHEMA public CASCADE; CREATE SCHEMA public; GRANT USAGE, CREATE ON SCHEMA public TO chatwoot_app;` ejecutado como superusuario del contenedor efímero.
   - Con la opción 1b: borrar la única tabla testigo.

   `tables_after_drop` debe salir de `SELECT count(*) FROM pg_tables WHERE schemaname='public'`.

5. **Los volúmenes no quedan vacíos sin un paso explícito.** `restore.py:44-47` exige `/app/storage` y `/data` vacíos. Después del respaldo, `/data` de Redis contiene `dump.rdb` y lo que haya generado Chatwoot.
   **Corrección:** después de `backup.py` y antes de `restore.py`: `docker compose stop` y `docker compose rm -f web worker redis`, luego `docker volume rm "${COMPOSE_PROJECT_NAME}_storage" "${COMPOSE_PROJECT_NAME}_redis"`. Solo de ese proyecto.

6. **El criterio de aceptación de la Tarea 2 se puede falsear.** La verificación solo hace grep de `seeded_rows=1` y otras líneas; un `echo` fijo pasa. El conteo `grep -cE "scripts/(backup|check_backup|restore)\.py" ≥ 3` se satisface con comentarios. Además `restored_files` no se comprueba.
   **Corrección:**
   - Cada valor impreso debe venir de una consulta real: `psql -Atc` vía `dbtools` y `find … -type f | wc -l` dentro de los volúmenes. El valor se compara con lo esperado y si no coincide se sale con 1.
   - Comprobar también el contenido del archivo testigo con `sha256sum`.
   - Añadir a la verificación: `grep -q 'restored_files=2 (storage redis)'` sobre la salida.
   - En `restore.py` y `check_backup.py`, comprobar con `grep -E '^[^#]*python3 .*scripts/…'` que haya llamadas reales y no solo menciones.
   - Hacer que verificar.sh guarde la salida del ensayo en un archivo, porque si no ningún revisor ve las líneas.

7. **El nivel de shellcheck del plan es más laxo que el de la CI.** El plan verifica con `shellcheck -S warning` y la CI corre `shellcheck -S style -x` sobre `tests/*.sh` (`.github/workflows/ci.yml:19-20`). El ensayo puede pasar la verificación local y romper la CI.
   **Corrección:** verificar con `shellcheck -S style -x tests/ensayo-restauracion.sh`.

8. **La Tarea 3 contradice el catálogo actual.**
   - El test exige `'^receta:'`, pero el catálogo usa `recipe:` (`catalogo.yaml:26`). El test falla o empuja a duplicar la clave, cuando el propio plan prohíbe tocar claves.
   - El catálogo ya tiene `respaldo.ultimo_ensayo.resultado` (`:49-51`), y además afirma un ensayo que nunca se versionó.
   - Ya tiene `despliegue.coolify.verificado: true` con fecha y detalle (`:31-36`). El plan manda añadir otro `verificado` como string con un texto distinto, lo que deja dos fuentes contradictorias.

   **Corrección:**
   - En el test, `'^(receta|recipe):'`.
   - Sustituir el valor de `respaldo.ultimo_ensayo.resultado` por las líneas reales del ensayo y añadir `respaldo.ultimo_ensayo.script: tests/ensayo-restauracion.sh`, en vez de crear `ensayo_resultado`.
   - En el test, `'(ensayo_resultado|ultimo_ensayo):'`.
   - No tocar `despliegue`, porque ya cumple.

9. **`$TMP_ENV` no queda definido en la verificación de la Tarea 1.** La cadena entre comillas simples usa `"$TMP_ENV"` sin crearlo dentro del comando que ejecuta verificar.sh.
   **Corrección:** comando literal:
   `'set -e; TMP_ENV=$(mktemp); trap "rm -f $TMP_ENV" EXIT; sed -E "s/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$TMP_ENV"; bats tests/receta.bats; docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'`.

10. **La verificación final no corre la suite existente.** `tests/backup_restore.bats` y `tests/env_example.bats` existen y la CI corre `bats tests/` (`ci.yml:38`). Si se toca `backup.py` o `restore.py`, se puede romper `backup_restore.bats` sin que la verificación lo detecte.
    **Corrección:** cambiar la verificación final a `bats tests/ && python3 -m py_compile scripts/*.py`.

11. **La Tarea 4 permite cambiar la versión de gitleaks.** La CI ya tiene `permissions: contents: read`, shellcheck, el render de la receta, `bats tests/` y gitleaks v8.21.2 (`ci.yml:7-8,17-41`). Pedir «gitleaks 8.18.4» invita a bajar la versión o a duplicar el paso. Solo falta `bash -n`.
    **Corrección:** limitar la Tarea 4 a añadir `bash -n` sobre `tests/*.sh` y escribir «no cambiar la versión de gitleaks». Para la verificación local, comprobar `command -v gitleaks`. Si no existe, usar la misma imagen de la CI solo si hay `## Docker permitido` para esto, que hoy no lo cubre.

12. **El `.env` sintético no cubre el contrato de `check-env.py`.** `kit.json:97-114` declara también `DB_HOST`, `DB_PASSWORD` y una longitud mínima de 32 para los secretos.
    **Corrección:** generar todas las `env_requeridas` con `openssl rand -hex 32`, `POSTGRES_USERNAME=chatwoot_app` y `CHAT_HOST=ensayo.invalid`, y no imprimir nunca el `.env`.

PLAN_LISTO
