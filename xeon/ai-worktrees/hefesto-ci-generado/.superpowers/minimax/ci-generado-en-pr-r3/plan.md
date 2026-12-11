# ci-generado-en-pr-r3: fusionar develop en la rama conservando lo de develop y lo de la rama en `generador.yml`

Ronda nueva del slug `ci-generado-en-pr` (los planes sellados r1 y r2 no se tocan). Rama `fix/ci-generado-en-pr`,
worktree `/home/cesar/ai-worktrees/hefesto-ci-generado`; todo comando se corre desde esa raíz. Parte de
`3b27df395b86d59fb87022f403db5496be607142` (HEAD actual, aprobado por Opus en `ci-generado-en-pr-r2/revision-1.md`).

**Base de revisión de r3: `f61ce626158a9d61df99ef662441d9800709bc9e`** (punta de `origin/develop` medida el 10-dic). Tras el
merge de la Tarea 2, `git diff f61ce626` muestra exactamente lo que verá el PR (3 archivos). Con la base en el HEAD previo
(`3b27df39`) el diff traería 838 archivos de develop. `sellar` fija la base en HEAD; el arquitecto escribe ese SHA en el
`base.txt` del estado del slug r3 justo después de sellar y la Tarea 0 lo comprueba.

## Datos de cliente: no

## Diagnóstico (medido el 10-dic)

- Bloqueo de r2 (`.superpowers/minimax/ci-generado-en-pr-r2/bloqueo.md`): el plan r2 exigía que, tras fusionar develop,
  `git diff --quiet "$REV" HEAD -- .github/workflows/generador.yml` saliera 0. Develop tocó ese archivo después
  (`89803bda` «todo el CI corre en ubuntu-24.04 hospedado» y `45df1177` del importador), así que sale 1 por diseño.
- `git diff c4830398 f61ce626 -- .github/workflows/generador.yml` (merge-base → develop), dos cambios:
  1. `generador.yml:41` de la rama: `runs-on: ${{ vars.RUNNER_CI == 'xeon' && … || 'ubuntu-24.04' }}` → develop lo deja en
     `runs-on: ubuntu-24.04` y borra las dos líneas de comentario de encima (`:39-40`).
  2. `generador.yml:255` de la rama: `diff -r "$GITHUB_WORKSPACE/data-py" data-py` → develop:
     `diff -r --exclude=importer "$GITHUB_WORKSPACE/data-py" data-py`, con tres líneas de comentario más (`:248`).
- `git merge-tree --write-tree origin/develop HEAD` (árbol `8fd789f6…`): `generador.yml` se fusiona solo y conserva los dos
  cambios de develop y todos los de la rama (`git diff origin/develop 8fd789f6 --stat`: `generador.yml` +51/-15 de la rama,
  `CHANGELOG.md` +14, `tests/Generador/GeneradoEnPullRequestTest.php` +288). Único conflicto: `CHANGELOG.md`, sección
  «## Sin publicar» (entradas nuevas arriba en los dos lados).
- Candados de develop que ya cubren su lado y llegan con el merge: `tests/Generador/CiHospedadoSinXeonTest.php` (todo job en
  `ubuntu-24.04` y ningún `RUNNER_CI`/`xeon-ci` en workflows **ni en `tests/Generador/*.php`**) y
  `tests/Generador/ImportadorNoViajaAProyectosTest.php:49-54` (`--exclude=importer`). Hoy no existen en la rama.
- Ningún test de la rama fija que el job `generado` conserve lo de develop: si una resolución futura repone el `runs-on`
  con el conmutador, solo lo pillaría el candado global. La Tarea 1 agrega ese contrato al archivo del job (rojo hoy, verde
  tras el merge).
- Develop movió `composer.json`/`composer.lock` (`80a4e080`, laravel/framework 13.46): tras el merge hay que correr
  `composer install` antes de Pest (el `vendor/` actual es el de la rama). No hay `.env` en el worktree (como en r2).
