# Reglas comunes para todos los carriles (devsecops 2026-11-27)

Lee también ~/.claude/CLAUDE.md (manda). Resumen operativo:

- Español en informes; código y commits en inglés salvo mensajes de commit (español, con el porqué).
  **Nunca** `Co-Authored-By` ni atribución a IA en commits/PR.
- Entidades separadas: `~/Dev/muni` (Graneros) y `~/Dev/personal` (Hefesto) no comparten código, datos,
  credenciales ni bases. Nunca un recurso de una entidad para la otra.
- Antes de tocar un repo: `~/Dev/scripts/sesion estado <repo>`; si hay marcador ajeno, `git log --oneline -5` y
  `git status` y trabajar en worktree bajo `~/ai-worktrees/` (nunca /tmp). Commits con
  `git commit --only -- <rutas>`. Nunca `git stash` pelado, nunca `reset --hard` sobre trabajo ajeno.
- Gitflow: rama `feature/<slug>` desde `develop` (o `main` si el repo no tiene develop). Push de la rama y PR a
  develop permitidos. **Nada a main, sin merge a main, sin tags, sin deploy a producción.**
  Cuenta gh para muni: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh ... -R muni-graneros/<repo>`.
  Nunca `gh auth switch`. Push SSH con `GIT_SSH_COMMAND='ssh -o ServerAliveInterval=15'`.
- Código de repos: flujo de la skill minimax-con-arquitecto-claude (S=~/.claude/skills/minimax-con-arquitecto-claude/scripts):
  plan en `.superpowers/minimax/<slug>/plan.md` con `## Diagnóstico`, `## Patrones de diseño (Refactoring Guru)`,
  `## Tarea N` (tests de aceptación y comando de verificación), `## Fuera de alcance`, `PLAN_LISTO`;
  `bash $S/claude-arquitecto.sh sellar <slug>`. Tú NO editas código (el hook lo bloquea): construye un constructor
  headless:
  `cd <repo-o-worktree> && CONSTRUCTOR_MODELO=<haiku|sonnet|opus> bash ~/Dev/reports/seguridad-octubre-2026/continuacion-20261026/claude-sub-construye.sh <slug> < /dev/null`
  (MiniMax sin saldo: no usar minimax-construye.sh salvo que compruebes saldo). Verificación con
  `bash $S/verificar.sh <slug> <N|final> '<cmd>'` (incluye `red-team-fuzzer .` y
  `universal-pattern-detector --with-semgrep .` en `final`). Revisión:
  `ARQUITECTO_CADENA=gemini,copilot,codex,claude,claude-api COPILOT_ARQUITECTO_MODEL=auto bash $S/claude-arquitecto.sh revisar <slug>`;
  salida 2 → reconstruir; salida 4 → `bash $S/claude-arquitecto.sh confirmar <slug>`. Gemini y DeepSeek están vetados
  solos en muni; no levantes los vetos.
- Configuración de host (no repos: ~/.local/bin, ~/.claude/settings.json, binarios): puedes hacerla directo con Bash.
- **Respaldo antes de modificar** cualquier docker-compose*.yml: `cp f f.bak-20261127` (no se commitea; añadir a
  .git/info/exclude si hace falta). Antes de borrar/mover un directorio: `docker ps -q | xargs docker inspect` para
  confirmar que nadie lo monta, y `git status` para no perder trabajo. No borrar worktrees con commits recientes o
  cambios sin commitear.
- Código de terceros: auditar ANTES de instalar (commit fijo, leer install scripts, build.rs, postinstall, hooks,
  llamadas de red/telemetría, qué lee del disco). Compilar desde fuente en commit fijo; nada de `curl | sh`.
  Correr escáneres de terceros sobre repos con secretos dentro de bwrap sin red
  (`--unshare-net`; montar solo /usr /etc /home /opt /run, no `--ro-bind / /`).
- No inventar APIs ni versiones: leer composer.json/package.json, el README/código real, context7.
- No declarar listo sin evidencia (salida de comandos). Si algo queda a medias, decirlo.
- Nunca imprimir valores de secretos. Nada de .env en commits.
- Escribe tu informe final en `~/Dev/reports/personal/devsecops-20261127/<carril>.md` (métricas antes/después,
  commits, ramas, PR, lo pendiente con causa). Tu respuesta final: resumen ≤ 25 líneas.
- Si te quedas sin turnos, deja el estado en ese informe para que otro continúe.
