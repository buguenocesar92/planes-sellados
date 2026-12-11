# ESTADO po-umbrales-propuesta-r2 (patron-oportuno-umbrales-python), 6-dic-2026, dev-b6

Plan escrito y corregido, **SIN SELLAR**. Plan de solo evidencia sobre la cabeza `12cc24d` del PR #12. Al aprobar: push fast-forward a `feature/po-calibracion-lenguaje` (comando en el plan) e hito a dev-8e con la medición (exactitud 0.7833, sobreingeniería 0.05, EM P 0.7 / R 0.5833), que regenera la final 7.

Críticas: la de la skill (Opus) dio OBJECIONES en las rondas 1 a 3, y todas están corregidas en el plan (ver «Respuesta a la crítica»).
Desde la ronda 4 la crítica la hace otra casa (regla de César, 6-dic). Copilot cuenta 2 se quedó sin cuota hasta el
1-ene (402, en `critica-copilot2-402.md`). agy cuenta 1 directo queda reservado para producción y el scaffold
(dev-8e, 6-dic). **Espera a Codex el 10-dic.**

Sellar cuando haya crítica de otra casa:
1. Codex lee el plan en solo lectura y deja su veredicto en `.superpowers/minimax/po-umbrales-propuesta-r2/critica-otra-casa.md`. La
   cabecera lleva cuenta, casa y fecha; la última línea, `CRITICA: SIN_OBJECIONES` u `OBJECIONES`, clasificadas en
   [FONDO]/[FORMA]. El prompt está en `/home/cesar/Dev/reports/personal/herramientas/` (o en critica-otra-casa.sh del
   scratchpad de dev-b6, si sigue ahí).
2. Sin objeciones de fondo: `env -C /home/cesar/ai-worktrees/patron-oportuno-umbrales-python ARQ_CRITICA_PLAN=0 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh sellar po-umbrales-propuesta-r2`.
   Después se agrega «sellado con crítica externa: <ruta>» al plan y a su fila de `~/Dev/reports/planes-para-minimax.md`, y se avisa a dev-8e.

- 9-dic: Opus vía agy2 dio 429 («Third-party quota reached», se renueva cerca del 12-dic 00:30). Ver `critica-agy2-opus-429.md`. Sigue esperando a Codex.

## 9-dic: SELLADO
Sellado con crítica externa (Copilot 2, SIN_OBJECIONES): `critica-otra-casa.md`, con ARQ_CRITICA_PLAN=0 según la mecánica temporal de César. Retomar siguiendo «MODO r2» / «Verificación final» del plan; revisión: `bash ~/Dev/reports/personal/herramientas/revisar-copilot2.sh <wt> <slug>` (si Copilot sigue sin cuota, revisa Claude).
