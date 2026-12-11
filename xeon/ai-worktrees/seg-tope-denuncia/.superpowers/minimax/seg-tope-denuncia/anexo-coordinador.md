# Anexo del coordinador

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. `PEST` y `EN_DOCKER` son los del encabezado
  del plan: defínelos como variables de shell en cada comando (no persisten entre llamadas).
- Registra CADA verificación con `bash $S/verificar.sh seg-tope-denuncia <N|final> [--rojo] '<comando>'`, siempre con
  su número de tarea. Los dos escáneres (`red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`) van con
  `final`.
- Pest SOLO con `$PEST` (flock + stack propio del worktree) y SOLO los archivos que nombra el plan. Nunca la suite
  completa, nunca `php artisan test` directo, nunca `migrate:fresh`.
- Antes de terminar, vuelve a correr TODAS las verificaciones del plan sobre el último commit (tareas 2 y 3 y las
  `final`), y deja `git status --short` sin cambios rastreados pendientes.
- Solo código y commits locales con `git commit --only -- <rutas>`: nunca push, merge, PR, stash ni cambio de rama.
  Mensajes de commit en español, sin atribución a ninguna IA ni Co-Authored-By.
- No edites nada bajo `~/.claude`, `~/.config-claude` ni `~/.local/state`. No edites el plan ni el archivo de
  `aceptacion/`.
- No bajes ni borres contenedores ajenos; los `seg-mfa-db-*`/`seg-mfa-redis-*` de este worktree los baja el
  coordinador al cierre.
