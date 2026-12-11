# Anexo del coordinador (dev-78, 2-dic)
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r3 <N|final> [--rojo] '<comando>'`, siempre con su número de tarea.
- Solo código y commits locales (`git commit --only -- <rutas>`): nunca push, merge, PR, stash ni cambio de rama.
- Sin carga en el Xeon: solo el test puntual de cada tarea; nada de suites completas, docker, builds ni installs pesados.
- Tú NO corres dentro de carga-segura: envuelve cada comando de test con ~/bin/carga-segura NOMBRE -- COMANDO (nunca a ti mismo ni a verificar.sh entero).

# Crítica del plan (1-dic, crítico Opus de solo lectura) — OBLIGATORIA
Aplica los hallazgos 1–5 de `critica-opus.md`. H1: NO enciendas en el repo: el test de contabo exige
`monitoreo_activo: false` y agrega en `roles/monitoreo/tasks/validar.yml` el assert «activo ⇒ digest verificado»; el
runbook pone como primer paso tras el encendido (que hace César) crear la cuenta de administrador de Kuma. H2: marca
`/etc/hefesto/deriva.solo-aviso` que el script respeta aunque falte la conf. H5: el merge de feature/respaldos-encender
solo si ese carril ya está APROBADO por revisar; si no, `bloqueo.md`.

# Regla del coordinador (1-dic): límites del constructor (OBLIGATORIA)
- PROHIBIDO `docker inspect/exec/logs`, `/proc/<pid>/environ` o inspeccionar contenedores o procesos ajenos; solo
  contenedores efímeros del carril con nombre propio, claves por `--env-file` 0600 y puertos en 127.0.0.1.
- PROHIBIDO leer env, `.env`, sops descifrado o credenciales ajenas. PROHIBIDO editar `verificacion.txt`, `revision-*.md`,
  `base.txt` o la skill. Motor de pruebas fijo (bats). Si algo exige violar esto: `bloqueo.md` y detente.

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

## Bloqueo de CI (2-dic, 05:17)
- GitHub Actions de la cuenta personal no arranca jobs (facturación; lo decide César). PROHIBIDO correr o registrar
  cualquier comando con `gh pr checks`, `gh run` o el final remoto: lo corre el arquitecto cuando vuelva el CI.
  Termina tareas, verdes puntuales y escáneres; luego PARA y deja en reporte.md que falta el final remoto.

## Revisión (2-dic)
- revisar/confirmar los corre el arquitecto con CLAUDE_ARQUITECTO_MODEL=opus y CLAUDE_REVISOR_MODEL=opus (sin caída a
  sonnet). El constructor no corre revisar ni confirmar.

## r2 (2-dic, arquitecto): incidente de la ronda 1
- La ronda 1 dejó una bomba de procesos (carga ~53): comillas invertidas dentro de un heredoc SIN comillas en
  scripts/chequeo-externo-instalar.sh se ejecutaron como sustitución de comando. PROHIBIDO: comillas invertidas o `$(` en
  texto de un heredoc sin comillas; usa `<<'EOF'` cuando el texto no deba expandirse.
- PROHIBIDO pkill/killall/kill -9 por patrón. Si algo se cuelga, escribe bloqueo.md y PARA.
- Este worktree también tiene los commits de recuperacion-llaves y vigia-externo, posteriores a la base: no los toques.
  La Tarea 1 ya está commiteada: se acredita con el procedimiento r2 (rojo con los archivos de la base, verde en HEAD).
