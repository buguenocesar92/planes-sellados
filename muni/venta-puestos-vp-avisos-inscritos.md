# venta-puestos — vp-avisos-inscritos (panel «Avisos a inscritos»)

Rama `bugfix/claude-vp-avisos-inscritos-20261110` · worktree `~/Dev/muni/.worktrees/vp-avisos-inscritos-20261110`
· base `9025c0b` · plan `.superpowers/minimax/vp-avisos-inscritos/plan.md` (sellado, v1).

**Revisión del arquitecto: APROBADO** (Codex, ronda 2, salida 0). La ronda 1 fue la compuerta mecánica y pidió
CAMBIOS (faltaban las verificaciones en verde de las tareas 3, 4 y 5 y los dos escáneres); quedó todo resuelto.
Sin pendientes en la cola de provisionales.

**Todo queda en local**: sin push, sin PR, sin despliegue y sin Telegram (fuera de alcance del plan).

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | Cliente `avisosInscritosCliente.js` sobre el `llamar` de citas (alcance FORMULARIOS, reintento único) | `b9af682` |
| 2 | `textosAvisos.js`: etiqueta de cada campaña y de cada clave de `conteos` | `aec7cbe` |
| 3 | `PanelAvisosInscritos.jsx`: simular + diálogo modal accesible con los conteos | `2a8dbe7` |
| 4 | Aplicar: aviso de borrado + «BORRAR», exclusiones, huella distinta, errores | `46c0f53` |
| 5 | Montaje en la página de inscritos (mismo criterio de rol que citas de pago) | `64bd428` |
| extra | Borde del campo «BORRAR» a 3:1 (WCAG 1.4.11): la guarda de paleta lo rechazaba | `d109309` |

### Tarea 1 — cliente

- `citasPagoCliente.js`: `llamar` y `fallo` se exportan y `llamar` acepta `mensajes` inyectables (cambio compatible:
  los tests de citas no se tocaron). El `extra` ahora copia también la `huella` del 409 `huella_distinta`.
- `avisosInscritosCliente.js`: `simularAviso` y `aplicarAviso`. Antes de salir a la red valida la feria
  (`PATRON_ID_FORMULARIO`), la campaña, la huella (64 hex) y los ids de exclusión (20 alfanuméricos): con un id raro
  devuelve `invalido` sin llamar a la API. Los textos por código del contrato mandan sobre el `mensaje` de la API.
- Sin `fetch` propio y sin dependencias nuevas.

### Tarea 3 — panel y diálogo

- `PanelAvisosInscritos({ feriaId, baseUrl, obtenerEncabezado, fetchImpl })` y `puedeVerAvisos(perfil)`
  (`editar_feria`, el mismo criterio que el panel de citas).
- El diálogo (`role="dialog"`, `aria-modal="true"`, `aria-labelledby`/`aria-describedby`) usa `useDialogoModal`:
  foco inicial en «Cancelar», Tab atrapado, Esc cierra y el foco vuelve al botón. El overlay no cierra al hacer clic
  fuera: solo «Cancelar», Esc o el fin de la aplicación.
- Candado síncrono (`simulandoRef`): dos clics en el mismo tick lanzan **una** sola simulación (el `disabled` llega
  después del re-render y no alcanza).
- Conteos en un `<dl>` con filas `<div><dt/><dd/></div>`; una clave que la API agregue y no esté en el texto se
  muestra cruda. El panel nunca ve ni muestra RUT, correo, teléfono ni nombre completo: solo iniciales y 6
  caracteres del id.

### Tarea 4 — aplicar

- **duplicados**: aviso en rojo de cuántos registros se borran y campo que exige escribir `BORRAR` exacto; «Aplicar»
  no se habilita sin eso (el motivo se anuncia en un `<p>` referenciado por `aria-describedby`).
- **invitar-rechazadas**: casillas de exclusión (las ya excluidas se siguen mostrando aunque la API las saque de
  `elegibles`); cambiar la selección obliga a «Volver a simular» antes de aplicar.
- `excluir` del aplicar = el de la última simulación. Un 409 `huella_distinta` **vuelve a simular** (no reintenta
  aplicar solo) y muestra los números nuevos. Un doble clic en «Aplicar» no manda dos aplicaciones.
- Todo el estado del diálogo vive dentro de `DialogoAvisos`: al cancelar se descarta (al reabrir, el campo «BORRAR»
  está vacío).

### Tarea 5 — montaje

- `Inscritos.jsx`: solo el import y el bloque del panel, justo después del de citas de pago y antes de «Apertura e
  incrustación». Nada más de esa página se tocó.

## Verificación

Todo con `verificar.sh vp-avisos-inscritos <tarea|final> '<comando>'`, con su código de salida real en
`verificacion.txt`:

| Tarea | Rojo | Verde |
| --- | --- | --- |
| 1 | `vitest run tests/unit/avisosInscritosCliente.test.js` (1) | el mismo + `citasPagoCliente` + `panelCitasPago` (0) |
| 2 | `vitest run tests/unit/textosAvisos.test.js` (1) | el mismo (0) |
| 3 | `vitest run tests/unit/panelAvisosInscritos.test.js` (1) | el mismo (0) |
| 4 | `vitest run tests/unit/panelAvisosInscritos.test.js` (1) | + `avisosInscritosCliente` (0) |
| 5 | `vitest run tests/unit/inscritosAvisosCableado.test.js` (1) | + `panelCitasPago` + `inscritos` (0) |
| final | — | `npm run test:unit` (0), `npm run build` (0), `red-team-fuzzer .` (0), `universal-pattern-detector --with-semgrep .` (0) |

- Suite completa: 357 archivos, 3956 tests en verde.
- Escáneres: 0 hallazgos altos, 0 medios (el detector de patrones marca 3 BAJOS en el archivo nuevo: clase
  «divina», lista larga de parámetros y método extenso del diálogo — son consecuencia de la estructura que pide el
  plan, un solo archivo con el diálogo dentro, y no se corrigieron para no contradecir la decisión del arquitecto de
  no introducir patrones).
- La compuerta de entrega (`comprobar-entrega.sh`) pasa sin motivos.

## Lo que queda pendiente (fuera de este trabajo)

- **Revisión visual en navegador** (claro/oscuro, móvil, teclado) con `revisor-a11y`: el plan la deja para el
  arquitecto. En los tests hay verificación de axe en jsdom (sin violaciones), pero no se miró la pantalla en vivo.
- **La API**: el panel llama a `POST /api/v1/ferias/{feriaId}/avisos/{campana}`, que es del plan `avisos-inscritos`
  (fuera de alcance). Si esa API no está desplegada, el panel responde con su texto de error.
- Sin push, PR, merge ni despliegue.
