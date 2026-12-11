# Plan: integración del kit `hefesto-agenda-easyappointments-mariadb` (grupo A del traspaso de MVP a Hefesto)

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
.dockerignore
.env.example
.githooks/strix-guard.sha256
.gitignore
.gitleaks.toml
Dockerfile
README.md
catalogo.yaml
compose.bootstrap.yaml
compose.yaml
container/configure.php
container/start.sh
deploy/.env.example
deploy/README.md
deploy/compose.yaml
examples/servicios.csv
scripts/backup.py
scripts/check_backup.py
scripts/configure.py
scripts/coolify-check.sh
scripts/respaldo_contrato.py
scripts/restore.py
templates/levantamiento.md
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-agenda-easyappointments-mariadb -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-agenda-easyappointments-mariadb 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-agenda-easyappointments-mariadb 2 '/home/cesar/bin/carga-segura ensayo-hefesto-agenda-easyappointments-mariadb -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-agenda-easyappointments-mariadb 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-agenda-easyappointments-mariadb 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-agenda-easyappointments-mariadb 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-agenda-easyappointments-mariadb final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-agenda-easyappointments-mariadb final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-agenda-easyappointments-mariadb final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `50c70f4fab9a6b67e3278d960d14a30f534879a2973db6a1aa984305d05dfb63`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Ya revisé el plan contra el código del kit. Les dejo las objeciones.

1. **La verificación de la Tarea 1 falla tal como está escrita.** `deploy/.env.example:2` declara `COMPOSE_PROJECT_NAME=`. El `sed` lo convierte en `__PLACEHOLDER__`, y `docker compose --env-file` usa ese valor como nombre de proyecto. Compose exige que ese nombre esté en minúsculas y empiece con letra o número, así que `config -q` sale distinto de 0. La raíz no tiene el problema porque `.env.example:1` trae `hefesto-agenda-cliente-demo`. Además, `$TMP_ENV` aparece dentro del comando de `verificar.sh` sin que nadie lo defina.
   **Corrección:** fijar el comando literal:
   `TMP_ENV=$(mktemp) && sed -E 's/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1placeholder/' deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "$TMP_ENV"; exit $rc`.
   El marcador va en minúsculas (`placeholder`). La otra opción es reemplazar solo `COMPOSE_PROJECT_NAME` por `ensayo-render`.

2. **El ensayo de la Tarea 2 plantea una base "en contenedor propio" que los scripts no pueden usar.**
   - `scripts/backup.py:45,51,53,58` y `restore.py` trabajan con `docker compose ps/stop/exec db/run app` sobre el compose del kit.
   - Una base suelta `ensayo-…-$$` fuera de Compose hace fallar a `backup.py` con "app no esta activa".
   **Corrección:** escribirlo explícito:
   - El ensayo levanta el `compose.yaml` del kit en la copia temporal, con `COMPOSE_PROJECT_NAME=ensayo-agenda-$$` en el `.env` sintético. Con eso los volúmenes quedan como `ensayo-agenda-$$_database` y `ensayo-agenda-$$_storage`.
   - El `trap` hace `docker compose -p ensayo-agenda-$$ down -v --remove-orphans` y `rm -rf` de la copia.
   - No se usa TLS ni CA (MariaDB interno, red `backend`). La viñeta de TLS/`verify-full` no aplica a este kit y conviene borrarla para que el implementador no la invente.

3. **Faltan los requisitos del `.env` sintético, y sin ellos la app no arranca.** `container/configure.php:15-16` lanza una excepción si `ENCRYPTION_KEY` no son 64 caracteres hex o si `DB_PASSWORD` tiene menos de 24. `container/start.sh:3` corre con `set -eu`, así que el contenedor `app` muere y `backup.py:45` aborta.
   **Corrección:** especificar `ENCRYPTION_KEY=$(openssl rand -hex 32)`, `DB_PASSWORD=$(openssl rand -hex 16)` (32 caracteres), `DB_ROOT_PASSWORD=$(openssl rand -hex 16)` y `AGENDA_HOST=ensayo.invalid`. Nunca se imprimen.

4. **El estado de servicios que pide el plan es ambiguo.** Las reglas reales son estas:
   - `backup.py` exige `app` **y** `db` en marcha (`:45` y `exec db` en `:53`).
   - `restore.py` exige `app` parada (salida 5) **y** `db` en marcha, porque importa con `exec -T db`.
   - `restore.py` nunca vuelve a levantar `app`.

   "Antes de restore.py, ninguno si así lo exige" puede llevar a parar `db`, y la restauración fallaría.
   **Corrección:** secuencia literal:
   1. `up -d --build --wait db app`
   2. sembrar
   3. `backup.py` + `check_backup.py`
   4. `DROP TABLE` y vaciado del storage
   5. `docker compose stop app`
   6. `restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION`
   7. contar las filas restauradas con `exec db`.

5. **"Vacía los volúmenes" y `restored_files=<n>` dan pie a errores.**
   - El volumen `database` no se respalda como archivos (es un dump). Vaciarlo reinicializa MariaDB.
   - `restore.py` ignora `index.html` y `.htaccess` (`GUARDAS_DE_DIRECTORIO`), y el tar restaurado los trae de vuelta, así que contar todos los archivos infla `n`.

   **Corrección:**
   - Vaciar solo `storage` con `run --rm --no-deps --entrypoint find app /var/www/html/storage -mindepth 1 -type f ! -name index.html ! -name .htaccess -delete`.
   - Sembrar un archivo de nombre único (`storage/ensayo-testigo.txt`).
   - Imprimir exactamente `restored_files=1 (storage)`, verificando que el contenido de ese archivo coincide.

