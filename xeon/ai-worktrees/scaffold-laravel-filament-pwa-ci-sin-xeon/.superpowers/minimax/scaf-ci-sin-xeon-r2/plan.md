# Plan scaf-ci-sin-xeon-r2: atender la revisión 1 y poner la rama al día con develop

Worktree `/home/cesar/ai-worktrees/scaffold-laravel-filament-pwa-ci-sin-xeon`, rama `ci/sin-xeon`, repo
`Graneros-Municipalidad/scaffold-laravel-filament-pwa` (entidad municipal). Ronda anterior: slug `scaf-ci-sin-xeon`
(sellado, construido en el commit `b581086`, revisión 1 = CAMBIOS). Este plan es la ronda r2: no reescribe el anterior.

## Diagnóstico

Medido el 2026-12-10:

- `git rev-list --left-right --count origin/develop...HEAD` → `11 1`: la rama lleva 1 commit propio (`b581086`, quita el
  Xeon de 12 archivos) y está 11 commits detrás de `origin/develop` (parches de dependencias y de CD: `5d9fa05`,
  `d63edfe`, `3e44cad`, `1a959ed`, …). `git merge-tree --write-tree origin/develop HEAD` sale 0: el merge no tiene
  conflictos.
- `origin/develop` sigue con el Xeon: `.github/workflows/ci.yml:46,175,206` tienen
  `runs-on: ${{ vars.RUNNER_CI == 'xeon' && … && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}`. El
  trabajo de la rama no está cubierto por develop (`git cherry origin/develop HEAD` → `+ b581086`).
- Objeción única de `revision-1.md` (CAMBIOS): «`tests/Feature/ImagenBaseLiberaDiscoTest.php:28`: el workflow eliminó
  correctamente las condiciones `runner.environment == 'github-hosted'` en `.github/workflows/imagen-base.yml:49` y
  `:87`, pero el test existente aún exige esas condiciones y fallará. Actualizarlo para esperar `null` y describir que
  el paso corre siempre en `ubuntu-latest`; incorporar explícitamente ese archivo al alcance permitido del plan.»
  Hoy `tests/Feature/ImagenBaseLiberaDiscoTest.php:28` dice
  `->and($pasos[$libera]['if'] ?? null)->toBe("runner.environment == 'github-hosted'")`, y el título del test (línea 10)
  termina en «, solo en GitHub». `git grep -n github-hosted HEAD -- tests .github` devuelve solo esa línea.
- `git grep -nliE "RUNNER_CI|xeon-ci" -- tests` (medido hoy) → `tests/Feature/ImagenBaseTest.php:286` y
  `tests/Unit/CiSinXeonTest.php:20,27`: los dos afirman la AUSENCIA del Xeon (`not->toContain('RUNNER_CI')`,
  `preg_match('/RUNNER_CI|xeon/i', …)` que debe no calzar), así que se excluyen de las búsquedas de este plan.
- El worktree no tiene `vendor/` y este carril no instala dependencias (sin `composer install`): Pest corre en el CI
  de GitHub de la PR. La verificación local es estática (grep, `php -l`, YAML con Python).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es corregir una aserción de test y hacer un merge sin conflictos;
  no hay variación de comportamiento que encapsular.

## Reglas para el constructor

