# venta-puestos — formulario-canal-declaraciones (canal único, correo repetido, declaraciones y bases)

Rama `feature/claude-formulario-canal-20261108` · worktree `~/Dev/muni/.worktrees/vp-formulario-canal-20261108`
· base `d1bc665` · plan `.superpowers/minimax/formulario-canal-declaraciones/plan.md` (sellado).

**Revisión del arquitecto: APROBADO-PROVISIONAL** (Codex, ronda 3, salida 4: la confirmación la da otra
casa; la ronda 2 pidió CAMBIOS y se corrigió). Sin push ni merge: el plan los deja fuera de alcance.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | Librerías puras: `canal.js` (canal único y pase), `sugerenciaCorreo.js`, `basesFeria.js` y `validarInscripcion` con las declaraciones | `5794145` |
| 2 | El formulario: canal único, correo repetido con sugerencia, dos casillas y el pase en el alta | `cb22866` |
| 3 | `basesUrl` en Gestión de Ferias, en el espejo y en las reglas de Firestore | `d7a7dfa` |
| 4 | CSP de `/inscripcion/**` sin `'self'` y el enlace público del panel | `933817a` |
| corrección | El island del formulario se renderiza solo en el navegador | `340f86c` |
| corrección | Se revierte el mensaje de comuna Graneros (no estaba en el plan sellado) | `c80f29c` |
| corrección | El pase sale de la URL aunque se descarte | `816b8e9` |
| corrección | Al limpiar el enlace a las bases, el campo se borra de verdad (feria y espejo) | `d7a86e3` |
| prueba | El panel renderizado de verdad: edición válida → vacío | `e5227ec` |
| prueba | La nota del archivo de cableado apunta a la prueba que renderiza el panel | `1c306da` |

## Las tres correcciones que pidió la revisión 2

1. **El enlace a las bases no se borraba.** El panel quitaba la clave del objeto JavaScript, pero un
   update de Firestore no borra los campos que no van en el payload, y el espejo se quedaba con el
   enlace viejo: el vecino veía unas bases que la feria ya no tenía. Ahora el borrado viaja marcado
   con `deleteField()` en la feria y en el espejo.
2. **El pase se quedaba en la URL.** `history.replaceState` solo corría con un pase válido: uno inválido
   o de 600 caracteres seguía en la URL y viajaba en el referrer de las páginas que abría después. Ahora
   el parámetro se quita siempre que la URL lo traía, se descarte o no.
3. **El mensaje de la comuna Graneros** (commit `f7bacf8`) no estaba en el plan sellado: se revirtió,
   con sus expectativas. Ver la nota de abajo.

## Verificación (en `verificacion.txt`, tareas 1 a 4 y `final`)

- Suite unitaria de la app: **3798 en verde** (333 archivos), 1 saltada.
- Reglas de Firestore (emulador): **1022 en verde** (70 archivos).
- `copiarCompartido --verificar`: el código compartido con las funciones coincide byte a byte.
- Build: `astro build` en verde.
- `red-team-fuzzer`: 0 ALTO / 0 MEDIO. `universal-pattern-detector --with-semgrep`: 0 ALTO / 0 MEDIO,
  52 BAJOS (sin hallazgos nuevos: los mismos de la línea base, con 3 líneas desplazadas).
- Rojo antes del arreglo: con el código previo, 7 pruebas fallan (el campo que no se borra en la
  feria, el espejo que conserva el enlace y el cableado viejo del panel).

## Pruebas que se agregaron

- `tests/unit/gestionFeriasBorrarBasesUrl.test.js`: renderiza el panel (jsdom), abre la edición de
  una feria con enlace, lo limpia y guarda; mira lo que llega a la escritura de la feria y a la del
  espejo. Es la prueba real de «edición válida → vacío» que pedía la revisión.
- `tests/unit/basesFeriaPanel.test.js`: qué se escribe cuando el campo queda vacío (el borrado
  marcado) y con enlace (la URL recortada).
- `tests/unit/inscritosBasesUrl.test.js`: el espejo suelta el enlace cuando la feria lo limpió.
- `tests/reglas/basesUrl.rules.test.js`: contra el emulador, el enlace desaparece de la feria y del
  espejo cuando se borra.
- `tests/unit/formularioInscripcionCanal.test.js`: el pase sale de la URL aunque se descarte.

## Notas

- `anexo-coordinador.md` (decisión del arquitecto del 9-nov, pedido de Rentas) pedía cambiar el
  mensaje de la comuna Graneros «dentro de la Tarea 1». La revisión 2 lo marcó como fuera del plan
  sellado y pidió revertirlo: así quedó. Si la decisión sigue en pie, vuelve como tarea del plan
  (el texto exacto está en el anexo).
- Sin verificación visual en vivo en esta ronda: los tres cambios no mueven nada que se vea (el
  pase sale de la URL, el enlace se borra del documento y el mensaje vuelve al texto anterior). La
  captura en navegador queda para cuando la API y el sitio estén (planes `canal-declaraciones` y
  `sitio-canal-ferias`).
- Fuera de alcance según el plan: la API (plan `canal-declaraciones`), el sitio (plan
  `sitio-canal-ferias`), subir el PDF de bases desde el panel y mostrar las declaraciones en el
  detalle del inscrito.
