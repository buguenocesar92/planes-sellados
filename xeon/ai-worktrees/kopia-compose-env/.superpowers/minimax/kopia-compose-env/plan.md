# kopia-compose-env: el usuario de control llega a Kopia y el healthcheck usa la cuenta de control

Hefesto, **zona sensible** (credenciales). Repo `Hefesto-spa/hefesto-respaldo-kopia`, worktree
`/home/cesar/ai-worktrees/kopia-compose-env` (en adelante `$W`), rama `fix/kopia-compose-env` desde `hefesto/main`
(`7401bd8`). El remoto no tiene `develop`: el arquitecto lo crea desde `7401bd8` antes de abrir el PR, que va a
`develop` **sin merge**.

## Datos de cliente: no

## Diagnóstico (verificado el 10-dic contra el código del tag `v0.23.1` con `gh api repos/kopia/kopia/contents/...?ref=v0.23.1`)

1. **El usuario de control no llega al servidor.** `compose.yaml:62` exporta
   `KOPIA_SERVER_CONTROL_USERNAME: ${KOPIA_SERVER_CONTROL_USERNAME:-control-respaldos}`, pero Kopia lee
   `--server-control-username` de `KOPIA_SERVER_CONTROL_USER` (`cli/command_server_start.go:109`:
   `.Default(defaultServerControlUsername).Envar(svc.EnvName("KOPIA_SERVER_CONTROL_USER"))`, con
   `defaultServerControlUsername = "server-control"` en `:31`). Resultado hoy: el usuario de control efectivo es
   `server-control`, no el del `.env`.
2. **El healthcheck usa la cuenta de la UI contra la API de control.** `compose.yaml:107-112` y `compose.tls.yaml:62-68`
   corren `kopia server status`, que hace `GET control/sources` (`cli/command_server_status.go:33`). Esa ruta exige la
   cuenta de control: `requireServerControlUser` (`internal/server/server_authz_checks.go:75-87`) compara el usuario
   Basic con `ServerControlUser`. El cliente `server status` toma usuario y contraseña de `KOPIA_SERVER_USERNAME` /
   `KOPIA_SERVER_PASSWORD` (`cli/command_server.go:48-49`), que en el contenedor son los de la **UI**
   (`compose.yaml:58-59`). El healthcheck nunca se autentica como control: queda `unhealthy`.
3. **Corrección.** (a) En el contenedor exportar `KOPIA_SERVER_CONTROL_USER`, tomado de la misma variable del `.env`
   (`KOPIA_SERVER_CONTROL_USERNAME`), para no romper instalaciones existentes. (b) El healthcheck pasa a `CMD-SHELL`
   (la imagen es `ubuntu:jammy`, `tools/docker/Dockerfile` del tag, así que hay `/bin/sh`) y, solo para ese proceso,
   pone `KOPIA_SERVER_USERNAME`/`KOPIA_SERVER_PASSWORD` con los valores de control que ya están en el entorno del
   contenedor. Con `$$` compose no interpola: el comando guardado lleva `$KOPIA_SERVER_CONTROL_PASSWORD`, no el valor,
   así que no agrega el secreto al comando (las variables de entorno siguen visibles en `docker inspect`, como antes).
4. **Ensayo del arquitecto** (copia de `7401bd8` con `git archive`): con el test de abajo, rojo `1..5`, 4 `not ok`
   (1, 2, 3 y 5) y 1 `ok` (4, guarda de regresión), exit 1; con los cambios de la Tarea 1, 5/5 `ok` y `bats tests/`
   completo sin fallos. `docker compose config` funciona sin daemon (el test apunta `DOCKER_HOST` a un socket que no
   existe).

## Docker permitido

Solo `docker compose … config` (render del YAML, sin daemon), y solo a través de `tests/compose-env.bats`, que fija
`DOCKER_HOST` a un socket inexistente. Ningún otro comando `docker`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? **No**: son dos claves de YAML y un test.

