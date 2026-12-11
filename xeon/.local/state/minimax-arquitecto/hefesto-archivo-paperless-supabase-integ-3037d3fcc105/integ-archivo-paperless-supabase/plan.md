# Plan: integración del kit `hefesto-archivo-paperless-supabase` (grupo A del traspaso de MVP a Hefesto)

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
.githooks/strix-guard.sha256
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
ops/preflight.sh
ops/preflight.sql
scripts/backup.py
scripts/check_backup.py
scripts/configure.py
scripts/coolify-check.sh
scripts/respaldo_contrato.py
scripts/restore.py
scripts/restore_db.py
scripts/restore_files.py
templates/levantamiento.md
templates/registro-lote.csv
tests/ayudante.bash
tests/backup_restore.bats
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-archivo-paperless-supabase -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-archivo-paperless-supabase 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-archivo-paperless-supabase 2 '/home/cesar/bin/carga-segura ensayo-hefesto-archivo-paperless-supabase -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-archivo-paperless-supabase 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-archivo-paperless-supabase 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-archivo-paperless-supabase 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-archivo-paperless-supabase final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-archivo-paperless-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-archivo-paperless-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `43aa7455e46a62e390111ea420a0a96ef58dcefc886de57dfc5f49af48005bfe`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

La revisión encontró 11 objeciones. Las tres más graves: el ensayo podría vaciar los volúmenes reales de producción, la CI dejaría de pasar después de la Tarea 1, y el ensayo tal como está redactado no puede pasar contra el código real.

1. **Riesgo de borrar volúmenes reales (Tarea 2).** `compose.yaml:83-92` da a los volúmenes nombres fijos: `${VOLUME_PREFIX:-hefesto-archivo}-data`, `-media`, etc. Si el `.env` sintético no define `VOLUME_PREFIX`, el ensayo usa `hefesto-archivo-*`, los mismos volúmenes de un despliegue real en el host. El paso "vacía los volúmenes" los borraría, y lo mismo haría `down -v` en el `trap`. El nombre del proyecto saldría del directorio temporal.
   **Corrección:** el `.env` sintético debe fijar `COMPOSE_PROJECT_NAME=ensayo-archivo-$$` y `VOLUME_PREFIX=ensayo-archivo-$$`. El script aborta si `VOLUME_PREFIX` no empieza por `ensayo-`. El `trap` hace `docker compose down -v --remove-orphans` solo dentro de ese proyecto.

2. **La CI se rompe con la Tarea 1 (Tareas 1 y 4).** Hoy `deploy/.env.example:3-15` trae valores. El test 2 de `receta.bats` obliga a dejarlos vacíos. Pero el paso de CI `.github/workflows/ci.yml:70-71` (`docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet`) usa la plantilla tal cual, sin marcador. Con `POSTGRES_HOST=` vacío, `${POSTGRES_HOST:?...}` falla y el job se cae. La Tarea 4 prohíbe tocar ese paso. La verificación local de la Tarea 1 sí usa `__PLACEHOLDER__`, así que pasa en local y falla en GitHub.
   **Corrección:** autorizar en la Tarea 4 un único cambio en ese paso: el render usa la plantilla con el `sed` que cambia los vacíos por `__PLACEHOLDER__`, igual que en `ci.yml:53-54`. La verificación de la Tarea 4 debe reproducir ese paso tal como quede en el YAML.

3. **"Borra la tabla" no alcanza (Tarea 2).** `scripts/restore_db.py:42-46` aborta con código 5 si queda cualquier tabla en `public`. Paperless crea decenas de tablas al migrar. Borrar solo la tabla testigo hace que la restauración falle siempre.
   **Corrección:** como superusuario, `DROP SCHEMA public CASCADE; CREATE SCHEMA public AUTHORIZATION paperless_app;`, y luego medir `tables_after_drop` con `SELECT count(*) FROM pg_tables WHERE schemaname='public'`. El esquema debe existir: `restore_db.py:51` omite la entrada SCHEMA public del volcado.

4. **"Usa el rol que fija el compose" no apunta a nada.** El compose no fija ningún rol (`POSTGRES_USERNAME` es una variable). Lo fija `ops/preflight.sql:6`: `current_user` debe ser `paperless_app`. Además, `preflight.sql:7-11` exige permiso CREATE sobre `public` y que todas las tablas sean de `paperless_app`. En PostgreSQL 17 ese permiso no viene concedido por defecto.
   **Corrección:** la base efímera crea el rol `paperless_app` con contraseña sintética, y le da la propiedad de `public` o `GRANT USAGE, CREATE`. La fila testigo se siembra conectado como `paperless_app`, nunca como `postgres`. `DB_NAME` debe ser `postgres`, porque `restore_db.py:60` lo tiene fijo (`--dbname=postgres`).

5. **No se dice cómo los servicios llegan a la base.** `preflight`, `dbtools` y `app` se conectan a `POSTGRES_HOST` dentro de la red del proyecto. Un contenedor suelto no está en esa red, y con `verify-full` el nombre de host debe coincidir con el SAN.
   **Corrección:** en la copia temporal, escribir un `compose.override.yaml` con un servicio `db` (`postgres:17-alpine` con el mismo digest de `compose.yaml:11`) en las redes `default` y `backend`. `docker compose` lo carga solo, así que `backup.py` y `restore_*.py` lo ven sin modificarse.
   - Datos de conexión: `POSTGRES_HOST=db`, certificado de servidor con `SAN=DNS:db`, `certs/ca.crt` en la copia temporal y `DB_SSLMODE=verify-full`, que es el valor del kit (`compose.yaml:7`).
   - La clave del servidor debe ser de uid 70 con permisos 0600, o Postgres no arranca con TLS.
   - Quitar el "si el kit exige TLS": lo exige.

