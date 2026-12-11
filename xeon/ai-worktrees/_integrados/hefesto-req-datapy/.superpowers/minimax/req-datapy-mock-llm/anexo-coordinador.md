# Anexo del coordinador (req-datapy-mock-llm)

- Cada verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-datapy-mock-llm <N|final> [--rojo] '<comando>'`
  desde la raíz del repo, **no** con `tee`.
- Antes de cualquier `uv`, ejecuta `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/venvs/req-datapy`. El
  entorno ya existe. Cada comando que pases a `verificar.sh` empieza con ese `export … &&`. Nunca crees `data-py/.venv`.
- `/home/cesar/ai-worktrees/req-tsp-lib/schemas/typespec` es de solo lectura.
- Nada que deba durar va en `/tmp`.
- Haz un commit por tarea con `git commit --only -- <rutas>`, con mensaje en español y sin atribución a IA.

## Ronda v2 (re-sellado)
- El bloqueo v1 quedó resuelto: el plan v2 corrige el test (orden de imports y docstring). Reemplaza
  `data-py/tests/test_requerimientos_mock_llm.py` por el contenido EXACTO de la v2. Conserva tus cambios en `api.py` y
  `README.md`, que ya cumplen la Tarea 1.
- Vuelve a registrar las tres verificaciones en verde (Tarea 1, Tarea 2 y `final`, más los dos escáneres como `final`),
  sin `;` ni comandos encadenados que oculten códigos de salida. Haz los commits.
- No crees `bloqueo.md` salvo que haya un impedimento nuevo.
