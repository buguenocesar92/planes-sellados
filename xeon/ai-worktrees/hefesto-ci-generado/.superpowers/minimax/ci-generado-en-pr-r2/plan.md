# ci-generado-en-pr-r2: el contrato del job «Proyecto generado» en PR, probado de verdad y con evidencia completa

Ronda nueva del slug `ci-generado-en-pr` (el plan sellado anterior no se toca). Rama `fix/ci-generado-en-pr`, worktree
`/home/cesar/ai-worktrees/hefesto-ci-generado`; todo comando se corre desde esa raíz.

**Base de revisión de r2: `3f7caa75319d1c53c9e56707cec68e4d9e9b153f`** (la misma de r1). `sellar` fija la base en HEAD;
el arquitecto (no el constructor) escribe ese SHA en el `base.txt` del estado del slug r2 justo después de sellar, y la
Tarea 0 lo comprueba. El diff revisado cubre `3f7caa75..HEAD`: incluye `986d8911` (test), `b982a576` (workflow),
`bbccb941` (CHANGELOG) y los commits de este plan. El contenido de r1 nunca lo revisó un modelo (r1 cayó en compuertas).

## Datos de cliente: no

## Diagnóstico (medido el 10-dic)

- `git log --oneline origin/develop..HEAD`: 7 commits (4 de plan, 3 de código). Diff contra develop:
  `.github/workflows/generador.yml` (+66/-15), `tests/Generador/GeneradoEnPullRequestTest.php` (+249), `CHANGELOG.md`
  (+11) y `.superpowers/minimax/ci-generado-en-pr/plan.md` (+144).
- `revision-1.md` de `ci-generado-en-pr` (compuertas mecánicas, CAMBIOS) y cómo se resuelve cada objeción:
  1. «Tarea 1 sin verificación en verde» → Tarea 2 de este plan (verde del contrato, tras endurecer el test).
  2. «Falta red-team-fuzzer con salida 0» y 3. «Falta universal-pattern-detector con salida 0» → Tarea final.
- El slug anterior no tiene `verificacion.espejo`; anexarle evidencia dejaría un espejo parcial que no coincide byte a
  byte. Por eso la evidencia se rehace completa en el slug r2.
- `.gitignore:54` (también en develop) ignora `.superpowers/`; develop sacó los planes del repo (`ff88c18f`). La rama
  agregó `.superpowers/minimax/ci-generado-en-pr/plan.md` con `git add -f`: no viaja en el PR (Tarea 1).
- **Test que no prueba lo que dice:** `tests/Generador/GeneradoEnPullRequestTest.php:168-198`, «el núcleo no activa
  repos locales si nadie los pide». Solo asierta dentro de
  `if ($operacion instanceof EjecutarHerramienta && $operacion->script() === 'tools/repos-locales.php')`, y
  `presets/paquete-compartido/Preset.php:38` solo agrega esa operación si `reposLocales !== null`: sin `reposLocales`
  el `if` nunca entra. Si alguien quita la guarda de `Preset.php:38`, el test sigue verde. Tarea 2.
- **Exposición de código privado en PR desde forks (evaluada, sin cambio):** el repo es privado y tiene 0 forks
  (`gh repo view --json isPrivate,forkCount`). La caché de `vendor` con `hefesto/*` ya se restaura en PR en develop
  (`generador.yml:116-118` de origin/develop) y en PR ya corre PHP del scaffold sobre ese `vendor`; r1 no agrega una
  exposición nueva, solo copia lo ya restaurado. `runs-on` (línea 41) ya manda las PR de forks a GitHub. Riesgo aceptado
  por el arquitecto el 10-dic; si César permite forks públicos, se gatea con `head.repo.full_name == github.repository`
  en otro slug.
- `git merge-tree origin/develop HEAD`: un solo conflicto, `CHANGELOG.md` (entradas nuevas arriba en ambos lados).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: se endurece una aserción de test y se registra evidencia; no hay diseño nuevo.

## Reglas para el constructor

- Antes de todo: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Cada verificación: `bash $S/verificar.sh ci-generado-en-pr-r2 <N|final> [--rojo] '<cmd>'`. El `--rojo` y el verde de
  una tarea usan el comando literalmente idéntico. `verificacion.txt` no se edita a mano.
- Solo se edita `tests/Generador/GeneradoEnPullRequestTest.php` (Tarea 2); la Tarea 1 solo saca rutas del índice con
  `git rm --cached`, sin tocar archivos en disco. Prohibido editar (leer sí) `.github/`,
  `presets/`, el generador y `CHANGELOG.md`. Sin Docker, sin `--no-verify`, sin `*_OMITIR`, sin subir `CARGA_MAX*`,
  sin `git stash`, sin push, sin PR, sin merge de nada.
