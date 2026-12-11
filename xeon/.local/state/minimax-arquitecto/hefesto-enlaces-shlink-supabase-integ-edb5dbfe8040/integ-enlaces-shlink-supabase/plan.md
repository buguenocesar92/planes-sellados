# Plan: integración del kit `hefesto-enlaces-shlink-supabase` (grupo A del traspaso de MVP a Hefesto)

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
.dockerignore
.gitignore
Dockerfile
README.md
certs/README.md
compose.bootstrap.yaml
compose.yaml
ops/check-config.php
ops/preflight.sh
ops/preflight.sql
ops/start.sh
ops/zz-hefesto.global.php
scripts/backup.py
scripts/campaign_url.py
scripts/configure.py
scripts/coolify-check.sh
scripts/restore_db.py
scripts/test-coolify-check-binds.sh
templates/campanas.csv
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-enlaces-shlink-supabase -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-enlaces-shlink-supabase 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-enlaces-shlink-supabase 2 '/home/cesar/bin/carga-segura ensayo-hefesto-enlaces-shlink-supabase -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-enlaces-shlink-supabase 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-enlaces-shlink-supabase 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-enlaces-shlink-supabase 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-enlaces-shlink-supabase final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-enlaces-shlink-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-enlaces-shlink-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `d350969823312eada13517f7fc6a9c2b24464fbb977821387ba9aea8771f4d44`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Revisé el plan contra el código real del kit: `compose.yaml`, `scripts/backup.py`, `scripts/restore_db.py`, `ops/*`, `sql/01-supabase-app.sql`, `scripts/coolify-check.sh` y `README.md`. No pude listar `.github/` porque el hook de entorno bloquea Glob sobre ese patrón. Tampoco pude comprobar que la rama `feature/integracion-ensayo-6dic` parta de `hefesto/main`, porque no tengo Bash.

## Objeciones

1. **El plan exige un `scripts/restore.py` que no existe; el kit trae `scripts/restore_db.py`.** El plan habla de `restore.py` (Tarea 2, líneas 116 y 128) y su chequeo busca `scripts/(backup|check_backup|restore)\.py` (línea 137). El implementador crearía un segundo restaurador paralelo, lo que contradice «no reescribir». Además, el `grep -c ≥3` pasa con solo mencionar `scripts/backup.py` tres veces.
   **Corrección:** fijar `scripts/restore_db.py` como el restaurador del contrato, con corrección mínima: añadir `--confirmar CONFIRMAR_RESTAURACION` y escribir `restore-report.json`. El chequeo debe ser tres `grep -q` separados: `scripts/backup\.py`, `scripts/check_backup\.py` y `scripts/restore_db\.py`.

2. **Bug real que el plan no detecta: base de destino distinta en `restore_db.py`.** `restore_db.py:15` comprueba que esté vacía la base `PGDATABASE=${DB_NAME}` (`compose.yaml:4`), pero `restore_db.py:24` restaura con `--dbname=postgres` fijo. Con `DB_NAME=mvp_x`, que es el despliegue Coolify documentado en `README.md:38-41`, se restaura en la base equivocada. Un ensayo con `DB_NAME` por defecto pasaría en verde igual.
   **Corrección:** el ensayo usa `DB_NAME=mvp_ensayo`. `restore_db.py:24` pasa a `--dbname=` con el valor de `PGDATABASE`, o simplemente sin `--dbname` (libpq toma `PGDATABASE`). Hay que añadir un test que falle antes del arreglo.

3. **El `.env` sale en claro en el respaldo, y el plan no dice qué hacer.** `backup.py:13` copia `.env` sin cifrar y `backup.py:15` lo incluye en el sha256. El contrato dice «el `.env` nunca sale en claro», y `check_backup.py` debe salir con 4 ante un secreto en claro. Pero el plan solo habla de age «si el kit usa age», y este kit no lo usa. El implementador no sabe si cifrar o excluir.
   **Corrección:** decidirlo en el plan. Hay dos opciones:
   - cifrar `.env` con `age -r "$BACKUP_AGE_RECIPIENT"` y guardar `.env.age`;
   - no copiar `.env` y dejar en el manifest solo los nombres de las variables.

   En cualquiera de los dos casos, el manifest debe añadir `software`, `base` y `status`, y hay que crear `scripts/check_backup.py` (hoy no existe). El ensayo debe afirmar que no hay ningún `.env` en claro dentro de `backups/`.

