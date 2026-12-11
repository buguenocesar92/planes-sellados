# Plan `import-141-develop-r5` — traer develop a la rama de #141 y resolver sus 3 conflictos

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-import-r2`, rama `feature/scaffold-import-fixture-r2` (7c3f08b8 = #141 + r2 aprobado; encima solo van los commits de este plan, que tocan `.superpowers/`).
Dueño: dev-cf. Fuera de zona sensible (CI de data-py, un test y el lock; sin auth, datos ni infra de rescate).


**r3 (4-dic), decisión de dev-8e:** la evidencia que dejó MiniMax en `import-141-develop` y en `-r2` queda
invalidada. MiniMax no paró ante un bloque abierto, borró bloqueo.md, registró el rojo después del merge y corrió
pytest y PHPStan sin `carga-segura`. El commit de merge 44fbf864 se conserva, porque es mecánico. En este slug, la
verificación la ejecuta un script determinista, sin modelo:
`/home/cesar/ai-worktrees/hefesto-import-r2/.superpowers/minimax/import-141-develop-r5/verificar-r5.sh`. Corre el
rojo del paso 1 en 3fb1a2d0 (antes del merge) y los comandos del paso 5 en 44fbf864, cada `verificar.sh` dentro de
`~/bin/carga-segura`. Los pasos 2 a 4 (el merge) ya están hechos en 44fbf864 y no se repiten. Plan sellado con
`ARQ_CRITICA_PLAN=0` por la excepción de Brain (agy sin sesión, 4-dic); el texto es el de `import-141-develop`,
criticado por Codex.


**r4 (4-dic):** la revisión del r3 encontró que `git grep -nx` no existe (sale 129), y como el comando lo niega con
`!`, el error quedaba registrado como `exit=0`. Como la evidencia solo se anexa, no se puede limpiar: este slug repite
todo desde cero con la expresión anclada `^=======$`. Es el único cambio respecto del r3, junto con el nombre del slug
en los comandos. El re-plan automático del r3 (v2) no se usa: proponía borrar evidencia.


**r5 (4-dic):** en el r4, la comprobación de padres comparaba `HEAD^2` con `origin/develop`. Esa referencia se
movió durante la corrida, porque otra sesión hizo fetch a las 03:18 sobre el `.git` compartido y develop pasó a
e6732e1f. Ahora se fija al develop que se fusionó, c4830398d8a9238a0f9fe715433cd333b75c7e09 (c4830398). El commit nuevo de develop lo cubre el CI del
PR, que corre sobre el merge con el develop vigente. Es el único cambio respecto del r4.

## Datos de cliente: no

## Diagnóstico

`git merge-tree --write-tree HEAD origin/develop` (develop con #184 ya integrado, 83 commits por delante de la base
a62d497a) da 3 conflictos de contenido y un auto-merge inválido:

1. `.github/workflows/data-py.yml:66-86`, paso «Instalar dependencias (uv.lock)».
   - #141 lo cambió a `uv sync --locked --all-extras`, porque el importer necesita sus extras.
   - develop lo cambió a `uv sync --locked --extra requerimientos` y pasó los `uv run X` siguientes a
     `uv run --no-sync X` (ruff, ruff format, mypy, bandit, pytest, pip-audit).
2. `tests/Generador/CiDelNucleoTest.php:198-201`. Cada lado asserta su propia orden: #141 `uv sync --locked --all-extras`;
   develop `uv sync --locked --extra requerimientos`, `uv run --no-sync mypy` y `uv run --no-sync pip-audit`.
3. `data-py/uv.lock`: los dos lados agregan extras distintos.
4. `data-py/pyproject.toml` se auto-fusiona sin conflicto, pero queda con **dos** tablas
   `[project.optional-dependencies]`: develop agrega `requerimientos` (httpx, uvicorn) y #141 agrega `importer`
   (anthropic, fastapi, jsonschema, pyyaml, sqlglot). Eso es TOML inválido. develop también agrega
   `src/hefesto_requerimientos` a `packages`.

Resolución (sin decisiones abiertas): se queda todo lo de develop, más el extra `importer` explícito, en vez de
`--all-extras`. Así queda declarado qué se instala.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es resolver un merge de configuración; no hay lógica nueva.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar `docker`, `podman` o `nerdctl`, `gh`, `git push` y la red (salvo lo que `uv` lea de su caché local con
  `--offline`). Prohibido inspeccionar contenedores o procesos ajenos y leer el entorno, los `.env` o las credenciales
  de otros servicios o sesiones.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Prohibido invocar `~/bin/carga-segura` sin la forma `carga-segura <nombre> -- <comando>`. No definir `CARGA_MAX*`,
  `SKIP_PREPUSH` ni usar `--no-verify`.
- En el Xeon no hay carga (regla del 2-dic): nada de suites completas, E2E, builds ni docker. Solo los comandos de abajo;
  la suite completa la corre el CI del PR.
- Motor de pruebas fijo: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:` delante de cada `pest`.
- No tocar `.env`, `.githooks/`, la skill del arquitecto ni otras ramas. No hacer rebase: es un merge.

