# inventario-graneros — consola-foco-cabecera (dev-68, 30-nov-2026)

**Estado:** APROBADO (revisión 2, Claude Opus). PR abierto, sin fusionar:
https://github.com/muni-graneros/inventario-graneros/pull/6 (`bugfix/dev-68-consola-foco-cabecera` → `develop`, HEAD `302d3e9`).

## Problema
En `/consola` la cabecera fija tapaba el control enfocado: `scroll-padding-top` era un número fijo (5rem) y la cabecera
era `sticky` en cualquier ventana. WCAG 2.2 — 2.4.11 y 1.4.10.

## Arreglo
- `resources/css/consola.css`: cabecera fija solo con ≥ 48rem de ancho y ≥ 30rem de alto; `scroll-padding-top` = alto
  real de la cabecera + 0,75rem, bajo la misma `@media`.
- `resources/js/consola/lib/cabecera.ts` (nuevo) + `Marco.tsx`: mide la cabecera y publica `--consola-alto-cabecera`.

## Evidencia (stack local desechable, 41 eventos sintéticos)
| Ventana | Antes: cabecera / tapadas Tab · Mayús+Tab (de 38) | Después |
|---|---|---|
| 390×844 | fija 164 px / 5 · 7 | estática, 0 tapadas |
| 320×256 | fija 212 px / 35 · 37 | estática, 0 tapadas |
| 768×600 | fija 112 px / 1 · 12 | fija, margen 124 px, 0 tapadas |
| 1280×800 | fija 60 px / 0 · 0 | fija, margen 72 px, 0 tapadas |

- `e2e/tests/consola-foco-no-tapado.spec.ts` (nuevo): antes 6 fallidos / 2 verdes; después 8 de 8.
- `consola-accesibilidad.spec.ts` 6 de 6; Vitest 659 tests; `tsc --noEmit` limpio; los dos escáneres con código 0.
- Archivos en `inventario-graneros-consola-foco-cabecera/`: `capturas/antes-*.png` y `capturas/despues-*.png`,
  `medicion-antes.json`, `medicion-despues.json`, `evidencia-rojo-*.log`, `evidencia-verde-v2-con-el-arreglo.log`,
  `verificacion.txt`, `revision-2.md`.

## Cómo se hizo
- Arquitecto: Claude (Fable 5.2). Constructor: sonnet headless (MiniMax sin saldo en las dos cuentas), 2 rondas.
- Replan v2: el spec v1 exigía 0 % de solape también a la región desplazable de la tabla, más alta que la ventana;
  era un defecto del test, lo detectó el constructor con `bloqueo.md`.
- Revisión: Codex sin cuota y Gemini sin sesión iniciada (pide OAuth); aprobó Claude Opus, de la misma casa que el
  constructor. La revisión 1 fue un rechazo mecánico por marcas intercaladas en `verificacion.txt`; se repitieron todas
  las verificaciones en secuencia.

## Pendiente / sin probar
- El spec nuevo no corre en ningún workflow de CI (no se tocó `consola.yml`, de dev-28).
- `make test` completo no se corrió (el pre-push lo sugiere antes del PR).
- Sin lector de pantalla ni teléfono físico. `CHANGELOG.md` sin tocar (lo lleva la rama de documentación).
- La columna «Sobre qué» queda parcialmente fuera del ancho visible dentro de la tabla a 390 px: sigue igual, fuera de alcance.
