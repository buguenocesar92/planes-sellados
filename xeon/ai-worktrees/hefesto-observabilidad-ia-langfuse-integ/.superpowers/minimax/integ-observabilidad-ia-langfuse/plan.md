# Plan: integración del kit `hefesto-observabilidad-ia-langfuse` (grupo A del traspaso de MVP a Hefesto)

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
- `scripts/backup.py`: FALTA · `scripts/restore.py`: FALTA · `scripts/check_backup.py`: FALTA
- `tests/receta.bats`: FALTA · `tests/ensayo-restauracion.sh`: FALTA
- workflows: `` · `.gitleaks.toml`: FALTA

Archivos versionados (sin .github, docs ni sql):
```
.env.example
.gitignore
LICENCIAS.md
README.md
VERSION.md
compose.yaml
config/README.md
ejemplos/01-INSTRUMENTACION-APLICACION-EXISTENTE.md
ejemplos/02-DIFY-LANGFUSE-NATIVO.md
scripts/backup-langfuse.sh
scripts/coolify-check.sh
scripts/restore-langfuse.sh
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-observabilidad-ia-langfuse -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-observabilidad-ia-langfuse 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-observabilidad-ia-langfuse 2 '/home/cesar/bin/carga-segura ensayo-hefesto-observabilidad-ia-langfuse -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-observabilidad-ia-langfuse 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-observabilidad-ia-langfuse 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-observabilidad-ia-langfuse 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-observabilidad-ia-langfuse final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-observabilidad-ia-langfuse final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-observabilidad-ia-langfuse final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `e5dfbdda18fbfd35a072e76b32a27f38ec7311284721c10e19a253d0234a9e00`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Leí el plan contra `compose.yaml`, `scripts/backup-langfuse.sh`, `scripts/restore-langfuse.sh`, `scripts/coolify-check.sh`, `.env.example` y `docs/05-RESPALDOS-Y-RESTAURACION.md`. Mi conclusión: el plan es la plantilla genérica de otros kits y no se adaptó a este. Las Tareas 2 y 4 no se pueden cumplir tal como están escritas.

## Objeciones

1. **La Tarea 2 llama a scripts que no existen** (plan:121, 128-130). El kit no tiene `scripts/backup.py`, `check_backup.py` ni `restore.py`; su contrato de respaldo está en `scripts/backup-langfuse.sh` y `scripts/restore-langfuse.sh`, como dice `docs/05-RESPALDOS-Y-RESTAURACION.md:7-8`. El plan pide a la vez «no reescribirlos» y un `grep` de `scripts/(backup|check_backup|restore)\.py` que dé ≥3. El implementador tendría que crear tres scripts Python nuevos (eso es reescribir) o dejar fallar la verificación.
   **Corrección:** que el ensayo llame a `bash scripts/backup-langfuse.sh --dir "$TMP/respaldos"` y a `bash scripts/restore-langfuse.sh "$TMP/respaldos/langfuse-*"`. Cambiar el grep a `grep -cE 'scripts/(backup|restore)-langfuse\.sh'` con un resultado ≥2. Quitar `python3 -m py_compile scripts/*.py` de las Tareas 2 y 4 y poner `bash -n scripts/*.sh && shellcheck -S warning scripts/*.sh`.

2. **El «contrato común» no corresponde a este kit** (plan:112-114). Este kit no tiene `manifest.json`, códigos de salida 0/1/2/4, `--confirmar CONFIRMAR_RESTAURACION` ni `restore-report.json`. Sus equivalentes son `MANIFESTO.sha256` y `MANIFESTO.estado`, el marcador `estado: completo` (backup:301-321, restore:110-116), y `--force` en lugar de una confirmación (restore:278). Con la regla de «corrección mínima», el implementador acabaría reimplementando el contrato entero.
   **Corrección:** fijar el contrato de este kit en el plan:
   - el `.env` no se respalda (docs/05:55);
   - se verifica el SHA-256 antes de escribir (restore:287);
   - se rechazan rutas `..` o absolutas en los tar (restore:145-163);
   - se rechaza un volumen ocupado sin `--force` (restore:168-192).
   Declarar fuera de alcance manifest.json, check_backup y restore-report.

3. **Hay un defecto real en `backup-langfuse.sh:219` que el diagnóstico no recoge.** La línea `[ -n "${valor}" ] && [ -n "${valor}" != "null" ] || valor="${por_defecto}"` tiene 4 argumentos en el segundo `[`, así que da error 2 y siempre se queda con el valor por defecto. Resultado: `pg_user=postgres` y `pg_db=langfuse` aunque el `.env` diga otra cosa. Con `.env.example:88` (`POSTGRES_USER=langfuse`) el rol `postgres` no existe y `pg_dump` falla. Con los valores por defecto del compose (`POSTGRES_DB` = `postgres`, compose:251) la base `langfuse` tampoco existe. `restore-langfuse.sh:88` está bien escrito, pero su valor por defecto `langfuse` tampoco coincide con el del compose (`postgres`).
   **Corrección:** añadir al plan una subtarea con test rojo:
   - cambiar la línea 219 a `[ "${valor}" != "null" ]`;
   - alinear los valores por defecto de `POSTGRES_DB` en backup:183 y restore:204 con `postgres`, como en compose:57 y 251;
   - escribir un test que ejecute `obtener_var_postgres` con un `.env` sintético con `POSTGRES_USER=otro` y exija `otro`.
   Con esto también hay que cambiar la cabecera de `## Archivos` de la Tarea 2: los `.sh` sí se tocan.

4. **El ensayo no fija el nombre del proyecto Compose.** Los scripts sacan el nombre de los volúmenes de `config --format json` (backup:126-132, restore:119-124). La regla «nombre con `ensayo-` y `$$`» (plan:62) solo se cumple si el `.env` sintético pone `COMPOSE_PROJECT_NAME=ensayo-langfuse-$$`; sin eso el nombre sale del directorio temporal. Además, el `trap` tiene que hacer `docker compose -p ensayo-langfuse-$$ down -v --remove-orphans`.
   **Corrección:** escribir ambas cosas de forma literal en la Tarea 2.

5. **El ensayo levanta y descarga todo Langfuse sin que el plan lo diga.** `backup-langfuse.sh:291` hace `compose up -d` de todos los servicios. Eso arranca `langfuse-web` y `langfuse-worker` (imágenes grandes que corren migraciones) y descarga `cgr.dev/chainguard/minio:latest`, que no está fijada (compose:205). Las migraciones de Prisma crean tablas en Postgres después del respaldo, y eso cambia lo que encuentra `pg_restore` sin `--clean` (restore:230): puede fallar o pasar según el orden de los pasos.
   **Corrección:** fijar la secuencia exacta:
   - `up -d postgres clickhouse minio redis`, nunca web ni worker antes del respaldo;
   - crear la fila testigo en una tabla sintética `ensayo_testigo`;
   - ejecutar el backup;
   - `compose stop langfuse-web langfuse-worker && compose rm -f langfuse-web langfuse-worker`;
   - `DROP SCHEMA public CASCADE; CREATE SCHEMA public;`, para que la base quede de verdad vacía y no solo sin la tabla testigo;
   - vaciar los volúmenes de clickhouse y minio y ejecutar el restore.
   Declarar en la cabecera del script que la base es sintética y que el ensayo descarga las imágenes de Langfuse.

6. **El restore no exige que Postgres esté vacío** (restore:197-236). Solo comprueba los volúmenes de ClickHouse y MinIO. El objetivo («restaurando sobre destino vacío», plan:48-49) no queda probado para Postgres.
   **Corrección:** que el ensayo imprima `tables_after_drop=0` con `SELECT count(*) FROM information_schema.tables WHERE table_schema='public'` justo antes del restore. Que el plan declare la falta de esa comprobación como límite conocido, o que añada una mínima en restore (fallar si esa cuenta es mayor que 0 sin `--force`) con su test.

7. **La verificación de la Tarea 2 no comprueba la salida.** `verificar.sh` guarda el código de salida, no el contenido. «La salida contiene seeded_rows=1…» (plan:128-129) no lo vigila nadie, y `restored_files` ni siquiera se comprueba.
   **Corrección:** `... -- bash tests/ensayo-restauracion.sh | tee /tmp/ensayo-$$.log && grep -qx 'seeded_rows=1' /tmp/ensayo-$$.log && grep -qx 'tables_after_drop=0' … && grep -qx 'restored_rows=1' … && grep -qxE 'restored_files=2 \(clickhouse,minio\)' …`, con `set -o pipefail`.

8. **`$TMP_ENV` de la Tarea 1 no está definido en el comando** (plan:102-104). El comando que se pasa a `verificar.sh` usa `"$TMP_ENV"` sin crearlo antes, y el implementador lo improvisará.
   **Corrección:** poner un comando completo: `'T=$(mktemp) && sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$T" && bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q; r=$?; rm -f "$T"; exit $r'`. Añadir además `bash scripts/coolify-check.sh` y `COOLIFY_CHECK_TARGETS="deploy/compose.yaml|"` para no romper el contrato de Coolify (coolify-check.sh:31-37).

9. **Hay dos plantillas `.env.example` que pueden divergir.** La raíz ya tiene `.env.example` con valores de ejemplo y `COMPOSE_PROJECT_NAME=langfuse`, que la propia plantilla advierte no definir en Coolify (`.env.example:42-44`). La Tarea 1 crea `deploy/.env.example` con solo nombres. Un test de la Tarea 1 debe garantizar que `deploy/.env.example` no declara `COMPOSE_PROJECT_NAME`, y que todas sus variables existen también en la raíz.
   **Corrección:** añadir esos dos tests a `receta.bats`. En `deploy/README.md`, remitir a `docs/05-RESPALDOS-Y-RESTAURACION.md` en lugar de duplicarlo.

10. **El test del catálogo pasa aunque el catálogo esté mal** (plan:142-146). `licencia`, `estado:`, `url:` y `ensayo_resultado:` se buscan sin anclar y en cualquier parte del archivo, y nada compara `ensayo_resultado` con la salida real del ensayo.
    **Corrección:**
    - usar `yq -e '.software and .licencia and .receta and .respaldo.ensayo == "tests/ensayo-restauracion.sh" and .despliegue.estado == "no-desplegado" and .despliegue.url == null'`, o greps anclados con sangría (`^  estado: no-desplegado$`);
    - añadir `grep -q 'seeded_rows=1.*restored_rows=1' catalogo.yaml`;
    - fijar la versión real: Langfuse v4.63.0 (compose:4, backup:312), licencia a verificar en `docs/10-LICENCIAS-Y-FUENTES.md`;
    - declarar que la imagen de MinIO no tiene digest (compose:202-205) en lugar de inventarlo.

11. **Tarea 4: copiar el workflow de gokapi a ciegas no sirve.** El diagnóstico confirma que no hay workflows. El de gokapi probablemente compila scripts Python y valida claves propias de ese kit (inferido, no lo vi: no pude ejecutar `git show`). Además prohíbe tocar «el job `trivy`», que puede no existir.
    **Corrección:** listar los pasos exactos del workflow nuevo:
    - `bash -n` y `shellcheck -S warning` sobre `scripts/*.sh tests/*.sh`;
    - `bats tests/receta.bats`;
    - `bash scripts/coolify-check.sh` (necesita `jq` y docker compose en el runner);
    - el render de `deploy/compose.yaml` con la plantilla;
    - gitleaks 8.18.4;
    - `permissions: contents: read`.
    Y quitar `py_compile`.

12. **gitleaks puede marcar los valores falsos de `.env.example` de la raíz.** `ENCRYPTION_KEY=CAMBIAR-clave-falsa-…` y los `*_SECRET_ACCESS_KEY` (`.env.example:104`, `139`, `142`) podrían dispararlo. El plan solo permite «`[allowlist]` si hace falta», sin acotarlo.
    **Corrección:** si dispara, el allowlist será por `regexes = ['''CAMBIAR-''']` y nunca por ruta, para no apagar el escaneo del archivo entero (y así cumplir la regla de plan:167).

13. **Cabecera de `## Docker permitido`.** Debe añadir de forma explícita que el ensayo solo puede tocar recursos con la etiqueta o el prefijo `ensayo-langfuse-$$`. Los scripts del kit tienen una ruta de error que ejecuta `compose up -d` (backup:284), y eso solo es seguro si el proyecto está fijado (ver objeción 4).
    **Corrección:** la misma de la 4, citada también en esta sección.

PLAN_LISTO
