# Anexo del coordinador

- En el plan, `$S` es `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Registra CADA verificación
  con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ley-19628 <N|final> '<comando>'`
  y el `<comando>` copiado LITERAL del plan (la compuerta compara el texto exacto). No uses `tee` a mano sobre
  verificacion.txt. Los `--rojo` ya los registró el arquitecto: no los repitas ni los renombres.
- Exporta `PATH="/home/cesar/bin:/home/cesar/.local/bin:/home/cesar/.claude/bin:$PATH"` antes de verificar.
- Todo lo pesado (composer install, suite, phpstan) va SOLO por `/home/cesar/bin/carga-segura <nombre> -- <cmd>`.
  Nunca cambies `CARGA_MAX_*`. Si carga-segura espera, espera.
- `.env`: CORRECCIÓN del coordinador, manda sobre la «Preparación del worktree» del plan: NUNCA copies el `.env` real de `/home/cesar/Dev/muni/discapacidad-graneros`. Si un test necesita entorno, haz lo del CI: `cp .env.example .env && php artisan key:generate`, o pasa variables con `env VAR=valor`. Nunca leas, muestres ni edites un `.env`.
- git siempre con `git -c core.fsmonitor=`; commits con `git commit --only -- <rutas>`, sin atribución a IA.
- Nunca `pkill -f`. Sin push, PR ni merge.
- Si un test de la suite completa falla también en la base del plan sin tus cambios, demuéstralo (correr ese test en
  un `git worktree add --detach` de la base, o `git stash` NO: usa worktree) y anótalo en reporte.md; no lo arregles.