- **Excepción única** a la prohibición de `presets/`: el paso 3 de la Tarea 2 invierte temporalmente la guarda de
  `presets/paquete-compartido/Preset.php:38` en el working tree y la restaura con `git checkout -- presets/paquete-compartido/Preset.php`
  antes de cualquier verde. Ese archivo nunca se commitea (`git diff --quiet -- presets/` sale 0 al cerrar la tarea).
- Commits en español, sin atribución a IA, con `git commit --only -- <rutas>` salvo la Tarea 1 (ver ahí). Si un hook
  rechaza el commit, escribir `bloqueo.md` con la salida literal y parar; no forzarlo.
- Si un test es contradictorio o falla sin motivo claro: parar, escribir `bloqueo.md` con la salida literal y reportar.

## Tarea 0: la base de revisión es la de r1

**Pasos**: 1. Comprobar la base escrita por el arquitecto.
**Verificación**: `bash $S/verificar.sh ci-generado-en-pr-r2 0 'test -f ~/.local/state/minimax-arquitecto/hefesto-ci-generado-5c9081ad9cfb/ci-generado-en-pr-r2/base.txt && test "$(cat ~/.local/state/minimax-arquitecto/hefesto-ci-generado-5c9081ad9cfb/ci-generado-en-pr-r2/base.txt)" = 3f7caa75319d1c53c9e56707cec68e4d9e9b153f'`
Si sale distinto de 0: `bloqueo.md` y parar.
**Commit**: no hay.

## Tarea 1: sacar el plan versionado del índice

**Pasos**
1. `git ls-files -z -- '.superpowers/minimax/ci-generado-en-pr*' | xargs -0 -r git rm --cached --` (saca del índice el plan de r1 y,
   si alguien lo hubiera rastreado, cualquier archivo del slug r2; los archivos quedan en disco, ignorados). `sellar` no commitea
   el plan (no hay `git add` en `claude-arquitecto.sh`); los commits `plan(…)` de r1 fueron manuales. Los otros `.superpowers/` que
   aparecen rastreados (`fix-secretos-redirect-fifo`, `req-datapy-chunk`, `req-nucleo`) vienen del merge-base, no de esta rama
   (`git diff --name-status origin/develop...HEAD` solo lista el de r1): no se tocan.
2. Comprobar que `git diff --cached --name-status` muestra solo líneas `D	.superpowers/minimax/ci-generado-en-pr…` y al menos
   `D	.superpowers/minimax/ci-generado-en-pr/plan.md`. Si hay otra cosa staged, `bloqueo.md` y parar.
3. Commit **sin pathspec** (con pathspec, `--only` tomaría el archivo del disco y lo re-rastrearía):
   `git commit -m "chore(ci-generado-en-pr): el plan no viaja en el PR (develop ignora .superpowers)"`.

**Tests de aceptación**: tras el commit, HEAD y el índice no tienen la ruta y el archivo sigue en disco.
**Verificación** (después del commit):
`bash $S/verificar.sh ci-generado-en-pr-r2 1 'test -z "$(git ls-tree -r --name-only HEAD -- .superpowers/minimax/ci-generado-en-pr .superpowers/minimax/ci-generado-en-pr-r2)" && test -z "$(git ls-files -- .superpowers/minimax/ci-generado-en-pr .superpowers/minimax/ci-generado-en-pr-r2)" && test -f .superpowers/minimax/ci-generado-en-pr/plan.md'`
**Commit**: el del paso 3.

## Tarea 2: el test de «repos locales» prueba lo que dice

**Pasos**
1. En `tests/Generador/GeneradoEnPullRequestTest.php`, test «el núcleo no activa repos locales si nadie los pide»
   (línea 168): reemplazar el `foreach` con `if` (líneas 191-198) por una aserción directa:
   ```php
   $reposLocales = array_filter(
       $pasos,
       fn (Paso $paso): bool => $paso->operacion instanceof EjecutarHerramienta
           && $paso->operacion->script() === 'tools/repos-locales.php',
   );
   expect(array_filter(
       $pasos,
       fn (Paso $paso): bool => $paso->operacion instanceof EjecutarHerramienta
           && $paso->operacion->script() === 'tools/usar-paquete-compartido.php',
   ))->toHaveCount(1, 'ancla: el preset paquete-compartido debe estar en el plan');
   expect($reposLocales)->toBeEmpty('repos-locales corre sin que nadie lo pida');
   ```
   (el ancla evita que «vacío» sea cierto porque el preset desapareció del plan; `Preset.php:23-24` siempre agrega
   `tools/usar-paquete-compartido.php`).
   El resto del test (composer.json, etc.) queda igual.
