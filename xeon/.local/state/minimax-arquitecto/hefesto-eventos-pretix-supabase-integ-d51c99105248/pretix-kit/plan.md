# Plan: cierre del kit `hefesto-eventos-pretix-supabase` (Grupo A — integración)

Repo: worktree `~/ai-worktrees/hefesto-eventos-pretix-supabase-integ`, rama
`feature/integracion-ensayo-6dic` (HEAD `09d77a8`). No cambies de rama. Base del sello: ese HEAD.

## Datos de cliente: no

Este plan no maneja datos de cliente: es la verificación de un kit de software de terceros dentro del
ecosistema propio de Hefesto. Los datos personales que el kit maneja (nombres y correos de asistentes)
solo aparecen dentro del ensayo como una fila y un adjunto sintéticos, y nunca salen del contenedor
efímero.

## Por qué este plan se sella sin crítica externa

La cadena de críticos del arnés es `copilot → deepseek → opus` y no admite MiniMax
(`ARQ_CRITICOS` solo acepta `deepseek|copilot|gemini|opus`). En esta sesión está prohibido usar
Claude, Copilot y agy, y Copilot además no tiene cuota. Por eso el plan se sella con
`ARQ_CRITICA_PLAN=0` y este párrafo como el porqué, tal como permite el propio `sellar`. La revisión
final sí se pide con `ARQUITECTO_CADENA=minimax`, que es la casa que puede mirar este plan.

