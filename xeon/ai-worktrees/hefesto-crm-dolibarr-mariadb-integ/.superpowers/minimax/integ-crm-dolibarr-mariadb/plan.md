# Plan: integración del kit `hefesto-crm-dolibarr-mariadb` (grupo A del traspaso de MVP a Hefesto)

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
.dockerignore
.env.example
.gitignore
Dockerfile
README.md
compose.yaml
container/health.php
container/initialize.php
examples/prospectos.csv
examples/servicios.csv
nginx.conf
scripts/backup.sh
scripts/configure.py
scripts/coolify-check.sh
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-crm-dolibarr-mariadb -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-crm-dolibarr-mariadb 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-crm-dolibarr-mariadb 2 '/home/cesar/bin/carga-segura ensayo-hefesto-crm-dolibarr-mariadb -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-crm-dolibarr-mariadb 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-crm-dolibarr-mariadb 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-crm-dolibarr-mariadb 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-crm-dolibarr-mariadb final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-crm-dolibarr-mariadb final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-crm-dolibarr-mariadb final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `7a05e5836ef6b5da7f55f4e99579c4fa9cc70e4564f52e078d8e7572d6a9253a`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Ya terminé de revisar el plan contra el código del kit (`compose.yaml`, `scripts/backup.sh`, `configure.py`, `coolify-check.sh`, `Dockerfile`, `README.md`). No pude listar `.github/` porque el hook de ficheros de entorno bloquea los globs y no tengo Bash. Por eso el punto 9 parte del diagnóstico del propio plan, que dice que no hay workflows.

## Objeciones

1. **El kit no trae `backup.py`, `check_backup.py` ni `restore.py`; solo trae `scripts/backup.sh`.** El diagnóstico lo dice (plan.md:28), pero la Tarea 2 los trata como si existieran: «solo si un defecto real impide el contrato (no reescribirlos)» (plan.md:111) y «llama a `python3 scripts/backup.py`…» (plan.md:123). Un implementador al pie de la letra no sabrá si tiene que crearlos.
   **Corrección:** decir de forma explícita «Crear `scripts/backup.py`, `scripts/check_backup.py` y `scripts/restore.py` desde cero». Además, detallar la CLI de cada uno: argumentos, carpeta de salida, esquema de `manifest.json` y códigos de salida. Decidir también qué pasa con `backup.sh`: o se elimina, o queda como envoltorio de `backup.py`.

2. **`scripts/backup.sh:7` copia el `.env` en claro al respaldo** (`cp .env "$folder/environment.env"`). Eso rompe el contrato «el `.env` nunca sale en claro» (plan.md:114), y el plan no lo menciona. Si `backup.sh` se mantiene, sigue habiendo un camino que saca el secreto.
   **Corrección:** añadir a la Tarea 2 que `backup.sh` deje de copiar `.env` en claro, o que se retire. Añadir también un test que falle si en el respaldo aparece un archivo `*.env` sin cifrar (es el código 4 de `check_backup.py`).

3. **Falta decidir el cifrado.** El plan dice «si el kit usa age» (plan.md:118) y «si el respaldo del kit va cifrado» (plan.md:185), pero el kit hoy no cifra nada. Aun así, el `.env` debe respaldarse: el README.md:31 dice que `INSTANCE_ID` debe conservarse incluso en traspasos.
   **Corrección:** fijarlo así: «el `.env` se cifra con `age` hacia el destinatario `BACKUP_AGE_RECIPIENT` (variable de entorno, nunca en el repo) como `environment.env.age`; `restore.py --identidad <archivo>` lo descifra». En consecuencia, la prueba de «clave incorrecta → salida ≠ 0» pasa a ser obligatoria, no condicional.

4. **Aislamiento del proyecto Docker en el ensayo.** `backup.sh` usa `docker compose` sin `-p`, así que el nombre del proyecto sale del directorio. También ejecuta `stop proxy cron web` y su `trap` hace `up -d` (backup.sh:8-9). Por otro lado, `compose.yaml:2` fija `image: hefesto-crm:24.0.2`, un tag global: el build del ensayo puede pisar una imagen ajena con ese mismo tag.
   **Corrección:** el ensayo exporta `COMPOSE_PROJECT_NAME=ensayo-crm-$$` antes de cualquier llamada. Además usa un override `-f compose.ensayo.yaml` (generado en el tmp) que cambia `image:` a `ensayo-crm-$$:local`. El `trap` hace `docker compose -p ensayo-crm-$$ down -v` y `docker image rm ensayo-crm-$$:local`; nunca `--rmi all`. Los scripts `.py` deben respetar `COMPOSE_PROJECT_NAME` y no fijar `-p`.

5. **El build necesita red que el plan prohíbe.** El `Dockerfile:6` descarga el código de Dolibarr desde `codeload.github.com`. Sin embargo, plan.md:175 permite «no red salvo la descarga de imágenes». El ensayo con la app real es imposible sin ese build.
   **Corrección:** autorizar de forma explícita esa descarga, que ya va verificada por SHA-256. La alternativa es declarar que el ensayo usa base y volúmenes sintéticos sin la imagen `web`. Pero `backup.sh` usa `run … web tar` para los volúmenes, así que en ese caso hay que especificar qué contenedor usa `tar`, por ejemplo `alpine` con los mismos volúmenes.

