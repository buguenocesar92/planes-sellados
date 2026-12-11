# inv-ci-rapido-r2: CI rápido en inventario-graneros (filtro de E2E, tests impactados, cachés y veredicto único)

Diseño reutilizado de seguridad-graneros (`~/ai-worktrees/seg-ci-rapido/.superpowers/minimax/seg-ci-filtros/plan.md`,
dev-11): script de cambios con salida fija y fallo abierto, `ci-listo.sh` con lista blanca por `jq`, job «CI listo» con
`if: ${{ always() }}`. Se adapta a este repo; donde difiere, se dice por qué.

## Diagnóstico
Base: `origin/develop` `c1eb2cd`. Medición antes (GitHub Actions, 3-dic), por job:
- Run 47221777005, push a develop: 8 min de punta a punta. Playwright E2E 8, Pint + Pest 4, Trivy 0.
- Run 47219823915, PR: 7 min. Playwright 6, Pest 3.
- Run 47179297720, push a develop: 18 min. Playwright 17, Pest 4.
El cuello es Playwright. Pest tarda 3–4 min: **no se hacen shards** (umbral pedido: 15 min).

Hechos del repo:
- `.github/workflows/ci.yml:9-26`: `paths-ignore` (docs, `**.md`, manuales, videos) en push y en PR. En PR deja un check
  requerido en «Expected — Waiting» si se protege la rama. En push se conserva: `desplegar.yml:20-21` documenta que un
  push solo de docs a main no despliega porque no hay CI. Por eso «suite completa fuera de PR» significa: en todo push
  a develop/main que dispare CI (igual que hoy), en la nocturna y en dispatch.
- `ci.yml:28-30`: `concurrency: ci-${{ github.ref }}` con `cancel-in-progress: true` también en push a main/develop.
- `ci.yml:45-165`: job `tests` («Pint + Pest»): Pint (`:152-153`) → PHPStan (`:155-156`) → composer audit (`:158`) →
  migraciones (`:161-162`) → Pest completo (`:164-165`). MariaDB como servicio (`:50-60`), sin tmpfs. Caché de Composer en `:105`.
- `ci.yml:167`: `seguridad` (Trivy). `ci.yml:199-384`: `e2e` (Playwright), servicio MariaDB en `:207-217`, caché en `:251`;
  no hay caché de `~/.cache/ms-playwright`.
- `phpstan.neon`: sin `tmpDir` ni caché de resultados persistida en CI.
- `desplegar.yml:22-35,59-65`: despliega solo con `workflow_run` de CI en verde con `event == 'push'` y `head_branch == 'main'`;
  ya usa Buildx con caché gha (`:101-129`) y la imagen solo se publica en main. Un `schedule` no despliega (no es `push`).
  `imagen-base.yml` publica solo a mano en main. **No se tocan.**
- Pest lee `e2e/` (`tests/Feature/HigieneDeDespliegueTest.php:44`), `docs/` y `README` (≥10 tests:
  `grep -rlE "docs/|manuales/|videos/|README" tests`). Por eso, a diferencia de seguridad, **Pest nunca se salta por ruta**:
  en PR se acota a los tests impactados (Tarea 2) y fuera de PR corre completo.
- Tests de arquitectura: `tests/Feature/ArquitecturaDelPanelTest.php` (no usa base).
- 154 archivos de `tests/` usan `RefreshDatabase`, ninguno `LazilyRefreshDatabase`; 39 migraciones, sin `database/schema/`.
- Tests que parsean workflows (`grep -rlE "workflows/" tests`, 19). En local, sin `.env` ni base, los 16 restantes son los de la verificación local; quedan «solo CI» `HigieneDeDespliegueTest` (depende del entorno) y
  `WorkflowDeConsolaTest` (uno de sus casos se salta fuera del carril del scaffold: «la copia del scaffold vive
  solo en el worktree del carril», y `--fail-on-skipped` lo pone rojo; corre completo en CI). También `WorkflowDeDespliegueTest`: su primer caso se salta sin la extensión PHP `yaml`
  (`tests/Feature/WorkflowDeDespliegueTest.php:22`), que el Xeon no tiene; corre en CI. `vendor/` ya está instalado en el worktree (arquitecto,
  `composer install --no-scripts`, mismo `composer.lock`).

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: son dos filtros de rutas en shell y un job que agrega resultados; un patrón GoF solo escondería reglas que deben
leerse de un vistazo.

