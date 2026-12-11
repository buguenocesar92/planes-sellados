# Plan: integración del kit `hefesto-facturacion-chile-libredte` (grupo A del traspaso de MVP a Hefesto)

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
COPYING
LICENCIAS.md
README.md
VERSION.md
compose.hefesto.yaml
compose.yaml
config/caddy/Caddyfile
ejemplos/01-env.desarrollo-local.ejemplo.txt
ejemplos/02-env.produccion.upstream.ejemplo.txt
ejemplos/03-consola-django.ejemplo.txt
ejemplos/04-consulta-api.ejemplo.txt
ejemplos/05-override-supabase.ejemplo.txt
ejemplos/06-respaldo-programado.ejemplo.txt
ejemplos/README.md
overrides/local-dirs.yaml
overrides/puertos.yaml
overrides/traefik.yaml
scripts/backup-hefesto.sh
scripts/backup.sh
scripts/coolify-check.sh
scripts/entrypoint.sh
scripts/lib.sh
scripts/setup.sh
tests/Dev/sin-defaults-mutables.bats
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-facturacion-chile-libredte -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-facturacion-chile-libredte 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-facturacion-chile-libredte 2 '/home/cesar/bin/carga-segura ensayo-hefesto-facturacion-chile-libredte -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-facturacion-chile-libredte 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-facturacion-chile-libredte 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-facturacion-chile-libredte 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-facturacion-chile-libredte final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-facturacion-chile-libredte final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-facturacion-chile-libredte final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `9a65f5d09e997d4a011035020f7a52baa66ba8cf3f648392ec657b4f45745a23`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Revisé el plan contra el código real del worktree; HEAD coincide con `hefesto/main` (22aebd1). El plan copia la plantilla genérica (kits con `backup.py`, `restore.py` y age), pero este kit no tiene ningún archivo Python y su contrato de respaldo es `scripts/backup-hefesto.sh`. Tal como está escrito, la Tarea 2 no se puede cumplir sin reescribir el respaldo, que el propio plan prohíbe.

## Objeciones

1. **Tarea 2 exige scripts que no existen y entra en contradicción consigo misma.** En el repo no hay ningún `*.py`. Hay dos sistemas de respaldo:
   - `scripts/backup.sh`, que viene del upstream.
   - `scripts/backup-hefesto.sh`, propio de Hefesto, con las órdenes `now`, `verify` y `restore` en `scripts/backup-hefesto.sh:299-330`.

   Aun así, el plan pide `python3 scripts/backup.py`, `check_backup.py` y `restore.py` (plan:135). Su comprobación exige `grep -cE "scripts/(backup|check_backup|restore)\.py" ≥ 3` (plan:144). Al mismo tiempo dice «solo si un defecto real… no reescribirlos» (plan:123-124). El implementador terminará escribiendo tres scripts Python nuevos de respaldo para un sistema tributario.

   **Corrección:** reescribir la Tarea 2 sobre `backup-hefesto.sh`:
   - El ensayo ejecuta `bash scripts/backup-hefesto.sh now`, luego `verify <ts>`, luego `restore <ts>`, dentro de un contenedor `postgres:${POSTGRES_VERSION:-18}-alpine` propio.
   - Ese contenedor monta la copia temporal de `scripts/`, un `.env` sintético no vacío en `/host/.env` (`backup-hefesto.sh:96,100-101` lo exige), los volúmenes `media` y `state` en `/data/*`, y `backups` en `/backups`.
   - Recibe `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` y `DB_PASSWORD`, igual que en `compose.yaml:402-408`.
   - Si se usa `docker compose run`, debe llevar `--no-deps`, porque `depends_on: setup` (`compose.yaml:399-401`) obliga a construir la imagen slim desde GitHub.
   - El grep de la verificación pasa a ser `test "$(grep -cE 'backup-hefesto\.sh (now|verify|restore)' tests/ensayo-restauracion.sh)" -ge 3`.

2. **`python3 -m py_compile scripts/*.py` falla siempre.** Sin archivos `.py`, el glob no se expande y py_compile recibe la ruta literal `scripts/*.py`, que no existe, así que sale con código distinto de 0. Afecta a plan:144 y plan:172.

   **Corrección:** quitar esos `py_compile` y poner `bash -n scripts/*.sh && shellcheck -S warning scripts/backup-hefesto.sh tests/ensayo-restauracion.sh`.

3. **El contrato común no corresponde a este kit.** Plan:126-128 exige códigos de salida 0/1/2/4, `--confirmar CONFIRMAR_RESTAURACION`, `restore-report.json` y un manifiesto con «software, versión, base, status». Lo que hay realmente:
   - `verify` y `restore` salen con 1 cuando hay un fallo de integridad, un destino ocupado o conexiones activas (`backup-hefesto.sh:156-177,234-262`).
   - Una orden desconocida sale con 2 (`:328`).
   - La confirmación es `--force` y solo se pide cuando el destino está ocupado (`:219,258`).
   - El manifiesto trae `kit`, `creado_utc`, `db_name` y los `sha256` (`:109-123`).

   **Corrección:** declarar como contrato del kit lo que ya existe:
   - Manifiesto más un marcador `-COMPLETE` que lleva el sha256 del manifiesto.
   - `verify` antes de escribir nada.
   - Rechazo de un destino ocupado sin `--force`.
   - Validación del tar contra traversal y enlaces.

   El ensayo debe probar además tres negativos, cada uno con su línea de salida:
   - (a) Alterar un byte de `<ts>-db.dump` hace que `verify` salga con 1: `tamper_rejected=1`.
   - (b) Restaurar sobre una base con tablas sin `--force` sale con 1 y no toca nada: `occupied_rejected=1`.
   - (c) Un tar con `../x` lo rechaza `validar_tar`.

