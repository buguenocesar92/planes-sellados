# Anexo del coordinador

En el plan, `$S` es `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
Exporta `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando.

La compuerta solo acepta lo que escribe `verificar.sh` (marcas `### VERIFICAR inicio/fin`).
Nunca escribas `verificacion.txt` a mano.

Si ya existe un `verificacion.txt` escrito a mano (sin marcas `### VERIFICAR`), renómbralo a
`verificacion-manual-ronda1.txt`. Si los commits de las Tareas 1 y 2 ya están hechos y correctos,
NO edites archivos del repo: corre con `bash $S/verificar.sh ley-19628 <N|final> '<comando>'`
(sin `--rojo`) los comandos verdes literales de las Tareas 1 y 2 y los cinco de `## Final`, en
ese orden. Deja `git status` limpio fuera de `.superpowers/` (vendor/ está ignorado).