- `filament/filament`, `filament/support` y `livewire/livewire` siguen en `v5.12.4`/`v4.4.10` en los dos `composer.lock`
  (medido con `git show <sha>:composer.lock`): `filament:upgrade` (`composer.json:64`, `post-autoload-dump`) republica los
  mismos assets de `public/css/filament/**`; el paso 6 de la Tarea 2 lo comprueba igual.
- `base.txt` solo lo escribe `sellar` (`claude-arquitecto.sh:732`); `revisar` solo lo lee (`:1138`). La Tarea final repite la
  comprobación de la Tarea 0.
- El test de `3b27df39` (último commit de la rama) está en `tests/Generador/GeneradoEnPullRequestTest.php`
  (`git show --stat 3b27df39`), ya incluido en la regresión de la Tarea 2.
- `git cat-file -e f61ce626:<ruta>` sale 0 para `tests/Generador/CiDelNucleoTest.php`,
  `tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php` y `tests/Generador/CiHospedadoSinXeonTest.php` (medido el 10-dic):
  los cinco archivos de la regresión existen tras el merge.
- `.git/config`: el upstream de la rama es `refs/heads/develop`; el push usa refspec explícito (Publicación).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: un merge y una aserción de contrato sobre un YAML.

## Reglas para el constructor

- Antes de todo: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Cada verificación: `bash $S/verificar.sh ci-generado-en-pr-r3 <N|final> [--rojo] '<cmd>'`. El `--rojo` y el verde usan el
  comando literalmente idéntico. `verificacion.txt` no se edita a mano.
- Solo se edita `tests/Generador/GeneradoEnPullRequestTest.php` (Tarea 1) y `CHANGELOG.md` (solo para resolver el conflicto
  del merge en la Tarea 2). Prohibido editar `.github/`, `presets/`, el generador, `composer.*`. Sin Docker, sin
  `--no-verify`, sin `*_OMITIR`, sin subir `CARGA_MAX*`, sin `git stash`, sin `reset`, sin rebase, sin push, sin PR.
- El texto que agregues a `tests/Generador/*.php` **no** puede contener las cadenas `RUNNER_CI` ni `xeon-ci`
  (`CiHospedadoSinXeonTest` las prohíbe en esa carpeta).
- `COMPOSER_AUTH` ya viene en el entorno; nunca lo imprimas ni lo escribas en archivos.
- Commits en español, sin atribución a IA. Tarea 1 con `git commit --only -- <ruta>`; el commit de merge de la Tarea 2 va sin
  pathspec (git no admite `--only` en un merge). Si un hook rechaza un commit, `bloqueo.md` con la salida literal y parar.
- Si un test falla sin motivo claro: parar, `bloqueo.md` con la salida literal y reportar.

## Tarea 0: la base de revisión es la punta de develop medida

**Verificación**: `bash $S/verificar.sh ci-generado-en-pr-r3 0 'test -f ~/.local/state/minimax-arquitecto/hefesto-ci-generado-5c9081ad9cfb/ci-generado-en-pr-r3/base.txt && test "$(cat ~/.local/state/minimax-arquitecto/hefesto-ci-generado-5c9081ad9cfb/ci-generado-en-pr-r3/base.txt)" = f61ce626158a9d61df99ef662441d9800709bc9e'`
Si sale distinto de 0: `bloqueo.md` y parar. **Commit**: no hay.

## Tarea 1: el job «Proyecto generado» conserva lo que trajo develop (test, rojo antes del merge)

