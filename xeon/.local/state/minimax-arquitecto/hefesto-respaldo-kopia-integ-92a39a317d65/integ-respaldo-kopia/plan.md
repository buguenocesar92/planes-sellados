# Plan: integración del kit `hefesto-respaldo-kopia` (grupo A del traspaso de MVP a Hefesto)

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
compose.tls.yaml
compose.yaml
config/README.md
ejemplos/01-politica-retencion.ejemplo.json
ejemplos/02-respaldo-docker-volume.DEMOSTRACION.sh
ejemplos/03-usuarios-repositorio-servidor.ejemplo.txt
ejemplos/README.md
scripts/coolify-check.sh
scripts/crear-repositorio.sh
scripts/lib.sh
scripts/respaldar.sh
scripts/restaurar-desde-cero.md
scripts/restaurar.sh
scripts/verificar.sh
tests/coolify-check.bats
tests/lib.bats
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-respaldo-kopia -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-respaldo-kopia 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-respaldo-kopia 2 '/home/cesar/bin/carga-segura ensayo-hefesto-respaldo-kopia -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-respaldo-kopia 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-respaldo-kopia 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-respaldo-kopia 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-respaldo-kopia final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-respaldo-kopia final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-respaldo-kopia final 'universal-pattern-detector --with-semgrep .'` → sale 0.
Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni se excluye
ningún archivo para pasar.

## Fuera de alcance

- No modificar el software de terceros ni sus versiones de imagen.
- No tocar el repositorio del portal ni el bundle del catálogo; no tocar otros kits ni los checkouts de `~/Dev/personal/mvp`.
- No desplegar en Coolify ni llamar a su API. No push, no PR, no `gh`, no red salvo la descarga de imágenes del ensayo.
- No leer, crear ni imprimir `.env` reales; no tocar `.githooks` ni la configuración de hooks.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía verificar.sh).
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, sin atribución a IA.

## Zona sensible
Este kit guarda secretos, credenciales, material cifrado o documentos con efecto legal o tributario. Por eso:
- No lo construye MiniMax: lo construye sonnet o Codex.
- La aprobación de la revisión es provisional hasta que la confirme otra casa (Codex desde el 10-dic; nunca la misma que construyó).
- El ensayo de restauración usa solo datos sintéticos generados por el propio ensayo: ninguna clave, certificado, bóveda ni documento real, y ninguna clave de cifrado fija en el repo.
- Si el respaldo del kit va cifrado, el ensayo prueba además que restaurar con una clave incorrecta falla con salida distinta de 0.

## Correcciones obligatorias de la crítica del plan (Opus, 6-dic)

