# Anexo del coordinador

- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-terreno-oraculos-2 <N|final> [--rojo] '<comando>'`,
  siempre con el número de tarea. NO uses `tee`: la compuerta de entrega lee las marcas de `verificar.sh`. Esto manda
  sobre cualquier otra instrucción que diga «tee».
- Cada tarea (1 a 5) necesita al menos una entrada de `verificar.sh` con SU número en verde. Los escáneres
  (`red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`) van con `final`.
- Pest SOLO con `flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-terreno-oraculos-2 <archivos>`
  y PHPStan/Pint SOLO en docker bajo el mismo candado, como dice el plan. Nunca la suite completa, nunca `php` del host.
- Los dos tests de aceptación ya están commiteados (commit `c53179c4`) y fallan en rojo: no los edites.
- Antes de terminar, vuelve a correr la verificación final sobre el último commit y deja `git status` limpio.
- Solo código y commits locales (`git commit --only -- <rutas>`, mensajes en español, sin atribución a IA): nunca push,
  merge, PR, `gh`, stash ni cambio de rama. No edites nada de `~/.claude` ni los scripts de la skill.
- No borres los contenedores `seg-mfa-db-*` / `seg-mfa-redis-*`: los baja el arquitecto al cierre.
