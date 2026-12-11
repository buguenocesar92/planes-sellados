# Plan: integración del kit `hefesto-traducciones-libretranslate` (grupo A del traspaso de MVP a Hefesto)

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
CATALOGO.md
FUENTES.md
LICENSE-LibreTranslate.txt
README.md
VALIDACION.txt
compose.bootstrap.yaml
compose.rehearsal.yaml
compose.yaml
ejemplos/texto-es.txt
ops/Caddyfile
ops/gateway-start.sh
scripts/backup.py
scripts/check_backup.py
scripts/common.py
scripts/configure.py
scripts/coolify-check.sh
scripts/restore.py
scripts/translate.py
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-traducciones-libretranslate -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-traducciones-libretranslate 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-traducciones-libretranslate 2 '/home/cesar/bin/carga-segura ensayo-hefesto-traducciones-libretranslate -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-traducciones-libretranslate 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-traducciones-libretranslate 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-traducciones-libretranslate 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-traducciones-libretranslate final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-traducciones-libretranslate final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-traducciones-libretranslate final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `ba28d72045d0d419897f2b9b5e7c7f69fb678eb9643ecb3dd7e8662ab7104949`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Contrasté el plan con el código real del kit, en modo solo lectura. La plantilla del plan viene de un kit con base de datos y no encaja con este, que no tiene base: guarda la configuración, dos volúmenes (`keys`, que contiene un SQLite, y `models`) y la copia del `.env`. Las tareas 1, 2 y 4 tienen pasos que no se pueden cumplir tal como están escritos.

1. **La Tarea 2 pide salidas de base de datos que este kit no puede producir.** El plan exige `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1` (plan.md:132,137), pero no hay servicio de base; solo están los volúmenes `keys` y `models` (compose.yaml:88-90). El SQLite vive en `/app/db/api_keys.db`, dentro de `keys` (compose.yaml:22,38).
   **Corrección:** el testigo de filas es un SQLite sintético que el ensayo crea con `python3 -c 'import sqlite3…'`: una tabla `ensayo` con 1 fila. Se copia a `keys` como `api_keys.db` mediante `docker compose run --rm --no-deps -T --entrypoint sh filetools`; la imagen es postgres-alpine y no trae `sqlite3`, por eso se crea en el host y se copia. A `models` se le añade 1 archivo testigo.
   - "Borrar la tabla" significa vaciar ambos volúmenes. `tables_after_drop=0` se mide con `find <vol> -mindepth 1 | wc -l` en los dos.
   - Tras restaurar, se extrae `api_keys.db`, se cuenta con `sqlite3` de Python y se compara el sha256 de cada testigo.
   - La cabecera del script declara el límite: "base sintética; LibreTranslate no se arranca".

2. **El "contrato común" choca con el código y deja las decisiones al implementador.** Sin decisiones explícitas, el implementador o reescribe los scripts o se salta el contrato.
   - `restore.py` no acepta `--confirmar CONFIRMAR_RESTAURACION`: exige exactamente 1 argumento (restore.py:4).
   - `restore.py` no escribe `restore-report.json`.
   - `check_backup.py` no tiene códigos 1/2/4: `SystemExit('texto')` siempre sale con 1, y sin argumento falla con un `IndexError` (check_backup.py:3, common.py:19-23).
   - El manifest usa `product`, `version`, `status` y `sha256`, no `software` ni `base` (backup.py:17). Además, `verify()` rechaza cualquier cambio en esas claves (common.py:19).

   **Corrección:** el plan debe decidir cada punto por separado, una de dos:
   - (a) "No se cambia: el ensayo llama a `restore.py <ruta>` sin `--confirmar`; `check_backup.py` sale 0/1; el manifest se queda con `product`". Queda anotado como brecha en `VALIDACION.txt` y en el catálogo.
   - (b) Si se añade algo, dar el diff exacto: por ejemplo, `--confirmar` como segundo argumento obligatorio sin romper el primero, y el test que lo comprueba.

   Recomiendo (a) por la regla "no modificar el software ni reescribir".

