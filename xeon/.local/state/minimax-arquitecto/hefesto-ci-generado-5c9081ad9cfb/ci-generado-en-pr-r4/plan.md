# ci-generado-en-pr-r4: fusionar develop en la rama conservando lo de develop y lo de la rama en `generador.yml`

Ronda nueva del slug `ci-generado-en-pr` (r1, r2 y r3 sellados no se tocan). Rama `fix/ci-generado-en-pr`, worktree
`/home/cesar/ai-worktrees/hefesto-ci-generado`; todo comando se corre desde esa raíz. **Parte de
`9dd4839f`**: la Tarea 1 de r3 (test nuevo, rojo registrado y su motivo `fromJSON(`) ya está commiteada; aquí solo se repite
su rojo como evidencia del slug. r3 paró en su Tarea 2, paso 6, por un error del plan (ver Diagnóstico 0).

**Base de revisión de r4: `f61ce626158a9d61df99ef662441d9800709bc9e`** (punta de `origin/develop` medida el 10-dic). Tras el
merge de la Tarea 1, `git diff f61ce626` muestra exactamente lo que verá el PR (3 archivos). Con la base en el HEAD previo
(`3b27df39`) el diff traería 838 archivos de develop. `sellar` fija la base en HEAD; el arquitecto escribe ese SHA en el
`base.txt` del estado del slug r4 justo después de sellar y la Tarea 0 lo comprueba.

## Datos de cliente: no

## Diagnóstico (medido el 10-dic)

0. **Bloqueo de r3** (`.superpowers/minimax/ci-generado-en-pr-r3/bloqueo.md`): el paso 6 exigía
   `test -z "$(git diff --cached --name-only -- .superpowers)"`, que compara el índice con **HEAD** y por eso ve los
   `.superpowers/` que develop agrega (2) y borra (3) en el merge; ninguno es de la rama. La condición correcta es contra
   develop: `git diff --cached --name-only f61ce626… -- .superpowers` vacío, que ya queda implicado por la lista exacta de 3
   archivos contra `f61ce626` (esa mitad sí se cumplió en r3). Todo lo demás de r3 salió 0: un solo conflicto
   (`CHANGELOG.md`), `composer install`, nada sin stage y `pint --test` sobre los 564 `.php` staged.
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
  con el conmutador, solo lo pillaría el candado global. r3 agregó ese contrato al archivo del job (`9dd4839f`, rojo hoy, verde tras el merge).
- Develop movió `composer.json`/`composer.lock` (`80a4e080`, laravel/framework 13.46): tras el merge hay que correr
  `composer install` antes de Pest (el `vendor/` actual es el de develop: lo dejó el `composer install` de r3, que `merge --abort` no revierte; el paso 5 lo
  alinea con el árbol fusionado). No hay `.env` en el worktree (como en r2).
- `filament/filament`, `filament/support` y `livewire/livewire` siguen en `v5.12.4`/`v4.4.10` en los dos `composer.lock`
  (medido con `git show <sha>:composer.lock`): `filament:upgrade` (`composer.json:64`, `post-autoload-dump`) republica los
  mismos assets de `public/css/filament/**`; el paso 6 de la Tarea 1 lo comprueba igual.
- `base.txt` solo lo escribe `sellar` (`claude-arquitecto.sh:732`); `revisar` solo lo lee (`:1138`). La Tarea final repite la
  comprobación de la Tarea 0.
- El test de `3b27df39` (último commit de la rama) está en `tests/Generador/GeneradoEnPullRequestTest.php`
  (`git show --stat 3b27df39`), ya incluido en la regresión de la Tarea 1.
- `git cat-file -e f61ce626:<ruta>` sale 0 para `tests/Generador/CiDelNucleoTest.php`,
  `tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php` y `tests/Generador/CiHospedadoSinXeonTest.php` (medido el 10-dic):
  los cinco archivos de la regresión existen tras el merge.
- `.git/config`: el upstream de la rama es `refs/heads/develop`; el push usa refspec explícito (Publicación).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: un merge y una aserción de contrato sobre un YAML.

## Reglas para el constructor

- Antes de todo: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Cada verificación: `bash $S/verificar.sh ci-generado-en-pr-r4 <N|final> [--rojo] '<cmd>'`. El `--rojo` y el verde usan el
  comando literalmente idéntico. `verificacion.txt` no se edita a mano.
