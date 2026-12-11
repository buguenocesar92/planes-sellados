# Anexo del coordinador

- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-cierre <N|final> [--rojo] '<comando>'`, siempre con su número.
- En `CargaRealRecursoTest.php` ya existe `uiPacienteGuardado(string $estado)` (línea 55): úsalo en vez de crear `uiPacienteEn`, con la misma preparación que los tests de transición vecinos (líneas 110-140).
- `Gate::abilities()` existe en `vendor/laravel/framework/src/Illuminate/Auth/Access/Gate.php:904`.
- uv: `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/_venvs/import-cierre`. Nunca `data-py/.venv`.
- Solo código y commits locales: nunca push, merge, PR, stash ni cambio de rama.