## Reglas para el constructor

- `W=/home/cesar/ai-worktrees/kopia-compose-env`, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
  Nunca `cd`. Cada verificación: `env -C $W bash $S/verificar.sh kopia-compose-env <1|final> [--rojo] '<cmd>'`, literal.
- Commit: `git -C $W add <rutas nuevas>` y `git -C $W commit --only -m "<mensaje literal>" -- <rutas>`. Sin atribución a
  IA, sin `--no-verify`. Prohibido: push, PR, editar `.env`, `verificacion.txt` o este plan, `reset --hard`, tocar
  archivos fuera de la lista. Si algo sale distinto de lo esperado: `bloqueo.md` y PARA.

## Tarea 1: compose con `KOPIA_SERVER_CONTROL_USER` y healthcheck con la cuenta de control

**Archivos** (solo estos): `tests/compose-env.bats` (nuevo), `compose.yaml`, `compose.tls.yaml`,
`docs/02-INSTALACION-COOLIFY.md`, `docs/03-VARIABLES-Y-COMO-OBTENERLAS.md`, `docs/01-INSTALACION-DOCKER.md`,
`docs/04-PRIMERA-CUENTA-Y-USUARIOS.md`, `.env.example`.

**Paso 1 — test** `tests/compose-env.bats`, literal (copiar el bloque tal cual, sin retipear):