## Reglas del constructor
- Solo se crean o modifican: `tools/ci/cambios-por-ruta.sh`, `tools/ci/tests-impactados.sh`, `tools/ci/ci-listo.sh`,
  `.github/workflows/ci.yml`, `phpstan.neon` (solo `tmpDir`), `tests/Unit/FiltrosPorRutaDelCiTest.php`,
  `tests/Unit/BaseDeTestRapidaTest.php` y, en la Tarea 3, el reemplazo mecánico de `RefreshDatabase` por
  `LazilyRefreshDatabase` dentro de `tests/`. Si un test existente cae por el YAML nuevo, se ajusta el YAML, nunca el test;
  si no se puede, `bloqueo.md` y detenerse.
- Prohibido: Docker, `carga-segura`, `CARGA_MAX*`, `composer install/update`, `npm ci`, la suite completa, Playwright,
  push, `claude-arquitecto.sh`. Nunca editar `verificacion.txt` (solo `verificar.sh` anexa). Nunca leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, hooks activos. Si el
  pre-commit exige Docker o la suite completa, `SKIP=<id del hook>` sobre ese hook y declararlo en `reporte.md` bajo
  «## Hooks omitidos: <motivo>». Sin `Co-Authored-By` ni atribución a una IA.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: filtro de E2E y veredicto «CI listo»
`tools/ci/cambios-por-ruta.sh` (bash, `set -uo pipefail`). Entradas por entorno: `EVENTO`, `BASE_REF`, `BASE_DEL_PR`.
Escribe en `${GITHUB_OUTPUT:-/dev/stdout}` exactamente UNA línea `e2e=true|false`, con un único `printf` al final.
Reglas, la primera que aplica decide:
1. `EVENTO` vacío/sin definir, `EVENTO != pull_request`, `BASE_REF` vacío/sin definir o `BASE_REF == main` → `e2e=true`
   sin llamar a git.
2. `BASE_DEL_PR` vacío → `e2e=true` y `::warning`, sin llamar a git. Si no, `git -c core.quotePath=false diff --no-renames --name-only "$BASE_DEL_PR"...HEAD`;
   se descartan líneas vacías; si git falla o la lista queda vacía → `e2e=true` y `::warning` (fallo abierto).
3. Algún archivo es `.github/workflows/ci.yml` o empieza con `tools/ci/` → `e2e=true`.
4. Si no: `e2e=false` SOLO si TODOS los archivos empiezan con un prefijo de
   `EXENTOS_DE_E2E=(tests/Unit/ tests/Feature/ docs/ manuales/ videos/ .githooks/ .github/workflows/)` (arreglo declarado
   una vez, en una línea) o terminan en `.md`; si no, `e2e=true`.
El script NUNCA imprime rutas del diff (a lo sumo la cantidad).

`tools/ci/ci-listo.sh`: igual que en seguridad (lee `NECESIDADES` = `toJSON(needs)` con `jq`; si falta `jq`,
`::error::ci-listo necesita jq` y sale 1). Sale 0 SOLO si cada job está en `success` o en un `skipped` permitido; el único
`skipped` permitido es `e2e` con `cambios.outputs.e2e == "false"`. Sale 1 con `::error::<job> <result>` ante: `NECESIDADES`
vacío o no JSON, falta la clave `cambios`, cualquier `failure`/`cancelled`/vacío/`null`/desconocido, o cualquier otro
`skipped`. En éxito imprime en stdout exactamente una línea por job de `NECESIDADES` (`<job> <result>` y, si se saltó,
` e2e=false`). Política explícita, igual que hoy: los pasos con `continue-on-error` existentes (Trivy, `ci.yml:167-196`,
y el paso de E2E de `ci.yml:370-374`) siguen siendo no bloqueantes; «CI listo» mira solo `needs.*.result` y este plan no
cambia esos `continue-on-error` (el test de estructura exige que sigan exactamente como en la base). Los pares job→clave van en UN arreglo al inicio (portabilidad a hefesto-scaffold).

