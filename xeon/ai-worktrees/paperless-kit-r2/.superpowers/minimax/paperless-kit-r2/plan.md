# Plan paperless-kit-r2 — integrar y cerrar el kit `hefesto-archivo-paperless-supabase` sobre develop

Entidad: **Hefesto** (`Hefesto-spa/hefesto-archivo-paperless-supabase`). Worktree NUEVO
`/home/cesar/ai-worktrees/paperless-kit-r2`, rama `feature/integracion-kit-r2`, creada el 2026-12-10 desde
`origin/develop` = `0625372`. La base sellada es ese commit: `revisar` ve el diff completo del kit (nunca revisado).
Constructor: subagente `implementador-tdd` (Claude Sonnet). Crítica: Opus. Revisor: Claude (`ARQUITECTO_CADENA=claude`).
Excepción a la cadena global `copilot,codex,…`: el brief del carril c14 de César del 2026-12-10 fija crítica y revisión
solo con Claude (`ARQ_CRITICOS=opus`, `ARQUITECTO_CADENA=claude`) para este lote.

## Datos de cliente: no

Solo datos sintéticos (una etiqueta, un tipo de documento y un archivo de prueba en el ensayo).

## Diagnóstico (medido el 2026-12-10)

- Rama vieja `feature/integracion-kit-8dic` (worktree `/home/cesar/ai-worktrees/hefesto-archivo-paperless-supabase-kit`),
  plan `paperless-kit` sellado con `ARQ_CRITICA_PLAN=0` (sin crítica) y **sin ninguna revisión**. Dos commits sobre
  `0625372` (0 detrás de develop; `git merge-tree` sin conflictos):
  - `3d53879` (Tareas 1 y 2 del plan viejo): línea base de la imagen (`scripts/linea_base.py`, `scripts/linea_base.json`,
    `scripts/generar_linea_base.sh`), `scripts/pg_seguro.py`, `scripts/restore.py`, `scripts/restore_db.py`,
    `scripts/restore_files.py`, `scripts/backup.py`, `scripts/respaldo_contrato.py`, `tests/ayudante.bash`,
    `tests/backup_restore.bats`, `tests/pg_seguro.bats`, `tests/stubs/docker` (13 archivos).
  - `3bb3ffc` (Tareas 3 a 6): `deploy/` como receta única (`deploy/compose.yaml`, `deploy/compose.bootstrap.yaml`,
    `deploy/certs/README.md`, `deploy/ops/preflight.sh`, `deploy/ops/preflight.sql`, `deploy/.env.example`,
    `deploy/README.md`), borra `compose.yaml` y `.env.example` de la raíz, `catalogo.yaml`, `docs/COOLIFY.md`,
    `docs/LICENCIA-Paperless.md`, `scripts/estado-coolify.sh`, `scripts/ensayo_restauracion.sh`, `tests/catalogo.bats`,
    `.github/workflows/ci.yml` y otros (25 archivos).
- Trabajo a medias del constructor anterior, **sin commit**: el borrado de los originales que `3bb3ffc` copió a
  `deploy/` (`certs/README.md`, `compose.bootstrap.yaml`, `ops/preflight.sh`, `ops/preflight.sql` siguen en la raíz:
  existen hoy en `0625372`) y `tests/estado_coolify.bats` sin rastrear. Ese test tiene dos casos que no prueban lo que
  dicen: `:29` («no sends el token…») borra el token y luego solo mira que la salida no contenga un texto que ya no
  existe, y `:45` se llama «…cuando la API responde 200» pero prueba una conexión fallida. La Tarea 3 los reemplaza.
- Con esos cambios a medias aplicados, la suite pasa entera en la rama vieja: `bats tests/` → `1..39`, 0 `not ok`;
  `docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet` → 0;
  `bash scripts/coolify-check.sh` → `coolify-check: OK`.
- Verificación del plan viejo: solo hubo bloques de las tareas 1 y 3 (`verificacion.txt:1-90`). Las tareas 2, 4, 5, 6
  y 7 nunca se verificaron, y el ensayo real (`scripts/ensayo_restauracion.sh`) nunca se registró.
- Crítica Opus ronda 3 (5 objeciones) incorporada SIN re-sellar (tope de 3 rondas del brief): falso positivo del
  rechazo «datos ajenos», volumen de Postgres con nombre, regex de host estricta, atribución medida, corte de sesión.
- Ensayo del arquitecto (copias en el scratchpad, sin Docker, tras la crítica de ronda 2): con los cambios literales
  de las Tareas 4 y 5, `comprobar_ensayo.sh` pasa de rojo (1) a verde (0); `tests/estado_coolify.bats` da 5/5 tras la
  Tarea 3; con los casos nuevos de la Tarea 5 (7 tras la crítica de ronda 4) agregados, los 5 previos en verde y los
  nuevos en rojo; 12/12 después; `shellcheck -S
  warning -x` limpio en los tres scripts.
- Crítica Opus ronda 1 (medido después, en `3bb3ffc`): el ensayo nunca corrió y falla siempre.
  - `scripts/ensayo_restauracion.sh:177-178` define `esperar_sano proyecto limite kit`, pero `:217`, `:251` y `:286` lo
    llaman `esperar_sano "$KIT_X" 120 "$PROY_X"` (orden invertido).
  - `:289` junta las IP de las dos redes de `app` sin separador, y `:291` espera 200 en `/`, que redirige (302) al login.
  - `limpiar()` (`:169-174`) baja los proyectos antes de borrar los Postgres sueltos, que siguen conectados a
    `${proyecto}_default`: la red no se borra y `|| true` lo tapa.
  La Tarea 4 lo corrige; el ensayo pasa a la Tarea 6.