**Pasos**
1. Al final de `tests/Generador/GeneradoEnPullRequestTest.php` agregar, usando los helpers existentes `generadoEnPrJob()`
   (`:45`) y `generadoEnPrPasoPorPrefijo()` (`:60`):
   ```php
   it('el job generado conserva lo que trajo develop: runner hospedado fijo y data-py sin el importador', function () {
       expect(generadoEnPrJob()['runs-on'] ?? null)->toBe('ubuntu-24.04');

       $run = (string) (generadoEnPrPasoPorPrefijo('Llegó el núcleo políglota')['run'] ?? '');
       expect($run)->toContain('diff -r --exclude=importer "$GITHUB_WORKSPACE/data-py" data-py')
           ->and($run)->not->toContain('diff -r "$GITHUB_WORKSPACE/data-py" data-py')
           ->and($run)->toContain('diff -r "$GITHUB_WORKSPACE/core-rs" core-rs')
           ->and($run)->toContain('diff -r "$GITHUB_WORKSPACE/gateway-go" gateway-go');
   });
   ```
   (comillas simples en PHP: `$GITHUB_WORKSPACE` es literal).
2. **Rojo** (antes del merge; el `runs-on` de la rama es la expresión del conmutador y el diff de data-py no excluye nada):
   `bash $S/verificar.sh ci-generado-en-pr-r3 1 --rojo '~/bin/carga-segura cigen-r3-t1 -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php --filter="conserva lo que trajo develop"'`
   Debe salir distinto de 0. Evidencia del motivo, justo después y una sola vez (no repetirlo tras el merge):
   `bash $S/verificar.sh ci-generado-en-pr-r3 1 '~/bin/carga-segura cigen-r3-t1m -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php --filter="conserva lo que trajo develop" 2>&1 | grep -F "fromJSON("'`
   (sale 0 solo si el fallo imprime el valor real del `runs-on` de la rama, con el conmutador; esa cadena no aparece en
   `GeneradoEnPullRequestTest.php`, el único archivo que corre; si sale distinto de 0, `bloqueo.md` con la salida y parar).
3. Regresión de los 7 casos previos del archivo (deben seguir verdes antes del merge):
   `bash $S/verificar.sh ci-generado-en-pr-r3 1 '~/bin/carga-segura cigen-r3-t1r -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php --exclude-filter="conserva lo que trajo develop"'`
4. `git commit --only -- tests/Generador/GeneradoEnPullRequestTest.php -m "test(generador): el job generado conserva el runner fijo y el diff de data-py de develop"`
   (queda rojo hasta el merge de la Tarea 2; la rama no se publica antes).

**Tests de aceptación**: el caso nuevo rojo antes del merge y verde después (Tarea 2); los 7 previos verdes en ambos momentos.

## Tarea 2: merge de develop en la rama

**Pasos**
1. `git status --porcelain --untracked-files=no` debe salir vacío; si no, `bloqueo.md` y parar.
2. `git merge --no-ff --no-commit f61ce626158a9d61df99ef662441d9800709bc9e` (SHA fijo, no `origin/develop`).
3. Conflictos esperados: solo `CHANGELOG.md`. Si `git diff --name-only --diff-filter=U` lista otra cosa: `git merge --abort`,
   `bloqueo.md` y parar. Resolver `CHANGELOG.md` conservando **todas** las entradas de los dos lados en «## Sin publicar»:
   el bloque de la rama (`### CI: el proyecto generado se prueba también en los PR` con sus viñetas) más una línea en blanco va
   inmediatamente debajo de `## Sin publicar` y su línea en blanco, antes de la primera entrada de develop, que sigue igual. Sin
   marcadores `<<<<<<<`, `=======`, `>>>>>>>`. `generador.yml` no se toca a mano (se fusiona solo).
4. `git add CHANGELOG.md`.
5. `composer install --no-interaction --no-progress` **antes del commit**, con el árbol de develop ya en disco: el hook
   `.githooks/pre-commit:35-50` pasa Pint a todos los `.php` staged del merge y `:132` PHPStan; deben ser los de develop
   (laravel/framework 13.46). Si sale distinto de 0 por cualquier causa: `git merge --abort`, `bloqueo.md` con la salida
   literal (sin valores de `COMPOSER_AUTH`) y parar.
