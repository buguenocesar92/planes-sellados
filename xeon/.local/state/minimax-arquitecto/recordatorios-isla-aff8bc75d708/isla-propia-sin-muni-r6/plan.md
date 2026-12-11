# isla-propia-sin-muni-r6: merge de develop, evidencia desde cero de la Tarea 3 (commiteada en d77718c) y evidencia remota del PR

Hefesto, zona sensible (despliegue, secretos, CI). Repo `Hefesto-spa/recordatorios`, rama `ci/isla-propia-sin-muni`, worktree `/home/cesar/ai-worktrees/recordatorios-isla`. Es la r6 de isla-propia-sin-muni (la r5 se bloqueó en su paso 0 porque develop avanzó). **No cambia código**: rehace la evidencia local que la r4 dejó imposible de volver verde y agrega la evidencia remota de CI. Las verificaciones locales las corre el constructor (o el arquitecto en su lugar, porque no hay código que escribir); revisa Claude (Opus) con `ARQUITECTO_CADENA=claude`.

**Por qué la revisión es solo Claude (y no la cadena `copilot,codex,…`):** decisión de César del 10-dic para esta tanda de carriles: «solo Claude Opus + modelos baratos». Crítica con `ARQ_CRITICOS=opus` y revisión con `ARQUITECTO_CADENA=claude`; nada de Copilot, Codex, Gemini, MiniMax ni DeepSeek. Como es zona sensible, el APROBADO de Opus **no** habilita el merge: el PR queda abierto con la CI en verde, pendiente de la confirmación de otra casa, que decide César.

## Por qué hay r6 (10-dic, autorizada por César)

La r5 no se selló: su paso 0.3 falló (`../isla-propia-sin-muni-r5/bloqueo.md`). `hefesto/develop` avanzó con el PR #40
(`303f4d4 fix(deps): sube laravel 13.46 y guzzle 8.7 por los avisos de seguridad`, solo `composer.lock`) y la rama quedó
2 commits detrás. César autorizó la r6: merge normal de develop en la rama, `composer install` y rehacer la evidencia con
el HEAD nuevo. El arquitecto ya hizo el merge (`7ee7560`, sin conflictos, solo `composer.lock`) y `composer install`
(exit 0, árbol limpio después). La r6 hereda de la r5 los motivos de evidencia (errata del 4b de la r4 y el `!` por el
`.env` ausente), que siguen valiendo:

1. **Comando 4b mal transcrito en la r4** (`GeneradorRenombaIdentidadDockerTest.php`, sin la «r»): ese par nunca sale 0.
2. **El 4b literal de la r4 exige `✓`**: sin `.env` en el worktree Pest marca con `!` los casos que arrancan la app.
   Escribir `.env` está bloqueado (`deny` y hook `guard-env-archivos.sh`) y no se rodea. En GitHub el CI hace
   `cp .env.example .env` (`.github/workflows/ci.yml:109` y `:242`).

**Espejo perdido.** El 10-dic ~16:53 se borraron carpetas de `~/.local/state/minimax-arquitecto/`, entre ellas
`recordatorios-isla-aff8bc75d708/` con el `verificacion.espejo` de la r4. El paso 6 de la r5 comparaba contra ese espejo
(ensayado en seco el 10-dic: `cmp` salió 0). El `verificacion.txt` de la r4 tiene mtime 8-dic 06:55, anterior a ese ensayo,
así que no cambió después. La r6 lo ancla por su sha256, medido hoy:
`8cf7b40c3dead0a88baffd5df8959818b86060aff969b86d0c41eedb762aafc7`.

## Datos de cliente: no

## Diagnóstico (medido hoy, 10-dic, HEAD `7ee7560`, árbol limpio)

- `git rev-list --left-right --count HEAD...hefesto/develop` → `4 0`: la rama está al día con develop y trae
  `aa37b38` (Tarea 1), `8a94c75` (Tarea 2), `d77718c` (Tarea 3 de la r4) y el merge `7ee7560`.