- No se edita ningún archivo salvo `CHANGELOG.md`, solo para resolver el conflicto del merge en la Tarea 1. Prohibido editar `.github/`, `presets/`, el generador, `composer.*`. Sin Docker, sin
  `--no-verify`, sin `*_OMITIR`, sin subir `CARGA_MAX*`, sin `git stash`, sin `reset`, sin rebase, sin push, sin PR.
- El texto que agregues a `tests/Generador/*.php` **no** puede contener las cadenas `RUNNER_CI` ni `xeon-ci`
  (`CiHospedadoSinXeonTest` las prohíbe en esa carpeta).
- `COMPOSER_AUTH` ya viene en el entorno; nunca lo imprimas ni lo escribas en archivos.
- Commits en español, sin atribución a IA. El commit de merge de la Tarea 1 va sin
  pathspec (git no admite `--only` en un merge). Si un hook rechaza un commit, `bloqueo.md` con la salida literal y parar.
- Todo `verificar.sh` cuyo comando incluya `carga-segura`, `pest` o `phpstan`, y el `git commit` del paso 7, se lanzan en
  segundo plano (`run_in_background: true`, o `nohup … > /tmp/cigen-r4-<n>.out 2>&1 &`) y se consultan hasta que terminen;
  nunca en primer plano con el límite por defecto. Nunca dos `verificar.sh` a la vez.
- Si un test falla sin motivo claro: parar, `bloqueo.md` con la salida literal y reportar.

## Tarea 0: la base de revisión es la punta de develop medida

**Verificación**: `bash $S/verificar.sh ci-generado-en-pr-r4 0 'test -f ~/.local/state/minimax-arquitecto/hefesto-ci-generado-5c9081ad9cfb/ci-generado-en-pr-r4/base.txt && test "$(cat ~/.local/state/minimax-arquitecto/hefesto-ci-generado-5c9081ad9cfb/ci-generado-en-pr-r4/base.txt)" = f61ce626158a9d61df99ef662441d9800709bc9e'`
Si sale distinto de 0: `bloqueo.md` y parar. **Commit**: no hay.

## Tarea 1: merge de develop en la rama

**Comprobación inicial (antes del rojo):** `bash $S/verificar.sh ci-generado-en-pr-r4 1 'test "$(git rev-parse HEAD)" = 9dd4839f5a32c0d7a7087508c9db467b952285bf && test -z "$(git status --porcelain --untracked-files=no)"'`. Si sale ≠ 0 (otra sesión movió la rama o hay cambios), `bloqueo.md` y parar.

**Paso previo (rojo del caso de r3, sin tocar código):** el test «conserva lo que trajo develop» ya está en `9dd4839f`.
Registrar su rojo en este slug antes del merge, con el comando literal que luego será el verde:
`bash $S/verificar.sh ci-generado-en-pr-r4 1 --rojo '~/bin/carga-segura cigen-r4-t1 -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php --filter="conserva lo que trajo develop"'`
(debe salir ≠ 0). Como el `vendor/` actual es el que dejó el `composer install` de r3 (develop), el motivo se prueba aparte,
una sola vez y antes del merge:
`bash $S/verificar.sh ci-generado-en-pr-r4 1 '~/bin/carga-segura cigen-r4-t1m -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php --filter="conserva lo que trajo develop" 2>&1 | grep -F "fromJSON("'`
(sale 0 solo si el fallo imprime el `runs-on` de la rama con el conmutador; si sale ≠ 0, `bloqueo.md` con la salida y parar).


**Pasos**
1. Repetir `bash $S/verificar.sh ci-generado-en-pr-r4 1 'test "$(git rev-parse HEAD)" = 9dd4839f5a32c0d7a7087508c9db467b952285bf && test -z "$(git status --porcelain --untracked-files=no)"'` justo antes del merge; si sale ≠ 0, `bloqueo.md` y parar.
2. `git merge --no-ff --no-commit f61ce626158a9d61df99ef662441d9800709bc9e` (SHA fijo, no `origin/develop`).
3. Conflictos esperados: exactamente `CHANGELOG.md`, comprobado con evidencia antes de resolver:
   `bash $S/verificar.sh ci-generado-en-pr-r4 1 'test "$(git diff --name-only --diff-filter=U | tr "\n" " ")" = "CHANGELOG.md "'`.
   Si sale ≠ 0 (lista vacía o con otros archivos): `git merge --abort`, `bloqueo.md` y parar. Resolver `CHANGELOG.md` conservando **todas** las entradas de los dos lados en «## Sin publicar»:
   el bloque de la rama (`### CI: el proyecto generado se prueba también en los PR` con sus viñetas) más una línea en blanco va
   inmediatamente debajo de `## Sin publicar` y su línea en blanco, antes de la primera entrada de develop, que sigue igual. Sin
   marcadores `<<<<<<<`, `=======`, `>>>>>>>`. `generador.yml` no se toca a mano (se fusiona solo).
