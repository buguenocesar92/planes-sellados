# Plan: integración del kit `hefesto-reuniones-rallly-supabase` (grupo A del traspaso de MVP a Hefesto)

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
- `scripts/backup.py`: presente · `scripts/restore.py`: FALTA · `scripts/check_backup.py`: presente
- `tests/receta.bats`: FALTA · `tests/ensayo-restauracion.sh`: FALTA
- workflows: `` · `.gitleaks.toml`: FALTA

Archivos versionados (sin .github, docs ni sql):
```
.env.example
.gitignore
LICENSE-Rallly.txt
README.md
certs/README.md
compose.bootstrap.yaml
compose.yaml
ops/preflight.sh
ops/preflight.sql
ops/production.sql
ops/start.sh
ops/validate.cjs
scripts/backup.py
scripts/check_backup.py
scripts/common.py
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-reuniones-rallly-supabase -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-reuniones-rallly-supabase 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-reuniones-rallly-supabase 2 '/home/cesar/bin/carga-segura ensayo-hefesto-reuniones-rallly-supabase -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-reuniones-rallly-supabase 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-reuniones-rallly-supabase 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-reuniones-rallly-supabase 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-reuniones-rallly-supabase final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-reuniones-rallly-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-reuniones-rallly-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `0a79fb13c255858f3fb05bd64c09c8fe790ce2d261ef1725f53759f788d4fbec`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Comparé el plan con el código real del kit (`compose.yaml`, `scripts/*.py`, `ops/preflight.*`, `sql/01-supabase-app.sql`, `.gitignore`, `README.md`). La Tarea 2 no puede pasar tal como está escrita, y hay que corregir las Tareas 1 y 4 antes de sellar.

1. **El plan usa `scripts/restore.py`, que no existe; el kit tiene `scripts/restore_db.py`.** El propio diagnóstico lo lista en la línea 51 del plan, y aun así la Tarea 2 (líneas 115, 120 y 127) y el grep de la línea 136 (`scripts/(backup|check_backup|restore)\.py`) exigen `restore.py`. El script real tiene otra interfaz:
   - pide `/ruta --accept-restored-mail` (`scripts/restore_db.py:5`), no `--confirmar CONFIRMAR_RESTAURACION`;
   - no escribe `restore-report.json`;
   - exige un esquema vacío vía `count!='0'` (`restore_db.py:15`).

   El implementador no sabe si crear, renombrar o envolver el script. **Corrección:** fijar que se conserva `restore_db.py` con su interfaz (`python3 scripts/restore_db.py "$BK" --accept-restored-mail`). El grep pasa a `scripts/(backup|check_backup|restore_db)\.py`. Del contrato de la línea 120 se quitan `--confirmar` y `restore-report.json`, o se pide explícitamente como añadido mínimo dentro de `restore_db.py` (solo escribir el informe al final, sin cambiar los argumentos).

2. **El contrato «el `.env` nunca sale en claro» choca con el diseño del kit.** `.env` está en `FILES` (`scripts/common.py:6`) y `backup.py:14` lo copia tal cual. Además, `restore_db.py:8-11` lee `backup/.env` en claro para comprobar que `SECRET_PASSWORD` se conservó. Si el implementador cifra con age para cumplir el contrato, rompe la restauración. Si no lo hace, incumple un criterio del plan. **Corrección:** decidirlo en el plan. Opción mínima: mantener el `.env` en claro, que el respaldo quede en `0700` (ya lo hace `backup.py:4,7`), que `backups/` siga en `.gitignore`, y declarar en el catálogo y en `deploy/README.md` que el respaldo contiene secretos. Si se exige cifrado, la tarea debe incluir el cambio coordinado en `common.verify`, `backup.py` y `restore_db.py` (descifrar solo para comparar `SECRET_PASSWORD`), con su test.

3. **Los códigos de salida 0/1/2/4 de `check_backup.py` no existen.** `common.verify` usa `raise SystemExit('texto')` (`common.py:13-18`), que siempre sale con 1. La frase «si algo falta, corrección mínima» obliga a reescribir la validación, cosa que la línea 115 prohíbe. **Corrección:** limitar el contrato a «`check_backup.py` sale 0 si el respaldo está íntegro y ≠0 si no». El ensayo lo comprueba corrompiendo un byte de `public.dump` en una copia y exigiendo salida distinta de 0. Se elimina la mención al código 4.

4. **`sql/01-supabase-app.sql` falla en un PostgreSQL estándar.** Las líneas 15-18 hacen `REVOKE ... FROM anon, authenticated`, roles que solo existen en Supabase. Sin ese SQL tampoco existen `rallly_app` NOINHERIT ni `citext` en `public`, y `ops/preflight.sql:6,17,18` aborta, mientras que `restore_db.py:13` corre ese preflight antes de restaurar. El plan no menciona nada de esto. **Corrección:** el ensayo, como superusuario y antes de todo:
   - crea `anon` y `authenticated` NOLOGIN;
   - ejecuta `sql/01-supabase-app.sql` contra la base `postgres` (`DB_NAME=postgres`, porque el SQL concede CONNECT sobre `postgres`);
   - asigna una clave sintética a `rallly_app`;
   - usa `postgres:17-alpine` con el mismo digest de `compose.yaml:3`, porque el preflight admite solo 16 y 17.

5. **El plan no dice cómo llega `dbtools` a la base efímera.** `common.dc` lanza `dbtools`/`preflight` dentro del proyecto compose de la copia temporal (`common.py:8`), es decir, en la red `<dir>_default`. Un contenedor `ensayo-...-$$` suelto no es alcanzable por nombre. **Corrección:** crear la red `ensayo-net-$$` y conectar la base con un alias fijo (por ejemplo `ensayo-db`). Como el compose no admite redes extra, conectar la base con `docker network connect <proyecto>_default` después de un `docker compose ... create dbtools`, o fijar `COMPOSE_PROJECT_NAME=ensayo-reuniones-$$` y conectar la base a `ensayo-reuniones-$$_default`. `DB_HOST` debe ser ese alias y también debe ir en el SAN del certificado. El `trap` borra base, red, imágenes construidas (ninguna) y la copia temporal.

6. **TLS: fijar el modo en lugar de dejarlo condicional.** El valor por defecto es `verify-full` con `certs/ca.crt` (`compose.yaml:14-15`), `preflight.sh:6-8` exige la CA, y `certs/ca.crt` está en `FILES`, así que `backup.py:6` aborta si falta aunque se use `disable`. **Corrección:** el ensayo siempre genera una CA desechable en `certs/ca.crt` de la copia y un certificado de servidor con `SAN=DNS:ensayo-db`. Arranca postgres con `ssl=on`, deja `DB_SSLMODE` sin definir (queda `verify-full`) y se asegura de que la CA sea legible dentro del contenedor (permisos `0644`).

7. **La línea `restored_files=<n> (<volúmenes>)` no tiene sentido en este kit.** No hay volúmenes de datos (solo binds `:ro`, `compose.yaml:21-23,71-73,92-94`; `README.md:89`), y `restore_db.py` no restaura archivos. **Corrección:** fijar la salida exacta `restored_files=0 (sin volúmenes: datos solo en PostgreSQL)` y prohibir «sembrar un archivo por volumen».

8. **La siembra y el borrado chocan con el preflight y con `restore_db.py:15`.**
   - Para restaurar, `public` debe tener 0 tablas en total, no basta con «borrar la tabla».
   - `preflight.sql:13-16` exige `public.users` y `public.polls` si hay alguna tabla en `public`; afecta al preflight de `restore_db.py:13` si se borró a medias.

   **Corrección:** como `rallly_app` (para que `tableowner` sea `rallly_app`), crear una sola tabla testigo `public.ensayo_testigo(id int primary key, nota text)` con 1 fila. Tras el respaldo, `DROP SCHEMA public CASCADE` no sirve porque el dueño del esquema es el superusuario; usar `DROP TABLE public.ensayo_testigo` y verificar que `pg_tables` de `public` da 0 (`tables_after_drop=0`). Declarar en la cabecera que la base es sintética: Rallly crea su esquema con Prisma desde `ops/start.sh` solo si arranca la app con SMTP y admin, y eso queda fuera del ensayo.

9. **El `.env` sintético debe cumplir requisitos que el plan no lista.**
   - `SUPABASE_DEDICATED_CONFIRMED=true` y `SUPABASE_DATA_API_DISABLED=true` (`preflight.sh:3-4`);
   - el mismo `SECRET_PASSWORD` en origen y destino (`restore_db.py:11`), por lo que no se debe regenerar el `.env` entre respaldo y restauración;
   - todas las `:?` de la Tarea 1;
   - `INITIAL_ADMIN_EMAIL`, que no se usa con `BOOTSTRAP_MODE=true` pero sí se interpola.

   **Corrección:** listar esas claves con valores sintéticos y exigir que la app nunca se arranque (`backup.py:8` detecta que no corre y no la toca).

10. **Tarea 1: la forma A/B/C queda abierta y el comando de verificación no se puede ejecutar.**
    - «Se conserva la que ya tenga el kit» no aplica, porque `deploy/` no existe. **Corrección:** fijar la forma (A), `include: - ../compose.yaml`, coherente con el `README.md:38` (Coolify usa el `compose.yaml` de la raíz).
    - `$TMP_ENV` no está definido dentro de la cadena que recibe `verificar.sh`. **Corrección:** dar el comando literal: `bash $S/verificar.sh integ-reuniones-rallly-supabase 1 'T=$(mktemp) && trap "rm -f $T" EXIT && sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$T" && bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q && bash scripts/coolify-check.sh'`.
    - Ese comando ya incluye `scripts/coolify-check.sh`, que hoy no corre en ninguna verificación y es el contrato Coolify del kit.

11. **Tarea 1, test de `deploy/.env.example`:** debe declarar exactamente `DB_HOST DB_PASSWORD INITIAL_ADMIN_EMAIL SECRET_PASSWORD PUBLIC_URL SUPPORT_EMAIL NOREPLY_EMAIL ALLOWED_EMAILS`. Añadir al bats un test que compare esa lista literal, para que el test no pase vacío si el grep de la línea 101 deja de encontrar coincidencias. También conviene declarar, vacías y comentadas, `SUPABASE_DEDICATED_CONFIRMED` y `SUPABASE_DATA_API_DISABLED`: sin ellas el preflight falla en Coolify (`README.md:70`).

12. **Tarea 4: copiar el workflow de gokapi tal cual mete referencias ajenas.** No hay `.github/workflows/*.yml` en el kit (lo comprobé). El job `trivy` de gokapi escanea las imágenes de gokapi. **Corrección:** al copiarlo, sustituir las imágenes del job `trivy` por las dos de `compose.yaml` (`lukevella/rallly:4.15.4@sha256:8f29…` y `postgres:17-alpine@sha256:b0f9…`) y añadir un paso `bash scripts/coolify-check.sh`, que necesita `jq` y `docker compose`. La regla «no toques el job `trivy`» solo aplica a un workflow existente.

13. **Catálogo, criterios sin precisar:**
    - licencia: indicar la del archivo `LICENSE-Rallly.txt`, verificada leyendo su cabecera, sin escribirla de memoria;
    - versión: `4.15.4` y los digests de `compose.yaml:3,25`;
    - `respaldo`: debe declarar que incluye `.env` con secretos (ver punto 2) y que el script de restauración es `scripts/restore_db.py`.

    El test de la línea 149 pasa con cualquier aparición de `licencia` o `url:`. Mejor anclarlo con `'^[[:space:]]+estado: no-desplegado'` y `'ensayo_resultado:.*restored_rows=1'`.

14. **Seguridad de la copia temporal.** El ensayo copia el kit «sin `.env` real», pero `backup.py` escribe `backups/` dentro de la copia con el `.env` sintético; es aceptable. Hay que exigir:
    - `cp` excluyendo `.env*` (salvo `.env.example`), `backups/` y `certs/*.crt` del árbol real;
    - `mktemp -d` con `umask 077`;
    - que el ensayo nunca imprima `docker compose config` sin `-q`, porque el render incluye `DB_PASSWORD` y `SECRET_PASSWORD`.

PLAN_LISTO
