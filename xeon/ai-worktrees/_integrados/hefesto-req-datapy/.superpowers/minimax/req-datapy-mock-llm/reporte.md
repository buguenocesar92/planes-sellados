# Reporte req-datapy-mock-llm

## Tareas

- **Tarea 1** (commit `e58a21d`): con `REQUERIMIENTOS_MODO=mock` el proveedor LLM queda en `None` sin importar
  `REQUERIMIENTOS_LLM`. Archivos: `data-py/src/hefesto_requerimientos/api.py`, `data-py/README.md`,
  `data-py/tests/test_requerimientos_mock_llm.py` (test copiado tal cual del plan v2).
  - Rojo (registrado en la v1, `verificacion.txt`, `rojo=1 exit=1`): los dos tests `modo_mock` fallaban con la petición
    a `api.anthropic.com`. El código de la Tarea 1 ya estaba en el árbol cuando arranqué esta v2, así que el rojo no se
    volvió a correr sobre la versión actual.
  - Verde (`verificar.sh … 1`, exit 0): `4 passed`, `mypy` sin issues, `ruff check` y `ruff format --check` limpios.
- **Tarea 2**: cobertura sin cambio de código. `-k content_length -v` → `2 passed` (exit 0). Sus tests ya van en el
  commit de la Tarea 1, así que no hay commit propio.
- **Final** (exit 0): `uv lock --check`, ruff check, ruff format, mypy, bandit, y la suite con
  `HEFESTO_TSP_DIR` apuntando a `req-tsp-lib` → `221 passed`.
- **Escáneres** (exit 0): `red-team-fuzzer .` → 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .` → 0 hallazgos
  (9 archivos analizados). Esto no prueba ausencia de vulnerabilidades.

## Decisiones

- Se usó `verificar.sh` y no `tee`, como indica el anexo del coordinador (que el propio anexo prohíbe `tee`).
- Se corrigió solo la docstring de `salientes`, que en la v1 estaba mal; el resto del test queda idéntico al plan.
- Commit con `git commit --only -- <rutas>` y `git add` solo del test nuevo (necesario para que `--only` lo tome).
  Sin atribución a IA.

## Pendiente

- Nada en esta rama. No se hizo push ni merge.
- La suite final corrió con `--no-sync` contra el entorno `/home/cesar/ai-worktrees/venvs/req-datapy`; no se creó `data-py/.venv`.
