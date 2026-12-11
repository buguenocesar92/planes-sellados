Corrección (plan sellado `.superpowers/minimax/gemini-copia-minima/plan.md`). Los tests t3/t5 de criticos.bats fallan ahora por un BUG tuyo, no por los mensajes:

En `skills/minimax-con-arquitecto-claude/scripts/criticos.sh`, `_critico_gemini`, la línea
    if ! exec {fd_candado}>>"$runtime/critica-gemini.lock" 2>/dev/null; then
usa `exec` con `2>/dev/null`: en bash eso redirige PERMANENTEMENTE el stderr de todo el proceso (claude-arquitecto.sh) a /dev/null. Desde ese punto se pierden `CRITICO: ...`, `PLAN SIN CRÍTICA`, `die`, etc.

Arreglo exigido:
1. Abrir el descriptor sin redirigir el stderr del shell, p. ej. `if ! { exec {fd_candado}>>"$runtime/critica-gemini.lock"; } 2>/dev/null; then` (verifica que el stderr del proceso siga intacto después) o equivalente correcto. Revisa que NINGÚN otro `exec` del diff lleve redirecciones de 0/1/2 (`exec {fd_candado}>&-` está bien).
2. Mantener `criticar_plan` idéntico a e24892b (los `CRITICO:` en `>&2`, sin el printf extra): `git diff e24892b -- skills/minimax-con-arquitecto-claude/scripts/criticos.sh` no debe tener hunks en `criticar_plan`.
3. No tocar tests/. Correr `bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/critica-deepseek.bats` y `shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh` hasta verde. Si un test sigue fallando, reporta el nombre y la salida; no lo "arregles" moviendo mensajes a stdout.
Sin commits, sin red, sin carga-segura, sin verificar.sh, sin agy real ni ~/.gemini real. Al final imprime `git diff --stat`, la línea corregida y la última línea de cada bats.
