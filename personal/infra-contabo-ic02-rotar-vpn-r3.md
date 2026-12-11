# infra-contabo — ic02-rotar-vpn-r3 (cerrado 2026-12-04)

- PR Hefesto-spa/infra-contabo#73, fusionado en main como b18bb4fe (dev-8e).
- Qué entra: la PSK de WireGuard se rota sin pasar por el VPS municipal, con reversión automática (wg-revertir) si no se confirma.
- Construcción: opción B, sin bloques de código. Revisión: Gemini APROBADO provisional (revision-2.md) + Claude APROBADO (revision-3.md).
- Incidente: al fusionarse sobre #78 dejó main en rojo (tests/alertas-destino.bats:97: WG_REVERSION_FALLIDA y WG_REVERTIDO sin
  clasificar en el catálogo de alertas). Lo cerró #86 (alertas-wg-clasificar). Desde entonces dev-8e exige behind_by=0 antes de fusionar.
