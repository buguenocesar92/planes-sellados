# Plan: integración del kit `hefesto-apps-internas-appsmith` (grupo A del traspaso de MVP a Hefesto)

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
- workflows: `ci.yml ` · `.gitleaks.toml`: FALTA

Archivos versionados (sin .github, docs ni sql):
```
.env.example
.githooks/strix-guard.sha256
.gitignore
LICENCIAS.md
README.md
VERSION.md
catalogo.yaml
compose.yaml
config/compose.coolify.yaml
deploy/.env.example
deploy/README.md
deploy/compose.yaml
ejemplos/01-panel-de-pedidos/README.md
ejemplos/01-panel-de-pedidos/carga-demo.sql
ejemplos/01-panel-de-pedidos/consultas.sql
ejemplos/01-panel-de-pedidos/esquema.sql
ejemplos/02-consola-de-soporte/README.md
ejemplos/02-consola-de-soporte/carga-demo.sql
ejemplos/02-consola-de-soporte/consultas.sql
ejemplos/02-consola-de-soporte/esquema.sql
ejemplos/README.md
ejemplos/postgres/rol-solo-lectura.sql
scripts/backup.py
scripts/check_backup.py
scripts/coolify-check.sh
scripts/lib-comun.sh
scripts/respaldo.sh
scripts/respaldo_contrato.py
scripts/restaurar.sh
scripts/restore.py
tests/backup_restore.bats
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-apps-internas-appsmith -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-apps-internas-appsmith 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-apps-internas-appsmith 2 '/home/cesar/bin/carga-segura ensayo-hefesto-apps-internas-appsmith -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-apps-internas-appsmith 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-apps-internas-appsmith 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-apps-internas-appsmith 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-apps-internas-appsmith final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-apps-internas-appsmith final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-apps-internas-appsmith final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `358979b3f75aebc4f2d72ab531ff9d3226ac60fc649e20c78ba684196ddcbb1c`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Revisé el plan contra el código del worktree. Encontré 10 objeciones; las tres primeras impiden que el plan funcione tal como está escrito.

1. **El ensayo de la Tarea 2 no encaja con este kit.** El plan exige una base en un contenedor efímero, una "fila testigo", borrar una tabla y las líneas `seeded_rows/tables_after_drop/restored_rows`. Pero este kit no tiene base externa:
   - `compose.yaml:33-77` declara un solo servicio con MongoDB embebido dentro del volumen `appsmith-stacks`.
   - `scripts/backup.py:9` solo empaqueta un directorio (`--source-dir`).
   - `respaldo_contrato.py:50` declara `database: mongodb-embedded`.

   No existe "tabla" que borrar, y no hay rol, TLS ni CA que configurar. El implementador inventará una base PostgreSQL ajena al kit o un ensayo vacío.
   **Corrección:** reescribir el apartado para este kit con esta secuencia:
   1. Levantar `appsmith/appsmith-ce` con el digest de `compose.yaml:42` sobre un volumen `ensayo-appsmith-$$` y esperar a que el healthcheck dé `healthy`.
   2. Sembrar 1 documento con `docker exec <c> sh -c 'mongosh "$APPSMITH_DB_URL" --quiet --eval ...'`, en una colección `ensayo_testigo`.
   3. `docker stop` del contenedor.
   4. `docker cp <c>:/appsmith-stacks "$TMP/src"`, seguido de `python3 scripts/backup.py --source-dir "$TMP/src" --output ... --env-file "$TMP/.env"`.
   5. `check_backup.py`, luego `restore.py --destination "$TMP/dest" --confirmar CONFIRMAR_RESTAURACION`.
   6. Copiar `dest` a un volumen nuevo y arrancar otro contenedor.
   7. Contar el documento.

   Las salidas exigidas pasan a ser `seeded_docs=1`, `docs_after_wipe=0`, `restored_docs=1` y `restored_files=<n> (appsmith-stacks)`. Hay que borrarlas también de las verificaciones de las Tareas 2 y 3.
   Si se descarta el contenedor real por coste (imagen de varios GB y varios GB de RAM bajo `carga-segura`), el plan debe decirlo de forma explícita. En ese caso el árbol sintético debe reproducir la estructura real: `configuration/docker.env`, `data/mongodb/…`, `data/redis/…`, `data/postgres/…`, `logs/…`. Y la sección «Docker permitido» sobra para el ensayo.

2. **Defecto real que el plan no nombra: el respaldo de un volumen real siempre falla.**
   - `respaldo_contrato.py:47` solo excluye los archivos cuyo nombre es exactamente `.env`.
   - El volumen real contiene `/appsmith-stacks/configuration/docker.env` (`compose.yaml:64`), con secretos.
   - `secreto()` (`respaldo_contrato.py:55`) marca cualquier nombre que termine en `.env`. Por eso `verificar` (`:75-76`) sale con 4 en cualquier volumen real.
   - El test actual `tests/backup_restore.bats:5-6` no lo detecta porque usa `appsmith/data/record`.

   Además, `docker.env` viaja en claro dentro del tar, lo que rompe el contrato de que el `.env` nunca salga en claro.
   **Corrección:** añadir una subtarea explícita, con un test bats rojo que siembre `configuration/docker.env` y espere salida 0 sin `docker.env` en el tar. Hay que decidir una de dos opciones:
   - excluir `docker.env` del tar y documentar en `deploy/README.md` cómo se regenera tras restaurar, incluidas las credenciales internas de Mongo que la imagen genera ahí. Esto hay que verificarlo, no suponerlo;
   - cifrarlo con age.

   El ensayo del punto 1 debe cubrir este caso.

3. **La Tarea 1 rompe la CI y la Tarea 4 prohíbe arreglarla.**
   - `deploy/.env.example:3-7,11-12` tiene valores (`GENERAR_EN_COOLIFY`, URL, `true`). El test "solo declara nombres" obliga a vaciarlos, aunque el plan dice "completar, no reescribir".
   - `ci.yml:25` renderiza con `--env-file deploy/.env.example` tal cual. Con `APPSMITH_ENCRYPTION_PASSWORD=` vacío, `${VAR:?…}` (`compose.yaml:94-95`) falla, porque `:?` también rechaza el valor vacío.
   - La Tarea 4 dice que "el ÚNICO cambio permitido es añadir".

   **Corrección:**
   - En la Tarea 1, decir explícitamente que se vacían todos los valores de `deploy/.env.example`.
   - En la Tarea 4, autorizar a modificar el paso de `ci.yml:24-25` para que haga `sed -E 's/^([A-Za-z_][A-Za-z0-9_]*=)$/\1__PLACEHOLDER__/' deploy/.env.example > "$RUNNER_TEMP/env"` y renderice con ese archivo.

4. **El catálogo choca con las claves existentes.** `catalogo.yaml:3-8` ya tiene `estado: pendiente_despliegue`, `url: null` y `recipe:` en la raíz, además de `coolify.verificado`. El plan pide "conservar claves" y a la vez exige `^receta:` y un bloque `despliegue:` con `estado`/`url`. El resultado sería tener las claves duplicadas: `recipe` y `receta`, y dos campos `estado`.
   Además, el test es débil: `'estado:'` y `'url:'` ya pasan por las claves de la raíz, y `'licencia'` se cumple con cualquier comentario.
   **Corrección:**
   - Dar el mapeo exacto: renombrar `recipe` a `receta`, mover `estado`/`url`/`coolify` dentro de `despliegue:`, o lo contrario, pero decidido en el plan.
   - Validar la estructura con un parser real, por ejemplo `python3 -c 'import yaml,sys; d=yaml.safe_load(open(sys.argv[1])); assert d["despliegue"]["estado"]=="no-desplegado" and "url" in d["despliegue"] and d["respaldo"]["ensayo"] and d["licencia"]' catalogo.yaml`. Antes hay que confirmar que PyYAML está disponible; si no, usar `yq`.
   - Indicar que la licencia se toma de `LICENCIAS.md` del repo.

5. **La verificación de la Tarea 1 no se puede ejecutar tal cual.** `"$TMP_ENV"` va dentro de comillas simples que ejecuta `verificar.sh`, pero el plan no dice dónde se crea ni se exporta. Si llega vacía, `docker compose --env-file ""` falla.
   **Corrección:** un comando autocontenido:
   `'t=$(mktemp); sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example >"$t"; bats tests/receta.bats && docker compose --env-file "$t" -f deploy/compose.yaml config -q; rc=$?; rm -f "$t"; exit $rc'`.
   Sobra la línea sobre `env_file: .env`: el compose no lo usa.

6. **La salida del ensayo no se comprueba de forma automática.** `verificar.sh` guarda el código de salida; nada verifica que la salida "contiene seeded_rows=1".
   El chequeo `grep -c "scripts/(backup|check_backup|restore)\.py" ≥ 3` pasa con tres comentarios.
   **Corrección:**
   - Que el propio ensayo termine con `exit 1` si algún contador difiere del valor esperado.
   - Que la verificación encadene `| tee "$t" && grep -qx 'restored_docs=1' "$t"`, con la línea correspondiente al punto 1.
   - Que el grep ignore los comentarios, por ejemplo `grep -vE '^\s*#' … | grep -cE '^\s*python3 .*scripts/(backup|check_backup|restore)\.py'`.

7. **El contrato que describe el plan no coincide con el código.** `restore.py` sale con 5 si el destino no está vacío (`respaldo_contrato.py:82`) y con 3 si falta la confirmación (`:84`). Además, `restore-report.json` y `restore-audit.log` se escriben dentro del destino (`:94-97`), es decir, dentro del volumen restaurado.
   **Corrección:**
   - Documentar los códigos 3 y 5 en el contrato.
   - Indicar que `restored_files` excluye esos dos archivos.
   - Explicar en `deploy/README.md` cómo se lleva `dest` a un volumen Docker con nombre (contenedor auxiliar con `-v vol:/dst`), porque `restore.py` escribe en un directorio y no en un volumen.

8. **Hay dos caminos de respaldo y el plan no lo dice.** `scripts/respaldo.sh` (`appsmithctl backup` más copia en frío; `docker.env` incluido a propósito, `:67-68`) y `scripts/respaldo_contrato.py` tienen formatos de paquete distintos: `manifiesto.json` frente a `manifest.json`. El README de despliegue no puede describir los dos como "el" respaldo.
   **Corrección:** declarar en la Tarea 1 cuál es el canónico (debería ser `backup.py` más copia en frío con el servicio parado) y qué papel queda para `respaldo.sh`/`restaurar.sh`.

9. **La Tarea 4 trae restos de la plantilla.** Pide "No toques el job `trivy`", pero `ci.yml` no tiene ningún job `trivy`.
   **Corrección:** quitar esa frase y listar lo único que falta de verdad: `shellcheck -S warning` y `bash -n` sobre `tests/*.sh`, porque `ci.yml:29` solo revisa `scripts/`. Lo demás (gitleaks 8.18.4, `bats tests/`, `permissions`) ya existe.

10. **El diagnóstico no fija la base.** El plan dice "Base de la rama: `hefesto/develop`", pero el worktree está en `feature/integracion-ensayo-6dic` sobre `7697437`.
    **Corrección:** añadir como paso 0 `git merge-base --is-ancestor hefesto/develop HEAD` (o el SHA exacto medido) y abortar si no coincide.

PLAN_LISTO
