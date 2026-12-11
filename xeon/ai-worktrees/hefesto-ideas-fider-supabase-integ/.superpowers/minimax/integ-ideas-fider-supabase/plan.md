# Plan: integración del kit `hefesto-ideas-fider-supabase` (grupo A del traspaso de MVP a Hefesto)

## Datos de cliente: no

Contexto: plan de transferencia `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, sección «Grupo A».
El kit despliega software de terceros sin modificarlo. Este plan lo deja en el estado de cierre del grupo A: receta única,
contrato de respaldo **probado**, secretos limpios, entrada de catálogo y CI. Base de la rama: `hefesto/main`.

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

## Diagnóstico (medido el 6-dic sobre `hefesto/main`)

- compose en la raíz: `compose.yaml`
- `deploy/compose.yaml`: FALTA · `deploy/.env.example`: FALTA · `deploy/README.md`: FALTA
- `catalogo.yaml`: FALTA · `VALIDACION.txt`: FALTA
- `scripts/backup.py`: presente · `scripts/restore.py`: FALTA · `scripts/check_backup.py`: FALTA
- `tests/receta.bats`: FALTA · `tests/ensayo-restauracion.sh`: FALTA
- workflows: `` · `.gitleaks.toml`: FALTA

Archivos versionados (sin .github, docs ni sql):
```
.env.example
.gitignore
README.md
certs/README.md
compose.bootstrap.yaml
compose.yaml
ops/preflight.sh
ops/preflight.sql
ops/production.sql
ops/start.sh
scripts/backup.py
scripts/configure.py
scripts/coolify-check.sh
scripts/restore_db.py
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-ideas-fider-supabase -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-ideas-fider-supabase 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-ideas-fider-supabase 2 '/home/cesar/bin/carga-segura ensayo-hefesto-ideas-fider-supabase -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-ideas-fider-supabase 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-ideas-fider-supabase 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-ideas-fider-supabase 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-ideas-fider-supabase final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-ideas-fider-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-ideas-fider-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `080bf5e13582e704357bcd8c6f365bf496b215168f41cc28c7a9c2a1316d75c2`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Contrasté el plan con `compose.yaml`, `scripts/backup.py`, `scripts/restore_db.py`, `ops/*.sh|sql`, `sql/01-supabase-app.sql`, `.gitignore` y `README.md` del worktree. Encontré 14 objeciones.

1. **`scripts/restore.py` y `scripts/check_backup.py` no existen; existe `scripts/restore_db.py`.** El Diagnóstico (plan.md:28) marca restore.py como FALTA. Aun así, la Tarea 2 (plan.md:111) dice tocar los scripts «solo si un defecto real impide el contrato». Su verificación (plan.md:132) exige además ≥3 coincidencias de `scripts/(backup|check_backup|restore)\.py`, y `restore_db.py` no cumple esa expresión. El implementador no sabe si debe crear, renombrar o envolver.
   **Corrección:** decirlo de forma explícita. Crear `scripts/check_backup.py` (salidas 0/1/2/4) y `scripts/restore.py` como envoltorio delgado de `restore_db.py`, o renombrar este último y actualizar `docs/` y `README.md`. En cualquier caso, `restore.py` debe exigir `--confirmar CONFIRMAR_RESTAURACION`, exigir destino vacío y dejar `restore-report.json`.

2. **El contrato contradice lo que hace `backup.py`, y el plan no decide cómo resolverlo.**
   - `scripts/backup.py:11` copia `.env` en claro dentro del respaldo y solo avisa «cifrar antes de transferir». Eso viola «el `.env` nunca sale en claro» (plan.md:114). El kit no usa age y el plan solo dice «si el kit usa age».
   - El manifest usa `product` y `version` y no trae `base` ni `software` (`backup.py:15`). `restore_db.py:8-9` valida justamente `product`. Cambiar las claves rompe la restauración.
   **Corrección:** fijar el formato. Por ejemplo: `.env` cifrado con `age -r $AGE_RECIPIENT` y, si falta el destinatario, abortar. Añadir `software`, `base` y `sha256`, conservando `product` y `version` por compatibilidad con `restore_db.py`. Y nombrar el código de salida 4 de `check_backup.py` para el caso de un `.env` en claro.