Objetivo: dejar los **cinco puntos** del Grupo A con evidencia propia y actual. El carril del 6-dic ya
construyó la receta, el catálogo y el contrato de respaldo y los mergeó a `develop` (52da4b2, PR #8).
Lo que quedó a medias es la **prueba** y la **evidencia**: el ensayo real nunca llegó a terminar y el
estado de despliegue se verificó hace dos días. Este plan verifica lo que existe, termina el ensayo de
verdad y deja el estado real reportado.

## Diagnóstico (medido el 8-dic-2026 sobre el HEAD de la rama)

- Punto 1 (receta única): **hecho**. `deploy/compose.yaml` es copia byte a byte de `compose.yaml`
  (`tests/deploy.bats:60`, `cmp`); `deploy/.env.example` declara 15 nombres y ningún valor
  (`tests/deploy.bats:22-25`); `deploy/README.md` trae el orden de instalación. `bats tests/deploy.bats`
  → 8 `ok` (evidencia del carril anterior en
  `~/.local/state/minimax-arquitecto/hefesto-eventos-pretix-supabase-integ-d51c99105248/integ-eventos-pretix-supabase/verificacion.espejo`).
- Punto 2 (contrato probado de verdad): **a medias**. `tests/e2e/respaldo_real.sh` hace el ciclo
  completo con Docker (base efímera, rol `pretix_app` del SQL real del kit, `backup.py`,
  `check_backup.py`, borrado, `restore.py`). El carril dejó **sin commitear** el ajuste de sus líneas
  de salida al formato común y el envoltorio `tests/ensayo-restauracion.sh`. Pero **la verificación
  del ensayo quedó cortada**: el espejo del carril anterior termina tras `check_backup` («Manifiesto,
  checksums y ausencia de secretos en claro verificados») y sin bloque `### VERIFICAR fin`, sin
  `restored_rows` y sin `restored_files`: no hay prueba de una restauración completada ni de que el
  servicio quede sano.
- Punto 3 (secrets): `.gitleaks.toml` con allowlist **de valor** (`GENERAR*`, `REEMPLAZAR*`,
  `db.REEMPLAZAR.supabase.co`), nunca de ruta: correcto. Falta correr el escáner en este carril y
  dejar la evidencia.
- Punto 4 (catálogo): `catalogo.yaml` existe con software, licencia, receta, variables, despliegue y
  respaldo. Bajo `respaldo` **no cita la ruta del ensayo ni su resultado real**, y `ultima_prueba`
  dice `2026-12-06` con los nombres antiguos de salida (`filas_antes`, `tablas_tras_borrado`).
- Punto 5 (despliegue): `catalogo.yaml` dice `verificado_el: 2026-12-06`; el kit **no tiene** ningún
  script para consultar la API de Coolify (el hermano `hefesto-comunidad-discourse` sí lo tiene,
  `scripts/estado-coolify.sh`): hoy no hay forma reproducible de volver a verificar el estado.
- CI: `09d77a8` ya pasa shellcheck y `bash -n` sobre `tests/*.sh`; `bats tests/` corre `deploy.bats`.
  La CI **no** corre el ensayo (arranca Docker y tarda; queda para el `carga-segura` local).

## Patrones de diseño (Refactoring Guru)

No. El trabajo es un guion de verificación (bash), dos ficheros de contrato (bats) y una entrada YAML:
no hay jerarquías, ni variantes de comportamiento en código propio, ni un objeto cuya estructura
resuelva un patrón. Meter un patrón (Command, Strategy, Adapter) sobre un guion lineal de un solo
sentido sería sobreingeniería. La regla de conveniencia que aplica es la de «el arreglo más simple
que resuelve el problema», no la de un patrón.

## Docker permitido

Alcance EXACTO, y nada más:

- `tests/ensayo-restauracion.sh` → `tests/e2e/respaldo_real.sh` (Tarea 1), y solo así:
  `/home/cesar/bin/carga-segura ensayo-hefesto-eventos-pretix-supabase -- bash tests/ensayo-restauracion.sh`.
- `docker compose ... config` para los renders de `tests/deploy.bats` (Tarea 3) y de la CI.
- Todo lo que el ensayo levanta es **efímero y propio**: proyecto Compose `e2e-eventos-$$`, contenedor
  `e2e-eventos-$$-db`, sus redes `e2e-eventos-$$_default` / `_backend` y sus volúmenes
  `e2e-eventos-$$_files` / `e2e-eventos-$$_redis_data`. Todo se borra en el `trap` de
  `tests/e2e/respaldo_real.sh`.
- Prohibido tocar recursos ajenos: nada de `docker ps -a` + `rm`/`stop` sobre contenedores que no
  sean del proyecto del ensayo, nada de `docker system prune`, nada de `docker volume prune`, nada de
  `docker network prune`. En este host hay contenedores de otros carriles: no se tocan.
- `.env` sintético y clave age desechable generados al vuelo dentro de `$BASE`; nunca se lee, se
  imprime ni se copia un `.env` real; `umask 077` en todo el guion.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify`, `core.hooksPath`, force-push, ni subir el cupo
  de `carga-segura`. El cupo lo decide `carga-segura`.

## Tarea 1: el ensayo real de respaldo y restauración, terminado (punto 2)

Archivos: `tests/ensayo-ruta.bats` (nuevo), `tests/ensayo-restauracion.sh` (nuevo, el que dejó el
carril anterior sin commitear), `tests/e2e/respaldo_real.sh` (el ajuste que dejó el carril anterior
sin commitear).

Paso 1.1 — test primero (rojo). Crea `tests/ensayo-ruta.bats` con este contenido:

```bash
#!/usr/bin/env bats
# Contrato de la ruta comun del ensayo de restauracion.
#
# La prueba real (tests/e2e/respaldo_real.sh) necesita Docker y tarda; aqui se
# comprueba su FORMA, no su resultado. El resultado lo da el ensayo real.
setup() {
  RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
}

@test "la ruta comun del ensayo existe, es ejecutable y delega en la prueba real" {
  [ -x "$RAIZ/tests/ensayo-restauracion.sh" ]
  grep -q 'e2e/respaldo_real.sh' "$RAIZ/tests/ensayo-restauracion.sh"
}

@test "la prueba real imprime las cuatro marcas comunes del ensayo" {
  for marca in seeded_rows tables_after_drop restored_rows restored_files; do
    grep -q "$marca=" "$RAIZ/tests/e2e/respaldo_real.sh" || { echo "falta la marca $marka="; return 1; }
  done
}

@test "la prueba real usa los scripts del contrato del kit, no las herramientas de dump" {
  for s in scripts/backup.py scripts/check_backup.py scripts/restore.py; do
    grep -q "$s" "$RAIZ/tests/e2e/respaldo_real.sh" || { echo "falta $s"; return 1; }
  done
  grep -q -- '--confirmar CONFIRMAR_RESTAURACION' "$RAIZ/tests/e2e/respaldo_real.sh"
  ! grep -qE '(^|[[:space:]])(pg_dump|pg_restore|mysqldump)([[:space:]]|$)' "$RAIZ/tests/e2e/respaldo_real.sh"
}

@test "la prueba real declara sus limites y borra lo que levanta" {
  grep -q 'DB_SSLMODE=disable' "$RAIZ/tests/e2e/respaldo_real.sh"
  grep -q 'trap limpiar EXIT' "$RAIZ/tests/e2e/respaldo_real.sh"
}
```

Rojo:
`bash $S/verificar.sh pretix-kit 1 --rojo 'bats tests/ensayo-ruta.bats'` → sale 0 (el test falla).

Paso 1.2 — implementación. Toma el trabajo que el carril anterior dejó sin commitear, sin descartarlo:
- `tests/ensayo-restauracion.sh`: el envoltorio de una línea que hace `exec` de `tests/e2e/respaldo_real.sh`.
- `tests/e2e/respaldo_real.sh`: el bloque de límites en la cabecera (no usa TLS porque `DB_SSLMODE=disable`
  y los scripts del kit no lo exigen; `redis_data` se respalda y restaura pero no se compara archivo a
  archivo porque Redis lo reescribe al detenerse) y las cuatro marcas de salida
  `seeded_rows=`, `tables_after_drop=`, `restored_rows=`, `restored_files=N (files)`.

Paso 1.3 — verde:
`bash $S/verificar.sh pretix-kit 1 'bats tests/ensayo-ruta.bats'` → sale 0, 4 `ok`.

Paso 1.4 — **el ensayo real**:
`bash $S/verificar.sh pretix-kit 1 '/home/cesar/bin/carga-segura ensayo-hefesto-eventos-pretix-supabase -- bash tests/ensayo-restauracion.sh'`
→ sale 0 y la salida contiene, en este orden, `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`,
`restored_files=1 (files)` y `OK: respaldo y restauracion reales verificados`. Si el ensayo falla, se
reporta la salida literal y NO se maquilla: el punto 2 quedaría a medias y se dice.

Criterios de aceptación:
- `bats tests/ensayo-ruta.bats` → 4 `ok`.
- El ensayo real termina con `restored_rows=1` y `restored_files=1 (files)`.
- No queda ningún contenedor, volumen ni red `e2e-eventos-*` tras el ensayo.

Commit (rutas explícitas, sin atribución a IA):
`git commit --only -- tests/ensayo-ruta.bats tests/ensayo-restauracion.sh tests/e2e/respaldo_real.sh`

## Tarea 2: el estado real del despliegue en Coolify (punto 5)

Archivos: `scripts/estado-coolify.sh` (nuevo), `tests/coolify-estado.bats` (nuevo), `catalogo.yaml`
(despliegue), `deploy/README.md` (cómo reproducir la consulta).

Paso 2.1 — test primero (rojo). Crea `tests/coolify-estado.bats` con un stub de `curl` que registra su
`argv` en un fichero:

```bash
#!/usr/bin/env bats
# Estado del kit en Coolify: consulta de SOLO LECTURA con el bearer bien guardado.
#
# Tres reglas que el script no negocia: el token nunca va en los argumentos del
# proceso, un http:// solo vale para loopback y no se siguen redirecciones.
setup() {
  RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"
  TMP="$BATS_TEST_TMPDIR"
  mkdir -p "$TMP/bin"
  cat > "$TMP/bin/curl" <<'STUB'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$CURL_ARGS_LOG"
cuerpo=""
codigo="${CURL_STUB_CODE:-200}"
while [ $# -gt 0 ]; do
  case "$1" in
    -o) cuerpo="$2"; shift 2 ;;
    -w) codigo="${2//%\{http_code\}/$codigo}"; shift 2 ;;
    *) shift ;;
  esac
