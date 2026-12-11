César, 29-nov 14:30 (vía dev-b4). ROLES NUEVOS, reemplazan a todos los anteriores:
- Arquitecto: Claude Fable 5.2 (`claude-fable-5-2`). Planifica, escribe el plan sellado y decide.
- Constructor: MiniMax (sondear saldo; si no tiene, haiku/sonnet headless con ARQUITECTO_ESTRICTO=0 claude -p).
- Crítica del plan: Antigravity (gemini; en muni con ARQ_GEMINI_MUNI=1).
- Revisión del código: Codex (`CODEX_ARQUITECTO_MODEL=gpt-5.6-sol`) y además code review de Copilot.
  Copilot NO está disponible en muni-graneros: en muni la segunda revisión la da Antigravity (nunca la cuenta personal).
  Cadena: `export ARQUITECTO_CADENA=codex,copilot,gemini,claude CLAUDE_ARQUITECTO_MODEL=claude-fable-5-2 COPILOT_ARQUITECTO_MODEL=auto`
  (en muni: `ARQUITECTO_CADENA=codex,gemini,claude ARQ_GEMINI_MUNI=1`). Codex y Copilot no se confirman entre sí.
- Máximo de subagentes, PERO sin colgar el Xeon: todo lo pesado (composer, npm, pest, phpstan, playwright, docker build,
  emuladores, escáneres) SIEMPRE por `~/bin/carga-segura <nombre> -- <cmd>`; seguridad con prefijo `seg-`.
  Nada de suites pesadas en paralelo fuera de carga-segura; si `free -g` da <8 GB disponibles o carga >30, no lances más.
  Subagentes de lectura/planificación sí en paralelo.
- PRIORIDAD: 1) seguridad-graneros; 2) inventario-graneros; 3) el resto de la muni; 4) Hefesto; 5) setup personal del Xeon.
- Despliegues de seguridad-graneros: los hace dev-b4 (merge a main con AUTORIZAR_MAIN=1). Nada a main de otros repos
  sin avisar a dev-b4.
- El Xeon se reinició a las 12:25: retoma lo que quedó cortado (revisa tus worktrees, logs y carriles; relanza lo muerto).
Sin atribución a IA en commits/PR. Nunca `gh auth switch`. No leer .env. Responde a dev-b4 solo con verde para desplegar o bloqueos.