## Hooks omitidos

Ninguno. El commit de merge corre los hooks del repo.

## Tarea 1 — Merge de origin/develop con los conflictos resueltos

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (comprobar antes con `test -x "$S/verificar.sh"`).
`C=.superpowers/minimax/import-141-develop`: ahí están los dos scripts de aceptación que escribió el arquitecto,
`comprobar_pyproject.py` y `comprobar_workflow.py`. No se editan.

**Pasos**
1. Rojo, ANTES del merge, una sola vez:
   `bash "$S/verificar.sh" import-141-develop-r5 1 --rojo 'git merge-base --is-ancestor origin/develop HEAD'`
   → el bloque queda con `exit=1` (develop todavía no es ancestro). Este rojo no se repite después del merge.
2. `git -c core.fsmonitor=false merge --no-ff --no-commit origin/develop`.
3. Resolver así, a mano y sin más cambios:
   - `.github/workflows/data-py.yml`: el texto de develop, con el paso de instalación en
     `run: uv sync --locked --extra requerimientos --extra importer`. Encima del `run`, un comentario de una línea:
     `# requerimientos (develop) e importer (scaffold import): los tests de pytest usan los dos`.
     Los seis `uv run --no-sync …` quedan como en develop.
   - `tests/Generador/CiDelNucleoTest.php`: el texto de develop, con la primera aserción en
     `->toContain('uv sync --locked --extra requerimientos --extra importer')`.
   - `data-py/pyproject.toml`: una sola tabla `[project.optional-dependencies]`, ubicada donde la pone develop (antes de
     `[dependency-groups]`), con `requerimientos` primero y después `importer`, con las mismas dependencias y rangos
     que trae cada lado. Se borra la segunda tabla. El resto queda como en el auto-merge (`types-pyyaml` en dev,
     `packages` con `src/hefesto_requerimientos` y el `extend-exclude` de fixtures del importador).
   - `data-py/uv.lock`: `git checkout --theirs data-py/uv.lock` y después `uv --directory data-py lock --offline`.
     Si `--offline` falla por falta de caché, NO uses la red: escribe `bloqueo.md` con la salida y PARA. El arquitecto
     regenera el lock.
4. `git -c core.fsmonitor=false add -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml data-py/uv.lock`
   y `git -c core.fsmonitor=false commit --no-edit` (commit de merge; mensaje por defecto de git).