6. `filament:upgrade` corre en `post-autoload-dump` (`composer.json:64`): `test -z "$(git diff --name-only)"` (nada sin stage en
   archivos rastreados) y
   `test -z "$(git diff --cached --name-only -- .superpowers)" && test "$(git diff --cached --name-only f61ce626158a9d61df99ef662441d9800709bc9e | tr "\n" " ")" = ".github/workflows/generador.yml CHANGELOG.md tests/Generador/GeneradoEnPullRequestTest.php "`.
   Si algo sale distinto de 0: `git merge --abort`, `bloqueo.md` con `git status --porcelain` literal y parar.
6b. Antes del commit, lo que hará el hook sin vuelta atrás: `mapfile -t P < <(git diff --cached --name-only --diff-filter=ACMR -- '*.php'); ./vendor/bin/pint --test "${P[@]}"`.
   Si sale distinto de 0: `git merge --abort`, `bloqueo.md` y parar. El hook además corre PHPStan sobre esos archivos
   (`.githooks/pre-commit:132`); su rechazo se trata en el paso 7.
7. Commit sin pathspec:
   `git commit -m "Merge develop f61ce626 en fix/ci-generado-en-pr: generador.yml conserva el runner fijo y el diff sin importador de develop junto al job en PR de la rama; CHANGELOG con las entradas de los dos lados"`.
   Si el hook lo rechaza, el merge sigue en curso: `git merge --abort`, `bloqueo.md` con la salida literal y parar.
8. Justo después: `bash $S/verificar.sh ci-generado-en-pr-r3 2 'test -z "$(git status --porcelain --untracked-files=no)" && test "$(git diff --name-only f61ce626158a9d61df99ef662441d9800709bc9e HEAD | tr "\n" " ")" = ".github/workflows/generador.yml CHANGELOG.md tests/Generador/GeneradoEnPullRequestTest.php "'`.
   Si sale distinto de 0 (p. ej. Pint reformateó archivos de develop dentro del merge): `bloqueo.md` y parar, sin tocar nada.

**Orden:** todos los comandos de «Tests de aceptación» de abajo (incluido el verde de la Tarea 1) se corren en serie
**después** del paso 8, con el `vendor/` ya actualizado.

**Tests de aceptación**
- El caso de la Tarea 1, el mismo comando literal del rojo, ahora verde:
  `bash $S/verificar.sh ci-generado-en-pr-r3 2 '~/bin/carga-segura cigen-r3-t1 -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php --filter="conserva lo que trajo develop"'`
  (también se anexa como verde de la Tarea 1: `bash $S/verificar.sh ci-generado-en-pr-r3 1 '<mismo comando>'`).
- Regresión de la rama y candados de develop:
  `bash $S/verificar.sh ci-generado-en-pr-r3 2 '~/bin/carga-segura cigen-r3-t2 -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php tests/Generador/CiHospedadoSinXeonTest.php tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php'` (exit 0).
- El PR trae solo los 3 archivos de la rama:
  `bash $S/verificar.sh ci-generado-en-pr-r3 2 'test "$(git diff --name-only f61ce626158a9d61df99ef662441d9800709bc9e HEAD | tr "\n" " ")" = ".github/workflows/generador.yml CHANGELOG.md tests/Generador/GeneradoEnPullRequestTest.php "'`
- Lo de la rama en `generador.yml` quedó intacto: las líneas cambiadas de la rama (`c4830398..3b27df39`) son las mismas que
  ve el PR (`f61ce626..HEAD`):
  `bash $S/verificar.sh ci-generado-en-pr-r3 2 'diff <(git diff -U0 c4830398d8a9238a0f9fe715433cd333b75c7e09 3b27df395b86d59fb87022f403db5496be607142 -- .github/workflows/generador.yml | grep -E "^[-+]([^-+]|$)" | grep -vE "RUNNER_CI|exclude=importer|data-py\" data-py|Sin la variable|una VM efímera|con su toolchain en cada PR" ) <(git diff -U0 f61ce626158a9d61df99ef662441d9800709bc9e HEAD -- .github/workflows/generador.yml | grep -E "^[-+]([^-+]|$)" | grep -vE "RUNNER_CI|exclude=importer|data-py\" data-py|Sin la variable|una VM efímera|con su toolchain en cada PR")'`
  (exit 0; el filtro quita solo las líneas que develop reescribió —ninguna línea del diff propio de la rama lo cumple—; el resto
  debe coincidir. **Validado por el arquitecto el 10-dic** con el árbol de `merge-tree` `8fd789f6…` en lugar de `HEAD`: salida 0.)