```bash
#!/usr/bin/env bats
# =============================================================================
# tests/compose-env.bats - variables y healthcheck del compose RENDERIZADO
#
# Renderiza con `docker compose config` (no usa el daemon: DOCKER_HOST apunta a
# un socket que no existe) y comprueba dos cosas de Kopia 0.23.1:
#   - el servidor lee el usuario de control de KOPIA_SERVER_CONTROL_USER
#     (cli/command_server_start.go:109); KOPIA_SERVER_CONTROL_USERNAME no existe;
#   - `kopia server status` pega a control/sources, que exige la cuenta de
#     control (internal/server/server_authz_checks.go:75-87), y el cliente lee
#     esa cuenta de KOPIA_SERVER_USERNAME / KOPIA_SERVER_PASSWORD
#     (cli/command_server.go:48-49).
# Los valores de este test son de juguete, no secretos. Requiere el plugin compose en
# una ruta del sistema (/usr/libexec/docker/cli-plugins o /usr/lib/docker/cli-plugins).
# =============================================================================

KIT_DIR="$(cd "$(dirname "${BATS_TEST_FILENAME}")/.." && pwd)"

setup() {
  TMP="$(mktemp -d -t kopia-compose-env.XXXXXXXX)"
  : > "${TMP}/vacio.env"   # nunca el .env real del kit (no es determinista y tiene secretos)
}

teardown() {
  rm -rf "${TMP}"
}

# Renderiza el compose (o compose + override TLS) con un entorno controlado.
renderizar() {
  env -i PATH="/usr/bin:/bin:/usr/local/bin" HOME="${TMP}" \
    DOCKER_HOST="unix://${TMP}/sin-daemon.sock" DOCKER_CONFIG="${TMP}/docker" \
    KOPIA_PASSWORD=repo-juguete \
    KOPIA_SERVER_USERNAME=ui-juguete KOPIA_SERVER_PASSWORD=ui-clave-juguete \
    KOPIA_SERVER_CONTROL_PASSWORD=ctl-clave-juguete \
    KOPIA_TLS_FINGERPRINT=ab12cd34 \
    "$@" \
    docker compose --project-directory "${KIT_DIR}" --env-file "${TMP}/vacio.env" -f "${KIT_DIR}/compose.yaml" ${TLS:+-f "${KIT_DIR}/compose.tls.yaml"} config --format json 2>"${TMP}/compose.err"
}

# Corre el healthcheck renderizado con un kopia falso que anota el entorno que recibe.
correr_healthcheck() {
  local json="$1"
  cat > "${TMP}/kopia" <<'STUB'
#!/bin/sh
printf 'args=%s\nuser=%s\npass=%s\n' "$*" "${KOPIA_SERVER_USERNAME}" "${KOPIA_SERVER_PASSWORD}" > "${STUB_SALIDA}"
STUB
  chmod +x "${TMP}/kopia"
  local tipo cmd
  tipo="$(jq -r '.services.kopia.healthcheck.test[0]' <<<"${json}")"
  [ "${tipo}" = "CMD-SHELL" ] || { echo "healthcheck no es CMD-SHELL: ${tipo}"; return 1; }
  cmd="$(jq -r '.services.kopia.healthcheck.test[1]' <<<"${json}")"
  # `config` deja escapado `$$` (para poder volver a leerse); al crear el
  # contenedor, compose lo entrega como `$`. Se deshace igual aquí.
  cmd="${cmd//\$\$/\$}"
  cmd="${cmd//\/bin\/kopia/${TMP}/kopia}"
  env -i PATH=/usr/bin:/bin STUB_SALIDA="${TMP}/salida" \
    $(jq -r '.services.kopia.environment | to_entries[] | "\(.key)=\(.value)"' <<<"${json}") \
    sh -c "${cmd}"
}

@test "el servidor recibe el usuario de control por KOPIA_SERVER_CONTROL_USER" {
  run renderizar
  [ "$status" -eq 0 ]
  [ "$(jq -r '.services.kopia.environment.KOPIA_SERVER_CONTROL_USER' <<<"$output")" = "control-respaldos" ]
  [ "$(jq -r '.services.kopia.environment | has("KOPIA_SERVER_CONTROL_USERNAME")' <<<"$output")" = "false" ]
  [ "$(jq -r '.services.kopia.environment.KOPIA_SERVER_USERNAME' <<<"$output")" = "ui-juguete" ]
  [ "$(jq -r '.services.kopia.environment.KOPIA_SERVER_PASSWORD' <<<"$output")" = "ui-clave-juguete" ]
  [ "$(jq -r '.services.kopia.environment.KOPIA_SERVER_CONTROL_PASSWORD' <<<"$output")" = "ctl-clave-juguete" ]
}

@test "el usuario de control se toma de KOPIA_SERVER_CONTROL_USERNAME del .env" {
  run renderizar KOPIA_SERVER_CONTROL_USERNAME=ctl-juguete
  [ "$status" -eq 0 ]
  [ "$(jq -r '.services.kopia.environment.KOPIA_SERVER_CONTROL_USER' <<<"$output")" = "ctl-juguete" ]
}

@test "el healthcheck consulta con la cuenta de control, no con la de la UI" {
  run renderizar KOPIA_SERVER_CONTROL_USERNAME=ctl-juguete
  [ "$status" -eq 0 ]
  correr_healthcheck "$output"
  grep -qx 'user=ctl-juguete' "${TMP}/salida"
  grep -qx 'pass=ctl-clave-juguete' "${TMP}/salida"
  grep -qx 'args=server status --address=http://127.0.0.1:51515' "${TMP}/salida"
}

@test "el healthcheck no deja secretos escritos en el comando" {
  run renderizar
  [ "$status" -eq 0 ]
  run jq -r '.services.kopia.healthcheck.test | join(" ")' <<<"$output"
  [ "$status" -eq 0 ]
  [[ "$output" != *ctl-clave-juguete* ]]
  [[ "$output" != *ui-clave-juguete* ]]
}

@test "con TLS, el healthcheck usa la cuenta de control, HTTPS y la huella" {
  TLS=1 run renderizar KOPIA_SERVER_CONTROL_USERNAME=ctl-juguete
  [ "$status" -eq 0 ]
  correr_healthcheck "$output"
  grep -qx 'user=ctl-juguete' "${TMP}/salida"
  grep -qx 'pass=ctl-clave-juguete' "${TMP}/salida"
  grep -qx 'args=server status --address=https://127.0.0.1:51515 --server-cert-fingerprint=ab12cd34' "${TMP}/salida"
  run jq -r '.services.kopia.healthcheck.test | join(" ")' <<<"$output"
  [ "$status" -eq 0 ]
  [[ "$output" != *ctl-clave-juguete* ]]
}
```