3. **Hay un defecto real que el plan no menciona: la restauración escribe en otra base.** `restore_db.py:16` comprueba que `public` esté vacío usando `PGDATABASE`, que es `DB_NAME`. Pero `restore_db.py:25` restaura con `--dbname=postgres` fijo. En Coolify, `DB_NAME=mvp_<slug>` (README.md:23), así que la restauración cae en otra base mientras la comprobación de vacío mira la correcta.
   **Corrección:** quitar `--dbname=postgres` para que use `PGDATABASE`. Además, el ensayo debe usar `DB_NAME=ensayo_ideas`, distinto de `postgres`, para que este defecto rompa el ensayo.

4. **Una base efímera `postgres:17-alpine` no pasa el SQL del kit.**
   - `sql/01-supabase-app.sql:15-18` hace `REVOKE` sobre los roles `anon` y `authenticated`, que no existen en un Postgres normal.
   - `sql/01-supabase-app.sql:11,13` fija la base `postgres`.
   - `preflight.sql:4-13` exige `pg_trgm` en el esquema `extensions`, el rol `fider_app` y `CREATE` sobre `public`. Sin ese permiso, `pg_restore` como `fider_app` falla en PG17.
   **Corrección:** listar el arranque exacto del ensayo, ejecutado como superusuario del contenedor: crear los roles `anon` y `authenticated` NOLOGIN, la base `$DB_NAME` y aplicar `sql/01-supabase-app.sql` con `postgres` sustituido por `$DB_NAME` vía `sed` en la copia temporal. Luego `ALTER ROLE fider_app PASSWORD` con una clave hexadecimal; `start.sh:6` exige hexadecimal.

5. **«Borra la tabla» (plan.md:125) deja `tables_after_drop≠0`.** `restore_db.py:17` exige 0 tablas en `public`. Si el esquema viene de `fider migrate`, hay decenas de tablas. A la vez, `restore_db.py:21` omite la entrada que crea el esquema `public`, así que el esquema tiene que seguir existiendo.
   **Corrección:** «borra todas las tablas de `public` sin borrar el esquema» (por ejemplo, `DROP OWNED BY fider_app` como superusuario y luego volver a dar los permisos, o un `DO` que haga `DROP TABLE ... CASCADE` sobre `pg_tables`). Después, `tables_after_drop` = `count(*)` de `pg_tables` con `schemaname='public'`.

6. **La regla de base sintética no aplica a este kit.** Fider crea su esquema sin asistente: `ops/start.sh:19` ejecuta `./fider migrate`.
   **Corrección:** el ensayo corre `docker compose run --rm --no-deps --entrypoint /app/fider app migrate`. Con eso la fila testigo va en una tabla real, por ejemplo `tenants`. Así se prueba que el esquema real de Fider se restaura. Si no, declarar el límite en la cabecera.

7. **La red y los nombres de Compose no están resueltos.**
   - `backup.py` y `restore_db.py` ejecutan `docker compose` sin `-f` ni `-p` desde la raíz de la copia temporal. El proyecto tomará el nombre del directorio temporal, no `ensayo-…-$$`, y `dbtools` no llegará a un contenedor de base lanzado con `docker run` en otra red.
   **Corrección:** `export COMPOSE_PROJECT_NAME=ensayo-ideas-$$`. Levantar la base como servicio `db` en un `compose.override.yaml` dentro de la copia temporal (Compose lo lee solo), con `DB_HOST=db`. El `trap` debe hacer `docker compose down -v --remove-orphans`, además de `rm -rf` de la copia.
   - El certificado del servidor TLS debe llevar SAN `DNS:db`. `PGSSLROOTCERT` apunta a `/certs/ca.crt` (`compose.yaml:8`), así que la CA se escribe en `certs/ca.crt` de la copia temporal.

8. **«1 archivo por volumen respaldado» no tiene sentido aquí.** El kit usa `BLOB_STORAGE: sql` (`compose.yaml:37`) y no tiene volúmenes de datos.
   **Corrección:** la salida esperada es exactamente `restored_files=0 (ninguno: BLOB_STORAGE=sql)`, y la verificación la comprueba.