4. **Los respaldos llevan secretos en claro y el plan no toma una decisión.** Plan:126 dice que «el `.env` nunca sale en claro», pero `backup-hefesto.sh:96,107` copia el `.env` (con `DB_PASSWORD`) sin cifrar. Además, `state/`, que guarda `secrets.env` con `FIELD_ENCRYPTION_KEY` según `scripts/lib.sh` y `setup.sh`, va dentro del tar (`:95`). La única protección es `umask 077` (`:32`). Si el implementador aplica el contrato al pie de la letra, tendría que añadir cifrado: eso es rediseño en zona sensible y no una «corrección mínima».

   **Corrección:** decirlo explícitamente.
   - En este plan: «sin cifrado; limitación conocida». Registrarla en `catalogo.yaml` como `respaldo.cifrado: false` con `riesgo: ".env y FIELD_ENCRYPTION_KEY en claro dentro del respaldo; proteger el volumen backups y la copia off-site"`, y también en `deploy/README.md`.
   - El cifrado con age queda en un plan aparte, listado en «Fuera de alcance».
   - La prueba de «clave incorrecta» de la zona sensible (plan:197) se reemplaza por la de manipulación del punto 3a.

5. **Hay un defecto real que el plan no menciona.** En `scripts/backup-hefesto.sh:88`, la trampa ERR usa `${manifiosto}`, que no está definida; la variable correcta es `${manifiesto}`. Con `set -u` (`:30`), la trampa aborta al expandir la lista y no borra ningún temporal, incluida `.<ts>.tmp-env`, la copia del `.env`.

   **Corrección:** añadir a la Tarea 2 el cambio de esa línea, con un test rojo previo en `tests/backup-hefesto.bats` o dentro del ensayo. Al forzar un fallo de `pg_dump` (por ejemplo, `DB_NAME` inexistente), tras `now` no debe quedar ningún `.*.tmp*` en `/backups`. Hay que confirmar que el test falla antes del cambio. `backup-hefesto.sh` es código propio de Hefesto, no del tercero, así que esto no choca con plan:185.

6. **Las líneas que imprime el ensayo no se verifican.** El comando de verificación de plan:142 solo registra el código de salida; «la salida contiene…» no lo comprueba nada.

   **Corrección:** usar exactamente este comando:
   `out="$(/home/cesar/bin/carga-segura ensayo-hefesto-facturacion-chile-libredte -- bash tests/ensayo-restauracion.sh)"; rc=$?; printf '%s\n' "$out"; [ "$rc" -eq 0 ] && for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 'restored_files=2 (media,state)' tamper_rejected=1 occupied_rejected=1; do grep -qxF "$l" <<<"$out" || exit 1; done`

   Hay que fijar el valor de `restored_files`: los volúmenes respaldados son exactamente `media` y `state` (`backup-hefesto.sh:95`), así que es `2 (media,state)`.

7. **La receta de despliegue deja los respaldos rotos en Coolify y el plan no lo trata.** `backup-hefesto` monta `./.env:/host/.env:ro` (`compose.yaml:416`). En un clon de Coolify ese archivo no existe (lo advierte el propio README:154-155): Docker crea un directorio en su lugar, `cp` (`backup-hefesto.sh:96`) falla y no se genera ningún respaldo. Además, el perfil solo se activa con `COMPOSE_PROFILES=hefesto`, y plan:88 permite omitir las variables `${VAR:-x}`.

   **Corrección:** en la Tarea 1:
   - `deploy/.env.example` debe declarar también `COMPOSE_PROFILES=` y `COMPOSE_PROJECT_NAME=`.
   - `deploy/README.md` debe incluir una sección «Respaldos en Coolify» que explique cómo proveer `/host/.env` (archivo montado por Coolify o persistente) o que declare que no está resuelto.
   - Un test bats que compruebe `grep -q 'COMPOSE_PROFILES' deploy/README.md` y `grep -qE '^COMPOSE_PROFILES=$' deploy/.env.example`.

   Arreglar el bind en `compose.yaml` es otra tarea, que tiene que quedar listada en «Fuera de alcance» o en el informe, no desaparecer.

