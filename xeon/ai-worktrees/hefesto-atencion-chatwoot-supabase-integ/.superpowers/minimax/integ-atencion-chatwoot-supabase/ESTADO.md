# ESTADO integ-atencion-chatwoot-supabase — NO CONSTRUIR (pausa hasta el 10-dic; decisión de dev-8e por ahorro de Claude, 6-dic)
- Sesión: dev-9f. Worktree: ~/ai-worktrees/hefesto-atencion-chatwoot-supabase-integ (rama feature/integracion-ensayo-6dic). Sin construcción, sin push, sin PR.
- Plan generado con la plantilla genérica + crítica Opus fuera del arnés (sellado con ARQ_CRITICA_PLAN=0, prohibido): NO VALE. Retomar el 10-dic: Codex reescribe el plan a la medida del kit; critica Copilot cuenta 2 (copilot2.sh) o agy cuenta 1 directo; sello solo con critica-otra-casa.md OK (kit-sellar.sh).
- Lección (6-dic, prueba con openspeedtest): la plantilla genérica no pasa una crítica externa; cada kit es distinto (base de datos o no, scripts reales, CI existente) y el plan hay que escribirlo a la medida, con tests exactos. Esperar 4-6 rondas.
- Herramienta: ~/Dev/reports/personal/dev64-herramientas/kit-sellar.sh (RESELLAR=1, RONDA=n, RONDA_MAX=6; corta con rc=5 en cada objeción para que el arquitecto la lea).

## 9-dic (tarde)
- Diferido: no hay ensayo versionado (catalogo dice 2026-12-06 sin script). El plan debe escribir un ensayo con Chatwoot real (web+worker+redis) y un Postgres con pgvector; el plan actual sigue sin re-sellar.
