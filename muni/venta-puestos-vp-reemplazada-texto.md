# venta-puestos — vp-reemplazada-texto (texto de «reemplazada» válido para los dos orígenes)

Rama `fix/claude-reemplazada-20261109` · worktree `~/Dev/muni/.worktrees/vp-reemplazada-20261109` ·
base `50211ba` · plan `.superpowers/minimax/vp-reemplazada-texto/plan.md` (sellado).

**Revisión del arquitecto: APROBADO** (Codex, ronda 1, salida 0). Sin push ni merge: el plan los deja
fuera de alcance.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | Texto de «reemplazada» que no afirma cuál inscripción sobrevive, con su aserción de renderizado | `c8fdd97` |

## El diagnóstico

La API marca `reemplazada` en dos casos: (a) inscripción repetida sin confirmar donde sobrevive la
más reciente, y (b) inscripción repetida sin confirmar de un RUT que **ya tenía** una inscripción
confirmada (más antigua). El texto del panel —«Se volvió a inscribir sin confirmar esta; vale la
inscripción más reciente»— mentía en (b): ahí la que sobrevive es la más antigua.

El texto nuevo es neutro y no depende del caso:
«Inscripción repetida del mismo RUT que no se confirmó; vale la otra inscripción de esta persona.»

## Las decisiones

- **Sin patrón de diseño.** Es un cambio de texto; el plan lo dice y no se introduce ninguno.
- **Sin exports nuevos.** `descripcionEstado` no es exportable y no se exportó: el patrón de test de
  componente ya existía (`app/tests/unit/inscritosReemplazada.test.js` renderiza el panel y
  comprueba el texto en el DOM), así que la aserción se actualizó ahí en vez de crear una vía de
  prueba nueva.

## Verificación

| Comando | Resultado |
| --- | --- |
| `npx vitest run tests/unit/inscritosReemplazada.test.js` (rojo, antes del código) | 1 test falla: el texto viejo no está |
| `npx vitest run tests/unit` | 354 archivos, 3919 tests en verde, 1 omitido |
| `npm run build` (Astro) | 11 páginas construidas; el bundle trae el texto nuevo y ninguno del viejo |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 60 BAJO (línea base heredada) |

Nota de orden: la suite unitaria incluye `publicacionArbolFinal.test.js`, que exige el árbol limpio;
por eso el commit va **antes** de correr la suite en verde.