3. **El `.env` sale en claro y el plan no lo resuelve.** `backup.py` copia el `.env` en claro dentro del respaldo (`CONFIG` incluye `.env`: common.py:4; la copia está en backup.py:15-16) y solo imprime "cifrar fuera del servidor". El plan dice "el `.env` nunca sale en claro" y "4 secreto en claro" (plan.md:120) sin decir cómo. El kit no usa age.
   **Corrección:** decidirlo de forma explícita. O se documenta como brecha conocida (contiene `BASIC_AUTH_HASH`, que es un bcrypt, no la contraseña) en `deploy/README.md`, `VALIDACION.txt` y `catalogo.yaml` (`respaldo.env_en_claro: true`), o se especifica un cifrado concreto con su test. Hoy el implementador puede "arreglarlo" a su manera.

4. **El ensayo no fija qué servicios arrancar.** Las frases "deja en marcha solo los servicios que el kit exige" y "base efímera en contenedor propio" (plan.md:125-128) no sirven para este kit. Si `app` llega a arrancar descarga modelos de varios GB, con un `start_period` de 20 minutos (compose.yaml:53).
   **Corrección:** el ensayo nunca hace `up` ni arranca `app` ni `gateway`. Solo usa `docker compose run --rm --no-deps filetools`/`permissions`, que es lo que ya hacen `backup.py` y `restore.py`. `backup.py` tolera que `app` no esté en marcha (backup.py:8-11). La única red permitida es el pull de `postgres:17-alpine` por su digest.

5. **El aislamiento por nombre de proyecto no está especificado.** `dc()` no pasa `-p` (common.py:5), así que el proyecto se llama como el directorio de la copia y los volúmenes como `<dir>_keys` y `<dir>_models`. Un `ensayo-…-$$` aplicado a "contenedores" no evita colisiones ni fugas.
   **Corrección:**
   - Copiar el kit a `$(mktemp -d)/ensayo-traducciones-$$`, sin `.git` ni `.env`.
   - Exportar `COMPOSE_PROJECT_NAME=ensayo-traducciones-$$`, que hereda el subprocess de `dc`.
   - En el `trap`, ejecutar `docker compose --project-directory "$COPIA" -p ensayo-traducciones-$$ down -v --remove-orphans` y luego `rm -rf` de la copia.
   - Comprobar al final que `docker volume ls -q --filter name=ensayo-traducciones-$$` queda vacío.

6. **`.env` sintético.** `compose.yaml` exige `BASIC_AUTH_USER` y `BASIC_AUTH_HASH` con `:?` (compose.yaml:65-66). Además, `backup.py` aborta si falta `.env` (backup.py:5-6) y `restore.py` compara el sha de los demás archivos de `CONFIG` (restore.py:6-8).
   **Corrección:** generar el `.env` en tiempo de ejecución con `BASIC_AUTH_USER=ensayo` y un hash ficticio construido al vuelo, sin literal bcrypt en el script, para que gitleaks no lo marque. Restaurar sobre la misma copia, que tiene los archivos de configuración idénticos, después de vaciar los volúmenes.

7. **No se especifica cómo localizar el respaldo.** `backup.py` crea `backups/<timestamp>` y solo lo imprime (backup.py:7,18).
   **Corrección:** el ensayo lo localiza con `ls -d "$COPIA"/backups/*/ | tail -1` y aborta si no encuentra exactamente uno. Luego ejecuta `python3 scripts/check_backup.py "$B"` antes de `restore.py "$B"`.

8. **La verificación de la Tarea 2 no comprueba las líneas.** `verificar.sh` solo registra el código de salida, así que "la salida contiene…" (plan.md:137) no se verifica en ninguna parte.
   **Corrección:** el ensayo termina con una comparación interna (`[ "$seeded" = 1 ] && [ "$restored" = 1 ] && sha_testigo_igual || exit 1`). Además, el comando de verificación debe ser `… bash tests/ensayo-restauracion.sh | tee /tmp/ensayo.$$ && grep -qx 'restored_rows=1' /tmp/ensayo.$$ && grep -qx 'tables_after_drop=0' /tmp/ensayo.$$`, con `set -o pipefail`.