2. Agregar en el mismo archivo el caso opuesto, `it('el núcleo activa repos locales una sola vez cuando se piden', …)`:
   mismo `Proyecto` y `Manifiesto` del test anterior pero con `reposLocales: '/x/paquetes-hefesto'` en el `Proyecto`
   (el constructor lo acepta con nombre: mismo archivo, línea 227). Filtrar igual y asertar exactamente:
   ```php
   expect($reposLocales)->toHaveCount(1);
   $operacion = array_values($reposLocales)[0]->operacion;
   expect($operacion->argumentos())->toContain('{reposLocales}')
       ->and($operacion->describir())->toContain('/x/paquetes-hefesto');
   ```
   (el conteo va primero: con la guarda invertida el array queda vacío y el test cae por la aserción, no por «Undefined array key 0»).
   (`EjecutarHerramienta::argumentos()` en `generador/Operaciones/EjecutarHerramienta.php:37-40` devuelve los argumentos sin sustituir;
   `describir()` en `:42-45` devuelve la descripción de `Preset.php:49`, que interpola la ruta.) Nunca asertar `sustituirMarcadores` sola.
   El filtro es el mismo closure del paso 1, sin variantes (`Paso` es `readonly`, el estrechamiento por `instanceof` vale; además
   `phpstan.neon:29-37` no analiza `tests/`).
3. **Rojo**: invertir temporalmente la guarda de `presets/paquete-compartido/Preset.php:38` en el working tree
   (`if ($proyecto->reposLocales === null)`), correr la verificación `--rojo` (el primer test debe fallar), y
   restaurar con `git checkout -- presets/paquete-compartido/Preset.php`. Ese archivo nunca se commitea.
4. Verde con el archivo restaurado (`git diff --quiet -- presets/` debe salir 0).

**Tests de aceptación**
- «el núcleo no activa repos locales si nadie los pide»: rojo con la guarda invertida, verde con la original.
- «el núcleo activa repos locales una sola vez cuando se piden»: verde con la original (rojo también con la invertida).
- Regresión: los otros 5 casos del archivo (líneas 96, 106, 117, 139, 210) y `tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php` verdes.

**Verificación**
- Rojo focal del caso nuevo (guarda invertida, en la misma inversión):
  `bash $S/verificar.sh ci-generado-en-pr-r2 2 --rojo '~/bin/carga-segura cigen-r2-t2b -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php --filter="activa repos locales una sola vez"'`
  y su verde con la guarda restaurada, el mismo comando literal sin `--rojo`.
- Rojo focal (guarda invertida; solo el primer test, para que el rojo no lo aporte el caso nuevo):
  `bash $S/verificar.sh ci-generado-en-pr-r2 2 --rojo '~/bin/carga-segura cigen-r2-t2a -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php --filter="no activa repos locales"'`
- Verde focal (guarda restaurada), **el mismo comando literal** sin `--rojo`. Salida esperada: exit=0.
- Regresión (guarda restaurada): `bash $S/verificar.sh ci-generado-en-pr-r2 2 '~/bin/carga-segura cigen-r2-t2 -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php'` (exit 0).
- `bash $S/verificar.sh ci-generado-en-pr-r2 2 'git diff --quiet -- presets/'` (exit 0).

**Commit**: `git commit --only -- tests/Generador/GeneradoEnPullRequestTest.php -m "test(generador): repos locales se prueban sin la guarda y con ella"`

## Tarea final (constructor)

- `command -v red-team-fuzzer >/dev/null || echo "red-team-fuzzer no está en PATH ($PATH)" > .superpowers/minimax/ci-generado-en-pr-r2/bloqueo.md`
  (si lo escribe, parar sin `exit`). Luego
  `bash $S/verificar.sh ci-generado-en-pr-r2 final 'red-team-fuzzer --base 3f7caa75319d1c53c9e56707cec68e4d9e9b153f .'`
  (el flag existe: `/usr/local/bin/red-team-fuzzer:11` «--base <ref>» y `:569`; comprobado por el arquitecto).
  Si sale distinto de 0, cualquiera sea el archivo: `bloqueo.md` con la salida literal y parar.
- `bash $S/verificar.sh ci-generado-en-pr-r2 final 'universal-pattern-detector --with-semgrep .'`. Solo mira
  `.php/.ts/.js/.py/.go/.rs` fuera de `tests/`: **el diff de esta rama no tiene ningún archivo que analice** (un test, YAML y
  Markdown), así que su salida 0 no prueba nada. `reporte.md` copia literal su línea «Alcance: … archivos analizados» y lo dice.
  La cobertura real del YAML la da `actionlint` (abajo) y la revisión del modelo.
