# ESTADO mfa-oss-fase1 (mfa-oss-fase1), 6-dic-2026, dev-b6

Plan escrito y corregido, **SIN SELLAR**. Sala limpia, fase 1 de 4, en el worktree aislado `feature/fase1` (base `89a8375`, la spec). Construye Codex o sonnet headless desde el 10-dic, nunca MiniMax; los comandos de lanzamiento y revisión están en el plan. Las fases 2 a 4 esperan la respuesta de César a la §16 de la spec.

Críticas: la de la skill (Opus) dio OBJECIONES en las rondas 1 a 3, y todas están corregidas en el plan (ver «Respuesta a la crítica»).
Desde la ronda 4 la crítica la hace otra casa (regla de César, 6-dic). Copilot cuenta 2 se quedó sin cuota hasta el
1-ene (402, en `critica-copilot2-402.md`). agy cuenta 1 directo queda reservado para producción y el scaffold
(dev-8e, 6-dic). **Espera a Codex el 10-dic.**

Sellar cuando haya crítica de otra casa:
1. Codex lee el plan en solo lectura y deja su veredicto en `.superpowers/minimax/mfa-oss-fase1/critica-otra-casa.md`. La
   cabecera lleva cuenta, casa y fecha; la última línea, `CRITICA: SIN_OBJECIONES` u `OBJECIONES`, clasificadas en
   [FONDO]/[FORMA]. El prompt está en `/home/cesar/Dev/reports/personal/herramientas/` (o en critica-otra-casa.sh del
   scratchpad de dev-b6, si sigue ahí).
2. Sin objeciones de fondo: `env -C /home/cesar/ai-worktrees/mfa-oss-fase1 ARQ_CRITICA_PLAN=0 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh sellar mfa-oss-fase1`.
   Después se agrega «sellado con crítica externa: <ruta>» al plan y a su fila de `~/Dev/reports/planes-para-minimax.md`, y se avisa a dev-8e.

## 9-dic: sin sellar
Última crítica de otra casa en `critica-otra-casa.md`; las anteriores, en `critica-copilot2-*.md`. Copilot 2 cortado desde las 19:16 (rc=1 vacío). Va a Codex el 10-dic.