**Paso 2 — rojo**, literal:
`env -C $W bash $S/verificar.sh kopia-compose-env 1 --rojo 'bats tests/compose-env.bats'`
Esperado: exit=1, `not ok` en 1, 2, 3 y 5 (3 y 5 por `healthcheck no es CMD-SHELL: CMD`), `ok 4`.

**Paso 3 — cambios exactos.** Cada cambio se ubica por su **texto**, no por número de línea (los números citados
son los de HEAD y se corren al editar).
1. `compose.yaml` (HEAD `:62`): reemplazar la línea
   `      KOPIA_SERVER_CONTROL_USERNAME: ${KOPIA_SERVER_CONTROL_USERNAME:-control-respaldos}` por estas cuatro:
   ```yaml
         # Kopia 0.23.1 lee el usuario de control de KOPIA_SERVER_CONTROL_USER
         # (cli/command_server_start.go:109). En el .env se sigue llamando
         # KOPIA_SERVER_CONTROL_USERNAME para no romper instalaciones existentes.
         KOPIA_SERVER_CONTROL_USER: ${KOPIA_SERVER_CONTROL_USERNAME:-control-respaldos}
   ```
2. `compose.yaml` (HEAD `:104-112`): las tres líneas de comentario que empiezan en
   `      # Las credenciales salen de KOPIA_SERVER_USERNAME / KOPIA_SERVER_PASSWORD,` pasan a:
   ```yaml
         # La API de control solo acepta la cuenta de control
         # (internal/server/server_authz_checks.go:75-87), y `kopia server status`
         # lee usuario y clave de KOPIA_SERVER_USERNAME / KOPIA_SERVER_PASSWORD
         # (cli/command_server.go:48-49). Por eso, solo para este proceso, se les
         # asignan los valores de control que ya estan en el entorno. Con `$$`
         # compose no interpola: el comando guarda el NOMBRE de la variable, no
         # el secreto, asi que el comando del healthcheck no agrega una copia del
         # secreto (las variables de entorno siguen visibles en docker inspect para
         # quien tenga acceso al daemon, igual que antes).
   ```
   y el bloque desde `      test:` hasta `        - --address=http://127.0.0.1:51515` (HEAD `:107-112`) pasa a:
   ```yaml
         test:
           - CMD-SHELL
           - KOPIA_SERVER_USERNAME="$$KOPIA_SERVER_CONTROL_USER" KOPIA_SERVER_PASSWORD="$$KOPIA_SERVER_CONTROL_PASSWORD" exec /bin/kopia server status --address=http://127.0.0.1:51515
   ```
3. `compose.tls.yaml`: el bloque desde `      test:` hasta la línea `        - --server-cert-fingerprint=…` (HEAD `:62-68`)
   pasa a (el comentario que lo precede queda igual):
   ```yaml
         test:
           - CMD-SHELL
           - KOPIA_SERVER_USERNAME="$$KOPIA_SERVER_CONTROL_USER" KOPIA_SERVER_PASSWORD="$$KOPIA_SERVER_CONTROL_PASSWORD" exec /bin/kopia server status --address=https://127.0.0.1:51515 --server-cert-fingerprint=${KOPIA_TLS_FINGERPRINT:?falta KOPIA_TLS_FINGERPRINT en .env}
   ```