done
[ -n "$cuerpo" ] && printf '%s' "${CURL_STUB_BODY:-[]}" > "$cuerpo"
printf '%s' "$codigo"
STUB
  chmod +x "$TMP/bin/curl"
  export CURL_ARGS_LOG="$TMP/curl-args.log"
  : > "$CURL_ARGS_LOG"
  export PATH="$TMP/bin:$PATH"
}

@test "un http:// a un host que no es loopback se rechaza sin llamar a la API" {
  run env COOLIFY_URL='http://10.77.0.1:8000' COOLIFY_TOKEN='secreto-de-prueba' \
      bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 6 ]
  [ ! -s "$CURL_ARGS_LOG" ]
}

@test "el token nunca viaja en los argumentos del proceso" {
  export CURL_STUB_BODY='[{"name":"hefesto-eventos-pretix-supabase","uuid":"u","status":"running","fqdn":"https://eventos.example.invalid"}]'
  run env COOLIFY_URL='http://127.0.0.1:8000' COOLIFY_TOKEN='secreto-de-prueba' \
      bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 0 ]
  ! grep -q 'secreto-de-prueba' "$CURL_ARGS_LOG"
  grep -q -- '--config' "$CURL_ARGS_LOG"
}

@test "el kit registrado sale con su estado y su url" {
  export CURL_STUB_BODY='[{"name":"hefesto-eventos-pretix-supabase","uuid":"u","status":"running","fqdn":"https://eventos.example.invalid"}]'
  run env COOLIFY_URL='http://127.0.0.1:8000' COOLIFY_TOKEN='secreto-de-prueba' \
      bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 0 ]
  [[ "$output" == *"hefesto-eventos-pretix-supabase"* ]]
}

