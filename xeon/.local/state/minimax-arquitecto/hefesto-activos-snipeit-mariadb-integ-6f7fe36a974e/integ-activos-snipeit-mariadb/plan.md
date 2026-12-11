# Plan: integración del kit `hefesto-activos-snipeit-mariadb` (grupo A del traspaso de MVP a Hefesto)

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
.gitleaksignore
README.md
catalogo.yaml
compose.bootstrap.yaml
compose.yaml
deploy/.env.example
deploy/README.md
deploy/compose.yaml
examples/activos.csv
examples/ubicaciones.csv
scripts/backup.py
scripts/check.sh
scripts/check_backup.py
scripts/configure.py
scripts/coolify-check.sh
scripts/health-check.sh
scripts/respaldo_contrato.py
scripts/restore.py
templates/acta-devolucion.md
templates/acta-entrega.md
templates/auditoria-inventario.md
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-activos-snipeit-mariadb -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-activos-snipeit-mariadb 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-activos-snipeit-mariadb 2 '/home/cesar/bin/carga-segura ensayo-hefesto-activos-snipeit-mariadb -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-activos-snipeit-mariadb 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-activos-snipeit-mariadb 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-activos-snipeit-mariadb 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-activos-snipeit-mariadb final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-activos-snipeit-mariadb final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-activos-snipeit-mariadb final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `d3dd1cf3b121202bc2d6b608b1e5f7b5f64755297a35f7a41f05f426d5ad9b2c`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Revisé el plan contra el código del kit en la rama `feature/integracion-ensayo-6dic`. La receta y la CI van bien encaminadas. El fallo grave está en la Tarea 2: tal como está redactada, el ensayo no puede pasar. Además, varias verificaciones pasarían aunque el trabajo estuviera mal.

**Objeciones**

1. **Tarea 2: «borra la tabla» hace fallar `restore.py`.** `scripts/restore.py:55-62` cuenta todas las tablas de la base y aborta con salida 5 si queda alguna. La base de Snipe-IT real tiene unas 62 tablas (`catalogo.yaml:32`). Si el implementador borra solo la tabla testigo, la restauración aborta siempre.
   **Corrección:** con `app` detenida, ejecutar `DROP DATABASE snipeit; CREATE DATABASE snipeit;` vía `docker compose exec -T db` con el usuario del kit, que tiene todos los permisos sobre `snipeit`. `tables_after_drop` debe medirse con la misma consulta de `restore.py:58-59` (`COUNT(*) FROM information_schema.tables WHERE table_schema=DATABASE()`).

2. **Tarea 2: el plan describe una base en «contenedor propio», pero el kit funciona con `docker compose`.** `backup.py:28-41` exige que `app` esté corriendo en el proyecto Compose del directorio. `restore.py:43-51` usa `docker compose run app` y `exec db`. No sirve un contenedor suelto.
   **Corrección:** el `.env` sintético de la copia temporal debe fijar `COMPOSE_PROJECT_NAME=ensayo-activos-$$`. Así se cumple la regla de nombres de «Docker permitido». Con eso:
   - se levanta el stack completo con `docker compose up -d --wait --wait-timeout 600`, porque el `start_period` de la app es de 180 s y sus migraciones corren al arrancar (`compose.yaml:66-71`);
   - el `trap` ejecuta `docker compose down -v --remove-orphans` desde la copia.

   Además hay que fijar los valores sintéticos:
   - `APP_KEY=base64:$(openssl rand -base64 32)`; si no tiene ese formato, Laravel no arranca y `backup.py:38` falla;
   - `ASSETS_HOST=ensayo.invalid`;
   - `DB_PASSWORD` y `DB_ROOT_PASSWORD` con `openssl rand -hex 16`.

3. **Tarea 2: falta la secuencia de servicios.** `backup.py:62-63` vuelve a arrancar `app` en su `finally`. `restore.py:43-45` exige `app` detenida.
   **Corrección:** fijar el orden:
   - `up --wait`;
   - sembrar la fila y el archivo;
   - correr `backup.py` y luego `check_backup.py`;
   - `docker compose stop app`;
   - recrear la base (objeción 1);
   - vaciar el almacenamiento con `docker compose run --rm --no-deps -T --entrypoint sh app -c 'find /var/lib/snipeit -mindepth 1 -type f -delete'`;
   - correr `restore.py --confirmar CONFIRMAR_RESTAURACION`.

   No se debe arrancar `app` entre el vaciado y la restauración: al iniciar, la app regenera archivos en `/var/lib/snipeit`, y `restore.py:49-54` abortaría.

4. **Tarea 2: `restored_files` y «exactamente lo sembrado» son ambiguos.** `storage.tar.gz` incluye los archivos que genera la propia imagen (claves en `keys/`), no solo el testigo. Además, solo el volumen `storage` se respalda como archivos; la base viaja como `database.sql` (`backup.py:47-54`).
   **Corrección:** imprimir `restored_files=1 (storage)` solo si el `sha256` del archivo testigo restaurado coincide con el sembrado, y salir distinto de 0 en caso contrario. La fila testigo va en una tabla propia, `ensayo_testigo`, dentro de `snipeit`, y `restored_rows` es `SELECT COUNT(*)` sobre ella.