- `git diff --stat d77718c 7ee7560` → solo `composer.lock` (el contenido de `303f4d4`, ya revisado y fusionado en develop
  por el PR #40).
- `git status --short --untracked-files=all` → vacío (también tras `composer install`).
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
- El **rojo** de esos cinco casos ya quedó registrado en la r4, antes del código: `../isla-propia-sin-muni-r4/verificacion.txt`, bloque `tarea=3 rojo=1`, `exit=1`, donde los cinco aparecen como FAILED. La r6 no puede rehacer ese rojo sin revertir código, y revertir está fuera de alcance. Por eso la r6 hace solo la **regresión verde**, y el revisor contrasta el rojo con la evidencia de la r4.
- (Ronda 8, K2: la base vigente es `b0604faeefb3b219b119b4ff63d99fdedf989b94`, ver J5 y el Paso 0; el resto de este punto es historial.) La base sellada de la r6 era `8a94c75`, la misma de la r4 y la r5. El diff que revisa el arquitecto es el commit `d77718c` de la Tarea 3 **más** el merge `7ee7560`, que solo trae `composer.lock` de develop (no es código de esta rama; se revisó en el PR #40). `sellar` toma como base el HEAD del worktree al sellar, así que el arquitecto sella con el HEAD suelto en `8a94c75` (`git switch --detach 8a94c75`, sin tocar ramas) y vuelve **enseguida** a la rama (paso 0). Si la crítica lee el árbol durante ese sellado, verá el código anterior a la Tarea 3: eso es la base, no el estado de entrega.
- Upstream de la rama, medido: `branch.ci/isla-propia-sin-muni.remote=origin` y `branch.ci/isla-propia-sin-muni.merge=refs/heads/develop`. Un `git push` sin refspec podría apuntar a `develop`. Por eso el push se hace solo con el refspec explícito de la Tarea final.
- Jobs del workflow `CI` en un PR a develop (`.github/workflows/ci.yml:10-11` dispara en `pull_request` a `develop`; ningún job tiene `if:` a nivel de job):
  - `Pint + Pest` (`:19`), que incluye PHPStan;
  - `Trivy (vulnerabilidades)` (`:128`);
  - `Playwright E2E` (`:159`);
  - `Secretos (gitleaks)` (`:348`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** La r6 no cambia código (el merge de develop solo trae `composer.lock`): solo rehace la evidencia de una configuración de despliegue y de unos tests de contrato que ya están commiteados.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/recordatorios-isla`. Usa rutas absolutas o `env -C`; no uses `cd`. `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **No se edita ningún archivo versionado.** Si un comando falla, escribe `.superpowers/minimax/isla-propia-sin-muni-r6/bloqueo.md` con el comando y la salida, y PARA. No hay commit en esta r6, salvo que el arquitecto lo pida en un plan nuevo.
- Todo comando de verificación se corre con `bash $S/verificar.sh isla-propia-sin-muni-r6 <N|final> '<comando>'`, en primer plano, literal y en el orden del plan. No hay `--rojo` en esta r6 (ver Diagnóstico: el rojo está en la evidencia de la r4).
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
   - Si el marcador ajeno es viejo o su PID está muerto: antes de cualquier `switch`, mirar `git -C /home/cesar/ai-worktrees/recordatorios-isla log --oneline -5` y `git -C /home/cesar/ai-worktrees/recordatorios-isla status`.
   - Si no hay marcador ajeno vivo: `sesion tomar /home/cesar/ai-worktrees/recordatorios-isla "r6 evidencia + PR"`.
   - Al cerrar: `sesion soltar /home/cesar/ai-worktrees/recordatorios-isla`.
2. `git -C /home/cesar/ai-worktrees/recordatorios-isla switch ci/isla-propia-sin-muni && test "$(git -C /home/cesar/ai-worktrees/recordatorios-isla rev-parse HEAD)" = 7ee75609f00736167998ce53fbef18dafff61210` → exit 0.
3. `git -C /home/cesar/ai-worktrees/recordatorios-isla fetch hefesto develop && test "$(git -C /home/cesar/ai-worktrees/recordatorios-isla rev-list --count HEAD..hefesto/develop)" -eq 0` → exit 0.
   - Si da distinto de 0, el arquitecto escribe `bloqueo.md`: la rama necesita un merge de develop en un rN.
   - El constructor no hace red: usa el `hefesto/develop` que dejó este fetch.
4. Con los pasos 1 a 3 en verde, el arquitecto escribe `git -C /home/cesar/ai-worktrees/recordatorios-isla rev-parse HEAD > /home/cesar/ai-worktrees/recordatorios-isla/.superpowers/minimax/isla-propia-sin-muni-r6/paso0.ok`.
   - Antes del primer `verificar.sh`, y **fuera** de `verificar.sh`, el constructor comprueba `test "$(cat /home/cesar/ai-worktrees/recordatorios-isla/.superpowers/minimax/isla-propia-sin-muni-r6/paso0.ok)" = "$(git rev-parse HEAD)" && test "$(git rev-parse HEAD)" = 7ee75609f00736167998ce53fbef18dafff61210`.
   - Si falla, escribe `bloqueo.md` y PARA, sin correr nada en `verificar.sh`.

- El constructor **no** usa `git switch` ni `git checkout`.
- Si encuentra el HEAD suelto o en otro commit, el paso 1 de la Tarea 1 sale 1: escribe `bloqueo.md` y PARA.

## Tarea 1 — Regresión local de la Tarea 3 de la r4 (sin cambios de código)

**Pasos**
1. Estado del árbol (sin `--rojo`), literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r6 1 'test "$(git rev-parse HEAD)" = 7ee75609f00736167998ce53fbef18dafff61210 && test -z "$(git status --porcelain --untracked-files=all)"'` → exit 0.
2. Suite focal de despliegue: los 14 archivos de la r4, con el nombre corregido `GeneradorRenombraIdentidadDockerTest.php`. El comando pasa si se cumplen tres condiciones: Pest sale 0, no hay ninguna línea `FAILED` ni `N failed`, y cada uno de los cinco casos nuevos aparece en una línea de resultado que empieza con `✓` o con `!`. Un `!` solo se acepta si su causa es exactamente el warning del `.env` ausente (`→ file_get_contents(…/.env): Failed to open stream`). El comando además exige que ninguna otra línea `!` del archivo tenga otra causa, que no aparezcan `risky`, `skipped`, `incomplete` ni `todo`, y que el resumen diga `N passed`. Literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r6 1 'set -o pipefail; env COLUMNS=1000 APP_KEY="base64:$(openssl rand -base64 32)" ~/bin/carga-segura recordatorios-isla -- ./vendor/bin/pest --colors=never tests/Feature/ComposeDeIslaTest.php tests/Guardrails/SinInfraestructuraMunicipalTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/RedisDeProduccionTest.php tests/Unit/DockerComposeDesarrolloTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/EspacioDeNombresDockerTest.php tests/Feature/GeneradorRenombraIdentidadDockerTest.php tests/Feature/PuertosDeProduccionTest.php tests/Unit/OctaneServerConfigTest.php tests/Feature/CandadosDelEcosistemaTest.php tests/Guardrails/SinReferenciasMunicipalesInternasTest.php > .superpowers/minimax/isla-propia-sin-muni-r6/focal.txt 2>&1; rc=$?; cat .superpowers/minimax/isla-propia-sin-muni-r6/focal.txt; test $rc -eq 0 || exit 1; ! grep -qE "FAILED|[0-9]+ failed" .superpowers/minimax/isla-propia-sin-muni-r6/focal.txt || exit 1; ! grep -qiE "risky|[0-9]+ (skipped|incomplete|todo)" .superpowers/minimax/isla-propia-sin-muni-r6/focal.txt || exit 1; grep -qE "[0-9]+ passed" .superpowers/minimax/isla-propia-sin-muni-r6/focal.txt || exit 1; test -z "$(grep -E "^\s*!\s" .superpowers/minimax/isla-propia-sin-muni-r6/focal.txt | grep -vF "/.env): Failed to open stream")" || exit 1; for t in "app y worker no reciben la clave root" "el README dice que solo db recibe la clave root" "toda acción de imagen.yml está fijada por commit" "el checkout de imagen.yml está fijado por commit" "package-lock.json no trae paquetes"; do grep -qE "^\s*(✓\s+it ${t}|!\s+it ${t}.*→ file_get_contents\([^)]*/\.env\): Failed to open stream)" .superpowers/minimax/isla-propia-sin-muni-r6/focal.txt || { echo "FALTA: ${t}"; exit 1; }; done'` → exit 0.
3. Pint sin modificar nada, literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r6 1 './vendor/bin/pint --test tests/Feature/ComposeDeIslaTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Guardrails/SinInfraestructuraMunicipalTest.php'` → exit 0.
4. actionlint, literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r6 1 'actionlint .github/workflows/*.yml'` → exit 0.
5. Contrato textual del compose, literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r6 1 'test "$(grep -cxE "[[:space:]]*- DB_ROOT_PASSWORD=" docker-compose.prod.yml)" -eq 2 && test "$(grep -B1 -xE "[[:space:]]*- DB_ROOT_PASSWORD=" docker-compose.prod.yml | grep -c "#.*env_file")" -eq 2 && grep -qF "actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1" .github/workflows/imagen.yml'` → exit 0.
6. El rojo de la r4 sigue intacto en su evidencia, cuyo sha256 es el anclado en «Por qué hay r6». El bloque rojo=1 de la Tarea 3 es único, salió con exit=1, su resumen dice `5 failed` y cada uno de los cinco casos aparece como `FAILED` (la línea `inicio`, que contiene la palabra FAILED dentro de sus grep, no se cuenta). Literal:
   `bash $S/verificar.sh isla-propia-sin-muni-r6 1 'f=.superpowers/minimax/isla-propia-sin-muni-r4/verificacion.txt; b=.superpowers/minimax/isla-propia-sin-muni-r6/rojo-r4.txt; test "$(stat -c %Y "$f")" -le "$(date -d 2026-12-08T06:56:00-03:00 +%s)" || exit 1; test "$(sha256sum "$f" | cut -c1-64)" = 8cf7b40c3dead0a88baffd5df8959818b86060aff969b86d0c41eedb762aafc7 || exit 1; test "$(grep -c "^### VERIFICAR inicio tarea=3 rojo=1 " "$f")" -eq 1 || exit 1; awk "/^### VERIFICAR inicio tarea=3 rojo=1 /{b=1; next} /^### VERIFICAR fin tarea=3 rojo=1 /{if(b) print \"FIN \" \$0; b=0} b" "$f" > "$b"; grep -qx "FIN ### VERIFICAR fin tarea=3 rojo=1 exit=1" "$b" || exit 1; grep -qE "Tests:\s+5 failed" "$b" || exit 1; for t in "app y worker no reciben la clave root" "el README dice que solo db recibe la clave root" "toda acción de imagen.yml está fijada por commit" "el checkout de imagen.yml está fijado por commit" "package-lock.json no trae paquetes"; do grep -qE "^\s+FAILED\s+Tests\\\\.+ > it ${t}" "$b" || { echo "FALTA ROJO: ${t}"; exit 1; }; done'` → exit 0 (la variante con `cmp` contra el espejo se probó en seco el 10-dic y salió 0; el espejo se perdió y la r6 ancla el sha256).

**Tests de aceptación** (ya commiteados en `d77718c`; en la r6 son regresión y no se tocan)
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
1. `bash $S/verificar.sh isla-propia-sin-muni-r6 final 'red-team-fuzzer --base hefesto/develop .'` → exit 0.
2. `bash $S/verificar.sh isla-propia-sin-muni-r6 final 'universal-pattern-detector --with-semgrep --base hefesto/develop .'` → exit 0.
3. `bash $S/verificar.sh isla-propia-sin-muni-r6 final 'test -z "$(git status --short --untracked-files=all)" && test "$(git rev-parse HEAD)" = 7ee75609f00736167998ce53fbef18dafff61210'` → exit 0. La ausencia de patrones municipales ya la prueba el guardrail `SinInfraestructuraMunicipalTest.php` del paso 2 de la Tarea 1, que tiene la lista completa de patrones (`:20-32`) y de exclusiones (`:37-44`). Aquí no se duplica con un `git grep` parcial.

PHPStan nivel 8 y la suite Pest completa no se corren en local: van en GitHub (la CI del PR, ver abajo), según la sección «Suites en GitHub» de la skill.

Remota, la corre **el arquitecto, no el constructor**, con la cuenta `buguenocesar92` (la activa por defecto; Hefesto-spa la ve), en este orden:
Orden y alcance: el push y el PR **en borrador** (pasos 5 y 6) son el paso «Suites en GitHub» de la skill, que necesita el commit publicado para que corra la CI. No son la publicación del brief. La publicación (`gh pr ready`, paso 8) solo ocurre después del APROBADO.
4. Comprobación del pin (solo lectura; ronda 7, J1): `gh api --paginate repos/actions/checkout/tags --jq '.[] | select(.name|test("^v7(\\.|$)")) | .commit.sha' | grep -qx 3d3c42e5aac5ba805825da76410c181273ba90b1`. El pin debe ser el commit de alguna etiqueta `v7.*` (medido el 10-dic: `v7.0.1` y `v7`). Si falla, no se hace push y el pin se corrige en un rN.
4b. Antes del push, `git -C /home/cesar/ai-worktrees/recordatorios-isla ls-remote hefesto refs/heads/ci/isla-propia-sin-muni` y `gh pr list -R Hefesto-spa/recordatorios --head ci/isla-propia-sin-muni --state all --json number,state,isDraft`.
   - Si la rama remota existe con un SHA que no es ancestro de `7ee7560` (`git merge-base --is-ancestor`), se escribe `bloqueo.md`. Nunca force-push.
   - Si ya hay un PR abierto, se reutiliza con `gh pr edit <n> -R Hefesto-spa/recordatorios --body-file /home/cesar/ai-worktrees/recordatorios-isla/.superpowers/minimax/isla-propia-sin-muni-r6/pr.md` y no se crea otro.
   Autorización para publicar: la de J4 (`CLAUDE.md` global, paso 4 del flujo único). La línea del `CLAUDE.md` del repo «Repo **solo local**: sin remoto, sin push» (`CLAUDE.md:38`) está obsoleta: el repo ya tiene el remoto `hefesto` y los PR #34 y #38. Corregirla queda fuera de alcance.
5. Push con refspec explícito (prohibido `git push` sin refspec): `git -C /home/cesar/ai-worktrees/recordatorios-isla push hefesto refs/heads/ci/isla-propia-sin-muni:refs/heads/ci/isla-propia-sin-muni`.
6. PR en borrador. El arquitecto escribe `.superpowers/minimax/isla-propia-sin-muni-r6/pr.md`: qué cambia (isla propia en Contabo sin runner, entidad hefesto, clave root solo en db, checkout fijado por commit), la evidencia y que es zona sensible sin merge. La evidencia va resumida: comandos y códigos de salida, sin pegar `focal.txt` ni `verificacion.txt`. Antes de crear el PR: `! grep -niE 'graneros|vps-municipal|GH_PAT_MUNI|secretos-graneros|muni-graneros/|laravel-muni-|Muni\\|/home/|\.local/state' .superpowers/minimax/isla-propia-sin-muni-r6/pr.md` → exit 0. Luego, literal: `gh pr create -R Hefesto-spa/recordatorios --base develop --head ci/isla-propia-sin-muni --draft --title "ci(despliegue): isla propia en Contabo sin infraestructura municipal" --body-file .superpowers/minimax/isla-propia-sin-muni-r6/pr.md`.
7a. Esperar la CI **fuera de la evidencia**, en segundo plano: `bash $S/ci-github.sh --repo Hefesto-spa/recordatorios --sha "$(git -C /home/cesar/ai-worktrees/recordatorios-isla rev-parse HEAD)" --timeout 3600`. Hasta que 7a termine, no se corre 7b: así un corte por tiempo no deja un `inicio` sin `fin` en `verificacion.txt`.
7b. Evidencia remota. Se corre **solo si 7a salió con 0**. Si 7a sale con cualquier otro código (1 check no verde, 2 API, 4 sin checks, 124 tiempo), no se corre 7b: se escribe `bloqueo.md` con la salida de 7a y se PARA. Criterio de 7b: todos los checks del SHA verdes (`rc=0` de `ci-github.sh`, incluidos los checks ajenos al workflow) **y** los cuatro jobs en `success`. Si `Trivy (vulnerabilidades)` sale `failure` (lleva `continue-on-error: true` a nivel de job, `ci.yml:133`), se escribe `bloqueo.md` y no se reinterpreta. Vuelve en un solo sondeo. Literal (exige que los cuatro jobs del workflow `CI` terminen en `success`; `skipped` y `neutral` no cuentan):
   `bash $S/verificar.sh isla-propia-sin-muni-r6 final 'o=.superpowers/minimax/isla-propia-sin-muni-r6/ci.txt; bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/recordatorios --sha "$(git rev-parse HEAD)" --timeout 3600 > "$o" 2>&1; rc=$?; cat "$o"; test $rc -eq 0 || exit 1; for j in "Pint + Pest" "Trivy (vulnerabilidades)" "Playwright E2E" "Secretos (gitleaks)"; do grep -qF "$(printf "success\t%s\t" "$j")" "$o" || { echo "SIN SUCCESS: $j"; exit 1; }; done'` → exit 0.
8. Recién después: `ARQUITECTO_CADENA=claude bash $S/claude-arquitecto.sh revisar isla-propia-sin-muni-r6`. Con APROBADO: se saca el PR de borrador (`gh pr ready`) y queda **abierto, sin merge** (zona sensible).

## Correcciones de la crítica, ronda 7 (Opus, 10-dic, ronda extra autorizada por César) — mandan sobre todo lo anterior

- J1 (**seguridad, cadena de suministro**). `compare …...v7` = `ahead` no prueba v7 (cualquier commit viejo es ancestro).
  El paso 4 de la Tarea final exige que el pin sea el commit de una etiqueta `v7.*` (aplicado). Medido hoy: `v7.0.1` y
  `v7` → `3d3c42e5aac5ba805825da76410c181273ba90b1`. Si no aparece: `bloqueo.md` y sin push.
- J2. Rutas absolutas en todos los comandos que tenían `…` (pasos 0.1, 0.4, 4b) y `paso0.ok` escrito con `git -C` a ruta
  absoluta (aplicado).
- J3 (4b, casos). PR abierto que no es borrador: `gh pr ready <n> -R Hefesto-spa/recordatorios --undo` antes del push.
  PR `MERGED` o `CLOSED` con el mismo head: `bloqueo.md` y PARA. Rama remota ya en `7ee7560`: sin push; la CI se espera
  sobre ese SHA.
- J4 (autorización del push previo). La autoridad es el `CLAUDE.md` global, paso 4 del flujo único («PHPStan nivel 8 y
  las suites completas … en GitHub, con `ci-github.sh` sobre el commit publicado»), no el brief de carriles. `pr.md` y el
  reporte dicen que el push y el PR borrador se adelantan al APROBADO solo para correr la CI.
- J5 (**alcance de la revisión**). Ningún `revision-*.md` de r1-r4 dio APROBADO sobre `aa37b38` y `8a94c75` (Tareas 1 y
  2; r2, r3 y r4 terminan en `bloqueo.md`), y el PR los publica. La base sellada pasa de `8a94c75` al merge-base con
  `hefesto/develop`, `b0604faeefb3b219b119b4ff63d99fdedf989b94`: el arquitecto sella con el HEAD suelto en `b0604fa` y la
  revisión ve el diff completo del PR. Esto sustituye lo dicho sobre la base en el Diagnóstico.
- J6. El paso 6 comprueba además que el mtime del `verificacion.txt` de la r4 no pasa del 8-dic 06:56 -03:00 (aplicado).
- J7. Paso 0.2: si `git switch` sale ≠ 0 (rama tomada por otro worktree u otra causa), `bloqueo.md` con la salida y PARA,
  sin `--ignore-other-worktrees`.

## Correcciones de la crítica, ronda 8 (Opus, 10-dic, ronda extra autorizada por César) — mandan sobre todo lo anterior

- K1 (**evidencia de las Tareas 1 y 2**, que el PR publica y la base `b0604fa` hace revisar). Paso 7 nuevo de la Tarea 1,
  con la forma del paso 6. Medido por el arquitecto el 10-dic:
  - `../isla-propia-sin-muni/verificacion.txt` (Tarea 1, r1): sha256 `8eaf1b146f4aa0e2f36691ff49d78c672f21ad795e811bdb406f817ec7a36b1a`,
    mtime `2026-12-06 14:13:06 -0300`. Su bloque `tarea=1 rojo=1` (línea 803) cerró con **`exit=2`, no `exit=1`**: no
    cumple la forma exigida. Hasta que César decida cómo se acepta ese rojo, el paso 7 falla y se escribe `bloqueo.md`.
  - `../isla-propia-sin-muni-r3/verificacion.txt` (Tarea 2, r3): sha256 `467a35a768ff077ec652fdad70e84314ad5d1f85dc43e9c8cfdb0f269aeec2e1`,
    mtime `2026-12-06 15:59:24 -0300`; bloque `tarea=2 rojo=1` único con `exit=1` (línea 18).
  - Se exige el sha256 y el mtime exactos y un único bloque `rojo=1` con `exit=1` por tarea.
  - «Tests de aceptación» agrega los casos de las Tareas 1 y 2, en particular
    `tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php:98` y `tests/Feature/DockerComposeDesarrolloTest.php:138`
    (`Process` en arreglo), dentro de los 14 archivos del paso 2.
- K2. El Diagnóstico ya no manda sellar con `8a94c75`. El Paso 0 sella así: `git -C $W switch --detach b0604fa` →
  `sellar` → `git -C $W switch ci/isla-propia-sin-muni` → `test "$(git -C $W rev-parse HEAD)" = 7ee75609…` antes de seguir.
- K3 (**seguridad, cadena de suministro**). El paso 4 de la Tarea final verifica también las tres acciones de Docker
  fijadas en `imagen.yml:47,50,61`, que corren en el job con `packages: write`:
  `gh api --paginate repos/docker/setup-buildx-action/tags --jq '.[] | select(.name=="v4.3.0") | .commit.sha' | grep -qx <sha de :47>`,
  y lo mismo con `docker/login-action` `v4.6.0` (`:50`) y `docker/build-push-action` `v7.3.0` (`:61`). Si alguna falla:
  `bloqueo.md` y sin push.
- K4. La línea de autorización de 4b cita solo J4; se quitó la ruta efímera del brief.
- K5. 4b escribe la salida de `ls-remote` en `.superpowers/minimax/isla-propia-sin-muni-r6/ls-remote.txt` y el paso 5
  se condiciona con `test "$(cut -f1 …/ls-remote.txt)" != 7ee75609…`.
- K6. Paso 0 del arquitecto: `command -v red-team-fuzzer universal-pattern-detector`,
  `red-team-fuzzer --help | grep -q -- --base` y `universal-pattern-detector --help | grep -q -- --base`.

## Fuera de alcance

- Cambiar código, tests, workflows o el compose. Si la regresión falla, `bloqueo.md` y una r6.
- Crear `.env` en el worktree o rodear el `deny` o el hook que lo impide.
- La entrada de la isla en infra-contabo (dev-71), la release develop→main, el primer despliegue y validar el pin v7 en la primera ejecución de `Imagen` en main.
- El merge del PR: es zona sensible (CI, despliegue, secretos). El PR queda abierto con la CI en verde, pendiente de la confirmación de otra casa.
- La fila `recordatorios-politica` (otro worktree, otra rama).

PLAN_LISTO