4. **El rol de base está mal descrito.** El plan dice «usa el rol que fija el compose del kit» (línea 126), pero el compose no fija ningún rol. Lo exigen `ops/preflight.sql:6` y `ops/check-config.php:44` (`shlink_app`). Además, `sql/01-supabase-app.sql:15-18` revoca permisos a `anon` y `authenticated`, roles que no existen en `postgres:17-alpine`, así que el script aborta. También fija la base `postgres` en las líneas 11 y 13.
   **Corrección:** en la base efímera, como superusuario:
   - crear los roles `anon` y `authenticated` (NOLOGIN);
   - crear la base `mvp_ensayo`;
   - aplicar `sql/01-supabase-app.sql` con `postgres` sustituido por `mvp_ensayo` sobre una copia temporal, sin tocar el original;
   - `ALTER ROLE shlink_app PASSWORD` con un valor aleatorio generado en el ensayo;
   - en el `.env` sintético, `POSTGRES_USERNAME=shlink_app`, `SUPABASE_DEDICATED_CONFIRMED=true` y `SUPABASE_DATA_API_DISABLED=true` (lo exige `preflight.sh:3-4`).

5. **No se dice cómo llegan los servicios del kit a la base efímera.** `backup.py:5` y `restore_db.py:11` invocan `docker compose` sin `-f` ni `-p`. El proyecto toma el nombre del directorio y la red por defecto es `<proyecto>_default`. Con `verify-full`, el SAN debe coincidir con `POSTGRES_HOST`.
   **Corrección:**
   - copiar el kit en `$(mktemp -d)/ensayo-enlaces-$$`, de modo que el nombre del proyecto sea único;
   - exportar `COMPOSE_PROJECT_NAME=ensayo-enlaces-$$`;
   - definir la base en un `compose.ensayo.yaml` dentro de la copia, activado con `COMPOSE_FILE=compose.yaml:compose.ensayo.yaml` (que `docker compose` sí respeta);
   - o, alternativamente, conectar el contenedor efímero a `ensayo-enlaces-$$_default` con alias `db-ensayo`.

   Además: SAN `DNS:db-ensayo`, `POSTGRES_HOST=db-ensayo`, `DB_SSLMODE=verify-full`, y la CA copiada a `certs/ca.crt` de la copia. El `trap` hace `docker compose down -v` del proyecto y borra el contenedor y la red.

6. **Falta decir qué servicios deben estar en marcha y cuáles parados.** `backup.py:7` exige que `app` esté corriendo, y `app` necesita `build` del `Dockerfile` (derivado de `shlinkio/shlink:5.1.7`) y que `preflight` pase. `restore_db.py:12-14` exige `app` parado. El plan lo deja en «los que el kit exija».
   **Corrección:** fijarlo:
   - `docker compose up -d --build --wait app` antes del respaldo;
   - `docker compose stop app` (o `down` sin `-v`) antes de restaurar.

   Y avisar que el build etiqueta la imagen global `hefesto-enlaces:5.1.7` (`compose.yaml:26`). Para no pisar la imagen de otra sesión, usar `image` sobrescrito en `compose.ensayo.yaml` (`hefesto-enlaces:ensayo-$$`) y borrarla en el `trap`.

7. **«Borra la tabla» no alcanza.** `restore_db.py:16` rechaza la restauración si queda cualquier tabla en `public`, y Shlink crea varias tablas con sus migraciones. Borrar una sola tabla hace fallar la restauración por diseño.
   **Corrección:** fijar la tabla testigo en `public.short_urls` y sembrarla con `docker compose exec -T app shlink short-url:create --custom-slug=ensayo-$$ https://example.invalid/`. Luego, como superusuario, `DROP OWNED BY shlink_app` en `mvp_ensayo`. `tables_after_drop` cuenta todas las tablas de `pg_tables WHERE schemaname='public'` y `restored_rows` cuenta `short_urls WHERE short_code='ensayo-$$'`.

