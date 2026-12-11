# isla-propia-sin-muni-r5: evidencia desde cero de la Tarea 3 (ya commiteada en d77718c) y evidencia remota del PR

Hefesto, zona sensible (despliegue, secretos, CI). Repo `Hefesto-spa/recordatorios`, rama `ci/isla-propia-sin-muni`, worktree `/home/cesar/ai-worktrees/recordatorios-isla`. Es la r5 de isla-propia-sin-muni. **No cambia código**: rehace la evidencia local que la r4 dejó imposible de volver verde y agrega la evidencia remota de CI. Las verificaciones locales las corre el constructor (o el arquitecto en su lugar, porque no hay código que escribir); revisa Claude (Opus) con `ARQUITECTO_CADENA=claude`.

**Por qué la revisión es solo Claude (y no la cadena `copilot,codex,…`):** decisión de César del 10-dic para esta tanda de carriles: «solo Claude Opus + modelos baratos». Crítica con `ARQ_CRITICOS=opus` y revisión con `ARQUITECTO_CADENA=claude`; nada de Copilot, Codex, Gemini, MiniMax ni DeepSeek. Como es zona sensible, el APROBADO de Opus **no** habilita el merge: el PR queda abierto con la CI en verde, pendiente de la confirmación de otra casa, que decide César.

## Datos de cliente: no

## Por qué hay r5 (10-dic)

`revisar isla-propia-sin-muni-r4` sale 1 con BLOQUEO (`../isla-propia-sin-muni-r4/bloqueo.md`). Ese bloqueo cita la compuerta de entrega, que devolvió CAMBIOS en la `revision-1.md` de la r4. Hubo dos motivos, los dos de evidencia y no de código:

1. **Comando 4b mal transcrito.** El primer 4b de la r4 nombró `tests/Feature/GeneradorRenombaIdentidadDockerTest.php` (falta la «r»), y Pest sale 2. La regla 3 de la compuerta exige que el último bloque rojo=0 de cada par (tarea, cmd) salga con 0. Ese par nunca puede salir con 0, así que la evidencia de la r4 no se puede volver verde. Medido hoy: `ls tests/Feature/GeneradorRenombraIdentidadDockerTest.php` existe; el nombre con la errata no existe.
2. **El 4b literal exige `✓` en los cinco casos.** Sin `.env` en el worktree, cada test que arranca la app emite el warning `file_get_contents(/home/cesar/ai-worktrees/recordatorios-isla/.env): Failed to open stream` (`../isla-propia-sin-muni-r4/verificacion.txt:114-245`), y Pest lo marca con `!`. Escribir `.env` está bloqueado por `deny` de `~/.claude/settings.json` y por el hook `guard-env-archivos.sh`, y no se va a rodear. Los casos **pasan** (cero `FAILED`, pest exit 0): el `!` es el aviso del `.env` ausente, no una falla. En GitHub el CI hace `cp .env.example .env` (`.github/workflows/ci.yml:109` y `:242`), así que allí salen con `✓`.

La evidencia es de solo anexar y está ligada al slug. Por eso la salida es este slug nuevo, con evidencia desde cero y un 4b que se pueda cumplir en el worktree.

## Diagnóstico (medido hoy, 10-dic, HEAD `d77718c`, árbol limpio)

- `git rev-list --left-right --count hefesto/develop...HEAD` → `0 3`: la rama está al día con develop y trae 3 commits: `aa37b38` (Tarea 1), `8a94c75` (Tarea 2) y `d77718c` (Tarea 3 de la r4).
- `git status --short --untracked-files=all` → vacío.
- La Tarea 3 de la r4 está en el árbol:
  - `docker-compose.prod.yml:64` y `:107` → `- DB_ROOT_PASSWORD=` (app y worker);
  - `:132` → `MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:?…}` (db);
  - `.github/workflows/imagen.yml:38` → `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7`;
  - `tests/Guardrails/SinInfraestructuraMunicipalTest.php:97` → caso «package-lock.json no trae paquetes ni infraestructura municipal».