6. **La fila testigo y `tables_after_drop` están mal definidos.** «Borra la tabla» (plan.md:125) no dice cuál. Con `DOLI_INSTALL_AUTO=1` (compose.yaml:5), la base de Dolibarr tiene cientos de tablas `llx_*`. Además, `restore.py` exige «destino vacío».
   **Corrección:** especificarlo así:
   - Insertar 1 fila en `llx_societe` (`nom='ENSAYO-$$'`).
   - Destruir y recrear la base: `DROP DATABASE dolidb; CREATE DATABASE dolidb` como root.
   - `tables_after_drop` = `SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='dolidb'`.
   - `restored_rows` = `COUNT(*)` de `llx_societe WHERE nom='ENSAYO-$$'`.
   - Volúmenes: `documents` y `custom` (la base va por dump), con salida esperada `restored_files=2 (documents custom)`.

   Si la autoinstalación no se usa, la cabecera del ensayo debe declararlo, tal como pide el plan.

7. **La verificación de la Tarea 2 no comprueba la salida.** `verificar.sh` guarda solo el código de salida. Las condiciones «la salida contiene `seeded_rows=1`…» (plan.md:131) no las aplica nadie, y un ensayo que imprima esas líneas fijas con `echo` pasa igual.
   **Corrección:**
   - Comando: `bash -c 'set -o pipefail; out=$(/home/cesar/bin/carga-segura ensayo-hefesto-crm-dolibarr-mariadb -- bash tests/ensayo-restauracion.sh) || exit 1; printf "%s\n" "$out"; for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 "restored_files=2 (documents custom)"; do grep -qxF "$l" <<<"$out" || exit 1; done'`.
   - Exigir que cada valor salga de una consulta (`mariadb -N -e …`) y no de un literal. Prohibirlo con un grep negativo: `! grep -qE 'echo .?(seeded|restored)_rows=1' tests/ensayo-restauracion.sh`.

8. **La verificación de la Tarea 1 depende de un `$TMP_ENV` que nadie define.** El comando que se pasa a `verificar.sh` (plan.md:106) usa `"$TMP_ENV"`, pero la creación queda descrita en prosa. El valor `__PLACEHOLDER__` en `CRM_HOST` deja `https://__PLACEHOLDER__`, que sí renderiza. `$S` tampoco se define en el plan.
   **Corrección:**
   - Definir `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
   - Comando autocontenido: `'T=$(mktemp); trap "rm -f $T" EXIT; sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$T"; bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q && bash scripts/coolify-check.sh'`.
   - Incluir `coolify-check.sh`: ya existe y el plan lo ignora.
   - Fijar la forma (A), porque hay `compose.yaml` en la raíz y `coolify-check.sh:14` lo valida ahí. Así se eliminan las ramas (B)/(C), que confunden al implementador.

9. **Tarea 4: copiar el workflow de gokapi sin adaptarlo arrastra referencias ajenas** (rutas, imagen y escaneo trivy de otro kit). El plan solo dice «copia… y añade bats» (plan.md:154).
   **Corrección:** enumerar los pasos exactos del workflow nuevo:
   - checkout;
   - `bash -n` y `shellcheck -S warning` sobre `scripts/*.sh tests/*.sh`;
   - `python3 -m py_compile scripts/*.py`;
   - render de `deploy/compose.yaml` con `deploy/.env.example` rellenado;
   - `bash scripts/coolify-check.sh` (requiere `jq`);
   - `bats tests/receta.bats`;
   - gitleaks 8.18.4;
   - `permissions: contents: read`.

   Además, exigir que el workflow no haga referencia a ningún archivo que no exista en este repo, con un test bats que lo compruebe.

10. **Los tests del catálogo son demasiado débiles.** `grep -qE 'licencia'`, `'estado:'` y `'url:'` (plan.md:145) aceptan esas palabras en cualquier parte, incluso en un comentario. `ensayo_resultado` no se compara con el resultado real.
    **Corrección:** comprobar con `yq` las claves anidadas (`.respaldo.ensayo`, `.despliegue.estado == "no-desplegado"`, `.despliegue.url == null`) y que `ensayo_resultado` contenga `restored_rows=1`. Fijar las licencias verificables que ya están en el repo: Dolibarr GPL-3.0-or-later (README.md:51), el digest base del `Dockerfile:1` y `SOURCE_COMMIT` (`Dockerfile:3`), porque el compose no fija digest (`compose.yaml:2`).

11. **«Destino vacío» en `restore.py` no está definido para este kit.**
    **Corrección:** destino vacío = `dolidb` sin tablas y volúmenes `documents`/`custom` sin entradas. `restore.py` debe salir distinto de 0 sin escribir nada si no se cumple, con un caso en el ensayo que lo pruebe: restaurar sobre la base sembrada tiene que fallar.

12. **Contradicción en zona sensible.** El plan pide que lo construya «sonnet o Codex» y que confirme Codex desde el 10-dic (plan.md:182-183), pero Codex está sin cuota hasta el 10-dic (plan.md:12). Si construye Codex después del 10-dic, no puede confirmar la misma casa.
    **Corrección:** fijar «construye sonnet; confirma Codex desde el 10-dic».

PLAN_LISTO