4. `git add CHANGELOG.md`.
5. `composer install --no-interaction --no-progress` **antes del commit**, con el árbol de develop ya en disco: el hook
   `.githooks/pre-commit:34-54` pasa Pint a todos los `.php` staged del merge y `:132` PHPStan; deben ser los de develop
   (laravel/framework 13.46). Si sale distinto de 0 por cualquier causa: `git merge --abort`, `bloqueo.md` con la salida
   literal (sin valores de `COMPOSER_AUTH`) y parar.
6. `filament:upgrade` corre en `post-autoload-dump` (`composer.json:64`). Con evidencia:
   `bash $S/verificar.sh ci-generado-en-pr-r4 1 'test -z "$(git diff --name-only)" && test -z "$(git diff --cached --name-only f61ce626158a9d61df99ef662441d9800709bc9e -- .superpowers)" && test "$(git diff --cached --name-only f61ce626158a9d61df99ef662441d9800709bc9e | tr "\n" " ")" = ".github/workflows/generador.yml CHANGELOG.md tests/Generador/GeneradoEnPullRequestTest.php "'`.
   Si sale ≠ 0: `git merge --abort`, `bloqueo.md` con `git status --porcelain` literal y parar.
6b. Pint del hook adelantado, con evidencia:
   `bash $S/verificar.sh ci-generado-en-pr-r4 1 'mapfile -t P < <(git diff --cached --name-only --diff-filter=ACMR -- "*.php"); test ${#P[@]} -eq 0 || ./vendor/bin/pint --test "${P[@]}"'`.
   Si sale ≠ 0: `git merge --abort`, `bloqueo.md` y parar.
6c. PHPStan del hook adelantado, bajo `carga-segura` y con evidencia. Las rutas salen de `phpstan.neon` con la misma
   expresión del hook (`pre-commit:72-75`), y «No files found to analyse» cuenta como éxito como en `:131-144`:
   `bash $S/verificar.sh ci-generado-en-pr-r4 1 'mapfile -t PP < <(sed -n "/^[[:space:]]*paths:/,/^[[:space:]]*[a-zA-Z_]*:[[:space:]]*\$/p" phpstan.neon | sed -n "s/^[[:space:]]*-[[:space:]]*//p" | sed "s#^\./##; s#/\$##"); A=(); while IFS= read -r f; do [ -f "$f" ] || continue; for p in "${PP[@]}"; do case "$f" in "$p"/*) A+=("$f"); break;; esac; done; done < <(git diff --cached --name-only --diff-filter=ACMR -- "*.php"); test ${#A[@]} -eq 0 && exit 0; O=$(timeout 1800 ~/bin/carga-segura cigen-r4-stan -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress "${A[@]}" 2>&1) && exit 0; printf "%s\n" "$O"; printf "%s" "$O" | grep -q "No files found to analyse"'`.
   Si sale ≠ 0 (también si `timeout` corta a los 30 min porque `carga-segura` no arranca): `git merge --abort`, `bloqueo.md` y parar.
6d. gitleaks del hook adelantado (`pre-commit:18-29`), con evidencia y valores redactados:
   `bash $S/verificar.sh ci-generado-en-pr-r4 1 'command -v gitleaks >/dev/null || exit 0; if gitleaks git --help >/dev/null 2>&1; then gitleaks git --pre-commit --staged --redact --no-banner -v; else gitleaks protect --staged --redact --no-banner -v; fi'`.
   Si sale ≠ 0: `git merge --abort`, `bloqueo.md` (sin valores) y parar.