La crítica de este plan (sha256 `7e80f58c2787c0d9dcdce218cd54b49a23dd56db58629f6c1c926a66e47f8084`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Revisé el plan contra el kit real en `hefesto/main`, que es el mismo commit que `HEAD` (7401bd8). El plan sale de una plantilla pensada para kits con base de datos y scripts en Python. Este kit es Kopia: no tiene base de datos, no tiene Python y su contrato de respaldo está en shell. Las Tareas 2 y 4 y la verificación final, tal como están escritas, no se pueden cumplir. Si el implementador las sigue al pie de la letra, tendrá que inventarse archivos `.py` para que los comandos pasen.

**Objeciones**

1. **La Tarea 2 apunta a archivos que no existen.** Pide llamar a `scripts/backup.py`, `check_backup.py` y `restore.py`. En el repo no hay ningún `*.py`: el contrato real es `scripts/crear-repositorio.sh`, `scripts/respaldar.sh`, `scripts/restaurar.sh` y `scripts/verificar.sh`, con `scripts/lib.sh` como base.
   - **Corrección:** reescribir el contrato de la Tarea 2 sobre esos scripts. Los códigos de salida reales son:
     - `restaurar.sh`: 0 si restaura, 1 si falla; con destino ocupado y sin `--force` también sale con 1 (`restaurar.sh:152-173`).
     - `verificar.sh`: 0, 1, 2 o 3.
     - En lugar de `manifest.json` existe `manifiestos/<corrida>.manifiesto.json` con su `.sha256` (`lib.sh:189-202`).
   - Quitar `--confirmar CONFIRMAR_RESTAURACION`, `restore-report.json` y "check_backup sale 4", que no existen en este kit.
   - Quitar toda mención a `backup.py`, `check_backup.py` y `restore.py`.

2. **El kit tiene un defecto que impide respaldar y restaurar en el modo por defecto, y el plan no lo menciona.** `kopia()` (`scripts/lib.sh:154-165`) hace `docker run --rm` montando solo `/app/config` y `/app/cache`.
   - `respaldar.sh:140` pasa a `kopia snapshot create` rutas del host que no existen dentro del contenedor.
   - `restaurar.sh:210` restaura dentro de un contenedor efímero, y lo restaurado se pierde.
   - El ensayo no puede salir 0 honestamente sin arreglar esto.
   - **Corrección:** añadir a la Tarea 2 un arreglo mínimo, con su test bats que simule `docker` como hace `tests/lib.bats`:
     - montar cada `--fuente` en `respaldar.sh` como `-v "$f:$f:ro"`;
     - montar el destino en `restaurar.sh` como `-v "$DESTINO:$DESTINO"`;
     - pasar los montajes con una variable o argumento de `kopia()`, sin cambiar las llamadas que ya existen.
   - El test debe comprobar que aparece `-v /ruta:/ruta:ro`, y debe fallar antes del arreglo.

3. **Las salidas que exige el ensayo hablan de una base de datos que no existe.** El plan pide imprimir `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`.
   - **Corrección:** la salida exacta debe ser `seeded_files=<n>`, `files_after_wipe=0`, `restored_files=<n>` y `sha256_match=1`. Esta última sale de comparar el sha256 de cada archivo sembrado con el restaurado.
   - El ensayo debe usar `crear-repositorio.sh`, `respaldar.sh --fuente <dir>` y `restaurar.sh <id> <destino-vacío>` del kit, nunca `kopia` directo.
   - Hay que fijar `KOPIA_STORAGE_TYPE=filesystem` con `KOPIA_FILESYSTEM_PATH=/app/config/repo-ensayo`, dentro del volumen efímero. Si no, la ruta tampoco está montada, por el mismo problema del punto 2.
   - Las verificaciones de la Tarea 2 deben buscar esas cadenas, no las de filas de tabla.

4. **El ensayo puede tocar volúmenes reales del host.** `kopia()` usa `${VOLUME_PREFIX:-hefesto}-kopia-config` y `-kopia-cache` (`lib.sh:158-159`). Si el ensayo no fija el prefijo, monta los volúmenes `hefesto-kopia-*` de producción o de otras pruebas, y puede crear o conectar un repositorio ahí.
   - Además, los `docker run --rm` de `kopia()` crean contenedores sin nombre, cosa que contradice la regla "nombre con `ensayo-`" de `## Docker permitido`.
   - **Corrección:**
     - exigir `VOLUME_PREFIX=ensayo-kopia-$$` en el `.env` sintético;
     - el `trap` hace `docker volume rm` solo de `ensayo-kopia-$$-kopia-{config,cache}`;
     - un test previo comprueba que el ensayo nunca contiene la cadena `hefesto-kopia`;
     - en `## Docker permitido`, aceptar contenedores efímeros sin nombre de `kopia()` con `--rm`, siempre que lleven volúmenes `ensayo-*`.

5. **La prueba de cifrado de la zona sensible queda sin definir.** El plan exige que restaurar con una clave incorrecta falle, pero no dice cómo. En Kopia el cifrado lo da `KOPIA_PASSWORD`.
   - **Corrección:** el ensayo repite `restaurar.sh` con otra `KOPIA_PASSWORD` sobre un destino vacío nuevo. Debe salir distinto de 0, dejar el destino sin archivos e imprimir `wrong_password_rc=<n≠0>`.
   - La `KOPIA_PASSWORD` sintética se genera con `openssl rand` en cada corrida y nunca se imprime.

6. **Las verificaciones fallan siempre o premian archivos falsos.**
   - `python3 -m py_compile scripts/*.py` (Tarea 2, línea 139, y verificación final, línea 167) falla siempre porque el glob no encuentra nada.
   - `grep -cE "scripts/(backup|check_backup|restore)\.py" ... -ge 3` obliga a escribir referencias a archivos inexistentes.
   - **Corrección:**
     - cambiar ambos por `bash -n scripts/*.sh tests/*.sh && shellcheck -S warning scripts/*.sh tests/*.sh`;
     - cambiar el conteo por `grep -cE 'scripts/(crear-repositorio|respaldar|restaurar)\.sh' tests/ensayo-restauracion.sh` con mínimo 3.

7. **La verificación final no corre los tests que ya existen.** Solo ejecuta `bats tests/receta.bats`, así que un cambio en `lib.sh` (punto 2) podría romper `tests/lib.bats` o `tests/coolify-check.bats` sin que nadie lo vea.
   - **Corrección:** la verificación final pasa a ser `bats tests/ && bash scripts/coolify-check.sh`. El chequeo de Coolify garantiza que no aparezcan `ports`, binds fuera del kit ni `name:` en la raíz.

8. **Tarea 4: el diagnóstico es ambiguo y la copia de gokapi no sirve.** Dice `workflows: ```, que en realidad significa que no hay ninguno: el repo no tiene `.github/`. Copiar el workflow de gokapi metería pasos de Python o de base de datos que aquí no aplican. Además no está comprobado que `hefesto/main` de gokapi tenga `.github/workflows/ci.yml`: el subagente solo lo vio en otra rama y no pudo leer `hefesto/main` sin git.
   - **Corrección:** escribir el contenido exacto de `.github/workflows/ci.yml`:
     - `permissions: contents: read`;
     - job `checks` con `bash -n` y `shellcheck -S warning` sobre `scripts/*.sh tests/*.sh`;
     - `bats tests/`;
     - `bash scripts/coolify-check.sh`;
     - render de `docker compose --env-file <plantilla con __PLACEHOLDER__> -f deploy/compose.yaml config -q`;
     - `gitleaks` 8.18.4 fijado por versión, descargado y verificado con checksum.
   - Quitar las menciones al job `trivy`, que no existe.

9. **Tarea 1: faltan variables en la receta.**
   - `VOLUME_PREFIX` se usa en `compose.yaml:134-139` y en `lib.sh:158`, pero no aparece en ningún `.env.example`. El README de Coolify exige usar el mismo prefijo en el servidor y en los scripts. Con la regla "las `${VAR:-x}` pueden omitirse", quedaría fuera.
   - **Corrección:** exigir `VOLUME_PREFIX=` en `deploy/.env.example`, con un test bats que lo compruebe.
   - `deploy/README.md` debe explicar que los scripts de operación leen el `.env` de la raíz (`cargar_env`), cuya plantilla es el `.env.example` raíz, y no `deploy/.env.example`.
   - Debe aclarar también si la receta cubre `compose.tls.yaml`, que pide `KOPIA_TLS_FINGERPRINT:?`. Si no lo cubre, decirlo en el README y en `## Fuera de alcance`.

10. **Hay un defecto de seguridad sin cubrir: la contraseña de ejemplo pasa el chequeo.** `crear-repositorio.sh:38` busca `cambia-esto*`, pero `.env.example` usa `cambie-esto-...` (líneas 64, 68 y 76). El chequeo nunca salta, y el repositorio puede crearse cifrado con una clave pública. Es justo el tipo de cosa que el objetivo "secretos limpios" debería atrapar.
    - **Corrección:** añadir a la Tarea 2 (o a una nueva) el cambio a `cambi[ae]-esto*` y un test bats con `docker` simulado. Con `KOPIA_PASSWORD=cambie-esto-x`, el script debe salir distinto de 0 sin llegar a llamar a `docker`. Ese test debe fallar contra el código actual.

11. **Tarea 3: el catálogo copiaría una forma que no aplica.** Copiar la forma de gokapi arrastra `respaldo.scripts` con nombres `.py`. Además, el test acepta cualquier línea con `licencia` o `estado:`, y un `ensayo_resultado` de relleno.
    - **Corrección:**
      - `respaldo.scripts` lista los cuatro `.sh` reales;
      - `software.version: 0.23.1` y la imagen con el digest de `compose.yaml:20`;
      - `licencia: Apache-2.0`, según `LICENCIAS.md:8-18` (incluye rclone, `:56-68`).
    - Endurecer el test:
      - `grep -qE '^[[:space:]]+licencia:[[:space:]]*Apache-2\.0'`;
      - `grep -qE 'ensayo_resultado:.*restored_files=[1-9].*sha256_match=1'`;
      - `grep -qE 'sha256:89fd95ee'`.

12. **Un detalle práctico del ensayo: los permisos.** El contenedor de Kopia corre como root (`VERSION.md:76-90`), así que los archivos restaurados en el host quedan de root y el `rm -rf` del `trap` puede fallar.
    - **Corrección:** el ensayo limpia el destino con `docker run --rm -v "$DEST:/d" <IMAGE_KOPIA> ...`, o pasa `--user "$(id -u):$(id -g)"` mediante la variable de montajes del punto 2. Además, el ensayo debe comprobar al salir que no quedó ningún volumen `ensayo-kopia-$$*`.

13. **Las referencias del plan no sirven.** El plan obliga a leer gokapi, kimai y listmonk, y la plantilla `_integracion-5dic/ensayo_restauracion.sh`, que existe pero es para PostgreSQL con `backup.py`. Ninguna se parece a este kit.
    - **Corrección:** quitarlas o marcarlas como "solo forma de `receta.bats` y del catálogo". La referencia del ensayo es `scripts/restaurar-desde-cero.md` y `docs/05-RESPALDOS-Y-RESTAURACION.md` del propio kit.

PLAN_LISTO