- `scripts/estado-coolify.sh:48` salta la regla de loopback cuando hay `COOLIFY_SSH_HOST`, y `:92-93` interpola
  `COOLIFY_URL` sin validar dentro del comando remoto de `ssh` (inyección de shell en el host del panel). La Tarea 5
  valida la URL con una regex estricta y aplica loopback también en la rama SSH.
- Tarea 5 vieja, test 22 («con la URL real la consulta responde»): exige el token y el panel de Coolify de producción.
  **Queda fuera de alcance** (no se toca Coolify de producción); el estado de despliegue del catálogo sigue siendo el
  que `3bb3ffc` dejó documentado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es integrar y cerrar scripts de despliegue y respaldo ya escritos;
  el cambio de fondo (validar el destino contra la línea base de la imagen) es un criterio de validación, no un patrón.

## Docker permitido

Solo en la Tarea 6 (el ensayo) y con este alcance EXACTO:
- Imágenes fijadas por digest, las del compose del kit:
  `postgres:17-alpine@sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24`,
  `valkey/valkey:9-alpine@sha256:48332870af354a799964c0012ae1194a0bf2bf894eb508f945810596dc2d8d11`,
  `paperlessngx/paperless-ngx:3.3.1@sha256:cb91bfb468e63025a9d10c01b54c33665113668eee61b490db96de19b860b9c4`.
- Solo lo que hace `scripts/ensayo_restauracion.sh`: redes efímeras con subred explícita entre `10.253.60.0/24` y
  `10.253.120.0/24` (el script elige desde `.61`, `.71`, `.101` y `.111`, `scripts/ensayo_restauracion.sh:73-84` en `3bb3ffc`),
  volúmenes y contenedores propios del ensayo, que el script borra al terminar; `docker inspect`/`ps` solo sobre esos.
- Tareas 2 y final: `docker compose … config` (directo y dentro de `scripts/coolify-check.sh:38`): solo renderiza
  el YAML, no crea nada.
- Tarea 6: lectura de nombres y subredes de todos los recursos del host (`docker network ls/inspect` en
  `redes_en_uso`, `ps -a`, `volume ls`, `network ls` en `scripts/ensayo_sin_restos.sh`), sin modificarlos.
- Nunca: publicar puertos en el host, `privileged`, montar `docker.sock`, tocar contenedores, redes o volúmenes
  ajenos, Coolify, un Supabase real ni datos reales. Directorio de trabajo fuera del repo y fuera de `/tmp` (el script
  lo exige, `:57-60`).

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`; `<wt>=/home/cesar/ai-worktrees/paperless-kit-r2`.
  Cada verificación: `env -C <wt> bash "$S/verificar.sh" paperless-kit-r2 <N|final> [--rojo] '<cmd>'`.
- TDD: en cada tarea, primero el `--rojo`, después el cambio, después los verdes. La compuerta agrupa por par
  (tarea, comando) e ignora los `--rojo`: nunca registrar sin `--rojo` un comando que se sepa rojo.
- Commits en español, sin atribución a IA. Los cherry-pick con `git -C <wt> cherry-pick -x <sha>`; los demás con
  `git -C <wt> -c core.fsmonitor=false commit --only -m "<mensaje literal>" -- <rutas>` (archivos nuevos: antes
  `git -C <wt> add -- <rutas>`; borrados: `git -C <wt> rm -- <rutas>`).
- Prohibidos: `--no-verify`, `*_OMITIR`, `SKIP_PREPUSH*`, `CARGA_MAX*`, `git stash`, `git reset --hard`, push, `gh`,
  leer `.env`/`deploy/.env`, `~/.config`, tokens ajenos. Docker solo con el alcance de `## Docker permitido`.
- `verificacion.txt` lo escribe solo `verificar.sh`; si su último bloque es `inicio` sin `fin`, `bloqueo.md` y PARAR.
- Si un test de aceptación resulta contradictorio, o un cherry-pick da conflicto, **parar y reportarlo** en
  `.superpowers/minimax/paperless-kit-r2/bloqueo.md` (con `git -C <wt> cherry-pick --abort` antes); no se cambia un
  test para que pase.

## Tarea 1 — Línea base de la imagen y restauración (cherry-pick de `3d53879`)

**Pasos**
0. Medido el 2026-12-10: los mensajes de `3d53879` y `3bb3ffc` no contienen menciones de atribución a IA
   (el grep de la Tarea final sobre ellos sale 1), así que el cherry-pick conserva el mensaje tal cual.
1. Rojo: `git -C <wt> checkout 3d53879 -- tests/backup_restore.bats tests/ayudante.bash tests/stubs/docker` (los tres
   existen en develop) y correr el `--rojo` de abajo: falla porque `scripts/linea_base.py` y la validación contra la
   línea base no existen en develop.
2. Devolver los tests: `git -C <wt> checkout HEAD -- tests/backup_restore.bats tests/ayudante.bash tests/stubs/docker`;
   `git -C <wt> status --short` vacío.
