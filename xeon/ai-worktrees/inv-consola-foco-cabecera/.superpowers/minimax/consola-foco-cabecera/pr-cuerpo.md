## Qué arregla

En la consola de operador (`/consola`, Inertia + React) la cabecera fija tapaba el control enfocado con el teclado en ventanas angostas o con zoom alto. Verificado el 30-nov (dev-68, punto d de la verificación de pendientes):

| Ventana | Cabecera antes | Paradas tapadas (Tab / Mayús+Tab, de 38) | Solape máximo |
|---|---|---|---|
| 390×844 | fija, 164 px | 5 / 7 | 100 % |
| 320×256 (1280×1024 con zoom al 400 %) | fija, 212 px (83 % del alto) | 35 / 37 | 100 % |
| 768×600 | fija, 112 px | 1 / 12 | 73 % |
| 1280×800 | fija, 60 px | 0 / 0 | 0 % |

Criterios: WCAG 2.2 — 2.4.11 «Foco no oscurecido» (AA) y 1.4.10 «Reflow» (AA); Decreto N.º 1/2015 SEGPRES.

## Causa

1. `scroll-padding-top` era un número fijo (`5rem`) que asumía una cabecera de una sola fila; la cabecera se parte en dos o tres filas cuando no cabe.
2. La cabecera era `sticky` en cualquier ventana, también cuando ocupaba casi todo el alto.

## Cambio

- `resources/css/consola.css`: la cabecera (`.consola-cabecera`) solo es fija con al menos `48rem` de ancho y `30rem` de alto; por debajo se desplaza con la página. Bajo esa misma `@media`, `scroll-padding-top` vale el alto real de la cabecera (`--consola-alto-cabecera`) más `0.75rem` para el anillo de foco.
- `resources/js/consola/lib/cabecera.ts` (nuevo): mide la cabecera y publica su alto en `<html>` por CSSOM; se actualiza con `ResizeObserver` y con `resize`. Compatible con la CSP de la consola (sin `style` en línea).
- `resources/js/consola/components/ui/Marco.tsx`: usa la clase y el medidor. Sin cambios de marcado, landmarks ni orden de tabulación.
- En escritorio la cabecera sigue fija (lo exige el test).

## Pruebas

- Nuevo `e2e/tests/consola-foco-no-tapado.spec.ts`: recorre `/consola` y `/consola/eventos` con Tab y Mayús+Tab a 390×844, 320×256, 768×600 y 1280×800, en claro y oscuro, y exige 0 % de solape entre el control enfocado y la cabecera, que una cabecera pegada no ocupe más del 25 % del alto, y que en 768×600 y 1280×800 siga fija.
  - Antes del arreglo: **6 fallidos** (390×844, 320×256 y 768×600, claro y oscuro), 2 en verde (1280×800).
  - Después: **8 de 8 en verde**.
- `e2e/tests/consola-accesibilidad.spec.ts`: 6 de 6 en verde (axe claro/oscuro y recorrido por teclado).
- Nuevo `resources/js/consola/lib/cabecera.test.ts`: 6 tests. Vitest completo: 55 archivos, 659 tests en verde. `tsc --noEmit` sin errores.
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: sin hallazgos altos.

Corrido contra un stack local desechable con datos sintéticos (41 eventos de bitácora).

## Notas para quien revisa

- Una parada más alta que el hueco bajo la cabecera (la región desplazable de la tabla, con muchas filas) no cuenta como tapada si llena ese hueco entero: el navegador no la desplaza y no se podría mostrar más de ella. Sus controles internos sí se miden uno por uno.
- No se tocan `resources/js/consola/pages/Eventos.tsx` ni `.github/workflows/consola.yml`.
- El spec nuevo no está cableado en ningún workflow de CI (hoy `consola.yml` solo corre Vitest y `tsc`); se corre a mano contra un stack. Cablearlo queda para el carril dueño de ese workflow.
- `CHANGELOG.md` no se toca aquí para no chocar con la rama de documentación de dev-68.
- La rama incluye el plan del carril en `.superpowers/minimax/consola-foco-cabecera/` (añadido con `git add -f`).
- No fusionar sin revisión.
