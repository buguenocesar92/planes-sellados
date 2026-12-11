# Anexo del coordinador (dev-78, 2-dic)
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 <N|final> [--rojo] '<comando>'`, siempre con su número de tarea.
- Solo código y commits locales (`git commit --only -- <rutas>`): nunca push, merge, PR, stash ni cambio de rama.
- Sin carga en el Xeon: solo el test puntual de cada tarea; nada de suites completas, docker, builds ni installs pesados.
- Tú NO corres dentro de carga-segura: envuelve cada comando de test con ~/bin/carga-segura NOMBRE -- COMANDO (nunca a ti mismo ni a verificar.sh entero).

# Nota del arquitecto (1-dic): forma correcta del commit
Donde el plan escribe `git commit --only -- <rutas> -m "<msg>"`, usar `git commit --only -m "<msg>" -- <rutas>`: todo lo
que va después de `--` se toma como ruta.
# Decisión de César (1-dic): la clave offline del llavero SIEMPRE fuera del repo
Las privadas de retiro quedan cifradas con sops/age en la historia (aceptado). La identidad offline del llavero nunca entra
al repo. Test obligatorio: ningún archivo versionado ni en el índice contiene `AGE-SECRET-KEY-` (salvo fixtures marcadas
`gitleaks:allow` dentro de tests/ generadas en el propio test), `tenants/llavero.destinatarios` solo tiene líneas `age1…`
(públicas), y `.gitignore` cubre `*.age-identity`/`llavero-offline*`. `scripts/retiro-llavero.sh` se niega a escribir una
identidad dentro del árbol del repo.

# Crítica del plan (1-dic, crítico Opus de solo lectura) — OBLIGATORIA
Aplica los hallazgos 1–8 de `critica-opus.md` (tests en rojo primero), con estas decisiones del arquitecto:
- H1: `tenant-host-remove` (vía ops-dispatch) sale 1 con `sin_volcado_retiro` si no hay `estado.json` ni constancia del
  volcado; corrige la frase «no se borra sin volcado» para que sea verdad. Elimina el test que prohíbe `retiro|RETIRO` en
  `hefesto-purga` (IC-09 ahora consulta el volcado antes de aprobar).
- H2: queda AUTORIZADO editar `.gitignore` solo para `*.age-identity` y `llavero-offline*`. El test de claves usa la
  forma completa `AGE-SECRET-KEY-1[0-9A-Z]{58}` (git grep sin resultados salvo `gitleaks:allow`), no el prefijo.
- BUCKET PROPIO: el volcado de retiro va a un bucket R2 aparte, `hefesto-retiro` (no a `hefesto-respaldos/retiro/`),
  para que el token de retiro y el de la prueba queden acotados a ese bucket y no lean `restic/`. Ajusta variables,
  docs y tests; «Lo que necesita César» pasa a: crear el bucket `hefesto-retiro`, un token de escritura para el nodo
  y uno de solo lectura para la prueba, y la regla de ciclo de vida de 75 días en ESE bucket.
- H6: las alertas `VOLCADO_FALLIDO` y `VOLCADO_BORRADO` se emiten con alertas.sh (IC-08 ya las declara).

# Decisión de César (1-dic, APROBADA): destinatario adicional «prueba-retiro» (OBLIGATORIA)
- La clave age por tenant (`tenants/<id>.age.key.age`) se cifra para `llavero.destinatarios` MÁS la línea única de
  `retiro.destinatarios-prueba` (archivo nuevo en la raíz, solo `age1…`; si no existe o está vacío, el cifrado sigue solo
  con el llavero y `retiro-llavero.sh` avisa `sin_destinatario_prueba` sin fallar).
- `retiro.destinatarios-prueba` NUNCA se usa en `.sops.yaml`, `recuperacion/` ni sops. Tests: (1) con el archivo presente,
  el `.age.key.age` tiene un destinatario más (stub de `age` que registra `-r`/`-R`); (2) `.sops.yaml` y todo
  `recuperacion/` no contienen su pública; (3) un `retiro.destinatarios-prueba` con algo distinto de una línea `age1…`
  hace fallar con `destinatario_prueba_invalido`.
- `make retiro-reenvolver`: re-cifra los `tenants/*.age.key.age` existentes para el conjunto actual de destinatarios.
  Exige la identidad maestra por stdin, se niega a correr si detecta ser un VPS de nube o el Xeon/Contabo
  (`/etc/hefesto/nodo` o `/etc/hefesto/restauracion-desechable` presentes → sale 3), y nunca escribe la identidad a disco.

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