4. `docs/02-INSTALACION-COOLIFY.md:175-178` (párrafo «El healthcheck usa las variables …»), reemplazar por:
   «El healthcheck se autentica con la **cuenta de control** (`KOPIA_SERVER_CONTROL_USERNAME` /
   `KOPIA_SERVER_CONTROL_PASSWORD`), porque `kopia server status` consulta `control/sources` y esa ruta no acepta la
   cuenta de la interfaz. Toma los valores del entorno del contenedor: el comando del healthcheck **no contiene ningún
   secreto**. Ojo: las variables de entorno, incluidas las contraseñas, sí se ven en `docker inspect` (`.Config.Env`)
   para quien tenga acceso a Docker; esto no cambia. **Pendiente de verificar en Coolify:** que el comando llegue al
   contenedor con `$KOPIA_SERVER_CONTROL_PASSWORD` literal (compose convierte `$$` en `$`). Comprobar con
   `docker inspect --format '{{json .Config.Healthcheck}}' <contenedor>`.»
5. `docs/03-VARIABLES-Y-COMO-OBTENERLAS.md`: reemplazar desde la línea que empieza con
   `> **Trampa importante con \`KOPIA_SERVER_USERNAME\`.**` hasta la línea
   `> \`cli/command_server.go\` (bloques \`serverFlags\` y \`serverClientFlags\`).` inclusive (HEAD `:59-66`), conservando
   la línea en blanco anterior, por:
   «> **Dos cuentas, dos nombres.** `KOPIA_SERVER_USERNAME` / `KOPIA_SERVER_PASSWORD` son la cuenta de la interfaz
   > web. `KOPIA_SERVER_CONTROL_USERNAME` / `KOPIA_SERVER_CONTROL_PASSWORD` son la de control: el compose entrega el
   > usuario a Kopia como `KOPIA_SERVER_CONTROL_USER`, que es el nombre que lee Kopia 0.23.1
   > (`cli/command_server_start.go:109`; la contraseña, de `KOPIA_SERVER_CONTROL_PASSWORD`, `:110`). El healthcheck
   > usa la cuenta de control. Hasta esta versión el compose no entregaba el usuario y Kopia usaba `server-control`;
   > desde ahora vale el de `KOPIA_SERVER_CONTROL_USERNAME`.»
6. `docs/01-INSTALACION-DOCKER.md:307`, la celda de la derecha pasa a
   `Revisá \`KOPIA_SERVER_CONTROL_USERNAME\` / \`KOPIA_SERVER_CONTROL_PASSWORD\``.
7. `compose.yaml`: las dos líneas `      # El mismo par de variables lo consume \`kopia server status\` del lado` y
   `      # cliente (serverClientFlags), que es lo que usa el healthcheck.` (HEAD `:56-57`) pasan a una sola:
   `      # Las consume tambien el cliente (serverClientFlags); el healthcheck NO las usa: usa la cuenta de control (ver healthcheck).`
   Y la línea `      # Autenticacion de la interfaz web y de la API.` (HEAD `:53`) pasa a
   `      # Autenticacion de la interfaz web (la API de control usa la cuenta de control).`
8. `.env.example`: las dos líneas `# # OBLIGATORIA. Contrasena de la interfaz web (KopiaUI) y de la API.` y
   `# # La usa el healthcheck del contenedor via \`kopia server status\`.` (HEAD `:66-67`) pasan a
   `# # OBLIGATORIA. Contrasena de la interfaz web (KopiaUI).` y `# # El healthcheck NO la usa: usa la cuenta de control.`;
   y la línea `# # OBLIGATORIA. Usuario de control. Upstream usa \`server-control\` por defecto.` (HEAD `:78`) pasa a
   `# # Opcional (default control-respaldos). Usuario de control; el compose se lo entrega a Kopia como KOPIA_SERVER_CONTROL_USER.`
   Y la línea `# SECRETOS  --  TODAS OBLIGATORIAS EN PRODUCCION` (HEAD `:58`) pasa a
   `# SECRETOS  --  OBLIGATORIAS EN PRODUCCION (salvo las marcadas Opcional)`.