`.github/workflows/ci.yml`:
- `on.pull_request`: se quita `paths-ignore` (push lo conserva tal cual). Se agrega `schedule: - cron: '17 6 * * *'` (nocturna,
  suite completa). `workflow_dispatch` y `push` quedan igual.
- `concurrency`: `group: ci-${{ github.ref }}`, `cancel-in-progress: ${{ github.event_name == 'pull_request' }}`.
- Job `cambios` (`name: ¿Qué cambió en este PR?`): sin `needs`, sin `permissions`, sin `continue-on-error`,
  `timeout-minutes: 5`, mismo `runs-on` que `tests`, checkout con el mismo `uses:` fijado por SHA que el resto del archivo
  y `fetch-depth: 0`, paso `id: filtro` con `run: bash tools/ci/cambios-por-ruta.sh` y `env` `EVENTO: ${{ github.event_name }}`,
  `BASE_REF: ${{ github.event.pull_request.base.ref }}`, `BASE_DEL_PR: ${{ github.event.pull_request.base.sha }}`;
  `outputs.e2e: ${{ steps.filtro.outputs.e2e }}`.
- `e2e`: agrega `cambios` a `needs` y a su `if` (o crea `if`) `!cancelled() && needs.cambios.outputs.e2e != 'false'`
  (vacío si `cambios` falla → corre).
- Job `ci-listo` (`name: CI listo`): `needs` = todos los demás jobs, `if: ${{ always() }}`, sin `permissions` ni
  `continue-on-error`, `timeout-minutes: 5`, mismo `runs-on` que `cambios`, checkout fijado y
  `run: bash tools/ci/ci-listo.sh` con `env.NECESIDADES: ${{ toJSON(needs) }}`.

Test `tests/Unit/FiltrosPorRutaDelCiTest.php` (solo lee archivos; `dirname(__DIR__, 2)`, nunca `base_path()`;
`Symfony\Component\Yaml\Yaml::parseFile`; helpers como closures o con prefijo `filtrosPorRutaCi…`). Los casos de scripts
usan `Symfony\Component\Process\Process` con cwd = raíz, `PATH=<tmp>:`.getenv('PATH'), `GITHUB_OUTPUT` a un temporal, y
un `<tmp>/git` falso, ejecutable, con cuerpo literal:
`#!/usr/bin/env bash` / `printf '%s ' "$@" >> "$DIR/args"; printf '\n' >> "$DIR/args"; [ "${FAKE_FALLA:-0}" = 1 ] && exit 1; [ -n "${FAKE_CAMBIOS:-}" ] && printf '%s\n' "$FAKE_CAMBIOS"; exit 0`
(`$DIR` = `<tmp>`). Saltan con `->skip()` solo si falta `bash` (y `jq` para `ci-listo`); los de estructura nunca se saltan. En todo caso de
`cambios-por-ruta.sh` y `tests-impactados.sh` se exige además `getExitCode() === 0`. La clave `on` se lee con
`$wf['on'] ?? $wf[true]` (Symfony YAML convierte `on` en `true`; mismo patrón que `tests/Feature/DespliegueEsperaAlCiTest.php:21-29`).
- `cambios-por-ruta.sh`, casos fijos (`with`) → valor de `e2e`; PR a develop salvo indicación:
  a `EVENTO=push` → true, sin llamar a git · b `schedule` → true, sin git · c `EVENTO` sin definir → true, sin git ·
  d PR a `main` + `tests/Unit/X.php` → true, sin git · e `BASE_REF` sin definir + `tests/Unit/X.php` → true, sin git ·
  f `BASE_DEL_PR` vacío → true, `::warning`, sin git · g git falla → true, `::warning` · h diff vacío → true, `::warning` ·
  i `.github/workflows/ci.yml` → true · j `tools/ci/ci-listo.sh` → true · k `tests/Feature/AlgoTest.php` → false ·
  l `tests/Unit/X.php` + `docs/a.md` → false · m `README.md` → false · n `.github/workflows/desplegar.yml` → false ·
  o `.githooks/pre-commit` → false · p `manuales/x.pdf` → false · q `app/Models/Activo.php` → true ·
  r `tests/Feature/AlgoTest.php` + `resources/js/app.ts` → true · s `e2e/tests/login.spec.ts` → true ·
  t `tests/js/x.test.mjs` → true · u `ruta/desconocida.txt` → true · v `testsx/Unit/a.php` → true ·
  w `FAKE_CAMBIOS="\ntests/Unit/X.php\n\ndocs/a.md"` → false · x `tests/Unit/X.php` + línea `::error::inyectada` → la
  salida (stdout+stderr) no contiene `::error::inyectada`.
  «Sin git» = `<tmp>/args` no existe o está vacío. En los casos que llaman a git, `<tmp>/args` contiene
  `-c core.quotePath=false diff --no-renames --name-only <sha>...HEAD` con el sha de `BASE_DEL_PR`. En TODOS los casos
  stdout+stderr no contienen ninguna ruta de `FAKE_CAMBIOS`, y `GITHUB_OUTPUT` tiene exactamente 1 línea `^e2e=(true|false)$`.
