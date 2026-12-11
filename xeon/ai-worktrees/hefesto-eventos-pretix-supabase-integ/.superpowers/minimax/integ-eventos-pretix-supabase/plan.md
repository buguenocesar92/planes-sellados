# Plan: integración del kit `hefesto-eventos-pretix-supabase` (grupo A del traspaso de MVP a Hefesto)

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
- primeras líneas útiles de `deploy/compose.yaml`: `services:   preflight: `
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
LICENSE-pretix.txt
README.md
catalogo.yaml
certs/README.md
compose.bootstrap.yaml
compose.yaml
deploy/.env.example
deploy/README.md
deploy/compose.yaml
ops/periodic.sh
ops/preflight.sh
ops/preflight.sql
ops/pretix.cfg
ops/pretixtask.conf
ops/production_settings.py
ops/start.sh
ops/validate.py
scripts/backup.py
scripts/check_backup.py
scripts/common.py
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
tests/test_punto1_smtp.bats
tests/test_punto2_healthcheck.bats
tests/test_punto3_db_allow.bats
tests/test_punto4_ci.bats
tests/test_punto5_admin_preflight.bats
tests/test_punto6_compose_name.bats
tests/test_punto7_jq_check.bats
tests/test_punto8_ca_verify_ca.bats
tests/test_punto9_exitcode.bats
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-eventos-pretix-supabase -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-eventos-pretix-supabase 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-eventos-pretix-supabase 2 '/home/cesar/bin/carga-segura ensayo-hefesto-eventos-pretix-supabase -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-eventos-pretix-supabase 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-eventos-pretix-supabase 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-eventos-pretix-supabase 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-eventos-pretix-supabase final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-eventos-pretix-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-eventos-pretix-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `6b29e1b01d9060b65598d407a9bb520a1e3ab003ce5f2e363353ea2940c05d6c`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Ya terminé de contrastar el plan con el código. Aquí van las objeciones.

## Crítica del plan `integ-eventos-pretix-supabase`

El plan está pensado para un kit que aún no tiene integración. Este kit ya la tiene: el commit 27b69bd, «Integra el kit en el catalogo: receta de despliegue, prueba real del respaldo y catalogo», está en HEAD por el merge del PR #8. El diagnóstico enumera `tests/deploy.bats` y `tests/e2e/respaldo_real.sh` pero no los usa. Si un implementador sin criterio propio lo sigue al pie de la letra, duplica tests, puede romper la receta de Coolify y tiene un paso que falla siempre.

1. **Tarea 1: el test de forma (A) choca con la forma real del kit.** `deploy/compose.yaml` es una copia exacta, byte a byte, de `compose.yaml`, con `./ops` y `./certs` relativos a la raíz. Lo dicen `deploy/README.md:3-8` y `tests/deploy.bats:53-60` (`cmp`). El bloque de test que el plan copia entero (`plan.md:116-119`) exige `include: - ../compose.yaml` con dos líneas útiles. Fallaría, y el implementador podría «arreglarlo» cambiando la receta a `include`, que Coolify no soporta (`tests/deploy.bats:54-58`). La alternativa (B) del plan (`plan.md:110`, `sed` de `./` a `../`) tampoco encaja: el kit no reescribe las rutas.
   **Corrección:** declarar que el kit usa la forma «copia exacta, `--project-directory` en la raíz». No crear el test de forma; ese invariante ya lo cubre `tests/deploy.bats:59`.

2. **Tarea 1: `tests/receta.bats` duplica `tests/deploy.bats`.** Las comprobaciones «solo nombres» (`deploy.bats:22-25`), «cubre las variables del compose» (`:27-33`), el render (`:62-70`) y las claves del catálogo (`:41-45`) ya existen.
   **Corrección:** no crear `tests/receta.bats`. Si se quiere el nombre por coherencia entre kits, que sea un alias documentado y no un segundo juego de reglas divergentes. Tampoco hace falta tocar la CI, porque `bats tests/` ya corre `deploy.bats` (`ci.yml:98`).

3. **Tarea 1: el comando de verificación falla siempre o comprueba otra cosa.**
   - Hace el render con `deploy/.env.example` y los vacíos sustituidos por `__PLACEHOLDER__`. Ese archivo declara `COMPOSE_PROJECT_NAME=` (`deploy/.env.example:4`), así que el nombre de proyecto queda en `__PLACEHOLDER__`. Compose lo rechaza porque solo admite minúsculas, dígitos, `-` y `_`. `deploy.bats:67` evita el problema usando el `.env.example` de la raíz.
   - No pasa `--project-directory .`, de modo que los bind mounts se resuelven contra `deploy/ops` y `deploy/certs`, que no existen. `config -q` pasa igual, pero valida otra cosa.
   - `TMP_ENV` no se define dentro del comando que recibe `verificar.sh`, así que el paso es ambiguo.

   **Corrección:** `bash $S/verificar.sh integ-eventos-pretix-supabase 1 'bats tests/deploy.bats'`, que ya hace el render correcto en `:62-70`.