9. **La verificación de la Tarea 2 no comprueba la salida.** «Salida contiene…» (plan.md:131) no lo registra `verificar.sh`, que solo guarda el código de salida.
   **Corrección:** `bash -o pipefail -c '/home/cesar/bin/carga-segura … -- bash tests/ensayo-restauracion.sh | tee /tmp/ensayo-ideas.out && grep -qx seeded_rows=1 /tmp/ensayo-ideas.out && grep -qx tables_after_drop=0 /tmp/ensayo-ideas.out && grep -qx restored_rows=1 /tmp/ensayo-ideas.out'`. Además, el ensayo debe comparar el contenido de la fila testigo (un valor único `ensayo-$$`), no solo el conteo.

10. **La Tarea 1 está ambigua y su verificación no es reproducible.**
    - El kit no tiene forma A, B ni C, así que no hay «la que ya tenga». Hay que fijar la (A), que es la que el test codifica.
    - `$TMP_ENV` no se define dentro del comando registrado (plan.md:106).
    **Corrección:** meter todo en el comando: `bash -c 'T=$(mktemp); trap "rm -f $T" EXIT; sed -E "…" deploy/.env.example >"$T"; bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q'`.
    - Hay que añadir una prueba negativa: el render sin `--env-file` debe fallar por `DB_HOST:?`. Así se comprueba que `--env-file` llega al archivo incluido y que no se está leyendo un `.env` ajeno.
    - Con la forma (A), el directorio del proyecto pasa a ser `deploy/`, así que el `.env` se buscará en `deploy/.env`. `.gitignore:1` solo ignora `.env` de la raíz (la regla sin barra también cubre subdirectorios, pero conviene que el plan lo exija explícitamente), y `backup.py:11` copia `root/.env`. El `README` de `deploy` tiene que decir cuál es la fuente de verdad del `.env`.

11. **`deploy/.env.example` contra el `.env.example` raíz.** El `.env.example` raíz (líneas 1-13) tiene valores y el test de la Tarea 1 prohíbe valores solo en `deploy/`. El plan no dice si el raíz se conserva.
    **Corrección:** conservar el raíz sin cambios (no reescribir) y declarar en `deploy/.env.example` al menos `DB_HOST`, `DB_PASSWORD` y `JWT_SECRET` (los que detecta la expresión), más `DB_NAME`, `DB_SSLMODE` y `DB_SSLROOTCERT_QS` con comentario, porque Coolify los usa.

12. **El test de catálogo pasa con contenido falso** (plan.md:145). `licencia`, `estado:` y `url:` coinciden en cualquier parte del archivo, y `ensayo_resultado:` no valida su contenido.
    **Corrección:** `grep -qE '^[[:space:]]+ensayo_resultado:.*restored_rows=1'`, `grep -qE '^[[:space:]]+estado:[[:space:]]*no-desplegado'` y `grep -qE '^licencia:|^[[:space:]]+licencia:'`. Fijar también la licencia de Fider como `AGPL-3.0` solo si se verifica en el repo upstream; si no, `NO VERIFICADO`. Y el digest del catálogo debe ser igual al de `compose.yaml:24`, comprobado con un `grep -F` del sha256.

13. **La base de la rama es inconsistente.** El plan dice «Base de la rama: `hefesto/main`» y que el diagnóstico se midió sobre esa rama. El worktree está en `feature/integracion-ensayo-6dic`, con commits de Coolify (`4681574`, `2b66568`) que cambian `DB_NAME`, `DB_SSLMODE` y `DB_SSLROOTCERT_QS`.
    **Corrección:** el primer paso es confirmar `git merge-base --is-ancestor hefesto/main HEAD` y volver a medir el diagnóstico sobre el HEAD real. Si difieren, detenerse.

14. **CI (Tarea 4):** no hay `.github/workflows/`. Copiar el de gokapi puede arrastrar pasos que no corresponden a este kit (Python o volúmenes ajenos).
    **Corrección:** listar los pasos exactos: `bash -n` y `shellcheck tests/*.sh ops/*.sh scripts/*.sh`; `python3 -m py_compile scripts/*.py`; render de `deploy/compose.yaml` con la plantilla; `bats tests/receta.bats`; gitleaks 8.18.4 fijado por digest o sha; `permissions: contents: read`. Además, gitleaks contra `.env.example` raíz: sus valores `GENERAR_CON_SCRIPT` no deben añadirse a la allowlist sin antes comprobar que no disparan.

PLAN_LISTO