- `ci-listo.sh`: JSON base armado desde el YAML: `array_diff(array_keys(jobs), ['ci-listo'])`, cada job
  `{result:"success", outputs:{}}` salvo `cambios.outputs = {e2e:"true"}`. Casos → código de salida:
  todo success → 0, stdout con exactamente `count($jobs)` líneas y cada id una vez como primer campo
  (`preg_split('/\s+/', $l)[0]`) · `e2e` skipped con e2e=false → 0 y su línea contiene `e2e=false` · `e2e` skipped con
  e2e=true → 1 · `e2e` skipped con `cambios.outputs` vacío → 1 · `e2e` skipped sin la clave `cambios` → 1 ·
  `tests` skipped → 1 y la salida contiene `::error::tests skipped` · `seguridad` skipped → 1 · un `failure` → 1 ·
  un `cancelled` → 1 · `tests` con result vacío → 1 · `tests` con result `null` → 1 · `tests` con `"raro"` → 1 ·
  `cambios` failure → 1 · `cambios` skipped → 1 · `NECESIDADES` vacío → 1 · `NECESIDADES` = `no-es-json` → 1.
- Estructura (YAML parseado): `on.pull_request` sin `paths-ignore`; `on.push.paths-ignore` idéntico al de la base
  (lista literal de 6 entradas del diagnóstico); `on.schedule[0].cron` no vacío; `concurrency.cancel-in-progress` ===
  `${{ github.event_name == 'pull_request' }}`; `cambios` sin `needs`, `permissions` ni `continue-on-error`, con
  `fetch-depth: 0`, `outputs.e2e` === `${{ steps.filtro.outputs.e2e }}` y el paso `id: filtro` con los tres `env` exactos
  de arriba y `run` que contiene `tools/ci/cambios-por-ruta.sh`; `e2e.needs` contiene `cambios`, su `if` contiene
  `!cancelled()` y `needs.cambios.outputs.e2e != 'false'`; `tests` y `seguridad` NO dependen de `cambios.outputs`
  (su `if`, si existe, no contiene `needs.cambios`); `ci-listo.needs` ordenado === `array_keys(jobs)` sin `ci-listo`
  ordenado; `ci-listo.if` === `${{ always() }}`; `ci-listo.env.NECESIDADES` (job o paso) === `${{ toJSON(needs) }}`;
  ni `cambios` ni `ci-listo` tienen `permissions` ni `continue-on-error`; el conjunto de pares (job, `name` del paso o del job) con `continue-on-error`
  es idéntico al de `git show c1eb2cd:.github/workflows/ci.yml` (leído vía `Process`); todo `uses:` de `ci.yml` está fijado por SHA de
  40 hex; el test lee `EXENTOS_DE_E2E` del script y exige que ninguna spec de Playwright
  (`e2e/**/*.ts`, `playwright.config.*`) contenga, fuera de comentarios, un prefijo exento (candado de deriva; mensaje
  «saca ese prefijo de EXENTOS_DE_E2E»).