9. `docs/04-PRIMERA-CUENTA-Y-USUARIOS.md:91-93` (el contenido del bloque `bash` de `:90-94` con `kopia server refresh … --server-username=control-respaldos`),
   el contenido del bloque pasa a (comillas simples: lo expande el shell del contenedor, no el host):
   ```
   docker compose exec kopia sh -c 'KOPIA_SERVER_USERNAME="$KOPIA_SERVER_CONTROL_USER" KOPIA_SERVER_PASSWORD="$KOPIA_SERVER_CONTROL_PASSWORD" exec /bin/kopia server refresh --address=http://127.0.0.1:51515'
   ```

**Paso 4 — verde**, literal:
`env -C $W bash $S/verificar.sh kopia-compose-env 1 'bats tests/compose-env.bats && bats tests/'` → exit=0.

**Commit**: `git -C $W add tests/compose-env.bats` y
`git -C $W commit --only -m "fix(compose): entrega el usuario de control a Kopia y el healthcheck usa la cuenta de control" -m "Hasta ahora Kopia ignoraba KOPIA_SERVER_CONTROL_USERNAME y usaba server-control; desde este cambio vale el usuario del .env (control-respaldos por defecto)." -- tests/compose-env.bats compose.yaml compose.tls.yaml docs/02-INSTALACION-COOLIFY.md docs/03-VARIABLES-Y-COMO-OBTENERLAS.md docs/01-INSTALACION-DOCKER.md docs/04-PRIMERA-CUENTA-Y-USUARIOS.md .env.example`

## Tarea final

1. `env -C $W bash $S/verificar.sh kopia-compose-env final 'red-team-fuzzer --base 7401bd8 .'` → exit 0.
2. `env -C $W bash $S/verificar.sh kopia-compose-env final 'universal-pattern-detector --with-semgrep --base 7401bd8 .'` → exit 0.
3. `env -C $W bash $S/verificar.sh kopia-compose-env final 'test -z "$(git status --short --untracked-files=all)"'` → exit 0.
Salida 1 de un escáner = hallazgo; cualquier otra distinta de 0 = error de entorno; ambas a `bloqueo.md` y PARA. La
opción `--base` existe (el arquitecto la usó hoy en `shlink-kit-r3` y `n8n-changedetection-r6`).

## Fuera de alcance

- El comando de `docs/04-PRIMERA-CUENTA-Y-USUARIOS.md` con `compose.tls.yaml` (HTTPS y huella): slug `kopia-docs-pruebas`.

- `docs/07-PRUEBAS-DE-ACEPTACION.md:94-95` (A.5.3/A.5.4 describen las variables con el error viejo): slug `kopia-docs-pruebas`.
- Renombrar la variable del `.env` a `KOPIA_SERVER_CONTROL_USER` (rompería `.env` existentes): no se hace.
- CI del repo (no hay `.github/`): la crea `n8n-kopia-r6`; correr estos bats en CI, slug `kopia-ci-bats`.
- Probar el healthcheck contra un Kopia real (requiere Docker con daemon): slug `kopia-healthcheck-e2e`.
- El override de TLS para Coolify de `docs/02-INSTALACION-COOLIFY.md:111-125` no trae `healthcheck:` (ya antes de este
  cambio: con él Coolify hereda el de `compose.yaml`, por HTTP) y falta confirmar que Coolify entrega `$$` como `$`:
  slug `kopia-coolify-healthcheck`, que cubre el healthcheck de `compose.yaml` y el de `compose.tls.yaml`.

## Sellado forzado (César, 10-dic)

Ronda 5 de Opus: cuatro objeciones, todas de documentación (un rango de líneas corrido en uno, dos comentarios, un
comando de docs con TLS) más una ya resuelta (`.superpowers/` está ignorado: `git check-ignore` lo confirma). Se
aplicaron todas arriba o se mandaron a fuera de alcance. No queda ninguna objeción mayor: según la decisión de César del
10-dic, se sella con `ARQ_CRITICA_PLAN=0`.

PLAN_LISTO
