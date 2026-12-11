# Estado sellado restaurado (arquitecto Opus, 10-dic ~17:10)

El directorio de estado `~/.local/state/minimax-arquitecto/vault2fa-mvp-135083a17eb0/vault2fa-mvp-r2` quedó vacío hacia
las 17:03 (recreado; solo `verificacion.espejo` y `verificar.lock`; el slug r1 también desapareció). No lo borró esta
sesión ni el constructor (su log no lo menciona). Causa externa no identificada.

Restaurado desde la copia de trabajo del slug, sin cambios:
- `plan.md` y `critica-plan.md`: los de `.superpowers/minimax/vault2fa-mvp-r2/` (35411 bytes, mtime 16:02:54 = hora y
  tamaño del sellado original medidos antes del borrado).
- `base.txt`: `e4dee81a9d363ec1fb2c9ccdfaa25f4f9667d5b5`, el HEAD que el plan declara como base del sellado.
- `critico-plan.txt`: `omitida` (sellado forzado con `ARQ_CRITICA_PLAN=0`, 8 bytes como el original).
Perdido: `consultas.log` previo (solo registraba las críticas).
