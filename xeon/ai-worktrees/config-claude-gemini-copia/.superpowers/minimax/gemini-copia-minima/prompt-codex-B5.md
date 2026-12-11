Endurecer el test gc9 de `skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats` (autorizado por Brain; plan `.superpowers/minimax/gemini-copia-minima/plan.md`).

Problema: gc9 pasa también sobre el código viejo (e24892b), que hace `cp -a` de todo ~/.gemini: el enlace simbólico se copia COMO enlace y el bwrap simulado lista solo `find -type f`, así que nunca lo ve. El test no prueba nada.

Cambios exigidos (solo en ese archivo de test):
1. En el bwrap simulado del `setup`, además de `copia.lista`, anotar los enlaces simbólicos de la copia: `(cd "$src" && find . -type l | sed 's|^\./||' | sort) > "$HOME/mockout/copia.enlaces"`.
2. En gc9 (mismo escenario: oauth_creds.json es enlace a "$T/fuera.json" con contenido `secreto`, settings.json ausente) exigir además:
   - `copia.enlaces` existe y está vacío (no entra ningún enlace);
   - `copia.lista` es EXACTAMENTE `$ESPERADOS` menos `oauth_creds.json` y `settings.json` (comparación de lista completa, no grep sueltos);
   - ningún archivo de la copia contiene `secreto` (anotarlo en el mock con `grep -rl secreto "$src"` a `copia.secreto`, o equivalente, y exigir que esté vacío).
3. No cambies los demás tests salvo lo mínimo para que el mock nuevo no los rompa. No toques scripts/ ni SKILL.md.

Prueba obligatoria de que ya no es vacuo: crea un worktree temporal `git worktree add --detach "$HOME/ai-worktrees/gc9-base-$$" e24892b`, copia ahí los 3 archivos de tests de esta rama (critico-gemini-copia.bats, criticos.bats, aislar.bash) y corre `bats --filter 'gc9' .../critico-gemini-copia.bats` en ese worktree: DEBE fallar. Luego `git worktree remove --force` ese worktree. En esta rama `bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats` debe salir verde completo. Sin commits, red, carga-segura, verificar.sh, agy real ni ~/.gemini real. Al final imprime `git diff`, el resultado de gc9 sobre la base y la última línea de bats en la rama.
