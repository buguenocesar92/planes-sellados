# plataforma-graneros — ley-19628 (2026-12-01)

- Worktree: `/home/cesar/ai-worktrees/plataforma-graneros-ley19628`, rama `docs/claude-ley-19628-vigencia-20261201`, base `33eb9f8` (origin/develop).
- Commit `009f327`: `docs/manuales/operacion.md:47-49` deja de decir «lo que cumple la Ley 21.719». Ahora: hoy rige la Ley 19.628; con esto estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.
- Barrido de ~300 coincidencias sobre origin/develop: el resto son citas neutras de la 21.719 (minimización, trazabilidad, retención) o «vigente» en otro sentido. Sin textos de cara al vecino con fecha o vigencia.
- Revisión: `claude-arquitecto.sh revisar` ronda 2, APROBADO (Opus). La ronda 1 la rechazó la compuerta porque el constructor de respaldo (haiku) escribió marcas `### VERIFICAR` a mano en `verificacion.txt`. Quedaron solo las entradas reales de `verificar.sh`; la copia original está en `verificacion.constructor-con-marcas-a-mano.txt`.
- 2-dic: push, PR #141 a develop en Graneros-Municipalidad/plataforma-graneros, CI en verde estricto (único check: gitleaks pass, headRefOid = 009f327), revisión ronda 3 APROBADO, fusionado (merge `9ff5eca`), rama conservada.
