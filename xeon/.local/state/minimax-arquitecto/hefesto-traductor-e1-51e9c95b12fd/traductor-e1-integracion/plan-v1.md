# traductor-e1-integracion — integrar origin/develop en feature/traductor-e1 (PR #182)

Repo: `Hefesto-spa/hefesto-scaffold` · worktree: `/home/cesar/ai-worktrees/hefesto-traductor-e1` · rama: `feature/traductor-e1`
Ronda nueva (rN) sobre el carril traductor: el último plan cerrado fue `traductor-acciones-r2` (revision-2 APROBADO,
verificación final `rojo=0 exit=0` x3). Este plan NO cambia el traductor: solo trae `develop` a la rama y resuelve los
conflictos de la fusión, para que la PR #182 deje de estar `CONFLICTING` y su CI corra de verdad.

## Datos de cliente: no

## Diagnóstico (medido el 2026-12-10)

1. **Divergencia.** `git fetch origin develop` → `origin/develop` = `8b0321ca655caa2be13d2ec341715f1e7d660e09`.
   `git rev-list --left-right --count origin/develop...HEAD` → `493  142` (493 commits atrás, 142 adelante).
   Dos bases de fusión: `c4830398…` y `07da5036…` (por eso los conflictos traen marcas anidadas `<<<<<<<<< Temporary merge branch`).
2. **Tamaño real del conflicto** (`git merge-tree --write-tree --name-only origin/develop HEAD`, rc=1, árbol `a1df8177`;
   no hizo falta worktree temporal: merge-tree no toca el working tree). Solo **5 archivos** en conflicto:
   - `.github/workflows/ci.yml:276-290` (árbol fusionado) — el conflicto es solo el **comentario** antes del paso
     `Pest`. En la rama (`HEAD:.github/workflows/ci.yml:202-210`) el paso `Pest` lleva `env: COMPOSER_GH_TOKEN` y un
     `run: |` que exporta `COMPOSER_AUTH`; develop lo sacó a propósito (el token solo entra a la instalación sin scripts
     ni plugins). En el árbol de `merge-tree` (líneas 291-292) git ya aplicó sin conflicto el lado de develop: `Pest`
     queda sin `env` y con `run: php -d memory_limit=1G ./vendor/bin/pest`. El comentario correcto es el de develop y el
     paso tiene que quedar **sin** `env`/`COMPOSER_AUTH` (lo comprueba una verificación YAML, no solo la vista).
   - `.github/workflows/data-py.yml:71-86` — paso «Instalar dependencias (uv.lock)». develop:
     `uv sync --locked --extra requerimientos --extra importer`; rama: `uv sync --locked --all-extras` (para traer el extra
     `traductor`). develop eligió extras explícitos a propósito (commit ff53da04: no cargar al motor con dependencias que no
     usa). Resolución: extras explícitos de develop **más** `--extra traductor`, que necesitan los tests de
     `data-py/tests/traductor` (importan `tree_sitter`: `data-py/src/hefesto_data/traductor/lector/arbol.py` y 6 más).
   - `data-py/pyproject.toml:16-37` y `:53-83` — develop movió `[project.optional-dependencies]` (requerimientos +
     importer, sangría de 2 espacios) arriba de `[dependency-groups]`; la rama lo tiene abajo de `[project.scripts]` con
     un tercer extra `traductor`. Resolución: **una sola** tabla `[project.optional-dependencies]` en la posición de
     develop, con `requerimientos`, `importer` (tal cual develop) y `traductor` (de la rama), sangría de 2 espacios.
   - `data-py/uv.lock` — 5 bloques en conflicto; no se edita a mano: se toma el de develop y se regenera con `uv lock`.
   - `tests/Generador/CiDelNucleoTest.php:176-191` — la aserción del comando `uv sync` de data-py.yml: tiene que coincidir
     con la resolución de data-py.yml.
   Se auto-fusionan sin conflicto (verificar igual): `.github/workflows/generador.yml`,
   `tests/Generador/ImportadorNoViajaAProyectosTest.php`.