5. **Tarea 2: la verificación no comprueba lo que dice comprobar.** `verificar.sh` guarda solo el código de salida. Que «la salida contiene `seeded_rows=1`…» no lo verifica nadie. La segunda verificación cuenta las apariciones de `scripts/…py` con `grep -c`, y un comentario basta para pasarla.
   **Corrección:** usar un comando que falle si faltan las líneas:
   `bash -c 'set -o pipefail; /home/cesar/bin/carga-segura ensayo-hefesto-activos-snipeit-mariadb -- bash tests/ensayo-restauracion.sh 2>&1 | tee /tmp/ensayo-activos.out; rc=$?; [ $rc -eq 0 ] && grep -qx seeded_rows=1 /tmp/ensayo-activos.out && grep -qx tables_after_drop=0 /tmp/ensayo-activos.out && grep -qx restored_rows=1 /tmp/ensayo-activos.out && grep -qE "^restored_files=1 \(storage\)$" /tmp/ensayo-activos.out'`.
   El `grep -c` debe ignorar comentarios: `grep -vE '^\s*#' tests/ensayo-restauracion.sh | grep -cE 'python3 .*scripts/(backup|check_backup|restore)\.py'`.

6. **Tarea 1: la verificación usa `$TMP_ENV` sin definirlo.** El plan lo describe en prosa, pero la orden que recibe `verificar.sh` no lo crea, así que llega vacía.
   **Corrección:** hacer la orden autocontenida:
   `bash -c 'set -e; T=$(mktemp); trap "rm -f $T" EXIT; sed -E "s/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$T"; bats tests/receta.bats; docker compose --env-file "$T" -f deploy/compose.yaml config -q'`.
   **Riesgo adicional:** `deploy/compose.yaml` es un `include` de `../compose.yaml`, y Compose puede cargar el `.env` del directorio incluido, es decir, la raíz del worktree. Para no leer un `.env` real, renderizar en una copia temporal de `compose.yaml` y `deploy/` que no tenga `.env`.

7. **Tarea 1: el test de receta ya pasa antes de empezar.** `deploy/compose.yaml:1-2` tiene la forma (A) y `deploy/.env.example:1-7` ya declara `APP_KEY`, `ASSETS_HOST`, `DB_PASSWORD` y `DB_ROOT_PASSWORD`. No hay fase roja y el test no detecta nada nuevo.
   **Corrección:** declararlo como test de contrato sin fase roja, para que la revisión no lo rechace. Añadir también un test de que toda variable de `deploy/.env.example` existe en `compose.yaml` o en la lista de Coolify. Hoy `DB_VOLUME` y `STORAGE_VOLUME` (`deploy/.env.example:6-7`) no aparecen en `compose.yaml`: o se documentan como usadas por Coolify o se eliminan.

8. **Tarea 3: el plan contradice el catálogo actual y su test es débil.**
   - `catalogo.yaml:21-25` ya tiene `despliegue`, con un texto de `verificado` distinto al que dicta el plan.
   - `catalogo.yaml:30-34` (`respaldo.prueba`) ya afirma un ensayo con `restored_rows=1` que el repositorio no contiene.
   - El test busca claves sueltas como `licencia`, `estado:` y `url:`, que ya están; solo `ensayo_resultado:` es nueva, y no se revisa su contenido.

   **Corrección:**
   - conservar el `despliegue.verificado` existente;
   - sustituir el texto de `respaldo.prueba` por uno que remita a `ensayo_resultado`, para no dejar dos afirmaciones sin respaldo;
   - el test debe leer el YAML con Python y afirmar que `respaldo.ensayo == "tests/ensayo-restauracion.sh"`, que ese archivo existe, y que `respaldo.ensayo_resultado` contiene `restored_rows=1` y `tables_after_drop=0`;
   - fijar la clave del digest: `software.digest: sha256:973da940…`, copiada literal de `compose.yaml:21`.

9. **Tarea 4: no está claro qué cambiar en la CI.** El paso «La receta de deploy renderiza» (`.github/workflows/ci.yml:70-80`) usa el `.env.example` de la raíz, que tiene valores, no `deploy/.env.example`. Así, la CI nunca detecta que a la receta le falte una variable.
   **Corrección:** añadir un paso nuevo, sin editar los que existen, que renderice `deploy/compose.yaml` con `deploy/.env.example` y los vacíos sustituidos. Añadir también un paso nuevo con `shellcheck -S warning` y `bash -n` sobre `tests/*.sh`.

10. **`VALIDACION.txt` queda sin decisión.** El diagnóstico dice FALTA y la Tarea 2 dice «si existe», así que el implementador no lo creará. Sin embargo, el preámbulo lo presenta como objeción incorporada.
    **Corrección:** decidirlo explícitamente. O se crea en la Tarea 2 con fecha, comando y las cuatro líneas reales del ensayo, o se pasa a «Fuera de alcance».

11. **Tarea 2: un receptor `age` heredado puede colarse en el ensayo.** `respaldo_contrato.py:87-91` lee `AGE_RECIPIENT` y `SOPS_AGE_RECIPIENT` del entorno.
    **Corrección:** el ensayo hace `unset AGE_RECIPIENT SOPS_AGE_RECIPIENT`. Si se ejercita el cifrado, debe exportar solo una clave pública creada con `age-keygen` en el directorio temporal, que se borra en el `trap`.

PLAN_LISTO
