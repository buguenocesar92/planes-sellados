# Plan: integración del kit `hefesto-marketing-mautic-mysql` (grupo A del traspaso de MVP a Hefesto)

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
.dockerignore
.env.example
.gitignore
Dockerfile
LICENSE
README.md
SHA256SUMS
VALIDACION.md
compose.yaml
config/nginx.conf
scripts/backup.sh
scripts/container/configure.php
scripts/container/install.php
scripts/container/preflight.php
scripts/container/ready.php
scripts/coolify-check.sh
scripts/init_env.py
scripts/manage.sh
templates/bienvenida.html
templates/seguimiento.html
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-marketing-mautic-mysql -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-marketing-mautic-mysql 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-marketing-mautic-mysql 2 '/home/cesar/bin/carga-segura ensayo-hefesto-marketing-mautic-mysql -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-marketing-mautic-mysql 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-marketing-mautic-mysql 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-marketing-mautic-mysql 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-marketing-mautic-mysql final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-marketing-mautic-mysql final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-marketing-mautic-mysql final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `34f4e554a3e19df0300243aff22943a29207b0c8964fdeae07f5133e96aab016`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

He revisado el plan contra el código real. Tiene objeciones de fondo: la Tarea 2 se basa en un contrato de respaldo en Python que este kit no tiene, y tal como está escrito no se puede ejecutar.

1. **Tarea 2 llama a scripts que no existen.** `plan.md:129` y `plan.md:138` exigen `scripts/backup.py`, `scripts/check_backup.py` y `scripts/restore.py`, y la verificación pide que aparezcan al menos 3 veces en el ensayo. El diagnóstico del propio plan (`plan.md:28`) dice que faltan. El kit solo trae `scripts/backup.sh` (`scripts/backup.sh:1-26`, que se llama desde `scripts/manage.sh:27`). No hay script de restauración: `docs/RESPALDO-Y-TRASPASO.md:7` solo describe pasos manuales. Además, `plan.md:117` prohíbe crearlos salvo que «un defecto real impida el contrato», así que el constructor queda sin salida.
   **Corrección:** fijar el contrato para este kit:
   - el respaldo es `bash scripts/backup.sh` y no se toca;
   - se crea `scripts/restore.sh`, que pide `--confirmar CONFIRMAR_RESTAURACION`, valida `SHA256SUMS` con `sha256sum -c` antes de escribir, exige destino vacío y hace lo que ya describe `RESPALDO-Y-TRASPASO.md:7`: importar `database.sql`, extraer el tar con dueño `www-data` y quitar `config/.hefesto-ready` hasta que pase `ready.php`;
   - `check_backup` puede ser un modo `--verificar` del mismo script;
   - el grep de verificación pasa a ser `grep -cE 'scripts/(backup|restore)\.sh'` con resultado mayor o igual a 2, más un `shellcheck` sobre `scripts/restore.sh`.

2. **`backup.sh` no se puede ejecutar sin una instalación completa de Mautic.** `scripts/backup.sh:9` aborta si `web`, `proxy`, `cron` o `worker` no están corriendo. `web` solo queda sano si existe `config/.hefesto-ready` (`compose.yaml:65`), y ese archivo lo crea `manage.sh install` (`scripts/manage.sh:9-15`). Por eso no aplica la vía de «base sintética» de `plan.md:133`.
   **Corrección:** el ensayo debe seguir esta secuencia:
   1. `manage.sh prepare`;
   2. `manage.sh install`;
   3. sembrar la fila testigo con `docker compose exec -T db mysql` en una tabla propia (por ejemplo `hefesto_ensayo`), no en tablas de Mautic;
   4. sembrar 1 archivo en cada uno de `config`, `logs`, `files` e `images`;
   5. `backup.sh`, luego `down -v`, luego `restore.sh`, luego las comprobaciones.

   Hay que aceptar explícitamente que se construye la imagen desde `mautic/mautic:7.2.1-20260923-apache` (`Dockerfile:1`). El `.env` sintético tiene que pasar `preflight.php:3-10`: valores sin la cadena `REEMPLAZAR`, `ADMIN_PASSWORD` de 32 caracteres o más, `MARKETING_HOST` sin esquema (por ejemplo `ensayo.invalid`) y `TRUSTED_PROXIES` distinto de `0.0.0.0/0`. `MAILER_DSN` debe quedar en `null://null`.

3. **No se dice cómo los recursos de compose quedan aislados y efímeros.** `backup.sh` y `manage.sh` llaman a `docker compose` sin `-p` (`backup.sh:5`, `manage.sh:4`). El nombre del proyecto saldría del directorio temporal, sin el prefijo `ensayo-` que exige `plan.md:70`. Además, `build: .` etiqueta la imagen global `hefesto-marketing-mautic:7.2.1` (`compose.yaml:23,58`).
   **Corrección:**
   - `export COMPOSE_PROJECT_NAME=ensayo-mautic-$$` antes de cualquier llamada;
   - un `trap` que ejecute `docker compose down -v --remove-orphans` con ese proyecto;
   - declarar en `## Docker permitido` que se construye la etiqueta local `hefesto-marketing-mautic:7.2.1` y que no se borra (o retaguearla como `ensayo-...`).

