# Merge en ~/.config-claude (NO ejecutado)
Estado: main 843e489, 27 commits adelante de origin/main (remoto local /home/cesar/config-claude.git). Working tree de main:
19 archivos con cambios AJENOS (varios STAGED en el indice compartido) + los 3 hooks del arquitecto ya con el fix SIGPIPE
sin commitear (identicos en espiritu a la feature). hooks.bats del working tree NO tiene los 3 casos de PIPE real.
merge-tree: main vs feature = LIMPIO (arbol 841574f). wip/main-sin-commitear vs feature = 2 CONFLICTOS:
SKILL.md y scripts/claude-arquitecto.sh (arquitecto-sesion.sh auto-fusiona).
Precaucion: un `git merge` con working tree sucio que toque los mismos archivos (SKILL.md, claude-arquitecto.sh, 3 hooks, hooks.bats) ABORTA.

## Secuencia segura (desde ~/.config-claude, tras `sesion estado .`)
1. Respaldo fuera del repo:   git diff HEAD > $TMPDIR/ajeno-main.patch ; git stash create (no) -> usar: cp -a ~/.config-claude/skills/minimax-con-arquitecto-claude $TMPDIR/bk-skill
2. Commitear lo ajeno tal cual (incluye staged+unstaged): `git add -A && git commit -m "wip: trabajo sin commitear de main (revision flujo unico)"`
   (confirmar antes con `git status` que no entran secretos/untracked ajenos; `git commit --only -- <rutas>` si se quiere acotar).
   Los 3 hooks ya con fix quedan en ese commit y son los mismos cambios que trae la feature.
3. Merge: `git merge --no-ff feature/minimax-patron-arquitecto`
   Esperable: conflicto en SKILL.md y claude-arquitecto.sh (igual que contra wip) y en los 3 hooks (cambios identicos o casi: tomar la version de la feature).
   Resolver: hooks -> `git checkout --theirs <hook>`; SKILL.md y claude-arquitecto.sh -> manual: conservar lo ajeno de main + `patron` de la feature.
   Alternativa sin conflictos de hooks: en el paso 2 excluir los 3 hooks (`git restore skills/.../hooks/arquitecto-*.sh` tras respaldarlos) y dejar que la feature los aporte.
4. hooks.bats: la feature lo trae completo (41 lineas de diff, 3 casos PIPE); si main lo tenia modificado por lo ajeno, mergear a mano y conservar ambos.
5. Verificar: `bats skills/minimax-con-arquitecto-claude/tests/` y ejecutar un hook con PIPE real.
6. NO push sin autorizacion; `git push origin main` son 27+N commits. Ojo: ~/.config-claude/hooks/ (copias vivas) no se actualiza solo (ver memoria hooks-sigpipe).
Alternativa mas aislada: worktree `git worktree add ../cc-merge main`, commitear el wip ahi (wip/main-sin-commitear-20261027 ya contiene los 2 commits), mergear la feature y luego avanzar main con --ff-only. El working tree sucio de main no se toca.