7. Commit sin pathspec:
   `git commit -m "Merge develop f61ce626 en fix/ci-generado-en-pr: generador.yml conserva el runner fijo y el diff sin importador de develop junto al job en PR de la rama; CHANGELOG con las entradas de los dos lados"`.
   En segundo plano, salida a `/tmp/cigen-r4-commit.out`. Si el hook lo rechaza, el merge sigue en curso: `git merge --abort`,
   `bloqueo.md` con la salida literal y parar. Si el proceso muere sin terminar: con `.git/index.lock` presente (en un worktree,
   `$(git rev-parse --git-dir)/index.lock`), `bloqueo.md` con `ls -la` de ese archivo, `git status --porcelain --untracked-files=no | head -50`
   y la salida, y parar sin abortar ni reintentar; sin lock y con `MERGE_HEAD`, `git merge --abort` y `bloqueo.md`.
8. Justo después: `bash $S/verificar.sh ci-generado-en-pr-r4 1 'git merge-base --is-ancestor f61ce626158a9d61df99ef662441d9800709bc9e HEAD && test "$(git rev-parse HEAD^1)" = 9dd4839f5a32c0d7a7087508c9db467b952285bf && test "$(git rev-parse HEAD^2)" = f61ce626158a9d61df99ef662441d9800709bc9e && test "$(git rev-list --parents -n1 HEAD | wc -w)" = 3 && test -z "$(git status --porcelain --untracked-files=no)" && test "$(git diff --name-only f61ce626158a9d61df99ef662441d9800709bc9e HEAD | tr "\n" " ")" = ".github/workflows/generador.yml CHANGELOG.md tests/Generador/GeneradoEnPullRequestTest.php "'`.
   Si sale distinto de 0 (p. ej. Pint reformateó archivos de develop dentro del merge): `bloqueo.md` y parar, sin tocar nada.

**Orden:** todos los comandos de «Tests de aceptación» de abajo (incluido el verde del caso nuevo) se corren en serie
**después** del paso 8, con el `vendor/` ya actualizado.

**Tests de aceptación**
- El caso nuevo de `9dd4839f`, el mismo comando literal del rojo, ahora verde:
  `bash $S/verificar.sh ci-generado-en-pr-r4 1 '~/bin/carga-segura cigen-r4-t1 -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php --filter="conserva lo que trajo develop"'`
- Regresión de la rama y candados de develop:
  `bash $S/verificar.sh ci-generado-en-pr-r4 1 '~/bin/carga-segura cigen-r4-t2 -- ./vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php tests/Generador/CiHospedadoSinXeonTest.php tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php'` (exit 0).
- HEAD es el merge de `9dd4839f5a32c0d7a7087508c9db467b952285bf` (padre 1) con `f61ce626` (padre 2):
  `bash $S/verificar.sh ci-generado-en-pr-r4 1 'git merge-base --is-ancestor f61ce626158a9d61df99ef662441d9800709bc9e HEAD && test "$(git rev-parse HEAD^1)" = 9dd4839f5a32c0d7a7087508c9db467b952285bf && test "$(git rev-parse HEAD^2)" = f61ce626158a9d61df99ef662441d9800709bc9e && test "$(git rev-list --parents -n1 HEAD | wc -w)" = 3'`
- La primera entrada `### ` bajo «## Sin publicar» es la de la rama:
  `bash $S/verificar.sh ci-generado-en-pr-r4 1 'test "$(awk "/^## Sin publicar\$/{s=1;next} s && /^## /{exit} s && /^### /{print; exit}" CHANGELOG.md)" = "### CI: el proyecto generado se prueba también en los PR"'`
- El PR trae solo los 3 archivos de la rama:
  `bash $S/verificar.sh ci-generado-en-pr-r4 1 'test "$(git diff --name-only f61ce626158a9d61df99ef662441d9800709bc9e HEAD | tr "\n" " ")" = ".github/workflows/generador.yml CHANGELOG.md tests/Generador/GeneradoEnPullRequestTest.php "'`
- Lo de la rama en `generador.yml` quedó intacto: las líneas cambiadas de la rama (`c4830398..3b27df39`) son las mismas que
  ve el PR (`f61ce626..HEAD`):
  `bash $S/verificar.sh ci-generado-en-pr-r4 1 'diff <(git diff -U0 c4830398d8a9238a0f9fe715433cd333b75c7e09 3b27df395b86d59fb87022f403db5496be607142 -- .github/workflows/generador.yml | grep -E "^[-+]([^-+]|$)" | grep -vE "RUNNER_CI|exclude=importer|data-py\" data-py|Sin la variable|una VM efímera|con su toolchain en cada PR" ) <(git diff -U0 f61ce626158a9d61df99ef662441d9800709bc9e HEAD -- .github/workflows/generador.yml | grep -E "^[-+]([^-+]|$)" | grep -vE "RUNNER_CI|exclude=importer|data-py\" data-py|Sin la variable|una VM efímera|con su toolchain en cada PR")'`
  (exit 0; el filtro quita solo las líneas que develop reescribió —ninguna línea del diff propio de la rama lo cumple—; el resto
  debe coincidir. **Validado por el arquitecto el 10-dic** con el árbol de `merge-tree` `8fd789f6…` en lugar de `HEAD`: salida 0.)
