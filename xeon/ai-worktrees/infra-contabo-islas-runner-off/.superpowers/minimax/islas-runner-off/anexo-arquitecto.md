
# Regla del coordinador (1-dic, por un incidente): límites del constructor (OBLIGATORIA)
- PROHIBIDO usar `docker inspect`, `docker exec`, `docker logs`, `/proc/<pid>/environ` o cualquier inspección de contenedores
  o procesos que no haya creado este carril. Los únicos contenedores permitidos son los efímeros que levanta este carril,
  con nombre propio del carril, claves al vuelo por `--env-file` 0600 (borrado al terminar) y puertos publicados solo en 127.0.0.1.
  Si el plan no los usa, docker queda prohibido del todo.
- PROHIBIDO leer variables de entorno, `.env`, sops descifrado o credenciales de otros servicios o sesiones.
- PROHIBIDO editar `verificacion.txt` a mano: sale íntegro de `verificar.sh`. Tampoco `revision-*.md`, `base.txt` ni la skill.
- El motor de pruebas del carril es el que fija el plan (bats/pest). No se cambia.
- Si algo exige violar estas reglas, escribe `bloqueo.md` con la causa y detente.

# Crítica del plan (1-dic, crítico Opus de solo lectura) — OBLIGATORIA
Aplica los hallazgos 1–2 de `critica-opus.md`. QUEDA AUTORIZADO acotar el test del runbook (plan:433-439) a la sección
del paso 5 (rango `sed` entre su encabezado y el siguiente); en los pasos 1 y 3 usa `sudo --user=isla-…`.

# Regla de César (2-dic 02:30): nada de carga en el Xeon; la verificación pesada la hace el CI de GitHub — OBLIGATORIA, MANDA SOBRE EL PLAN
Cita: «nada de carga en este xeon nunca más, todo por github, solo construcción de código».
- En local corre SOLO el test puntual de cada tarea (el archivo de test que nombra su línea de verificación, p. ej.
  `bats tests/<archivo>.bats` o `pest tests/.../<Archivo>Test.php`), con `verificar.sh <slug> <N> [--rojo] '<cmd>'`.
  Tú NO corres dentro de `carga-segura`: el comando de test va envuelto, `verificar.sh <slug> <N> '~/bin/carga-segura <nombre> -- bats …'`.
  Nunca envuelvas a un constructor ni subas `CARGA_MAX` (regla del coordinador, 2-dic: interbloqueo de cupos).
- PROHIBIDO en local: `make test` o cualquier suite completa, PHPStan completo, E2E/Playwright, docker (incluidos los
  tests de integración con Docker real: quedan en `skip` y NO se corren), builds de imagen, `composer install/update`
  o `npm install` pesados, ansible-lint/yamllint/`make shellcheck`/`make secretos` de todo el repo.
- Las verificaciones del `## Final` del plan que caen en esa lista NO las corres: las cubre el CI del PR (bats completo,
  yamllint, ansible-lint, shellcheck, gitleaks, PHPStan, Pest). En `final` solo registras, sobre el último commit:
  `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (la compuerta los exige).
- Si una tarea exigía Docker o una suite para su verde, registra su test puntual con stubs y anota en `reporte.md` qué
  verificación queda para el CI o para la máquina destino.
- El arquitecto empuja la rama, abre el PR y registra la evidencia final del CI con
  `verificar.sh <slug> final 'gh pr checks <N> --watch --fail-fast -R <dueño>/<repo>'`. Tú nunca haces push ni PR.

# Regla del coordinador (2-dic) — OBLIGATORIA
Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Ronda 2 (2-dic, arquitecto)
- Observación 2 de revision-1.md (commit 21f2087) ya la corrigió el arquitecto en el commit siguiente: el plan está
  fuera del índice. No toques .superpowers/minimax/islas-runner-off/plan.md ni lo vuelvas a agregar.
- Observación 1: restaura el test de la Tarea 4 al texto literal del plan; si el literal falla, arregla el código o el
  runbook, nunca el test. Observación 3: corre la primera comprobación de la verificación final tal como está en el plan.

## Bloqueo de CI (2-dic, 05:17)
- GitHub Actions de la cuenta personal no arranca jobs (facturación; lo decide César). PROHIBIDO correr o registrar
  cualquier comando con `gh pr checks`, `gh run` o el final remoto: lo corre el arquitecto cuando vuelva el CI.
  Termina tareas, verdes puntuales y escáneres; luego PARA y deja en reporte.md que falta el final remoto.

## Revisión (2-dic)
- revisar/confirmar los corre el arquitecto con CLAUDE_ARQUITECTO_MODEL=opus y CLAUDE_REVISOR_MODEL=opus (sin caída a
  sonnet). El constructor no corre revisar ni confirmar.
