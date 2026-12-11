# Anexo del coordinador

- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo <N|final> [--rojo] '<comando>'`
  (reemplaza el `tee` del prompt). Cada tarea con su número N; la de escáneres también con su N además de `final`.
- uv: `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/_venvs/import-e2e-modulo`. Nunca `data-py/.venv` ni symlinks fuera del repo.
- La rama trae fusionados los carriles 1-6a (aprobados). En `scaffold import` la versión es `--module-version=`.
- Docker: solo los contenedores desechables del plan (`import-e2e-pg`, `import-e2e-maria`); bájalos al terminar
  aunque algo falle. Nada de bases ajenas.
- `sbom.cdx.json` u otros artefactos que generen los comandos de cierre: fuera del árbol o borrados; nunca commiteados.
- Antes de terminar, vuelve a correr TODAS las verificaciones de todas las tareas sobre el último commit.
- Solo código y commits locales: nunca push, merge, PR, stash ni cambio de rama.
