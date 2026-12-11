# seguridad-graneros — seg-a11y-mapa-despacho (2026-11-27)

Accesibilidad WCAG 2.2 AA del mapa operativo y del tablero de despacho del panel. Revisión: APROBADO (Claude Opus,
ronda 1, salida 0). Sin push: la rama queda local para que la publique dev-49.

- Rama `feature/claude-seg-a11y-mapa-despacho-20261127`, worktree `~/ai-worktrees/seg-a11y-mapa-despacho`, HEAD `13c21219`.
- Commits: `16ab4d0e` plan · `43c93844` vistas y test · `13c21219` CHANGELOG.
- Constructor: Fable 5.2 headless (`claude-sub-construye.sh`, `CONSTRUCTOR_MODELO=fable`).

## Qué cambió

- `mapa-operativo.blade.php`: cada evento de «En vivo» es un `<button>` con nombre «Centrar el mapa en …»,
  deshabilitado si no hay ubicación o el mapa no cargó. «Ocultar los demás» mide 28 px de alto.
- `despacho.blade.php`: el aviso de conexión lleva `role="status"`; el botón de sonido perdió `aria-pressed` (su
  estado lo dice sólo el texto).
- Candado: `tests/Feature/Panel/AccesibilidadDelMapaYElDespachoTest.php` (7 tests).

## Verificación (todas con salida 0)

Rojo previo (salida 2 de Pest, 7 fallos por aserción) · Pest del área · `DocumentacionAlDiaTest` · `pint --test` ·
PHPStan nivel 8 · `npm run build` · `red-team-fuzzer` · `universal-pattern-detector --with-semgrep`.

Navegador (Playwright, `mapas-del-panel` encendido, 1440 px y 390 px, claro y oscuro): Tab llega al evento y Enter
centra el mapa en él; anillo de foco de 3 px con contraste 11,3:1 (claro) y 18,7:1 (oscuro); texto de los eventos
7,1:1 como mínimo; etiqueta 129×28 px; aviso de conexión 8,7:1 / 14,2:1; sin desborde horizontal ni errores de
consola; con movimiento reducido el mapa salta sin animación. Capturas y `resultados.json` en
`.superpowers/minimax/seg-a11y-mapa-despacho/capturas/` del worktree (no versionadas).

## Pendiente

- **Conflicto al integrar:** develop avanzó 8 commits y `CHANGELOG.md` choca (dos entradas nuevas al inicio de
  «Corregido»). Se resuelve conservando ambas.
- **Defecto anterior a este cambio, fuera de alcance:** la clave del `x-for` de «En vivo» es `evento.ts + evento.titulo`.
  Si dos eventos comparten segundo y título, la lista entera no se dibuja y no hay error en consola. Lo vi con los
  datos de prueba; no lo comprobé contra la base sin mi cambio, pero la clave es la misma.
- La casilla «Ocultar los demás» usa el anillo de foco por defecto del navegador (el tema no cubre `input`).
- El botón de sonido mide 24 px de alto: cumple AA, no los 44 px de terreno.
- No se probó con un lector de pantalla real.