@test "una redireccion es un fallo, no un reintento en otro sitio" {
  export CURL_STUB_CODE=302
  run env COOLIFY_URL='http://127.0.0.1:8000' COOLIFY_TOKEN='secreto-de-prueba' \
      bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 4 ]
}
```

Rojo: `bash $S/verificar.sh pretix-kit 2 --rojo 'bats tests/coolify-estado.bats'` → sale 0 (el test
falla: el script no existe).

Paso 2.2 — implementación. `scripts/estado-coolify.sh`, con estas reglas, copiadas del script ya
probado en `hefesto-comunidad-discourse/scripts/estado-coolify.sh` y adaptadas a este kit:
- `COOLIFY_URL` (por defecto `https://10.77.0.1:8000`), `COOLIFY_TOKEN` o `COOLIFY_TOKEN_FILE`
  (por defecto `~/.config/coolify/token`, que en este host está en 0600), `COOLIFY_KIT` (por defecto
  `hefesto-eventos-pretix-supabase`), `COOLIFY_SSH_HOST` (modo SSH: la consulta se hace en el
  servidor y el bearer no sale de él).
- La URL se **parsea** con `urllib.parse`: sin usuario ni contraseña, sin caracteres de control, y
  `http://` solo para `127.0.0.1`, `::1` o `localhost` exactos en modo directo. Un `http://` a
  `10.77.0.1:8000` (el panel real de este entorno) se **rechaza** en modo directo con salida 6.
- El token **nunca va en `argv`**: a `curl` por un `--config` de 0600 que se borra al terminar; en
  modo SSH, por `stdin` a un script remoto fijo, con la URL como dato aparte.