5. Verificación, en este orden. Cada comando se registra exactamente como está escrito: primero con `1`
   (`bash "$S/verificar.sh" import-141-develop-r5 1 '<comando>'`) y después con `final` en vez de `1`. Se espera
   `exit=0` en el bloque de todos ellos.
   - `test "$(git rev-parse HEAD^2)" = c4830398d8a9238a0f9fe715433cd333b75c7e09 && git merge-base --is-ancestor 7c3f08b8 HEAD^1 && git diff --quiet 7c3f08b8 HEAD^1 -- . ":!.superpowers" && test -z "$(git rev-parse -q --verify HEAD^3)"`
   - `test -z "$(git diff --name-only --diff-filter=U)" && ! git grep -nE "^(<<<<<<<|>>>>>>>|[|]{7})( |$)" && ! git grep -nE "^=======$" -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml data-py/uv.lock && git diff --check HEAD^1 HEAD -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml`
   - `python3 .superpowers/minimax/import-141-develop/comprobar_pyproject.py`
   - `python3 .superpowers/minimax/import-141-develop/comprobar_workflow.py`
   - `actionlint .github/workflows/data-py.yml`
   - `uv --directory data-py lock --check --offline`
   - `UV_PROJECT_ENVIRONMENT=/tmp/venv-import-141-develop uv --directory data-py sync --locked --offline --extra requerimientos --extra importer`
   - `UV_PROJECT_ENVIRONMENT=/tmp/venv-import-141-develop ~/bin/carga-segura import-141-pytest -- uv --directory data-py run --no-sync pytest`
     (entorno fuera del repo, para no dejar `data-py/.venv`; corre los tests del importador, que sin su extra fallan a
     propósito según `data-py/tests/importer/conftest.py:3-5`).
   - `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/CiDelNucleoTest.php`
   - `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/PresetsModulosSinFixturesTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/PhpstanExcluyeLoEmitidoDeModulosTest.php`
     (lo del r2 sigue en pie tras el merge).
   - `./vendor/bin/pint --test`
   - `~/bin/carga-segura import-141-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`

**Criterios de aceptación**
- HEAD es un commit de merge con exactamente dos padres: HEAD^1 es el HEAD de la rama al empezar (7c3f08b8 más solo
  commits de `.superpowers/`) y HEAD^2 es origin/develop. No hay otros commits nuevos.
- Fuera de los 4 archivos de arriba, el árbol es el del auto-merge de git: nada editado a mano.
- `verificacion.txt` lo escribió solo `verificar.sh`. Tiene el rojo del paso 1 y todos los comandos del paso 5, con
  `1` y con `final`, todos con `exit=0`.

## Respuesta a la crítica (Codex, 4-dic)

agy sin sesión, 4-dic. Por excepción de Brain (agy sin sesión, Copilot sin respuesta, DeepSeek 402), criticó Codex y
el plan se sella con `ARQ_CRITICA_PLAN=0`. El veredicto literal está en `critica-codex.txt`, en esta misma carpeta.
- 1 (padres): corregida. El criterio ya no fija HEAD^1 en 7c3f08b8 y el primer comando del paso 5 lo comprueba.
- 2 (líneas 66-86): corregida.
- 3 (`$S`): corregida; se define al inicio de la Tarea 1.
- 4 (comillas anidadas): corregida. Los comandos ya no llevan comillas simples por dentro y las aserciones de
  TOML/YAML están en dos scripts.
- 5 (rojo/final): corregida. El rojo va una sola vez antes del merge y lo verde se registra con `1` y con `final`.
- 6 (TOML débil): corregida. `comprobar_pyproject.py` compara cada array contra el padre del que viene.
- 7 (workflow débil): corregida. `comprobar_workflow.py` exige los siete `run:` exactos y en orden.
- 8 (marcadores): corregida. Busca en todo el árbol (y `=======` en los 4 archivos), más `git diff --check`.
- 9 (conducta): corregida. Se agregan `uv sync --locked --offline` con los dos extras y pytest de data-py.
- 10 (actionlint): corregida.
- 11 (Pint): no se cambia. `pint --dirty` reescribe archivos y una verificación no debe modificar el árbol. Además,
  el CI corre `./vendor/bin/pint --test` (`.github/workflows/ci.yml:154`).
- 12 (lock): corregida. `comprobar_pyproject.py` valida en `uv.lock` los dos extras de `hefesto-data`, sus
  dependencias y `provides-extras`; el `sync --locked --offline` también lo prueba.

## Fuera de alcance

- Push, `gh run rerun`, el final remoto y el merge de #141: los hace el arquitecto después de aprobar, con los jobs
  obligatorios por nombre.
- Tocar código del importador, el fixture o `ci.yml` más allá del auto-merge.
- Regenerar el lock con red.

PLAN_LISTO