9. **Tarea 1: con la forma (A), `--env-file` puede no llegar al compose incluido.** Las variables del `include` se interpolan con el `.env` del directorio del archivo incluido (la raíz), no con el `--env-file` del padre. Puede salir verde solo porque existe un `.env` real en la raíz, o fallar con "Configurar usuario". El plan no lo considera (plan.md:110-113).
   **Corrección:** renderizar con las variables exportadas en el entorno (`set -a; . "$TMP_ENV"; set +a; docker compose -f deploy/compose.yaml config -q`). También hay que comprobar que el render es igual que el de la raíz: `diff <(… -f compose.yaml config) <(… -f deploy/compose.yaml config)`, quitando `name:`. Y añadir `bash scripts/coolify-check.sh deploy/compose.yaml`, que existe en el kit (coolify-check.sh:101-104).

   Además, `deploy/.env.example` debe declarar exactamente `BASIC_AUTH_USER=` y `BASIC_AUTH_HASH=`. Conviene decirlo, porque el `.env.example` de la raíz trae valores (.env.example:1-2) y el implementador podría copiarlo.

10. **El test de catálogo de la Tarea 3 pasa con casi cualquier archivo.** `grep -qE 'licencia'`, `'estado:'` y `'url:'` se cumplen en cualquier parte del YAML (plan.md:150-154).
    **Corrección:** validar con `python3 -c 'import yaml…'` que existen `d["software"]`, `d["respaldo"]["ensayo_resultado"]`, `d["despliegue"]["estado"]=="no-desplegado"` y la clave `d["despliegue"]["url"]` con valor `None`. También que la licencia contiene `AGPL-3.0` (LICENSE-LibreTranslate.txt:1) y que el digest coincide con el de compose.yaml:15.

    El catálogo debe además declarar las brechas de los puntos 2 y 3. No debe dejar una ruta a `docs/ACEPTACION.md`, que no existe entre los archivos versionados (README.md:15, VALIDACION.txt:1).

11. **Tarea 4: no existe ningún workflow y "copia el de gokapi" es ambiguo.** No hay `.github/workflows` (Glob vacío), y el plan solo dice "copia el de gokapi" (plan.md:160). Ese workflow tendrá rutas y pasos de gokapi.
    **Corrección:**
    - Lista cerrada de jobs: gitleaks 8.18.4, `bash -n` y `shellcheck` de `tests/*.sh`, `ops/*.sh` y `scripts/*.sh`, `py_compile` de `scripts/*.py`, `bats tests/receta.bats`, render de `deploy/compose.yaml` por entorno (punto 9) y `bash scripts/coolify-check.sh`.
    - `permissions: contents: read`, con las actions fijadas por SHA.
    - Indicar si el job trivy se copia o no.
    - Verificar con `actionlint .github/workflows/*.yml`, o como mínimo `python3 -c 'import yaml,sys; yaml.safe_load(open(sys.argv[1]))'`.
    - Hoy la verificación de la Tarea 4 no toca el workflow, así que un YAML roto pasaría.

12. **Python mínimo.** `common.py` usa `hashlib.file_digest` (common.py:7), que requiere Python 3.11 o superior. En la CI y en el ensayo hay que fijar `python-version: '3.12'` (o comprobar `python3 -c 'import sys; assert sys.version_info>=(3,11)'`). Si no, `py_compile` pasa pero la ejecución falla.

13. **`VALIDACION.txt` quedaría inconsistente.** Hoy afirma "No se ejecutó … restauracion real" (VALIDACION.txt:1). El plan solo dice "actualizar".
    **Corrección:** reemplazar esa frase por el comando exacto del ensayo, la fecha 2026-12-06 y las líneas reales. Mantener explícito lo que sigue sin probar: modelos reales, traducción, HTTP, Caddy y el `.env` en claro. Lo mismo para la sección "Estado" de README.md:19-20.

PLAN_LISTO