Verificación de la Tarea 1 (primero `--rojo`, luego verde):
`bash -c 'set -e; shellcheck tools/ci/cambios-por-ruta.sh tools/ci/ci-listo.sh; ./vendor/bin/pest tests/Unit/FiltrosPorRutaDelCiTest.php --fail-on-skipped --fail-on-incomplete'`

## Tarea 2: tests impactados en PR, fallo rápido y cachés
`tools/ci/tests-impactados.sh` (bash, `set -uo pipefail`), mismas entradas que `cambios-por-ruta.sh` más `SALIDA`
(archivo). Escribe en `$SALIDA` la lista de archivos de test a pasarle a Pest, uno por línea, o la palabra `TODO`:
1. Mismas reglas 1–2 que `cambios-por-ruta.sh` (no PR, base main, sin base, git falla, diff vacío) → `TODO`.
2. Si TODOS los archivos cambiados calzan `^tests/(Unit|Feature)/[A-Za-z0-9_/]+Test\.php$` y existen en disco →
   esos archivos más `tests/Unit` (los rápidos), ordenados con `LC_ALL=C sort -u`.
3. Cualquier otro archivo (app, config, rutas, base, workflows, dependencias, docs, desconocidos, tests borrados) → `TODO`.
Nunca imprime rutas; solo `::notice::tests impactados: <n>` o `::notice::suite completa`.

`ci.yml`, job `tests`:
- Orden de fallo rápido: Pint → PHPStan → paso nuevo «Arquitectura» (`./vendor/bin/pest tests/Feature/ArquitecturaDelPanelTest.php`)
  → composer audit → migraciones → Pest. Se conserva cada paso existente.
- Paso `id: impacto` antes de Pest: `bash tools/ci/tests-impactados.sh` con los tres `env` de Tarea 1 y
  `SALIDA: ${{ runner.temp }}/tests-impactados.txt`. El checkout de `tests` pasa a `fetch-depth: 0`.
- Pest: `run` = `if [ "$(cat "$RUNNER_TEMP/tests-impactados.txt")" = TODO ]; then php -d memory_limit=1G ./vendor/bin/pest --profile; else mapfile -t A < "$RUNNER_TEMP/tests-impactados.txt"; php -d memory_limit=1G ./vendor/bin/pest --profile "${A[@]}"; fi`.
  Sin `--parallel` ni `--shard`.
- MariaDB de `tests` y de `e2e`: a `options` se agrega `--tmpfs /var/lib/mysql:rw,size=2g`.
- PHPStan: `phpstan.neon` gana `tmpDir: storage/framework/cache/phpstan`; paso `actions/cache` (mismo SHA que `:105`)
  sobre esa ruta, clave `phpstan-${{ runner.os }}-${{ hashFiles('composer.lock','phpstan.neon') }}-${{ github.sha }}` y
  `restore-keys: phpstan-${{ runner.os }}-${{ hashFiles('composer.lock','phpstan.neon') }}-`, antes del paso PHPStan.
- `e2e`: `actions/cache` (mismo SHA) sobre `~/.cache/ms-playwright` con clave que incluye `hashFiles` del lock de npm que
  instala Playwright, antes de instalar navegadores.