3. **composer.json/composer.lock son iguales** en HEAD y develop (solo cambian `package.json`/`package-lock.json`): el
   `vendor/` del worktree sirve para Pest y PHPStan tras la fusión.
4. **CI de la PR.** Los 16 checks en `fail` de 2-3 s del 3-dic (runs 47147105817…47147106215) **no corrieron**: la
   anotación del job 144398049253 dice literalmente «The job was not started because recent account payments have failed
   or your spending limit needs to be increased». Hoy el CI de la org corre (runs 48610093579, 48609571938 del 10-dic en
   `success`). Además, con la PR en `CONFLICTING` GitHub no puede armar el merge ref. Tras esta fusión y el push, el CI
   corre de nuevo.
5. **Zona sensible.** La resolución toca `.github/workflows/` (regex `(^|/)\.github/workflows/` de
   `zonas-sensibles.txt`) y la fusión trae de develop rutas sensibles: el resultado esperado es PR abierta con CI verde y
   SIN merge, pendiente de confirmación de otra casa.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una fusión de ramas con resolución de 5 conflictos de
  configuración; no hay código nuevo ni acoplamiento que resolver.

## Reglas para el constructor

- Trabaja SOLO en `/home/cesar/ai-worktrees/hefesto-traductor-e1`. Nunca `cd`: usa `git -C <ruta>` y `env -C <ruta>`.
  `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación va con
  `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion <N|final> [--rojo] '<cmd>'`.
- Prohibido: `git reset --hard`, `git rebase`, `git push` (lo hace el arquitecto), `--force`, borrar ramas o worktrees,
  `--no-verify`, `*_OMITIR=1`, `SKIP_PREPUSH`, Docker, subir `CARGA_MAX`, editar `verificacion.txt` a mano, tocar
  `~/.claude/**`, tocar otros worktrees (`hefesto-r7-whatsapp*`, `hefesto-req-portal*` son de otras sesiones).
- **Excepción a `git commit --only`:** git no permite un commit parcial durante una fusión. El commit de fusión se hace
  con `git -C <ruta> commit --no-edit -F <archivo-mensaje>` SOLO después de comprobar que no hay nada staged fuera de lo
  que trae la fusión (el worktree está limpio hoy). `.superpowers/` está en `.gitignore:54`: la carpeta
  `.superpowers/minimax/traductor-e1-integracion/**` (plan, `verificacion.txt`, archivos auxiliares) **no** entra al
  commit de fusión ni se agrega con `-f`; queda sin versionar.
- **El bloque de Verificación de la Tarea 1 se corre ANTES del `git commit`** (con la fusión staged). Después del
  commit solo se corren las líneas marcadas «tras el commit».
- No resolver con `-X ours`/`-X theirs` globales: cada uno de los 5 archivos se resuelve como dice la Tarea 1.
- Hooks: `core.hooksPath=.githooks`; el que corre al commitear es `.githooks/pre-commit` (gitleaks sobre lo staged,
  Pint sobre los `.php` staged con `git add` de lo que cambie, PHPStan sobre los `.php` staged dentro de los `paths` de
  `phpstan.neon`). Con la fusión staged son cientos de archivos de develop: puede tardar. Si el hook RECHAZA (salida
  distinta de 0 con hallazgos de gitleaks o PHPStan): NO rodearlo; anotar la salida literal en
  `.superpowers/minimax/traductor-e1-integracion/bloqueo.md` y parar. Si el hook se CORTA por tiempo o memoria (kill,
  OOM, timeout de la herramienta Bash), anotarlo en `bloqueo.md` como **bloqueo de entorno** (no de código), con la
  salida literal, y parar. Nunca `--no-verify` ni `*_OMITIR`.
- **Conflicto semántico** (un test focal falla por algo que no es de estos 5 archivos), en este orden exacto:
  (a) igual se hace el commit de fusión con los 5 conflictos resueltos (git no permite un commit parcial durante una
  fusión); (b) se corren `fusion-ok` y `arbol-intacto`; (c) se hace el arreglo mínimo, con su test, en un commit aparte
  `git commit --only -- <rutas>` explicándolo en el mensaje; (d) se repite **en serie** el bloque completo de
  Verificación de la Tarea 1 con las mismas cadenas de comando (la compuerta exige el último verde de cada comando),
  **salvo** las dos que miran el índice y tras el commit quedarían vacías (verdes que no prueban nada):
  `git diff --cached --check -- …` y `git diff --cached --name-only … | xargs -0 -r ./vendor/bin/pint --test && echo pint-premerge-ok`.
  Esas dos ya quedaron verdes antes del commit de fusión y **no** se repiten; en su lugar se registran estos comandos
  nuevos (cadenas distintas), sobre el commit del arreglo:
  `git diff --check HEAD~1 HEAD && echo check-arreglo-ok` y
  `git diff --name-only --diff-filter=ACMR -z HEAD~1 HEAD -- '*.php' | xargs -0 -r ./vendor/bin/pint --test && echo pint-arreglo-ok`.
  Tras el arreglo, `arbol-intacto` ya no se repite (compara el commit de fusión, que es `HEAD~1`): si se vuelve a
  correr, se compara contra `HEAD~1^{tree}`. Si la corrección exige rediseño, parar y reportarlo en `bloqueo.md`.
- Si un test de este plan es contradictorio con el código, parar y reportarlo; no cambiar el test para que pase.
- Commits en español, sin atribución a IA (nada de `Co-Authored-By`).

## Tarea 1 — fusionar origin/develop (8b0321ca) y resolver los 5 conflictos

**Pasos**

1. `git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 fetch origin` (antes del rojo, para que el objeto exista).
2. Rojo (la rama todavía no contiene develop; el `cat-file` evita que un objeto inexistente, rc 128, pase por rojo):
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion 1 --rojo 'git cat-file -e 8b0321ca655caa2be13d2ec341715f1e7d660e09^{commit} && git merge-base --is-ancestor 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD'`
   (debe salir 0 = el comando falló como se esperaba).
2b. `git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 merge --no-ff --no-commit 8b0321ca655caa2be13d2ec341715f1e7d660e09`
   (sale 1 por los conflictos; el mensaje depende del locale). Registrar la lista exacta:
   `env -C <ruta> bash $S/verificar.sh traductor-e1-integracion 1 'test "$(git diff --name-only --diff-filter=U | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/data-py.yml data-py/pyproject.toml data-py/uv.lock tests/Generador/CiDelNucleoTest.php " && echo cinco-conflictos'`.
   Si sale distinto de 0 (hay más o menos conflictos), parar y anotar la lista en `bloqueo.md`.
   `tests/Generador/ImportadorNoViajaAProyectosTest.php` no está en conflicto: develop cambió su línea 56 y la rama no
   (medido: `git show 8b0321ca:tests/Generador/ImportadorNoViajaAProyectosTest.php | grep -n "uv sync"` →
   `:56 …toContain('uv sync --locked --extra requerimientos --extra importer')`), así que queda la de develop, que es un
   prefijo del comando del paso 4 y pasa. Lo comprueba la línea `importador-sin-all-extras` de la Verificación.
3. `.github/workflows/ci.yml`: dejar el comentario de develop, sin marcas (manda el literal de abajo, que es el texto de
   `git show 8b0321ca:.github/workflows/ci.yml:276-277` justo antes de `- name: Pest`, medido por el arquitecto; si
   difiriera, manda develop y lo comprueba la línea `comentario-de-develop`), y el paso `Pest` exactamente así
   (nombre, **sin** `env`, `run` de una línea). Si por cualquier motivo el `env: COMPOSER_GH_TOKEN` o el
   `export COMPOSER_AUTH` de la rama quedaron en ese paso, quitarlos aunque git no los marque:
   ```yaml
         # El test que sondea los vcs privados (`composer show --all`) se salta sin
         # token a propósito: el token solo entra a la instalación sin scripts ni plugins.
         - name: Pest
           run: php -d memory_limit=1G ./vendor/bin/pest
   ```
4. `.github/workflows/data-py.yml`, paso `Instalar dependencias (uv.lock)`, queda exactamente:
   ```yaml
         - name: Instalar dependencias (uv.lock)
           # requerimientos (develop), importer (scaffold import) y traductor (tree-sitter): los tests de pytest usan los tres
           run: uv sync --locked --extra requerimientos --extra importer --extra traductor
   ```
5. `data-py/pyproject.toml`: entre el bloque `dependencies = [...]` de `[project]` y `[dependency-groups]` queda una única
   tabla; y entre `[project.scripts]` y `[tool.hatch.build.targets.wheel]` no queda ninguna `optional-dependencies`.
   `requerimientos` e `importer` se copian **byte a byte** de `git show 8b0321ca:data-py/pyproject.toml`; el literal de
   abajo es orientativo para esos dos (manda develop, y lo hace cumplir `pyproject-igual-a-develop-mas-traductor`);
   `traductor` sí va exactamente así:
   ```toml
   [project.optional-dependencies]
   requerimientos = [
     "httpx>=0.27,<1",
     "uvicorn[standard]>=0.30,<1",
   ]
   importer = [
     "anthropic>=2.14,<3",
     "fastapi>=0.165,<1",
     "jsonschema>=4.23,<5",
     "pyyaml>=6.0.2,<7",
     "sqlglot>=30.35,<31",
   ]
   traductor = [
     "jsonschema>=4.23,<5",
     "tree-sitter>=0.26,<0.27",
     "tree-sitter-typescript>=0.23.2,<0.24",
   ]
   ```
6. `data-py/uv.lock`: `git -C <ruta> checkout --theirs -- data-py/uv.lock` (el de develop) y regenerar con la MISMA
   versión de uv que fija el CI (`version: "0.13.8"` en data-py.yml y ci.yml; el uv local es 0.13.5):
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1/data-py uvx --from uv==0.13.8 uv lock`. No editar el lock a mano.
7. `tests/Generador/CiDelNucleoTest.php` (test `data-py corre al integrar en develop…`): la aserción queda
   ```php
       expect(ordenesDe($pasos))->toContain('uv sync --locked --extra requerimientos --extra importer --extra traductor')
           ->not->toContain('--all-extras')
           ->toContain('uv run --no-sync mypy')
           ->toContain('uv run --no-sync pip-audit');
   ```
8. Comprobar que no quedan marcas: `git -C <ruta> diff --check` y
   `! git -C <ruta> grep -nE '^(<<<<<<<|=======$|>>>>>>>|\|\|\|\|\|\|\|)' -- .github data-py/pyproject.toml data-py/uv.lock tests/Generador/CiDelNucleoTest.php`.
9. `git -C <ruta> add -- .github/workflows/ci.yml .github/workflows/data-py.yml data-py/pyproject.toml data-py/uv.lock tests/Generador/CiDelNucleoTest.php`
   y registrar `env -C <ruta> bash $S/verificar.sh traductor-e1-integracion 1 'test -z "$(git diff --name-only --diff-filter=U)" && echo sin-conflictos'`.
10. Sincronizar el venv con el lock nuevo usando el MISMO uv 0.13.8 y dejar evidencia:
    `env -C <ruta> bash $S/verificar.sh traductor-e1-integracion 1 'env -C data-py uvx --from uv==0.13.8 uv sync --locked --extra requerimientos --extra importer --extra traductor && git diff --quiet -- data-py/uv.lock && echo sync-sin-reescribir-lock'`.
    (Los `uv run --no-sync` de abajo solo usan el venv ya sincronizado: no resuelven ni tocan el lock.)

**Tests de aceptación** (todos existentes; el rojo es el paso 2)

- Rojo hoy: `git cat-file -e 8b0321ca…^{commit} && git merge-base --is-ancestor 8b0321ca… HEAD` (sale 1 antes de la
  fusión, 0 después).
- Paso `Pest` de `ci.yml` sin token (rojo si se conserva el `env`/`run` de la rama): el comando YAML de la Verificación
  (`jobs.tests.steps[name=Pest]` sin `env` y con `run` exacto `php -d memory_limit=1G ./vendor/bin/pest`).
- `pyproject.toml` con una sola tabla de extras y sangría de 2 espacios (línea `pyproject-ok` de la Verificación).
- `tests/Generador/CiDelNucleoTest.php` › «data-py corre al integrar en develop…»: aserción del paso 7 (verde tras la
  resolución; rojo si data-py.yml y el test no coinciden).
- `tests/Generador/Importador/CiInstalaUvTest.php` y `tests/Generador/ImportadorNoViajaAProyectosTest.php` (vienen de
  develop / auto-fusionados): verdes.
- `tests/Generador/Traductor` completo (suite del traductor de la rama): verde sobre la base fusionada.
- data-py: `uv lock --locked` con uv 0.13.8 (lock coherente con pyproject y aceptado por el uv del CI), `pytest`
  **completo** (como el CI: incluye `test_requerimientos_*`, `test_paridad_nucleo.py`, `test_hefesto_crud_*`, que dependen
  del extra `requerimientos`), `ruff check .`, `ruff format --check .`, `mypy`: verdes.

**Verificación** (cada línea con `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion 1 '<cmd>'`)

Se corre ANTES del commit, con la fusión staged:

(Las líneas que ya traen comillas simples se pasan a `verificar.sh` escapándolas con `'\''`, sin cambiar el comando.
Las que usan `<(...)` necesitan bash: `verificar.sh` corre el comando con bash; si no, envolverlas en `bash -c`.)

```
git diff --cached --check -- .github/workflows/ci.yml .github/workflows/data-py.yml data-py/pyproject.toml tests/Generador/CiDelNucleoTest.php
php -r 'require "vendor/autoload.php"; $s=Symfony\Component\Yaml\Yaml::parseFile(".github/workflows/ci.yml")["jobs"]["tests"]["steps"]; foreach($s as $p){ if(($p["name"]??"")==="Pest"){ exit(isset($p["env"]) || trim($p["run"])!=="php -d memory_limit=1G ./vendor/bin/pest" ? 1 : 0);} } exit(1);' && echo pest-sin-token
! grep -nE '^    "' data-py/pyproject.toml && test "$(grep -c '^\[project.optional-dependencies\]' data-py/pyproject.toml)" = 1 && test "$(grep -n '^\[project.optional-dependencies\]' data-py/pyproject.toml | cut -d: -f1)" -lt "$(grep -n '^\[dependency-groups\]' data-py/pyproject.toml | cut -d: -f1)" && python3 -c 'import tomllib;e=tomllib.load(open("data-py/pyproject.toml","rb"))["project"]["optional-dependencies"];assert set(e)=={"requerimientos","importer","traductor"}' && echo pyproject-ok
! git grep -nE '^(<<<<<<<|=======$|>>>>>>>|\|\|\|\|\|\|\|)' -- .github data-py/pyproject.toml data-py/uv.lock tests/Generador/CiDelNucleoTest.php
diff <(git show 8b0321ca655caa2be13d2ec341715f1e7d660e09:.github/workflows/ci.yml | grep -B2 -- '- name: Pest$') <(grep -B2 -- '- name: Pest$' .github/workflows/ci.yml) && echo comentario-de-develop
python3 -c 'import tomllib,subprocess;d=tomllib.loads(subprocess.check_output(["git","show","8b0321ca655caa2be13d2ec341715f1e7d660e09:data-py/pyproject.toml"]).decode());e=tomllib.load(open("data-py/pyproject.toml","rb"));t=e["project"]["optional-dependencies"].pop("traductor");assert t==["jsonschema>=4.23,<5","tree-sitter>=0.26,<0.27","tree-sitter-typescript>=0.23.2,<0.24"];assert e==d' && echo pyproject-igual-a-develop-mas-traductor
bash tools/security/check-toolchain-pins.sh && echo pins-ok
git diff --cached --name-only --diff-filter=ACMR -z -- '*.php' | xargs -0 -r ./vendor/bin/pint --test && echo pint-premerge-ok
~/bin/carga-segura e1i-1-stanpre -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress generador/Traductor
env -C data-py uvx --from uv==0.13.8 uv --version
~/bin/carga-segura e1i-1-lock013 -- env -C data-py uvx --from uv==0.13.8 uv lock --locked
! grep -n -- '--all-extras' tests/Generador/ImportadorNoViajaAProyectosTest.php .github/workflows/data-py.yml && echo importador-sin-all-extras
~/bin/carga-segura e1i-1-ci -- php -d memory_limit=1G vendor/bin/pest --fail-on-skipped tests/Generador/CiDelNucleoTest.php tests/Generador/Importador/CiInstalaUvTest.php tests/Generador/ImportadorNoViajaAProyectosTest.php
~/bin/carga-segura e1i-1-tr -- env TRADUCTOR_EXIGIR_POS=1 php -d memory_limit=1G vendor/bin/pest --fail-on-skipped tests/Generador/Traductor
~/bin/carga-segura e1i-1-wf -- php -d memory_limit=1G vendor/bin/pest --fail-on-skipped tests/Generador/CiInstalaElCompiladorTypeSpecTest.php tests/Generador/PlantillasDeWorkflowsDePresetsTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php
~/bin/carga-segura e1i-1-py -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uvx --from uv==0.13.8 uv run --no-sync pytest
~/bin/carga-segura e1i-1-ruff -- env -C data-py uvx --from uv==0.13.8 uv run --no-sync ruff check .
~/bin/carga-segura e1i-1-fmt -- env -C data-py uvx --from uv==0.13.8 uv run --no-sync ruff format --check .
~/bin/carga-segura e1i-1-mypy -- env -C data-py uvx --from uv==0.13.8 uv run --no-sync mypy
~/bin/carga-segura e1i-1-audit -- env -C data-py uvx --from uv==0.13.8 uv run --no-sync pip-audit
```

Los 4 tests de `tests/Feature` que también leen workflows (`CiInstalaNodeParaGenerarConConsolaTest`,
`ComposerEnElBuildTest`, `PuertaDeAccesibilidadCiTest`, `WorkflowDeDespliegueTest`) usan la base `sistema_test`
(`phpunit.xml:31`, MariaDB) y Docker está prohibido: NO se corren en local, quedan **solo CI** (ver Fuera de alcance).
Toda línea de este bloque tiene que terminar verde: no hay salida «anotar y seguir» con una línea roja.
Si `pyproject-igual-a-develop-mas-traductor` falla por una clave distinta de `optional-dependencies`, NO quitar
contenido de la rama para que pase: parar ANTES de commitear y anotar en `bloqueo.md` las claves que difieren
(diff de los dos dicts de `tomllib`), para que el arquitecto decida.
`pint-premerge-ok` o `e1i-1-stanpre` en rojo: parar ANTES de commitear, dejar la fusión en stage (sin
`git merge --abort`) y anotar en `bloqueo.md` la salida literal, si los errores vienen de archivos de develop o de la
rama, para que el arquitecto decida.
`TRADUCTOR_EXIGIR_SANDBOX=1` es obligatorio: sin él `data-py/tests/traductor/conftest.py:31-34` convierte en skip la
falta de Node, bwrap o carga-segura, y un skip no es verde.

**Árbol antes del commit** (el pre-commit corre Pint sobre todos los `.php` staged y hace `git add` de lo que cambie:
puede alterar en silencio código de develop dentro del commit de fusión):
`git -C <ruta> write-tree > /home/cesar/ai-worktrees/hefesto-traductor-e1/.superpowers/minimax/traductor-e1-integracion/arbol-pre.txt`
(carpeta ignorada por git; nunca en /tmp).

**Commit** (commit de fusión, ver excepción en Reglas): mensaje literal en un archivo dentro de la misma carpeta del
slug y `git -C <ruta> commit --no-edit -F <archivo>`:

```
Merge de develop (8b0321ca) en feature/traductor-e1: la PR #182 llevaba 493 commits de atraso

Cinco conflictos: ci.yml solo en un comentario (queda el de develop, el Pest no
lleva token); data-py.yml instala los extras explícitos de develop más traductor,
que necesita tree-sitter para tests/traductor; pyproject.toml queda con una sola
tabla de extras (requerimientos, importer, traductor) donde la puso develop;
uv.lock regenerado con uv lock sobre el de develop; CiDelNucleoTest asegura el
comando nuevo.
```

Tras el commit (únicas líneas que se corren después):
- El MISMO comando del rojo del paso 2, ahora sin `--rojo` (cierra el par rojo→verde de la compuerta):
  `env -C <ruta> bash $S/verificar.sh traductor-e1-integracion 1 'git cat-file -e 8b0321ca655caa2be13d2ec341715f1e7d660e09^{commit} && git merge-base --is-ancestor 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD'`
- `env -C <ruta> bash $S/verificar.sh traductor-e1-integracion 1 'git merge-base --is-ancestor 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD && git log -1 --format=%P HEAD | wc -w | grep -qx 2 && echo fusion-ok'`
- `env -C <ruta> bash $S/verificar.sh traductor-e1-integracion 1 'test "$(git rev-parse HEAD^{tree})" = "$(cat .superpowers/minimax/traductor-e1-integracion/arbol-pre.txt)" && echo arbol-intacto'`
  Si difieren (Pint tocó algo), parar y anotar `git diff $(cat …/arbol-pre.txt) HEAD --stat` en `bloqueo.md`.

## Tarea final

Cada línea con `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion final '<cmd>'`:

```
~/bin/carga-segura e1i-f-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress generador/Traductor
~/bin/carga-segura e1i-f-pint -- ./vendor/bin/pint --test tests/Generador/CiDelNucleoTest.php
~/bin/carga-segura e1i-f-bandit -- env -C data-py uvx --from uv==0.13.8 uv run --no-sync bandit -q -r src
~/bin/carga-segura e1i-f-rtf -- bash -c 'git diff --name-only --diff-filter=ACMR -z 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD -- "*.php" "*.py" "*.ts" "*.js" ":!tests" ":!data-py/tests" | xargs -0 -r -n1 red-team-fuzzer'
~/bin/carga-segura e1i-f-upd -- bash -c 'git diff --name-only --diff-filter=ACMR -z 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD -- "*.php" "*.py" "*.ts" "*.js" ":!tests" ":!data-py/tests" | xargs -0 -r -n1 universal-pattern-detector --with-semgrep'
test "$(git log --first-parent --format=%B 3799064c3ad1195d03f516880328b870f738f38a..HEAD | grep -ciE 'co-authored|generated with')" = 0 && echo sin-atribucion
test -z "$(git status --porcelain --untracked-files=no -- . ':!.superpowers')" && echo limpio
```

Sin alternativas en tiempo de ejecución (una marca roja no se retira de `verificacion.txt`):
- PHPStan local, en la Tarea 1 y en la final, es **solo** el acotado a `generador/Traductor`; el análisis completo
  (nivel 8) lo hace el CI de GitHub (`ci-github.sh`).
- Los escáneres reciben solo los archivos de código que, tras la fusión, difieren de develop
  (`git diff 8b0321ca HEAD`, sin `tests/`): es el código que esta PR aporta. Un archivo idéntico al de develop no entra
  (ya se revisó allá). Un hallazgo alto (salida 1) en ese conjunto es de este diff: parar y reportar en `bloqueo.md`
  con la línea literal.

**Verificación en GitHub (la corre el arquitecto, no el constructor):** tras `git push origin feature/traductor-e1`
(sin force), `env -C <ruta> bash $S/verificar.sh traductor-e1-integracion final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha '"$(git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 rev-parse HEAD)"`
(ruta absoluta: `$S` no está exportada dentro de `verificar.sh`; el sha se expande antes, en la shell del arquitecto)
y comprobar que `gh pr view 182 -R Hefesto-spa/hefesto-scaffold --json mergeable` dice `MERGEABLE`. Luego `revisar`.

## Fuera de alcance

- Cualquier cambio funcional al traductor, a los emisores o a los planes anteriores.
- Actualizar `package.json`/`package-lock.json` más allá de lo que trae develop.
- Sacar la PR de borrador, hacer merge a develop (zona sensible: queda abierta), release o tag.
- Facturación de GitHub Actions (el bloqueo del 3-dic ya no aplica hoy).
- Los 4 tests de `tests/Feature` que leen workflows necesitan MariaDB: se validan solo en el CI de GitHub.
- Los tests de `data-py/tests/traductor` que requieren Node, bwrap o carga-segura solo se ejercitan en la verificación
  local (`e1i-1-py` con `TRADUCTOR_EXIGIR_SANDBOX=1`); el job `calidad` de `data-py.yml` no instala Node ni bwrap y
  `conftest.py:3-4,31-34` los salta: un CI verde no es cobertura de esos tests.
- `pyproject-igual-a-develop-mas-traductor` exige igualdad con develop fuera del extra `traductor`: medido el 10-dic,
  la rama no cambió ninguna otra sección de `data-py/pyproject.toml` respecto de develop (solo la tabla de extras),
  así que la aserción no obliga a borrar nada de la rama.

## Sellado forzado (César, 10-dic, ronda extra)

La ronda extra de crítica Opus trajo seis objeciones. Ninguna es mayor nueva; aplicadas así:
1. `ImportadorNoViajaAProyectosTest` vs `--all-extras`: medido, develop ya cambió su línea 56 a
   `--extra requerimientos --extra importer` (prefijo del comando del paso 4), la rama no la tocó → queda la de develop.
   Agregada la nota al paso 2b y la línea `importador-sin-all-extras`. (Comprobación adicional, no cambia diseño.)
2. Efecto en proyectos generados (preset `polars`): **falso positivo con evidencia**. `presets/polars/Preset.php:18-23`
   copia `data-py/` y `data-py.yml` tal cual (`CopiarDirectorio`/`CopiarArchivo`), así que el `pyproject.toml` del
   proyecto declara el extra `traductor` y `uv sync --locked --extra traductor` no puede fallar allí. Que el CI de un
   proyecto generado instale un extra cuyo código no viaja es el mismo patrón que develop ya eligió para `importer`
   (`--extra importer`, que tampoco viaja: `ImportadorNoViajaAProyectosTest.php:11-46`); ff53da04 lo hizo para no cargar
   el **motor** (dependencias de `[project]`), no el CI. No cambia el diseño.
3. `$S` sin exportar y `<HEAD>` sin resolver en la verificación de GitHub: ruta absoluta y sha expandido.
4. uv mezclado: las seis líneas `uv run --no-sync` pasan a `uvx --from uv==0.13.8 uv run --no-sync`.
5. Escáneres: acotados a lo que difiere de develop tras la fusión (`8b0321ca HEAD`).
6. `requerimientos`/`importer` se copian byte a byte de develop; el literal es orientativo para esos dos.

PLAN_LISTO
