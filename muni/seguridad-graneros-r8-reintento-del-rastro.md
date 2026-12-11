# seguridad-graneros — R8: el reintento de la cola espera a SU cupo

Rama `release/claude-integracion-8-20261120` · worktree `/tmp/ai-worktrees/seguridad-integracion-8`
· base `3ff1f626fec4` · plan `.superpowers/minimax/r8-reintento-del-rastro/plan.md` (Codex; v1 sellado
con 1 tarea y la final).

**Revisión del arquitecto: APROBADO** (Codex, ronda 2). La ronda 1 (Codex) pidió CAMBIOS por un
hallazgo puntual: `reencolarRetenida()` no marcaba que en la cola había quedado una acción. Quedó
corregido y verificado en la ronda 2, que volvió a dar APROBADO.

**Sin push**: el plan no lo pide y la rama de integración R8 sigue en local (123 commits adelante de
`origin/develop`, con el remoto de la rama en `cf5f2071`, el commit anterior a este trabajo).

## Qué quedó

| Ronda | Qué | Commit |
| --- | --- | --- |
| 1 (tarea 1) | El reintento de lo que queda en la cola espera al cupo de lo que quedó DE VERDAD: el de las acciones si quedó alguna, el del rastro si lo que quedó es sólo rastro. Antes, con sólo rastro en la cola, un 429 del lote (`POST ubicacion/lote`) con `Retry-After` de 20 s dejaba el recorrido sin entregar: la app reprogramaba con la espera del cupo de las acciones (cero) y caía al minuto de siempre | `42b1c2bc` |
| 1 (docs) | El CHANGELOG y el comentario que nombra el cupo de lo que quedó | `9214c516`, `7e1a2a1a` |
| 2 (hallazgo de la revisión) | `reencolarRetenida()` —la foto que la central rechazó y que el patrullero manda a reintentar— vuelve a la cola sin marcar que ahí quedó una acción: con el rastro esperando en la misma cola, el reintento tomaba el cupo del rastro y la foto salía cuando el servidor decía que el rastro podía volver, no cuando él podía volver a recibirla. Las dos marcas de la cola se ponen ahora por una sola función (`marcarEncolada()`), y toda entrada que entra a la cola pasa por ella | `c785bc18` |

El plan no pide patrón de diseño: es elegir el cupo correcto del reintento. La forma del resultado de
`vaciarCola()` no se tocó.

## Verificación (en `verificacion.txt`)

- `npx vitest run resources/app-terreno/vaciado-cupo.test.ts`: rojo primero (el nuevo caso pedía
  20 000 ms y recibía 0), verde después. 4 casos en verde.
- `tools/escenarios-terreno/correr.sh .../03-cupo-y-caida.escenario.ts`: en verde.
- Final: `npm run test:js` (333 archivos, **3519 pruebas en verde**), `npx tsc --noEmit` (sin
  errores), `tools/escenarios-terreno/correr.sh` (8 escenarios, 16 pruebas), `red-team-fuzzer .`
  (0 ALTO, 0 MEDIO) y `universal-pattern-detector --with-semgrep .` (sólo BAJO de archivos del
  diff de la rama, ninguno de esta tarea).

## Lo que falta (decisión de César)

- Publicar la rama y abrir el PR de la integración R8: no lo pide el plan.
- El APK: el cambio viaja en el APK siguiente, sin migraciones ni variables.