- El CHANGELOG solo agrega líneas a develop y contiene todas las de la rama:
  `bash $S/verificar.sh ci-generado-en-pr-r3 2 'test "$(git diff --numstat f61ce626158a9d61df99ef662441d9800709bc9e HEAD -- CHANGELOG.md | cut -f2)" = 0 && test -z "$(comm -23 <(git diff -U0 c4830398d8a9238a0f9fe715433cd333b75c7e09 3b27df395b86d59fb87022f403db5496be607142 -- CHANGELOG.md | grep -E "^\+[^+]" | sort -u) <(git diff -U0 f61ce626158a9d61df99ef662441d9800709bc9e HEAD -- CHANGELOG.md | grep -E "^\+[^+]" | sort -u))"'`
  (exit 0: ninguna línea de develop se borra y toda línea que la rama agregó está en el diff del PR).
- Sin marcadores de conflicto: `bash $S/verificar.sh ci-generado-en-pr-r3 2 '! grep -nE "^(<<<<<<<|=======|>>>>>>>)" CHANGELOG.md'`.

## Tarea final (constructor)

- La base no cambió durante la construcción: el mismo comando de la Tarea 0 con `final` en lugar de `0`.
- `bash $S/verificar.sh ci-generado-en-pr-r3 final 'red-team-fuzzer --base f61ce626158a9d61df99ef662441d9800709bc9e .'`
  (si `command -v red-team-fuzzer` falla, `bloqueo.md` y parar; `--base <ref>` existe: `/usr/local/bin/red-team-fuzzer:11` y
  `:569`, comprobado por el arquitecto el 10-dic). Distinto de 0: `bloqueo.md` con la salida literal y parar.
- `bash $S/verificar.sh ci-generado-en-pr-r3 final 'universal-pattern-detector --with-semgrep .'`: se registra solo porque la
  compuerta lo exige; el diff no tiene archivos que analice (test, YAML, Markdown) y `reporte.md` copia literal su línea
  «Alcance: …» y aclara que no hubo código analizable.
- `bash $S/verificar.sh ci-generado-en-pr-r3 final '~/bin/carga-segura cigen-r3-al -- taskset -c 0-3 actionlint .github/workflows/generador.yml'` (exit 0).

## Publicación (coordinador, después del APROBADO)

1. `git push -u origin fix/ci-generado-en-pr:fix/ci-generado-en-pr` (refspec explícito; nunca force).
2. `mkdir -p /tmp/claude-1000/s/077576683779/scratchpad`. Cuerpo del PR en `/tmp/claude-1000/s/077576683779/scratchpad/pr-cigen-r3.md` (fuera del repo), con este texto:
   «El job «Proyecto generado» prueba el proyecto generado también en los PR, sin secretos: en PR los paquetes `hefesto/*`
   salen de copias locales armadas desde el `vendor/` del scaffold (`--repos-locales`) y postgres corre install, PHPStan,
   migraciones y Pest. Incluye el merge de develop: el job conserva `runs-on: ubuntu-24.04` y el `diff --exclude=importer`
   de data-py, con un test que lo fija. Toca CI: queda sin merge para revisión de César.»
   `gh pr create -R Hefesto-spa/hefesto-scaffold --base develop --head fix/ci-generado-en-pr --title "ci(generador): el proyecto generado se prueba también en los PR" --body-file /tmp/claude-1000/s/077576683779/scratchpad/pr-cigen-r3.md`
