César, 28-nov noche (vía dev-b4). ROLES NUEVOS, reemplazan a los anteriores:
- Arquitecto: Codex con el modelo `gpt-5.6-sol` (export CODEX_ARQUITECTO_MODEL=gpt-5.6-sol). Planifica y escribe el plan sellado.
- Constructor: MiniMax (si no tiene saldo, haiku/sonnet).
- Crítica del plan: Antigravity (gemini).
- Code review: Copilot (export ARQUITECTO_CADENA=copilot,gemini,codex,claude; COPILOT_ARQUITECTO_MODEL=auto).
- Claude: SOLO despliegues (merge, release, deploy a producción). No planifica ni revisa salvo que todas las otras casas fallen.
- Máximo de subagentes; todo lo pesado por `~/bin/carga-segura <nombre> -- <cmd>` (seguridad con prefijo seg-: pasa al frente).
- Prioridad: 1) seguridad-graneros TERMINADO Y EN PRODUCCIÓN; 2) municipales; 3) Hefesto. El CI sigue ese orden.

Ya está desplegado en la skill viva (~/.config-claude, 5dca840): Codex ahora sí ejecuta comandos dentro del arnés del
arquitecto (antes revisaba a ciegas por el bwrap anidado). Las revisiones de Codex hechas hoy antes de las 18:30
pueden haber sido a ciegas: si alguna fue decisiva, repítela con Copilot.

Responde a dev-b4 en una línea: qué te falta y si algo espera un despliegue (lo hace Claude/dev-b4).