4. **El contrato pide que nada salga en claro, pero `backup.sh` saca secretos en claro.** `backup.sh:14` mete `config/` (con `local.php`, que contiene `secret_key` y la clave de la base) sin cifrar en el tar, y lo reconoce en `backup.sh:26`. Eso choca con «el `.env` nunca sale en claro» y con «4 secreto en claro» (`plan.md:120-121`).
   **Corrección:** decidirlo en el plan. Una opción es dejarlo como límite documentado en `deploy/README.md` y en el catálogo («respaldo en claro; cifrar con age fuera del VPS»). La otra es añadir un paso `age -r` opcional en un script nuevo, sin modificar `backup.sh`. No dejarlo a criterio del constructor.

5. **La verificación de la Tarea 1 no funciona.** En `plan.md:110-112`, `TMP_ENV` no se define dentro del comando que recibe `verificar.sh`: llega vacío y `--env-file ""` falla. Además, con las variables vacías los `${VAR:?}` (`compose.yaml:6,30,34,46-49`) abortan el render.
   **Corrección:** poner la creación del archivo dentro del comando:
   ```
   'TMP_ENV=$(mktemp) && trap "rm -f $TMP_ENV" EXIT && sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)$/\1__PLACEHOLDER__/" deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'
   ```

6. **La forma de `deploy/compose.yaml` queda abierta y el test solo cubre una.** `plan.md:78-87` ofrece las formas A, B y C, pero el kit no tiene ninguna y el test escrito solo valida la A.
   **Corrección:** fijar la forma (A) (`include: - ../compose.yaml`) y quitar B y C del plan. Añadir al bats un test que ejecute `bash scripts/coolify-check.sh` (o justificar su ausencia), porque ese contrato existe en `scripts/coolify-check.sh:1-191`.

7. **La CI de la Tarea 4 fallaría al renderizar con `deploy/.env.example`.** Los valores vacíos chocan con los `:?`, como en el punto 5.
   **Corrección:** el paso de CI debe usar la misma sustitución por `__PLACEHOLDER__`, o renderizar con el `.env.example` de la raíz como hace gokapi (`ci.yml:33`).

   Además, al copiar el workflow de gokapi (`hefesto-transferencias-gokapi-sqlite/.github/workflows/ci.yml:25-45`):
   - quitar `age` de la instalación;
   - extender `shellcheck` y `bash -n` a `tests/*.sh`;
   - no conservar la rama `coolify` sin motivo.

   La Tarea 4 no verifica en local lo mismo que correrá la CI. Añadir: `shellcheck -S warning -x scripts/*.sh tests/*.sh && for f in scripts/*.sh tests/*.sh; do bash -n "$f"; done` con salida 0. Hoy nada impide que `backup.sh`, `manage.sh` o `coolify-check.sh` rompan la CI al primer push.

8. **El test del catálogo pasa aunque el ensayo no se haya hecho.** En `plan.md:150-154`, los greps sin ancla de `licencia`, `estado:` y `url:` pasan con cualquier contenido, y `ensayo_resultado:` pasa con texto inventado.
   **Corrección:**
   ```
   grep -qE '^[[:space:]]+ensayo_resultado:.*restored_rows=1' catalogo.yaml && grep -qE '^[[:space:]]+estado:[[:space:]]*no-desplegado' catalogo.yaml
   ```
   Fijar también las licencias concretas que se esperan (Mautic GPL-3.0, MySQL GPL-2.0, nginx BSD-2-Clause) o `NO VERIFICADO`. Sobre el digest: el compose no fija ninguno, y la imagen base está en `Dockerfile:1` sin digest. Decir que se registre esa etiqueta y `digest: NO VERIFICADO`.

9. **Se pide actualizar un archivo que no existe y se deja sin tocar el que sí existe.** `plan.md:118-119` habla de `VALIDACION.txt`, pero el kit tiene `VALIDACION.md`, y su línea 5 dice que la restauración no se ha probado.
   **Corrección:** actualizar `VALIDACION.md` con fecha, comando y las líneas reales del ensayo, y quitar la afirmación de «restauración sin probar».

10. **La verificación de la Tarea 2 no compara lo restaurado con lo sembrado.** El criterio de `plan.md:136-137` solo busca las cadenas en la salida; un `echo` las cumple.
    **Corrección:** exigir que el ensayo calcule `restored_rows` con `SELECT COUNT(*)` sobre la base restaurada y `restored_files` comparando el sha256 de cada archivo testigo antes y después. También que la verificación compruebe `restored_files=4 (config logs files images)`.

PLAN_LISTO