3. `git -C <wt> cherry-pick -x 3d53879`.
4. Verdes (el primero es la misma cadena del rojo).

**Tests de aceptación** (los de `tests/backup_restore.bats` de `3d53879`, casos 1-13 del plan viejo):
`restore_db` acepta destino con línea base y destino vacío; aborta con 5 ante una tabla o secuencia que no es de
fábrica y si la línea base no corresponde a la imagen; `restore_files` acepta `data/log` y `broker/dump.rdb`, aborta
con 5 ante archivos ajenos en `media` o `broker`; `restore.py` en `--dry-run` no escribe nada, sin `--confirmar`
devuelve 3, con `--confirmar` deja informe y auditoría, aborta con 5 si el `.env` del destino no es el esperado y
propaga el código de la parte que falló. Más `tests/pg_seguro.bats` (TLS verificado fuera de loopback).
ROJO hoy: `bats tests/backup_restore.bats` con los tests de `3d53879` sobre develop.

**Verificación**
```bash
bash "$S/verificar.sh" paperless-kit-r2 1 --rojo 'bats tests/backup_restore.bats'
bash "$S/verificar.sh" paperless-kit-r2 1 'bats tests/backup_restore.bats'
bash "$S/verificar.sh" paperless-kit-r2 1 'bats tests/pg_seguro.bats'
bash "$S/verificar.sh" paperless-kit-r2 1 'python3 -m py_compile scripts/linea_base.py scripts/pg_seguro.py scripts/restore.py scripts/restore_db.py scripts/restore_files.py scripts/backup.py scripts/respaldo_contrato.py'
```

**Commit**: el del cherry-pick.

## Tarea 2 — `deploy/` como receta única, catálogo y estado de Coolify (cherry-pick de `3bb3ffc`)

**Pasos**
0. Prerrequisitos locales (sin `verificar.sh`): `command -v jq && python3 -c 'import yaml'` (`scripts/coolify-check.sh:42`
   usa `jq`; `tests/catalogo.bats` usa PyYAML). Si falla: `bloqueo.md` y PARAR.
1. Rojo: el `--rojo` de abajo (hoy `deploy/compose.yaml` es un `include:` del compose de la raíz y `compose.yaml`
   existe en la raíz; `tests/catalogo.bats` no existe).
2. `git -C <wt> cherry-pick -x 3bb3ffc`.
3. Verdes (el primero es la misma cadena del rojo).

**Tests de aceptación**: el compose de `deploy/` es autónomo (sin `include:`) y no queda `compose.yaml` en la raíz;
`docker compose … config --quiet` no falla; `coolify-check.sh` dice OK; `tests/catalogo.bats` (claves que consume el
portal, ficheros declarados existentes, licencia GPL-3.0 con su texto, no promete un despliegue que no existe,
contrato de respaldo completo) en verde; `deploy/.env.example` sin secretos (gitleaks).

**Verificación**
```bash
bash "$S/verificar.sh" paperless-kit-r2 2 --rojo 'bash -c "test -f deploy/compose.yaml && ! grep -q ^include: deploy/compose.yaml && test ! -e compose.yaml && bats tests/catalogo.bats"'
bash "$S/verificar.sh" paperless-kit-r2 2 'bash -c "test -f deploy/compose.yaml && ! grep -q ^include: deploy/compose.yaml && test ! -e compose.yaml && bats tests/catalogo.bats"'
bash "$S/verificar.sh" paperless-kit-r2 2 'docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet'
bash "$S/verificar.sh" paperless-kit-r2 2 'bash scripts/coolify-check.sh'
bash "$S/verificar.sh" paperless-kit-r2 2 'gitleaks detect --no-git --source deploy --no-banner --redact'
```
(`docker compose config` solo renderiza el YAML: no levanta nada; está permitido aquí porque no crea contenedores.)

**Commit**: el del cherry-pick.

## Tarea 3 — Terminar el traslado a `deploy/` y el test de `estado-coolify.sh`

**Pasos**
1. Prerrequisito: `command -v jq` (el caso 5 necesita `jq`: sin él el script sale antes con «falta jq»). Si falta,
   `bloqueo.md` y PARAR.
2. Rojo: el `--rojo` de abajo (hoy los originales siguen en la raíz y `tests/estado_coolify.bats` no existe).
3. Comprobar que cada original es idéntico a su copia en `deploy/` (las copias llegan con la Tarea 2):
   `cmp certs/README.md deploy/certs/README.md && cmp compose.bootstrap.yaml deploy/compose.bootstrap.yaml && cmp ops/preflight.sh deploy/ops/preflight.sh && cmp ops/preflight.sql deploy/ops/preflight.sql`.
   Si falla, `bloqueo.md` y PARAR.
4. Solo después: `git -C <wt> rm -- certs/README.md compose.bootstrap.yaml ops/preflight.sh ops/preflight.sql`.
5. Crear `tests/estado_coolify.bats` con este contenido literal. El `ssh` falso del `setup()` va en un directorio
   propio del test y se antepone al `PATH` DESPUÉS de `preparar_kit` (que antepone `tests/stubs`): nunca se ejecuta un
   `ssh` real ni sale el token; el falso solo deja constancia de que lo llamaron y sale con 255.

