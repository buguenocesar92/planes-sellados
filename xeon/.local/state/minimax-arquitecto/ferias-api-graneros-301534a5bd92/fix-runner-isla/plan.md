# Plan: el registro del runner falla en el VPS y el script dice «ok»

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. TDD con bats, commit por
tarea `git commit --only -- <rutas>`, español Conventional Commits, sin Co-Authored-By, sin push, sin tocar `.claude/`.
Verificación con `2>&1 | tee -a .superpowers/minimax/fix-runner-isla/verificacion.txt`:
`PATH=/usr/local/bin:/usr/bin:/bin bats tests/bats`, `bash -n deploy/*.sh`, `shellcheck deploy/isla-ferias-api.sh`.

## Diagnóstico (corrida real en el VPS, 2026-10-25)
`deploy/isla-ferias-api.sh:286` define `ISLA="sudo -iu $USUARIO env ..."`. Con `sudo -i`, sudo pasa el comando al
shell de login como UNA cadena escapada: en `printf ... | $ISLA bash -c '<script>' _ "$DIR_RUNNER" ...` (~496-503) los
argumentos posicionales llegan vacíos; la salida real fue `_: line 1: : No such file or directory` y `config.sh` nunca
corrió. Aun así el script imprimió «ok runner registrado» (el fallo de la tubería no se comprueba) y siguió. Lo mismo
puede pasar en cualquier otro `$ISLA bash -c '...' _ args` (instalación del servicio `runner.service`): GitHub no
muestra el runner y `systemctl --user status runner.service` dice «could not be found».

## Tarea 1 — Ejecutar como el usuario de la isla sin perder argumentos
Para los comandos con argumentos o guiones (`bash -c` con posicionales), usar `sudo -u "$USUARIO" -H env ...` (sin
`-i`) con el mismo entorno explícito (XDG_RUNTIME_DIR, DBUS_SESSION_BUS_ADDRESS, PATH, DOCKER_HOST, HOME), y
`cd` explícito. Revisar TODOS los usos de `$ISLA` y cambiar los que pasan argumentos o scripts.
Test bats: el stub de `sudo` debe reproducir el comportamiento de `-i` (si recibe `-i`/`-iu`, junta todo en una cadena
y la ejecuta con `bash -lc "$*"`, perdiendo los posicionales igual que el sudo real) y los tests deben pasar con ese
stub: `config.sh` (stub) recibe `--url https://github.com/muni-graneros/ferias-api-graneros --labels despliegue --name ferias-api-isla --unattended`
y el testigo por `ACTIONS_RUNNER_INPUT_TOKEN`.

## Tarea 2 — Ningún «ok» sobre un fallo
`set -euo pipefail` al inicio si falta, y cada paso del runner (registro, servicio, enable/start) comprueba su código
de salida y aborta con mensaje claro. Después de registrar, verificar que existen `$DIR_RUNNER/.runner` y
`.credentials`; después de instalar el servicio, que `systemctl --user is-active runner.service` diga `active`.
Tests bats: `config.sh` que sale 1 → el script sale ≠0 y NO imprime «runner registrado»; servicio que no queda activo
→ sale ≠0.

## Tarea 3 — Re-ejecución tras un registro fallido
Si `$DIR_RUNNER/.runner` no existe, el script vuelve a pedir el testigo y registra (idempotente con lo que ya quedó:
clon, .env.host, enlace). Test bats de esa segunda corrida.

PLAN_LISTO