Test: se amplía `tests/Unit/FiltrosPorRutaDelCiTest.php` con:
- `tests-impactados.sh`, casos (mismo git falso) → contenido de `$SALIDA`: `push` → `TODO` · PR a main → `TODO` ·
  git falla → `TODO` · diff vacío → `TODO` · solo `tests/Unit/FiltrosPorRutaDelCiTest.php` → esa ruta y `tests/Unit` ·
  `tests/Feature/ArquitecturaDelPanelTest.php` + `tests/Unit/FiltrosPorRutaDelCiTest.php` → las dos y `tests/Unit`, en
  orden C · `tests/Feature/NoExisteTest.php` → `TODO` · `tests/Feature/Ayuda.php` (no termina en Test) → `TODO` ·
  `tests/Unit/FiltrosPorRutaDelCiTest.php` + `app/Models/Activo.php` → `TODO` · `tests/Pest.php` → `TODO` ·
  `tests/Unit/a b Test.php` → `TODO` · `tests/Unit/../../x/EvilTest.php` → `TODO` · línea `::error::inyectada` → `TODO`
  y la salida no la contiene. En todos, stdout+stderr no contienen rutas de `FAKE_CAMBIOS`.
- Estructura: en `tests`, los nombres de paso aparecen en este orden relativo: el de Pint, el de PHPStan, «Arquitectura»,
  el de migraciones, el de Pest; el `run` de Pest contiene `--profile` y `tests-impactados.txt` y no contiene
  `--parallel` ni `--shard`; el paso `id: impacto` tiene los tres `env` y `SALIDA`; las `options` de MariaDB de `tests` y
  `e2e` contienen `--tmpfs /var/lib/mysql`; existe un `actions/cache` con `path` que contiene `phpstan` antes del paso de
  PHPStan y otro con `ms-playwright` en `e2e`; `phpstan.neon` contiene `tmpDir: storage/framework/cache/phpstan`.

Verificación de la Tarea 2 (primero `--rojo`, luego verde):
`bash -c 'set -e; shellcheck tools/ci/cambios-por-ruta.sh tools/ci/tests-impactados.sh tools/ci/ci-listo.sh; T=$(grep -rlE "workflows/" tests --include=*.php | grep -vE "HigieneDeDespliegueTest|WorkflowDeConsolaTest|WorkflowDeDespliegueTest" | LC_ALL=C sort -u); ./vendor/bin/pest tests/Unit/FiltrosPorRutaDelCiTest.php $T --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test tests/Unit/FiltrosPorRutaDelCiTest.php; bash ~/.local/share/arquitecto-carriles/lint-workflows.sh'`

## Tarea 3: base de test perezosa
`tests/Unit/BaseDeTestRapidaTest.php` (solo lee archivos; se excluye a sí mismo del recorrido):
- `EXCEPCIONES` (arreglo del propio test) = los archivos que en la base usan `RefreshDatabase` Y calzan
  `grep -rlE "Schema::(drop|table|create)|DB::statement|DROP TABLE|ALTER TABLE|migrate:|->down\(\)|->up\(\)" tests --include=*.php`
  (hoy, entre otros, `tests/Feature/ActivitylogCincoTest.php:136-177` y
  `tests/Feature/SeudonimizarCorreosDeIngresosFallidosTest.php:224-230`, que hacen DDL: en MariaDB el DDL confirma la
  transacción y con Lazy dejaría el esquema alterado). Esos archivos conservan `RefreshDatabase`, con un comentario del motivo.
- Uno a uno: la lista de archivos que en la base usan el trait se obtiene con
  `git grep -lE "RefreshDatabase::class" c1eb2cd -- tests` (vía `Process`; si git no está, el caso falla, no se salta);
  cada uno, salvo `tests/Pest.php` (línea comentada) y los de `EXCEPCIONES`, debe contener ahora `LazilyRefreshDatabase::class`
  y no contener, fuera de líneas de comentario, `/(?<!Lazily)RefreshDatabase\b/`.