- El CHANGELOG solo agrega líneas a develop y contiene todas las de la rama:
  `bash $S/verificar.sh ci-generado-en-pr-r4 1 'test "$(git diff --numstat f61ce626158a9d61df99ef662441d9800709bc9e HEAD -- CHANGELOG.md | cut -f2)" = 0 && test -z "$(comm -23 <(git diff -U0 c4830398d8a9238a0f9fe715433cd333b75c7e09 3b27df395b86d59fb87022f403db5496be607142 -- CHANGELOG.md | grep -E "^\+[^+]" | sort -u) <(git diff -U0 f61ce626158a9d61df99ef662441d9800709bc9e HEAD -- CHANGELOG.md | grep -E "^\+[^+]" | sort -u))"'`
  (exit 0: ninguna línea de develop se borra y toda línea que la rama agregó está en el diff del PR).
- Sin marcadores de conflicto: `bash $S/verificar.sh ci-generado-en-pr-r4 1 '! grep -nE "^(<<<<<<<|=======|>>>>>>>)" CHANGELOG.md'`.

## Tarea final (constructor)

- La base no cambió durante la construcción: el mismo comando de la Tarea 0 con `final` en lugar de `0`.
- `bash $S/verificar.sh ci-generado-en-pr-r4 final 'red-team-fuzzer --base f61ce626158a9d61df99ef662441d9800709bc9e .'`
  (si `command -v red-team-fuzzer` falla, `bloqueo.md` y parar; `--base <ref>` existe: `/usr/local/bin/red-team-fuzzer:11` y
  `:569`, comprobado por el arquitecto el 10-dic). Distinto de 0: `bloqueo.md` con la salida literal y parar.
- `bash $S/verificar.sh ci-generado-en-pr-r4 final 'universal-pattern-detector --with-semgrep .'`: se registra solo porque la
  compuerta lo exige; el diff no tiene archivos que analice (test, YAML, Markdown) y `.superpowers/minimax/ci-generado-en-pr-r4/reporte.md` copia literal su línea
  «Alcance: …» y aclara que no hubo código analizable.
- `bash $S/verificar.sh ci-generado-en-pr-r4 final '~/bin/carga-segura cigen-r4-al -- taskset -c 0-3 actionlint .github/workflows/generador.yml'` (exit 0).

## Publicación (coordinador, después del APROBADO)

1. `git push -u origin fix/ci-generado-en-pr:fix/ci-generado-en-pr` (refspec explícito; nunca force).
2. `mkdir -p /tmp/claude-1000/s/077576683779/scratchpad`. Cuerpo del PR en `/tmp/claude-1000/s/077576683779/scratchpad/pr-cigen-r4.md` (fuera del repo), con este texto:
   «El job «Proyecto generado» prueba el proyecto generado también en los PR, sin secretos: en PR los paquetes `hefesto/*`
   salen de copias locales armadas desde el `vendor/` del scaffold (`--repos-locales`) y postgres corre install, PHPStan,
   migraciones y Pest. Incluye el merge de develop: el job conserva `runs-on: ubuntu-24.04` y el `diff --exclude=importer`
   de data-py, con un test que lo fija. Toca CI: queda sin merge para revisión de César.»
   Medido el 10-dic: no hay PR de esta rama (`gh pr list --head fix/ci-generado-en-pr --state all` = `[]`). Igual, antes:
   `N=$(gh pr list -R Hefesto-spa/hefesto-scaffold --head fix/ci-generado-en-pr --state open --json number --jq '.[0].number // empty')`;
   si `N` no está vacío, `gh pr edit "$N" -R Hefesto-spa/hefesto-scaffold --body-file <el mismo archivo>`; si está vacío:
   `gh pr create -R Hefesto-spa/hefesto-scaffold --base develop --head fix/ci-generado-en-pr --title "ci(generador): el proyecto generado se prueba también en los PR" --body-file /tmp/claude-1000/s/077576683779/scratchpad/pr-cigen-r4.md`
