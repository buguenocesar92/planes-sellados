# Plan: integración del kit `hefesto-notas-memos-supabase` (grupo A del traspaso de MVP a Hefesto)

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
- `scripts/backup.py`: presente · `scripts/restore.py`: FALTA · `scripts/check_backup.py`: FALTA
- `tests/receta.bats`: FALTA · `tests/ensayo-restauracion.sh`: FALTA
- workflows: `` · `.gitleaks.toml`: FALTA

Archivos versionados (sin .github, docs ni sql):
```
.env.example
.gitignore
LICENSE-Memos.txt
README.md
certs/README.md
compose.bootstrap.yaml
compose.yaml
examples/bitacora.md
examples/reunion.md
ops/preflight.sh
ops/preflight.sql
ops/production.sql
scripts/backup.py
scripts/configure.py
scripts/coolify-check.sh
scripts/restore_db.py
scripts/restore_files.py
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
- el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-notas-memos-supabase -- bash tests/ensayo-restauracion.sh`;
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
`bash $S/verificar.sh integ-notas-memos-supabase 1 'bats tests/receta.bats && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q'` → sale 0.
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
`bash $S/verificar.sh integ-notas-memos-supabase 2 '/home/cesar/bin/carga-segura ensayo-hefesto-notas-memos-supabase -- bash tests/ensayo-restauracion.sh'` → sale 0 y la
salida contiene `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`; y
`bash $S/verificar.sh integ-notas-memos-supabase 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'` → sale 0.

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
Verificación: `bash $S/verificar.sh integ-notas-memos-supabase 3 'bats tests/receta.bats'` → todos ok.

## Tarea 4: CI y secretos (solo lo que falte)

Archivo: el workflow existente en `.github/workflows/`. Si no hay ninguno, copia el de gokapi (`git show`) y añade
`bats tests/receta.bats`. Si hay, el ÚNICO cambio permitido es añadir lo que falte de: shellcheck y `bash -n` sobre `tests/*.sh`;
render de `deploy/compose.yaml` con `deploy/.env.example`; `bats tests/` o `bats tests/receta.bats`; gitleaks 8.18.4;
`permissions: contents: read`. No toques el job `trivy` ni los demás pasos. La CI NO corre el ensayo. `.gitleaks.toml` solo
con `[allowlist]` si hace falta.
Verificación: `bash $S/verificar.sh integ-notas-memos-supabase 4 'gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-notas-memos-supabase final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza
sin llamar a ningún modelo si falta alguno):
- `bash $S/verificar.sh integ-notas-memos-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-notas-memos-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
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

La crítica de este plan (sha256 `d0ff555c0d7c0aa48366ed7d0fe844f53e610ed819ad0bca67a6483b65630129`) objetó los puntos de abajo. Son parte del plan: aplica cada «Corrección» en la
tarea que corresponde y, donde la corrección reemplaza un test, un comando o un criterio de arriba, **manda la corrección**.
Si una corrección contradice el código real del kit, no la fuerces: escribe en bloqueo.md el punto, el archivo:línea y el motivo.

Reviso el plan contra el código del kit (`compose.yaml`, `scripts/*.py`, `docs/RESTORE.md`, `coolify-check.sh`); ya terminé la lectura y estas son las objeciones.

1. **El diagnóstico omite cómo restaura el kit hoy y el grep de la Tarea 2 lo deja fallar o lo obliga a reescribirlo.** El kit no tiene `scripts/restore.py`: restaura con `scripts/restore_db.py` y `scripts/restore_files.py`, y `docs/RESTORE.md:5` los documenta. La verificación pide `grep -cE "scripts/(backup|check_backup|restore)\.py" ... -ge 3`, y ese patrón no reconoce `restore_db.py` ni `restore_files.py`. Así el implementador queda empujado a crear un `restore.py` nuevo, contra la regla de «no reescribir».
   **Corrección:** añadir al diagnóstico que la restauración son estos dos scripts. El ensayo debe llamar a ambos, sin crear `restore.py`. La verificación pasa a ser `grep -cE "scripts/(backup|check_backup|restore_db|restore_files)\.py" tests/ensayo-restauracion.sh` con `-ge 4`. El contrato de `--confirmar CONFIRMAR_RESTAURACION` y `restore-report.json` se aplica a esos dos scripts, o se declara fuera de alcance. Hay que elegir una de las dos opciones y escribirla.