1. TDD: en cada tarea, primero el comando `--rojo` con `bash $S/verificar.sh scaf-ci-sin-xeon-r2 <N> --rojo '<cmd>'`
   (debe salir 0 porque el comando falla), después el cambio mínimo, después el mismo comando sin `--rojo` (exit 0).
   `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (exportada: `verificar.sh` corre el comando con `bash -c`). Toda evidencia pasa por `verificar.sh`.
   Nunca edites `verificacion.txt` a mano.
2. Un commit por tarea, `git commit --only -- <rutas>` (en la Tarea 1 el commit es el de merge: ver su paso), mensaje
   literal dado, en español, sin atribución a IA, sin `--no-verify`, sin variables `*_OMITIR`.
3. Prohibido: Docker, `composer install`, `npm`, `carga-segura`, subir `CARGA_MAX_*`, push, `git reset --hard`,
   rebase, force-push, borrar ramas o worktrees, tocar `.githooks/`, `vendor/`, `main`.
4. No relajes ninguna otra aserción de tests existentes. Solo se tocan los archivos que nombra cada tarea.
5. Si un test o un comando resulta contradictorio con el plan, para, escribe `.superpowers/minimax/scaf-ci-sin-xeon-r2/bloqueo.md`
   con la salida literal y reporta. No improvises fuera del alcance.

## Tarea 1: merge de `origin/develop` en `ci/sin-xeon`

Todos los comandos de este plan se ejecutan DESDE el directorio `/home/cesar/ai-worktrees/scaffold-laravel-filament-pwa-ci-sin-xeon` (sin `-C`); los de `verificar.sh` ya corren en
la raíz del repo.

**Pasos**
1. `git fetch origin`.
2. Comprobación previa, FUERA de `verificar.sh`: `git merge-tree --write-tree origin/develop HEAD >/dev/null`. Si sale
   distinto de 0 (develop avanzó y ahora hay conflicto), escribe `bloqueo.md` con la salida literal y para: no anexes
   evidencia ni intentes el merge.
3. Rojo (primera evidencia de la tarea):
   `bash $S/verificar.sh scaf-ci-sin-xeon-r2 1 --rojo 'test "$(git rev-list --count HEAD..origin/develop)" = 0'`
   (hoy hay 11 commits detrás: el comando falla y verificar.sh sale 0).
4. `git merge --no-ff --no-edit -m "merge: develop entra a ci/sin-xeon (parches de dependencias y de CD)" origin/develop`.
5. Comprobación determinista de que develop no trajo tests que exijan el Xeon (el único archivo de `tests/` con esos
   textos, fuera de los dos que afirman su ausencia, debe ser el de la Tarea 2):
   `test "$(git grep -liE "RUNNER_CI|xeon-ci|github-hosted" -- tests ":!tests/Unit/CiSinXeonTest.php" ":!tests/Feature/ImagenBaseTest.php")" = "tests/Feature/ImagenBaseLiberaDiscoTest.php"`.
   Se corre fuera de `verificar.sh`; si sale distinto de 0, escribe `bloqueo.md` con la salida de
   `git grep -niE "RUNNER_CI|xeon-ci|github-hosted" -- tests ":!tests/Unit/CiSinXeonTest.php" ":!tests/Feature/ImagenBaseTest.php"` y para.

**Tests de aceptación**
- `test "$(git rev-list --count HEAD..origin/develop)" = 0` → exit 0 (rojo hoy: 11).
- Regresión: `git merge-base --is-ancestor b581086 HEAD` → exit 0 (el commit sin-Xeon sigue en la rama).
- Regresión de contenido (no tautológica): `if git grep -nE "xeon-ci|RUNNER_CI" -- .github/workflows; then exit 1; fi` → exit 0.
  Prueba que el merge no reintrodujo el Xeon en los workflows (el comprobador completo corre en la Tarea 2, que puede
  necesitar tocar `.github/`).

**Verificación**
```
bash $S/verificar.sh scaf-ci-sin-xeon-r2 1 'test "$(git rev-list --count HEAD..origin/develop)" = 0 && git merge-base --is-ancestor b581086 HEAD'
```
Comprobación previa, **fuera** de `verificar.sh`: `git grep -nE "xeon-ci|RUNNER_CI" -- .github/workflows`.
- Si no encuentra nada: registrar
  `bash $S/verificar.sh scaf-ci-sin-xeon-r2 1 'if git grep -nE "xeon-ci|RUNNER_CI" -- .github/workflows; then exit 1; fi'`.
- Si encuentra algo y **todas** las coincidencias son líneas `runs-on:`: no se registra en la Tarea 1; se anota la
  salida literal en `.superpowers/minimax/scaf-ci-sin-xeon-r2/notas.md` y el caso lo resuelve la Tarea 2, paso 3
  (cuyo comprobador lo cubre).
- En cualquier otro caso: `bloqueo.md` con la salida literal y PARAR.

**Commit**: el propio commit de merge del paso 4 (mensaje literal
`merge: develop entra a ci/sin-xeon (parches de dependencias y de CD)`). Un merge no admite `--only`: es la única
excepción a la regla 2.

## Tarea 2: el test de la imagen base espera el paso sin condición de runner

**Pasos**
1. Rojo (el test todavía exige la condición vieja):
   `bash $S/verificar.sh scaf-ci-sin-xeon-r2 2 --rojo 'if git grep -n "github-hosted" -- tests .github; then exit 1; fi'`
2. En `tests/Feature/ImagenBaseLiberaDiscoTest.php`, por TEXTO (no por número de línea, que pudo moverse con el merge):
   - reemplazar exactamente `->and($pasos[$libera]['if'] ?? null)->toBe("runner.environment == 'github-hosted'")` por
     `->and($pasos[$libera])->not->toHaveKey('if')`;
   - en el título del `it(...)`, reemplazar exactamente `, solo en GitHub` por `, siempre (el CI corre en ubuntu-latest)`.
   Antes de editar, `grep -cF` de cada texto debe dar `1`; si no, escribe `bloqueo.md` y para.
   El comentario de cabecera (que menciona el Xeon) se mantiene. Nada más cambia en ese archivo.
3. `.github/` tras el merge: si `python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar`
   sale distinto de 0, o `git grep -n github-hosted -- .github` devuelve algo, mira `git grep -niE "RUNNER_CI|xeon" -- .github`:
   si TODAS las coincidencias son líneas `runs-on:`, registra primero el rojo
   `bash $S/verificar.sh scaf-ci-sin-xeon-r2 2 --rojo 'python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar'`
   y luego reemplaza **solo el valor** por `ubuntu-latest` (queda `runs-on: ubuntu-latest`), conservando la
   indentación exacta de la línea original (criterio de `b581086`);
   si alguna no es `runs-on:` (comentario, `env:`, `if:`…), si alguna es una línea que continúa un bloque `runs-on:`
   de varias líneas (`>-`, `|`, lista), si hay `github-hosted`, o si el comprobador sale 1 y `git grep -niE
   "RUNNER_CI|xeon" -- .github` no encuentra nada (la salida `otros=`/`propios=` del comprobador indica el job),
   escribe `bloqueo.md` con la salida literal del comprobador y para. Si el comprobador sale 0 y no hay `github-hosted`, no se toca `.github/`.
4. `php -l tests/Feature/ImagenBaseLiberaDiscoTest.php`.

**Tests de aceptación**
- `git grep -n "github-hosted" -- tests .github` sin coincidencias (rojo hoy: la aserción vieja lo contiene).
- `git grep -niE "RUNNER_CI|xeon-ci" -- tests ":!tests/Unit/CiSinXeonTest.php" ":!tests/Feature/ImagenBaseTest.php"` sin coincidencias (`CiSinXeonTest.php` e `ImagenBaseTest.php`
  afirman la ausencia; en `tests/` no se busca `xeon` a secas porque el comentario de cabecera dice «Xeon»).
- `grep -cF -e "->and(\$pasos[\$libera])->not->toHaveKey('if')" tests/Feature/ImagenBaseLiberaDiscoTest.php` → `1`, y
  `grep -c "toHaveKey('uses')" tests/Feature/ImagenBaseLiberaDiscoTest.php` → `1` (la aserción de `uses` sigue).
- `grep -c "siempre (el CI corre en ubuntu-latest)" tests/Feature/ImagenBaseLiberaDiscoTest.php` → `1`.
- Versión de Pint (condición previa, **fuera** de `verificar.sh`): la de `composer.lock` de esta rama se compara con la
  instalada en el checkout principal con el `php -r` de abajo. Si coinciden (exit 0), se registra con `verificar.sh`
  la línea de Pint. Si difieren (exit 1), **no** se corre Pint en local: se escribe la salida literal («A vs B») en
  `.superpowers/minimax/scaf-ci-sin-xeon-r2/notas.md` y el formato lo confirma solo el CI de la PR. Así no queda en
  `verificacion.txt` ninguna línea con salida distinta de 0 que el plan dé por buena.
- Pint con el binario del checkout principal (sin `composer install`) → exit 0 (solo si la versión coincide).
- El workflow parseado con el mismo `symfony/yaml` del test: exactamente 2 pasos «Liberar disco del runner hospedado»
  (uno en `construir`, otro en `publicar`) y ninguno con `if` → exit 0 (1 = tiene `if`, 2 = falta el job, 3 = no hay 2 pasos).
- Regresión: comprobador sin-Xeon → exit 0; `git grep -niE "RUNNER_CI|xeon" -- .github` sin coincidencias;
  `guardia-runs-on.test.sh` termina en «todos los casos pasan».

**Condición previa de Pint** (fuera de `verificar.sh`; ver aceptación):
```
php -r '$l=json_decode(file_get_contents("composer.lock"),true); $i=json_decode(file_get_contents("/home/cesar/Dev/muni/scaffold-laravel-filament-pwa/vendor/composer/installed.json"),true); $v=fn($ps)=>current(array_column(array_filter($ps,fn($p)=>$p["name"]==="laravel/pint"),"version")); $a=$v(array_merge($l["packages"],$l["packages-dev"])); $b=$v($i["packages"]); echo "$a vs $b\n"; exit($a===$b?0:1);'
```

**Verificación** (cada línea por separado, en este orden; ningún `!` suelto: cada grep negativo es `if …; then exit 1; fi`)
```
bash $S/verificar.sh scaf-ci-sin-xeon-r2 2 'if git grep -n "github-hosted" -- tests .github; then exit 1; fi; if git grep -niE "RUNNER_CI|xeon-ci" -- tests ":!tests/Unit/CiSinXeonTest.php" ":!tests/Feature/ImagenBaseTest.php"; then exit 1; fi; test "$(grep -cF -e "->and(\$pasos[\$libera])->not->toHaveKey('"'"'if'"'"')" tests/Feature/ImagenBaseLiberaDiscoTest.php)" = 1 && test "$(grep -c "toHaveKey('"'"'uses'"'"')" tests/Feature/ImagenBaseLiberaDiscoTest.php)" = 1 && test "$(grep -c "siempre (el CI corre en ubuntu-latest)" tests/Feature/ImagenBaseLiberaDiscoTest.php)" = 1 && php -l tests/Feature/ImagenBaseLiberaDiscoTest.php'
bash $S/verificar.sh scaf-ci-sin-xeon-r2 2 'php /home/cesar/Dev/muni/scaffold-laravel-filament-pwa/vendor/bin/pint --test tests/Feature/ImagenBaseLiberaDiscoTest.php'   # solo si la condición previa de versión salió 0
bash $S/verificar.sh scaf-ci-sin-xeon-r2 2 'php -r '"'"'require "/home/cesar/Dev/muni/scaffold-laravel-filament-pwa/vendor/autoload.php"; $f=Symfony\Component\Yaml\Yaml::parseFile(".github/workflows/imagen-base.yml"); $n=0; foreach(["construir","publicar"] as $j){ if(!isset($f["jobs"][$j]["steps"])){exit(2);} foreach($f["jobs"][$j]["steps"] as $p){ if(($p["name"]??"")==="Liberar disco del runner hospedado"){ $n++; if(array_key_exists("if",$p)){exit(1);} } } } exit($n===2?0:3);'"'"'
bash $S/verificar.sh scaf-ci-sin-xeon-r2 2 'python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar || exit 1; if git grep -niE "RUNNER_CI|xeon" -- .github; then exit 1; fi; bash .github/scripts/guardia-runs-on.test.sh | tail -1 | grep -q "todos los casos pasan"'
```

**Commit** (comando literal). Si el paso 3 tocó `.github/`, corre antes `git diff --name-only -- .github` y agrega
esas rutas, y solo esas, después de `tests/Feature/ImagenBaseLiberaDiscoTest.php`:
```
git commit --only \
  -m "test(ci): la imagen base libera disco siempre, sin condición de runner hospedado" \
  -m "El CI corre siempre en ubuntu-latest desde que salió el Xeon; el test aún exigía la condición runner.environment == 'github-hosted' que b581086 quitó del workflow y habría fallado en el CI." \
  -- tests/Feature/ImagenBaseLiberaDiscoTest.php