6. **La fila testigo y `tables_after_drop` no están definidas.** Easy!Appointments crea su esquema con el asistente web (`/installation`); `configure.php` solo escribe la configuración.
   **Corrección:** declarar la base sintética en la cabecera. Usar `CREATE TABLE ensayo_testigo(id INT PRIMARY KEY, v VARCHAR(64))` en `easyappointments` con el usuario `hefesto_agenda` (`MYSQL_PWD="$MARIADB_PASSWORD"` dentro del contenedor, nunca en la línea de comandos del host) y una fila. `tables_after_drop` queda definido como `SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='easyappointments' AND table_name='ensayo_testigo'`.

7. **La verificación de la Tarea 2 no comprueba lo que dice comprobar.** `verificar.sh` solo guarda el código de salida. Un script que imprima las tres líneas con `echo` y salga 0 pasaría.
   **Corrección 1:** meter el `grep` dentro del comando:
   `out=$(/home/cesar/bin/carga-segura ensayo-hefesto-agenda-easyappointments-mariadb -- bash tests/ensayo-restauracion.sh) && for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 'restored_files=1 (storage)'; do grep -qxF "$l" <<<"$out" || exit 1; done`.
   **Corrección 2:** añadir una prueba en rojo, `verificar.sh … 2 --rojo` con `ENSAYO_OMITIR_RESTORE=1` (variable que el script debe soportar y que salta `restore.py`). Debe salir distinto de 0, lo que prueba que los conteos se miden y no se escriben fijos.

8. **El test de catálogo de la Tarea 3 pasa sin contenido real.**
   - `catalogo.yaml:10,22-26` ya tiene `licencia`, `despliegue`, `estado:` y `url:`.
   - Lo único nuevo es `ensayo_resultado:`, y cualquier valor lo satisface.
   - Además, `respaldo.prueba` (`catalogo.yaml:31-34`) ya afirma un resultado; dos claves quedarían diciendo lo mismo.

   **Corrección:**
   - El test exige `grep -qE '^[[:space:]]+ensayo:[[:space:]]+tests/ensayo-restauracion\.sh$'`, `[ -f "$RAIZ/tests/ensayo-restauracion.sh" ]` y `grep -qE 'ensayo_resultado:.*restored_rows=1'`.
   - Se actualiza `respaldo.prueba` en lugar de duplicarla, o se dice explícitamente que se conserva.
   - El `verificado` de `despliegue` ya existe con otra redacción: decir que no se toca.

9. **La Tarea 4 es ambigua sobre el render con `deploy/.env.example`.** `ci.yml:79` ya renderiza `deploy/compose.yaml`, pero con el `.env.example` de la raíz. El implementador puede darlo por cubierto o cambiarlo, y si lo cambia se topa con la objeción 1 también en CI. Lo que falta de verdad es shellcheck y `bash -n` sobre `tests/*.sh`, porque `ci.yml:112-114` solo mira `scripts/`.
   **Corrección:** decir que los únicos cambios son:
   - (a) un paso nuevo con `shellcheck -S warning -x tests/*.sh && for f in tests/*.sh; do bash -n "$f"; done`;
   - (b) en `ci.yml:79`, usar `deploy/.env.example` con el marcador en minúsculas de la objeción 1.

   Lo demás (`permissions`, gitleaks 8.18.4, `bats tests/`) ya existe y no se toca.

10. **El build deja una etiqueta compartida.** El ensayo construye `hefesto-agenda:1.6.0` (`compose.yaml:21-22`), una etiqueta global del host que no lleva prefijo `ensayo-`. Eso contradice "recursos propios y efímeros" de `## Docker permitido`.
    **Corrección:** en la copia temporal, un `compose.override.yaml` del ensayo (`app: image: ensayo-agenda-$$:local`), cargado con `COMPOSE_FILE=compose.yaml:compose.override.yaml` en el `.env` sintético. Esto funciona porque `backup.py:27-28` no pasa `-f`. El `trap` lo borra con `docker image rm`.

11. **`VALIDACION.txt` queda indefinido.** El diagnóstico (`plan.md:28`) lo marca como "FALTA" y la Tarea 2 dice "si existe", así que nunca se crea, aunque la crítica previa lo había incorporado como criterio.
    **Corrección:** decidirlo. Crear `VALIDACION.txt` con fecha, comando y las cuatro líneas reales del ensayo, o quitarlo del plan.

12. **Los tests de `receta.bats` no tienen fase roja.** Los tres primeros pasan contra el estado actual: `deploy/compose.yaml` es la forma (A) y `deploy/.env.example` ya declara las cuatro variables `:?`. No hay rojo verificable.
    **Corrección:** asumirlo en el plan: registrar con `verificar.sh 1 --rojo` una mutación temporal (por ejemplo, sobre una copia en `$BATS_TEST_TMPDIR`, quitar `ENCRYPTION_KEY`), o declarar que la Tarea 1 es de regresión y no de TDD.

PLAN_LISTO