- El YAML: `bash $S/verificar.sh ci-generado-en-pr-r2 final '~/bin/carga-segura cigen-r2-al -- taskset -c 0-3 actionlint .github/workflows/generador.yml'` (exit 0; `taskset` porque sin él se cuelga con 72 núcleos).

## Publicación (coordinador, no el constructor; después del APROBADO)

1. `REV=$(git rev-parse HEAD)`. Merge de `origin/develop` **dentro de** `fix/ci-generado-en-pr` (no rebase),
   resolviendo solo el conflicto de `CHANGELOG.md` (las dos entradas, la de la rama arriba). Después:
   - `git diff --name-only origin/develop HEAD` lista exactamente `.github/workflows/generador.yml`, `CHANGELOG.md` y
     `tests/Generador/GeneradoEnPullRequestTest.php`;
   - `git diff --quiet "$REV" HEAD -- .github/workflows/generador.yml tests/Generador/GeneradoEnPullRequestTest.php`
     sale 0. Si develop tocó esos archivos y sale 1: `bloqueo.md` y nueva ronda.
2. El upstream de la rama apunta a `refs/heads/develop` (`.git/config`): push siempre con refspec explícito,
   `git push -u origin fix/ci-generado-en-pr:fix/ci-generado-en-pr`, y
   `gh pr create -R Hefesto-spa/hefesto-scaffold --base develop --head fix/ci-generado-en-pr`.
3. Prueba real del objetivo, fuera de `verificar.sh` (la revisión ya cerró):
   ```bash
   H=$(git rev-parse HEAD)
   bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha "$H"          # sale 0
   RUN=$(gh run list -R Hefesto-spa/hefesto-scaffold --workflow generador.yml --event pull_request --branch fix/ci-generado-en-pr --commit "$H" --limit 1 --json databaseId --jq '.[0].databaseId')
   test -n "$RUN" || echo "sin run de generador.yml para $H" > .superpowers/minimax/ci-generado-en-pr-r2/bloqueo.md
   for db in postgres mariadb; do
     gh run view "$RUN" -R Hefesto-spa/hefesto-scaffold --json jobs --jq ".jobs[] | select((.name|startswith(\"Proyecto generado\")) and (.name|contains(\"$db\"))) | {name, conclusion, pasos: [.steps[] | {name, conclusion}]}"
   done
   ```
   El nombre del job es `Proyecto generado (${{ matrix.db }}, stan + test)` (`generador.yml:38`). Criterio: el job con `postgres`
   en `conclusion=="success"` y los 5 pasos de `GENERADO_EN_PR_PASOS_FUNCIONALES` (`GeneradoEnPullRequestTest.php:25-31`) en
   `success`; en el de `mariadb`, esos 5 en `skipped`.
4. Merge del PR hacia develop: **fuera de alcance** (toca CI, zona sensible del arnés). La PR queda abierta con CI verde.

## Fuera de alcance

- Cambiar `generador.yml`, `Preset.php` o el generador: se revisan en esta ronda, no se cambian.
- Dar secretos a los PR, `pull_request_target`, otros workflows, gatear por forks (repo privado sin forks).
- Merge del PR hacia develop, release a main, tags.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus del slug r2 (consultas.log: 14:44, 14:46, 14:48, más sellar-cigen4.log y sellar-cigen5.log). Las seis
objeciones de la 5.ª quedaron aplicadas arriba; ninguna era de seguridad ni dejaba un test imposible o trivial:
1. Indexar antes de contar: corregido (conteo primero) y añadido el par rojo/verde del caso nuevo (`cigen-r2-t2b`).
2. Dos versiones del closure: queda una sola (la del paso 1); PHPStan no analiza `tests/`.
3. «Vacío» sin ancla: añadida la aserción sobre `tools/usar-paquete-compartido.php` (`Preset.php:23-24`).
4. Regla de alcance vs Tarea 1: redactada la excepción de `git rm --cached`.
5. `<run-id>` sin comando: añadido `gh run list … --commit "$H"` y `--sha` a `ci-github.sh` (`ci-github.sh:25`).
6. Nombre del job de la matriz: comprobado en `generador.yml:38` y filtro separado por motor.

## Después de sellar (arquitecto, mismo paso)

`sellar` escribe en `base.txt` el HEAD (`bbccb941…`). Inmediatamente después, el arquitecto escribe la base de r1:
`echo 3f7caa75319d1c53c9e56707cec68e4d9e9b153f > ~/.local/state/minimax-arquitecto/hefesto-ci-generado-5c9081ad9cfb/ci-generado-en-pr-r2/base.txt`.
La Tarea 0 lo comprueba (con `test -f` previo).

PLAN_LISTO
