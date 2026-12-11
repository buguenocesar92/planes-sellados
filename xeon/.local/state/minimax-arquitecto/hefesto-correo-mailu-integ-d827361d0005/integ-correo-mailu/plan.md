# Plan: integración del kit `hefesto-correo-mailu` (grupo A del traspaso de MVP a Hefesto)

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
- `scripts/backup.py`: FALTA · `scripts/restore.py`: FALTA · `scripts/check_backup.py`: FALTA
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
compose.yaml
config/README.md
config/overrides/dovecot/.gitkeep
config/overrides/nginx/.gitkeep
config/overrides/postfix/.gitkeep
config/overrides/roundcube/.gitkeep
config/overrides/rspamd/.gitkeep
config/overrides/snappymail/.gitkeep
ejemplos/alta-buzon-ejemplo.md
ejemplos/dns-registros-ejemplo.md
ejemplos/relay-saliente-ejemplo.md
scripts/backup-mailu.sh
scripts/restore-mailu.sh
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-correo-mailu -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-correo-mailu 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-correo-mailu 2 '/home/cesar/bin/carga-segura ensayo-hefesto-correo-mailu -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-correo-mailu 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-correo-mailu 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-correo-mailu 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-correo-mailu final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-correo-mailu final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-correo-mailu final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `8cdfc2422130f2354d433e9409ad1143d9fbf68446b0bd98fe1c2ee316c462c3`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

# Crítica del plan `integ-correo-mailu`

El plan es la plantilla escrita para kits con scripts en Python (`backup.py`/`restore.py`/`check_backup.py`, `manifest.json`, age y base en contenedor). Este kit no funciona así: usa `scripts/backup-mailu.sh` y `scripts/restore-mailu.sh`, guarda SQLite dentro del volumen `data` y no tiene servidor de base. Si se ejecuta tal cual, el implementador o se bloquea o reescribe el contrato de respaldo en Python.

1. **Tarea 2 y verificación final: los comandos fallan siempre.**
   - `grep -cE "scripts/(backup|check_backup|restore)\.py" … -ge 3` y `python3 -m py_compile scripts/*.py` dan error: no hay ningún `.py`, y el patrón queda literal (diagnóstico, `plan.md:51-52`).
   - El paso final de la Tarea 4 (`plan.md:165`) tiene el mismo problema.
   - Además, empuja al implementador a crear scripts en Python, en contra de «no reescribir».
   - **Corrección:** cambiar ambos comandos por `bash -n scripts/*.sh tests/ensayo-restauracion.sh && shellcheck -S warning -x scripts/*.sh tests/ensayo-restauracion.sh && test "$(grep -cE 'scripts/(backup|restore)-mailu\.sh' tests/ensayo-restauracion.sh)" -ge 2`.

2. **El «contrato común» (`plan.md:119-121`) no corresponde al kit.**
   - **Lo que el kit cumple de otra forma** (no copia el `.env`, verifica sumas antes de escribir, exige destino vacío y valida las rutas del tar):
     - `backup-mailu.sh:186-188` escribe `manifiesto.txt`, `SHA256SUMS` y `.completo`.
     - `restore-mailu.sh:127-155` verifica antes de escribir.
     - `restore-mailu.sh:173-180` valida las rutas.
     - `restore-mailu.sh:221-241` exige destino vacío.
   - **Lo que no existe:** no hay `check_backup.py`, ni códigos 2/4, ni `--confirmar`, ni `restore-report.json`.
   - Con «si algo falta, corrección mínima», el implementador añadiría todo eso.
   - **Corrección:** reescribir el contrato para este kit:
     - Se cumple con: `SHA256SUMS` + `.completo` + `manifiesto.txt`; restauración que verifica sumas y rutas antes de escribir y aborta con volúmenes no vacíos sin `--force`.
     - Queda explícitamente fuera de alcance: `check_backup`, `manifest.json`, `--confirmar` y `restore-report.json`.