2. **El contrato «el `.env` nunca sale en claro» contradice el código y no dice cómo cumplirlo.** `scripts/backup.py:12` copia `.env` en claro dentro del respaldo y `:14` lo incluye en el manifiesto. Además, `check_backup.py` debe salir con 4 si encuentra un secreto en claro. Si se aplica tal cual, todo respaldo real falla; si no se aplica, el ensayo pasa con el contrato incumplido. «Corrección mínima» no basta para un constructor sin criterio propio.
   **Corrección:** fijar la decisión.
   - Opción (a): `backup.py` cifra `.env` con `age -r "$AGE_RECIPIENT"` hacia `.env.age`, borra la copia en claro y actualiza el manifiesto. El ensayo genera una clave desechable con `age-keygen`, y `check_backup.py` comprueba que no exista `.env` en el directorio del respaldo.
   - Opción (b): declarar en «Fuera de alcance» que el cifrado queda a cargo del operador, como dice hoy `README.md:32`, y quitar la salida 4.

   Hay que indicar también qué claves nuevas lleva `manifest.json` (`software`, `base`) sin romper las validaciones de `restore_db.py:8-9` y `restore_files.py:7-8`, que solo revisan `product`, `version` y `status`.

3. **El ensayo puede tocar el volumen real de producción (riesgo de datos).** El volumen se llama `${VOLUME_PREFIX:-hefesto-notas}-files` (`compose.yaml:62`). `backup.py` y `restore_files.py` ejecutan `docker compose` en la raíz de la copia temporal. Si el `.env` sintético no fija `VOLUME_PREFIX`, el ensayo vacía o restaura `hefesto-notas-files`, que es el volumen de una instalación real del host. La regla de nombres `ensayo-…-$$` del plan solo cubre los contenedores que crea el script, no lo que crea compose.
   **Corrección:** exigir en el `.env` sintético `VOLUME_PREFIX=ensayo-notas-$$` y exportar `COMPOSE_PROJECT_NAME=ensayo-notas-$$`. Antes de sembrar, el ensayo debe abortar si `docker volume inspect hefesto-notas-files` existe y fue creado por la propia ejecución. El `trap` borra `docker volume rm ensayo-notas-$$-files` y la red del proyecto.

4. **El ensayo no detecta un defecto real del modo Coolify en `restore_db.py`.** `scripts/restore_db.py:25` pasa `--dbname=postgres` fijo. El conteo de la línea 16 usa `PGDATABASE=${DB_NAME}`. El README (`:42`) ordena `DB_NAME=mvp_<slug>` en Coolify. Con ese valor, la restauración comprueba una base y escribe en otra. Si el ensayo usa el valor por defecto (`postgres`), pasa igual.
   **Corrección:** el ensayo usa `DB_NAME=mvp_ensayo`, distinto de `postgres`, y mide `restored_rows` en esa base. Como el plan exige reproducir los bugs primero, conviene ejecutar el ensayo en rojo con `verificar.sh --rojo` antes del arreglo. El arreglo mínimo es cambiar `'--dbname=postgres'` por `'--dbname='+os.environ.get('DB_NAME','postgres')` o simplemente quitar el argumento para heredar `PGDATABASE`.

5. **No dice cómo conectar la base efímera con los servicios de compose, ni qué TLS usar.** `PGHOST=${DB_HOST}` y el puerto fijo `"5432"` (`compose.yaml:2-3`) se resuelven dentro de la red del proyecto compose. Un contenedor `ensayo-pg-$$` lanzado aparte no queda accesible por su nombre. El kit acepta `DB_SSLMODE` distinto de `verify-*` (`README.md:43`, `preflight.sh:7-9`), pero el plan sugiere montar una CA sin decidir nada.
   **Corrección:** indicar `docker network create ensayo-notas-$$`, arrancar la base con `--network ensayo-notas-$$ --network-alias ensayo-pg`, y añadir a la copia temporal un `compose.ensayo.yaml` que declare `networks.default.external: true, name: ensayo-notas-$$`, usándolo con `COMPOSE_FILE=compose.yaml:compose.ensayo.yaml`. Los scripts llaman a `docker compose` sin `-f`, así que respetan `COMPOSE_FILE`. Decidir también: `DB_SSLMODE=verify-full` con CA desechable (SAN `DNS:ensayo-pg`) en `certs/ca.crt` de la copia, o `disable` con el límite declarado en la cabecera. Rol: `DB_USER=memos_app`, creado con el `sql/01-supabase-app.sql` del kit.

