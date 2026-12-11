# Reporte de construcción — pu-contratos-r2 (borrador, se completa al cerrar)

Rama `feature/pu-contratos-r2`, base `a62d497a` (`origin/develop`).

## Qué se hizo

- **Tareas 1–5**: los cinco JSON Schema de la plataforma unificada, con su ejemplo, su README y
  su test: `hefesto.orden/v1`, `hefesto.orden-resultado/v1`, `hefesto.estado-nodo/v1`,
  `hefesto.aceptacion/v1` y `hefesto.derechos/v1`. Cada uno con su commit local.
- **Tarea 6**: la interfaz PHP `Hefesto\Core\Entitlements\Entitlements` con `Decision`,
  `QuotaLimit`, `Lease`, `LeaseResult` y la implementación local `LocalEntitlements`.

## Qué no se hizo y por qué

- **Tareas 7 y 8** (catálogo de productos y estado efectivo): dependen de #155, que sigue abierto
  y no está en `origin/develop`. Está en `bloqueo.md` con la comprobación y su error literal. El
  constructor no fusiona, no rebasea ni cherry-pickea #155 por su cuenta, y el plan lo prohíbe.
