# Plan: integración del kit `hefesto-comunidad-discourse` (grupo A del traspaso de MVP a Hefesto)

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

- compose en la raíz: `ninguno`
- `deploy/compose.yaml`: FALTA · `deploy/.env.example`: FALTA · `deploy/README.md`: FALTA
- `catalogo.yaml`: FALTA · `VALIDACION.txt`: FALTA
- `scripts/backup.py`: presente · `scripts/restore.py`: presente · `scripts/check_backup.py`: presente
- `tests/receta.bats`: FALTA · `tests/ensayo-restauracion.sh`: FALTA
- workflows: `ci.yml ` · `.gitleaks.toml`: FALTA

Archivos versionados (sin .github, docs ni sql):
```
.env.example
.githooks/strix-guard.sha256
.gitignore
LICENSE-Discourse.txt
README.md
compose.gateway.yaml
ops/Caddyfile
scripts/backup.py
scripts/check_backup.py
scripts/common.py
scripts/configure.py
scripts/manage.py
scripts/restore.py
source-lock.json
upstream/README.reference.md
upstream/standalone.reference.yml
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-comunidad-discourse -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-comunidad-discourse 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-comunidad-discourse 2 '/home/cesar/bin/carga-segura ensayo-hefesto-comunidad-discourse -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-comunidad-discourse 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-comunidad-discourse 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-comunidad-discourse 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-comunidad-discourse final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-comunidad-discourse final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-comunidad-discourse final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `a62b4c5014b48d7f5eb792451cd1fc5be28b4b45afd0a9a9d8c2f8ac8703600e`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

El plan copia una plantilla pensada para kits basados en compose, pero este kit funciona de otra manera. El foro se instala con el launcher oficial de Discourse en `/var/discourse` (`README.md:2`, `scripts/common.py:5`), y el único compose del repo es la pasarela Caddy. Por eso las Tareas 1 y 2 no se pueden ejecutar al pie de la letra.

1. **Tarea 1: el tipo de receta no está bien definido.** En la raíz no hay `compose.yaml`; el único compose es `compose.gateway.yaml` (`compose.gateway.yaml:1-12`). La forma (C) haría de `deploy/compose.yaml` "el único compose", y el implementador acabaría inventando un compose de Discourse. Eso contradice `README.md:2` ("no es un Compose alternativo"). Además, el bats fija `COMPOSE_EFECTIVO=compose.yaml` y la comprobación de la forma (A), que aquí fallan.
   **Corrección:** añadir una forma (D) explícita. `deploy/compose.yaml` contiene solo `include: - ../compose.gateway.yaml`. En el bats, `COMPOSE_EFECTIVO=compose.gateway.yaml` y el `grep` del primer test pasa a ser `'[[:space:]]*-[[:space:]]*\.\./compose\.gateway\.yaml'`. Prohibir de forma expresa crear un compose para Discourse.

2. **Tarea 1: no está claro qué va en `deploy/.env.example`.** La pasarela no usa ninguna variable `${…}`. Las variables reales del foro son `DISCOURSE_*` del `.env.example` de la raíz, que lee `common.py:9-24` y no el compose.
   **Corrección:** `deploy/.env.example` lleva solo un comentario: la pasarela no necesita variables y la configuración del foro va en `/.env.example` según `scripts/configure.py`. El tercer test se sustituye por el comentario, como ya prevé el plan. No tocar el `.env.example` de la raíz.

3. **Tarea 1: `deploy/README.md` puede describir mal la instalación o duplicar la documentación.** Hay que exigir que el orden sea el real: `configure.py`, luego `manage.py prepare`, `build` y `start` con sudo (`README.md:20-24`), y después la pasarela en Coolify. El respaldo y la restauración deben remitir a `docs/RESPALDO.md` y `docs/OPERACION.md`, sin copiarlos. Hay que prohibir `docker compose up` como forma de instalar el foro.

4. **Tarea 1: el comando de verificación usa `$TMP_ENV` sin crearlo.** Dentro de `verificar.sh` esa variable está vacía.
   **Corrección:** dar el comando completo en una sola línea: `TMP_ENV=$(mktemp) && sed -E '…' deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "$TMP_ENV"; exit $rc`.

5. **Tarea 2: el contrato común no coincide con el kit, y la orden "corrección mínima" obliga a reescribir los scripts.**
   - `restore.py:4` exige `--accept-restored-jobs`, no `--confirmar CONFIRMAR_RESTAURACION`.
   - `restore.py` no genera `restore-report.json`.
   - `check_backup.py` sale con `SystemExit('texto')`, que siempre devuelve 1; no hay códigos 2 ni 4.
   - El manifiesto usa las claves `product`/`lock`/`sha256`/`status` (`backup.py:24`), no software/versión/base.
   - `backup.py:22` copia el `.env` (con la contraseña SMTP) en claro dentro del respaldo y no usa age.

   **Corrección:** eliminar el contrato común para este kit. Conservar la interfaz real (la bandera, los códigos de salida y el manifiesto tal como están). Declarar en el catálogo, bajo `respaldo.limites`, que el `.env` va en claro y se cifra fuera del VPS (`backup.py:25`). Esto es un riesgo de secretos y conviene señalárselo a César. Cifrar con age queda fuera de alcance, porque `restore.py:7-8` compara el sha del `.env`.

6. **Tarea 2: el ensayo, tal como está escrito, no se puede ejecutar o resulta peligroso en el host.**
   - Los scripts exigen root (`common.py:7-8`).
   - Operan sobre la ruta fija `/var/discourse` (`common.py:5`), así que una "copia temporal del kit" no cambia el destino.
   - Exigen que el contenedor se llame exactamente `app` (`backup.py:7`, `common.py:31`), lo que impide usar `ensayo-…-$$`.
   - Exigen `git rev-parse HEAD == launcher_commit` (`common.py:29-30`), un hash que no se puede fabricar.
   - Necesitan una imagen Discourse construida con `launcher bootstrap`, que pesa varios GB, va por red y no es hermética.
   - No hay "tabla" que borrar: el respaldo es un tar físico de `shared/standalone`.
   - El plan no prohíbe `sudo`. Un constructor podría ejecutar `sudo python3 scripts/backup.py` sobre el `/var/discourse` del host y la red `hefesto-comunidad`.

   **Corrección:** especificar el arnés exacto.
   - El ensayo arranca un contenedor efímero `ensayo-discourse-$$` de `python:3.12-slim` fijado por digest y se ejecuta como root solo dentro de él.
   - Monta una copia del kit y pone primero en el `PATH` unos stubs de `docker`, `git` (que devuelve `launcher_commit` de `source-lock.json`) y `/var/discourse/launcher`. Esos stubs simulan `inspect`/`save`/`load`/`info`/`tag` con una imagen falsa en un tar.
   - Siembra un SQLite testigo con 1 fila en `shared/standalone/postgres_data/testigo.db` y 1 archivo en `shared/standalone/uploads/`.
   - Ejecuta `backup.py`, después `check_backup.py`, borra la tabla y vacía `shared/standalone`, prepara `.env` y `app.yml` idénticos a los del respaldo (`restore.py:7-8`) y ejecuta `restore.py <dir> --accept-restored-jobs`.
   - Imprime las cuatro líneas y en la cabecera declara el límite: no se prueban ni PostgreSQL real ni la imagen Discourse.
   - Prohibir de forma expresa `sudo`, cualquier escritura en el `/var/discourse` del host, la red `hefesto-comunidad` y el socket de Docker dentro del contenedor.

7. **Tarea 2: "Docker permitido" no cubre el caso de este kit.** Añadir: sin `sudo`, sin montar `/var/run/docker.sock` en el contenedor del ensayo, sin red salvo descargar `python:3.12-slim`, y `--rm` más `docker rm -f ensayo-discourse-$$` en el `trap`.

8. **Tarea 2: `VALIDACION.txt` no encaja con lo que ya tiene el repo.** El diagnóstico dice que falta, pero existe `docs/VALIDACION.md`, y `README.md:47` afirma "sin Docker ni instalación real ejecutada".
   **Corrección:** anexar el resultado del ensayo con fecha y comando a `docs/VALIDACION.md` y no crear un `VALIDACION.txt` paralelo. Matizar `README.md:47` solo si el ensayo pasa, citando el límite sintético.

9. **Tarea 3: el test del catálogo pasaría aunque la entrada estuviera mal.** Con `grep 'licencia'`, `'estado:'` y `'url:'` sin anclar, valen comentarios o cualquier clave. Nada comprueba que `ensayo_resultado` contenga datos reales.
   **Corrección:** usar estos patrones:
   - `'^  estado: no-desplegado$'`
   - `'^  url: null$'`
   - `'^licencia:'`
   - `'ensayo_resultado: ".*restored_rows=1.*2026-12-06"'`
   - `'ensayo: tests/ensayo-restauracion.sh'`

10. **Tarea 3: no dice de dónde salen la licencia y los digests.**
    **Corrección:** la licencia sale de `LICENSE-Discourse.txt`, leído y no supuesto (si no se puede determinar si es GPL-2.0-only u -or-later, poner `NO VERIFICADO`). Las versiones y digests salen de `source-lock.json`: `discourse_version`, `discourse_commit`, `launcher_commit` y `base_image`. El de Caddy sale de `compose.gateway.yaml:4`. `receta:` debe apuntar a `scripts/manage.py` más `deploy/compose.yaml` (la pasarela), no solo a un compose.

11. **Tarea 4: el CI actual no valida lo nuevo.** El paso de render solo mira `compose.yaml` en la raíz y se omite con un aviso (`ci.yml:39-41`). shellcheck y `bash -n` solo recorren `scripts/` (`ci.yml:83-85`), así que `tests/ensayo-restauracion.sh` queda sin revisar.
    **Corrección:** fijar los dos cambios exactos.
    - Un paso nuevo, "Render de la receta deploy/", con el mismo `sed` sobre `deploy/.env.example` y `docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config --quiet`.
    - Extender el `find` a `scripts tests`: `find scripts tests -name '*.sh'`.
    - `bats tests/`, gitleaks 8.18.4 y `permissions` ya existen (`ci.yml:8-9`, `29`, `98`): no tocarlos.

12. **Verificación final: los comandos no cubren todo lo modificado.** Añadir `shellcheck -S warning tests/*.sh` y el render de `deploy/compose.yaml` (comando de la objeción 4) al `verificar.sh … final`. Así no queda solo `bats` más `py_compile`, que no detectan una regresión en la receta.

PLAN_LISTO
