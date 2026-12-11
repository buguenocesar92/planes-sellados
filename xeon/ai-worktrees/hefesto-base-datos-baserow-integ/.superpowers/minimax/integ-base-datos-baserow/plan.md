# Plan: integración del kit `hefesto-base-datos-baserow` (grupo A del traspaso de MVP a Hefesto)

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
- `deploy/compose.yaml`: FALTA · `deploy/.env.example`: FALTA · `deploy/README.md`: FALTA
- `catalogo.yaml`: FALTA · `VALIDACION.txt`: FALTA
- `scripts/backup.py`: FALTA · `scripts/restore.py`: FALTA · `scripts/check_backup.py`: FALTA
- `tests/receta.bats`: FALTA · `tests/ensayo-restauracion.sh`: FALTA
- workflows: `ci.yml n8n.yml ` · `.gitleaks.toml`: FALTA

Archivos versionados (sin .github, docs ni sql):
```
.env.example
.githooks/strix-guard.sha256
.gitignore
LICENCIAS.md
README.md
VERSION.md
compose.yaml
config/Caddyfile
ejemplos/registro-de-clientes-postgresql/README.md
ejemplos/registro-de-clientes-postgresql/clientes-ejemplo.csv
n8n/README.md
n8n/kit.json
n8n/test/workflows.test.mjs
n8n/workflows/fila-nueva.json
scripts/backup-baserow.sh
scripts/coolify-check.sh
scripts/restore-baserow.sh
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-base-datos-baserow -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-base-datos-baserow 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-base-datos-baserow 2 '/home/cesar/bin/carga-segura ensayo-hefesto-base-datos-baserow -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-base-datos-baserow 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-base-datos-baserow 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-base-datos-baserow 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-base-datos-baserow final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-base-datos-baserow final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-base-datos-baserow final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `90b58fb6e484d6e15e6d2c58483dcfd1e4bf24cc5023119bab872ecd19e539ac`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

El plan no se puede ejecutar tal como está. Su contrato de respaldo se basa en scripts Python que este kit no tiene, y varias de sus verificaciones o fallan siempre o pasan aunque el código esté mal.

1. **La Tarea 2 llama a scripts que no existen y exige un contrato que el kit no tiene.** El kit no tiene `scripts/backup.py`, `scripts/restore.py` ni `scripts/check_backup.py`. Tiene `scripts/backup-baserow.sh` y `scripts/restore-baserow.sh`. Su contrato es otro:
   - genera `MANIFIESTO.txt`, `SHA256SUMS` y el sello `RESPUALDO_COMPLETO` (`backup-baserow.sh:161-190`);
   - el restore pide `--force`, no `--confirmar`, y no deja `restore-report.json` (`restore-baserow.sh:35-45`).
   
   El plan dice a la vez «llama a `python3 scripts/backup.py`» y «no reescribirlos», así que el implementador va a inventar scripts Python o va a quedar bloqueado.
   - **Corrección:** reescribir el «Contrato común» para este kit. El ensayo llama a `bash scripts/backup-baserow.sh -d "$TMP/backups"` y a `bash scripts/restore-baserow.sh "<carpeta>"`.
   - Prohibir crear `backup.py`, `check_backup.py` y `restore.py`.
   - Dejar fuera de alcance `manifest.json`, los códigos de salida 2/4, `--confirmar` y `restore-report.json`, o declararlos como brecha en `catalogo.yaml`.
   - Prohibir expresamente corregir la errata `RESPUALDO_COMPLETO`: rompería los respaldos que ya existen.

2. **Las verificaciones de la Tarea 2 y la final fallan siempre.** `python3 -m py_compile scripts/*.py` falla cuando no hay `.py`, porque el glob queda literal y py_compile no encuentra el archivo. Además, `grep -cE "scripts/(backup|check_backup|restore)\.py" … -ge 3` no se puede cumplir sin crear los `.py` del punto 1.
   - **Corrección:** usar `bash -n tests/ensayo-restauracion.sh && shellcheck -S warning -x tests/ensayo-restauracion.sh scripts/*.sh && test "$(grep -cE 'scripts/(backup|restore)-baserow\.sh' tests/ensayo-restauracion.sh)" -ge 2`.
   - En la verificación final (línea 163), cambiar `python3 -m py_compile scripts/*.py` por `shellcheck -S warning -x scripts/*.sh tests/*.sh`.

3. **El ensayo no limpia sus recursos de Docker.** Los scripts del kit llaman `docker compose` sin `-p` (`backup-baserow.sh:120,137,150,194`; `restore-baserow.sh:106,113,147,156`). Sin nombre de proyecto fijo, el proyecto se llama como la carpeta temporal y el `trap` no puede encontrar los volúmenes.
   - **Corrección:** el ensayo hace `export COMPOSE_PROJECT_NAME="ensayo-baserow-$$"` antes de cualquier llamada.
   - El `trap` ejecuta `docker compose -p "$COMPOSE_PROJECT_NAME" --profile inbound-email down -v --remove-orphans` dentro de la copia y después `rm -rf` de la copia.

4. **«Borra la tabla» no alcanza para que el restore acepte el destino.**
   - `backup-baserow.sh:194` termina con `docker compose up -d` y levanta todo el stack. Con `MIGRATE_ON_STARTUP=true` (`compose.yaml:57`), el backend crea las tablas de Baserow en `public`.
   - `restore-baserow.sh:118-141` aborta si encuentra cualquier tabla en `public`.
   
   **Corrección**, con la secuencia explícita:
   1. `up -d db`.
   2. Sembrar la tabla `testigo` con 1 fila vía `psql` y 1 archivo en `media` con `docker compose run --rm --no-deps --user 0 --entrypoint sh backend -c 'echo x > /baserow/media/testigo.txt'`.
   3. Correr el backup.
   4. `docker compose down`, seguido de `docker volume rm "${COMPOSE_PROJECT_NAME}_pgdata" "${COMPOSE_PROJECT_NAME}_media"`.
   5. `up -d db` y esperar a `pg_isready`.
   6. Imprimir `tables_after_drop=` con el conteo real de tablas en `information_schema.tables` (esquema `public`).
   7. `down`, correr el restore, `up -d db`.
   8. Contar las filas de `testigo` y los archivos de `/baserow/media`.
   
   La línea queda fija como `restored_files=1 (media)`. pgdata no cuenta como volumen de archivos.

5. **Un ensayo con valores fijos pasaría la verificación.** `verificar.sh` guarda solo el código de salida. «La salida contiene seeded_rows=1…» no se comprueba de forma automática, así que un ensayo que imprima los valores con `echo` fijo pasa igual.
   - **Corrección:** exigir que cada valor salga de una consulta (`psql -tAc` o `find … | wc -l`) y que el script compare con `[ "$x" -eq 1 ] || exit 1`.
   - La verificación pasa a `… bash tests/ensayo-restauracion.sh | tee "$LOG"; rc=${PIPESTATUS[0]}; grep -qx 'seeded_rows=1' "$LOG" && grep -qx 'tables_after_drop=0' "$LOG" && grep -qx 'restored_rows=1' "$LOG" && grep -qx 'restored_files=1 (media)' "$LOG" && exit $rc`, con `LOG=$(mktemp)` definido dentro del mismo comando.

6. **Un fallo del restore puede quedar oculto.** `restore-baserow.sh:118-125` convierte cualquier error de `psql` en `ocupada=0` y sigue adelante. Es un defecto previo al plan, pero el ensayo debe exigir que el `restore-baserow.sh` termine en 0 por sí mismo, con `set -euo pipefail` sin `|| true`.
   - **Corrección:** añadirlo y dejar el fail-open anotado como brecha conocida en `catalogo.yaml` o en `deploy/README.md`, sin tocar el script.

7. **El comando de verificación de la Tarea 1 no define `TMP_ENV`.** El comando referencia `"$TMP_ENV"` pero no lo crea, y `verificar.sh` lo ejecuta en su propio shell.
   - **Corrección:** `TMP_ENV=$(mktemp); sed -E 's/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/' deploy/.env.example > "$TMP_ENV"; bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "$TMP_ENV"; exit $rc`.

8. **La Tarea 1 no elige la forma de la receta.** «Se conserva la que ya tenga el kit» no aplica: `deploy/` no existe. Además, la forma (B) no funcionaría: el `sed` usa `[A-Za-z0-9_.-]+`, que no incluye `/`, y no reescribiría `./config/Caddyfile` (`compose.yaml:94`).
   - **Corrección:** fijar la forma (A): `deploy/compose.yaml` con solo `include:` y `  - ../compose.yaml`.
   - Fijar que `deploy/.env.example` contenga exactamente `SECRET_KEY=`, `DATABASE_PASSWORD=` y `REDIS_PASSWORD=`. Son las únicas `${VAR:?}` de `compose.yaml:19-21,247,267`. Se pueden añadir otras variables, siempre vacías.

9. **El test de catálogo es demasiado débil.** `'licencia'`, `'estado:'` y `'url:'` aparecen en cualquier parte del archivo, y nada comprueba que `ensayo_resultado` traiga las líneas reales.
   - **Corrección:** `grep -qE '^[[:space:]]+ensayo_resultado:.*restored_rows=1' catalogo.yaml`, `grep -qE '^[[:space:]]+estado:[[:space:]]*no-desplegado' catalogo.yaml` y `grep -qE '^[[:space:]]+ensayo:[[:space:]]*tests/ensayo-restauracion\.sh' catalogo.yaml`.

10. **La licencia de Baserow tiene que quedar precisa en el catálogo.** La edición OSS es MIT, pero las imágenes `baserow/backend` y `baserow/web-frontend` incluyen código premium y enterprise con otra licencia, aunque esté desactivado con `BASEROW_OSS_ONLY=true` (`compose.yaml:70`).
    - **Corrección:** el catálogo registra «MIT (core); las imágenes incluyen código premium/enterprise bajo licencia propia de Baserow, desactivado por BASEROW_OSS_ONLY». Si no se puede contrastar con `LICENCIAS.md` o con el upstream, se escribe `NO VERIFICADO`.
    - Incluir también las licencias de los componentes `caddy:2.11.4`, `pgvector/pgvector:pg15`, `redis:6` y `bash:4.4`.

11. **La Tarea 4 no nombra el workflow y su alcance es ambiguo.** Hay dos workflows (`ci.yml` y `n8n.yml`), y `ci.yml` ya trae `permissions`, gitleaks 8.18.4 y `bats tests/` (`ci.yml:8-9,29,98,101`).
    - **Corrección:** el único archivo es `.github/workflows/ci.yml`.
    - Solo se añaden, como pasos del job `validacion`, (a) `shellcheck -S warning -x tests/*.sh` y `bash -n` sobre `tests/*.sh`, y (b) el render de `deploy/compose.yaml` con `deploy/.env.example` y placeholders, siguiendo el patrón de `ci.yml:53-67`.
    - No se toca `n8n.yml`.

12. **El ensayo descarga varios GB.** Por el `up -d` final del backup (`backup-baserow.sh:194`), arranca y descarga `baserow/backend`, `web-frontend`, `caddy`, `redis`, `pgvector` y `bash:4.4`. Puede chocar con el cupo de `carga-segura`, y el plan prohíbe subirlo.
    - **Corrección:** declarar en el plan que, si `carga-segura` aborta por cupo, la Tarea 2 queda «bloqueada por entorno». Se registra la salida real y no se reintenta con otro mecanismo.
    - El ensayo hace `docker compose pull db backend` antes de empezar, para que un fallo de red se distinga de un fallo del contrato.

13. **Riesgo previo de secretos (fuera del alcance, pero hay que avisarlo).** `backup-baserow.sh:138` y `restore-baserow.sh:118,147` pasan `-e PGPASSWORD="$DB_PASS"` en la línea de comandos de `docker`. La contraseña queda visible en `ps` del host.
    - **Corrección:** no arreglarlo en este plan, porque sería reescribir. Sí añadirlo a `## Fuera de alcance` como hallazgo pendiente y dejarlo indicado en `deploy/README.md`.

PLAN_LISTO
