# venta-puestos — fiscalizacion-marca-instalable

- Fecha: 15/16-nov-2026. Rama `feature/claude-fiscalizacion-marca-instalable-20261115` (base c114901), 4 commits de MiniMax.
- Pedido: `/verificar/` con el mismo branding de la aplicación e instalable con más facilidad.
- Hecho: encabezado blanco igual al del panel (escudo, «Fiscalización», «Ferias · Municipalidad de Graneros», también en la pantalla sin permiso); tarjeta «Instalar la aplicación» siempre visible si no está instalada, con instrucción de respaldo cuando el navegador no ofrece el botón; manifiesto propio `manifest-fiscalizacion.json` (app «Fiscalizar», abre `/verificar/`, `id` distinto del panel); documentación en `docs/FISCALIZACION-INSTALACION.md`.
- Sin service worker con caché: se mantiene la decisión documentada.
- Revisión: Codex APROBADO y Antigravity (Gemini Flash) APROBADO.
- Publicado el 16-nov-2026: PR #87 mergeado a main (646b030) y desplegado con `ci-cd.yml` por `workflow_dispatch` (run 43794938044, todo en verde). El cambio no toca reglas, índices ni Functions.
- Verificado en el sitio publicado: `/verificar/` enlaza `/manifest-fiscalizacion.json` (200) y título «Fiscalizar»; el JS servido trae el encabezado nuevo y los textos de instalación; `/` sigue enlazando `/manifest.json`.
- Durante el despliegue se cancelaron 7 corridas de Dependabot que ocupaban la cola del único runner; se relanzaron al terminar.
- Sin probar: instalación en un teléfono real (Android e iOS). Riesgo: los dos manifiestos comparten `scope: "/"`; a quien ya tenga instalado el panel, Android podría no ofrecerle instalar «Fiscalizar».
- No publicado (decisión de César): comuna autocompletada, tope de venta directa y Tesorería.