3. **Bloqueante: los scripts leen el `Mountpoint` del volumen directamente en el host.**
   - Ocurre en `backup-mailu.sh:225,240,249` y `restore-mailu.sh:203,215,283`.
   - `/var/lib/docker/volumes` es de root. Corriendo como usuario bajo `carga-segura`, `ls -A … 2>/dev/null` devuelve vacío y `backup` aborta con «volumen de correo VACIO» (`:241-242`). El ensayo no puede pasar.
   - **Corrección:** declararlo como «defecto real que impide el contrato» y autorizar este cambio mínimo y exacto:
     - Respaldo: `docker run --rm -v "$volumen_real":/v:ro <imagen fijada por digest> tar -C /v -cf - . > "$archivo_tar"`.
     - Comprobación de vacío: `docker run --rm -v "$volumen_real":/v:ro <img> sh -c 'ls -A /v'`.
     - Extracción: `docker run --rm -i -v "$volumen_real":/v <img> tar -C /v -xpf - < "$archivo"`.
   - Fijar la imagen en el plan (por ejemplo, `alpine` con su digest). Exigir un test bats que compruebe que no queda `Mountpoint` en `scripts/*.sh`.

4. **Riesgo alto: el respaldo puede levantar el stack completo y publicar el puerto 25.**
   - Con `DETENER=true`, `backup-mailu.sh:209-210` marca los servicios como detenidos y `relanzar_servicios` (`:95`, `:317`) ejecuta `docker compose up -d` al final.
   - En el ensayo eso descarga 8 imágenes y publica 25/80/443/465/587/993/4190 en `0.0.0.0` (`compose.yaml:37-65`). También crea la red fija `192.168.203.0/24` (`compose.yaml:242`), que puede chocar con redes ajenas.
   - **Corrección:** el ensayo llama obligatoriamente a `scripts/backup-mailu.sh --sin-parar "$DESTINO"` y la cabecera lo declara como límite. Añadir al ensayo `! grep -q 'up -d'` sobre su propio texto, y la regla «el ensayo nunca ejecuta `docker compose up`».

5. **Riesgo de tocar datos reales: el nombre del proyecto.**
   - Ambos scripts toman `COMPOSE_PROJECT_NAME` de `./.env` (en el directorio actual) y, si falta, usan `mailu` (`backup-mailu.sh:156-158`, `restore-mailu.sh:137-139`).
   - Si el `.env` sintético no lo define, o el ensayo no hace `cd` a la copia, se leen o escriben los volúmenes `mailu_*` reales del host.
   - **Corrección:** exigir lo siguiente:
     - El `.env` sintético contiene `COMPOSE_PROJECT_NAME=ensayo-mailu-$$`.
     - El ensayo hace `cd "$COPIA"` antes de llamar a los scripts.
     - Antes de llamarlos, un guardia aborta si `grep -c '^COMPOSE_PROJECT_NAME=ensayo-mailu-' .env` es distinto de 1.
     - El `trap` borra solo `docker volume ls -q --filter name=^ensayo-mailu-$$_`.
     - `DESTINO` es un `mktemp -d` fuera de la copia (`backup-mailu.sh:165-171` rechaza un destino dentro del kit o ya existente; el ensayo debe pasar una ruta nueva dentro de ese temporal).

6. **Las métricas del ensayo no aplican a Mailu.**
   - `seeded_rows`, `tables_after_drop` y la «base efímera en contenedor con TLS/rol» (`plan.md:124-133`) suponen un servidor de base.
   - **Corrección:**
     - Quitar la base en contenedor y el TLS.
     - Sembrar `main.db` sintético en el volumen `data` con `docker run … python:<tag>@sha256:… python -c 'import sqlite3…'` (tabla `testigo`, 1 fila). Declarar en la cabecera que el esquema es sintético, porque el admin no corre.
     - Sembrar 1 archivo por cada uno de los 7 volúmenes de `VOLUMENES_A_RESPALDAR` (`backup-mailu.sh:63-71`).
     - En vez de «vaciar», borrar los volúmenes (`docker volume rm`); `restore-mailu.sh` los recrea (`:273-276`).
     - `tables_after_drop` = número de tablas en `data/main.db` tras el borrado, es decir 0 porque el volumen no existe.
     - Salida exacta: `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`, `restored_files=7 (mail data dkim certs mailqueue filter webmail)`.
     - Además, comparar el contenido byte a byte con `cmp`.

