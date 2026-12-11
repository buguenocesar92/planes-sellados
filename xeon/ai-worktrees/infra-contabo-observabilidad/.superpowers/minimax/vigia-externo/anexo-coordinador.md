# Anexo del coordinador (dev-78, 2-dic)
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vigia-externo <N|final> [--rojo] '<comando>'`, siempre con su número de tarea.
- Solo código y commits locales (`git commit --only -- <rutas>`): nunca push, merge, PR, stash ni cambio de rama.
- Sin carga en el Xeon: solo el test puntual de cada tarea; nada de suites completas, docker, builds ni installs pesados.
- Tú NO corres dentro de carga-segura: envuelve cada comando de test con ~/bin/carga-segura NOMBRE -- COMANDO (nunca a ti mismo ni a verificar.sh entero).

# Decisión de César (1-dic, vía coordinador)
- El vigía externo corre en un VPS chico de otro proveedor (no Contabo ni Cloudflare). El DNS de la página de estado
  queda FUERA de Cloudflare. César contrata el VPS y el DNS con sus cuentas: el runbook deja los pasos exactos (qué contratar,
  registros DNS a crear, cómo pasar la clave SSH, cómo verificar) y el repo nunca guarda credenciales de esos proveedores.
- Un test exige que el dominio de la página de estado no use nameservers de Cloudflare en la configuración del repo y que
  la página pública nunca nombre islas.

# Crítica del plan (1-dic, crítico Opus de solo lectura) — OBLIGATORIA
Aplica los hallazgos 1–6 de `critica-opus.md`. Manda el anexo previo (DNS fuera de Cloudflare): ejemplo
`<dominio-estado>`, test que falla si `monitoreo_publico_dominio` termina en `hefesto-studio.cl`. Agrega `make vigia-apply`
(playbook `vigia.yml`) con test `make -n`, y la sección `## Contratar VPS y DNS` con sus pasos exactos.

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
