# Anexo del coordinador (req-datapy)

- Registra cada verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-datapy <N|final> [--rojo] '<comando>'`
  desde la raíz del repo, **no** con `tee`. La compuerta de entrega solo lee las marcas que deja `verificar.sh`.
  Corre un rojo (`--rojo`) antes del código de cada tarea, y luego su verde con el mismo número.
- Antes de cualquier `uv`: `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/venvs/req-datapy`. Ese entorno ya
  está creado. Cada comando que pase a `verificar.sh` empieza con ese `export … &&`. Nunca crees `data-py/.venv`.
- Puedes usar `uv`, `bash`, `npm` y `node`. El directorio TypeSpec `/home/cesar/ai-worktrees/req-tsp-lib/schemas/typespec`
  ya está instalado. Es de solo lectura para ti: no escribas nada adentro.
- Nunca uses `/tmp` para nada que deba durar. Para lo temporal están `tempfile` de Python o `tmp_path` de pytest.
- Commit por tarea con `git commit --only -- <rutas>`, con el mensaje en español y sin atribución a IA.