```
Solo si `git diff --name-only -- .github` no está vacío, se agrega un tercer `-m` literal antes de `--`:
`-m "Además fija runs-on: ubuntu-latest en los jobs que develop trajo con el Xeon."`

## Tarea final

El constructor:
```
bash $S/verificar.sh scaf-ci-sin-xeon-r2 final 'red-team-fuzzer .'
bash $S/verificar.sh scaf-ci-sin-xeon-r2 final 'universal-pattern-detector --with-semgrep .'
```
Salida 1 = hallazgo alto. «Ajeno» = hallazgo en un archivo fuera de `git diff --name-only origin/develop...HEAD`:
se anota en `.superpowers/minimax/scaf-ci-sin-xeon-r2/notas.md` con la línea literal y se sigue (no bloquea). Solo
bloquea un hallazgo alto en `tests/Feature/ImagenBaseLiberaDiscoTest.php` o en un archivo de `.github/` tocado por
este plan: ese se corrige dentro de la Tarea 2 o, si no se puede, `bloqueo.md`.

El arquitecto (no el constructor), tras push y PR a `develop`:
```
bash $S/verificar.sh scaf-ci-sin-xeon-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/scaffold-laravel-filament-pwa'
```
(Pest completo, PHPStan nivel 8 y el resto de la suite corren en ese CI; sin esa evidencia verde no se revisa.)
Además, el arquitecto registra que el test focal corrió y pasó en ese CI (no basta «CI verde» general):
```
bash $S/verificar.sh scaf-ci-sin-xeon-r2 final 'r=$(GH_TOKEN="$(gh auth token --user muni-graneros)" gh run list -R Graneros-Municipalidad/scaffold-laravel-filament-pwa --branch ci/sin-xeon --workflow ci.yml --commit "$(git rev-parse HEAD)" --json databaseId -q ".[0].databaseId") && test -n "$r" && GH_TOKEN="$(gh auth token --user muni-graneros)" gh run view "$r" -R Graneros-Municipalidad/scaffold-laravel-filament-pwa --log | grep -F "liberan disco antes de preparar buildx, siempre (el CI corre en ubuntu-latest)" | grep -cE "✓" | grep -qx 2'
```
(2 casos pasados: construir y publicar; se cuentan solo las líneas de caso con `✓`, no la cabecera `PASS`; un caso
fallido sale con `⨯` y el conteo baja). Si el test no aparece en el log, no se revisa.

## Fuera de alcance

- `php86-base` (plan aparte de la imagen PHP 8.6; no se construye aquí).
- Documentos fuera de `.github/` que citan `RUNNER_CI` o el Xeon (docs/, README, `.ai/`).
- La variable `RUNNER_CI` del repo/organización y relanzar PR de dependabot.
- Merge a `develop` si la revisión marca zona sensible (CI lo es); nunca `main`, release ni despliegue.

## Sellado forzado (César, 10-dic, ronda extra)

La ronda extra de crítica Opus trajo dos objeciones, ambas menores (comandos de verificación; no cambian diseño ni
seguridad), aplicadas así:
1. El conteo del test focal en el log del CI no podía cumplirse (el título dice «liberan», y contaba la cabecera
   `PASS`): la Tarea final filtra por el título nuevo literal con `grep -F` y cuenta solo líneas `✓` (`grep -qx 2`).
2. La Tarea 1 no decía qué hacer si el merge trae el Xeon en un workflow nuevo: el `git grep` corre primero fuera de
   `verificar.sh`; vacío → se registra; solo líneas `runs-on:` → `notas.md` y lo resuelve la Tarea 2 paso 3; otro caso
   → `bloqueo.md`.

PLAN_LISTO
