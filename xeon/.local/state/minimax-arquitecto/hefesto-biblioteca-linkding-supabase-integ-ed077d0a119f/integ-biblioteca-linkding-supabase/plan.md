# Plan: integración del kit `hefesto-biblioteca-linkding-supabase` (grupo A del traspaso de MVP a Hefesto)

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
- `scripts/backup.py`: presente · `scripts/restore.py`: FALTA · `scripts/check_backup.py`: presente
- `tests/receta.bats`: FALTA · `tests/ensayo-restauracion.sh`: FALTA
- workflows: `ci.yml ` · `.gitleaks.toml`: presente

Archivos versionados (sin .github, docs ni sql):
```
.env.example
.gitattributes
.githooks/strix-guard.sha256
.gitignore
.gitleaks.toml
README.md
certs/README.md
compose.bootstrap.yaml
compose.yaml
examples/demo-bookmarks.html
ops/custom.py
ops/preflight.sh
ops/preflight.sql
scripts/backup.py
scripts/check_backup.py
scripts/configure.py
scripts/coolify-check.sh
scripts/respaldo_contrato.py
scripts/restore_db.py
scripts/restore_files.py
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-biblioteca-linkding-supabase -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-biblioteca-linkding-supabase 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-biblioteca-linkding-supabase 2 '/home/cesar/bin/carga-segura ensayo-hefesto-biblioteca-linkding-supabase -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-biblioteca-linkding-supabase 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-biblioteca-linkding-supabase 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-biblioteca-linkding-supabase 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-biblioteca-linkding-supabase final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-biblioteca-linkding-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-biblioteca-linkding-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `713e7fa30cfb28982ae8bf4179ecdbb9bd36d2f29aa63894debb17abd6614c54`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

He revisado el plan contra el código real: `compose.yaml`, `scripts/*.py`, `ops/preflight.sh`, `ci.yml` y `tests/backup_restore.bats`. Encontré 12 objeciones. Las tres primeras impiden cumplir el plan o pueden tocar recursos reales del host.

## Objeciones

**1. `scripts/restore.py` no existe: la restauración está dividida en dos scripts, y el plan no lo dice.**
- El diagnóstico marca `restore.py` como FALTA (plan:28) sin explicar que existen `scripts/restore_db.py` y `scripts/restore_files.py`.
- El ensayo (plan:132) y el contrato (plan:120, 125) mandan llamar a `scripts/restore.py`. Un implementador literal creará un `restore.py` nuevo, y eso contradice "no reescribirlos".
- **Corrección:** en el diagnóstico, escribir que la restauración está dividida en `restore_db.py` (`restore_db.py:30-67`) y `restore_files.py` (`restore_files.py:28-61`), y que no se crea `restore.py`. El ensayo llama a `python3 scripts/restore_db.py <respaldo> --confirmar CONFIRMAR_RESTAURACION` y a `python3 scripts/restore_files.py <respaldo> --confirmar CONFIRMAR_RESTAURACION`, en ese orden, como pide el mensaje de `restore_db.py:66`.

**2. El chequeo de la Tarea 2 (plan:141) pasaría aunque el ensayo no restaurara nada.**
- `grep -cE "scripts/(backup|check_backup|restore)\.py" ... -ge 3` cuenta líneas, no scripts distintos. Tres menciones de `backup.py` bastan para pasarlo, y nunca encuentra `restore_db.py`.
- **Corrección:** cuatro comprobaciones separadas:
  - `grep -q 'scripts/backup\.py'`
  - `grep -q 'scripts/check_backup\.py'`
  - `grep -q 'scripts/restore_db\.py'`
  - `grep -q 'scripts/restore_files\.py'`
- Además, prohibir comandos de volcado directos: `! grep -qE '(^|[^_])(pg_dump|pg_restore)[[:space:]]' tests/ensayo-restauracion.sh`.

**3. Riesgo de pisar el volumen y el proyecto reales del host.**
- El volumen se llama `${VOLUME_PREFIX:-hefesto-biblioteca}-files` (`compose.yaml:87`) y es global en Docker. El nombre del proyecto compose sale del nombre del directorio.
- Si el `.env` sintético no fija `VOLUME_PREFIX` (o lo toma de `.env.example`, que trae `hefesto-biblioteca`), el ensayo vaciaría y reescribiría `hefesto-biblioteca-files`. Ese volumen puede existir en el Xeon, y `restore_files.py:53-55` le cambia el propietario.
- **Corrección:** el `.env` sintético debe fijar `VOLUME_PREFIX=ensayo-biblioteca-$$`. El script debe exportar `COMPOSE_PROJECT_NAME=ensayo-biblioteca-$$` antes de cualquier `docker compose`. El `trap` debe ejecutar `docker compose down -v --remove-orphans` sobre ese proyecto y `docker volume rm ensayo-biblioteca-$$-files`.
- Añadir una aserción al inicio: `[[ "$VOLUME_PREFIX" == ensayo-* ]] || exit 1`.

**4. No se dice cómo llega `dbtools` a la base efímera.**
- `backup.py` y `restore_db.py` usan `docker compose run dbtools`, que conecta a `PGHOST=${DB_HOST}` desde la red del proyecto (`compose.yaml:2`). Un `docker run` suelto de Postgres no está en esa red, y `127.0.0.1` no sirve desde dentro del contenedor.
- **Corrección:** en la copia temporal, crear un `compose.override.yaml` con un servicio `ensayo-db` (imagen `postgres:17-alpine` con el mismo digest), con TLS y el certificado de servidor montado. Los scripts llaman a `docker compose` sin `-f`, así que el override se carga solo.
- Fijar `DB_HOST=ensayo-db` y generar el certificado con `subjectAltName=DNS:ensayo-db`.
- Mantener `DB_SSLMODE=verify-full` y escribir la CA en `<copia>/certs/ca.crt`, que es el bind `./certs:/certs:ro`.

**5. Postgres 17 no deja crear tablas en `public` a un rol que no es su dueño.**
- El rol por defecto es `linkding_app` (`compose.yaml:5`). `restore_db.py:59-61` restaura con ese rol sobre `--dbname=postgres` (fijo), y la siembra también la haría ese rol. Sin ajuste, fallan con "permission denied for schema public".
- **Corrección:** en la inicialización de `ensayo-db`:
  - `CREATE ROLE linkding_app LOGIN PASSWORD '<aleatoria>'`;
  - `GRANT USAGE, CREATE ON SCHEMA public TO linkding_app` en la base `postgres`;
  - `DB_NAME=postgres`, porque `restore_db.py:61` fija `--dbname=postgres` aunque `DB_NAME` diga otra cosa.

**6. No se decide entre base sintética o Linkding real.**
- El plan deja la decisión abierta (plan:136-137). Arrancar `app` exige que pase `preflight`, que pide `SUPABASE_DEDICATED_CONFIRMED=true` y `SUPABASE_DATA_API_DISABLED=true` y ejecuta `preflight.sql` (`ops/preflight.sh:3-4,25`). Esa consulta probablemente asume Supabase, y `bootstrap.sh` además descarga y migra.
- **Corrección:** fijarlo. El ensayo no arranca `app`; siembra la tabla sintética `public.ensayo_testigo(id int primary key, nota text)` con 1 fila, vía `docker compose run --rm --no-deps -T --entrypoint psql dbtools`. La cabecera del script declara el límite: "no prueba las migraciones de Linkding ni `preflight.sql`".
- "Siembra 1 archivo por volumen": el único volumen es `files`, y se siembra con `filetools`. La línea esperada es entonces `restored_files=1 (files)`.

**7. "Vacía los volúmenes" es ambiguo.**
- `restore_files.py:48-51` exige que `/files` no tenga ninguna entrada, y `restore_db.py:42-46` exige que `public` no tenga tablas.
- **Corrección:** borrar la tabla con `DROP TABLE public.ensayo_testigo`, medir `tables_after_drop` con la misma consulta de `restore_db.py:43`, y vaciar el volumen con `docker compose down -v` seguido de `docker compose run --rm --no-deps permissions`, que lo recrea vacío.

**8. La verificación de la Tarea 2 no comprueba la salida.**
- `verificar.sh` guarda el código de salida, pero "la salida contiene…" (plan:139-140) no lo comprueba nadie.
- **Corrección:** comando de verificación así:

  ```
  out=$(/home/cesar/bin/carga-segura ensayo-hefesto-biblioteca-linkding-supabase -- bash tests/ensayo-restauracion.sh) && printf '%s\n' "$out" && for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 'restored_files=1 (files)'; do grep -qxF "$l" <<<"$out" || exit 1; done
  ```

**9. Falta probar las ramas negativas del contrato que el plan dice "probado".**
- **Corrección:** el ensayo también debe comprobar:
  - `restore_db.py <respaldo>` sin `--confirmar` sale 3 (`respaldo_contrato.py:326-327`);
  - `restore_db.py` sobre una base con tablas sale distinto de 0 y no cambia el conteo;
  - `check_backup.py` sobre una copia con un byte alterado en `public.dump` sale 2;
  - el respaldo no contiene `.env` ni valores del `.env` sintético: `grep -R -F "$DB_PASSWORD" <respaldo>` debe fallar.

**10. Tarea 1: la forma de `deploy/compose.yaml` queda abierta, aunque solo vale la (A).**
- El plan dice "se conserva la que ya tenga el kit" (plan:81), pero el kit no tiene `deploy/`.
- **Corrección:** fijar la forma (A), porque existe `compose.yaml` en la raíz: el archivo contiene `include:` y `  - ../compose.yaml`.
- Fijar el contenido exacto de `deploy/.env.example`: `DB_HOST=`, `DB_PASSWORD=`, `APP_HOST=`, más las opcionales vacías `DB_NAME=`, `DB_USER=`, `DB_SSLMODE=`, `VOLUME_PREFIX=`, `SUPABASE_DEDICATED_CONFIRMED=`, `SUPABASE_DATA_API_DISABLED=`.
- Riesgo a anotar: con las opcionales vacías, `${DB_SSLMODE:-verify-full}` toma el valor por defecto, así que el render es correcto.

**11. El test de catálogo de la Tarea 3 es débil.**
- `'licencia'`, `'estado:'` y `'url:'` sin anclar coinciden con comentarios, y `ensayo_resultado` no se contrasta con nada.
- **Corrección:** anclar las claves (`'^[[:space:]]+estado:[[:space:]]*no-desplegado'`, `'^[[:space:]]+url:[[:space:]]*null'`) y añadir:
  - `grep -qE 'ensayo_resultado:.*seeded_rows=1.*restored_rows=1' "$RAIZ/catalogo.yaml"`;
  - `[ -f "$RAIZ/tests/ensayo-restauracion.sh" ]`.
- La licencia de Linkding es MIT, pero el implementador debe verificarla con `git show` o con el LICENSE upstream, no darla por supuesta.

**12. Detalles menores.**
- **(a)** `$S` no está definido en el plan. Añadir `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **(b)** `VALIDACION.txt` figura como FALTA (plan:27), pero la Tarea 2 solo lo actualiza "si existe": nunca se creará. Decidir explícitamente: crearlo o declararlo fuera de alcance.
- **(c)** Defecto previo: `backup.py:33` copia `custom.py` desde la raíz, pero el archivo está en `ops/custom.py`, así que nunca entra al respaldo. Decidir si se corrige con el cambio mínimo `COPIAS = ["ops/custom.py", ...]` (ojo: `shutil.copy2` hacia una subcarpeta exige `mkdir`) o se deja anotado.
- **(d)** Tarea 4: ya están `bats tests/`, gitleaks 8.18.4 y `permissions: contents: read` (`ci.yml:8-9,29,98`). Lo único que falta es shellcheck y `bash -n` sobre `tests/*.sh`, y el render de `deploy/compose.yaml`. Decirlo explícitamente para que no se dupliquen pasos.
- **(e)** `tests/backup_restore.bats` usa el stub `tests/stubs/docker`. Si `bats tests/` corre en una máquina con Docker real, el ensayo `.sh` no se ejecuta (no termina en `.bats`), pero el plan debería afirmar que `receta.bats` no invoca Docker.

PLAN_LISTO
