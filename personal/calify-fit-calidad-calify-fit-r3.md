# calify-fit — calidad-calify-fit-r3 (2-dic-2026)

**Estado:** APROBADO por Codex (definitivo). PR #19 contra `feature/claude-integracion-20261121`, head `3c42bda`, con CI verde (build ×2 y Cloudflare Pages).

## Qué entra
- **CF-6:** la ayuda de la contraseña del álbum queda asociada al campo y al botón (`9419f29`).
- **CF-7:**
  - Nutrición, Mente y Mis metas se cargan al abrirlas, así Recharts sale del JS de la primera pantalla, con aviso de carga y de error en texto (`3c42bda`).
  - La compuerta de Lighthouse exige LCP ≤ 2500 ms (`df0e90a`).

## Por qué r3
- **Ronda 1:** un E2E local quedó cortado por el reinicio.
- **r2:** un vitest quedó cortado cuando el arquitecto detuvo el constructor.

Un bloque «inicio sin fin» bloquea la compuerta para siempre, así que se rehízo la evidencia desde cero en un slug nuevo, como decidió el coordinador.

## Riesgos pendientes
- Los E2E (`carga-diferida`, `pwa`, `wcag-aa`, `csp-estilos`) y Lighthouse no corren ni en local ni en el CI.
- No hay medición de que el LCP móvil baje de 2741 ms a 2500 ms o menos.
