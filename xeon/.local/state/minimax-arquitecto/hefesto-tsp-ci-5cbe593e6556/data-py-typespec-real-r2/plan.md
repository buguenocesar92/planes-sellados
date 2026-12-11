# Plan r2: data-py-typespec-real, verificación exacta y endurecimiento del job

## Diagnóstico

Opus hizo una crítica retroactiva de `data-py-typespec-real` (`../data-py-typespec-real/critica-plan.md`). Los commits ya entregados son:
- 413480bc: `data-py/tests/test_requerimientos_tsp.py:13-17`, donde el salto solo vale fuera del CI;
- 43246688: `.github/workflows/data-py.yml:83-96`, que agrega setup-node, `npm ci` y `HEFESTO_TSP_DIR`.

NO se rehacen ni se duplican. Objeciones reales que corrige este r2:
1. El rojo/verde `! env CI=true … pytest` da exit 0 con cualquier rc ≠ 0 de pytest. Ahora se exige rc=1 con «2 failed» y sin skipped, y la causa del rojo se prueba aparte.
2. `grep -q "2 passed"` también acepta «12 passed». Ahora se usa `(^|[^0-9])2 passed`.
3. `[tool.mypy] files = ["src"]` (`data-py/pyproject.toml:53`) deja fuera los tests: aquí solo se corre ruff.
5. La evidencia remota no probaba que el job de data-py corrió con los 2 tests TSP en passed. Ahora se exige el job por nombre y los PASSED en el log, para lo que hace falta `-rA` en el paso Pytest.
6. `data-py.yml:55` no usa `persist-credentials: false`, a diferencia de `contratos-node.yml:43-45`, y ahora corre código de `node_modules` (`tsp compile`). Se agrega.
7. El salto depende de que el runner defina `CI=true`. El paso Pytest lo define explícito.

Objeción 4: este r2 declara que las tareas ya estaban hechas y registra el rojo contra la versión anterior del test (`413480bc^`).
Crítica de este r2 (Opus): se aplicaron las 7 objeciones de la primera ronda y las 7 de la segunda: push y rama del PR, conteo exacto contra 43246688, C1 literal, nombres por separado en el log, final local con CI=true y el rojo condicionado al paso 3. Hay venv en cada comando, la causa del rojo se prueba aparte, el pytest final es reproducible, los greps están anclados, se define `S`, la Tarea 1 es solo de evidencia y el comando del arquitecto está completo con `-rA`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Son verificaciones y unas pocas líneas de workflow.

## Entorno local (para todas las tareas)

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Cada comando que usa `uv run` lleva dentro `UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci`. El venv ya existe: NO crees `data-py/.venv`.
- `schemas/typespec/node_modules` ya está instalado y lo ignora git.

## Tarea 1: rojo y verde exactos del test (solo evidencia, sin cambiar el test)

Esta tarea no produce commit; la revisión la evalúa por `verificacion.txt`.

C1 exige rc=1 de pytest con exactamente 2 fallos y ningún salto:
`cd data-py && test -x "$HOME/ai-worktrees/venvs/tsp-ci/bin/pytest" && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env CI=true HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs 2>&1)"; rc=$?; echo "$out"; test "$rc" = 1 && printf "%s\n" "$out" | command grep -qE "(^|[^0-9])2 failed" && ! printf "%s\n" "$out" | command grep -qi skipped`