7. **Llamada de red fuera de alcance.**
   - `backup-mailu.sh:196-202` abre `/dev/tcp/mx.gmail.com/25`. Eso choca con «no red salvo la descarga de imágenes» (`plan.md:180`).
   - **Corrección:** o se autoriza explícitamente en «Fuera de alcance», o se permite añadir `MAILU_SIN_SONDA_25=1` (cambio mínimo) y el ensayo lo exporta.

8. **Tarea 1: renderizar con `deploy/.env.example` lleno de placeholders rompe el render.**
   - La regla «solo nombres» más `__PLACEHOLDER__` produce `SUBNET=__PLACEHOLDER__`. compose-go valida `ipam.config.subnet` con el formato `subnet_ip_address`, así que `config -q` falla (`compose.yaml:242`).
   - Pasa lo mismo con `RESOLVER_IP` en `ipv4_address` (`:108`). Y con `include` no está claro que `--env-file` del padre interpole el archivo incluido.
   - Como todas las `${VAR}` del compose tienen `:-default`, el tercer test pasa sin comprobar nada.
   - **Corrección:**
     - (a) `deploy/.env.example` no declara `SUBNET`, `RESOLVER_IP`, `BIND4` ni `PUERTO_*` (tienen valor por defecto). En su lugar, un test exige que contenga todos los nombres de `.env.example` de la raíz salvo esa lista.
     - (b) La verificación copia la raíz a un `mktemp -d` con `deploy/` y el `.env` generado en la raíz de la copia (donde vive el `env_file: .env` del compose incluido), y ejecuta `docker compose --project-directory "$T/deploy" -f "$T/deploy/compose.yaml" config -q`.
     - (c) El paso de CI de la Tarea 4 usa exactamente ese mismo comando.

9. **Defecto previo que la receta debe documentar.**
   - `.env.example:88` pone `WEBMAIL=webmail` y lo describe como «subdominio». Pero `compose.yaml:216` lo usa para la ruta `./config/overrides/${WEBMAIL:-roundcube}`, y en Mailu `WEBMAIL` es el tipo de webmail (`roundcube`/`snappymail`/`none`).
   - Con el valor de ejemplo, el bind apunta a `config/overrides/webmail`, que no existe.
   - **Corrección:** declararlo en `deploy/README.md` y en el catálogo como «NO VERIFICADO / defecto conocido», o autorizar cambiar la línea a `WEBMAIL=roundcube` con un test bats. No dejarlo implícito.

10. **El test del catálogo (`plan.md:149-153`) es débil.**
    - `licencia`, `estado:` y `url:` sin anclar pasan aunque estén en un comentario.
    - **Corrección:** usar `grep -qE '^[[:space:]]+ensayo: tests/ensayo-restauracion\.sh$'`, `'^[[:space:]]+estado: no-desplegado$'`, `'^[[:space:]]+url: null$'` y `'^licencia:|^[[:space:]]+licencia:'` excluyendo las líneas `#`. Añadir `python3 -c 'import yaml,sys; yaml.safe_load(open(sys.argv[1]))' catalogo.yaml`.

11. **`VALIDACION.txt` es ambiguo.**
    - `plan.md:117` dice «si existe», el diagnóstico dice que FALTA, y el criterio de cierre heredado lo cuenta.
    - **Corrección:** «crear `VALIDACION.txt` con fecha, comando exacto y las líneas reales del ensayo», con un test que compruebe que contiene `restored_rows=1`.

12. **Tarea 4: hay que listar los huecos reales.**
    - La CI ya tiene `permissions`, gitleaks 8.18.4 y `bats tests/` (`ci.yml:8-9,29,98,101`). shellcheck y `bash -n` solo cubren `scripts/` (`:83-86`).
    - **Corrección:** el único cambio es (a) añadir `tests/*.sh` a shellcheck y `bash -n`, y (b) añadir el render de `deploy/` del punto 8. Nada más.

PLAN_LISTO
