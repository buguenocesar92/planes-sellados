# Plan: integración del kit `hefesto-diagramas-drawio` (grupo A del traspaso de MVP a Hefesto)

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
- primeras líneas útiles de `deploy/compose.yaml`: `services:   app: `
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
README.md
catalogo.yaml
compose.bootstrap.yaml
compose.yaml
deploy/.env.example
deploy/README.md
deploy/compose.yaml
ops/Caddyfile
ops/start.sh
plantillas/01-arquitectura-hefesto.drawio
plantillas/02-entrega-cliente.drawio
plantillas/03-despliegue.drawio
scripts/backup.py
scripts/check_backup.py
scripts/configure.py
scripts/coolify-check.sh
scripts/health-check.sh
scripts/respaldo_contrato.py
scripts/restore.py
tests/ayudante.bash
tests/backup_restore.bats
tests/deploy.bats
tests/e2e/respaldo_real.sh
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-diagramas-drawio -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-diagramas-drawio 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-diagramas-drawio 2 '/home/cesar/bin/carga-segura ensayo-hefesto-diagramas-drawio -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-diagramas-drawio 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-diagramas-drawio 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-diagramas-drawio 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-diagramas-drawio final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-diagramas-drawio final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-diagramas-drawio final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `0ec5dc9cef3149f368e967da44598f50b4a95d185acdd721776121e8ef0106a7`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

# Crítica del plan `integ-diagramas-drawio`

