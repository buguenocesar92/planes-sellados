# hefesto-studio-docker — proximamente-a11y (2-dic-2026)

**Estado:** APROBADO por Codex (definitivo). PR #17 contra `main`, head `887e34d`, con validate y Cloudflare Pages en verde.

## Qué entra
- **Guardiana de «Próximamente»:** los botones ya usaban `aria-disabled` desde 887df5a. La guardiana evita que vuelvan a `disabled`.
- **Devolución del foco:** al cerrar un diálogo, el foco vuelve a quien lo abrió en los 3 casos que fallaban:
  - «Solicitar» de una tarjeta de concepto.
  - `#booking-dialog`, que no tenía manejador de cierre.
  - «Conversemos» del menú móvil, que ahora devuelve el foco a `#menu-toggle`.

## Corrección propia
En la revisión en vivo informé al coordinador que los botones usaban `disabled`. Era una lectura errónea: `isDisabled()` de Playwright también cuenta `aria-disabled`. Lo corregí con el coordinador.

## Pendiente
Comprobarlo en vivo en un navegador real tras el deploy: Tab y Shift+Tab dentro de los 5 diálogos, Esc, la vuelta del foco y el anillo de foco. jsdom no implementa `inert` ni la restauración nativa del foco.