- Ningún archivo de `tests/` fuera de `EXCEPCIONES` usa `RefreshDatabase` sin `Lazily` en una línea que no sea comentario.
- `tests/bootstrap.php` sigue conteniendo `_test`, y la línea de `DB_DATABASE` de `phpunit.xml` es idéntica a la de
  `git show c1eb2cd:phpunit.xml`.
Luego, reemplazo mecánico en `tests/` fuera de `EXCEPCIONES`: `RefreshDatabase` → `LazilyRefreshDatabase` en imports y
usos (`Illuminate\Foundation\Testing`). Si en CI otro test cae por el cambio, se agrega a `EXCEPCIONES` con su motivo.
No se toca `app/` ni ninguna aserción. El efecto real (suite completa verde) solo se comprueba en el CI del PR.

Verificación de la Tarea 3 (primero `--rojo`, luego verde):
`bash -c 'set -e; ./vendor/bin/pest tests/Unit/BaseDeTestRapidaTest.php --fail-on-skipped --fail-on-incomplete; find tests -name "*.php" -print0 | xargs -0 -n1 php -l > /dev/null; ./vendor/bin/pint --test tests'`

## Verificación final
- `bash $S/verificar.sh inv-ci-rapido-r2 final 'red-team-fuzzer .'` y `bash $S/verificar.sh inv-ci-rapido-r2 final 'universal-pattern-detector --with-semgrep .'`.
- El arquitecto empuja `ci/rapido-develop`, abre el PR a develop (no se fusiona antes de que inventario esté en
  producción) y registra con `verificar.sh … final` `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks <N> --watch -R Graneros-Municipalidad/inventario-graneros`
  y la medición después por job (`gh run view <id> --json jobs`). El PR toca `ci.yml`: corre todo y «CI listo» debe salir `pass`.
- Pendiente en el informe (posible solo con el filtro ya en develop): PR borrador que toque solo `tests/Unit/` → Playwright
  `skipping`, Pest acotado, «CI listo» `pass`.
- Schema dump: fuera de alcance de este plan (generarlo exige una base; con 39 migraciones se decide con la medición de
  `--profile` y el tiempo del paso de migraciones del PR).

## Fuera de alcance
- PR #15, #17, GHCR, primer despliegue (otra sesión). `desplegar.yml`, `imagen-base.yml`, credenciales, secretos, permisos.
- Shards de Pest (3–4 min < 15). Saltar Pest por ruta. `release` como disparador (el release es PR a main + push a main,
  que ya corren todo). Schema dump.
- Relajar aserciones o sacar la suite completa del push a develop/main o de la nocturna.

## Crítica
r2 (4-dic): mismo plan y mismo código que `inv-ci-rapido` (commits 819ed57, d26ddc4, 4d470f8 sobre la base a6f5eac). Se rehace solo la evidencia: el `verificacion.txt` del r1 conserva rojos de un comando de la Tarea 2 que el arquitecto corrigió (excluía mal `WorkflowDeDespliegueTest`), y la compuerta exige un slug nuevo (`comprobar-entrega.sh`, regla 3). `revision-1.md` del r1: solo compuertas mecánicas. ARQ_CRITICA_PLAN=0: agy sin sesión, crítica de Codex ya hecha (`../inv-ci-rapido/critica-codex.md`, VEREDICTO: OBJECIONES, aplicadas).
Codex, 4-dic (`critica-codex.md`), 9 objeciones. Aplicadas: 1 (cifras), 3 (motivo de excluir WorkflowDeConsolaTest),
4 y 9 (excepciones DDL, uno a uno, comentario de Pest.php, autoexclusión), 5 (código 0, `cambios` skipped), 6 (`on`),
7 (política `continue-on-error` explícita y candada), 8 (alcance de «suite completa»). La 2 se rechazó al principio por error (el arquitecto no miró el código de salida); el constructor la confirmó
(bloqueo.md, 4-dic) y se aplicó: `WorkflowDeDespliegueTest` sale de la verificación local. Re-sellado solo por ese comando.

PLAN_LISTO
