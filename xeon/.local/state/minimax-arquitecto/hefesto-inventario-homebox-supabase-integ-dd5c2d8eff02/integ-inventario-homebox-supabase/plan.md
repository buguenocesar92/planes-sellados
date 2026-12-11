# Plan: integración del kit `hefesto-inventario-homebox-supabase` (grupo A del traspaso de MVP a Hefesto)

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
- `catalogo.yaml`: FALTA · `VALIDACION.txt`: presente
- `scripts/backup.py`: presente · `scripts/restore.py`: presente · `scripts/check_backup.py`: presente
- `tests/receta.bats`: FALTA · `tests/ensayo-restauracion.sh`: FALTA
- workflows: `` · `.gitleaks.toml`: FALTA

Archivos versionados (sin .github, docs ni sql):
```
.env.example
.gitignore
FUENTES.md
LICENSE-Homebox.txt
README.md
VALIDACION.txt
certs/LEEME.txt
compose.bootstrap.yaml
compose.yaml
ops/preflight.sh
ops/preflight.sql
ops/production.sql
ops/start.sh
plantillas/carga-manual.csv
plantillas/entrega-equipo.md
scripts/backup.py
scripts/check_backup.py
scripts/common.py
scripts/configure.py
scripts/coolify-check-supabase-pg-test.sh
scripts/coolify-check.sh
scripts/coolify-ops-test.sh
scripts/restore.py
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-inventario-homebox-supabase -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-inventario-homebox-supabase 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-inventario-homebox-supabase 2 '/home/cesar/bin/carga-segura ensayo-hefesto-inventario-homebox-supabase -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-inventario-homebox-supabase 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-inventario-homebox-supabase 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-inventario-homebox-supabase 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-inventario-homebox-supabase final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-inventario-homebox-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-inventario-homebox-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `43fb54ebe8dad19dcbc7197d8b906332ad212292da5f2e8776728823f3fd588f`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Contrasté el plan con `compose.yaml`, `scripts/*.py`, `ops/*`, `sql/01-admin.sql` y `docs/RESPALDOS.md`. No pude abrir las referencias de gokapi porque Bash no está disponible en esta sesión ni para los subagentes. Por eso la objeción 9 parte de lo que el propio plan dice de esa plantilla.

## Objeciones

1. **El contrato de respaldo que pide la Tarea 2 no es el que tiene este kit, y cumplirlo obligaría a reescribir los scripts.**
   - `scripts/restore.py:5` exige `--accept-restored-content`, no `--confirmar CONFIRMAR_RESTAURACION`. Además no genera `restore-report.json`.
   - `scripts/check_backup.py:1-3` sale con 1 ante cualquier fallo, porque `SystemExit(str)` termina con código 1. No tiene los códigos 2 y 4.
   - `scripts/common.py:4` incluye `.env` en `CONFIG`. `backup.py:18-19` copia ese archivo en claro a propósito, como avisa `docs/RESPALDOS.md:4`. Con la regla «4 = secreto en claro», todo respaldo válido fallaría.
   - El manifiesto usa `product/version/status` y `verify()` comprueba esas mismas claves y el conjunto exacto de sha256 (`common.py:19-20`). No hay campo `software` ni `base`.
   - Con «si algo falta, corrección mínima», el implementador reescribirá la interfaz y dejará `docs/RESPALDOS.md:12` y `README.md` desactualizados.
   - **Corrección:** cambiar el «Contrato común» por el contrato real del kit: `restore.py <dir> --accept-restored-content`, `check_backup.py` que sale 0 si el respaldo está íntegro y distinto de 0 si no, manifiesto `product/version/status/sha256` y `.env` incluido en claro como límite documentado. Prohibir de forma explícita que se cambien esa interfaz y `common.CONFIG`. Si César quiere cifrado con age, que sea una tarea aparte.

2. **Hay un defecto real en `restore.py` que el plan no ve.** `scripts/restore.py:20` fija `--dbname=postgres` y así pisa el `PGDATABASE=${DB_NAME}` que define `compose.yaml:83`. Pero el README (`README.md:33`) anuncia `DB_NAME` con valores como `mvp_inventario`. Con ese valor:
   - el recuento de tablas vacías (`restore.py:12`) se hace en `DB_NAME`;
   - la restauración se hace en `postgres`, o sea en otra base.

   **Corrección:**
   - Añadir a la Tarea 2: «quitar `--dbname=postgres` de `restore.py:20` para que pg_restore use `PGDATABASE`».
   - Hacer que el ensayo use `DB_NAME=ensayo_inventario`, distinto de `postgres`, para que el ensayo detecte el defecto, primero en rojo.
   - Aclarar en `sql/01-admin.sql:3`, sea en un comentario o en `deploy/README.md`, que `GRANT CONNECT ON DATABASE` va sobre la base de `DB_NAME`.

3. **La Tarea 2 no dice cómo llega la base efímera a la red del compose.** `PGPORT` está fijado en `'5432'` (`compose.yaml:18,82`), así que publicar la base en el host chocaría con el puerto. `backup.py` y `restore.py` llaman a `dc` solo con `-f compose.yaml` (`common.py:6`), así que tampoco cabe un override.
   **Corrección:** fijar el procedimiento:
   - la copia temporal va en un directorio `ensayo-homebox-$$`, así el proyecto de compose, `<proj>_default` y `<proj>_data` llevan el prefijo `ensayo-`;
   - arrancar la base con `docker run -d --name ensayo-homebox-db-$$`, sin publicar puertos y con la imagen `postgres:17-alpine@sha256:b0f9…` del compose (preflight exige PG16/17, `ops/preflight.sql:5`);
   - correr `docker compose -p <proj> run --rm permissions` para que se creen la red y el volumen;
   - conectar la base con `docker network connect --alias ensayo-db <proj>_default ensayo-homebox-db-$$`;
   - usar `DB_HOST=ensayo-db`, con ese nombre en el SAN del certificado;
   - en el `trap`: `docker compose -p <proj> down -v --remove-orphans`, luego `docker rm -f ensayo-homebox-db-$$` y por último borrar el directorio temporal.

4. **El rol y el TLS quedan ambiguos.**
   - `ops/preflight.sql:4` exige `current_user = 'homebox_app'` y CREATE sobre `public`.
   - Con `sslmode` no hay ambigüedad posible para este archivo: `backup.py:5-6` exige `certs/ca.crt` sea cual sea el modo (`common.py:4`).

   **Corrección:**
   - El ensayo aplica `sql/01-admin.sql` como superusuario, sustituyendo la clave por una sintética con `sed`, y añade el GRANT CONNECT sobre `DB_NAME`.
   - Usar `DB_SSLMODE=verify-full`, que es el camino de producción.
   - Generar la CA y el certificado con `openssl` (SAN `DNS:ensayo-db`) y copiar la CA a `certs/ca.crt` dentro de la copia temporal.
   - Arrancar Postgres con `-c ssl=on -c ssl_cert_file=… -c ssl_key_file=…`. La clave debe pertenecer al uid 70 de alpine y tener modo 0600.
   - El `.env` sintético no debe contener `REEMPLAZAR` (`preflight.sh:3`) ni `tudominio.cl` (`start.sh:3`).

5. **«Si la app no crea su base sin asistente web» no se puede decidir con lo que dice el plan.** Homebox no puede arrancar con el compose normal sobre una base vacía: `ops/production.sql:2-3` exige que exista `public.users` con al menos una fila. El arranque alternativo, `compose.bootstrap.yaml:6-7`, publica `127.0.0.1:8117`, que puede chocar con otro proceso del host.
   **Corrección:** decidirlo en el plan. Recomiendo una base sintética, sin arrancar `app` ni descargar su imagen:
   - tabla `public.ensayo_testigo(id int, valor text)` creada como `homebox_app`, con una fila de valor aleatorio;
   - archivo `/files/testigo.txt` con contenido aleatorio, creado con `docker compose -p <proj> run --rm -T filetools -c '…'`;
   - la cabecera del script declara el límite: no se ejerció el esquema real de Homebox.

   Para «borra la tabla», exigir que se borren **todas** las tablas de `public`, porque `restore.py:12-13` rechaza la restauración si queda cualquiera. Y que el ensayo compare el **valor** de la fila y el sha256 del archivo, no solo los conteos. Fijar la salida exacta `restored_files=1 (data)`.

6. **Falta la precondición de `backup.py` sobre los servicios.** `backup.py:7-8` aborta si hay en marcha algún servicio del proyecto distinto de `app`.
   **Corrección:** decir que la base efímera debe quedar **fuera** del proyecto compose (un `docker run` aparte, como en la objeción 3), que antes de `backup.py` no debe haber servicios del proyecto en marcha y que `restore.py` exige el proyecto completamente detenido (`restore.py:10`).

7. **La receta (A) rompe los scripts de respaldo y el plan no lo advierte.**
   - Si se despliega con `docker compose -f deploy/compose.yaml up`, el nombre de proyecto sale de `deploy/` y el `.env` se busca en `deploy/`.
   - `backup.py` y `restore.py` usan `--project-directory ROOT` (`common.py:6`) y exigen `ROOT/.env` (`backup.py:5`). Operarían sobre otro proyecto, con su propio volumen `<root>_data`, y respaldarían un volumen vacío.
   - En Coolify ocurre lo mismo, porque el proyecto lleva el nombre que asigna Coolify (`README.md:25`).

   **Corrección:**
   - Exigir en `deploy/README.md` que el despliegue manual se haga desde la raíz con `docker compose --project-directory . -f deploy/compose.yaml …` y el `.env` en la raíz.
   - Para Coolify, documentar que hay que exportar `COMPOSE_PROJECT_NAME=<nombre del proyecto en Coolify>` antes de `backup.py`/`restore.py`, o declararlo como límite pendiente.
   - Pedir que `deploy/README.md` remita a `docs/RESPALDOS.md` en vez de duplicarlo.

8. **El comando de verificación de la Tarea 1 no se puede ejecutar tal cual.** `$TMP_ENV` no se define en ninguna parte de la cadena que recibe `verificar.sh`.
   **Corrección:** poner el comando completo:
   ```
   'TMP_ENV=$(mktemp) && sed -E "s/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "$TMP_ENV"; exit $rc'
   ```
   Añadir además que, en este kit, la forma es **(A)** (hay `compose.yaml` en la raíz y no hay `deploy/`) y que `deploy/.env.example` debe declarar `APP_URL`, `DB_HOST` y `DB_PASSWORD`.

9. **La Tarea 4 copia a ciegas el workflow de gokapi.** El propio plan menciona un job `trivy`, que en gokapi apuntará a imágenes y rutas de gokapi. Este kit no tiene ningún workflow (`.github/workflows/*.yml` está vacío).
   **Corrección:** «copiar y **adaptar**: sustituir toda imagen o ruta de gokapi por las de `compose.yaml` (las dos imágenes con digest); el render usa `deploy/.env.example` con placeholders, como en la objeción 8; añadir `bash scripts/coolify-ops-test.sh` y `bash scripts/coolify-check-supabase-pg-test.sh` si corren sin red ni Docker». Comprobarlo después con `grep -ci gokapi .github/workflows/*.yml` → 0.

10. **El control estático de la Tarea 2 pasa aunque no se invoque nada.** `grep -cE "scripts/(backup|check_backup|restore)\.py" … -ge 3` se cumple con tres comentarios.
    **Corrección:** `test "$(grep -cE '^[^#]*python3 [^ ]*scripts/(backup|check_backup|restore)\.py' tests/ensayo-restauracion.sh)" -ge 3`. Añadir `! grep -nE '^[^#]*\b(pg_dump|pg_restore)\b' tests/ensayo-restauracion.sh`.

11. **La Tarea 3 pide un dato que el implementador no puede comprobar y no le da la fuente de los que sí puede.**
    - El campo `verificado` sobre Coolify no lo puede confirmar el implementador, porque tiene prohibido usar red o la API. El plan debe decir que ese texto es un dato aportado por el arquitecto.
    - Para la licencia: indicar que la fuente es `LICENSE-Homebox.txt` y `FUENTES.md` del propio repo.
    - El test `'licencia'` pasa con cualquier línea que contenga la palabra. Cambiarlo por `'^[[:space:]]*licencia:[[:space:]]*[^[:space:]]'`.

12. **El ensayo depende de la versión de Python del host.** `common.py:8` usa `hashlib.file_digest`, que necesita Python 3.11 o superior.
    **Corrección:** que el ensayo empiece con `python3 -c 'import sys; sys.exit(sys.version_info < (3,11))' || { echo "requiere Python >= 3.11"; exit 1; }`.

13. **Seguridad (es un riesgo, no un error del plan).** Por diseño, el respaldo guarda `.env` y la CA en claro (`common.py:4`, `backup.py:22`). El ensayo debe borrar `backups/` en el `trap`, aunque solo contenga secretos sintéticos, y no imprimir nunca el contenido del `.env` sintético.
    **Corrección:** que el catálogo, en `respaldo`, declare `cifrado: no (el .env viaja en claro; cifrar fuera del servidor, docs/RESPALDOS.md)`, para que el riesgo quede visible en el traspaso.

PLAN_LISTO
