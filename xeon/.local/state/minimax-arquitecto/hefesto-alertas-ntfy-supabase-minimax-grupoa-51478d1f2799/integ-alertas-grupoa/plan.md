# Plan: cierre de integración del kit `hefesto-alertas-ntfy-supabase` (Grupo A del traspaso de MVP a Hefesto)

## Por qué este plan lo escribió y selló la misma sesión que construye

La cadena de arquitectos (`codex`, `gemini`, `copilot`, `minimax`) no devolvió plan: `codex` sin cuota
(hasta el 10-dic), `gemini` enruta por `agy` (vetado para esta sesión), `copilot` sin cuota y
`minimax` con la ventana del Token Plan agotada (429). Por eso este plan lo escribió el arquitecto de
la propia sesión y se selló con `ARQ_CRITICA_PLAN=0`, dejando el porqué escrito aquí: la crítica de
otra casa no pudo correr porque no había arquitecto con cuota en el momento de sellar. El plan se
sostiene sobre el código real leído con `git show origin/develop:<ruta>` y sobre una corrida REAL del
ensayo de restauración ejecutada en este host el 2026-12-08, no sobre suposiciones.

## Diagnóstico (medido el 2026-12-08 sobre `origin/develop` = `d15db98`)

Lo que YA existe en `origin/develop` y NO se toca: `deploy/compose.yaml` (dos líneas, `include:
../compose.yaml`), `deploy/.env.example` (solo nombres, vacíos), `deploy/README.md` (orden de
instalación), `catalogo.yaml` (software, licencia, receta, variables, documentación, despliegue,
respaldo, secretos), `scripts/backup.py`, `scripts/check_backup.py`, `scripts/restore_db.py`,
`scripts/restore_files.py`, `scripts/restore.py`, `tests/{backup,bats de restore,compose,coolify-check,
env-example,preflight,preflight-static}.bats`, `tests/helper.bats`, `tests/helper.bash` y
`.github/workflows/ci.yml` (bats, shellcheck, gitleaks 8.18.4, `permissions: contents: read`).

Falta, y por eso el kit no cierra el Grupo A:

1. **`scripts/restore.py` es un shim de 7 líneas** (`origin/develop:scripts/restore.py:1-7`): delega
   en `restore_db.main()` y solo eso. Consecuencias medidas: NO exige `--confirmar
   CONFIRMAR_RESTAURACION`; NO valida el sha256 de `files.tar.gz` antes de escribir nada; NO exige
   destino vacío (el volumen de adjuntos) antes de escribir la base; NO deja `restore-report.json`;
   NO escribe línea de auditoría propia. `restore_db.py` y `restore_files.py` son especialistas que
   sí validan su parte, pero el punto de entrada uniforme es el que decide si se escribe.
2. **No existe `tests/ensayo-restauracion.sh`**: nadie probó de verdad una restauración sobre una base
   vacía dejando el servicio sano. `tests/restore.bats` prueba especialistas con datos sintéticos, no
   el contrato de punta a punta.
3. **No existe `tests/receta.bats`**: nada fija que `deploy/compose.yaml` sea la receta única, que
   `deploy/.env.example` solo declare nombres y toda variable sin valor por defecto del compose
   efectivo, ni que `catalogo.yaml` declare software, licencia, receta, respaldo con ensayo y
   despliegue.
4. **`compose.yaml:21-26`: el servicio `permissions` no tiene `command`.** La imagen
   `postgres:17-alpine` arranca su propio postgres y aborta ("Database is uninitialized and
   superuser password is not specified"), y `app` (`depends_on: permissions: {condition:
   service_completed_successfully}`, `compose.yaml:37`) nunca llega a levantarse. Es el rojo
   reproducible del ensayo.
5. **`catalogo.yaml`**: le falta `software.digest`, `respaldo.ensayo` y `respaldo.ensayo_resultado`;
   y `despliegue.verificado` dice "2026-12-06" cuando el proyecto `hefesto` de Coolify sigue sin
   aplicaciones. Verificado hoy por la API con el token de `~/.config/coolify/token` contra
   `http://10.77.0.1:8000`: `applications` = 0, `databases` = 0, `services` = 1 (el `supabase`
   compartido, que NO es de este kit), `projects` = 2 (`My first project` y `hefesto`) ambos con 0
   recursos. **El kit NO está desplegado; el alta es manual y la URL es `null`.**