```bash
#!/usr/bin/env bats
load 'ayudante'

setup() {
  preparar_kit
  printf 'token-ficticio-que-no-debe-salir\n' > "$BATS_TEST_TMPDIR/token"
  chmod 600 "$BATS_TEST_TMPDIR/token"
  mkdir -p "$BATS_TEST_TMPDIR/bin"
  cat > "$BATS_TEST_TMPDIR/bin/ssh" <<'FALSO'
#!/usr/bin/env bash
# ssh falso: nunca conecta. Deja constancia de la llamada y de sus argumentos.
cat > /dev/null
printf '%s\n' "$@" > "$BATS_TEST_TMPDIR/ssh-llamado"
exit 255
FALSO
  chmod 755 "$BATS_TEST_TMPDIR/bin/ssh"
  export BATS_TEST_TMPDIR
  PATH="$BATS_TEST_TMPDIR/bin:$PATH"
}

teardown() {
  rm -rf "$BATS_TEST_TMPDIR/kit"
}

@test "el script rechaza una URL http que no sea loopback" {
  COOLIFY_URL="http://10.77.0.1:8000" COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/token" \
    run bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 2 ]
  [[ "$output" == *"loopback"* ]]
}

@test "el script rechaza un esquema que no sea http ni https" {
  COOLIFY_URL="ftp://127.0.0.1:8000" COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/token" \
    run bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 2 ]
}

@test "el script rechaza la URL antes de leer el token" {
  # Si leyera el token antes de validar la URL, un token ilegible daria 1 (no puede leerlo), no 2.
  chmod 000 "$BATS_TEST_TMPDIR/token"
  COOLIFY_URL="http://10.77.0.1:8000" COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/token" \
    run bash "$RAIZ/scripts/estado-coolify.sh"
  chmod 600 "$BATS_TEST_TMPDIR/token"
  [ "$status" -eq 2 ]
  [[ "$output" != *"token-ficticio"* ]]
}

@test "el script avisa cuando no puede leer el token" {
  COOLIFY_URL="https://127.0.0.1:8000" COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/no-existe" \
    run bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 1 ]
}

@test "el script no imprime el token cuando falla la conexion" {
  COOLIFY_URL="https://127.0.0.1:9" COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/token" \
    run bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -ne 0 ]
  [[ "$output" == *"no respondio 200"* ]]
  [[ "$output" != *"token-ficticio"* ]]
}
```

   (Si el constructor corre como root, `chmod 000` no impide leer: en ese caso `bloqueo.md` y PARAR.)
6. `.github/workflows/ci.yml`: en el paso «Instalar bats, shellcheck, age y gitleaks», la línea
   `sudo apt-get install -y bats shellcheck age` pasa a `sudo apt-get install -y bats shellcheck age jq`.
7. Commit: `Termina el traslado de la receta a deploy/ y prueba que estado-coolify rechaza la URL antes de leer el token`
   con rutas `certs/README.md compose.bootstrap.yaml ops/preflight.sh ops/preflight.sql tests/estado_coolify.bats .github/workflows/ci.yml`
   (antes `git -C <wt> add -- tests/estado_coolify.bats`).

**Tests de aceptación**: los 5 casos de arriba en verde; no queda `compose*.yaml`, `certs/` ni `ops/` en la raíz;
`deploy/certs/ca.crt` y `deploy/.env` quedan ignorados por git (`3bb3ffc` ya cambia `.gitignore:6` a
`deploy/certs/ca.crt`; si no lo estuvieran, `bloqueo.md`); la CI instala `jq`.
ROJO hoy: la cadena de abajo (los originales existen y el test no).

**Verificación**
```bash
bash "$S/verificar.sh" paperless-kit-r2 3 --rojo 'bash -c "test ! -e compose.bootstrap.yaml && test ! -e ops/preflight.sh && test ! -e ops/preflight.sql && test ! -e certs/README.md && bats tests/estado_coolify.bats"'
bash "$S/verificar.sh" paperless-kit-r2 3 'bash -c "test ! -e compose.bootstrap.yaml && test ! -e ops/preflight.sh && test ! -e ops/preflight.sql && test ! -e certs/README.md && bats tests/estado_coolify.bats"'
bash "$S/verificar.sh" paperless-kit-r2 3 'test ! -e certs && test ! -e ops && test -z "$(ls compose*.yaml 2>/dev/null)"'
bash "$S/verificar.sh" paperless-kit-r2 3 'git check-ignore -q deploy/certs/ca.crt && git check-ignore -q deploy/.env'
bash "$S/verificar.sh" paperless-kit-r2 3 'grep -q "apt-get install -y bats shellcheck age jq" .github/workflows/ci.yml'
```

## Tarea 4 — Corregir el ensayo para que pueda pasar

**Pasos**
1. Crear (ignorado: `.superpowers/` está en `.git/info/exclude`) `.superpowers/minimax/paperless-kit-r2/comprobar_ensayo.sh`
   con este contenido literal:

```bash
#!/usr/bin/env bash
# Ojo: set -e no corta en un comando negado con !, por eso los «|| exit 1».
set -euo pipefail
f=scripts/ensayo_restauracion.sh
test -f scripts/ensayo_sin_restos.sh
! grep -nE 'esperar_sano "\$KIT_' "$f" || exit 1
test "$(grep -cE 'esperar_sano "\$PROY_[AB]" 120 "\$KIT_[AB]"' "$f")" -eq 3
awk '/^limpiar\(\) \{/{dentro=1; next} dentro && NF {print; exit}' "$f" | grep -q 'docker rm -f -v "\$PG_A" "\$PG_B"'
grep -q 'docker rm -f -v "\$pg"' "$f"
! grep -nE 'docker rm -f "\$(pg|PG_A)"' "$f" || exit 1
grep -q 'compose_b exec -T app curl' "$f"
grep -q 'accounts/login/' "$f"
! grep -q 'NetworkSettings' "$f" || exit 1
! grep -q 'command -v curl' "$f" || exit 1
grep -q 'SALIDA_AJENA" == \*tabla_de_otra_vida\*' "$f"
parada="$(grep -n 'compose_b stop app broker' "$f" | head -1 | cut -d: -f1)"
ajena="$(grep -n 'create table if not exists tabla_de_otra_vida' "$f" | head -1 | cut -d: -f1)"
test -n "$parada" && test -n "$ajena" && test "$parada" -lt "$ajena"
test "$(grep -c 'compose_b stop app broker' "$f")" -eq 1
grep -q '"${pg}-datos:/var/lib/postgresql/data"' "$f"
grep -q 'docker volume rm -f "${PG_A}-datos" "${PG_B}-datos"' "$f"
grep -q 'docker volume rm -f "${pg}-datos"' "$f"
grep -q 'rm -f "\$RESPALDO/restore-report.json"' "$f"
grep -q 'LINEAS_AUDIT' "$f"
grep -q 'restore.log")" -gt "\$LINEAS_AUDIT"' "$f"
bash -n "$f"
bash -n scripts/ensayo_sin_restos.sh
echo "ensayo corregido"
```

2. Rojo (abajo): hoy falla porque `scripts/ensayo_sin_restos.sh` no existe y las llamadas están invertidas.
3. Crear `scripts/ensayo_sin_restos.sh` con este contenido literal (sale 0 solo si no queda ningún contenedor,
   volumen ni red con nombre del ensayo o de la línea base):

```bash
#!/usr/bin/env bash
# Sale 1 si quedo algun contenedor, volumen o red del ensayo de restauracion.
set -euo pipefail
PATRON='hefesto-(archivo-ensayo|linea-base)'
restos="$(
  docker ps -a --format '{{.Names}}'
  docker volume ls -q
  docker network ls --format '{{.Name}}'
)"
if printf '%s\n' "$restos" | grep -E "$PATRON"; then
  echo "ERROR: quedaron restos del ensayo (arriba)" >&2
  exit 1
fi
echo "sin restos del ensayo"
```

4. `scripts/ensayo_restauracion.sh` (líneas de `3bb3ffc`):
   - Las tres llamadas (`:217`, `:251`, `:286`) pasan a `esperar_sano "$PROY_A" 120 "$KIT_A"`,
     `esperar_sano "$PROY_B" 120 "$KIT_B"` y `esperar_sano "$PROY_B" 120 "$KIT_B"`.
   - `limpiar()`: su PRIMERA línea pasa a ser `docker rm -f -v "$PG_A" "$PG_B" >/dev/null 2>&1 || true` (y se quita
     la que estaba después de los `down`). `-v` borra el volumen anónimo que declara la imagen de Postgres.
   - `:199`: `docker rm -f "$pg" >/dev/null 2>&1 || true` pasa a `docker rm -f -v "$pg" >/dev/null 2>&1 || true`.
   - `:289-294` (desde `IP_B=` hasta el `fi`) se reemplazan por estas tres líneas literales (la consulta se hace
     dentro del contenedor: no depende del enrutamiento host→contenedor ni de que el host tenga `curl`; la imagen
     trae `curl`, que usa su healthcheck, `deploy/compose.yaml:69`):

```bash
CODIGO="$(compose_b exec -T app curl -s -o /dev/null -w '%{http_code}' --max-time 15 http://localhost:8000/accounts/login/ || echo 000)"
[[ "$CODIGO" == "200" ]] || fallar "el servicio restaurado no responde (codigo $CODIGO)"
echo "el servicio restaurado responde: $CODIGO"
```

   - Bloque «datos ajenos» (`:257-268`): la línea `compose_b stop app broker >/dev/null 2>&1 || true` (hoy en `:272`,
     tras `log "deteniendo la instancia de destino para restaurar"`) se MUEVE a justo antes de
     `log "comprobando que un destino con datos ajenos NO se sobrescribe"`; el `log "deteniendo…"` se mueve con ella.
     Así el 5 no sale por «Detener Paperless antes de restaurar» (`scripts/restore_db.py:98-99`) sino por la línea base.
     La llamada a `restore.py` del bloque pasa de `… >/dev/null 2>&1` a capturar la salida:
     `SALIDA_AJENA="$(env -C "$KIT_B" COMPOSE_PROJECT_NAME="$PROY_B" VOLUME_PREFIX="$VOL_B" HEFESTO_ENV_ESPERADO="$KIT_A/deploy/.env" python3 "$KIT_B/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION 2>&1)"`
     y, tras la comprobación de `RC`, se agrega
     `[[ "$SALIDA_AJENA" == *tabla_de_otra_vida* ]] || fallar "el rechazo no se debio a la tabla ajena"`.
   - Volumen de datos con nombre para los Postgres sueltos: en `levantar_instancia`, el `docker run -d --name "$pg"`
     agrega `-v "${pg}-datos:/var/lib/postgresql/data"` (así cae bajo el patrón de `ensayo_sin_restos.sh`), y
     `limpiar()` agrega, justo después de su primera línea,
     `docker volume rm -f "${PG_A}-datos" "${PG_B}-datos" >/dev/null 2>&1 || true`.
   - En `levantar_instancia`, justo después de `docker rm -f -v "$pg" >/dev/null 2>&1 || true` (`:199`), agregar la
     línea literal `  docker volume rm -f "${pg}-datos" >/dev/null 2>&1 || true` (un volumen con nombre de una corrida
     cortada no se reutiliza: traería datos viejos y podría dar un falso verde).
   - Auditoría de la restauración REAL (hoy `:279-280` comprueban archivos que ya dejó el intento rechazado con 5,
     porque `restore.py:74-80` los escribe en todo modo que no sea `--dry-run`): justo antes de
     `log "restaurando sobre el destino con linea base (el caso que antes abortaba)"` agregar, literal:

```bash
rm -f "$RESPALDO/restore-report.json"
LINEAS_AUDIT=0
[[ -f "$KIT_B/logs/restore.log" ]] && LINEAS_AUDIT="$(wc -l < "$KIT_B/logs/restore.log")"
```

     y reemplazar la línea `[[ -f "$KIT_B/logs/restore.log" ]] || fallar "la restauracion no dejo auditoria"` por:

```bash
[[ -f "$KIT_B/logs/restore.log" && "$(wc -l < "$KIT_B/logs/restore.log")" -gt "$LINEAS_AUDIT" ]] || fallar "la restauracion real no dejo auditoria"
```

     (la línea del informe, `[[ -f "$RESPALDO/restore-report.json" ]] || fallar …`, queda igual: ahora solo la cumple
     la restauración real).
5. Commit: `Corrige el ensayo de restauración: orden de argumentos de esperar_sano, consulta dentro del contenedor y limpieza sin restos`
   con rutas `scripts/ensayo_restauracion.sh scripts/ensayo_sin_restos.sh` (antes `git -C <wt> add -- scripts/ensayo_sin_restos.sh`).

**Tests de aceptación**: los de `comprobar_ensayo.sh` (llamadas en orden; `rm -f -v` en `limpiar()` como primera
línea y en `levantar_instancia`; consulta HTTP dentro del contenedor a `/accounts/login/`; sin `command -v curl` que la
salte; sin IP del host); ambos scripts pasan `bash -n` y `shellcheck -S warning -x`. (La prueba de comportamiento real
es la Tarea 6.)

**Verificación**
```bash
bash "$S/verificar.sh" paperless-kit-r2 4 --rojo 'bash .superpowers/minimax/paperless-kit-r2/comprobar_ensayo.sh'
bash "$S/verificar.sh" paperless-kit-r2 4 'bash .superpowers/minimax/paperless-kit-r2/comprobar_ensayo.sh'
bash "$S/verificar.sh" paperless-kit-r2 4 'shellcheck -S warning -x scripts/ensayo_restauracion.sh scripts/ensayo_sin_restos.sh'
```

## Tarea 5 — `estado-coolify.sh`: URL y host SSH estrictos, loopback también por SSH, IPv6 bien leído

**Pasos**
1. Agregar al final de `tests/estado_coolify.bats` estos siete casos literales y correr el rojo:

```bash
@test "por SSH tampoco se acepta http fuera de loopback" {
  COOLIFY_SSH_HOST="panel" COOLIFY_URL="http://10.77.0.1:8000" COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/token" \
    run bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 2 ]
  [ ! -e "$BATS_TEST_TMPDIR/ssh-llamado" ]
}

@test "una URL con metacaracteres de shell se rechaza antes de llamar a ssh" {
  COOLIFY_SSH_HOST="panel" COOLIFY_URL='https://127.0.0.1:8000/$(touch x)' \
    COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/token" run bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 2 ]
  [ ! -e "$BATS_TEST_TMPDIR/ssh-llamado" ]
}

@test "una URL con comillas o punto y coma se rechaza" {
  COOLIFY_URL='https://127.0.0.1:8000/";id;"' COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/token" \
    run bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 2 ]
}

@test "un host SSH que parece una opcion se rechaza antes de llamar a ssh" {
  COOLIFY_SSH_HOST='-oProxyCommand=touch x' COOLIFY_URL="https://127.0.0.1:8000" \
    COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/token" run bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 2 ]
  [ ! -e "$BATS_TEST_TMPDIR/ssh-llamado" ]
}

@test "un host con texto tras los corchetes se rechaza" {
  COOLIFY_SSH_HOST="panel" COOLIFY_URL="http://[::1].ejemplo.com:8000" COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/token" \
    run bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -eq 2 ]
  [ ! -e "$BATS_TEST_TMPDIR/ssh-llamado" ]
}

@test "por SSH valido se llama a ssh con -- antes del host y sin el token en los argumentos" {
  COOLIFY_SSH_HOST="panel" COOLIFY_URL="https://127.0.0.1:8000" COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/token" \
    run bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -ne 0 ]
  [ "$status" -ne 2 ]
  [ -e "$BATS_TEST_TMPDIR/ssh-llamado" ]
  grep -A1 -x -- '--' "$BATS_TEST_TMPDIR/ssh-llamado" | grep -qx 'panel'
  ! grep -q 'token-ficticio' "$BATS_TEST_TMPDIR/ssh-llamado"
  [[ "$output" != *"token-ficticio"* ]]
}

@test "http al loopback IPv6 entre corchetes se acepta" {
  COOLIFY_URL="http://[::1]:9" COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/token" \
    run bash "$RAIZ/scripts/estado-coolify.sh"
  [ "$status" -ne 2 ]
  [[ "$output" != *"token-ficticio"* ]]
}
```

