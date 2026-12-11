# Anexo del coordinador (ronda 2)

En el plan, `$S` es `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
Exporta `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando.

La revisión 1 rechazó porque `verificacion.txt` se escribió a mano: la compuerta solo acepta lo que
escribe `verificar.sh` (marcas `### VERIFICAR inicio/fin`). Los cambios del código ya están bien
commiteados: NO edites archivos del repo.

1. Renombra `.superpowers/minimax/ley-19628/verificacion.txt` a `verificacion-manual-ronda1.txt`.
2. Corre con `bash $S/verificar.sh ley-19628 <N|final> '<comando>'` (sin `--rojo`), copiando el
   comando literal del plan: los comandos verdes de las Tareas 1, 2 y 3 y los tres de `## Final`.
3. Nunca escribas `verificacion.txt` a mano. Deja `git status` limpio fuera de `.superpowers/`.
