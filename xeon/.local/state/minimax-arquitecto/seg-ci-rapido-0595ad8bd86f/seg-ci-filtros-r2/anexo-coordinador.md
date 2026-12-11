# Anexo del arquitecto (ronda 3, 4-dic)

- Codex sin cuota hasta las 5:48: esta ronda la construye sonnet.
- Alcance: SOLO los 3 puntos de `revision-2.md`. No toques nada más.
  1. En el caso `tests failure y android`, exigir también `::error::tests failure`.
  2. Casos b, b2 y r3: `vision/app/caras.py` como cambios (no `false`).
  3. `commits.md`: una línea `[x]` por cada una de las cuatro subcadenas de comentario de `ci.yml`.
- Manda el `plan.md` actual (v1). El archivo `plan-v2-replan-descartado.md` NO es el plan: ignóralo.
- Verificación: el comando de la Tarea 1 del plan, con `verificar.sh` (tarea 1), en verde. Commit local con
  `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español sin atribución a IA. Sin push.
- Sin Docker, sin composer/npm install, sin `carga-segura` anidado ni `CARGA_MAX_*`.