- No se siguen redirecciones (un 3xx es un fallo, salida 4).
- Códigos de salida: 0 la API respondió · 2 falta token · 3 el kit no está dado de alta · 4 falló la
  API · 6 URL insegura o esquema no soportado.
- No imprime el token ni ningún valor de entorno; solo el estado del kit.

Paso 2.3 — verde:
`bash $S/verificar.sh pretix-kit 2 'bats tests/coolify-estado.bats'` → sale 0, 4 `ok`.

Paso 2.4 — **la consulta real, de solo lectura**:
`bash $S/verificar.sh pretix-kit 2 'COOLIFY_SSH_HOST=contabo COOLIFY_URL=http://10.77.0.1:8000 bash scripts/estado-coolify.sh'`
→ la salida registra el número de aplicaciones del panel de Hefesto y si este kit está dado de alta.
El token sale del fichero 0600 de `~/.config/coolify/token` (o de `COOLIFY_TOKEN`); **no** se imprime,
no va en `argv` y no se versiona.

Paso 2.5 — `catalogo.yaml`: bajo `despliegue`, actualizar `verificado_el` a la fecha real de la
consulta y reescribir `evidencia` con la salida real del paso 2.4 (el número de aplicaciones y si el
kit está dado de alta). Si el kit **no** está dado de alta, `estado: no-desplegado` y `url: null` se
quedan como están, y `evidencia` dice por qué (el alta es un paso manual). `deploy/README.md` gana la
sección «Estado real del despliegue» con el comando reproducible y sus dos modos (directo y SSH).

Criterios de aceptación:
- `bats tests/coolify-estado.bats` → 4 `ok`.
- La consulta real responde y su salida queda en `verificacion.txt`.
- `catalogo.yaml` dice la fecha y la evidencia reales; nada inventado.

Commit: `git commit --only -- scripts/estado-coolify.sh tests/coolify-estado.bats catalogo.yaml deploy/README.md`

## Tarea 3: catálogo y evidencia de validación (punto 4)

Archivos: `catalogo.yaml`, `tests/deploy.bats`, `deploy/README.md`, `VALIDACION.txt` (nuevo).

Paso 3.1 — test primero (rojo). Añade a `tests/deploy.bats` (al final):

```bash
@test "el catalogo cita el ensayo real y su resultado" {
  grep -qE '^[[:space:]]*ensayo:[[:space:]]*tests/ensayo-restauracion\.sh$' "$RAIZ/catalogo.yaml"
  grep -qE '^[[:space:]]*ensayo_resultado:[[:space:]]*' "$RAIZ/catalogo.yaml"
  grep -q 'restored_rows=1' "$RAIZ/catalogo.yaml"
}

@test "VALIDACION.txt dice la fecha, el comando y el resultado del ensayo" {
  [ -f "$RAIZ/VALIDACION.txt" ]
  grep -qE '2026-12-08' "$RAIZ/VALIDACION.txt"
  grep -q 'restored_rows=1' "$RAIZ/VALIDACION.txt"
  grep -q 'ensayo-restauracion.sh' "$RAIZ/VALIDACION.txt"
}
```

Rojo: `bash $S/verificar.sh pretix-kit 3 --rojo 'bats tests/deploy.bats'` → sale 0 (los dos tests
nuevos fallan).

Paso 3.2 — implementación:
- `catalogo.yaml`, bajo `respaldo`: añadir `ensayo: tests/ensayo-restauracion.sh` y
  `ensayo_resultado:` con las líneas **reales** del ensayo del paso 1.4; actualizar `ultima_prueba` a
  `2026-12-08` con el mismo resultado. No tocar `despliegue` (ya está en la Tarea 2) ni duplicar
  `licencia` ni `receta`.
