# Anexo del coordinador (dev-78, 2-dic)
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 <N|final> [--rojo] '<comando>'`, siempre con su número de tarea.
- Solo código y commits locales (`git commit --only -- <rutas>`): nunca push, merge, PR, stash ni cambio de rama.
- Sin carga en el Xeon: solo el test puntual de cada tarea; nada de suites completas, docker, builds ni installs pesados.
- Tú NO corres dentro de carga-segura: envuelve cada comando de test con ~/bin/carga-segura NOMBRE -- COMANDO (nunca a ti mismo ni a verificar.sh entero).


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
Aplica los hallazgos 1–10 de `critica-opus.md` (tests en rojo primero). Decisiones del arquitecto:
- H3: primer despliegue (etiqueta null) = `apply TAGS=firewall` + confirmar, luego `apply TAGS=respaldos`, luego
  `TAGS=islas`, todo VIA=vpn, con test de orden en el stub de make.
- H6: QUEDA AUTORIZADO corregir el espacio faltante del test de plan:510 (`'…|mktemp' "$RAIZ/…"`); es un error del plan.
- H2: el retiro solo borra registros cuyo contenido sea el host del túnel (o el A a `wg_servidor_ip` de nombres solo-VPN);
  cualquier otro registro con nombre de la isla da `RETIRO_REGISTRO_AJENO` (3) sin tocar nada.

# Decisión de César (1-dic): el apex y www de hefesto-studio.cl están en Cloudflare Pages — OBLIGATORIA
`desplegar-cf.sh` (corte, retiro y cualquier escritura DNS) se niega con `APEX_PROTEGIDO` (3), sin llamar a la API,
si el nombre a crear, cambiar o borrar es el apex, `@` o `www` de la zona, salvo `islas_apex_corte_aprobado: true` en
group_vars (carril apex-pages-guarda). Test con el stub de curl: isla con `dominio: hefesto-studio.cl` o un puerto
`www.hefesto-studio.cl` → sale 3 y cero llamadas a `dns_records`.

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