- Los cinco casos nuevos de la r4 existen:
  - `tests/Feature/ComposeDeIslaTest.php:125` (app y worker no reciben la clave root…);
  - `tests/Feature/ComposeDeIslaTest.php:144` (el README dice que solo db recibe la clave root);
  - `tests/Feature/WorkflowDeDespliegueTest.php:160` (toda acción de imagen.yml está fijada por commit);
  - `tests/Feature/WorkflowDeDespliegueTest.php:168` (el checkout de imagen.yml está fijado por commit y no guarda credenciales);
  - `tests/Guardrails/SinInfraestructuraMunicipalTest.php:97`.
- El **rojo** de esos cinco casos ya quedó registrado en la r4, antes del código: `../isla-propia-sin-muni-r4/verificacion.txt`, bloque `tarea=3 rojo=1`, `exit=1`, donde los cinco aparecen como FAILED. La r5 no puede rehacer ese rojo sin revertir código, y revertir está fuera de alcance. Por eso la r5 hace solo la **regresión verde**, y el revisor contrasta el rojo con la evidencia de la r4.
- La base sellada de la r5 es `8a94c75`, la misma de la r4. Así, el diff que revisa el arquitecto es exactamente el commit `d77718c` de la Tarea 3. `sellar` toma como base el HEAD del worktree en el momento de sellar. Por eso el arquitecto sella con el HEAD suelto en `8a94c75` (`git switch --detach 8a94c75`, sin tocar el árbol ni las ramas) y vuelve **enseguida** a la rama (paso 0). Si la crítica de este plan lee el árbol durante ese sellado, verá el código anterior a la Tarea 3: eso es la base, no el estado de entrega.
- Upstream de la rama, medido hoy: `branch.ci/isla-propia-sin-muni.remote=origin` y `branch.ci/isla-propia-sin-muni.merge=refs/heads/develop`. Un `git push` sin refspec podría apuntar a `develop`. Por eso el push se hace solo con el refspec explícito de la Tarea final.
- Jobs del workflow `CI` en un PR a develop (`.github/workflows/ci.yml:10-11` dispara en `pull_request` a `develop`; ningún job tiene `if:` a nivel de job):
  - `Pint + Pest` (`:19`), que incluye PHPStan;
  - `Trivy (vulnerabilidades)` (`:128`);
  - `Playwright E2E` (`:159`);
  - `Secretos (gitleaks)` (`:348`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** La r5 no cambia código: solo rehace la evidencia de una configuración de despliegue y de unos tests de contrato que ya están commiteados.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/recordatorios-isla`. Usa rutas absolutas o `env -C`; no uses `cd`. `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **No se edita ningún archivo versionado.** Si un comando falla, escribe `.superpowers/minimax/isla-propia-sin-muni-r5/bloqueo.md` con el comando y la salida, y PARA. No hay commit en esta r5, salvo que el arquitecto lo pida en un plan nuevo.
- Todo comando de verificación se corre con `bash $S/verificar.sh isla-propia-sin-muni-r5 <N|final> '<comando>'`, en primer plano, literal y en el orden del plan. No hay `--rojo` en esta r5 (ver Diagnóstico: el rojo está en la evidencia de la r4).
- Si `verificacion.txt` tiene un `inicio` sin su `fin`, no lo toques: escribe `bloqueo.md` y PARA.
- Prohibido:
  - docker y podman;
  - push, PR y red;
  - editar `.env`, `.githooks` o `composer.*`;
  - `--no-verify`, `core.hooksPath` y `*_OMITIR`;
  - subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`;
  - editar, mover o borrar `verificacion.txt` (también los de otros slugs);
  - `git reset`, `git checkout -- …` y `git stash`;
  - traer cualquier cosa de repos municipales.
- Si un test es contradictorio o un resultado difiere del plan: `bloqueo.md` con la salida, y PARA.

## Paso 0 (arquitecto, antes de cualquier verificación)

1. `bash /home/cesar/Dev/scripts/sesion estado /home/cesar/ai-worktrees/recordatorios-isla`.
   - Si hay un marcador ajeno de hoy y `ps -p <PID>` lo da vivo: no se toca nada, se escribe `bloqueo.md` y se PARA.
   - Si el marcador ajeno es viejo o su PID está muerto: antes de cualquier `switch`, mirar `git -C … log --oneline -5` y `git -C … status`.
   - Si no hay marcador ajeno vivo: `sesion tomar /home/cesar/ai-worktrees/recordatorios-isla "r5 evidencia + PR"`.
   - Al cerrar: `sesion soltar /home/cesar/ai-worktrees/recordatorios-isla`.
2. `git -C /home/cesar/ai-worktrees/recordatorios-isla switch ci/isla-propia-sin-muni && test "$(git -C /home/cesar/ai-worktrees/recordatorios-isla rev-parse HEAD)" = d77718cfe8fd0623887c0baa4b8e595a68c66a0a` → exit 0.
3. `git -C /home/cesar/ai-worktrees/recordatorios-isla fetch hefesto develop && test "$(git -C /home/cesar/ai-worktrees/recordatorios-isla rev-list --count HEAD..hefesto/develop)" -eq 0` → exit 0.
   - Si da distinto de 0, el arquitecto escribe `bloqueo.md`: la rama necesita un merge de develop en un rN.
   - El constructor no hace red: usa el `hefesto/develop` que dejó este fetch.
4. Con los pasos 1 a 3 en verde, el arquitecto escribe `git rev-parse HEAD > .superpowers/minimax/isla-propia-sin-muni-r5/paso0.ok`.
   - Antes del primer `verificar.sh`, y **fuera** de `verificar.sh`, el constructor comprueba `test "$(cat …/paso0.ok)" = "$(git rev-parse HEAD)" && test "$(git rev-parse HEAD)" = d77718cfe8fd0623887c0baa4b8e595a68c66a0a`.
   - Si falla, escribe `bloqueo.md` y PARA, sin correr nada en `verificar.sh`.

- El constructor **no** usa `git switch` ni `git checkout`.
- Si encuentra el HEAD suelto o en otro commit, el paso 1 de la Tarea 1 sale 1: escribe `bloqueo.md` y PARA.

## Tarea 1 — Regresión local de la Tarea 3 de la r4 (sin cambios de código)

**Pasos**
1. Estado del árbol (sin `--rojo`), literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r5 1 'test "$(git rev-parse HEAD)" = "$(git rev-parse d77718c)" && test -z "$(git status --porcelain --untracked-files=all)"'` → exit 0.
2. Suite focal de despliegue: los 14 archivos de la r4, con el nombre corregido `GeneradorRenombraIdentidadDockerTest.php`. El comando pasa si se cumplen tres condiciones: Pest sale 0, no hay ninguna línea `FAILED` ni `N failed`, y cada uno de los cinco casos nuevos aparece en una línea de resultado que empieza con `✓` o con `!`. Un `!` solo se acepta si su causa es exactamente el warning del `.env` ausente (`→ file_get_contents(…/.env): Failed to open stream`). El comando además exige que ninguna otra línea `!` del archivo tenga otra causa, que no aparezcan `risky`, `skipped`, `incomplete` ni `todo`, y que el resumen diga `N passed`. Literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r5 1 'set -o pipefail; env COLUMNS=1000 APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura recordatorios-isla -- ./vendor/bin/pest --colors=never tests/Feature/ComposeDeIslaTest.php tests/Guardrails/SinInfraestructuraMunicipalTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/RedisDeProduccionTest.php tests/Unit/DockerComposeDesarrolloTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/EspacioDeNombresDockerTest.php tests/Feature/GeneradorRenombraIdentidadDockerTest.php tests/Feature/PuertosDeProduccionTest.php tests/Unit/OctaneServerConfigTest.php tests/Feature/CandadosDelEcosistemaTest.php tests/Guardrails/SinReferenciasMunicipalesInternasTest.php > .superpowers/minimax/isla-propia-sin-muni-r5/focal.txt 2>&1; rc=$?; cat .superpowers/minimax/isla-propia-sin-muni-r5/focal.txt; test $rc -eq 0 || exit 1; ! grep -qE "FAILED|[0-9]+ failed" .superpowers/minimax/isla-propia-sin-muni-r5/focal.txt || exit 1; ! grep -qiE "risky|[0-9]+ (skipped|incomplete|todo)" .superpowers/minimax/isla-propia-sin-muni-r5/focal.txt || exit 1; grep -qE "[0-9]+ passed" .superpowers/minimax/isla-propia-sin-muni-r5/focal.txt || exit 1; test -z "$(grep -E "^\s*!\s" .superpowers/minimax/isla-propia-sin-muni-r5/focal.txt | grep -vF "/.env): Failed to open stream")" || exit 1; for t in "app y worker no reciben la clave root" "el README dice que solo db recibe la clave root" "toda acción de imagen.yml está fijada por commit" "el checkout de imagen.yml está fijado por commit" "package-lock.json no trae paquetes"; do grep -qE "^\s*(✓\s+it ${t}|!\s+it ${t}.*→ file_get_contents\([^)]*/\.env\): Failed to open stream)" .superpowers/minimax/isla-propia-sin-muni-r5/focal.txt || { echo "FALTA: ${t}"; exit 1; }; done'` → exit 0.
3. Pint sin modificar nada, literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r5 1 './vendor/bin/pint --test tests/Feature/ComposeDeIslaTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Guardrails/SinInfraestructuraMunicipalTest.php'` → exit 0.
4. actionlint, literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r5 1 'actionlint .github/workflows/*.yml'` → exit 0.
5. Contrato textual del compose, literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r5 1 'test "$(grep -cxE "[[:space:]]*- DB_ROOT_PASSWORD=" docker-compose.prod.yml)" -eq 2 && test "$(grep -B1 -xE "[[:space:]]*- DB_ROOT_PASSWORD=" docker-compose.prod.yml | grep -c "#.*env_file")" -eq 2 && grep -qF "actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1" .github/workflows/imagen.yml'` → exit 0.
6. El rojo de la r4 sigue intacto en su evidencia, que es idéntica a su espejo. El bloque rojo=1 de la Tarea 3 es único, salió con exit=1, su resumen dice `5 failed` y cada uno de los cinco casos aparece como `FAILED` (la línea `inicio`, que contiene la palabra FAILED dentro de sus grep, no se cuenta). Literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r5 1 'f=.superpowers/minimax/isla-propia-sin-muni-r4/verificacion.txt; e=$HOME/.local/state/minimax-arquitecto/recordatorios-isla-aff8bc75d708/isla-propia-sin-muni-r4/verificacion.espejo; b=.superpowers/minimax/isla-propia-sin-muni-r5/rojo-r4.txt; cmp -s "$f" "$e" || exit 1; test "$(grep -c "^### VERIFICAR inicio tarea=3 rojo=1 " "$f")" -eq 1 || exit 1; awk "/^### VERIFICAR inicio tarea=3 rojo=1 /{b=1; next} /^### VERIFICAR fin tarea=3 rojo=1 /{if(b) print \"FIN \" \$0; b=0} b" "$f" > "$b"; grep -qx "FIN ### VERIFICAR fin tarea=3 rojo=1 exit=1" "$b" || exit 1; grep -qE "Tests:\s+5 failed" "$b" || exit 1; for t in "app y worker no reciben la clave root" "el README dice que solo db recibe la clave root" "toda acción de imagen.yml está fijada por commit" "el checkout de imagen.yml está fijado por commit" "package-lock.json no trae paquetes"; do grep -qE "^\s+FAILED\s+Tests\\\\.+ > it ${t}" "$b" || { echo "FALTA ROJO: ${t}"; exit 1; }; done'` → exit 0 (probado en seco por el arquitecto el 10-dic: sale 0).

**Tests de aceptación** (ya commiteados en `d77718c`; en la r5 son regresión y no se tocan)
- `it('app y worker no reciben la clave root de MariaDB aunque el env_file la traiga')` (`ComposeDeIslaTest.php:125`):
  - en app y en worker, la única entrada `DB_ROOT_PASSWORD…` es `'DB_ROOT_PASSWORD='`;
  - `db.environment.MARIADB_ROOT_PASSWORD` empieza por `${DB_ROOT_PASSWORD:?`;
  - el regex del comentario con `env_file` casa 2 veces.
- `it('el README dice que solo db recibe la clave root')` (`:144`): la línea exacta va entre la última fila de la tabla y «Y las de la aplicación».
- `it('toda acción de imagen.yml está fijada por commit')` (`WorkflowDeDespliegueTest.php:160`): cada `uses` de `jobs.construir.steps` casa con `/^[^@]+@[0-9a-f]{40}$/`.
- `it('el checkout de imagen.yml está fijado por commit y no guarda credenciales')` (`:168`):
  - hay un solo checkout;
  - su `uses` es `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`;
  - `persist-credentials` es `false` (booleano estricto).
- `it('package-lock.json no trae paquetes ni infraestructura municipal')` (`SinInfraestructuraMunicipalTest.php:97`):
  - `package-lock.json` está en la lista de archivos escaneados;
  - no contiene ningún patrón de `patronesDeInfraestructuraMunicipal()` (`str_contains`).
- Regresión: el resto de los casos de los 14 archivos del paso 2 siguen sin FAILED.

**Verificación:** los seis comandos de los pasos 1 a 6, en ese orden, cada uno con exit 0 en `verificacion.txt`.

**Commit:** ninguno. Esta tarea no cambia archivos versionados. `focal.txt` vive en `.superpowers/`, que está ignorado (`.gitignore:61`).

## Tarea final

Local, la corre el constructor, literal y en este orden:
1. `bash $S/verificar.sh isla-propia-sin-muni-r5 final 'red-team-fuzzer --base hefesto/develop .'` → exit 0.
2. `bash $S/verificar.sh isla-propia-sin-muni-r5 final 'universal-pattern-detector --with-semgrep --base hefesto/develop .'` → exit 0.
3. `bash $S/verificar.sh isla-propia-sin-muni-r5 final 'test -z "$(git status --short --untracked-files=all)" && test "$(git rev-parse HEAD)" = d77718cfe8fd0623887c0baa4b8e595a68c66a0a'` → exit 0. La ausencia de patrones municipales ya la prueba el guardrail `SinInfraestructuraMunicipalTest.php` del paso 2 de la Tarea 1, que tiene la lista completa de patrones (`:20-32`) y de exclusiones (`:37-44`). Aquí no se duplica con un `git grep` parcial.

PHPStan nivel 8 y la suite Pest completa no se corren en local: van en GitHub (la CI del PR, ver abajo), según la sección «Suites en GitHub» de la skill.

Remota, la corre **el arquitecto, no el constructor**, con la cuenta `buguenocesar92` (la activa por defecto; Hefesto-spa la ve), en este orden:
Orden y alcance: el push y el PR **en borrador** (pasos 5 y 6) son el paso «Suites en GitHub» de la skill, que necesita el commit publicado para que corra la CI. No son la publicación del brief. La publicación (`gh pr ready`, paso 8) solo ocurre después del APROBADO.
4. Comprobación del pin (solo lectura): `s=$(gh api repos/actions/checkout/compare/3d3c42e5aac5ba805825da76410c181273ba90b1...v7 --jq .status); test "$s" = identical || test "$s" = ahead`. Así el pin queda en la línea de v7 aunque la etiqueta mayor se haya movido. Si falla, no se hace push y el pin se corrige en un rN.
4b. Antes del push, `git -C … ls-remote hefesto refs/heads/ci/isla-propia-sin-muni` y `gh pr list -R Hefesto-spa/recordatorios --head ci/isla-propia-sin-muni --state all --json number,state,isDraft`.
   - Si la rama remota existe con un SHA que no es ancestro de `d77718c` (`git merge-base --is-ancestor`), se escribe `bloqueo.md`. Nunca force-push.
   - Si ya hay un PR abierto, se reutiliza con `gh pr edit <n> -R Hefesto-spa/recordatorios --body-file …` y no se crea otro.
   Autorización para publicar: el brief de carriles de César del 10-dic (`/tmp/claude-1000/s/077576683779/scratchpad/brief-carril.md`, sección «Publicar»: Hefesto-spa → push + PR a develop + CI). La línea del `CLAUDE.md` del repo «Repo **solo local**: sin remoto, sin push» (`CLAUDE.md:38`) está obsoleta: el repo ya tiene el remoto `hefesto` y los PR #34 y #38. Corregirla queda fuera de alcance.
5. Push con refspec explícito (prohibido `git push` sin refspec): `git -C /home/cesar/ai-worktrees/recordatorios-isla push hefesto refs/heads/ci/isla-propia-sin-muni:refs/heads/ci/isla-propia-sin-muni`.
6. PR en borrador. El arquitecto escribe `.superpowers/minimax/isla-propia-sin-muni-r5/pr.md`: qué cambia (isla propia en Contabo sin runner, entidad hefesto, clave root solo en db, checkout fijado por commit), la evidencia y que es zona sensible sin merge. La evidencia va resumida: comandos y códigos de salida, sin pegar `focal.txt` ni `verificacion.txt`. Antes de crear el PR: `! grep -niE 'graneros|vps-municipal|GH_PAT_MUNI|secretos-graneros|muni-graneros/|laravel-muni-|Muni\\|/home/|\.local/state' .superpowers/minimax/isla-propia-sin-muni-r5/pr.md` → exit 0. Luego, literal: `gh pr create -R Hefesto-spa/recordatorios --base develop --head ci/isla-propia-sin-muni --draft --title "ci(despliegue): isla propia en Contabo sin infraestructura municipal" --body-file .superpowers/minimax/isla-propia-sin-muni-r5/pr.md`.
7a. Esperar la CI **fuera de la evidencia**, en segundo plano: `bash $S/ci-github.sh --repo Hefesto-spa/recordatorios --sha "$(git -C /home/cesar/ai-worktrees/recordatorios-isla rev-parse HEAD)" --timeout 3600`. Hasta que 7a termine, no se corre 7b: así un corte por tiempo no deja un `inicio` sin `fin` en `verificacion.txt`.
7b. Evidencia remota. Se corre **solo si 7a salió con 0**. Si 7a sale con cualquier otro código (1 check no verde, 2 API, 4 sin checks, 124 tiempo), no se corre 7b: se escribe `bloqueo.md` con la salida de 7a y se PARA. Criterio de 7b: todos los checks del SHA verdes (`rc=0` de `ci-github.sh`, incluidos los checks ajenos al workflow) **y** los cuatro jobs en `success`. Si `Trivy (vulnerabilidades)` sale `failure` (lleva `continue-on-error: true` a nivel de job, `ci.yml:133`), se escribe `bloqueo.md` y no se reinterpreta. Vuelve en un solo sondeo. Literal (exige que los cuatro jobs del workflow `CI` terminen en `success`; `skipped` y `neutral` no cuentan):
   `bash $S/verificar.sh isla-propia-sin-muni-r5 final 'o=.superpowers/minimax/isla-propia-sin-muni-r5/ci.txt; bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/recordatorios --sha "$(git rev-parse HEAD)" --timeout 3600 > "$o" 2>&1; rc=$?; cat "$o"; test $rc -eq 0 || exit 1; for j in "Pint + Pest" "Trivy (vulnerabilidades)" "Playwright E2E" "Secretos (gitleaks)"; do grep -qF "$(printf "success\t%s\t" "$j")" "$o" || { echo "SIN SUCCESS: $j"; exit 1; }; done'` → exit 0.
8. Recién después: `ARQUITECTO_CADENA=claude bash $S/claude-arquitecto.sh revisar isla-propia-sin-muni-r5`. Con APROBADO: se saca el PR de borrador (`gh pr ready`) y queda **abierto, sin merge** (zona sensible).

## Fuera de alcance

- Cambiar código, tests, workflows o el compose. Si la regresión falla, `bloqueo.md` y una r6.
- Crear `.env` en el worktree o rodear el `deny` o el hook que lo impide.
- La entrada de la isla en infra-contabo (dev-71), la release develop→main, el primer despliegue y validar el pin v7 en la primera ejecución de `Imagen` en main.
- El merge del PR: es zona sensible (CI, despliegue, secretos). El PR queda abierto con la CI en verde, pendiente de la confirmación de otra casa.
- La fila `recordatorios-politica` (otro worktree, otra rama).

PLAN_LISTO
