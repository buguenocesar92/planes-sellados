# Anexo del coordinador (dev-78, 2-dic)
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-panel-reader-r2 <N|final> [--rojo] '<comando>'`, siempre con su número de tarea.
- Solo código y commits locales (`git commit --only -- <rutas>`): nunca push, merge, PR, stash ni cambio de rama.
- Sin carga en el Xeon: solo el test puntual de cada tarea; nada de suites completas, docker, builds ni installs pesados.
- Tú NO corres dentro de carga-segura: envuelve cada comando de test con ~/bin/carga-segura NOMBRE -- COMANDO (nunca a ti mismo ni a verificar.sh entero).

# Decisión del arquitecto (1-dic, acordada con dev-cc): orden de carga del secreto

El runbook (README o docs donde el plan documente `pg_portal_panel_reader`) debe fijar este orden, de forma literal:
1. Desplegar el portal (lee `v_panel_tenants` por `registry_panel`; con la contraseña vacía lista vacío).
2. Aplicar la migración `0022_portal_panel_reader.sql` de hefesto-registro (crea el rol NOLOGIN y la vista).
3. Recién entonces cargar `islas_secretos_compartidos.pg_portal_panel_reader` en sops y hacer `make apply`.
Motivo: si el secreto se carga antes de la 0022, el portal recibe contraseña y el rol no existe; el error de autenticación
(SQLSTATE 28P01/28000) se propaga a propósito y el panel lo muestra como error: no se oculta.
Agrega un test que exija que el runbook nombre los tres pasos en ese orden (grep de líneas y comparación de números de línea).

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
Aplica los hallazgos 1–7 de `critica-opus.md`. Decisiones del arquitecto:
- H1: el pg_hba y el transporte los define el carril registro-tls (pg_hba final en su anexo: `portal_panel_reader`
  solo por `hostssl` desde 10.210.2.112/28, rechazado en `local`). Borra del plan los puntos 2–4 del pedido a dev-64 y
  la frase «pgproxy no tiene TLS a propósito»; el test de `20_arranque` usa `sslmode=verify-full`.
- H2/H3: no exijas que el portal carezca de `secretos_archivos`; exige que `pg_portal_panel_reader` no esté en
  `secretos_archivos` ni en `env` en claro. Si el fixture `secretos-prueba.json` ya trae `REGISTRO_TLS_*` (registro-tls
  integrado antes), respétalo; si no, agrégalos igual que ese carril (certificados de prueba, clave no-PEM).
- H4/H5: orden del runbook = portal con 0022 → cargar secreto → `make apply` → `docker compose up -d` de control
  (init fija la clave) → recrear app, worker y scheduler del portal. Fuera del `isla-secretos` masivo; el AVISO dice
  «solo después de aplicar la migración 0022».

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