8. **La verificación de la Tarea 1 usa `$TMP_ENV` sin definirla, y el render puede leer un `.env` real.** El comando que recibe `verificar.sh` no crea `TMP_ENV`. Además, con `include`, Compose carga por defecto el `.env` del directorio del archivo incluido, es decir, el `.env` de la raíz si existe, lo que choca con plan:78 y plan:188.

   **Corrección:** usar exactamente este comando:
   `test ! -e .env && test ! -e deploy/.env && TMP_ENV="$(mktemp)" && sed -E 's/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/' deploy/.env.example > "$TMP_ENV" && bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rc=$?; rm -f "${TMP_ENV:-}"; exit $rc`

   Hay que quitar la línea condicional de plan:119 sobre `env_file: .env`, porque el compose no usa `env_file` (lo verifiqué en `compose.yaml`).

9. **Falta `scripts/coolify-check.sh` en la verificación.** El kit ya trae un verificador de las reglas de Coolify (`scripts/coolify-check.sh`): sin `ports`, `container_name` ni binds fuera del repo en los servicios sin perfil. Que la receta única lo pase es el criterio natural de cierre.

   **Corrección:** añadir `bash scripts/coolify-check.sh` a la verificación de la Tarea 1 (salida 0) y a la CI de la Tarea 4.

10. **La Tarea 4 copia un workflow ajeno y no ejecuta los tests que ya existen.** No hay `.github/workflows/`. El workflow de gokapi está escrito para otro kit (pasos Python y posiblemente un job `trivy` propio), y plan:169 dice «no toques el job trivy», que aquí no existe. Con `bats tests/` (sin `-r`) no se ejecuta `tests/Dev/sin-defaults-mutables.bats`.

    **Corrección:** fijar el contenido del workflow nuevo:
    - `permissions: contents: read`.
    - `bash -n` y `shellcheck -S warning` sobre `scripts/*.sh` y `tests/*.sh`.
    - `bats -r tests`.
    - El render de la Tarea 1 con `deploy/.env.example` → `__PLACEHOLDER__`.
    - `bash scripts/coolify-check.sh`.
    - gitleaks 8.18.4.
    - Ningún paso de Python y ninguna ejecución del ensayo.

    Añadir un test bats que haga `grep -q 'bats -r tests' .github/workflows/*.yml`.

11. **El test de catálogo pasa con cualquier cosa.** Patrones sin ancla como `licencia`, `estado:` o `url:` (plan:157) los satisface cualquier texto.

    **Corrección:** añadir estas aserciones:
    - `grep -qE '^[[:space:]]+estado:[[:space:]]*no-desplegado' catalogo.yaml`
    - `grep -qE '^[[:space:]]+ensayo_resultado:.*restored_rows=1' catalogo.yaml`
    - `grep -qE '^[[:space:]]+ensayo:[[:space:]]*tests/ensayo-restauracion\.sh' catalogo.yaml`
    - `grep -qE '^[[:space:]]+cifrado:[[:space:]]*false' catalogo.yaml` (por el punto 4)

    La licencia sale de `LICENCIAS.md` del repo; si no figura ahí, `NO VERIFICADO`. Hay que quitar la mención al digest: ninguna imagen está fijada por digest (`compose.yaml:30,88,112,130,301,355,395,433`).

12. **La forma de la receta debe quedar fijada, no a elección.** La raíz tiene `compose.yaml`, sin `include`, y no existe `deploy/`, así que corresponde la forma (A). Ofrecer las formas A, B y C a un implementador sin criterio invita a copiar el compose (forma B).

    **Corrección:** «Forma (A) obligatoria: `deploy/compose.yaml` = `include:\n  - ../compose.yaml`». Eliminar los párrafos de las formas B y C.

13. **Las variables obligatorias no se nombran ni se blindan contra valores mutables.** El compose efectivo exige `SLIM_VERSION`, `SITE_HOSTNAME`, `DB_PASSWORD`, `CORE_API_VERSION` y `SITE_ADDRESS` (`compose.yaml:32,47,58,71,308`). El `.env.example` de la raíz sigue trayendo `CORE_API_VERSION=latest` (`.env.example:125`), lo que contradice el commit 78e4f62. Hay riesgo de que el implementador copie la plantilla de la raíz.

    **Corrección:**
    - Listar esas cinco variables en la Tarea 1 como contenido mínimo de `deploy/.env.example`, todas vacías.
    - Añadir al bats: `run grep -nE '=(latest|master)$' "$RAIZ/deploy/.env.example"; [ "$status" -eq 1 ]`.
    - Anotar en «Fuera de alcance» que el `.env.example` de la raíz con `latest` queda pendiente.

14. **Faltan dos inexactitudes de documentación del propio kit.**
    - `docs/05-RESPALDOS-Y-RESTAURACION.md:18` dice que los dos sistemas de respaldo nunca comparten directorio, pero ambos montan `backups:/backups` (`compose.yaml:375,415`).
    - `docs/05-RESPALDOS-Y-RESTAURACION.md:95` atribuye a `verify` un `pg_restore --list` que solo ejecuta `backup` (`backup-hefesto.sh:103`).

    `deploy/README.md` «qué se respalda y cómo se restaura» no puede copiar esos errores.

    **Corrección:** que `deploy/README.md` describa el procedimiento a partir de `backup-hefesto.sh:17-24,216-295` y no de docs/05. Las dos líneas de docs/05 quedan anotadas como pendientes en el informe.

PLAN_LISTO