6. **La verificación de la Tarea 2 da por buena una salida que no comprueba.** `verificar.sh` guarda solo el código de salida. Las frases «la salida contiene `seeded_rows=1`…» no se verifican en ningún sitio, y un `echo` fijo las cumple.
   **Corrección:** el comando registrado debe ser `bash -o pipefail -c '/home/cesar/bin/carga-segura ensayo-hefesto-notas-memos-supabase -- bash tests/ensayo-restauracion.sh | tee /tmp/ensayo-notas.out' && grep -qx seeded_rows=1 /tmp/ensayo-notas.out && grep -qx tables_after_drop=0 /tmp/ensayo-notas.out && grep -qx restored_rows=1 /tmp/ensayo-notas.out && grep -qE "^restored_files=1 \(files\)$" /tmp/ensayo-notas.out`. Además, el plan debe exigir que cada número salga de una consulta (`psql -Atc "select count(*) ..."` y `find /files -type f | wc -l` dentro de `filetools`) y nunca de un literal. Añadir un criterio comprobable: `grep -nE "echo[[:space:]]+['\"]?(seeded|restored)_" tests/ensayo-restauracion.sh` no debe encontrar nada.

7. **Falta un caso negativo en el ensayo.** El contrato exige destino vacío y validación de sha256, pero el ensayo solo prueba el camino feliz.
   **Corrección:** el ensayo también corrompe un byte de `public.dump` en una copia del respaldo y exige que `check_backup.py` salga con 2 y `restore_db.py` falle. También ejecuta `restore_db.py` sobre `public` ya restaurado y exige que falle con «public no esta vacio». Imprime `tamper_rejected=1` y `nonempty_rejected=1` e incluye ambos en el grep de la objeción 6.

8. **La Tarea 1 deja la forma abierta aunque solo vale una.** «Se conserva la que ya tenga el kit», pero el kit no tiene `deploy/` y el bats del plan está escrito para la forma (A).
   **Corrección:** decir explícitamente «forma (A): `deploy/compose.yaml` = `include:` + `- ../compose.yaml`». Hay que añadir una advertencia: con `-f deploy/compose.yaml`, el directorio de proyecto es `deploy/` y compose busca `.env` allí. `deploy/README.md` debe indicar `--project-directory .` o `--env-file .env`. Si no, en producción las variables `:?` fallan.

9. **El test de catálogo pasa con valores falsos.** `'licencia'`, `'estado:'` y `'url:'` coinciden con cualquier línea, y `ensayo_resultado:` no se contrasta con el ensayo.
   **Corrección:** añadir `grep -qE '^[[:space:]]+ensayo_resultado:.*restored_rows=1.*2026-12-06' "$RAIZ/catalogo.yaml"`, `grep -qE 'sha256:24c2707ddd8fbd2ceaa7a61ecab86a53cdcde640b24ce572b73da14b00b5785f' "$RAIZ/catalogo.yaml"` y `grep -qE '^[[:space:]]+estado:[[:space:]]*no-desplegado' "$RAIZ/catalogo.yaml"`. Para la licencia, el kit incluye `LICENSE-Memos.txt` (Memos es MIT; verificarlo en ese archivo), así que hay que exigir que el valor coincida con ese archivo y no aceptar `NO VERIFICADO`.

10. **La Tarea 4 copia el workflow de gokapi a ciegas e ignora el chequeo propio del kit.** No existe `.github/` en el repo, así que se aplica «copia el de gokapi». Ese workflow traerá pasos de otro kit (render de su compose, trivy sobre su imagen), y el plan prohíbe tocar trivy. Por otro lado, el kit ya tiene `scripts/coolify-check.sh`, su verificación de contrato, y el plan no lo integra en ninguna parte.
    **Corrección:** al copiar, sustituir toda referencia a gokapi (imagen, nombres, rutas) por las de este kit, con este criterio: `grep -ri gokapi .github/` debe quedar vacío. Añadir el paso `bash scripts/coolify-check.sh` (requiere `jq`). Incluir `scripts/*.sh` en shellcheck. Añadir `bash scripts/coolify-check.sh` a la verificación final de la Tarea 1.

11. **El `README.md` y `docs/RESTORE.md` quedan desactualizados.** `README.md:34` dice «falta ejecutar… restauración real». Tras la Tarea 2 eso es falso, o queda a medias si la base es sintética.
    **Corrección:** en la Tarea 2, actualizar esa línea con la fecha, el comando y el límite del ensayo. Si se adopta el cifrado de la objeción 2, actualizar también `README.md:30-32` y `docs/RESTORE.md:5`.

12. **Los commits de la Tarea 2 no incluyen las rutas que el plan permite tocar.** Si se corrige `restore_db.py` (objeción 4) o `backup.py` (objeción 2), la Tarea 2 debe nombrar esos archivos.
    **Corrección:** en la Tarea 2, enumerar los archivos así: `tests/ensayo-restauracion.sh`, `scripts/check_backup.py` (crear), `scripts/backup.py`, `scripts/restore_db.py`, `scripts/restore_files.py` (solo con las correcciones indicadas), `README.md` y `docs/RESTORE.md`. Esas son las rutas del `git commit --only`.

PLAN_LISTO