6. **`.github/workflows/ci.yml`**: no lintea `tests/*.sh` con shellcheck ni pasa `bash -n`.
7. **`docs/CONTRATO.md:13-31`**: las citas de línea del compose ya están desfasadas (dice
   `compose.yaml:3` para `DB_HOST`, que está en la 2; `compose.yaml:21` para
   `SUPABASE_DEDICATED_CONFIRMED`, que está en la 17; `compose.yaml:41` para `PUBLIC_URL`, que está
   en la 40) y la Tarea 4 mueve la línea del `command` de `permissions` y todas las de abajo.
8. **`README.md:31`** dice "No se ejecutó Docker, migraciones, push ni restauración en infraestructura
   real": con el ensayo ejecutado, esa frase queda contradicha por la evidencia del propio repo.

**YA VERIFICADO EN ESTE ENTORNO (no re-verificar):** una corrida real del ensayo de restauración dio
`ENSAYO OK` con `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`, `restored_files=1 (files)`,
la fila testigo con nota `fila testigo` y el archivo `archivo testigo` vuelven, y `ntfy` queda **Healthy**
tras restaurar. El ensayo limpia sus contenedores, redes y volúmenes (verificado: `docker ps -a`,
`docker network ls` y `docker volume ls` sin residuos `ensayo-alertas`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son scripts de operación, un compose, un test
  bats y una entrada YAML: código lineal sin jerarquías ni variantes de comportamiento propias que un
  patrón ordene. Introducir uno sería sobreingeniería sobre el contrato de respaldo, que ya tiene
  forma propia y probada.

## Docker permitido

Solo para (a) `tests/ensayo-restauracion.sh` y (b) `docker compose ... config`. Autorizado además el
Postgres efímero de la suite propia del repo (`postgres:17-alpine`, contenedores `ntfy_pg_*_$$` que
levanta `tests/helper.bash:35`, sin volúmenes y con puertos solo en `127.0.0.1`, borrados en
`teardown`).

Reglas, sin excepción:

- el ensayo se ejecuta únicamente con
  `/home/cesar/bin/carga-segura ensayo-alertas-grupoa -- bash tests/ensayo-restauracion.sh`;
  contenedores, redes y volúmenes propios y efímeros (nombre `ensayo-` y `$$`), destruidos al salir;
- nunca `docker ps -a`/`rm`/`stop`/`prune` sobre recursos ajenos; nada de lo que existe en el host se
  toca salvo los `ensayo-*`/`ntfy_pg_*` que crea el propio comando;
- `.env` sintético generado al vuelo y clave age desechable; nunca se lee ni se imprime un `.env` real;
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify` ni subir el cupo de `carga-segura`;
- `carga-segura` **puede esperar en la fila** (`/home/cesar/bin/carga-segura:182` es un
  `until tranquilo; do … sleep 60; done` sin tope): eso NO es un fallo del ensayo. Si el wrapper no
  arranca, se espera y se relanza; no se declara roto el ensayo por eso.

## Tarea 1: El punto de entrada uniforme `restore.py` con contrato completo

**Archivo:** `scripts/restore.py` (reescribir el shim de `origin/develop:scripts/restore.py:1-7`).

Comportamiento exigido, en este orden y sin escribir nada antes de validar:

1. **Argumentos**: `<respaldo>` obligatorio; `--directo` opcional; `--dry-run` opcional;
   `--confirmar CONFIRMAR_RESTAURACION` obligatorio para escribir. `--dry-run` y `--confirmar` juntos
   se rechazan **en cualquier orden** (salida 1, mensaje "No se pueden combinar --dry-run y
   --confirmar."). Sin `--confirmar` ni `--dry-run` se aborta con salida 3 y el mensaje que nombra la
   constante `CONFIRMAR_RESTAURACION`.
2. **Manifiesto y checksum**: se llama a `scripts/check_backup.py <respaldo> --software hefesto-alertas`
   (ya valida `manifest['sha256']` contra `data.tar.gz`, la línea 1 de `SHA256SUMS` y la ausencia de
   secretos en claro, `origin/develop:scripts/check_backup.py:41-46`); si sale distinto de 0, `restore.py`
   devuelve ese código y no escribe nada.
3. **Artefactos con hash obligatorio**: si el respaldo trae `files.tar.gz`, su sha256 debe estar
   declarado en `manifest['files_sha256']['files.tar.gz']` y coincidir. Si el manifiesto NO declara el
   hash → salida 2 y "El manifiesto no trae el sha256 de files.tar.gz; no se escribio nada.". Si el
   hash declarado no coincide → salida 2 y "sha256 de files.tar.gz incorrecto; no se escribio nada."
   Esto cierra el hueco de `origin/develop:scripts/restore_files.py:58` (`if esperado and real !=
   esperado`: sin hash declarado, el artefacto pasaba sin comprobar).
4. **Destino vacío, validado ANTES de escribir**: en modo compose, `app` debe estar detenida y el
   volumen de adjuntos vacío; en `--directo` también se valida el volumen. Con destino no vacío →
   salida 3 y "no se escribio nada". Se valida **antes** de tocar la base, para no dejar la base
   restaurada y fallar después por el volumen.
5. **`--dry-run`**: valida manifiesto, checksum y hashes y sale 0 sin escribir nada
   ("Simulacion: el respaldo es integro; no se escribio nada.").
6. **Restauración**: base con `scripts/restore_db.py <respaldo> [--directo]` y adjuntos con
   `scripts/restore_files.py <respaldo>`; ambos abortan si su destino no está vacío.
   **Si el respaldo trae `files.tar.gz` y se pide `--directo`, se falla cerrado** (salida 1, mensaje
   "el modo --directo no restaura adjuntos: use el compose"): `restore_files.py` solo sabe trabajar
   por compose (`origin/develop:scripts/restore_files.py:69-80`), así que en `--directo` los adjuntos
   NO se restaurarían y el informe mentiría con `resultado: ok`.
7. **Informe y auditoría**: se escribe `restore-report.json` junto al respaldo con `ts`, `software`,
   `version`, `database`, `sha256`, `modo`, `resultado` y `archivos`; y **una sola** línea de auditoría
   con formato único `software= origen= sha256= base= archivos= resultado=`. `resultado` es `ok` solo si
   se restauró base **y** adjuntos; si el respaldo no trae `files.tar.gz` (respaldo hecho con
   `--directo`), `resultado` es `parcial` y `archivos.estado` es `omitido`; nunca `ok` con adjuntos
   sin restaurar. El informe **no** lleva rutas absolutas del entorno.
8. **Fallo**: cualquier error (incluido `SystemExit`, que hereda de `BaseException` y NO lo captura
   `except Exception`) se traduce en salida 1 y una línea de auditoría con `resultado=error`; el
   mensaje sale por stderr sin valores sensibles.

**Test (bats, `tests/restore.bats`, casos nuevos):** el repo ya tiene `tests/helper.bash` con
`arrancar_pg`/`esperar_pg` (Postgres efímero en `127.0.0.1`, borrado en `teardown`) y
`tests/backup.bats` que ya sabe hacer un respaldo con `backup.py --directo`. Casos a añadir:

```bash
@test "restore.py no restaura sin la confirmacion explicita" {
  run python3 "$REPO_ROOT/scripts/restore.py" "$RUN_DIR" --directo
  [ "$status" -ne 0 ]
  [[ "$output" == *"CONFIRMAR_RESTAURACION"* ]]
}
@test "restore.py con --confirmar restaura y deja restore-report.json" {
  run env PGHOST=127.0.0.1 PGPORT="$PUERTO_DESTINO" PGUSER=postgres PGPASSWORD=clave-ficticia PGDATABASE=postgres \
    python3 "$REPO_ROOT/scripts/restore.py" "$RUN_DIR" --directo --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 0 ]
  [ -f "$RUN_DIR/restore-report.json" ]
}
@test "restore.py rechaza --dry-run y --confirmar combinados, en cualquier orden" {
  run python3 "$REPO_ROOT/scripts/restore.py" "$RUN_DIR" --dry-run --confirmar CONFIRMAR_RESTAURACION --directo
  [ "$status" -eq 1 ]
  [[ "$output" == *"No se pueden combinar"* ]]
  run python3 "$REPO_ROOT/scripts/restore.py" "$RUN_DIR" --confirmar CONFIRMAR_RESTAURACION --dry-run --directo
  [ "$status" -eq 1 ]
  [[ "$output" == *"No se pueden combinar"* ]]
}
@test "restore.py rechaza files.tar.gz alterado antes de escribir la base" {
  printf 'x' > "$RUN_DIR/files.tar.gz"
  registrar_adjuntos "$(printf '0%.0s' $(seq 64))"
  run env PGHOST=127.0.0.1 PGPORT="$PUERTO_DESTINO" PGUSER=postgres PGPASSWORD=clave-ficticia PGDATABASE=postgres \
    python3 "$REPO_ROOT/scripts/restore.py" "$RUN_DIR" --directo --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -ne 0 ]
  [[ "$output" == *"files.tar.gz"* ]]
  run docker exec "$DESTINO" psql -U postgres -tAc "SELECT count(*) FROM pg_tables WHERE schemaname='public'"
  [ "$output" = "0" ]
}
@test "restore.py rechaza files.tar.gz sin hash declarado antes de escribir la base" {
  printf 'x' > "$RUN_DIR/files.tar.gz"
  run env PGHOST=127.0.0.1 PGPORT="$PUERTO_DESTINO" PGUSER=postgres PGPASSWORD=clave-ficticia PGDATABASE=postgres \
    python3 "$REPO_ROOT/scripts/restore.py" "$RUN_DIR" --directo --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -ne 0 ]
  [[ "$output" == *"files.tar.gz"* ]]
}
@test "restore.py no deja la ruta absoluta del entorno en restore-report.json" {
  run env PGHOST=127.0.0.1 PGPORT="$PUERTO_DESTINO" PGUSER=postgres PGPASSWORD=clave-ficticia PGDATABASE=postgres \
    python3 "$REPO_ROOT/scripts/restore.py" "$RUN_DIR" --directo --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 0 ]
  run grep -c "$REPO_ROOT" "$RUN_DIR/restore-report.json"
  [ "$output" = "0" ]
}
```

Helper a añadir en `tests/restore.bats` (registra el hash real o el indicado):

```bash
registrar_adjuntos() { # [sha256]
  python3 - "$RUN_DIR" "${1:-}" <<'PY'
import hashlib, json, sys
d, h = sys.argv[1], sys.argv[2]
m = json.load(open(d + '/manifest.json'))
h = h or hashlib.sha256(open(d + '/files.tar.gz', 'rb').read()).hexdigest()
m.setdefault('files_sha256', {})['files.tar.gz'] = h
json.dump(m, open(d + '/manifest.json', 'w'))
PY
}
```

**Verificación:**
`bash $S/verificar.sh integ-alertas-grupoa 1 'bats tests/restore.bats'` → sale 0.
**Rojo previo (TDD):** antes de escribir `scripts/restore.py`, el mismo comando debe fallar porque el
shim no exige confirmación ni valida hashes: `bash $S/verificar.sh integ-alertas-grupoa 1 --rojo 'bats tests/restore.bats'`
→ sale 0 (el test falló). Tras el rojo, la verificación en verde con el mismo comando.

## Tarea 2: El compose que la receta despliega puede levantar el servicio

**Archivo:** `compose.yaml`, servicio `permissions` (`origin/develop:compose.yaml:21-26`).

Se añade `command: ["chown", "-R", "1000:1000", "/files"]` con el comentario de por qué: el volumen de
adjuntos lo usa ntfy como usuario `1000:1000`; sin orden explícita la imagen de postgres arranca su
propio postgres y falla, y el servicio `app` nunca llega a levantarse.

**Test (bats):** un caso en `tests/compose.bats` que comprueba que `permissions` declara el `command`
de `chown` sobre `/files`:

```bash
@test "el servicio permissions deja el volumen de adjuntos listo para ntfy" {
  run python3 -c "import yaml,sys;d=yaml.safe_load(open(sys.argv[1]));c=d['services']['permissions']['command'];assert c==['chown','-R','1000:1000','/files'],c" "$REPO_ROOT/compose.yaml"
  [ "$status" -eq 0 ]
}
```

**Verificación:**
`bash $S/verificar.sh integ-alertas-grupoa 2 'bats tests/compose.bats && docker compose --env-file .env.example -f compose.yaml config --quiet && docker compose --env-file .env.example -f deploy/compose.yaml config --quiet'` → sale 0.
**Rojo previo:** el mismo comando con `--rojo` antes del cambio → el test del `command` falla.

## Tarea 3: La prueba de verdad del contrato de respaldo (el ensayo)

**Archivo:** `tests/ensayo-restauracion.sh` (crear; ejecución manual, la CI NO lo corre).

Qué debe hacer, en este orden:

- trabaja en una **copia temporal** del kit (sin `.git` ni `.env` reales), con `.env` sintético y clave
  age desechable; nunca lee ni imprime un `.env` real;
- base efímera en contenedor propio (`ensayo-alertas-$$`) con **TLS** (CA y certificado de servidor
  desechables generados con `openssl`), porque el compose exige `DB_SSLMODE=verify-full` y la CA en
  `/certs/ca.crt`; usa el rol y el SQL que fija el kit (`sql/01-supabase-app.sql`);
- el compose real del kit (preflight, permissions, app) contra esa base, con redes y volúmenes propios
  `ensayo-` y `$$`, destruidos en el `trap`;
- **siembra exactamente 1 fila testigo y 1 archivo** en el volumen de adjuntos;
- corre `python3 scripts/backup.py`, `python3 scripts/check_backup.py <respaldo> --software
  hefesto-alertas` y `python3 scripts/restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION` del kit
  (nunca `pg_dump`/`pg_restore` sueltos para la prueba);
- **destruye**: borra el esquema `public` y vacía el volumen de adjuntos;
- restaura y comprueba que vuelve **exactamente lo sembrado**: la fila testigo con su contenido
  (`nota='fila testigo'`) y el archivo con su contenido (`'archivo testigo'`), no solo los conteos;
- deja `ntfy` **Healthy** arrancando sobre lo restaurado;
- imprime exactamente `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`,
  `restored_files=1 (files)` y `ENSAYO OK`; sale 0 solo si vuelve lo sembrado.

**Verificación:**
`bash $S/verificar.sh integ-alertas-grupoa 3 '/home/cesar/bin/carga-segura ensayo-alertas-grupoa -- bash tests/ensayo-restauracion.sh'`
→ sale 0 y la salida contiene `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1` y `ENSAYO OK`.
**Rojo previo:** con `compose.yaml` SIN el `command` de la Tarea 2, el mismo comando falla y el motivo
es `permissions`/`app` (el compose no levanta), no una herramienta ausente:
`bash $S/verificar.sh integ-alertas-grupoa 3 --rojo '/home/cesar/bin/carga-segura ensayo-alertas-grupoa -- bash tests/ensayo-restauracion.sh'`
→ sale 0 (el ensayo falló).

## Tarea 4: El contrato de la receta y la entrada de catálogo

**Archivos:** `tests/receta.bats` (crear), `catalogo.yaml` (completar, no reescribir).

`tests/receta.bats` fija cuatro cosas:

```bash
#!/usr/bin/env bats
# Contrato de la receta de despliegue (deploy/) y de la entrada de catalogo.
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
@test "catalogo.yaml declara software, licencia, receta, respaldo con ensayo y despliegue" {
  for clave in '^software:' 'licencia' '^receta:' '^respaldo:' 'ensayo_resultado:' '^despliegue:' 'estado:' 'url:'; do
    grep -qE "$clave" "$RAIZ/catalogo.yaml" || { echo "falta $clave"; false; }
  done
}
```

La guarda `[ -n "$(grep -oE '\$\{[A-Za-z_]' …)" ]` se conserva: sin ella, si el regex dejara de casar el
bucle iteraría cero veces y el test pasaría en verde sin comprobar nada.

`catalogo.yaml` conserva su estructura y claves y solo añade lo que falta: `software.digest`
(`sha256:8563a39da2f5a47360618b2ab9200239c76b37f4145f6d627d9ab4368abd23f0`, el mismo digest que
fija `compose.yaml` para ntfy), `respaldo.ensayo` (`tests/ensayo-restauracion.sh`) y
`respaldo.ensayo_resultado` con las líneas REALES de la Tarea 3 y la fecha; y corrige
`despliegue.verificado` con la verificación de HOY (2026-12-08): el proyecto `hefesto` de Coolify
sigue sin aplicaciones (0 aplicaciones, 0 bases; el único `service` es el `supabase` compartido, que
no es de este kit), así que `estado: no-desplegado` y `url: null`, y el motivo es que el alta es
manual. **No se inventa ninguna URL ni ningún despliegue.**

**Verificación:**
`bash $S/verificar.sh integ-alertas-grupoa 4 'bats tests/receta.bats'` → sale 0.

## Tarea 5: La CI lintea los scripts de test y la documentación deja de contradecir la evidencia

**Archivos:** `.github/workflows/ci.yml` (solo el paso de shellcheck), `docs/CONTRATO.md` (citas de
línea), `README.md` (línea de estado).

- `ci.yml`: el paso de shellcheck pasa a
  `shellcheck -S warning scripts/*.sh ops/*.sh tests/helper.bash tests/*.sh` y añade
  `for f in tests/*.sh; do bash -n "$f"; done`. Nada más del workflow cambia (no se toca el job de
  trivy ni los demás pasos).
- `docs/CONTRATO.md`: se corrigen las citas de línea del compose a las reales DESPUÉS de la Tarea 2
  (`DB_HOST`→2, `DB_PORT`→3, `DB_NAME`→4, `DB_USER`→5, `DB_PASSWORD`→6, `DB_SSLMODE`→7,
  `PGSSLROOTCERT`→8, `PUBLIC_URL`→41, `SUPABASE_DEDICATED_CONFIRMED`→18, `SUPABASE_DATA_API_DISABLED`→19,
  `WEB_PUSH_*`→43/44/45, `NTFY_BEHIND_PROXY`→46, `NTFY_PROXY_TRUSTED_HOSTS`→47) y se anota que el
  servicio `permissions` declara `command: [chown, -R, 1000:1000, /files]`. Las citas se comprueban
  contra el archivo, no de memoria.
- `README.md:31`: la frase de estado se corrige para que no contradiga la evidencia: se dice que el
  ensayo de restauración se ejecutó contra un PostgreSQL efímero con TLS en el entorno de pruebas, que
  no se tocaron Supabase ni Coolify reales, y que el alta en Coolify sigue siendo manual.

**Verificación:**
`bash $S/verificar.sh integ-alertas-grupoa 5 'shellcheck -S warning scripts/*.sh ops/*.sh tests/helper.bash tests/*.sh && for f in tests/*.sh; do bash -n "$f"; done && python3 -m py_compile scripts/*.py && bash $S/verificar.sh ... '` → sale 0. Concretamente:
`bash $S/verificar.sh integ-alertas-grupoa 5 'shellcheck -S warning scripts/*.sh ops/*.sh tests/helper.bash tests/*.sh && for f in tests/*.sh; do bash -n "$f"; done && python3 -m py_compile scripts/*.py'` → sale 0.

## Tarea 6: Verificación final

**Verificación final:**
`bash $S/verificar.sh integ-alertas-grupoa final 'bats tests/ && gitleaks detect --source . --no-banner --redact && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'` → sale 0.

Los dos escáneres (`red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`) son obligatorios
porque el cambio toca código. Los dos deben salir con 0.

## Fuera de alcance

- No modificar el software de terceros ni sus versiones de imagen.
- No tocar el repositorio del portal ni el bundle del catálogo; no tocar otros kits ni sus checkouts.
- No desplegar en Coolify ni llamar a su API para desplegar; la llamada de solo lectura para verificar
  el estado ya está hecha y su resultado va en el catálogo.
- No tocar `.githooks` ni la configuración de hooks.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía `verificar.sh`).
- No leer, crear ni imprimir `.env` reales.
- No tocar `docs/RESTORE.md` ni el servicio `preflight` (ya correctos y fuera del hueco medido).
- No reescribir `scripts/backup.py`, `scripts/check_backup.py`, `scripts/restore_db.py` ni
  `scripts/restore_files.py`: el hueco está en el punto de entrada y en el compose, no en ellos.
- Commits en español, uno por tarea, con `git commit --only -- <rutas>` (los archivos nuevos se
  añaden antes con `git add <ruta>`, porque `git commit --only` no acepta rutas sin rastrear), sin
  atribución a IA.

PLAN_LISTO