6. **El testigo de `consume` desaparece antes del respaldo.** Paperless procesa todo archivo que cae en `/usr/src/paperless/consume` y lo saca de ahí mientras `app` está en marcha. Y `backup.py:34-36` exige que `app` y `broker` estén en marcha. El testigo no llega al respaldo y el ensayo falla, o peor, se "arregla" relajando la comparación.
   **Corrección:** sembrar en `consume` un archivo que el consumidor ignore (por ejemplo `consume/._ensayo-testigo`, que cae en los patrones de ignorar por defecto de Paperless; confirmarlo en la doc de 3.3.1). Los otros cuatro volúmenes (`data`, `media`, `export` y `broker:/data`) llevan un archivo testigo normal.

7. **La comparación final es ambigua.** "restored_files=<n>" no dice qué se cuenta. `data` y `broker` ya traen archivos propios (índice, `dump.rdb`), así que contar archivos no prueba nada.
   **Corrección:** `restored_files=5 (data media consume export broker)`, y salir con 0 solo si cada testigo existe y su sha256 coincide con el sembrado. Vaciar los volúmenes con `find <ruta> -mindepth 1 -delete`, como exige `restore_files.py:55-58`, y no con `rm *`, que deja los archivos ocultos.

8. **Falta orden y espera en el ensayo.** Si `backup.py` para `app` en plena migración, el volcado sale incompleto. Además, `backup.py:63-65` vuelve a arrancar `app` y `broker` en el `finally`, y `restore_files.py:51-53` aborta si siguen arriba.
   **Corrección:** fijar la secuencia:
   1. `docker compose up -d --wait app`, que espera el healthcheck.
   2. Sembrar los testigos.
   3. `backup.py`.
   4. `check_backup.py <dir>` y exigir salida 0.
   5. `docker compose stop app broker`.
   6. Borrar el esquema y vaciar los volúmenes.
   7. `restore.py <dir> --confirmar CONFIRMAR_RESTAURACION`.
   8. Comparar.

9. **Receptor age heredado del entorno.** `respaldo_contrato.py:61-67` lee `AGE_RECIPIENT` o `SOPS_AGE_RECIPIENT`. Si el shell del host exporta uno, el ensayo cifra con esa clave real, o falla con código 5 si falta `age`.
   **Corrección:** `unset AGE_RECIPIENT SOPS_AGE_RECIPIENT` al inicio. Si `age-keygen` existe, generar una clave desechable en el directorio temporal, como hace `tests/ayudante.bash:40-57`, y comprobar que aparece `env.age`.

10. **El catálogo choca con sus claves actuales y el test pasa sin cambios (Tarea 3).** `catalogo.yaml:3-8` ya tiene `estado: pendiente_despliegue`, `url: null`, `recipe:` y `coolify.verificado`.
    - El test busca `estado:` y `url:` en cualquier parte, así que ya pasan hoy.
    - Pide `^receta:`, que no existe, cuando la regla es "conserva las claves".
    - Añadir `despliegue.estado: no-desplegado` deja dos estados contradictorios.

    **Corrección:**
    - Mantener `recipe:` y que el test busque `^recipe:`, o decidir explícitamente renombrarla.
    - Decir qué pasa con `estado:` y `coolify:` de la raíz: mover su contenido bajo `despliegue:` o dejarlos sin duplicar.
    - Reescribir el test con anclas de anidamiento, por ejemplo con `python3 -c 'import yaml…'`, comprobando `d["despliegue"]["estado"]`, `d["respaldo"]["ensayo_resultado"]` y `d["licencia"]`. Así no pasa con las claves de la raíz.
    - Licencias a verificar: Paperless-ngx GPL-3.0, Valkey BSD-3-Clause, PostgreSQL License; si no se pueden verificar, escribir `NO VERIFICADO`.

11. **Ambigüedades menores.**
    - (a) En la Tarea 1, `$TMP_ENV` va entre comillas simples dentro de `verificar.sh`. Si no se exporta antes, queda vacío y la verificación falla por motivo ajeno. Indicar `export TMP_ENV="$(mktemp)"`, generarlo y borrarlo después.
    - (b) `VALIDACION.txt` falta según el propio diagnóstico, pero la Tarea 2 dice "si existe". Decir si se crea o no.
    - (c) La Tarea 4 debe nombrar el único hueco real: `ci.yml:86-89` corre shellcheck y `bash -n` solo sobre `scripts/`, no sobre `tests/*.sh`. Lo demás ya existe y no debe tocarse.
    - (d) Aclarar que el ensayo no debe llamarse `*.bats`, porque `ci.yml:101` corre `bats tests/` y la CI no debe ejecutar el ensayo.

Qué está bien: `/home/cesar/bin/carga-segura` existe, la forma (A) de `deploy/compose.yaml` coincide con el repo, y la expresión del test 3 de `receta.bats` capta bien las variables `${VAR:?}` del compose.

PLAN_LISTO