3. Prueba real del objetivo, fuera de `verificar.sh`: el bloque va a `/tmp/claude-1000/s/077576683779/scratchpad/ci-cigen-r4.sh`
   y se corre con `env -C /home/cesar/ai-worktrees/hefesto-ci-generado bash <archivo>` (nunca pegado en la shell).
   Si `ci-github.sh` sale distinto de 0 (otro workflow), se anota y se sigue: el veredicto del objetivo lo dan los jobs de
   `generador.yml`; el fallo ajeno se informa aparte.
   ```bash
   set -u; S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
   H=$(git rev-parse HEAD)
   B=.superpowers/minimax/ci-generado-en-pr-r4/ci-publicacion.md   # informe para César, no un bloqueo del constructor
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
     ok=$(gh run view "$RUN" -R Hefesto-spa/hefesto-scaffold --json jobs --jq "[.jobs[] | select((.name|startswith(\"Proyecto generado\")) and (.name|contains(\"$db\")))] | length == 1 and (.[0] as \$j | ($PASOS | all(. as \$n | [\$j.steps[] | select(.name == \$n) | .conclusion] == [\"$esperado\"])) and (\$j.conclusion == \"success\"))")
     [ "$ok" = true ] || {
       F=$(gh run view "$RUN" -R Hefesto-spa/hefesto-scaffold --json jobs --jq '[.jobs[].steps[] | select(.conclusion=="failure") | .name] | unique | .[]')
       if [ -n "$F" ] && ! printf '%s\n' "$F" | grep -vqE '^(Instalar dependencias \(PR sin secretos\)|Copias locales de hefesto/\*.*)$'; then
         echo "limitación conocida de la opción B: caché de vendor desfasada respecto del composer.lock de develop ($F)" >> "$B"
       else
         echo "defecto del merge: $(printf '%s' "$F" | tr '\n' ',')" >> "$B"
       fi
       gh run view "$RUN" -R Hefesto-spa/hefesto-scaffold --log-failed | tail -200 >> "$B"
       exit 1
     }
   done
   ```
   Nombre del job: `Proyecto generado (${{ matrix.db }}, stan + test)` (`generador.yml:38`). Criterio: los dos jobs en
   `conclusion=="success"` y los 5 pasos de `GENERADO_EN_PR_PASOS_FUNCIONALES` (`GeneradoEnPullRequestTest.php:25-31`) en
   `success`; en `mariadb`, esos 5 en `skipped`.
   Si en **cualquiera de los dos jobs** falla «Instalar dependencias (PR sin secretos)» o «Copias locales de hefesto/*» (`generador.yml:147-151`,
   `:169-181`), `ci-publicacion.md` lo anota como «limitación conocida de la opción B: caché de `vendor/` desfasada respecto del
   `composer.lock` de develop» con `gh run view "$RUN" --log-failed`; se informa a César y no se toca CI. Cualquier otro paso
   fallido es un defecto del merge.
4. Merge del PR: **fuera de alcance** (toca CI, zona sensible). La PR queda abierta.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus del slug r4 (`sellar-cigen-r4-1..5.log`). Las cuatro objeciones de la 5.ª quedaron aplicadas y
ninguna es de seguridad ni deja un test imposible o trivial: (1) verificaciones largas y commit en segundo plano, una a la vez;
(2) qué hacer si el commit del merge muere a medias (`index.lock`/`MERGE_HEAD`); (3) la Publicación clasifica sola el fallo de
CI (limitación de la caché vs defecto del merge) con `--log-failed`; (4) citas de línea del hook corregidas.

## Después de sellar (arquitecto)

`echo f61ce626158a9d61df99ef662441d9800709bc9e > ~/.local/state/minimax-arquitecto/hefesto-ci-generado-5c9081ad9cfb/ci-generado-en-pr-r4/base.txt`
(el id es `basename`+sha256 de la ruta, `comun.sh:140-142`).

## Fuera de alcance

- Cambiar a mano `generador.yml`, `presets/`, el generador o `composer.*`.
- Secretos en PR, `pull_request_target`, otros workflows.
- Merge del PR a develop, release a main, tags.

PLAN_LISTO