1. Pon la versión anterior del test: `git show 413480bc^:data-py/tests/test_requerimientos_tsp.py > data-py/tests/test_requerimientos_tsp.py`.
2. Rojo, con C1 copiado byte a byte: `bash $S/verificar.sh data-py-typespec-real-r2 1 --rojo 'cd data-py && test -x "$HOME/ai-worktrees/venvs/tsp-ci/bin/pytest" && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env CI=true HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs 2>&1)"; rc=$?; echo "$out"; test "$rc" = 1 && printf "%s\n" "$out" | command grep -qE "(^|[^0-9])2 failed" && ! printf "%s\n" "$out" | command grep -qi skipped'` → exit ≠ 0.
3. La causa del rojo es el salto. Con la versión anterior todavía puesta:
   `bash $S/verificar.sh data-py-typespec-real-r2 1 'cd data-py && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env CI=true HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | command grep -qE "(^|[^0-9])2 skipped"'` → exit 0. Si este paso no sale 0, el rojo del paso 2 no vale: corre `git checkout HEAD -- data-py/tests/test_requerimientos_tsp.py`, escribe bloqueo.md y PARA.
4. Restaura: `git checkout HEAD -- data-py/tests/test_requerimientos_tsp.py && git diff --quiet HEAD -- data-py/tests/test_requerimientos_tsp.py`.
5. Verde, el mismo C1 byte a byte: `bash $S/verificar.sh data-py-typespec-real-r2 1 'cd data-py && test -x "$HOME/ai-worktrees/venvs/tsp-ci/bin/pytest" && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env CI=true HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs 2>&1)"; rc=$?; echo "$out"; test "$rc" = 1 && printf "%s\n" "$out" | command grep -qE "(^|[^0-9])2 failed" && ! printf "%s\n" "$out" | command grep -qi skipped'` → exit 0.
6. Verde real con el compilador:
   `bash $S/verificar.sh data-py-typespec-real-r2 1 'cd data-py && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env -u CI HEFESTO_TSP_DIR=$PWD/../schemas/typespec uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | command grep -qE "(^|[^0-9])2 passed" && ! printf "%s\n" "$out" | command grep -qi skipped'` → exit 0.
7. Sin CI y sin directorio, en local se sigue saltando:
   `bash $S/verificar.sh data-py-typespec-real-r2 1 'cd data-py && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env -u CI HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && printf "%s\n" "$out" | command grep -qE "(^|[^0-9])2 skipped"'` → exit 0.
8. Ruff:
   `bash $S/verificar.sh data-py-typespec-real-r2 1 'cd data-py && UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci uv run --no-sync ruff check tests/test_requerimientos_tsp.py && UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci uv run --no-sync ruff format --check tests/test_requerimientos_tsp.py'` → exit 0.

## Tarea 2: credenciales fuera del checkout, CI explícito y PASSED en el log

En `.github/workflows/data-py.yml`, job `calidad`. Indentación en el YAML, sin importar la sangría de los bloques de este markdown:
- `- uses:` y `- name:` van a 6 espacios, como la línea 55 actual;
- `with:`, `run:`, `env:` y los comentarios del paso van a 8;
- `persist-credentials:`, `CI:`, `HEFESTO_TSP_DIR:` y los comentarios dentro de `env:` van a 10.

1. El checkout de la línea 55 queda así:
   ```yaml
         - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
           # El job corre código de node_modules (tsp compile): sin el token en .git/config,
           # igual que contratos-node.yml.
           with:
             persist-credentials: false
   ```
2. El paso «Pytest» queda así:
   ```yaml
         - name: Pytest
           run: uv run --no-sync pytest -rA
           env:
             # Explícito: con CI=true los tests de TypeSpec real fallan si falta el compilador
             # en vez de saltarse, aunque el runner no lo defina.
             CI: "true"
             HEFESTO_TSP_DIR: ${{ github.workspace }}/schemas/typespec
   ```
   `-rA` deja en el log una línea PASSED, SKIPPED o FAILED por cada test.