2. `scripts/estado-coolify.sh` (líneas de `3bb3ffc`):
   - Inmediatamente después de `RESTO="${COOLIFY_URL#*://}"`, insertar literal (la regex va en una variable; el host es o bien
     `[ipv6]` o bien un nombre/IPv4, nunca corchetes sueltos en otra posición):

```bash
URL_VALIDA='^https?://(\[[0-9A-Fa-f:]+\]|[A-Za-z0-9.-]+)(:[0-9]{1,5})?(/[A-Za-z0-9._/-]*)?$'
if [[ ! "$COOLIFY_URL" =~ $URL_VALIDA ]]; then
  echo "ERROR: URL de Coolify no valida: solo esquema, host, puerto y ruta simple" >&2
  exit 2
fi
HOST_SSH_VALIDO='^[A-Za-z0-9_][A-Za-z0-9._@-]*$'
if [[ -n "$COOLIFY_SSH_HOST" && ! "$COOLIFY_SSH_HOST" =~ $HOST_SSH_VALIDO ]]; then
  echo "ERROR: COOLIFY_SSH_HOST no valido: solo un alias o usuario@host" >&2
  exit 2
fi
```

   - La condición `[[ "$ESQUEMA" == "http" && -z "$COOLIFY_SSH_HOST" ]]` pasa a `[[ "$ESQUEMA" == "http" ]]`
     (loopback se exige también por SSH: el extremo es el loopback del host del panel).
   - Las dos líneas `HOST="${RESTO%%/*}"` / `HOST="${HOST%%:*}"` (`:49-50`) pasan a:

```bash
  HOST="${RESTO%%/*}"
  if [[ "$HOST" == \[*\]* ]]; then HOST="${HOST%%]*}]"; else HOST="${HOST%%:*}"; fi
```

   - En la llamada a `ssh` (`:94`), agregar `--` justo antes de `"$COOLIFY_SSH_HOST"`.
   - Actualizar el comentario de cabecera: la URL y el host SSH se validan con esas regex y la regla de loopback rige
     también con `COOLIFY_SSH_HOST`.
3. Commit: `Valida la URL y el host SSH de Coolify y exige loopback también por SSH, para cerrar la inyección en el comando remoto`
   con rutas `scripts/estado-coolify.sh tests/estado_coolify.bats`.

**Tests de aceptación**: los 12 casos de `tests/estado_coolify.bats` en verde, sin que el `ssh` falso se llame en los
casos de rechazo. ROJO hoy: los 7 nuevos (el script llama a `ssh` con http no loopback —también con
`[::1].ejemplo.com` por SSH, porque `estado-coolify.sh:48` salta la regla de loopback—, con metacaracteres en la URL
y con un host que empieza por `-`; deja pasar comillas y `;`; rechaza `[::1]` con 2; y llama a `ssh` sin `--` antes
del host, `:94`). Los 5 previos, en verde.

**Verificación**
```bash
bash "$S/verificar.sh" paperless-kit-r2 5 --rojo 'out="$(bats tests/estado_coolify.bats)"; printf "%s\n" "$out"; test "$(grep -c "^not ok" <<<"$out")" -eq 7 && test "$(grep -c "^ok" <<<"$out")" -eq 5 && exit 1; exit 0'
bash "$S/verificar.sh" paperless-kit-r2 5 'bats tests/estado_coolify.bats'
bash "$S/verificar.sh" paperless-kit-r2 5 'test "$(grep -c "^@test" tests/estado_coolify.bats)" -eq 12'
bash "$S/verificar.sh" paperless-kit-r2 5 'shellcheck -S warning -x scripts/estado-coolify.sh'
```

## Tarea 6 — Ensayo real del ciclo de respaldo y restauración (Docker permitido)

**Pasos**
0. Antes del ensayo, comprobar que no quedan restos de otra corrida (primera y segunda línea de la Verificación: sin
   recursos Docker del ensayo y sin el directorio por omisión de la rama vieja, señal de otra corrida en curso). Si alguna sale ≠ 0:
   `bloqueo.md` con la lista y PARAR **sin borrar nada** (pueden ser de otra sesión que corre el ensayo de la rama
   vieja con los mismos nombres). Lleva `echo previo;` para que la compuerta lo indexe distinto del chequeo posterior.
1. Correr el ensayo (abajo). Sin cambios de código: si falla, `bloqueo.md` con la salida y PARAR (no se corrige el
   script fuera de plan). El directorio de trabajo es PROPIO de esta rama, `$HOME/.cache/hefesto-archivo-ensayos-r2`
   (argumento posicional, `ensayo_restauracion.sh:28-35`; pasa la validación de `:58-61`): el ensayo hace `rm -rf` de
   su directorio al arrancar y al limpiar, y el por omisión lo comparte con la rama vieja.
2. Comprobar después que no quedó nada del ensayo: ningún contenedor, volumen ni red con el prefijo del script.