8. **`restored_files` no aplica.** El kit no tiene volúmenes con nombre: solo los binds `./certs` y `./ops`. El plan pide «1 archivo por volumen» e imprimir `restored_files=<n> (<volúmenes>)` sin decir qué hacer cuando no hay ninguno.
   **Corrección:** declararlo explícitamente: «sin volúmenes de datos; imprimir `restored_files=0 (sin volúmenes)`». La cabecera del ensayo debe recordar que `certs/ca.crt` se guarda fuera del respaldo, como dice `backup.py:19`.

9. **La verificación de la Tarea 2 no comprueba la salida.** `verificar.sh` solo registra el código de salida, así que «la salida contiene `seeded_rows=1`…» no se verifica.
   **Corrección:** el comando debe ser:
   `bash -o pipefail -c '/home/cesar/bin/carga-segura ensayo-hefesto-enlaces-shlink-supabase -- bash tests/ensayo-restauracion.sh | tee /tmp/ensayo-$$.out && grep -qx seeded_rows=1 /tmp/ensayo-$$.out && grep -qx tables_after_drop=0 /tmp/ensayo-$$.out && grep -qx restored_rows=1 /tmp/ensayo-$$.out'`

10. **El `TMP_ENV` de la Tarea 1 está fuera del comando registrado.** `TMP_ENV` se define en prosa, pero el comando entre comillas simples que recibe `verificar.sh` no lo crea.
    **Corrección:** el comando completo dentro de la cadena:
    `TMP_ENV=$(mktemp) && sed -E 's/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/' deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "$TMP_ENV"; exit $rc`

    Comprobar además que `--env-file` interpola dentro del `include` (forma A). Si no lo hace, usar `include: - path: ../compose.yaml` con `env_file`, o pasar a la forma B.

11. **El render de la CI (Tarea 4) fallará.** «render de `deploy/compose.yaml` con `deploy/.env.example`» con los valores vacíos rompe todas las `${VAR:?}` (`compose.yaml:2,5,6,45,48`). Además, el kit ya tiene su propio validador, `scripts/coolify-check.sh` y `scripts/test-coolify-check-binds.sh`, y el plan no lo incluye en la CI. Por último, «no toques el job `trivy`» se refiere a algo que, según el diagnóstico, no existe.
    **Corrección:**
    - en la CI, usar la misma sustitución `__PLACEHOLDER__` del punto 10;
    - añadir los pasos `bash scripts/coolify-check.sh` y `bash scripts/test-coolify-check-binds.sh`;
    - al copiar el workflow de gokapi, eliminar los pasos específicos de gokapi y decirlo en el plan.

12. **El test del catálogo pasa aunque el catálogo esté mal.** Las claves `'licencia'`, `'estado:'` y `'url:'` coinciden en cualquier parte del archivo.
    **Corrección:** comprobar `grep -qE '^[[:space:]]+estado: no-desplegado$'`, `grep -qE '^[[:space:]]+ensayo: tests/ensayo-restauracion\.sh$'` y `grep -qE 'ensayo_resultado: ".*restored_rows=1.*2026-12-06"'`. Y exigir `licencia` como clave con valor no vacío o `NO VERIFICADO`, para Shlink 5.1.7 y para shlink-web-client 4.8.1 (`compose.yaml:74`).

13. **El diagnóstico se midió sobre otra rama.** Se midió «sobre `hefesto/main`», pero el worktree está en `feature/integracion-ensayo-6dic`, con HEAD `b2249db`.
    **Corrección:** como paso 0, `git merge-base --is-ancestor hefesto/main HEAD || exit 1`, y volver a medir la lista de archivos (incluida `.github/workflows/`) antes de la Tarea 1.

PLAN_LISTO
