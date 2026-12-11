# Anexo del coordinador

- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-cli-e2e <N|final> [--rojo] '<comando>'`
  (reemplaza el `tee` del prompt). Cada tarea con su número N; la de escáneres también con su N además de `final`.
- Para uv: `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/_venvs/import-cli-e2e`. Nunca dejes `data-py/.venv` ni symlinks fuera del repo.
- La rama ya trae fusionados los carriles 1-5. Al empezar, la suite PHP del corpus falla con `relations_objeto.json`: es justo lo que corrige tu Tarea 1.
- Antes de terminar, vuelve a correr TODAS las verificaciones de todas las tareas sobre el último commit (la revisión rechaza evidencia anterior a los commits finales).
- Solo código y commits locales: nunca push, merge, PR, stash ni cambio de rama.

## Reanudación (decisiones del arquitecto sobre bloqueo-resuelto.md)
- El fatal `Cannot redeclare class …AtencionClinica` quedó resuelto por un plan aparte ya aprobado y fusionado en
  esta rama (merge 56d6ec3: `ConvivenciaDeEmisoresTest`, sin `modelos-minimos.php`).
- `--module-version=` en lugar de `--version=`: APROBADO (Symfony reserva `--version`). Déjalo así y menciónalo en el
  `--help` del comando.
- PHPStan acotado a un subdirectorio con el neon temporal fuera del repo: aceptado.
- Ahora: vuelve a correr y registrar, sobre el HEAD actual, TODAS las verificaciones de las Tareas 1 a 6 con su
  número (incluidos `pest tests/Generador/Importador` completo y `--testsuite=Generador`, que ahora deben salir 0).
  Si algo falla, corrígelo dentro del alcance del plan y commitea. No cambies nada más.