**Tests de aceptación**: el ensayo levanta origen y destino, respalda, `check_backup` pasa, un destino con datos
ajenos se rechaza con 5, la restauración sobre el destino con línea base termina, el servicio restaurado responde y el
contenido sintético vuelve. Sale 0 y limpia.

**Verificación**
```bash
bash "$S/verificar.sh" paperless-kit-r2 6 'echo previo; bash scripts/ensayo_sin_restos.sh'
bash "$S/verificar.sh" paperless-kit-r2 6 'echo antes; test ! -e "$HOME/.cache/hefesto-archivo-ensayos"'
bash "$S/verificar.sh" paperless-kit-r2 6 'bash scripts/ensayo_restauracion.sh "$HOME/.cache/hefesto-archivo-ensayos-r2"'
bash "$S/verificar.sh" paperless-kit-r2 6 'echo despues; test ! -e "$HOME/.cache/hefesto-archivo-ensayos"'
bash "$S/verificar.sh" paperless-kit-r2 6 'bash scripts/ensayo_sin_restos.sh'
```

Si el bloque de `verificar.sh` queda sin `fin` (sesión cortada; cada `esperar_sano` puede tardar hasta 10 min), y
SOLO si el chequeo previo del paso 0 había salido 0 (si no, nada de lo que exista es seguro tuyo):
`bash scripts/ensayo_sin_restos.sh`, registrar su salida en `bloqueo.md`, borrar SOLO los recursos que listó, por
nombre exacto (`docker rm -f -v <nombre>`, `docker volume rm <nombre>`, `docker network rm <nombre>`), y PARAR.

**Commit**: ninguno (`scripts/ensayo_sin_restos.sh` se crea y commitea en la Tarea 4).

## Crítica Opus ronda 4 (10-dic): 5 objeciones aplicadas

Informe y auditoría de la restauración real (1); volumen con nombre borrado al levantar, chequeo previo sin restos y
limpieza de emergencia solo con previo limpio (2); caso 12 que exige `--` antes del host SSH (3); caso de corchetes
con `COOLIFY_SSH_HOST`, rojo de verdad (4); cifras del Diagnóstico al día (5).

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (ronda 5: 3 objeciones). Las tres quedan **aplicadas** en esta versión y se sella sin
otra ronda (tope de 5, decisión de César del 10-dic). Por qué son menores:
1. *Prerrequisitos `jq` y PyYAML antes de la Tarea 2.* Aplicada (paso 0). Solo adelanta una comprobación del entorno; no
   cambia código ni tests.
2. *Tarea final sin `compose config` ni `coolify-check.sh`.* Aplicada. Agrega una verificación de solo lectura dentro del
   alcance ya declarado en «Docker permitido» (renderizar el YAML, no crea nada).
3. *Directorio del ensayo compartido con la rama vieja.* Aplicada: directorio propio `…-ensayos-r2` y comprobación de
   que el por omisión no existe antes y después. No toca seguridad: evita un falso resultado por colisión entre corridas.

Ninguna deja un test trivial, imposible o que verifique otra cosa; el revisor Opus las comprueba en `verificacion.txt`.

## Tarea final

(Medido por el arquitecto el 2026-12-10: `red-team-fuzzer --help` y `universal-pattern-detector --help` listan
`--base`; están en `/usr/local/bin`.)

```bash
bash "$S/verificar.sh" paperless-kit-r2 final 'bats tests/'
bash "$S/verificar.sh" paperless-kit-r2 final 'docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet && bash scripts/coolify-check.sh'
bash "$S/verificar.sh" paperless-kit-r2 final 'python3 -m py_compile scripts/*.py && shellcheck -S warning -x scripts/*.sh deploy/ops/preflight.sh && for f in scripts/*.sh deploy/ops/preflight.sh; do bash -n "$f" || exit 1; done'
bash "$S/verificar.sh" paperless-kit-r2 final 'gitleaks detect --source . --no-banner --redact'
bash "$S/verificar.sh" paperless-kit-r2 final 'red-team-fuzzer --base 0625372 .'
bash "$S/verificar.sh" paperless-kit-r2 final 'universal-pattern-detector --with-semgrep --base 0625372 .'
bash "$S/verificar.sh" paperless-kit-r2 final 'bash -c "! git log 0625372..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
```
Después, el ARQUITECTO empuja la rama, abre la PR a `develop` y registra:
```bash
bash "$S/verificar.sh" paperless-kit-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-archivo-paperless-supabase'
```
Si `ci-github.sh` sale ≠ 0: `bloqueo.md` con el job que falla y re-plan `-r3`.

## Fuera de alcance

- Coolify de producción (dar de alta la app, consultar el panel real: test 22 del plan viejo), el VPS, un Supabase
  real, una CA real o documentos reales.
- Cambiar la lógica de los scripts respecto de `3d53879`/`3bb3ffc` fuera de lo que piden las Tareas 4 y 5; la marca o
  el nombre del kit.
- Fijar por SHA las acciones de `ci.yml` (`actions/checkout@v4`, `aquasecurity/trivy-action@v0.36.0`) y verificar el
  checksum del gitleaks que la CI baja con `curl | tar` (`ci.yml:29`): riesgo de cadena de suministro **aceptado y
  pendiente**, para un plan propio de endurecimiento de la CI del kit.
- La rama vieja `feature/integracion-kit-8dic` queda como está (no se borra). Release a `main`, tags.

PLAN_LISTO