4. **Tarea 2: el ensayo nuevo duplica una prueba real que ya existe y funciona.** `tests/e2e/respaldo_real.sh` ya hace el ciclo completo con Docker real: base efímera, rol `pretix_app` creado con el SQL real del kit, clave age desechable, `backup.py`, `check_backup.py`, borrado de tabla y volúmenes, `restore.py` y comprobación de fila y adjunto (`:121-149`). El plan pide crear `tests/ensayo-restauracion.sh` desde cero, contra su propio principio de «lo que existe y funciona se conserva» (`plan.md:81-82`).
   **Corrección:** conservar `respaldo_real.sh` y hacer solo el mínimo:
   - ajustar las líneas que imprime al formato común: `filas_antes` pasa a `seeded_rows=1` y `tablas_tras_borrado` a `tables_after_drop=0`; añadir `restored_files=1 (files)`.
   - si el catálogo común exige la ruta `tests/ensayo-restauracion.sh`, crearla como un envoltorio de una línea que haga `exec` del e2e.

   Los comandos de verificación de `plan.md:160-162` deben apuntar a esa ruta. El `grep -c "scripts/(backup|check_backup|restore)\.py" >= 3` también lo cumple `respaldo_real.sh` (`:128,130,141`).

5. **Tarea 2: el requisito de TLS no es aplicable y puede romper el ensayo.** El plan pide CA y certificado con `openssl` «si el kit exige verify-full» (`plan.md:149-151`). `DB_SSLMODE` no aparece en `scripts/*.py`; solo es el valor por defecto del compose. El e2e real usa `DB_SSLMODE=disable` sin problema (`respaldo_real.sh:80`).
   **Corrección:** declarar explícitamente que el ensayo de este kit no usa TLS, y por qué.

6. **Tarea 2: el ensayo nuevo no siembra el volumen `redis_data`.** El plan pide «1 archivo por volumen respaldado». `restore.py` exige `/files` y `/redis-data` vacíos (líneas 46-56). Redis reescribe su volumen al detenerse (`respaldo_real.sh:134-138`), así que un archivo sembrado en `redis_data` no vuelve tal cual y el criterio `restored_files=<n>` falla o se vuelve frágil.
   **Corrección:** fijar `restored_files=1 (files)` y documentar en la cabecera que `redis_data` se respalda pero no se compara archivo a archivo.

7. **Tarea 3: el catálogo ya tiene esas claves con otros nombres, y lo pedido crea duplicados.**
   - `despliegue.estado`, `url`, `verificado_el` y `evidencia` ya existen (`catalogo.yaml:60-69`). Añadir `verificado:` duplica la información.
   - `respaldo.prueba_real` y `ultima_prueba` (`:77-78`) son el equivalente de `ensayo` y `ensayo_resultado`.
   - Las licencias del software y sus componentes ya están (`:12-17`).
   - El test añadido usa `grep -qE 'licencia'`, `'estado:'` y `'url:'`, que ya pasan antes de cambiar nada, así que no hay fase roja. Solo `ensayo_resultado:` aportaría algo.

   **Corrección:** como mucho, añadir `ensayo:` y `ensayo_resultado:` bajo `respaldo` con las líneas reales del punto 4 y actualizar `ultima_prueba`. No tocar `despliegue`. Cualquier ruta nueva que cite el catálogo debe existir, porque `deploy.bats:47-51` lo comprueba.

8. **Tarea 4: no hay nada que hacer.** `ci.yml` ya tiene:
   - `permissions: contents: read` (`:8-9`);
   - gitleaks 8.18.4 (`:29,101`);
   - `bats tests/` (`:98`), que incluye el render de `deploy/compose.yaml` vía `deploy.bats:62-70`.

   Lo único que falta es shellcheck y `bash -n` sobre `tests/*.sh`, y `tests/e2e/*.sh`. El paso actual solo recorre `scripts/` (`:83-85`).
   **Corrección:** limitar la tarea a extender ese `find` a `tests -name '*.sh'`, o declararla vacía.

9. **`VALIDACION.txt` queda indefinido.** No existe. El plan dice «si existe, actualizar» (`plan.md:142-143`), pero el resumen del contexto lo da como objetivo.
   **Corrección:** decidir y decirlo: crearlo con fecha, comando y salida real del ensayo, o sacarlo del alcance.

10. **Diagnóstico y base inexactos.** Dice «Base de la rama: `hefesto/develop`», pero el worktree está en `feature/integracion-ensayo-6dic` sobre el merge del PR #8. El diagnóstico omite que `deploy.bats`, `respaldo_real.sh` y la entrada de catálogo ya cumplen casi todo el criterio de cierre (`plan.md:80`).
    **Corrección:** rehacer el diagnóstico sobre el HEAD real con archivo:línea, y replantear el plan como «verificar y ajustar», no «crear».

11. **Seguridad: correcto, con un matiz.** El plan no introduce riesgos de inyección, SSRF ni secretos. El ensayo genera claves con `openssl rand` y no las imprime (`respaldo_real.sh:70-90`).
    **Corrección:** exigir que cualquier ensayo adaptado mantenga `umask 077` y `unset` de las claves, como hace el actual (`:71,119`), y que la ruta de respaldos temporal se borre en el `trap`.

No pude ejecutar `git` ni comprobar que `red-team-fuzzer`, `universal-pattern-detector`, `gitleaks`, `shellcheck`, `bats` y `age-keygen` estén en el PATH; el plan da por hecho que lo están. `carga-segura` y la plantilla `_integracion-5dic/ensayo_restauracion.sh` sí existen.

PLAN_LISTO
