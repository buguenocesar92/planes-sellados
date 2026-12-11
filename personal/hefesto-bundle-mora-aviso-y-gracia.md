# hefesto-bundle — mora-aviso-y-gracia (PR #12)

Fecha: 2026-12-02. Estado: **fusionado en develop** (d5e5ced4) por el coordinador Hefesto (dev-8a).

## Qué entra
- La gracia por omisión de la cobranza pasa de 5 a 10 días (`n8n/workflows/b-cobranza.json:144`).
- «Factura pagada» de un tenant cancelado o borrado deja auditoría `dunning.paid_late` y alerta al admin, sin reactivar
  (riesgo 5 del diagnóstico `hefesto-bundle-cobro-mora-30-60-diagnostico.md`).

## Evidencia
- Constructor MiniMax, 2 commits (9610b65, 50b4c1a). Tests estáticos `tests/estaticos/n8n.bats` (52→53), jq de ids
  únicos, `dedicado-guardas.bats`.
- CI del PR en GitHub: pass (con develop traído por merge, 22742b1). Control de marcas OK.
- Revisión: Gemini APROBADO-PROVISIONAL, confirmado por Claude/Opus: APROBADO.

## BLOQUEO DE LA RELEASE A MAIN
**Los e2e de cobranza (`tests/n8n/82_cobranza_b.bats`, `make test-n8n`) no se han corrido nunca sobre este cambio.**
Necesitan docker; el CI de bundle los excluye y en el Xeon no se corre docker (regla de César, 2-dic). Condición del
coordinador: el e2e de cobranza es **obligatorio antes de cualquier release a main**. Se abre el carril
`e2e-cobranza-gha` (job de GitHub Actions con docker del runner, `workflow_dispatch` y PR a main).

## Riesgos de despliegue
- Tenants ya en mora conservan su `grace_until` y las acciones `suspend_after_grace` ya programadas vencen con 5 días:
  el cambio a 10 solo aplica a cobranzas nuevas.
- develop no despliega (el CI de bundle despliega solo con push a main).

## Pendiente
- Carril `e2e-cobranza-gha` (bloqueo de release).
- Mora 30/60/120: espera la migración 0021 de dev-64; debe manejar `sin_volcado_retiro`, el lazo `pending_approval`
  y el volcado asíncrono.
