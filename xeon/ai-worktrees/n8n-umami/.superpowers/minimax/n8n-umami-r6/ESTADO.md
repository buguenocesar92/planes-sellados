# ESTADO — n8n-umami-r6 (10-dic, carril c07)

- Plan r6 escrito desde r5 con sus 11 objeciones aplicadas y los hechos verificados en la etiqueta v3.4.0 de
  umami-software/umami, en docs.umami.is y en n8n-nodes-base@1.64.0 (ver «Diagnóstico»).
- Crítica Opus ronda 1: 9 objeciones (8 adoptadas; la de constructor/revisor rechazada por la regla del carril).
- Crítica Opus ronda 2: 3 objeciones, todas adoptadas (base 67211b9, Métricas sin Number(), sin clave de admin).
- **Sin sellar:** el carril daba 2 rondas de crítica para r6 (3 en total con la de r5) y ya se usaron. El plan
  actual responde a todas las objeciones; falta una ronda 3 de `ARQ_CRITICOS=opus sellar n8n-umami-r6` (si sale 0,
  construir con implementador-tdd). Prototipo del plan: 16/16 en verde y 5 mutaciones en rojo (scratchpad del carril).
- NO CONSTRUIR hasta sellar.

## 10-dic, ronda extra (autorizada por César)
- Ronda 4 de crítica Opus: 2 objeciones menores, aplicadas y comprobadas. **SELLADO forzado** (`ARQ_CRITICA_PLAN=0`,
  ver «Sellado forzado» en plan.md). Construcción autorizada.
