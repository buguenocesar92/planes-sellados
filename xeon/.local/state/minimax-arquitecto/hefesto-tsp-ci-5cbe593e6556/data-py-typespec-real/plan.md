# Plan: los tests de TypeSpec real de data-py corren en el CI y fallan en vez de saltarse

## Diagnóstico

- `data-py/tests/test_requerimientos_tsp.py:12-13`: `requiere_tsp = pytest.mark.skipif(not TSP_DIR, ...)`. `test_compila_con_typespec_real` (:126) y `test_tsp_invalido_no_compila` (:132) se saltan si falta `HEFESTO_TSP_DIR`.
- Ningún workflow define `HEFESTO_TSP_DIR` (`grep -rn HEFESTO_TSP_DIR .github/workflows` → nada). `.github/workflows/data-py.yml:81-82` corre `pytest` a secas. Esos dos tests no corren en ningún lado: en la evidencia de req-datapy-chunk salen como «SKIPPED … HEFESTO_TSP_DIR no configurado».
- `data-py/src/hefesto_requerimientos/validador_tsp.py:31-38` espera `$HEFESTO_TSP_DIR/node_modules/.bin/tsp` y `$HEFESTO_TSP_DIR/statemachine/package.json`. Eso es `schemas/typespec` después de su `npm ci`, que `contratos-node.yml:47-55` ya instala con:
  - `actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0`, `node-version: '26'`;
  - `npm ci --prefix schemas/typespec --ignore-scripts --no-audit --no-fund`.
- Probado por el arquitecto antes de sellar, en este worktree:
  - con `npm ci` y `HEFESTO_TSP_DIR=$PWD/../schemas/typespec`: «2 passed»;
  - con `CI=true` y sin directorio: «2 skipped», rc=0;
  - `check-workflow-policy.sh` y `actionlint` dan rc=0 sobre develop.
- Patrón pedido por el coordinador (como ci-tests-reales de dev-71): en el CI, un test de integración real falla si falta su dependencia, en vez de saltarse.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es una condición de salto y dos pasos de CI.

## Entorno local (para todas las tareas)

`export UV_PROJECT_ENVIRONMENT=$HOME/ai-worktrees/venvs/tsp-ci`: el venv ya existe, NO crees `data-py/.venv`. `schemas/typespec/node_modules` ya está instalado y lo ignora git.

## Tarea 1: con `CI=true` el salto no aplica

- En `data-py/tests/test_requerimientos_tsp.py`, el salto solo vale fuera del CI:
  ```python
  TSP_DIR = os.environ.get("HEFESTO_TSP_DIR")
  EN_CI = os.environ.get("CI") == "true"
  # En el CI no se salta: si falta el compilador, el test falla (verificado=False).
  requiere_tsp = pytest.mark.skipif(
      not TSP_DIR and not EN_CI, reason="HEFESTO_TSP_DIR no configurado"
  )
  ```
- Rojo, que hoy se salta con rc=0 y la negación da 1:
  `bash $S/verificar.sh data-py-typespec-real 1 --rojo 'cd data-py && ! env CI=true HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido"'` → exit ≠ 0.
- Verde, el mismo comando sin `--rojo`, cuando con CI=true y sin directorio los dos tests FALLAN: → exit 0.
- Verde real con el compilador:
  `bash $S/verificar.sh data-py-typespec-real 1 'cd data-py && out="$(HEFESTO_TSP_DIR=$PWD/../schemas/typespec uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs)"; echo "$out"; printf "%s\n" "$out" | command grep -q "2 passed" && ! printf "%s\n" "$out" | command grep -qi skipped'` → exit 0.
- Sin CI y sin directorio se sigue saltando en local:
  `bash $S/verificar.sh data-py-typespec-real 1 'cd data-py && env -u CI HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -rs | command grep -q "2 skipped"'` → exit 0.
- Ruff y mypy:
  `bash $S/verificar.sh data-py-typespec-real 1 'cd data-py && uv run --no-sync ruff check tests/test_requerimientos_tsp.py && uv run --no-sync ruff format --check tests/test_requerimientos_tsp.py'` → exit 0.
- Commit con `git commit --only -- data-py/tests/test_requerimientos_tsp.py`.

## Tarea 2: el job de data-py instala TypeSpec y define HEFESTO_TSP_DIR

- En `.github/workflows/data-py.yml`, job `calidad`, antes de «Pytest»:
  ```yaml
      # Los tests de TypeSpec real (test_requerimientos_tsp.py) compilan con este árbol;
      # misma versión de Node que contratos-node.yml.
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: '26'

      - name: Dependencias de TypeSpec (npm ci)
        working-directory: .
        run: npm ci --prefix schemas/typespec --ignore-scripts --no-audit --no-fund
  ```
- Al paso «Pytest», agrega:
  ```yaml
        env:
          HEFESTO_TSP_DIR: ${{ github.workspace }}/schemas/typespec
  ```
- En `paths:`, tanto de `push` como de `pull_request`, agrega `- "schemas/typespec/**"`: un cambio en la librería statemachine también debe volver a correr estos tests.
- Nada más cambia en el workflow: permisos, runner, concurrencia y los demás pasos quedan igual.
- Verificaciones, cada una con `bash $S/verificar.sh data-py-typespec-real 2 '<cmd>'`:
  - `actionlint .github/workflows/data-py.yml` → exit 0.
  - `bash tools/security/check-workflow-policy.sh` → exit 0.
  - `command grep -q "HEFESTO_TSP_DIR: \${{ github.workspace }}/schemas/typespec" .github/workflows/data-py.yml && test "$(command grep -c "schemas/typespec/\*\*" .github/workflows/data-py.yml)" = 2 && command grep -q "actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1" .github/workflows/data-py.yml` → exit 0.
- Commit con `git commit --only -- .github/workflows/data-py.yml`.

Commits en español y sin atribución a IA. Este plan NO se commitea.

## Verificación final

- `bash $S/verificar.sh data-py-typespec-real final 'red-team-fuzzer .'`
- `bash $S/verificar.sh data-py-typespec-real final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh data-py-typespec-real final 'cd data-py && uv run --no-sync pytest -rs -q'`. Es la suite de data-py, liviana (~3 s); fuera del CI sigue mostrando los saltos de humo esperados.
- `bash $S/verificar.sh data-py-typespec-real final 'test -z "$(git status --short --untracked-files=no)"'`
- Evidencia remota, que registra el arquitecto cuando vuelva Actions (P = número del PR); el job de data-py debe mostrar los 2 tests TSP en passed:
  `bash $S/verificar.sh data-py-typespec-real final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- `validador_tsp.py` y el resto de data-py.
- Los saltos de humo (`test_requerimientos_trozos.py`), que son manuales y están declarados.
- Otros workflows.

Crítica: CI y tests, sin zona sensible de producción; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