3. Prueba real del objetivo, fuera de `verificar.sh`: el bloque va a `/tmp/claude-1000/s/077576683779/scratchpad/ci-cigen-r3.sh`
   y se corre con `env -C /home/cesar/ai-worktrees/hefesto-ci-generado bash <archivo>` (nunca pegado en la shell).
   Si `ci-github.sh` sale distinto de 0 (otro workflow), se anota y se sigue: el veredicto del objetivo lo dan los jobs de
   `generador.yml`; el fallo ajeno se informa aparte.
   ```bash
   set -u; S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
   H=$(git rev-parse HEAD)
   B=.superpowers/minimax/ci-generado-en-pr-r3/bloqueo.md
   bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha "$H" || echo "ci-github.sh salió $? para $H (otro workflow; ver gh pr checks)" >> "$B"
   RUN=
   for i in 1 2 3 4 5 6 7 8 9 10; do
     RUN=$(gh run list -R Hefesto-spa/hefesto-scaffold --workflow generador.yml --event pull_request --branch fix/ci-generado-en-pr --commit "$H" --limit 1 --json databaseId --jq '.[0].databaseId // empty')
     [ -n "$RUN" ] && break; sleep 30
   done
   test -n "$RUN" || { echo "sin run de generador.yml para $H" >> "$B"; exit 1; }
   gh run watch "$RUN" -R Hefesto-spa/hefesto-scaffold --exit-status >/dev/null || true
   PASOS='["Instalar dependencias del proyecto generado","Preparar entorno del proyecto generado","Análisis estático del proyecto generado (PHPStan nivel 8)","Migraciones del proyecto generado","Pest del proyecto generado"]'
   for par in postgres:success mariadb:skipped; do
     db=${par%%:*}; esperado=${par##*:}
     ok=$(gh run view "$RUN" -R Hefesto-spa/hefesto-scaffold --json jobs --jq "[.jobs[] | select((.name|startswith(\"Proyecto generado\")) and (.name|contains(\"$db\")))] | length == 1 and (.[0] as \$j | ($PASOS | all(. as \$n | [\$j.steps[] | select(.name == \$n) | .conclusion] == [\"$esperado\"])) and (\"$db\" != \"postgres\" or \$j.conclusion == \"success\"))")
     [ "$ok" = true ] || { gh run view "$RUN" -R Hefesto-spa/hefesto-scaffold --json jobs >> "$B"; exit 1; }
   done
   ```
   Nombre del job: `Proyecto generado (${{ matrix.db }}, stan + test)` (`generador.yml:38`). Criterio: el job `postgres` en
   `conclusion=="success"` y los 5 pasos de `GENERADO_EN_PR_PASOS_FUNCIONALES` (`GeneradoEnPullRequestTest.php:25-31`) en
   `success`; en `mariadb`, esos 5 en `skipped`.
4. Merge del PR: **fuera de alcance** (toca CI, zona sensible). La PR queda abierta.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus del slug r3 (`sellar-cigen-r3-1..5.log`). Las seis objeciones de la 5.ª quedaron aplicadas
arriba y ninguna es de seguridad ni deja un test imposible o trivial: (1) `pint --test` antes del commit de merge (paso 6b);
(2) la premisa de `fromJSON(` corregida al único archivo que corre; (3) existencia de los 5 archivos de regresión medida en
develop; (4) cualquier fallo de `composer install` aborta el merge; (5) el script de publicación anexa con `>>`; (6) el
detector de patrones queda como marca de compuerta, explicada en `reporte.md`.

## Después de sellar (arquitecto)

`echo f61ce626158a9d61df99ef662441d9800709bc9e > ~/.local/state/minimax-arquitecto/hefesto-ci-generado-5c9081ad9cfb/ci-generado-en-pr-r3/base.txt`
(el id es `basename`+sha256 de la ruta, `comun.sh:140-142`).

## Fuera de alcance

- Cambiar a mano `generador.yml`, `presets/`, el generador o `composer.*`.
- Secretos en PR, `pull_request_target`, otros workflows.
- Merge del PR a develop, release a main, tags.

PLAN_LISTO