- `VALIDACION.txt`: un fichero de texto (como el de `hefesto-actas-hedgedoc-supabase`) con la fecha,
  el comando exacto del ensayo, sus cuatro líneas de resultado y qué **no** se pudo probar (que el
  ensayo usa una PostgreSQL efímera sin TLS y que no sube la imagen real de pretix: lo que se prueba
  es el contrato de respaldo, no el producto).
- `deploy/README.md`: en «Respaldo y restauración», que la ruta que se cita sea
  `bash tests/ensayo-restauracion.sh` y que el resultado real esté en `VALIDACION.txt`.

Paso 3.3 — verde:
`bash $S/verificar.sh pretix-kit 3 'bats tests/deploy.bats'` → sale 0, 10 `ok`.

Criterios de aceptación:
- `bats tests/deploy.bats` → 10 `ok`.
- `catalogo.yaml` cita el ensayo y su resultado real; `VALIDACION.txt` dice fecha, comando y resultado.

Commit: `git commit --only -- catalogo.yaml tests/deploy.bats deploy/README.md VALIDACION.txt`

## Tarea 4: CI, secretos y verificación final

Archivos: `.github/workflows/ci.yml` solo si falta algo (no tocar el job `trivy`).

Paso 4.1 — CI. `09d77a8` ya hace shellcheck y `bash -n` sobre `tests/*.sh`, y `bats tests/` corre
`deploy.bats` y los tests nuevos. **No hay nada que cambiar**: este paso es una comprobación, no una
edición. Si al mirar el fichero aparece que falta algo, el cambio mínimo es añadirlo; si no, no se
toca el fichero.

Paso 4.2 — verificación final (cada comando en su propio bloque, salida 0):
- `bash $S/verificar.sh pretix-kit final 'bats tests/'` → 0, sin `not ok`.
- `bash $S/verificar.sh pretix-kit final 'python3 -m py_compile scripts/*.py'` → 0.
- `bash $S/verificar.sh pretix-kit final 'shellcheck -S warning -x scripts/estado-coolify.sh tests/ensayo-restauracion.sh tests/e2e/respaldo_real.sh && bash -n scripts/estado-coolify.sh tests/ensayo-restauracion.sh tests/e2e/respaldo_real.sh'` → 0.
- `bash $S/verificar.sh pretix-kit final 'gitleaks detect --source . --no-banner --redact'` → 0.
- `bash $S/verificar.sh pretix-kit final 'red-team-fuzzer .'` → 0.
- `bash $S/verificar.sh pretix-kit final 'universal-pattern-detector --with-semgrep .'` → 0.

Salida 1 de un escáner = hallazgo alto: se corrige en la tarea que lo originó y se vuelve a correr. No
se silencia ni se excluye ningún fichero para pasar.

Criterios de aceptación: las seis verificaciones finales en verde y nada sin commitear.

## Fuera de alcance

- No desplegar en Coolify: la consulta es de **solo lectura** (`GET /api/v1/applications`). No crear
  aplicaciones, no arrancar nada, no tocar el panel.
- No push, no PR, no merge, no `gh`. La rama se queda local.
- No tocar `.github/workflows/ci.yml` salvo que el paso 4.1 demuestre que falta algo.
- No reescribir `scripts/backup.py`, `scripts/restore.py`, `scripts/check_backup.py` ni
  `scripts/respaldo_contrato.py`: el contrato ya está y su prueba es lo que falta.
- No tocar `deploy/compose.yaml` (es copia byte a byte de `compose.yaml` y `tests/deploy.bats:60` lo
  comprueba), ni el software de terceros, ni las versiones o digests de las imágenes.
- No leer, crear ni imprimir `.env` reales; no leer `~/.config/coolify/token` más que a través del
  script, que lo lee en 0600 y no lo imprime.
- No editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- No tocar `~/.claude/skills/**`, ni `.githooks/`, ni `core.hooksPath`.
- Commits en español, con el porqué, `git commit --only -- <rutas>`, sin atribución a IA.

PLAN_LISTO