El plan es la plantilla de los kits que tienen base de datos, copiada sin adaptarla a este kit. Este kit no tiene base ni volúmenes, y la rama parte de `fe554fa` (PR #8, «receta de despliegue, prueba real del respaldo y catálogo»), que ya dejó hecha casi toda la integración. Si se ejecuta al pie de la letra, el plan produce una base sintética de teatro, tests duplicados y claves de catálogo repetidas.

## Objeciones

1. **El diagnóstico dice «FALTA» sobre cosas que ya existen con otro nombre.**
   - `tests/deploy.bats` ya cubre lo que pide `receta.bats`:
     - plantilla sin valores (test 2);
     - variables del compose (test 3);
     - variables del catálogo (test 4);
     - claves del catálogo (test 5);
     - copia exacta con `cmp` (test 7, `tests/deploy.bats:53-60`);
     - render del compose (test 8).
   - `tests/e2e/respaldo_real.sh` ya es el ensayo real de respaldo y restauración (`:37-87`).
   - **Corrección:** reescribir el diagnóstico con esos archivos. Cada tarea debe declarar qué falta respecto de ellos. Si una tarea no aporta nada nuevo, queda como «no aplica».

2. **Tarea 2: lo que exige es imposible o es teatro.**
   - El kit no tiene base de datos:
     - `DATABASE = 'ninguna'` en `scripts/backup.py:23`;
     - `catalogo.yaml:46` dice «sin base de datos ni volumen»;
     - el único montaje es `./ops:/opt/hefesto:ro` (`compose.yaml:21`).
   - `backup.py:24` respalda solo `compose.yaml`, `compose.bootstrap.yaml`, `ops/Caddyfile` y `ops/start.sh`, más `env.vars` y `env.age`.
   - Por eso no puede imprimir `seeded_rows=1`, `tables_after_drop=0` ni `restored_rows=1`. La cláusula «la base es sintética» empujaría al implementador a montar un PostgreSQL que el kit nunca usa.
   - **Corrección:**
     - `tests/ensayo-restauracion.sh` queda como envoltorio mínimo que llama a `tests/e2e/respaldo_real.sh`, o se omite y se acepta `respaldo_real.sh` como ensayo.
     - Las líneas exigidas pasan a ser `archivos_restaurados_identicos=5`, `http_sin_credenciales=401`, `http_con_credenciales=200` y la línea `OK:`.
     - Eliminar toda mención de filas, tablas y base sintética.

3. **Tarea 1: el test literal no corresponde a la forma que tiene el kit.**
   - El bloque de código hace la comprobación de la forma (A): `include` y dos líneas útiles. El kit usa la forma (B), copia exacta (`deploy/compose.yaml` es idéntico a `compose.yaml`).
   - El test alternativo de (B), con `sed 's|- \./…:|- ../…:|'`, no cambia nada aquí, porque el bind está en forma de flujo: `volumes: [./ops:/opt/hefesto:ro]`. Además contradice a `deploy.bats:53-60`, que exige copia byte a byte.
   - **Corrección:** no crear `tests/receta.bats`, porque `deploy.bats` ya lo cubre. Si se insiste, el primer test debe ser `cmp "$RAIZ/compose.yaml" "$RAIZ/deploy/compose.yaml"` y no puede haber ningún otro test duplicado.

4. **Tarea 1: la verificación puede fallar o dar un falso verde.**
   - `$TMP_ENV` no se crea dentro del comando que se pasa a `verificar.sh`. Si la variable está vacía, el comando falla o lee otro archivo.
   - Además falta `--project-directory .`. Sin él, `./ops` resuelve a `deploy/ops`, que no existe. `config -q` no comprueba los binds, así que no lo detecta.
   - **Corrección:** usar `'T=$(mktemp) && sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)$/\1__PLACEHOLDER__/" deploy/.env.example > "$T" && docker compose --project-directory . --env-file "$T" -f deploy/compose.yaml config -q; r=$?; rm -f "$T"; exit $r'`.
   - **Riesgo a verificar:** si Coolify usa `deploy/compose.yaml` con `deploy/` como directorio base, el bind `./ops` apunta a una ruta inexistente. Debe quedar anotado en `deploy/README.md` (que diga «Base Directory = raíz») o como pendiente.

5. **Tarea 3 duplica claves que ya existen en el catálogo.**
   - Ya existen `respaldo.prueba_real` (`catalogo.yaml:48`), `respaldo.ultima_prueba` (`:49-52`), `despliegue.verificado_el` y `evidencia` (`:36-39`), y `licencia` (`:12,15`).
   - Añadir `ensayo:`, `ensayo_resultado:` y `verificado:` crea dos fuentes para el mismo dato. El portal lee este archivo (`:2`).
   - **Corrección:** el único cambio permitido es actualizar `prueba_real` o `ultima_prueba` si el ensayo cambia de ruta o de resultado. No se añaden claves nuevas ni el test de la Tarea 3, que ya es `deploy.bats` test 5.

6. **El test de catálogo de la Tarea 3 pasaría aunque el catálogo estuviera mal.**
   - `grep -qE 'estado:'` y `'url:'` aciertan en cualquier sitio del archivo, también en comentarios o en otra sección. `'licencia'` acierta incluso con `licencia: NO VERIFICADO`.
   - **Corrección:** si se conserva algún test, parsear con `python3 -c 'import yaml…'` y comprobar `d["despliegue"]["estado"]`, `d["respaldo"]["prueba_real"]` existe como archivo, etc.

7. **Tarea 2: «la salida contiene …» no se verifica en ningún paso.**
   - `verificar.sh` solo guarda el código de salida.
   - El chequeo estático `grep -c "scripts/(backup|check_backup|restore)\.py" -ge 3` pasa con tres comentarios.
   - **Corrección:** `'set -o pipefail; /home/cesar/bin/carga-segura ensayo-hefesto-diagramas-drawio -- bash tests/ensayo-restauracion.sh | tee /dev/stderr | grep -qx "archivos_restaurados_identicos=5"'`, y lo mismo para `http_sin_credenciales=401` y `http_con_credenciales=200`. Quitar el grep de conteo.

8. **`VALIDACION.txt` no existe; el que existe es `docs/VALIDACION.md`, y el plan lo ignora.**
   - **Corrección:** indicar «actualizar `docs/VALIDACION.md` con fecha, comando y líneas reales del ensayo». No crear `VALIDACION.txt`.

9. **Tarea 4: faltan cambios concretos y una verificación de la CI.**
   - Sobre `ci.yml`, la CI actual:
     - renderiza `compose.yaml` y no `deploy/compose.yaml` (`ci.yml:32-68`);
     - pasa shellcheck solo sobre `scripts/**/*.sh` (`:70-89`);
     - corre `bats tests/` sin recursión.
   - Ya tiene gitleaks 8.18.4 y `permissions: contents: read`.
   - La verificación del plan (gitleaks) no comprueba que el YAML editado siga siendo válido.
   - **Corrección:** enumerar exactamente los tres cambios:
     - render de `deploy/compose.yaml` con `--project-directory .` y `deploy/.env.example`;
     - `shellcheck -S warning` y `bash -n` sobre `tests/*.sh tests/e2e/*.sh`;
     - nada más.
   - Añadir a la verificación `python3 -c 'import yaml,sys; yaml.safe_load(open(".github/workflows/ci.yml"))'` (o `actionlint` si está instalado).

10. **«Docker permitido» no encaja con el script que ya existe.**
    - `respaldo_real.sh` usa el proyecto `e2e-diagramas-$$` (`:71-83`) y ejecuta `docker compose up`, no un contenedor de base.
    - La regla «nombre con `ensayo-`» lo dejaría fuera de la autorización.
    - Ese script además genera el hash bcrypt con la imagen de Caddy (`:40-42`), y eso es otro `docker run`.
    - **Corrección:** autorizar explícitamente el prefijo `e2e-diagramas-$$` (o pedir renombrarlo a `ensayo-diagramas-$$`). Autorizar también el `docker run --rm caddy… hash-password` efímero y el `up -d --wait` y `down -v` del proyecto propio.

11. **Falta definir el criterio de «ya hecho».** Como PR #8 ya cerró la mayor parte, el implementador necesita un caso explícito de terminación sin cambios.
    - **Corrección:** «Si tras la Tarea 2 las tareas 1 y 3 no requieren cambio, se registra `verificar.sh … N 'bats tests/deploy.bats'` como evidencia y no se commitea nada».

PLAN_LISTO