3. Nada más cambia.
4. Verificaciones, cada una con `bash $S/verificar.sh data-py-typespec-real-r2 2 '<cmd>'`:
   - `actionlint .github/workflows/data-py.yml` → exit 0.
   - `bash tools/security/check-workflow-policy.sh` → exit 0.
   - `command grep -A7 -- "- name: Pytest" .github/workflows/data-py.yml | command grep -qx "          CI: \"true\"" && command grep -A7 -- "- name: Pytest" .github/workflows/data-py.yml | command grep -qx "        run: uv run --no-sync pytest -rA"` → exit 0.
   - `command grep -A4 -- "uses: actions/checkout@" .github/workflows/data-py.yml | command grep -qx "          persist-credentials: false"` → exit 0.
   - `! git diff 43246688 -- .github/workflows/data-py.yml | command grep -qE "^-.*HEFESTO_TSP_DIR"`: esa línea no cambia → exit 0.
   - `test "$(git diff --numstat 43246688 -- .github/workflows/data-py.yml | awk "{print \$1, \$2}")" = "8 1"`: se agregan 8 líneas (4 en el checkout y 4 en Pytest) y se borra 1 (`run: uv run --no-sync pytest`). Se compara contra 43246688, así que vale antes y después del commit → exit 0.
5. Commit con `git commit --only -- .github/workflows/data-py.yml`, mensaje en español y sin atribución a IA. Este plan NO se commitea.

## Verificación final

- `bash $S/verificar.sh data-py-typespec-real-r2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh data-py-typespec-real-r2 final 'universal-pattern-detector --with-semgrep .'`
- Reproduce el paso Pytest del CI: `bash $S/verificar.sh data-py-typespec-real-r2 final 'cd data-py && out="$(UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci env CI=true HEFESTO_TSP_DIR=$PWD/../schemas/typespec uv run --no-sync pytest -rA 2>&1)"; rc=$?; echo "$out"; test "$rc" = 0 && ! printf "%s\n" "$out" | command grep -q "SKIPPED.*HEFESTO_TSP_DIR" && printf "%s\n" "$out" | command grep -qE "PASSED .*::test_compila_con_typespec_real" && printf "%s\n" "$out" | command grep -qE "PASSED .*::test_tsp_invalido_no_compila"'`
- `bash $S/verificar.sh data-py-typespec-real-r2 final 'test -z "$(git status --short --untracked-files=no)"'`

## Solo arquitecto (el constructor NO corre esto)

Cuando vuelva Actions, sobre el PR #214. Ningún job se declara como no aplicable.
0. Sube la rama, sin `--force`: `git push origin ci/data-py-typespec-real`.
1. Final estricto, con el job obligatorio por nombre:
   `bash $S/verificar.sh data-py-typespec-real-r2 final 'test "$(gh pr view 214 -R buguenocesar92/hefesto-scaffold --json headRefName -q .headRefName)" = ci/data-py-typespec-real && gh pr checks 214 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 214 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 214 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Tests, tipos y seguridad del motor de datos"; do test "$(gh pr checks 214 -R buguenocesar92/hefesto-scaffold --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
2. Los PASSED en el log del run de Data PY del HEAD:
   `bash $S/verificar.sh data-py-typespec-real-r2 final 'id="$(gh run list -R buguenocesar92/hefesto-scaffold --workflow data-py.yml --branch ci/data-py-typespec-real --json databaseId,headSha -q ".[] | select(.headSha==\"$(git rev-parse HEAD)\") | .databaseId" | head -1)"; test -n "$id" && log="$(gh run view "$id" -R buguenocesar92/hefesto-scaffold --log)" && printf "%s\n" "$log" | command grep -qE "PASSED .*::test_compila_con_typespec_real" && printf "%s\n" "$log" | command grep -qE "PASSED .*::test_tsp_invalido_no_compila" && ! printf "%s\n" "$log" | command grep -q "SKIPPED.*HEFESTO_TSP_DIR"'`

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- `validador_tsp.py` y el resto de data-py.
- Los saltos de humo (`test_requerimientos_trozos.py`), que son manuales y están declarados.
- Otros workflows.
- Rehacer o duplicar 413480bc y 43246688.

## Datos de cliente: no

Solo tests, CI y cargadores de clases; sin datos de clientes ni personales. Marcador agregado después del sellado para la crítica post hoc de otra casa; el plan sellado no cambia.

PLAN_LISTO
